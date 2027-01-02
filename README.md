# workflows

iwamot's shared reusable GitHub Actions workflows.

## Workflows

| Workflow | Purpose |
|----------|---------|
| `auto-label.yml` | Apply a release-note label to a pull request from the Conventional Commits prefix in its title. |
| `compatibility-go.yml` | Run the caller's `compatibility.sh` across a matrix of Go versions. |
| `compatibility-node.yml` | Run the caller's `compatibility.sh` across a matrix of Node.js versions. |
| `compatibility-python.yml` | Run the caller's `compatibility.sh` across a matrix of Python versions. |
| `compatibility-rust.yml` | Run the caller's `compatibility.sh` across a matrix of Rust versions. |
| `dco.yml` | Enforce Developer Certificate of Origin (DCO) sign-off on pull requests. |
| `dependabot-auto-merge.yml` | Enable auto-merge for non-major Dependabot PRs. |
| `dependency-review.yml` | Run `actions/dependency-review-action` on pull requests. |
| `oide.yml` | Pull shared governance files with `iwamot/oide` and open an auto-merging PR when they drift. |
| `release-ghcr.yml` | Release a multi-arch Docker image to `ghcr.io/<owner>/<repo>` (cosign-signed, SBOM-attested, build-provenance-attested). |
| `release-homebrew-tap.yml` | Release a Go CLI as a Homebrew cask via `iwamot/homebrew-tap` (build-provenance-attested). |
| `release-only.yml` | Create a GitHub Release from a pushed tag with auto-generated notes. |
| `renovate.yml` | Run Renovate with GitHub App authentication. |
| `validate.yml` | Run `validate.sh` under mise. |
| `validate-with-coverage.yml` | Run `validate.sh` under mise and upload coverage to Codecov. |

## Usage

Each workflow is invoked from a caller workflow via `uses:` at the job level. The caller defines its own triggers and workflow-level `permissions`.

### `auto-label.yml`

Labels a pull request from the Conventional Commits prefix of its title so `release.yml` can categorize it in the release notes. The title is the only input: `feat:` gives `feature`, `fix:` gives `bugfix`, `docs:` gives `documentation`, `chore:` gives `maintenance`, `article:` gives `article`, a `!` before the colon adds `breaking`, and a `deps` scope gives `dependencies` regardless of type. Re-running on an edited title replaces a stale label. Pull requests from forks are skipped.

```yaml
name: 'Auto label by title'

on:
  pull_request:
    types: [opened, edited]
    branches: [ "main" ]

permissions: {}

jobs:
  label:
    permissions:
      pull-requests: write  # to add a label to the PR
    uses: iwamot/workflows/.github/workflows/auto-label.yml@<sha> # vX.X.X
```

### `compatibility-go.yml`

Run a caller-provided `compatibility.sh` under each Go version in the matrix. The caller's `mise.toml` must declare `go` under `[tools]`; the matrix version is exported as `MISE_GO_VERSION`, overriding that entry. The script defines what "compatibility" means; `mise` is preinstalled on the runner but no tools are installed, so the script must call `mise install` itself.

`go-versions` must list every minor from the `go` directive in `go.mod` through the `go` pin in `mise.toml`, and the workflow fails if it does not. The matrix is a second copy of a range the caller already declares, so raising either end without updating it would silently narrow or widen what is tested.

A pull request that changes only `.github/renovate.json` skips the per-version jobs, and `compatibility-go` passes without them: the versions would test the same code against the same dependencies as the base branch.

A typical script exercises the `go install` path in an isolated `GOBIN`:

```bash
#!/bin/bash
set -euo pipefail

eval "$(mise activate bash)"
mise install

TMP=$(mktemp -d)
trap 'rm -rf "$TMP"' EXIT

GOBIN="$TMP" go install ./...
"$TMP/<cli>" --version
```

```yaml
name: Compatibility

on:
  pull_request:
    branches: [ "main" ]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  compatibility:
    uses: iwamot/workflows/.github/workflows/compatibility-go.yml@<sha> # vX.X.X
    with:
      go-versions: '["1.25","1.26"]'
```

### `compatibility-node.yml`

Run a caller-provided `compatibility.sh` under each Node.js version in the matrix. The caller's `mise.toml` must declare `node` under `[tools]`; the matrix version is exported as `MISE_NODE_VERSION`, overriding that entry. The script defines what "compatibility" means; `mise` is preinstalled on the runner but no tools are installed, so the script must call `mise install` itself.

