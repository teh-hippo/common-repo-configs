# common-repo-configs

Repository-agnostic configuration presets and reusable workflows.  Consumer identities and project-specific exceptions belong in caller inputs or local configuration,
not shared conditions or consumer-specific examples.
Shared policy defaults apply uniformly to every consumer.

This repo lints itself (`lint.yml`: actionlint + zizmor; `renovate-validate.yml`: preset validation) and `main` requires the `lint` check. Releases are cut automatically by release-please (`release.yml`) as immutable semver tags — see [Versioning / pinning](#versioning--pinning).

## Renovate

Each managed repository extends the base preset directly. All rules live in `renovate/default.json5`.

### Per-repo file

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>teh-hippo/common-repo-configs//renovate/default.json5"]
}
```

### Policy summary

- Built on `config:best-practices`, `:enableVulnerabilityAlertsWithLabel`, `:semanticCommits`, `:rebaseStalePrs`.
- Renovate-managed automerge enabled. Renovate merges on its next hosted run once every check is green. GitHub native auto-merge is deliberately not used: it gates only on the required checks, and several repositories require a subset of their CI, so it can merge before the real tests finish.
- Security vulnerabilities are raised immediately, ungrouped, and merged as soon as CI passes.
- Routine minor, patch, digest and pin updates are batched into one PR every Monday before 6am and auto-merge on green CI. Majors get their own PRs so a breaking upgrade cannot stall the batch.
- Forks are processed (`forkProcessing: enabled`).
- Lockfile maintenance runs weekly (Monday before 6am) and auto-merges — the autonomous path that clears transitive-only (lockfile) CVEs. Dependabot alerts flag them sooner.
- Release-cutting updates (runtime deps and reusable-workflow deps) stay ungrouped and land as soon as they pass the soak.
- OSV vulnerability alerts enabled to broaden coverage beyond GHSA.
- 3-day release-age soak on routine updates (mitigates supply-chain attacks and quickly-unpublished releases). Vulnerability PRs bypass the soak.
- Pin and digest updates also bypass the soak: they carry no new source, and a rebuilt tag would otherwise re-pin a fresh digest and reset the age clock indefinitely.
- Lock-file maintenance bypasses the soak too. A relock has no single release behind it, so it carries no release timestamp, and since Renovate 42 a missing timestamp counts as "not yet aged" — leaving the `renovate/stability-days` check pending forever and blocking the merge permanently.
- Replacements bypass the soak for the same reason: they carry no release timestamp either ([renovate#39400](https://github.com/renovatebot/renovate/issues/39400)). The carve-out inherited from `config:best-practices` only covers npm, so it is restated here for every ecosystem.
- Dependency Dashboard issue disabled. Config errors surface via the Mend web UI.
- Automerge uses each repo's configured merge method (managed repos are rebase-first).

### Dependency update ownership

Renovate owns routine and vulnerability-remediation pull requests for repositories that extend the shared preset.  Dependabot alerts remain enabled as an independent
advisory source.  Dependabot automated security-update pull requests are disabled only after active Renovate coverage is verified for every detected dependency
manager.

A dynamic Dependabot workflow registration does not establish that Dependabot updates are configured.  Manager extraction and successful Renovate operation provide
the required evidence.

### Semantic commit policy

| Source | Commit type | Triggers a release? |
| --- | --- | --- |
| Runtime dep update (`dependencies`, `peerDependencies`, etc.) | `fix(deps)` | Yes |
| Dev/test/build tooling update | `chore(deps)` | No |
| GitHub Actions update | `chore(deps)` | No |
| Dependency update in `mdbook.yml`, `rust-release.yml`, or `security-audit.yml` | `fix(deps)` | Yes |
| Vulnerability fix in a runtime dep | `fix(deps)` | Yes |
| Vulnerability fix in a dev dep or Action | `chore(deps)` | No (merge is the fix) |

## CodeQL

CodeQL runs through GitHub [code scanning default setup](https://docs.github.com/en/code-security/code-scanning/enabling-code-scanning/configuring-default-setup-for-code-scanning), enabled per repository under **Settings > Code security > Code scanning**. There is no workflow file to maintain or pin: GitHub auto-detects the languages (including Actions), runs analysis on push to the default branch and on a weekly schedule, and manages the CodeQL version itself.

Default setup and an advanced CodeQL workflow cannot coexist, so managed repositories carry no `codeql.yml` caller. Rust analysis is included now that CodeQL Rust support is GA.

## Repository health policy

Health is assessed against current repository state and the contract implied by the repository's role.  Controls and documentation are required when they protect an
operational path or provide information that a maintainer, contributor, user, or security reporter needs.

### Governance

- Every active default branch must block deletion and non-fast-forward updates.
- Required status checks must be live pull-request checks with stable names and successful current evidence.
- Executable, releasable, shared-automation, and production repositories may require stronger controls where side-effect-free validation and repository impact justify
  them.
- Strict branch freshness, administrator enforcement, conversation resolution, and approval counts are explicit higher-impact policy choices, not universal health
  requirements.
- Effective controls must be read from branch-protection or ruleset details.  A list endpoint alone does not prove that a branch is protected.

### Documentation

Documentation requirements follow visibility, distribution, support, legal reuse, and review routing rather than a filename count.

- Public executable or distributed projects must provide a confidential vulnerability-reporting path.
- Support and contribution guidance may remain in the README when separate documents would not improve routing or clarity.
- A licence is selected only when the owner has decided the intended reuse or redistribution terms.
- CODEOWNERS is required only when ownership routing or code-owner review has an operational purpose.
- Private single-owner notes and configuration repositories do not require separate community files without a role-specific need.

### Health evidence

- Low commit frequency or elapsed pull-request age is not unhealthy unless a repository-owned policy defines a breached threshold and the work blocks normal operation.
- Default-branch CI is assessed at the current default revision, separately from checks that correctly reject a proposed pull request.
- A registered workflow whose file is absent from the default branch is historical and non-executable, not an unknown scheduled operation.
- A later successful equivalent operation supersedes an earlier transient failure.  Schedule-specific evidence remains necessary when scheduled event behaviour differs
  from manual or push execution.
- Scheduled maintenance, releases, and deployments are assessed against each repository's declared cadence and delivery contract.

## Reusable workflows

The shared `workflow_call` workflows below (`ha-prerelease`, `release-please`, `security-audit`, `mdbook`, `rust-release`) let repos run identical release, audit, and docs jobs. Each consuming repo keeps its own config and triggers; the shared workflow holds the steps.

### `ha-prerelease.yml`

Builds `<domain>.zip`, its SHA-256 checksum and `<domain>.build.json` from an exact 40-character commit SHA.
The commit must be reachable from the selected branch.  Run repository checks against that same SHA before packaging.

HACS ZIP releases need this configuration in `hacs.json`:

```json
{
  "zip_release": true,
  "filename": "example.zip",
  "hide_default_branch": true
}
```

Publication rejects missing or mismatched ZIP metadata.  Hide the default branch because it has no release asset.
Use a `workflow_dispatch` caller with these inputs and a released shared-workflow pin:

```yaml
jobs:
  prerelease:
    permissions:
      contents: write
    uses: teh-hippo/common-repo-configs/.github/workflows/ha-prerelease.yml@<sha>  # <release>
    with:
      integration: example
      target_sha: ${{ inputs.target_sha }}
      version: ${{ inputs.version }}
      publish: ${{ inputs.publish }}
      release_notes: ${{ inputs.release_notes }}
