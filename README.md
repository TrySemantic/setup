# Semantic GitHub Actions

Semantic reviews pull requests on your GitHub-hosted runner. Your repository only needs one workflow file, which calls a pinned reusable workflow. The review runtime is delivered through a private, server-gated bundle, so the actions and workflow stay pinned to immutable commits.

- Your `.github/workflows/semantic.yml` includes a semantic-review-workflow-version marker and calls `TrySemantic/setup/.github/workflows/semantic.yml@37f7cc44c191dace349ae98919931ddfa59e3c92` with `tier`, `fail-on`, `retention-days`, and the `pr_number` passed to manual dispatches.
- The caller workflow runs automatically for pull requests and can also be dispatched manually with a `pr_number` input. The Semantic UI uses that manual trigger to start a review when no review exists yet, including for repositories with automatic reviews disabled.
- The reusable workflow runs one fenced job. `TrySemantic/setup@7ed2b3288d9dc003de966bf9bbb6d609164563fe` checks the fork guard and PR checkbox (manual dispatches bypass the checkbox), exchanges GitHub OIDC for a short-lived tunnel session and runtime lease, charges workspace credits, and writes an AES-256-GCM encrypted session file in the runner temp directory. It runs before checkout and receives no repository token. When automatic reviews are disabled for the repository, setup exits without charging credits.
- The same job then fetches the checksum-verified runtime, checks out the PR with `persist-credentials: false`, and activates `openai/fence` in block mode. The fence allows the Semantic API origin, GitHub API and artifact hosts, and GitHub compatibility hosts needed by the job.
- Inside the fence, `TrySemantic/setup/review@7ed2b3288d9dc003de966bf9bbb6d609164563fe` connects back to Semantic over an authenticated WebSocket and serves the checked-out pull request as a data plane. The backend runs Semantic's existing review harness, model loop, `repo_context` MCP server, and subagents, with the Pi model client using the workspace Anthropic key directly or Semantic's managed provider. A Pi extension overrides the built-in model tools (`read`, `bash`, `edit`, `write`, `grep`, `find`, `ls`) without changing their names, descriptions, or schemas and forwards each call over the tunnel. The action executes the original tool definition on the runner and returns the scrubbed result. Repository/index SQLite queries, phase0, and git/worktree operations also run on the action. The full repository and SQLite index are not uploaded as a bundle, and the model provider key never reaches the runner.
- The backend runs the review model using the workspace Anthropic key directly when one is connected, or Semantic's managed provider otherwise. Flat workspace credits are still charged per review. Model input and output traces keep only file and line references in ClickHouse, not source blocks or finding prose.
- The review step writes an encrypted review bundle and metadata artifact for the Semantic UI, then the pinned publisher posts the Semantic check run and `Review with Semantic` link.

The action and workflow pins are immutable. Review behavior and model updates ship in the server-delivered runtime bundle, not by moving a mutable action tag or public release asset. The setup session file contains a short-lived tunnel grant, not a provider API key. The review step decrypts it inside the fence and overwrites the path with a private plaintext session file for the publish step.

## Quick start

Copy this to `.github/workflows/semantic.yml` (the same file as `examples/semantic.yml`):

```yaml
# semantic-review-workflow-version: 2
name: Semantic
run-name: "Semantic PR #${{ github.event.inputs.pr_number || github.event.pull_request.number || github.ref }}"

on:
  pull_request:
    types: [opened, synchronize, reopened, edited]
  workflow_dispatch:
    inputs:
      pr_number:
        description: Pull request number to review.
        required: true
        type: string
      head_repo:
        description: Internal head repository full name for fork checks.
        required: false
        type: string
        default: ""

permissions: {}

concurrency:
  group: semantic-${{ github.event.pull_request.number || github.event.inputs.pr_number || github.ref }}
  cancel-in-progress: true

jobs:
  semantic:
    permissions:
      actions: read
      checks: write
      contents: read
      id-token: write
      pull-requests: write
    uses: TrySemantic/setup/.github/workflows/semantic.yml@37f7cc44c191dace349ae98919931ddfa59e3c92
    with:
      tier: fast
      pr_number: ${{ github.event.inputs.pr_number || '' }}
```

The caller grants the permissions the reusable workflow needs; the reusable workflow uses them in its single `semantic` job. Existing installations that copied an older inline setup/review/publish workflow should replace it with this caller workflow. The workflow-version marker in the first line lets Semantic recognize an out-of-date caller and offer a pull request that updates the file.

## Choosing which pull requests get reviewed

Add this line to your pull request template:

