# Release and Contribution Workflow

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [cliff.toml](https://github.com/viktor45/fumox/blob/main/cliff.toml)
- [scripts/make-changelog.py](https://github.com/viktor45/fumox/blob/main/scripts/make-changelog.py)
- [scripts/release-tags.py](https://github.com/viktor45/fumox/blob/main/scripts/release-tags.py)
- [scripts/image-release.sh](https://github.com/viktor45/fumox/blob/main/scripts/image-release.sh)
- [.github/dependabot.yml](https://github.com/viktor45/fumox/blob/main/.github/dependabot.yml)
- [.github/workflows/ci.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml)
- [.github/workflows/docker.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml)
- [.github/pull_request_template.md](https://github.com/viktor45/fumox/blob/main/.github/pull_request_template.md)
- [crates/fumox-core/migrations/0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)
- [crates/fumox-core/src/formats/clash.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs)
- [crates/fumox-core/src/formats/singbox.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/quadlet/fumox.pod](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod)
- [docker/kube/fumox-pod.yaml](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml)
- [locales/en.toml](https://github.com/viktor45/fumox/blob/main/locales/en.toml)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Contributing Changes](#contributing-changes)
4. [Commit Messages and Changelog Conventions](#commit-messages-and-changelog-conventions)
5. [Pull Request Expectations](#pull-request-expectations)
6. [CI Pipeline Expectations](#ci-pipeline-expectations)
7. [Dependency Maintenance and Security Auditing](#dependency-maintenance-and-security-auditing)
8. [Release Lifecycle](#release-lifecycle)
9. [Backward Compatibility Guidelines](#backward-compatibility-guidelines)
10. [Deployment Artifact Update Checklist](#deployment-artifact-update-checklist)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Conclusion](#conclusion)

## Introduction

Fumox is a Rust workspace that fetches proxy lists, refines them in real time, and serves subscriptions through the `fumox-server` crate. Contributors typically work with three application components:

| Component | Purpose |
|-----------|---------|
| `fumox-core` | Shared database models, SQLx migrations, configuration, parsing, export formats, ingestion, and repository logic |
| `fumox-server` | Subscription server and admin web panel |
| `fumox-probe` | Proxy health-check daemon |

The project ships multi-architecture container images for `fumox`, `nginx`, and `meow`. The preferred development entry points are:

- `cargo test`: run tests across the workspace.
- `cargo build`: compile all workspace crates.
- `cargo run -p fumox-server` or `cargo run -p fumox-probe`: start services locally.
- `docker compose up --build`: build and run the container stack from source.
- Podman-based deployment is supported through quadlet units and Kubernetes manifests under `docker/`.

**Section sources**
- [README.md:1-25](https://github.com/viktor45/fumox/blob/main/README.md#L1-L25)

## Project Structure

At the top level, this document is focused on contributor-facing metadata and scripts:

```mermaid
graph TB
    Root["Repository Root"]
    Crates["Crates"]
    Scripts["Operational Scripts"]
    Workflows["GitHub Workflows"]
    Config["Build and Release Configuration"]
    Deploy["Deployment Artifacts"]

    Root --> Crates
    Root --> Scripts
    Root --> Workflows
    Root --> Config
    Root --> Deploy

    Crates --> Core["fumox-core<br/>Migrations, formats, repo, db"]
    Crates --> Server["fumox-server<br/>API, admin, templates, static files"]
    Crates --> Probe["fumox-probe<br/>Proxy probes"]

    Scripts --> Changelog["make-changelog.py"]
    Scripts --> Tags["release-tags.py"]
    Scripts --> Image["image-release.sh"]

    Config --> Cliff["cliff.toml"]
    Config --> Dependabot[".github/dependabot.yml"]

    Deploy --> Compose["docker-compose.yml"]
    Deploy --> Quadlet["docker/quadlet/*"]
    Deploy --> Kube["docker/kube/*.yaml"]
```

The workspace itself is defined in the top-level Cargo manifest and contains:

| Path | Responsibility |
|------|----------------|
| `crates/fumox-core/src/` | Application core: config, database, migration handling, geo enrichment, token handling, repository access, and format exports |
| `crates/fumox-core/migrations/` | SQLx migration files named as `NNNN_description.sql` |
| `crates/fumox-core/examples/` | Utility examples such as repair migration checksums |
| `crates/fumox-server/src/` | Admin API handlers, template contracts, presentation helpers, scheduler, fetcher, pipeline logic, and main entry point |
| `crates/fumox-server/templates/` | Tera HTML templates used by the admin interface |
| `crates/fumox-probe/src/` | Standalone probe binary implementation |

Operational scripts live under `scripts/`:

| Script | Role |
|--------|------|
| `scripts/make-changelog.py` | Converts a git-cliff flat draft into date-sectioned changelog entries |
| `scripts/release-tags.py` | Determines whether a tag qualifies as an official release and which moving tags to apply |
| `scripts/image-release.sh` | Creates, verifies, and promotes multi-platform image index digests |
| `scripts/smoke-up.sh`, `scripts/smoke-down.sh` | Local smoke deployment helpers |
| `scripts/update-meow-pin.sh`, `scripts/open-meow-pr.sh`, `scripts/validate-meow-version.sh` | Manage the external meow-rs proxy kernel pin |
| `scripts/container-smoke.sh`, `scripts/nginx-smoke.sh`, `scripts/meow-controller-smoke.sh`, `scripts/kube-coldstart-smoke.sh` | Deployment smoke checks |
| `scripts/cleanup-ghcr.sh` | Container registry retention helper |
| `scripts/repair-geo-stamps.sh`, `scripts/revive-xhttp-proxies.sh` | Operational maintenance helpers |

GitHub automation is organized under `.github/workflows/`:

| Workflow | Trigger | Primary Purpose |
|----------|---------|-----------------|
| `ci.yml` | Push to `main`, pull requests, workflow dispatch, reusable call | Formatting, clippy, tests, MSRV check, cargo audit, and non-push image builds |
| `docker.yml` | Tag push matching `v*`, workflow dispatch | Build, sign provenance, publish images, compute rolling tags, promote verified indexes |
| `cleanup-ghcr.yml` | Scheduled | Registry cleanup |
| `update-meow.yml` | Scheduled or manual | Propose updates to the meow-rs dependency |

**Diagram sources**
- [Cargo.toml:1-80](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L80)
- [cliff.toml:1-62](https://github.com/viktor45/fumox/blob/main/cliff.toml#L1-L62)
- [scripts/make-changelog.py:1-20](https://github.com/viktor45/fumox/blob/main/scripts/make-changelog.py#L1-L20)
- [scripts/release-tags.py:1-20](https://github.com/viktor45/fumox/blob/main/scripts/release-tags.py#L1-L20)
- [scripts/image-release.sh:1-20](https://github.com/viktor45/fumox/blob/main/scripts/image-release.sh#L1-L20)
- [.github/workflows/ci.yml:1-40](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml#L1-L40)
- [.github/workflows/docker.yml:1-30](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml#L1-L30)

**Section sources**
- [README.md:1-40](https://github.com/viktor45/fumox/blob/main/README.md#L1-L40)

## Contributing Changes

### General Preparation

Before opening a pull request, prepare changes against the `main` branch unless working on a short-lived feature branch. The PR template expects local verification using the same commands CI runs:

| Task | Command |
|------|---------|
| Check formatting | `cargo fmt --check` |
| Run linting with warnings as errors | `cargo clippy --locked --all-targets -- -D warnings` |
| Run tests | `cargo test --locked` |
| Confirm the current Rust minimum supported version compiles | `cargo check --locked --workspace --all-targets` using the `rust-version` declared in the workspace manifest |

The PR checklist also calls out reviewing output for secrets, tokens, SSRF and injection vectors, and validating external input.

### Cargo Workspace Changes

When changing workspace crates:

1. Add or update code only in the relevant crate under `crates/`.
2. Do not mutate shared state without a corresponding model or transaction boundary.
3. Keep imports focused; avoid importing heavy modules inside hot paths if simpler primitives suffice.
4. If you touch `Cargo.toml` or add new crate dependencies, run `cargo build` and `cargo test --locked` before pushing.
5. Avoid updating `Cargo.lock` manually unless a dependency resolution issue requires it; Dependabot handles routine dependency updates.
6. If a breaking change affects exported subscription formats, include migration guidance in the PR description.

### Database Migration Changes

Database schema evolution happens through numbered SQLx migration files under `crates/fumox-core/migrations/`. Before creating or modifying a migration:

- Add a new file named `NNNN_short_description.sql`, with the next available number.
- Write idempotent-friendly SQL where possible: prefer forward-only changes that can be replayed during normal deployments.
- Ensure the migration matches existing `fumox-core` models.
- Test backwards compatibility: old application versions should still be able to read data created by previous schema versions until the older versions are retired.
- If repairing schema state, use the existing example `crates/fumox-core/examples/repair_migration_checksums.rs` rather than hand-editing production databases.
- Document breaking column changes in the PR's "Breaking changes / Migration" section.

A typical safe migration progression is:

```mermaid
flowchart TD
    Start["Identify Schema Need"] --> Plan["Plan Forward-Compatible Change"]
    Plan --> NewMigration["Create NNNN_migration.sql"]
    NewMigration --> ModelMatch["Update Models if Required"]
    ModelMatch --> BackwardsCheck["Verify Old App Can Read New Data"]
    BackwardsCheck --> CodeChange["Write Application Logic Change"]
    CodeChange --> Tests["Add or Update Tests"]
    Tests --> MigrationTest["Run Fumox migrations locally"]
    MigrationTest --> Ready["Open Pull Request"]
```

**Diagram sources**
- [crates/fumox-core/migrations/0001_initial.sql:1-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L1-L20)
- [crates/fumox-core/examples/repair_migration_checksums.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs#L1-L40)

**Section sources**
- [.github/pull_request_template.md:1-44](https://github.com/viktor45/fumox/blob/main/.github/pull_request_template.md#L1-L44)
- [cliff.toml:15-62](https://github.com/viktor45/fumox/blob/main/cliff.toml#L15-L62)
- [scripts/make-changelog.py:1-25](https://github.com/viktor45/fumox/blob/main/scripts/make-changelog.py#L1-L25)

### Templates, Locales, and UI Changes

Templates live under `crates/fumox-server/templates/`, while localized strings are under `locales/`. When editing them:

- Keep partials reusable and clearly scoped.
- If you add a new user-visible string, localize it under the affected language files.
- Preserve Tera variable names used in template contracts.
- Verify the admin UI renders correctly after template edits.
- For breaking UI behavior, explain the migration path in the PR description rather than relying on silent behavioral change.

### Deployment Artifact Changes

Changes affecting deployment should be coordinated with functional changes:

- `docker-compose.yml`: describes the Docker Compose stack used for most local and managed deployments.
- `docker/quadlet/*`: Podman systemd pod, containers, volumes, and environment configuration.
- `docker/kube/*.yaml` and `docker/kube/*.kube`: Kubernetes-oriented manifests.
- Container images for `fumox`, `nginx`, and `meow` are built by GitHub Actions, not by hand.

Only modify these artifacts when their defaults, ports, environment variables, mounts, or image references intentionally change. Include environment variable and configuration differences in the breaking-change notes.

**Section sources**
- [crates/fumox-server/templates/base.html:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/base.html#L1-L40)
- [locales/en.toml:1-40](https://github.com/viktor45/fumox/blob/main/locales/en.toml#L1-L40)
- [docker-compose.yml:1-100](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L100)
- [docker/quadlet/fumox.pod:1-80](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L1-L80)
- [docker/kube/fumox-pod.yaml:1-40](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L1-L40)

## Commit Messages and Changelog Conventions

Fumox uses conventional commits with git-cliff configured by `cliff.toml`. The generated changelog is intended for **rolling image snapshots** (for example `sha-<hash>`) rather than strictly per-user semantic-release milestones.

### Commit Categories

| Prefix | Changelog Section | Meaning |
|--------|-------------------|---------|
| `feat` | Added | New features or capability surface |
| `fix` | Fixed | Bug fixes |
| `perf` | Changed | Performance-related changes |
| `refactor` | Changed | Structural refactorings without behavior change |
| `upd` | Changed | Updates to operational concerns not tied to explicit dependency bumps |
| `docs`, `manual` | Docs | Documentation improvements |
| `build`, `chore(deps)` | Internal (dropped) | Dependency bumps and chore noise |
| `Merge pull request` | Internal (dropped) | Merge noise |
| Plain subjects | Changed | Non-conventional subjects fall back to changed behavior |

The `cliff.toml` parser maps:

- `Added` → new capabilities.
- `Fixed` → corrections.
- `Changed` → performance, refactoring, and general updates.
- `Docs` → documentation.
- `Internal` → dropped because it does not represent a visible shipping change.

**Important:** Some project workflows also generate dependency or bump commit messages in forms like `Bump ... from ... to ...`. These are explicitly filtered out of the shipped changelog.

### Generated Changelog Layout

git-cliff outputs a flat draft consisting of lines containing:

- Date.
- Short commit ID.
- Group category.
- Subject message.

`scripts/make-changelog.py` then:

1. Parses draft lines.
2. Drops `Internal` entries.
3. Groups entries by calendar day.
4. Sorts each group into standard categories: Added, Changed, Removed, Fixed, Security, Docs.
5. Uses the last commit SHA for the day as the section anchor.
6. Outputs oldest-first sections so they can be reversed when placed below an `## Unreleased` block.
7. Warns about unknown categories instead of silently dropping them.

```mermaid
sequenceDiagram
    participant Dev as "Developer"
    participant Git as "Git History"
    participant Cliff as "git-cliff"
    participant Script as "make-changelog.py"
    participant Maint as "Maintainer"
    participant Changelog as "CHANGELOG.md"

    Dev->>Git: Write conventional commits
    Dev->>Cliff: Generate flat draft from cliff.toml
    Cliff-->>Script: Flat date|sha|category|message lines
    Script->>Script: Drop Internal categories
    Script->>Script: Group by day and category
    Script-->>Maint: Dated sections ready for review
    Maint->>Changelog: Reverse sections and refine wording
```

**Diagram sources**
- [cliff.toml:1-62](https://github.com/viktor45/fumox/blob/main/cliff.toml#L1-L62)
- [scripts/make-changelog.py:1-120](https://github.com/viktor45/fumox/blob/main/scripts/make-changelog.py#L1-L120)

### Best Practices for Contributors

- Prefer prefixes aligned with `cliff.toml`: `feat`, `fix`, `perf`, `refactor`, `docs`, `manual`, `upd`.
- Avoid merge noise in subject lines; let GitHub-generated merge commits remain separate.
- Describe subscription-format changes explicitly even if the commit prefix is otherwise ordinary.
- Put pre-release work notes in the manual `## Unreleased` block when writing changelog copy directly, but do not route ongoing WIP through the git-cliff pipeline.
- Dependency bumps are expected to appear as internal changes and should not normally drive end-user changelog content.

**Section sources**
- [cliff.toml:1-62](https://github.com/viktor45/fumox/blob/main/cliff.toml#L1-L62)
- [scripts/make-changelog.py:1-120](https://github.com/viktor45/fumox/blob/main/scripts/make-changelog.py#L1-L120)
- [.github/dependabot.yml:1-147](https://github.com/viktor45/fumox/blob/main/.github/dependabot.yml#L1-L147)

## Pull Request Expectations

The GitHub PR template defines five expectations:

1. **Description of changes**: explain what changed and why.
2. **Type of changes**: select bug fix, new feature, documentation improvement, performance optimization, or another type.
3. **Performance data**: required for performance PRs (latency, throughput, RSS numbers, measurement command, and environment).
4. **Related issues**: reference related issue numbers when applicable.
5. **Breaking changes / Migration**: list renamed environment variables, CLI flag renames, or serialization/export format changes. The default value is `None`.
6. **Checklist**: local formatting, clippy, locked test execution, documentation updates, automated tests, verified behavior, and security review for secrets, input validation, and SSRV/injection risks.

```mermaid
flowchart TD
    Open["Open Pull Request"] --> Fill["Complete Template Sections"]
    Fill --> SelfReview["Self-review Changes"]
    SelfReview --> Tests["Run Local Tests and Lints"]
    Tests --> Docs["Update Documentation When Needed"]
    Docs --> Coverage["Add or Explain Missing Automated Tests"]
    Coverage --> Behavior["Test Locally or in a Verified Environment"]
    Behavior --> Security["Review Secrets, Input Validation, SSRF, Injection"]
    Security --> Submit["Submit Pull Request"]
```

**Diagram sources**
- [.github/pull_request_template.md:1-44](https://github.com/viktor45/fumox/blob/main/.github/pull_request_template.md#L1-L44)

**Section sources**
- [.github/pull_request_template.md:1-44](https://github.com/viktor45/fumox/blob/main/.github/pull_request_template.md#L1-L44)

## CI Pipeline Expectations

The CI workflow has four primary quality jobs plus a gate job:

| Job | Runs On | Responsibilities |
|-----|---------|------------------|
| `check` | Ubuntu 24.04 | Validate YAML/json configurations, install pinned Python tools, format, clippy, tests |
| `msrv` | Ubuntu 24.04 | Build-check with the workspace's declared minimum Rust version |
| `audit` | Ubuntu 24.04 | Install `cargo-audit` and run `cargo audit` |
| `images` | Linux am64/arm64 runners | Build `fumox`, `nginx`, and `meow` without pushing |
| `gate` | Ubuntu 24.04 | Require all jobs to succeed, or be skipped according to inputs |

### Workflow Stages

```mermaid
flowchart TD
    PR["Pull Request or Push"] --> Check["Format + Clippy + Tests"]
    PR --> MSRV["Minimum Rust Version Check"]
    PR --> Audit["Cargo Audit"]
    PR --> Images["Multi-Arch Image Build"]
    Check --> Gate["CI Gate"]
    MSRV --> Gate
    Audit --> Gate
    Images --> Gate
    Gate --> Success{"All Required Jobs Succeeded?"}
    Success -->|Yes| Allow["PR Approved by CI"]
    Success -->|No| Block["PR Blocked"]
```

### CI Rules That Matter to Contributors

- All jobs are pinned to exact action versions via commit SHAs.
- `cargo test --locked` means dependency changes must not rely on implicit resolver drift; changes should produce deterministic lock-files.
- `cargo clippy --locked --all-targets -- -D warnings` means no warnings at the workspace level.
- `cargo fmt --check` requires consistent Rust formatting.
- `cargo audit` enforces vulnerability scanning as part of quality gates.
- Image building is skipped in reusable-call scenarios only when `skip_image_builds` is true; normally both amd64 and arm64 builds participate.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Check : "formatting"
    Running --> MSRV : "minimum rust"
    Running --> Audit : "cargo audit"
    Running --> Images : "docker build"
    Check --> Gate
    MSRV --> Gate
    Audit --> Gate
    Images --> Gate
    Gate --> Passed : "all success or expected skip"
    Gate --> Failed : "any required job failed"
    Passed --> [*]
    Failed --> [*]
```

**Diagram sources**
- [.github/workflows/ci.yml:1-153](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml#L1-L153)

**Section sources**
- [.github/workflows/ci.yml:1-153](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml#L1-L153)

## Dependency Maintenance and Security Auditing

### Dependabot Strategy

Dependabot is configured to produce grouped, weekly dependency updates across:

| Ecosystem | Scope | Notes |
|-----------|-------|-------|
| Pip | `.github` | CI Python toolchain |
| GitHub Actions | Top-level | Action pins resolved to SHAs; one PR for the action set |
| Cargo | Workspace root | Grouped as one Rust dependency batch |
| Docker | Root, `docker/nginx`, `docker/meow` | Base image digest tracking |

Key rules:

- Dependency PRs use the `build(deps):` commit prefix, which `cliff.toml` drops from changelogs.
- Cooldown days are applied to reduce churn for retracted or superseded releases.
- Major/minor/patch intervals have graduated cooldown values for Cargo updates.
- The `dtolnay/rust-toolchain` action is ignored because its pin tracks the stable branch rather than a tagged release.
- Some updates are deliberately handled outside Dependabot:
  - The meow-rs release pin (version plus two archive checksums).
  - The `cargo-chef` release pin and checksums in the Dockerfile.
  - Dockerfile frontend directive `# syntax=...@sha256:...`.
  - Explicit CLI pins for `actionlint` and `cargo-audit`.

```mermaid
flowchart TD
    Dependabot["Dependabot Runs"] --> Group["Group Dependencies by Ecosystem"]
    Group --> Draft["Draft PR With Commit Message"]
    Draft --> SkipCheck{"Dropped By Cliff?"}
    SkipCheck -->|build/chore deps| ChangelogSkip["Not Shipped in Changelog"]
    SkipCheck -->|Other| Normal["Processed Normally"]
    Dependabot --> ManualMeow["Manual Meow Pin Update"]
    Dependabot --> ManualDocker["Manual Dockerfile Directive Update"]
    Dependabot --> ManualTools["Manual CI Tool Pins"]
```

**Diagram sources**
- [.github/dependabot.yml:1-147](https://github.com/viktor45/fumox/blob/main/.github/dependabot.yml#L1-L147)
- [cliff.toml:30-62](https://github.com/viktor45/fumox/blob/main/cliff.toml#L30-L62)

**Section sources**
- [.github/dependabot.yml:1-147](https://github.com/viktor45/fumox/blob/main/.github/dependabot.yml#L1-L147)

### Security Auditing and `.cargo/audit.toml`

Security auditing is performed in CI using `cargo-audit`. Findings must be triaged and linked to the workspace's audit configuration:

1. Investigate any advisory raised by `cargo audit`.
2. Determine whether the vulnerability applies to build-time vs runtime dependencies.
3. Prefer upgrading to a patched dependency through Dependabot when feasible.
4. Apply targeted exclusions only when a finding is invalid, unfixable at the current Rust edition, or temporarily unavoidable due to a pinned transitive dependency. Such exclusions belong in `.cargo/audit.toml`.
5. Document the rationale alongside any audit configuration change.
6. Verify that subsequent CI passes again after remediation.

Because the audit job is mandatory, a failing `cargo audit` blocks the PR or push.

**Section sources**
- [.github/workflows/ci.yml:76-116](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml#L76-L116)

## Release Lifecycle

This project maintains two surfaces:

- **Rolling snapshot changelog** for image-sha batches.
- **Semantic-version tags** that govern container image promotion through the release tagging script.

### Tag Semantics

`scripts/release-tags.py` recognizes stable semantic version tags matching `v<major>.<minor>.<patch>`:

| Environment Flag | Meaning |
|------------------|---------|
| `IS_RELEASE=true` | Tag is on `origin/main` and points at the expected triggering commit |
| `IS_LATEST=true` | Tag equals the maximum released version seen among eligible tags |
| `IS_SERIES_LATEST=true` | Tag equals the latest version within its major.minor series |

The script validates:

- The event is a push.
- The reference starts with `refs/tags/`.
- The tag matches semantic version syntax.
- The target commit is reachable from `origin/main`.
- The tag commit SHA matches the trigger SHA.
- Existing tags are scanned to determine whether the candidate is the latest or series-latest.

```mermaid
sequenceDiagram
    participant Developer as "Maintainer"
    participant Git as "git"
    participant Script as "release-tags.py"
    participant DockerWorkflow as "docker.yml merge job"
    participant Registry as "ghcr.io"

    Developer->>Git: Push v<major>.<minor>.<patch> tag
    Git->>DockerWorkflow: Trigger docker.yml on tag
    DockerWorkflow->>Script: Evaluate release flags
    Script->>DockerWorkflow: IS_RELEASE / IS_LATEST / IS_SERIES_LATEST
    DockerWorkflow->>Registry: Publish semantic, series, sha, and latest tags
```

**Diagram sources**
- [scripts/release-tags.py:1-48](https://github.com/viktor45/fumox/blob/main/scripts/release-tags.py#L1-L48)
- [.github/workflows/docker.yml:116-180](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml#L116-L180)

### Container Image Builds

`.github/workflows/docker.yml` runs the following steps:

1. Reuse `ci.yml` for quality checks without image builds.
2. Build platform-specific images (`linux/amd64` and `linux/arm64`).
3. Push build artifacts by digest.
4. Annotate build provenance using actions/attest-build-provenance.
5. Export per-platform digests as workflow artifacts.
6. Compute tags through `scripts/release-tags.py`.
7. Create a candidate index combining both platforms.
8. Attest and verify the candidate index.
9. Promote the verified index with the computed tags.

The resulting image metadata includes:

- `sha-<short-commit>` for every pushed reference.
- `latest` for main branches and the latest semantic release.
- `main` when pushed to the main branch.
- `branch-*` tags for non-main branch builds.
- Semantic version tags (`vX.Y.Z`) for qualifying release tags.
- Series tags (`X.Y`) when the release is the latest within its series.

```mermaid
flowchart TD
    TagPush["Tag push matching v*"] --> Quality["Reused CI quality checks"]
    Quality --> BuildAMD["Build linux/amd64 image"]
    Quality --> BuildARM["Build linux/arm64 image"]
    BuildAMD --> DigestAMD["Export amd64 digest"]
    BuildARM --> DigestARM["Export arm64 digest"]
    DigestAMD --> Provenance["Sign build provenance"]
    DigestARM --> Provenance
    Provenance --> MergeJob["Merge/promotion job"]
    MergeJob --> Flags["Run release-tags.py"]
    Flags --> Candidate["Create multi-platform candidate index"]
    Candidate --> Verify["Verify candidate + provenance"]
    Verify --> Promote["Promote verified index with tags"]
```

**Diagram sources**
- [.github/workflows/docker.yml:1-180](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml#L1-L180)
- [scripts/image-release.sh:1-54](https://github.com/viktor45/fumox/blob/main/scripts/image-release.sh#L1-L54)

**Section sources**
- [scripts/release-tags.py:1-48](https://github.com/viktor45/fumox/blob/main/scripts/release-tags.py#L1-L48)
- [.github/workflows/docker.yml:1-180](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml#L1-L180)

### Publishing Candidates, Verification, and Promotion

`scripts/image-release.sh` supports three modes:

| Mode | Requirements | Purpose |
|------|-------------|---------|
| `candidate` | `IMAGE`, `DIGEST_DIR` containing exactly two 64-character hex digests | Merges two platform digests into a single manifest with a `-candidate-<run-id>-<attempt>` suffix |
| `verify` | `IMAGE`, `INDEX_DIGEST`, `GH_TOKEN`, `DIGEST_DIR` | Inspects the index for valid architecture entries, ignores attestation manifests, and verifies OCI attestations through `gh attestation verify` |
| `promote` | `IMAGE`, `INDEX_DIGEST`, multiline `TAGS` | Creates final tags from the verified index digest and validates the actual digest for each tag |

```mermaid
flowchart TD
    Start(["Script Entry"]) --> Mode{"Mode"}
    Mode -->|candidate| Candidate["Read two platform digests<br/>Create candidate index"]
    Mode -->|verify| Verify["Validate manifest structure<br/>Verify attestations"]
    Mode -->|promote| Promote["Apply published tags<br/>Verify each tag digest"]
    Candidate --> Output["Write GITHUB_OUTPUT digest"]
    Verify --> Next["Proceed to promotion"]
    Promote --> End(["Exit"])
```

**Diagram sources**
- [scripts/image-release.sh:1-54](https://github.com/viktor45/fumox/blob/main/scripts/image-release.sh#L1-L54)

**Section sources**
- [scripts/image-release.sh:1-54](https://github.com/viktor45/fumox/blob/main/scripts/image-release.sh#L1-L54)

## Backward Compatibility Guidelines

### SQLx Migrations

SQLx migrations are deployed incrementally. Treat every migration as part of a compatibility contract:

- New columns should accept NULL defaults or provide sensible defaults unless they must always be present after deployment.
- New table additions should be readable by older application versions that do not reference them.
- Column renames should follow a deprecation phase where both the old and new names coexist briefly.
- Index or partition changes should be compatible with concurrent readers.
- If a migration alters foreign keys, confirm referential integrity constraints before promoting.

When in doubt, prefer additive changes first, then remove legacy fields only after confirmed rollout of all dependent application versions.

### Breaking API Changes in Subscription Exports

Subscription export formats live in `crates/fumox-core/src/formats/`. Examples include Clash and Sing Box formats. Breaking changes here affect downstream clients consuming `/sub/{id}` endpoints.

Guidelines:

- Treat subscription serialization as a public contract.
- Prefer format versions, optional fields, or dual-output strategies for breaking transitions.
- Document format differences alongside the PR, including example behaviors rather than exposing full serialized payloads unnecessarily.
- Coordinate breaking subscription-format changes with changelog entries in the human-reviewed draft, because users may match behavior rather than commit SHA.
- Use the PR template’s breaking-change section whenever subscription output changes.

```mermaid
flowchart TD
    FormatNeed["Subscription Format Change"] --> Impact["Assess Breaking vs Compatible"]
    Impact --> Compatible["Compatible?"]
    Compatible -->|Yes| AddField["Add Optional Field"]
    Compatible -->|No| BreakChange["Design Migration Step"]
    AddField --> ClientTest["Test Client Consumption"]
    BreakChange --> DualOrVersion["Use Version or Dual Output"]
    DualOrVersion --> ClientTest
    ClientTest --> Docs["Document Change"]
    Docs --> Deploy["Deploy Gradually"]
```

**Diagram sources**
- [crates/fumox-core/src/formats/clash.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs#L1-L80)
- [crates/fumox-core/src/formats/singbox.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs#L1-L80)
- [.github/pull_request_template.md:25-35](https://github.com/viktor45/fumox/blob/main/.github/pull_request_template.md#L25-L35)

**Section sources**
- [crates/fumox-core/src/formats/clash.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs#L1-L80)
- [crates/fumox-core/src/formats/singbox.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs#L1-L80)
- [.github/pull_request_template.md:25-35](https://github.com/viktor45/fumox/blob/main/.github/pull_request_template.md#L25-L35)

### Deprecation Notices

Deprecations should be gradual:

1. Add the deprecated behavior alongside the new behavior where feasible.
2. Log warnings through the application logging layer when deprecated usage is observed.
3. Update documentation to direct users toward the replacement.
4. Retire the deprecated behavior only after confirming the old usage path is no longer needed by active deployments.
5. Record removal in the changelog and, where relevant, mark the commit as `break` in the subject if adopting broader conventions beyond those currently parsed by `cliff.toml`.

[No sources needed since this section provides general compatibility guidance grounded in repository patterns already cited above]

## Deployment Artifact Update Checklist

When releasing changes that reach production, verify these areas:

| Area | What to Review |
|------|---------------|
| `docker-compose.yml` | Ports, images, env variables, mounted volumes, service order, and proxy configuration |
| `docker/quadlet/*` | Pod definition, container specs, volume definitions, and environment examples |
| `docker/kube/*.yaml` and `*.kube` | Pod specifications, volumes, and service exposure |
| Container images | Confirmed built, signed, attested, and promoted by `docker.yml` |
| External pins | meow-rs pin and Dockerfile directives updated only through supported workflows or deliberate manual steps |
| Changelog | Rolling snapshot sections reviewed through `make-changelog.py` |
| Breaking changes | Migration notes added for subscription formats, environment variables, or configuration keys |

```mermaid
flowchart TD
    Ready["Release Candidate Ready"] --> Compose["Confirm docker-compose.yml"]
    Compose --> Quadlet["Confirm quadlet units"]
    Quadlet --> Kube["Confirm Kubernetes manifests"]
    Kube --> Images["Confirm CI-built images and attestations"]
    Images --> RollbackPlan["Define Rollback Plan"]
    RollbackPlan --> Promote["Promote Verified Index"]
    Promote --> Monitor["Monitor Services After Deployment"]
```

**Diagram sources**
- [docker-compose.yml:1-100](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L100)
- [docker/quadlet/fumox.pod:1-80](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L1-L80)
- [docker/kube/fumox-pod.yaml:1-40](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L1-L40)
- [.github/workflows/docker.yml:98-180](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml#L98-L180)

**Section sources**
- [docker-compose.yml:1-100](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L100)
- [docker/quadlet/fumox.pod:1-80](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.pod#L1-L80)
- [docker/kube/fumox-pod.yaml:1-40](https://github.com/viktor45/fumox/blob/main/docker/kube/fumox-pod.yaml#L1-L40)
- [.github/workflows/docker.yml:98-180](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml#L98-L180)

## Troubleshooting Guide

### CI Formatting Fails

If `cargo fmt --check` fails, run formatter changes locally before pushing:

```bash
cargo fmt
```

### Clippy Fails With Warnings

CI treats warnings as errors. Fix reported diagnostics rather than adding blanket allow directives unless the diagnostic is genuinely spurious.

```bash
cargo clippy --locked --all-targets -- -D warnings
```

### Tests Fail Without Lock-File Changes

If `cargo test --locked` fails after pulling, do not edit `Cargo.lock` manually. Update dependencies through Dependabot or deliberate maintainer actions and let the resolver produce the canonical lock-file state.

### `cargo audit` Fails

1. Copy the advisory identifier from the audit report.
2. Decide whether to upgrade, exclude conditionally, or wait for upstream.
3. If excluding, record the reason in `.cargo/audit.toml`.
4. Rerun the audit locally: `cargo audit`.
5. Ensure CI passes before merging.

### Image Build Fails Only on One Platform

Inspect the failing runner platform (amd64 or arm64). The CI matrix builds independently per platform, and promotion requires both digests.

```bash
docker buildx build --platform linux/amd64,linux/arm64 .
```

### Candidate Index Cannot Be Verified

Verify that:

- Exactly two platform digests exist under `DIGEST_DIR`.
- The digests are 64-character hexadecimal SHA-256 values.
- `GITHUB_SHA` and image metadata are available.
- Attestations were pushed successfully.

### Changelog Looks Out of Order

Remember that git-cliff generates oldest-first and `make-changelog.py` groups by date oldest-first. When integrating into `CHANGELOG.md`, reverse dated sections to put newest batches above earlier ones.

### Dependabot PR Is Not Updated

Dependabot groups ecosystem updates and applies cooldown periods. A previously opened or superseded update may be suppressed temporarily, but security updates continue arriving immediately.

### Meow Pin Is Not Updated Automatically

The meow-rs dependency pin is deliberately excluded from Dependabot. Use `scripts/update-meow-pin.sh`, open the suggested PR, and validate the resulting images.

**Section sources**
- [.github/workflows/ci.yml:28-153](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml#L28-L153)
- [scripts/image-release.sh:8-54](https://github.com/viktor45/fumox/blob/main/scripts/image-release.sh#L8-L54)
- [scripts/make-changelog.py:39-120](https://github.com/viktor45/fumox/blob/main/scripts/make-changelog.py#L39-L120)
- [.github/dependabot.yml:1-147](https://github.com/viktor45/fumox/blob/main/.github/dependabot.yml#L1-L147)

## Conclusion

Fumox’s contribution and release workflow combines clear conventional-commits semantics, automated CI checks, structured changelog generation, and a carefully controlled image publication process. Contributors should prioritize:

- Deterministic, locked Cargo workspace changes.
- Idempotent and backward-compatible database migrations.
- Conservative breaking changes in subscription export formats.
- Accurate changelog categorization through conventional prefixes.
- Security review for secrets, input validation, SSRF, and dependency advisories.
- Coordination between application changes and deployment artifacts.

The repository’s scripts and workflows together ensure that every produced artifact is reproducible, verifiable, and traceable back to the commits and dependents that shaped it.