```

The caller needs `contents: write` even for package-only runs because the reusable workflow declares an optional publisher.
The build job itself receives read-only access.

`publish: false` uploads artifacts only.  `publish: true` requires approved `release_notes`.
Stable versions such as `3.0.0` become the latest release; versions such as `3.0.0-rc.1.capabilities` become prereleases without changing `latest`.
Publication verifies lightweight or annotated tags against the exact build commit and never replaces an existing release or moves a tag.
The packaged prerelease manifest uses `3.0.0rc1`; the full suffix stays in the release tag and build metadata.  Source versions remain unchanged.

For generated assets, set `make_target: package` and any required `node_version_file` or `mise_install_args`.
The Makefile builds the ZIP; the shared workflow verifies it against the generated runtime files.
The workflow installs `uv` without selecting Python.  Each consumer owns its interpreter selection in `.python-version` and supported range in `pyproject.toml`;
the shared workflow does not override those declarations with `UV_PYTHON`.

Stable and prerelease Makefile builds cache uv dependency downloads and source-built wheels by default.
Set `cache_dependencies: false` to disable both restoration and saving for a cold build.
The cache excludes virtual environments, generated assets and release archives.  Clean generation, locked dependency installation and archive verification still run.
CI pruning retains source-built wheels while discarding downloaded wheels that are inexpensive to retrieve again.
The shared `uv-v2` cache identity includes the actual runner image OS, architecture, resolved Python version and SOABI, plus the root dependency declarations.
The compatible restore prefix excludes the dependency hash, so project-version-only changes can reuse native wheels from validation or earlier packaging.
uv still selects locked versions and compatible wheels; a changed interpreter/ABI uses a different prefix.
Python resolution follows the caller's existing project policy even without an optional `.python-version` file.
Consumers should pin Python for reproducible builds.
Validation can use the same key and prefix with `uv.lock`, `pyproject.toml`, `uv.toml` and `.python-version`.
Use `uv cache prune --ci` before saving to retain expensive source-built wheels, not cheap downloaded wheels.
Stamping the integration manifest does not change the dependency cache key.

GitHub scopes cache access by workflow ref, with default-branch caches also available to other branches.
Selected-branch builds can populate that branch's cache; they do not populate a default-branch cache unless run on that branch.
Only run this workflow against trusted consumer code: a cache namespace or matching lockfile is not authentication for cached executable dependencies.
The build job remains read-only and the publisher does not restore dependency caches.
Cache misses are supported and may require rebuilding native dependencies.  Compare cold and warm build-only runs before claiming a performance improvement.

Stable callers must create their version commit/tag without publishing a GitHub release first, for example with Python Semantic Release's
`vcs_release: false`.  Pass its commit SHA, version and generated `release_notes` to this workflow with `publish: true`.
GitHub CLI keeps the release in draft while uploading all three verified assets, then publishes it.  Failed packaging or uploads cannot expose an empty release.
Retry failed jobs rather than rerunning version creation.  Every release declaring ZIP downloads needs its named ZIP asset.

Install updates through HACS; copying files directly bypasses its recorded version and restart-required status.
For automation, `selected_tag: null` means the default/latest selection; resolve it through `available_version` before downloading.
After downloading, verify `installed_version` and restart-required status, not merely the selected version.
An update to an already loaded integration still needs a manual HA restart to activate.

Packaging regressions: `uv run --no-project python -m unittest discover -s tests -v`.

## Copilot setup steps

`.github/workflows/copilot-setup-steps.yml` preinstalls the Copilot cloud agent's environment. It cannot be a `workflow_call` caller, because the agent reads the literal steps out of the file, so each repo carries its own copy and this section is the shared policy.

The agent runs these steps whenever it starts a task, regardless of triggers. The `push` and `pull_request` triggers exist only so a change to the file is validated in CI, so they should stay as narrow as possible:

- **Never list lockfiles or manifests in `paths`.** Renovate rewrites `bun.lock`, `package.json`, `Cargo.lock` and `Cargo.toml` on nearly every dependency PR, which fires this workflow on each one. The repo's own CI already installs or compiles from those files, so validating them here is pure duplication.
- **Scope `push` to the default branch.** Renovate pushes its branches into the same repo, so an unscoped `push` trigger runs the workflow twice for one commit, once as `push` and once as `pull_request`.
- **Set a `concurrency` group** so superseded pull request runs are cancelled.

```yaml
on:
  workflow_dispatch:
  push:
    branches: [<default>]
    paths:
      - .github/copilot/settings.json
      - .github/workflows/copilot-setup-steps.yml
      - .mise.toml
  pull_request:
    paths:
      - .github/copilot/settings.json
      - .github/workflows/copilot-setup-steps.yml
      - .mise.toml

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