```markdown
- [x] Enable Semantic reviews for this PR
```

An unchecked box (`- [ ] Enable Semantic reviews for this PR`) disables Semantic for that PR. Setup exits before minting a session, so no credits are charged and runtime fetch, checkout, fence, and review are skipped. If the line is missing, reviews stay enabled for existing repositories. Editing a PR description to move the checkbox from unchecked to checked starts a review for the current snapshot if that snapshot has not been reviewed yet. Editing the description while reviews stay enabled does not start another review.

The checkbox parser ignores matching text inside fenced code blocks, indented code, block quotes, and HTML comments. Fork pull requests are skipped by the reusable workflow job guard and by the pinned setup action. Manual `workflow_dispatch` reviews bypass the PR checkbox because a person starts them from the Semantic UI, but they still require the same-repository check and charge workspace credits when the run starts. Automatic `pull_request` runs are skipped without charging credits when the repository's Auto-review setting is off; manual dispatch remains available.

## Inputs and behavior

The caller workflow accepts:

- `workflow_dispatch.inputs.pr_number`: required pull request number to review manually.
- `workflow_dispatch.inputs.head_repo`: optional internal head repository full name used for the same-repository fork check.

The reusable workflow accepts:

- `tier`: `fast`, `balanced`, or `deep` (default `fast`). The caller sets this value; it is the only place tier is configured.
- `fail-on`: optional `high` or `medium` severity that should fail the workflow.
- `retention-days`: artifact retention from 1 to 90 days (default 14).
- `pr_number`: internal input passed by the caller from manual dispatches; empty for automatic pull request runs.

Setup runs `TrySemantic/setup@7ed2b3288d9dc003de966bf9bbb6d609164563fe` before checkout, with no repository token in its environment. Setup exchanges GitHub OIDC for a tunnel session that expires after one hour, records the workspace credit charge, and encrypts the session envelope to `$RUNNER_TEMP/semantic/session.json.enc` (`0700` directory, `0600` file) with a fresh per-run AES-256-GCM key. The envelope contains the tunnel URL, token, session and trace identifiers, and a 30-minute runtime lease returned by the token endpoint. Setup outputs `review_enabled`, `retention_days`, the ephemeral `session_key`, and `session_path`; neither the tunnel token nor the runtime lease is written to job outputs or logs.

The next step, `TrySemantic/setup/fetch-runtime@7ed2b3288d9dc003de966bf9bbb6d609164563fe`, decrypts the envelope in memory with `session_key`, fetches `https://trysemantic.dev/api/v1/action/runtime` using the lease, verifies the SHA-256 of the runtime bundle, and extracts it to `$RUNNER_TEMP/semantic-runtime`. Checkout then checks out the PR with `fetch-depth: 0` and `persist-credentials: false`; manual dispatches check out `refs/pull/<pr_number>/merge`. Both steps are skipped when setup reports `review_enabled == 'false'`.

The pinned `TrySemantic/setup/review@7ed2b3288d9dc003de966bf9bbb6d609164563fe` action runs inside the fence. It decrypts the session to a private `0600` file `$RUNNER_TEMP/semantic/session.json`, opens the tunnel, and serves repository/index operations plus original Pi built-in tool calls to the backend review harness. The backend runs the existing orchestrator, model loop, Pi model client, `repo_context` MCP server, and subagents; repository SQLite/LSP state, git/worktrees, phase0, and files stay on the action. The action writes the encrypted review bundle and metadata and uploads both artifacts. The model provider key and the full repository or SQLite index never leave the runner as a bundle or archive.

Every review charges workspace credits at setup time based on the pull request size. Each band covers 2x the changed lines and costs 2x the credits: S under 1,000 changed lines costs 1x, M under 2,000 costs 2x, L under 4,000 costs 4x, XL under 8,000 costs 8x, XXL under 16,000 costs 16x, XXXL under 32,000 costs 32x, 4XL under 64,000 costs 64x, 5XL under 128,000 costs 128x, 6XL under 256,000 costs 256x, 7XL under 512,000 costs 512x, and 8XL under 1,024,000 costs 1,024x. Base credits are `fast` 1, `balanced` 3, and `deep` 12, multiplied by the size multiplier. Pull requests at or above 1,024,000 changed lines are rejected.

The backend enforces a model-cost budget scaled by the same size multiplier (base limits `fast` $1, `balanced` $3, and `deep` $6) and token and turn caps during the review. Connecting a workspace Anthropic key sends model traffic directly to Anthropic from the backend, without an OpenRouter platform fee; size-scaled Semantic credits still apply. Without a workspace key, Semantic uses its managed provider configuration.