`node-versions` must list every LTS major from the lower bound of `engines.node` in `package.json` through the `node` pin in `mise.toml`, and the workflow fails if it does not. Through Node.js 26 that is the even majors, since odd ones never reached LTS; from Node.js 27 every major becomes LTS, so every one is listed. The matrix is a second copy of a range the caller already declares, so raising either end without updating it would silently narrow or widen what is tested.

A pull request that changes only `.github/renovate.json` skips the per-version jobs, and `compatibility-node` passes without them: the versions would test the same code against the same dependencies as the base branch.

A typical script builds the package once and exercises the packed tarball in an isolated directory:

```bash
#!/bin/bash
set -euo pipefail

eval "$(mise activate bash)"
mise install

aube install --frozen-lockfile
aube run build

TARBALL="$PWD/$(npm pack --silent)"
TMP=$(mktemp -d)
trap 'rm -rf "$TMP"; rm -f "$TARBALL"' EXIT

cd "$TMP"
npm init --silent --yes > /dev/null
npm install --silent --no-audit --no-fund "$TARBALL"

./node_modules/.bin/<cli> --version
```

```yaml
name: Compatibility

on:
  pull_request:
    branches: [ "main" ]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  compatibility:
    uses: iwamot/workflows/.github/workflows/compatibility-node.yml@<sha> # vX.X.X
    with:
      node-versions: '["20","22","24"]'
```

### `compatibility-python.yml`

Run a caller-provided `compatibility.sh` under each Python version in the matrix. The caller's `mise.toml` must declare `aqua:astral-sh/uv` under `[tools]`; the matrix version is exported as `UV_PYTHON` for `uv` to pick up. The script defines what "compatibility" means; `mise` is preinstalled on the runner but no tools are installed, so the script must call `mise install` itself.

Use this canonical name when invoking `mise install <tool>` explicitly — a short alias like `mise install uv` may install the binary but leave the shim inactive in a clean environment.

`python-versions` must list every minor from the lower bound of `requires-python` in `pyproject.toml` through the `python` pin in `mise.toml`, and the workflow fails if it does not. When the Python project lives in a subdirectory, pass its path in `pyproject` (for example, `app/pyproject.toml`); `mise.toml` and `compatibility.sh` stay at the repository root. The matrix is a second copy of a range the caller already declares, so raising either end without updating it would silently narrow or widen what is tested.

A pull request that changes only `.github/renovate.json` skips the per-version jobs, and `compatibility-python` passes without them: the versions would test the same code against the same dependencies as the base branch.

A typical script builds the wheel once and exercises it under the matrix Python in an isolated environment:

```bash
#!/bin/bash
set -e

eval "$(mise activate bash)"
mise install aqua:astral-sh/uv

uv build --wheel --out-dir dist
uv run --isolated --no-project --with ./dist/*.whl <cli> <fixture>
```

```yaml
name: Compatibility

on:
  pull_request:
    branches: [ "main" ]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  compatibility:
    uses: iwamot/workflows/.github/workflows/compatibility-python.yml@<sha> # vX.X.X
    with:
      python-versions: '["3.11","3.12","3.13","3.14"]'
```

### `compatibility-rust.yml`

Run a caller-provided `compatibility.sh` under each Rust version in the matrix. The caller's `mise.toml` must declare `rust` under `[tools]`; the matrix version is exported as `MISE_RUST_VERSION`, overriding that entry. The script defines what "compatibility" means; `mise` is preinstalled on the runner but no tools are installed, so the script must call `mise install` itself.

`rust-versions` must list every minor from `rust-version` in `Cargo.toml` through the `rust` pin in `mise.toml`, and the workflow fails if it does not. The matrix is a second copy of a range the caller already declares, so raising either end without updating it would silently narrow or widen what is tested.

A pull request that changes only `.github/renovate.json` skips the per-version jobs, and `compatibility-rust` passes without them: the versions would test the same code against the same dependencies as the base branch.

A typical script runs the test suite on the version under test:

```bash
#!/bin/bash
set -euo pipefail

eval "$(mise activate bash)"
mise install rust

cargo test --locked
```

```yaml
name: Compatibility

on:
  pull_request:
    branches: [ "main" ]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  compatibility:
    uses: iwamot/workflows/.github/workflows/compatibility-rust.yml@<sha> # vX.X.X
    with:
      rust-versions: '["1.96","1.97"]'
```