Keep `.mise.toml` and `.github/copilot/settings.json` in `paths`. Both change the toolchain the agent depends on, and both change rarely.

The job must stay named `copilot-setup-steps`, and only `steps`, `permissions`, `runs-on`, `services`, `snapshot` and `timeout-minutes` are honoured. Everything else is ignored by the agent.

## Copilot CLI plugins

The plugins under `plugins/` provide shared language server definitions. Enable the plugins needed by a repository with `.github/copilot/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "teh-hippo": {
      "source": {
        "source": "github",
        "repo": "teh-hippo/common-repo-configs"
      }
    }
  },
  "enabledPlugins": {
    "project-rust-lsp@teh-hippo": true,
    "project-svelte-lsp@teh-hippo": true,
    "project-typescript-javascript-lsp@teh-hippo": true
  }
}
```

Each project-scoped plugin launches its server through `mise exec`, so the
consuming repository owns the executable version in its root `.mise.toml`:

| Plugin | Required project tools | Required project dependencies |
| --- | --- | --- |
| `project-rust-lsp` | `rust-analyzer` | A Cargo project |
| `project-svelte-lsp` | `npm:svelte-language-server` | `svelte` and `typescript` |
| `project-typescript-javascript-lsp` | `npm:typescript-language-server` | `typescript` |