## How the controls work

1. The single job is skipped for fork pull requests unless explicitly dispatched. It runs setup before checkout and before the fence. Setup parses the PR checkbox on automatic runs (or the manual dispatch inputs), exchanges GitHub OIDC for a tunnel session and runtime lease, charges credits, writes the encrypted session file, and outputs only gate metadata plus the ephemeral decrypt key and session path. Automatic `pull_request` runs are skipped before charging credits when the repository's Auto-review setting is off.
2. The control plane only mints sessions and runtime leases for the pinned reusable workflow on GitHub-hosted runners. It verifies the OIDC claims include `event_name: pull_request` or `event_name: workflow_dispatch`, `runner_environment: github-hosted`, `job_workflow_ref` for `TrySemantic/setup/.github/workflows/semantic.yml`, and the approved `job_workflow_sha` equal to the workflow pin. A modified caller workflow cannot mint a Semantic session.
3. The runtime fetcher verifies the bundle checksum before extraction. Checkout uses a clean credential configuration and skips persisted credentials. `openai/fence` then blocks unauthorised outbound traffic while review and publish run. Its allowlist covers `trysemantic.dev` for the tunnel, `api.github.com` and `github.com` for publication, and GitHub artifact and compatibility hosts.
4. The review step opens an authenticated WebSocket to the Semantic API and serves the checked-out pull request as a data plane. The backend Worker runs the existing review harness, model loop, `repo_context` MCP server, and subagents; its Pi model client overrides built-in tools (`read`, `bash`, `edit`, `write`, `grep`, `find`, `ls`) with an extension that keeps every tool's original name, description, and schema, forwarding each call back to the action for execution. The action bridge runs the original SDK tool definitions concurrently, uses a sanitized environment for `bash`, and scrubs outputs and errors for workspace secret values and API-key, private-key, bearer, and database-URL patterns before replying. Repository/index SQLite queries, phase0, and git/worktree operations use the same tunnel data RPC.
5. The backend review harness and Pi model run on Semantic infrastructure and get only the repository data and tool results they request. Workspace Anthropic keys stay in the control plane. The action finalizes the encrypted review bundle and metadata from the backend snapshot. Trace records in ClickHouse store file paths and line ranges plus token and cost metrics; source text, prompts, and finding prose are redacted from stored input and output.
6. The review step uploads only the encrypted review bundle and metadata for the Semantic UI. The pinned publisher validates metadata against the PR event and artifact, then uses the job token to create the Semantic check run and append or update the `Review with Semantic` link. Because review and publish share a job, the review step receives the job token; keep the fence allowlist narrow if you change the workflow.

## Workflow updates

Semantic stores the installed workflow version for each linked repository. Repositories with older or unversioned caller workflows show a "Workflow update available" badge in Semantic, with an "Open a PR" button that opens a pull request updating `.github/workflows/semantic.yml` to the latest version. Existing installations without a version marker are treated as version 0 and are reported as out of date until the update pull request is opened.

## Runtime updates and pinning

All Semantic-owned actions in the reusable workflow are pinned by full commit SHA, and the reusable workflow itself is called at a full commit SHA. Review behavior and model updates ship in the runtime bundle served by `https://trysemantic.dev/api/v1/action/runtime` after OIDC workflow verification. Mutable `TrySemantic/review@v1` tags and public runtime release assets are not used.

The runtime bundle is executable code on the runner. A compromised runtime can read checked-out source, read tunnel grants for its short-lived session, drive the review tool bridge, and upload artifacts. Backend spend caps, provider keys, and the ZDR trace store stay outside the runner. Pin `actions/checkout`, `actions/setup-node`, `actions/upload-artifact`, and `openai/fence` to full commit SHAs as well if you want review of those third-party action versions in your own workflow. Update the caller's `37f7cc44c191dace349ae98919931ddfa59e3c92` pin when you want a new reusable workflow revision; update `7ed2b3288d9dc003de966bf9bbb6d609164563fe` in the reusable workflow only through a reviewed commit in `TrySemantic/setup`.

Review code executes as the runner user and can write to the ephemeral workspace. The runner is discarded after the job. Fence v0.17.0 supports GitHub-hosted Ubuntu 24.04/26.04/`ubuntu-latest` x64 runners on Azure and AWS, and the token endpoint rejects non-GitHub-hosted runners with `runner_environment` checks. If you use self-hosted runners or another platform, use your own network isolation and keep the runtime fetcher and tunnel limited to the endpoints they need.
