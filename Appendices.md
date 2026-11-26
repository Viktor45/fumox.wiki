# Appendices

<cite>
**Referenced Files in This Document**   
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [cliff.toml](https://github.com/viktor45/fumox/blob/main/cliff.toml)
- [.github/workflows/ci.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml)
- [.github/workflows/docker.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml)
- [.github/workflows/cleanup-ghcr.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/cleanup-ghcr.yml)
- [.github/workflows/docker-meow.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker-meow.yml)
- [.github/workflows/update-meow.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/update-meow.yml)
- [scripts/image-release.sh](https://github.com/viktor45/fumox/blob/main/scripts/image-release.sh)
- [scripts/release-tags.py](https://github.com/viktor45/fumox/blob/main/scripts/release-tags.py)
- [scripts/make-changelog.py](https://github.com/viktor45/fumox/blob/main/scripts/make-changelog.py)
- [scripts/cleanup-ghcr.sh](https://github.com/viktor45/fumox/blob/main/scripts/cleanup-ghcr.sh)
- [scripts/tests/image-release.test.py](https://github.com/viktor45/fumox/blob/main/scripts/tests/image-release.test.py)
- [scripts/tests/cleanup-ghcr.test.sh](https://github.com/viktor45/fumox/blob/main/scripts/tests/cleanup-ghcr.test.sh)
- [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [crates/fumox-core/examples/repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)
- [crates/fumox-core/tests/migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)
- [crates/fumox-core/migrations/0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)
- [docker/quadlet/fumox.env.example](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.env.example)
- [docker/quadlet/fumox-data.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume)
- [docker/quadlet/fumox-geo.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Version Migration Guide](#version-migration-guide)
3. [Release Engineering Appendix](#release-engineering-appendix)
4. [Operator Checklist](#operator-checklist)
5. [Related Documentation](#related-documentation)

## Introduction
This appendix focuses on long-term operations: upgrading Fumox, producing verified container images, generating and reviewing the release changelog, and running the service reliably under operator care. It is meant to complement the operational chapters in the user guide rather than repeat them.

## Version Migration Guide

### Upgrade Philosophy
Fumox uses `sqlx::migrate!()` with immutable migration files under `crates/fumox-core/migrations`. On startup, both the server and probe connect through a shared SQLite file in WAL mode; one process owns schema migrations while the other performs runtime writes. The default strategy refuses to continue when stored migration checksums disagree with the current build, which prevents silently applying a changed migration after it has already run.

| Situation | Behavior | Operator action |
|---|---|---|
| No new migrations | Normal startup | No action required. |
| New migration appended | Applied by `db::migrate()` | Review changelog and upgrade during a planned window. |
| Stored checksum differs from embedded files | Startup stops with a version mismatch error | Rebuild or correct the source tree, then use the opt-in or the standalone repair utility for comment-only edits. |
| A newer migration is applied but this binary does not embed it | Upgrade fails, cannot downgrade transparently | Run the newer binary that produced the database state, then roll back the image before changing versions again. |

The first migration establishes `sources`, `profiles`, `proxy_source_links`, `proxies`, `probe_results`, `speed_results`, `fetch_log`, and `meta` (see [crates/fumox-core/migrations/0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)). Later migrations add columns, indices, enum-friendly fields, speed traces, access tokens, and related bookkeeping. Treat any change that adds a NOT NULL column without a sensible default, renames a table/column, or drops data as a **breaking migration**.

```mermaid
flowchart TD
    Start(["Upgrade starts"]) --> Pool["Open SQLite pool in WAL mode"]
    Pool --> Migrate{"New migration?"}
    Migrate -->|No| Ready["Ready"]
    Migrate -->|Yes| ChecksumOK{"Checksum matches? "}
    ChecksumOK -->|Yes| Apply["Apply migration"]
    Apply --> Ready
    ChecksumOK -->|No| DefaultPolicy{"Opt-in enabled?"}
    DefaultPolicy -->|No| Refuse["Stop with version mismatch"]
    DefaultPolicy -->|Yes| Repair["Re-stamp metadata checksums only"]
    Repair --> Ready
    Refuse --> Rollback["Use the previously tagged image"]
    Rollback --> Ready
```

**Diagram sources**
- [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [crates/fumox-core/examples/repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)

#### Safe Upgrade Procedure
1. Record the currently running image tag and the checksum of its persistent storage path before starting.
2. Stop writers if possible, especially concurrent probe processes sharing the same SQLite file.
3. If migrating between major versions, test against a backup rather than directly in production.
4. Start the new image and monitor logs for migration application.
5. Verify the expected migrations have been applied and no schema errors appear.
6. Confirm health checks and the admin dashboard can load proxy, profile, source, and timeline data.
7. If checksum mismatches occur, stop the failing instance and follow the rollback section below.

#### Rollback Policy
- **Data:** Keep a read-only snapshot of the active `fumox.db`, `-wal`, and `-shm` files before the upgrade. These are the durable state referenced by the data volume described in the deployment guides.
- **Image:** Tag and retain the previous working image digest. Never overwrite `latest`, semver, series, `main`, or other published tags once deployed.
- **Migration regression:** If the new schema must be rolled back, start the earlier image again using the pre-upgrade snapshot. Because migrations are forward-only, do not attempt manual DDL undo unless you fully understand the schema transition. Prefer rolling back the running image and restoring the snapshot rather than editing SQL files in production.
- **Database downgrades:** Do not point an older binary at a database created by a newer binary. The repair utility explicitly warns that migrations applied by a newer version require the newer build.

```mermaid
sequenceDiagram
    participant Admin as "Operator"
    participant Registry as "Container registry"
    participant Service as "Fumox process"
    participant DB as "SQLite file"

    Admin->>Registry: Pull previous tagged image
    Admin->>Service: Stop service
    Admin->>DB: Snapshot database, -wal, -shm
    Admin->>Registry: Pull new image
    Service->>DB: Connect WAL pool
    Service->>DB: Apply migrations
    alt Checksum mismatch without opt-in
        Service-->>Admin: Startup failure
        Admin->>Registry: Restore previous image
        Admin->>DB: Restore snapshot
    else Success
        Service-->>Admin: Running with new schema
    end
```

**Diagram sources**
- [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [crates/fumox-core/examples/repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)
- [crates/fumox-core/migrations/0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)

#### Checksum Repair Procedures
There are two supported ways to recover from an immaterial checksum difference where all applied DDL already matches the current build:

1. **Opt-in on boot**  
   Enable `[database].allow_checksum_repair` so `db::migrate_with()` re-stamps `_sqlx_migrations.checksum` rows after verifying that all applied migrations are present and none are marked failed. Tests assert the default is `Refuse`, that the breadcrumb records repaired versions, and that refused runs leave the database untouched ([crates/fumox-core/tests/migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)).

2. **Standalone repair utility**  
   Run `cargo run --bin repair_migration_checksums -- <path>` to repair only metadata. The utility:
   - Uses the same connection builder as the server/probe.
   - Verifies every applied migration succeeded.
   - Verifies no newer migrations exist outside the build.
   - Re-stamps checksums via the guarded function in `fumox_core::db`.
   - Attempts a WAL checkpoint so readers without WAL see the repair.
   - Warns when the `-wal` and `-shm` sidecars may need copying if the checkpoint returns busy or fails.

For DDL changes to already-applied migration files, do not rely on checksum repair; create a new migration file instead.

#### Breaking Changes Checklist
When reviewing migration history:

| Change type | Risk | Mitigation |
|---|---|---|
| Added NOT NULL column | Insert or update paths fail | Confirm existing row coverage; provide defaults where possible. |
| Altered enum-like text values | Parsing and queries break | Backfill existing data or keep dual-value compatibility temporarily. |
| Renamed column or table | Application code breaks immediately | Ship code and migration together; deploy atomically if possible. |
| Dropped column or index | Queries fail or performance degrades | Rebuild affected indices; verify queries after restart. |
| Changed `meta` schema | Custom backups/integrations may break | Freeze custom parsers until they accept new keys. |
| Added large index | Slow initial migration | Monitor disk, I/O, and startup time; schedule offline or low-traffic windows. |
| Increased `max_connections` | Memory growth | Plan capacity before enabling. |

#### Related Database Files
- Schema definition: [crates/fumox-core/migrations/0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)
- Connection pooling and migration entry points: [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- Standalone repair tool: [crates/fumox-core/examples/repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)
- Automated safety tests: [crates/fumox-core/tests/migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)
- Quadlet volumes exposing persistent data and GeoLite directories:  
  [docker/quadlet/fumox-data.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume),  
  [docker/quadlet/fumox-geo.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume)

**Section sources**
- [crates/fumox-core/migrations/0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)
- [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [crates/fumox-core/examples/repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)
- [crates/fumox-core/tests/migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)

## Release Engineering Appendix

### Versioning Model
The workspace version lives in the top-level Cargo manifest; the Rust edition target and MSRV also live there. Release tagging uses stable SemVer tags matching `v<major>.<minor>.<patch>` on the default branch.

| Reference | Meaning |
|---|---|
| `vX.Y.Z` | Stable release tag. |
| Semver tag | Published when the trigger commit is the tagged commit and the tag points to a `main` ancestor. |
| Major-minor series tag | Published when the release is the latest within its series. |
| `sha-<shortsha>` | Transient build identity used for candidates and image selection. |
| `latest` | Moved on `main` push or when a newer SemVer tag exists. |
| Branch-tag prefix | Built for non-default branches but kept isolated from release promotion. |

**Section sources**
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [scripts/release-tags.py](https://github.com/viktor45/fumox/blob/main/scripts/release-tags.py)
- [.github/workflows/docker.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml)

### Image Build Pipeline
The Docker workflow publishes per-architecture images by digest into GHCR and merges them into a multi-arch index. Both `fumox` and `fumox-meow` share a candidate → verify → promote flow, but only `fumox` reuses the quality gate.

```mermaid
sequenceDiagram
    participant Git as "GitHub"
    participant CI as "ci.yml"
    participant Docker as "docker.yml"
    participant Builder as "Build matrix"
    participant Artifact as "Digest artifact"
    participant Candidate as "image-release.sh candidate"
    participant Verify as "image-release.sh verify"
    participant Promote as "image-release.sh promote"

    Git->>CI: Push main or pull request
    CI-->>CI: Format, clippy, test, audit, msrv
    Git->>Docker: Push v* tag or dispatch
    Docker->>CI: Invoke quality check
    Docker->>Builder: Build linux/amd64 and linux/arm64
    Builder-->>Artifact: Upload sha256 digest artifact
    Docker->>Candidate: Create candidate index
    Candidate->>Candidate: Attest candidate index
    Docker->>Verify: Validate platforms and attestation
    Verify-->>Docker: Verified index digest
    Docker->>Promote: Promote to release tags
```

**Diagram sources**
- [.github/workflows/ci.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/ci.yml)
- [.github/workflows/docker.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml)
- [.github/workflows/docker-meow.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker-meow.yml)
- [scripts/image-release.sh](https://github.com/viktor45/fumox/blob/main/scripts/image-release.sh)

Key properties verified by integration-style tests:

- Each architecture builds separately and uploads exactly one digest artifact.
- The merge job creates a candidate index, attests it, verifies exactly `linux/amd64` and `linux/arm64`, verifies provenance, then promotes without conditional step logic.
- `docker/metadata-action` is configured with `flavor: latest=false`; `latest` is set explicitly.
- No step emits `DELETE`, so promotion never deletes digests.
- The fumox publish path requires the quality gate; the meow publish path does not rebuild the Rust codebase because it packages a pinned upstream binary.

**Section sources**
- [.github/workflows/docker.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml)
- [.github/workflows/docker-meow.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker-meow.yml)
- [scripts/tests/image-release.test.py](https://github.com/viktor45/fumox/blob/main/scripts/tests/image-release.test.py)

### Changelog Generation
The repository uses git-cliff in `cliff.toml` and post-processes its flat output with `scripts/make-changelog.py`:

1. Developers write conventional commits (`feat`, `fix`, `perf`, `refactor`, `docs`, `manual`).
2. `git cliff --config cliff.toml` produces `YYYY-MM-DD|sha|category|message` lines.
3. `make-changelog.py` groups commits by date, sorts oldest-first, hides `Internal` noise, escapes Markdown link characters, and writes heading sections like `## YYYY-MM-DD · sha-<last-sha-of-batch>`.
4. During publication, these dated sections are reversed newest-first; maintainers rewrite terse subjects into readable bullets while preserving anchors and categories.

Category mapping:

| Commit group | Changelog category |
|---|---|
| `feat` | Added |
| `fix` | Fixed |
| `perf`, `refactor`, `upd` | Changed |
| `docs`, `manual` | Docs |
| Dependency bumps and plain merges | Internal (dropped) |

```mermaid
flowchart TD
    Commits["Git log<br/>conventional commits"] --> Cliff["git-cliff<br/>cliff.toml"]
    Cliff --> Draft["Flat draft lines"]
    Draft --> Script["scripts/make-changelog.py"]
    Script --> Days["One section per day<br/>oldest first"]
    Days --> Edit["Human review<br/>prose bullets"]
    Edit --> CHANGELOG["Changelog file<br/>reverse dated sections"]
```

**Diagram sources**
- [cliff.toml](https://github.com/viktor45/fumox/blob/main/cliff.toml)
- [scripts/make-changelog.py](https://github.com/viktor45/fumox/blob/main/scripts/make-changelog.py)

**Section sources**
- [cliff.toml](https://github.com/viktor45/fumox/blob/main/cliff.toml)
- [scripts/make-changelog.py](https://github.com/viktor45/fumox/blob/main/scripts/make-changelog.py)

### Image Tagging Rules
Published references are defined by docker metadata actions plus explicit conditions:

| Tag kind | Condition |
|---|---|
| `main` | Pushed from `refs/heads/main`. |
| Branch prefix | Non-default branches receive `branch-<name>-...` tags. |
| Semver `X.Y.Z` | `IS_RELEASE=true` on a valid tag pointing to a `main` descendant. |
| Series `X.Y` | `IS_SERIES_LATEST=true` when it is the latest release in that series. |
| `sha-<hash>` | Always built alongside platform digests. |
| `latest` | Updated on `main` or when the new release is the overall latest. |

Tag decisions come from `scripts/release-tags.py`, which reads `GITHUB_EVENT_NAME`, `GITHUB_REF`, and `GITHUB_SHA`, validates that the tag still points to the triggering commit, compares with other published versions, and exports boolean flags consumed by the pipeline.

**Section sources**
- [.github/workflows/docker.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml)
- [scripts/release-tags.py](https://github.com/viktor45/fumox/blob/main/scripts/release-tags.py)

### Image Promotion and Provenance
`scripts/image-release.sh` implements three commands:

| Command | Purpose | Safety guarantees |
|---|---|---|
| `candidate` | Builds a multi-arch index from two uploaded platform digests | Requires exactly two hex digests; records a candidate tag and computed index digest. |
| `verify` | Inspects the candidate index and verifies provenance attestations | Rejects wrong schema, duplicate or extra platforms, unknown platforms, and unverified attestations. |
| `promote` | Copies the verified index digest to requested tags | Fails if an actual promoted tag resolves to a different digest. |

Attestations are pushed twice: against each platform build digest and again against the merged candidate index. Deletion is handled separately by retention automation and is never part of promotion.

**Section sources**
- [scripts/image-release.sh](https://github.com/viktor45/fumox/blob/main/scripts/image-release.sh)
- [.github/workflows/docker.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml)
- [.github/workflows/docker-meow.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker-meow.yml)

### Retention Cleanup
The cleanup workflow runs manually or according to its dispatcher configuration and invokes `scripts/cleanup-ghcr.sh`. By design:

- Only images tagged exclusively with transient `sha-*` names may be deleted when older than the configured retention period.
- Live tags such as `latest`, `main`, and stable SemVer versions are preserved even if old.
- Untagged orphan pruning is disabled by default. When enabled, the script inspects full manifest graphs and protects child manifests, reference subjects, and provenance attestations found through those graphs.
- The API page inventory, manifest validation, owner detection, deletion operation, and manifest inspection each have strict schema checks. Any incomplete response halts deletion for that package rather than proceeding blindly.
- The default dry-run mode forces an operator review before deletions occur.

```mermaid
flowchart TD
    Trigger["Workflow dispatch or input"] --> Args["Parse owner, packages,<br/>retention days, flags"]
    Args --> Inventory["Paginate package versions"]
    Inventory --> ValidSchema{"Valid schema?"}
    ValidSchema -->|No| Abort["Do not delete"]
    ValidSchema -->|Yes| Classify{"Tagged or untagged?"}
    Classify -->|Tagged+live| Keep["Always keep"]
    Classify -->|Tagged+sha-only+old| Candidate["Delete candidate"]
    Classify -->|Untagged+prune-untagged+old| OrphanCheck["Inspect manifest graph"]
    OrphanCheck --> Protected{"Child or attestation?"}
    Protected -->|Yes| Keep
    Protected -->|No| Candidate
    Candidate --> DryRun{"Dry run?"}
    DryRun -->|Yes| Report["Report without deleting"]
    DryRun -->|No| Delete["Delete version"]
```

**Diagram sources**
- [.github/workflows/cleanup-ghcr.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/cleanup-ghcr.yml)
- [scripts/cleanup-ghcr.sh](https://github.com/viktor45/fumox/blob/main/scripts/cleanup-ghcr.sh)

**Section sources**
- [.github/workflows/cleanup-ghcr.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/cleanup-ghcr.yml)
- [scripts/cleanup-ghcr.sh](https://github.com/viktor45/fumox/blob/main/scripts/cleanup-ghcr.sh)
- [scripts/tests/cleanup-ghcr.test.sh](https://github.com/viktor45/fumox/blob/main/scripts/tests/cleanup-ghcr.test.sh)

### Meow-rs Update Automation
A scheduled weekly workflow (Monday 04:17 UTC) or a manual dispatch updates the pinned `meow-rs` binary version, compares current and desired hashes, and opens a reconciliation PR using `scripts/open-meow-pr.sh`. The separate meow packaging workflow takes a tag and two sha256 inputs, validates the version format and hash lengths, downloads and verifies the upstream assets implicitly through the image build, and applies the same candidate/verify/promote provenance flow.

Recommended practice:
- Prefer allowing the automated PR to pin the newest release, unless a security advisory or regressions justify a manual `meow_version`.
- Capture the expected sha256 sums in the environment or branch protection policy.
- Review the generated PR for unexpected changes beyond the asset pins.

**Section sources**
- [.github/workflows/update-meow.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/update-meow.yml)
- [.github/workflows/docker-meow.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker-meow.yml)

## Operator Checklist

### Capacity Planning
- Estimate peak number of proxies across sources and profiles to size `database.max_connections`, cache sizes, and probe concurrency.
- Size the SQLite data volume for the base database plus WAL sidecar files, retention logs, and speed trace rows.
- Size the GeoLite2 volume independently from the SQLite data volume, since geo lookups and geobackfill touch that directory.
- Monitor memory pressure around bulk imports, probe backlogs, and speed measurement pipelines.
- Ensure the container orchestration system keeps the database directory on durable, concurrently mounted storage when running multiple workers sharing the SQLite file.

Relevant configuration surface includes database settings exposed through the container environments documented in the quadlet example, as well as runtime parameters in the core library.

**Section sources**
- [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [docker/quadlet/fumox.env.example](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox.env.example)
- [docker/quadlet/fumox-data.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume)
- [docker/quadlet/fumox-geo.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume)

### Monitoring and SLOs
- Alert on startup failures that mention schema or migration errors; treat them as unrecoverable without a controlled rollback.
- Track database file and WAL/shm sizes over time; rapid WAL growth can indicate stalled readers or heavy probe bursts.
- Watch fetch success rates, parse-error classes, probe result age, and proxy removal rate.
- Monitor GeoLite2 refresh failures and stale country/ASN enrichment counts.
- Observe worker queue backlog and probe concurrency if tuning throughput under workload spikes.

These signals should be correlated with image tags and migration version markers to identify regression boundaries.

[No sources needed since this section provides general guidance]

### Backup and Restore Procedures
Back up the following consistently:

| Asset | Why | Restore rule |
|---|---|---|
| `fumox.db` | Persistent state and schema | Restore only into a compatible Fumox version. |
| `-wal` and `-shm` | WAL-sidecar state at time of backup | Restore together if the database was open; otherwise copy them again after a clean shutdown. |
| GeoLite2 data directory | Source of geographic enrichment | Restore to the volume bound by `fumox-geo.volume`. |
| Container image digest | Immutable reproducible deployment artifact | Pin by `ghcr.io/<repo>:sha-<digest>`. |
| Previous release image | Rollback path | Retain alongside the latest published tag. |

Recommended restore procedure:
1. Stop Fumox and probe processes cleanly to flush WAL state.
2. Copy the active snapshot of the data and Geo directories to a verification destination.
3. Start the target Fumox image in read-only or recovery mode if available, validate import/export endpoints and query responses against the snapshot.
4. Switch traffic to the restored instance after health checks pass.
5. Do not reuse a WAL file against a different database; always pair snapshot files taken together.

**Section sources**
- [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [docker/quadlet/fumox-data.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-data.volume)
- [docker/quadlet/fumox-geo.volume](https://github.com/viktor45/fumox/blob/main/docker/quadlet/fumox-geo.volume)

### Security Review Notes
- The server stores credentials and secrets in the database; ensure the filesystem mount restricts access appropriately and encrypt the underlying storage if required by policy.
- External HTTP clients reach third-party proxy sources and GeoLite2 providers; configure egress filtering and TLS trust anchors per organizational security standards.
- Query parameter handling should not bypass host gating or allow SSRF where outbound requests to internal metadata services are not intended.
- The probe’s SQLite scope is limited by an authorizer to proxy status writes, reducing the blast radius of a compromised probe relative to subscription content.
- Dependabot and CI lint jobs are used in the repository; operators consuming this project should also pin dependencies in their own dependency-update policies.

**Section sources**
- [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [scripts/tests/image-release.test.py](https://github.com/viktor45/fumox/blob/main/scripts/tests/image-release.test.py)

### Compliance Notes Around Third-Party Sources and GeoLite2
- Proxy sources are external and untrusted: sanitize outputs, validate host/port/IP fields, constrain parsing, redact sensitive credential strings, and avoid returning source-provided secrets verbatim to downstream consumers.
- GeoLite2 redistribution is governed by MaxMind’s license and data-use terms; confirm whether downloading, redistributing, or serving enriched data complies with your organization’s compliance requirements.
- Do not assume GeoLite2 results are authoritative; apply appropriate disclaimers in reports and audits that use country/ASN fields populated from the provider.
- Retention limits should consider PII implications tied to IP resolution and enrichment when auditing or exporting logs and historical probe data.

[No sources needed since this section summarizes policy observations without analyzing specific code]

### Related Documentation
- General user and setup guide: [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- Repository overview and quick start: [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- User guide translations and localized materials (when available): linked from the project’s root documentation.
- Migration repair tool usage and safety constraints: [crates/fumox-core/examples/repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)
- Changelog generation and commit conventions: [cliff.toml](https://github.com/viktor45/fumox/blob/main/cliff.toml), [scripts/make-changelog.py](https://github.com/viktor45/fumox/blob/main/scripts/make-changelog.py)
- Image tagging and promotion rules: [scripts/release-tags.py](https://github.com/viktor45/fumox/blob/main/scripts/release-tags.py), [scripts/image-release.sh](https://github.com/viktor45/fumox/blob/main/scripts/image-release.sh), [.github/workflows/docker.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml)

**Section sources**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [cliff.toml](https://github.com/viktor45/fumox/blob/main/cliff.toml)
- [scripts/make-changelog.py](https://github.com/viktor45/fumox/blob/main/scripts/make-changelog.py)
- [scripts/release-tags.py](https://github.com/viktor45/fumox/blob/main/scripts/release-tags.py)
- [scripts/image-release.sh](https://github.com/viktor45/fumox/blob/main/scripts/image-release.sh)
- [.github/workflows/docker.yml](https://github.com/viktor45/fumox/blob/main/.github/workflows/docker.yml)
- [crates/fumox-core/examples/repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)

## Conclusion
Fumox’s maintenance model treats the SQLite schema as immutable migration history, the container index as an attested digest-bound artifact, and operational risk around upgrades, external sources, and geo data as bounded by snapshots, careful rollout, and operator-controlled toggles. Use the version migration safeguards when upgrading, the tagged image digests when deploying or rolling back, and this checklist when planning capacity, monitoring health, preserving backups, and satisfying compliance expectations.