Run `mise install` after cloning. A repository that enables one of these plugins
must also run `jdx/mise-action` in `.github/workflows/copilot-setup-steps.yml`,
then install its language-native dependencies before the cloud agent starts.

Generic HTML, CSS, JSON, YAML and Markdown plugins are intentionally not
provided. Current consumers cover those files with project-native checks, so
shared servers would only create unused tool requirements. Biome is also not
part of an LSP launch contract.

### Versioning / pinning

Releases are cut by [release-please](https://github.com/googleapis/release-please) as immutable semver tags (`v2.0.0`, `v2.1.0`, …) from the Conventional Commits merged here; the old moving `v1`/`v2` tags are retired. Callers pin the exact commit with the release in a trailing comment, e.g. `@<sha>  # v2.0.2`. Renovate's github-actions manager tracks the release and advances both the SHA and the comment on its own, so a `feat:`/`fix:` merged here reaches consumers as an auto-merged Renovate PR. The SHA-plus-version-comment form is required — a bare `@main` or `@v2` pin defeats SHA-pin enforcement and Renovate tracking.

### `release-please.yml`

Runs [release-please](https://github.com/googleapis/release-please) and auto-merges the
release PR. All semantics come from the consuming repo's `release-please-config.json` and
`.release-please-manifest.json`.

```yaml
name: Release Please
on:
  push:
    branches: [<default>]
jobs:
  release-please:
    uses: teh-hippo/common-repo-configs/.github/workflows/release-please.yml@<sha>  # v2.0.2
    secrets:
      RELEASE_TOKEN: ${{ secrets.RELEASE_TOKEN }}
```

Prerequisites in the consuming repo:

- A `RELEASE_TOKEN` repo secret holding a PAT with **Contents: read/write** and
  **Pull requests: read/write**. A PAT (not the default `GITHUB_TOKEN`) is required so the
  release tag triggers the repo's downstream release workflow.
- For the auto-merge step to succeed, enable **Allow auto-merge** in repo settings and add a
  ruleset/branch protection on the default branch with at least one required status check
  (auto-merge needs something to wait on).

### `security-audit.yml`

Runs `cargo audit` directly (no third-party action; the `rustsec/audit-check` wrapper kept lagging GitHub's Node-runtime deprecations) and fails the run on an advisory. Pass `working-directory` when the crate is not at the repo root.

```yaml
name: Security Audit
on:
  push:
    branches: [<default>]
    paths: ["<crate-dir>/**"]
  schedule:
    - cron: "0 6 * * 1"
jobs:
  audit:
    uses: teh-hippo/common-repo-configs/.github/workflows/security-audit.yml@<sha>  # v2.0.2
    permissions:
      contents: read
      issues: write
      checks: write
    with:
      working-directory: <crate-dir>   # omit for a crate at the repo root
```

### `mdbook.yml`

Builds an [mdBook](https://rust-lang.github.io/mdBook/) and deploys it to GitHub Pages. The
consuming repo owns its triggers and grants the Pages permissions; the shared workflow
installs mdBook, runs `mdbook build`, and publishes the result. Set `path` when `book.toml`
is not at the repo root.

| Input | Default | Description |
| --- | --- | --- |
| `path` | `.` | Directory containing `book.toml`. The built site is taken from `<path>/book`. |

```yaml
name: Docs
on:
  push:
    branches: [<default>]
    paths:
      - "docs/**"
      - ".github/workflows/docs.yml"
  workflow_dispatch:
jobs:
  docs:
    uses: teh-hippo/common-repo-configs/.github/workflows/mdbook.yml@<sha>  # v2.0.2
    permissions:
      pages: write
      id-token: write
      contents: read
    with:
      path: docs
```

Prerequisite in the consuming repo:

- Set **Settings > Pages > Build and deployment > Source** to **GitHub Actions**. Without
  this the deploy step cannot publish.

### `rust-release.yml`

Builds cross-platform release binaries, attaches them to the tag's GitHub release with
SHA-256 checksums and build provenance, and optionally publishes crates to crates.io. The
consuming repo triggers it on a version tag and grants the release and OIDC permissions; the
target list, binary name, and crate publish order arrive as inputs. Publishing uses the
crates.io Trusted Publisher flow, so no registry token is stored.

| Input | Default | Description |
| --- | --- | --- |
| `binary-name` | (required) | Binary to build and package. Passed to `cargo --bin`, so a package name that differs from the binary still works. |
| `targets` | x86_64-linux (musl, cargo), aarch64-linux (musl, cross), x86_64-windows (MSVC, cargo) | JSON-array string consumed as the build matrix. Each entry is an object: `target` (Rust triple), `os` (runner label), `build-tool` (`cargo` or `cross`), `label`, and optional `rustflags`. |
| `publish-crates` | `[]` | JSON-array string of crate names to `cargo publish` in order (dependencies first). The empty array skips publishing. |
| `archive-prefix` | `""` | Archive filename prefix. Falls back to `binary-name` when empty. |

```yaml
name: Release
on:
  push:
    tags: ["v*"]
jobs:
  release:
    uses: teh-hippo/common-repo-configs/.github/workflows/rust-release.yml@<sha>  # v2.0.2
    permissions:
      contents: write
      id-token: write
      attestations: write
    with:
      binary-name: <bin>
      publish-crates: '["crate-a","crate-b"]'   # omit to build binaries only
```

Prerequisites in the consuming repo:

- The tag (for example `v1.2.3`) must match the first `version` in `Cargo.toml`; the build
  fails fast on a mismatch.
- To publish, configure a crates.io **Trusted Publisher** for each crate whose OIDC
  `job_workflow_ref` matches this reusable workflow
  (`teh-hippo/common-repo-configs/.github/workflows/rust-release.yml@<ref>`) with the
  environment set to `crates-io`. Leave `publish-crates` as `[]` to build binaries only.
