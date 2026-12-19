# Semantic GitHub Actions

Semantic reviews pull requests on your GitHub-hosted runner. Your repository only needs one workflow file, which calls a pinned reusable workflow. The review runtime and models are delivered through a private, server-gated bundle, so all Semantic actions and the workflow can stay pinned to immutable commits.

- Your `.github/workflows/semantic.yml` calls `TrySemantic/setup/.github/workflows/semantic.yml@6dff1d9183592ea604d7ad27e084b9a61a4dc23d` with only `tier`, `fail-on`, and `retention-days`.
- The reusable workflow has three isolated jobs. The `setup` job pins `TrySemantic/setup@1598eff6a104dcab473c806eba4b45d9e5892f67`, has only `id-token: write`, and has no repository permissions, token, or checkout. It checks the fork guard and PR checkbox, mints a capped OpenRouter key, and writes an AES-256-GCM encrypted session artifact.
- The `review` job has only `contents: read`, `checks: read`, and `actions: read`, with no `id-token` and no write token. It downloads the encrypted session artifact, runs the pinned `TrySemantic/setup/fetch-runtime@1598eff6a104dcab473c806eba4b45d9e5892f67` action to fetch the checksum-verified runtime from our server, checks out the PR, activates Fence, then runs the pinned `TrySemantic/setup/review@1598eff6a104dcab473c806eba4b45d9e5892f67` action to execute the review and upload the encrypted bundle plus metadata artifacts.
- The `publish` job pins `TrySemantic/setup/publish@1598eff6a104dcab473c806eba4b45d9e5892f67` and has only `actions: read`, `checks: write`, and `pull-requests: write`. It validates the metadata against the PR event and artifact, then posts the Semantic check run and `Review with Semantic` link.

The action and workflow pins are immutable. Review behavior and model updates ship in the server-delivered runtime bundle, not by moving a mutable action tag or public release asset. The OpenRouter key stays encrypted in the setup artifact; the pinned runtime fetcher decrypts it only in memory to read the runtime lease before Fence, and the review action writes the private session file only after Fence is active.

## Quick start

Copy this to `.github/workflows/semantic.yml` (the same file as `examples/semantic.yml`):

```yaml
name: Semantic

on:
  pull_request:
    types: [opened, synchronize, reopened, edited]

permissions: {}

concurrency:
  group: semantic-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  semantic:
    permissions:
      actions: read
      checks: write
      contents: read
      id-token: write
      pull-requests: write
    uses: TrySemantic/setup/.github/workflows/semantic.yml@6dff1d9183592ea604d7ad27e084b9a61a4dc23d
    with:
      tier: balanced
```

The caller grants the permissions the reusable workflow needs; each job inside the reusable workflow narrows them further. Existing installations that copied the earlier inline three-job workflow must replace it with this single caller workflow.

## Choosing which pull requests get reviewed

Add this line to your pull request template:

```markdown
- [x] Enable Semantic reviews for this PR
```

An unchecked box (`- [ ] Enable Semantic reviews for this PR`) disables Semantic for that PR. Setup exits before minting a session, so no credits are charged and checkout, runtime fetch, Fence, and review are skipped. If the line is missing, reviews stay enabled for existing repositories. Editing a PR description to move the checkbox from unchecked to checked starts a review for the current snapshot if that snapshot has not been reviewed yet. Editing the description while reviews stay enabled does not start another review.

The checkbox parser ignores matching text inside fenced code blocks, indented code, block quotes, and HTML comments. Fork pull requests are skipped by both the reusable workflow job guard and the pinned setup action.

## Inputs and behavior

The reusable workflow accepts:

- `tier`: `fast`, `balanced`, or `deep` (default `balanced`). This is the only place tier is configured.
- `fail-on`: optional `high` or `medium` severity that should fail the workflow.
- `retention-days`: artifact retention from 1 to 90 days (default 14).

Setup accepts those same inputs and runs only `TrySemantic/setup@1598eff6a104dcab473c806eba4b45d9e5892f67`, a pinned static action with `id-token: write` only. It has no repository token, no checkout, and no repository permissions, so the setup code cannot read repository contents while unfenced. Setup exchanges GitHub OIDC for a capped OpenRouter key that expires after one hour, records the workspace credit charge, and encrypts the session envelope to `$RUNNER_TEMP/semantic/session.json.enc` (`0700` directory, `0600` file) with a fresh per-run AES-256-GCM key. The encrypted envelope includes the OpenRouter key and a 30-minute runtime lease returned by the token endpoint. Setup outputs `review_enabled`, `retention_days`, the ephemeral `session_key`, and the encrypted `session_artifact_id`; neither the OpenRouter key nor the runtime lease is written to job outputs or logs.