### `dco.yml`

Wraps `KineticCafe/actions-dco` to enforce Developer Certificate of Origin (DCO) sign-off on pull request commits. Bot-authored commits are skipped automatically by the action.

```yaml
name: DCO

on:
  pull_request:

permissions: {}

jobs:
  dco:
    permissions:
      pull-requests: read
    uses: iwamot/workflows/.github/workflows/dco.yml@<sha> # vX.X.X
```

### `dependabot-auto-merge.yml`

Enable auto-merge on Dependabot PRs that are not major version bumps. Requires Dependabot to be enabled for the caller's repo (via `.github/dependabot.yml` or repo settings).

```yaml
name: Dependabot auto-merge

on: pull_request

permissions:
  contents: write
  pull-requests: write

jobs:
  dependabot-auto-merge:
    uses: iwamot/workflows/.github/workflows/dependabot-auto-merge.yml@<sha> # vX.X.X
```

### `dependency-review.yml`

Wraps `actions/dependency-review-action` to flag dependency changes that introduce known vulnerabilities on pull requests. The optional `allow-ghsas` input (comma-separated GitHub Advisory IDs, passed via `with:`) waives specific advisories, e.g. ones with no patched version available.

```yaml
name: 'Dependency review'

on:
  pull_request:
    branches: [ "main" ]

permissions:
  contents: read
  pull-requests: write

jobs:
  dependency-review:
    uses: iwamot/workflows/.github/workflows/dependency-review.yml@<sha> # vX.X.X
```

### `oide.yml`

Pulls the files listed in each source's `Oidefile` into the caller with `iwamot/oide` and, when anything changed, opens (or force-updates) a `chore: pull files via oide` pull request with auto-merge enabled. `SOURCES` lists one `org/repo@ref` per line; a `#` line is ignored, which is where a Renovate annotation for the pin goes. The caller must register `OIDE_APP_CLIENT_ID` / `OIDE_APP_PRIVATE_KEY` (GitHub App credentials) in the `production` environment; the App token does the push and PR creation, so the caller's own permissions stay read-only.

```yaml
name: Oide

on:
  workflow_dispatch:
  push:
    branches: [main]
    paths:
      - .github/workflows/oide.yml

permissions: {}

jobs:
  pull:
    permissions:
      contents: read
    uses: iwamot/workflows/.github/workflows/oide.yml@<sha> # vX.X.X
    with:
      SOURCES: |
        # renovate: datasource=github-tags depName=iwamot/repo-template
        iwamot/repo-template@vX.X.X
    secrets:
      OIDE_APP_CLIENT_ID: ${{ secrets.OIDE_APP_CLIENT_ID }}
      OIDE_APP_PRIVATE_KEY: ${{ secrets.OIDE_APP_PRIVATE_KEY }}
```

### Manual releases with artifacts

`release-ghcr.yml` and `release-homebrew-tap.yml` accept the same optional `tag` input as `release-only.yml`, passed through `with.tag`. Keep the current release workflow filename and production environment for trusted-publishing and OIDC policies.

The shared workflow resolves the tag and waits for the required CI before creating the draft. Every build, image version, cask update, and final release uses that tag. All assets are uploaded before the draft is published, preserving immutable releases.

### `release-ghcr.yml`

End-to-end release pipeline that drafts a GitHub Release, builds and pushes a multi-arch (linux/amd64, linux/arm64) Docker image to `ghcr.io/<owner>/<repo>` using the caller's `GITHUB_TOKEN`, signs the merged manifest with cosign (keyless via OIDC), attaches an SPDX-JSON SBOM attestation, uploads a SLSA build provenance attestation, and publishes the Release. Runs in the `production` environment by default (override via the `environment` input).

The caller must provide a `Dockerfile` at its repo root. Optionally, register `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` in the `production` environment to enable `dhi.io` (Docker Hardened Images) login during builds.

Egress is blocked: `harden-runner` allows the endpoints this pipeline reaches and nothing else. A caller whose release reaches another endpoint adds it with the `allowed_endpoints` input (whitespace separated `domain:port`), which takes effect on the next run instead of waiting for a release here.

To have a Python image tried before it is released, name a module, such as `main`, with the `python_import` input. Each platform's image has to import it from its working directory, with no network and none of the app's settings, or the release stops before the image gets a tag.