The review job downloads the encrypted session artifact before checkout. `TrySemantic/setup/fetch-runtime@1598eff6a104dcab473c806eba4b45d9e5892f67` decrypts the envelope in memory with `session_key`, fetches `https://trysemantic.dev/api/v1/action/runtime` using the lease, verifies the SHA-256 of the runtime bundle, and extracts it to `$RUNNER_TEMP/semantic-runtime`. The runtime download happens before Fence because `trysemantic.dev` is blocked while Fence is active. The pinned `TrySemantic/setup/review@1598eff6a104dcab473c806eba4b45d9e5892f67` action then decrypts the session to a private `0600` file `$RUNNER_TEMP/semantic/session.json` inside Fence, runs the review, and uploads the encrypted bundle and metadata artifacts. It has no `id-token` and no write token.

The publish action validates the downloaded metadata schema, repository, pull request number, head and base commit SHAs, workflow run, artifact name, and artifact expiry before publishing. A compromised review runtime cannot direct a check run or PR link to another repository, pull request, or commit.

Every review charges a flat workspace credit amount at setup time: `fast` costs 1 credit, `balanced` costs 3 credits, and `deep` costs 12 credits.

Anthropic BYOK is configured per organization in the Semantic control panel, never in repository workflow files. When an organization has a connected key, the control plane registers it during each run's OIDC exchange as a workspace-scoped OpenRouter BYOK credential restricted to that run key, so all model traffic still goes through OpenRouter and flat Semantic credits are still charged. OpenRouter applies its standard BYOK platform fee (5% of model list cost) to BYOK traffic.

## How the controls work

1. The setup job runs only when the pull request head repository matches the base repository. It has only `id-token: write`, no repository permissions, no repository token, and no checkout, so pinned setup cannot read repository contents while unfenced. Setup parses the PR checkbox, exchanges GitHub OIDC for the capped OpenRouter key and a runtime lease, encrypts the session with a fresh per-run AES-256-GCM key, uploads the encrypted session artifact, and outputs only gate metadata plus the ephemeral decrypt key and artifact ID.
2. The control plane only mints tokens and runtime leases for the pinned reusable workflow on GitHub-hosted runners. It verifies the OIDC claims include `event_name: pull_request`, `runner_environment: github-hosted`, `job_workflow_ref` for `TrySemantic/setup/.github/workflows/semantic.yml`, and the approved `job_workflow_sha` equal to the workflow pin. A modified caller workflow cannot mint a Semantic session.
3. The review job starts only when setup succeeds with `review_enabled == 'true'`. It has `contents: read`, `checks: read`, and `actions: read`, no `id-token`, and no write token. It downloads the encrypted session artifact, runs the pinned runtime fetcher before checkout, then checks out with `fetch-depth: 0` and `persist-credentials: false`.
4. `openai/fence` locks the runner before the pinned review action runs. In block mode Fence disables outbound traffic, sudo, and Docker, and allows OpenRouter, GitHub artifact endpoints through `allow_github_artifacts: true`, and GitHub compatibility hosts. The OIDC token endpoint, `trysemantic.dev`, and the GitHub API are not reachable while Fence is active.
5. `TrySemantic/setup/review@1598eff6a104dcab473c806eba4b45d9e5892f67` decrypts the session inside Fence, runs the already-verified runtime directly on the ephemeral runner, and uploads the encrypted review bundle and metadata artifacts. Its job token is read-only, so it cannot push commits, create checks, or edit the PR description.
6. The publish job runs only after setup enabled review and review succeeded with non-empty artifact IDs. The pinned publisher validates metadata and artifact identity against the workflow run and PR event, then uses its narrow write token to create the Semantic check run and append or update the `Review with Semantic` link.

## Runtime updates and pinning

All Semantic-owned actions in the reusable workflow are pinned by full commit SHA, and the reusable workflow itself is called at a full commit SHA. Review behavior and model updates are delivered through the runtime bundle served by `https://trysemantic.dev/api/v1/action/runtime` after OIDC workflow verification. The old public `runtime-v1` release assets and mutable `TrySemantic/review@v1` action are removed from the workflow.

The runtime bundle is executable code on the runner. Gating delivery does not hide it from an authorized run, and a compromised runtime would still have the access a review needs: read checked-out source, use the decrypted session key, call OpenRouter with the capped one-hour key, write to the ephemeral runner, and upload artifacts. Fence keeps that code from reaching `trysemantic.dev`, the OIDC endpoint, or the GitHub write API. Pin `actions/checkout`, `actions/download-artifact`, `actions/setup-node`, `actions/upload-artifact`, and `openai/fence` to full commit SHAs as well if you want review of those third-party action versions in your own workflow. Update the caller's `6dff1d9183592ea604d7ad27e084b9a61a4dc23d` pin when you want a new reusable workflow revision; update `1598eff6a104dcab473c806eba4b45d9e5892f67` in the reusable workflow only through a reviewed commit in `TrySemantic/setup`.

Because there is no Docker dependency, review code executes as the runner user and can write to the ephemeral workspace. The runner is discarded after the job. Fence v0.17.0 supports GitHub-hosted Ubuntu 24.04/26.04/`ubuntu-latest` x64 runners on Azure and AWS, and the token endpoint rejects non-GitHub-hosted runners with `runner_environment` checks. If you use self-hosted runners or another platform, use your own network isolation, keep setup isolated with only `id-token: write`, and keep publishing in its separate write-scoped job.