```yaml
name: Release

on:
  push:
    tags: ['v*.*.*']
  workflow_dispatch:
    inputs:
      tag:
        description: 'Release tag (e.g. v1.2.3)'
        required: true
        type: string

permissions: {}

jobs:
  release:
    uses: iwamot/workflows/.github/workflows/release-ghcr.yml@<sha> # vX.X.X
    with:
      tag: ${{ inputs.tag || '' }}
    permissions:
      contents: write
      checks: read
      statuses: read
      packages: write
      id-token: write
      attestations: write
      artifact-metadata: write
    secrets:
      # Optional: enable dhi.io authentication during builds
      dockerhub_username: ${{ secrets.DOCKERHUB_USERNAME }}
      dockerhub_token: ${{ secrets.DOCKERHUB_TOKEN }}
```

### `release-homebrew-tap.yml`

End-to-end release pipeline for Go CLIs distributed via the `iwamot/homebrew-tap` cask tap: drafts a GitHub Release, runs `goreleaser` (binaries + cask file under `dist/`), attests SLSA build provenance for the released binaries, opens a cask-update PR against `iwamot/homebrew-tap` with auto-merge enabled, and publishes the Release. Runs in the `production` environment by default (override via the `environment` input).

The caller must provide a `.goreleaser.yaml` that emits binaries and a `<cask_name>.rb` cask file somewhere under `dist/` (GoReleaser's `homebrew_casks` writes to `dist/homebrew/Casks/<cask_name>.rb` by default), and register `HOMEBREW_TAP_APP_CLIENT_ID` / `HOMEBREW_TAP_APP_PRIVATE_KEY` (GitHub App credentials for the tap repo) in the `production` environment.

The tap repo (`iwamot/homebrew-tap`) and bot identity are hardcoded. The cask source is located via `find dist -name "<cask_name>.rb" -type f`, the tap destination is `Casks/<cask_name>.rb`, and the update branch is `cask-update-<cask_name>-<TAG>`. `cask_name` defaults to the caller repository name. The GitHub App token for the tap repo is minted from the passed secrets and does not consume caller permissions.

Egress is blocked: `harden-runner` allows the endpoints this pipeline reaches and nothing else. A caller whose release reaches another endpoint adds it with the `allowed_endpoints` input (whitespace separated `domain:port`), which takes effect on the next run instead of waiting for a release here.

```yaml
name: Release

on:
  push:
    tags: ['v*.*.*']
  workflow_dispatch:
    inputs:
      tag:
        description: 'Release tag (e.g. v1.2.3)'
        required: true
        type: string

permissions: {}

jobs:
  release:
    uses: iwamot/workflows/.github/workflows/release-homebrew-tap.yml@<sha> # vX.X.X
    with:
      tag: ${{ inputs.tag || '' }}
    permissions:
      contents: write
      checks: read
      statuses: read
      id-token: write
      attestations: write
      artifact-metadata: write
    secrets:
      homebrew_tap_app_client_id: ${{ secrets.HOMEBREW_TAP_APP_CLIENT_ID }}
      homebrew_tap_app_private_key: ${{ secrets.HOMEBREW_TAP_APP_PRIVATE_KEY }}
```

### `release-only.yml`

Create a GitHub Release for the pushed tag with auto-generated notes. For repos that publish only a GitHub Release with no artifact distribution step (no Docker image, no package registry, no binary upload).

This repository also exposes this workflow directly: choose **Actions → Release → Run workflow** to release `workflows` itself.

For UI releases, choose **Actions → Release → Run workflow**, keep the default branch selected, and enter a tag such as `v1.2.3`. Tag resolution and CI preflight use the shared `iwamot/actions/release-tag` action. Before creating a tag, it waits up to ten minutes for the checks required by active tag rulesets. Pending checks are shown with links; failures stop the release before a tag is created. Callers must grant `checks: read` and `statuses: read` alongside `contents: write`.

The workflow creates a lightweight tag at the run's commit and publishes the release in the same run. Tag pushes remain supported. A retry can reuse a tag at the same commit; an existing tag at another commit is rejected. Published releases are never replaced. Only stable `vMAJOR.MINOR.PATCH` tags are accepted by the manual entry point.

Egress is blocked: `harden-runner` allows the endpoints this pipeline reaches and nothing else. A caller whose release reaches another endpoint adds it with the `allowed_endpoints` input (whitespace separated `domain:port`), which takes effect on the next run instead of waiting for a release here.

```yaml
name: Release

on:
  push:
    tags: ['v*.*.*']
  workflow_dispatch:
    inputs:
      tag:
        description: 'Release tag (e.g. v1.2.3)'
        required: true
        type: string

permissions: {}

jobs:
  release:
    uses: iwamot/workflows/.github/workflows/release-only.yml@<sha> # vX.X.X
    with:
      tag: ${{ inputs.tag || '' }}
    permissions:
      contents: write
      checks: read
      statuses: read
```

### `renovate.yml`

Runs Renovate with a GitHub App token. The caller must define a `production` environment containing `RENOVATE_APP_CLIENT_ID` and `RENOVATE_APP_PRIVATE_KEY` (GitHub App credentials).

Downloaded tools are cached between runs with GitHub Actions Cache. Each run restores the latest tool cache and saves its updates, including downloads completed before a Renovate failure. Tools that are absent from the restored cache still require a download.

Optional auto-detection:

- The versions of `aqua:astral-sh/uv` and `python` under `[tools]` in the caller's `mise.toml`, and its `min_version`, are applied as `RENOVATE_CONSTRAINTS={"uv":"...","python":"...","mise":"..."}`.
- If `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN` are passed, `dhi.io` is configured via `RENOVATE_HOST_RULES`.

If the caller commits a `mise.lock`, Renovate keeps it in sync (`mise lock`) when updating tools in `mise.toml`. It runs mise in safe mode (`MISE_SAFE=1`), so the project's mise config cannot execute code while Renovate holds a write token.

Shared `git::` task refs are tracked by the custom manager in `iwamot/renovate-config`. That preset also refreshes `mise.lock` and native dependency sidecars after a shared task update, so changes to task-header tools land in the same PR. This workflow permits only `mise trust mise.toml`, `mise lock`, and `go mod download github.com/imfing/hextra` as post-upgrade commands. It passes the job's read-only GitHub token to those commands for release metadata and provenance lookups. The preset installs mise at the caller's existing constraint (derived from `min_version` above). This explicit post-upgrade path trusts the caller's mise config so it can resolve remote task includes; it does not use the native manager's safe mode.

```yaml
name: Renovate

on:
  push:
    branches: [main]
  schedule:
    - cron: '0 */6 * * *'
  workflow_dispatch:
    inputs:
      log-level:
        description: 'Log level'
        default: 'info'
        type: choice
        options:
          - info
          - debug

permissions:
  contents: read

jobs:
  renovate:
    uses: iwamot/workflows/.github/workflows/renovate.yml@<sha> # vX.X.X
    with:
      log-level: ${{ inputs.log-level || 'info' }}
    secrets:
      RENOVATE_APP_CLIENT_ID: ${{ secrets.RENOVATE_APP_CLIENT_ID }}
      RENOVATE_APP_PRIVATE_KEY: ${{ secrets.RENOVATE_APP_PRIVATE_KEY }}
      # Optional: enable dhi.io authentication
      DOCKERHUB_USERNAME: ${{ secrets.DOCKERHUB_USERNAME }}
      DOCKERHUB_TOKEN: ${{ secrets.DOCKERHUB_TOKEN }}
```

### `validate.yml`

Expects a `mise.toml` with `min_version` at the caller's repository root and a `validate.sh` script.

```yaml
name: Validate

on:
  push:
    branches: [main]
  pull_request:
    branches: [ "main" ]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  validate:
    uses: iwamot/workflows/.github/workflows/validate.yml@<sha> # vX.X.X
```

### `validate-with-coverage.yml`

Same as `validate.yml`, with an additional Codecov upload step using OIDC. Requires `id-token: write` at the caller's workflow level.

```yaml
name: Validate

on:
  push:
    branches: [main]
  pull_request:
    branches: [ "main" ]
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  validate:
    uses: iwamot/workflows/.github/workflows/validate-with-coverage.yml@<sha> # vX.X.X
```

## Validation

```bash
./validate.sh
```

This repository locks every workflow's direct and transitive action dependencies in `.github/workflows/actions.lock`. Renovate's native GitHub Actions manager regenerates that lockfile in the same PR when it updates an action. The shared `gha-lint` task, called by `validate.sh`, verifies the lockfile against GitHub.

After manual changes to action references or workflows, regenerate the lockfile with [gh-actions-lock](https://github.com/github/gh-actions-lock) and run `mise run gha-lint` to verify it.
