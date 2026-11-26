# Migration History and Evolution

<cite>
**Referenced Files in This Document **
- [0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)
- [0002_probe_requests.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql)
- [0003_profile_countries.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0003_profile_countries.sql)
- [0004_source_ip_family.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0004_source_ip_family.sql)
- [0005_ladder.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql)
- [0006_t2_recency.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0006_t2_recency.sql)
- [0007_t2_block_t1_after_t2_fail.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0007_t2_block_t1_after_t2_fail.sql)
- [0008_proxies_updated_at_index.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0008_proxies_updated_at_index.sql)
- [0009_fetch_log_duration.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0009_fetch_log_duration.sql)
- [0010_proxies_raw_path.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0010_proxies_raw_path.sql)
- [0011_t2_unverified_kind.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0011_t2_unverified_kind.sql)
- [0012_proxies_geo_attempts.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql)
- [0012_proxies_geo_attempts.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql)
- [0013_backfill_last_t2_failed_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0013_backfill_last_t2_failed_at.sql)
- [0014_proxies_last_t2_checked_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0014_proxies_last_t2_checked_at.sql)
- [0015_sources_last_attempt_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0015_sources_last_attempt_at.sql)
- [0016_fetch_log_attempts.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0016_fetch_log_attempts.sql)
- [0017_fetch_log_failure_indexes.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0017_fetch_log_failure_indexes.sql)
- [0018_proxies_port_check.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql)
- [0019_sources_access_token.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql)
- [0020_fetch_log_keyset_index.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0020_fetch_log_keyset_index.sql)
- [0021_profiles_include_unknown_country.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0021_profiles_include_unknown_country.sql)
- [0022_proxies_speed_trace.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql)
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)
- [migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Migration Timeline](#migration-timeline)
6. [Database Schema Model](#database-schema-model)
7. [Dependency Analysis](#dependency-analysis)
8. [Performance Considerations](#performance-considerations)
9. [Troubleshooting Guide](#troubleshooting-guide)
10. [Conclusion](#conclusion)
11. [Appendices](#appendices)

## Introduction
This document traces Fumox’s SQLite schema evolution from `0001_initial.sql` through `0022_proxies_speed_trace.sql`. Rather than quoting SQL, it groups changes by business problem: subscription management, proxy health probing, quarantine recovery, geographic enrichment, fetching durability, source access controls, profile filtering behavior, and speed measurement. It also explains how sqlx orders migrations, validates their checksums, and what operators should do when the applied schema drifts from the embedded migration set.

The repository uses a single shared WAL-mode SQLite file for both `fumox-server` (subscription configuration, fetch pipeline, admin state) and `fumox-probe` (proxy connectivity testing). Migrations run in a transaction per statement group unless explicitly marked otherwise; one migration rebuilds the `proxies` table to add a port CHECK constraint because SQLite cannot alter constraints on an existing column.

## Project Structure
Fumox’s migration history lives under `crates/fumox-core/migrations/`. Each numbered `.sql` file represents one ordered change. The runtime migration and connection logic lives in `src/db.rs`, while the repair utility and its tests live under examples and tests respectively.

```mermaid
graph TB
    A["Migration Files<br/>crates/fumox-core/migrations/*.sql"] --> B["Migrator"]
    C["Application Startup<br/>server / probe"] --> B
    B --> D["SQLite Pool<br/>WAL, foreign_keys=ON,<br/>busy_timeout"]
    E["Repair Utility<br/>repair_migration_checksums.rs"] --> D
    F["Repair Tests<br/>tests/migration_repair.rs"] --> D
```

**Diagram sources**
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)
- [migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)

**Section sources**
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)
- [migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)

## Core Components
Several tables are repeatedly mutated or referenced across migrations:

| Table | Purpose | Evolving Role |
|---|---|---|
| `sources` | Subscription endpoints and their processing rules | Added IPv4/IPv6 fetching family and optional public endpoint token. |
| `profiles` | Named combinations of sources with output format selection | Gained per-profile country filtering, unknown-country inclusion, and legacy protocol support. |
| `profile_sources` | Many-to-many mapping from profile to source. | Stable linking table; primary driver for merged subscription rows. |
| `proxies` | Deduplicated normalized proxy entries | Accumulated lifecycle columns, indexes, geo fields, speed and Cloudflare trace data. |
| `probe_results` | Health-history journal written by probe | Extended with T1/T2/T2-unverified/speed kinds and indexed partial slices. |
| `probe_requests` | Priority queue for new unknown proxies | Self-cleaning queue that keeps probe load bounded at ingestion time. |
| `speed_results` | Detailed per-measurement results | Later denormalized onto the proxy row; retained as append-only history. |
| `fetch_log` | Per-source fetch outcome journal | Grew timing, retry count, failure-focused indexes, and keyset pagination. |
| `meta` | Service-level key-value metadata | Holds migration-repair breadcrumbs. |

Key concepts:

- Proxy status includes `unknown`, `alive`, `quarantine`, and `removed`.
- Probing has two observable phases: T1 (`tcp` or `tls` reachability), and T2 (`t2` real tunnel check via `meow-rs`, plus `t2_unverified` when the tunnel engine produced no verdict).
- Query parameters can become recognized (`params`) or pass-through (`unknown_params`).
- Geo information is server-enriched (`geo_*`); egress information about the proxy’s exit address is separate (`egress_*`).

**Section sources**
- [0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)
- [0002_probe_requests.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql)
- [0022_proxies_speed_trace.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql)

## Architecture Overview
The migration pathway runs through the sqlx migrator:

```mermaid
sequenceDiagram
    participant Admin as "Operator"
    participant Server as "Application Process"
    participant DB as "SQLite Pool"
    participant Migrator as "sqlx Migrator"
    participant Repair as "repair_migration_checksums.rs"
    participant Test as "migration_repair.rs"

    Admin->>Server: "Start application"
    Server->>DB: "connect_pool / connect_probe_pool"
    Server->>Migrator: "run(embedded migrations)"
    Migrator->>DB: "validate _sqlx_migrations"
    DB-->>Migrator: "applied versions and checksums"
    alt "Checksum mismatch"
        Migrator-->>Server: "VersionMismatch"
        Server->>Admin: "Refuse startup"
        Admin->>Repair: "Run checksum repair"
        Repair->>DB: "re-stamp checksums"
        Repair-->>Admin: "report repaired versions"
    end
    alt "Opt-in configured"
        Server->>DB: "migrate_with(Allow)"
        DB-->>Server: "success"
    end
    Admin->>Test: "Verify expected behavior"
```

**Diagram sources**
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)
- [migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)

**Section sources**
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)

## Migration Timeline

### Group 1: Initial Data Model and Probing Foundations

#### `0001_initial.sql`: Core tables
- Target tables: `sources`, `profiles`, `profile_sources`, `proxies`, `proxy_source_links`, `probe_results`, `speed_results`, `fetch_log`, `meta`.
- New columns and constraints introduced the full base: proxy identity, scheme, credentials, URI parameters, geo fields, probe lifecycle times, indexing by status/host+port/scheme/country, and initial speed columns on the proxy row.
- Backward compatibility: this is the first version; all later fields were added by later migrations.
- Operators: this build creates a fresh database only if none exists elsewhere in the same deployment path.

#### `0002_probe_requests.sql`: Probe enqueueing model
- Target table: `probe_requests`.
- Business reason: avoid scanning the entire proxy pool for newly ingested unknown proxies. The server enqueues them at ingestion time with a bounded limit; the probe drains newest-first, falling back to random sampling.
- Backward compatibility: rows are deleted automatically when the linked proxy is dropped.

**Section sources**
- [0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)
- [0002_probe_requests.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql)

### Group 2: Profile Filtering, Source Transport Tuning, and Quarantine Ladder

#### `0003_profile_countries.sql`: Profile country filter
- Modified table: `profiles`.
- New column: `countries` holding a JSON array of ISO 3166-1 alpha-2 codes. NULL or empty means no filtering; when present, proxies without a determined `geo_country` are excluded by default.
- Backward compatibility: NULL defaults to historical “no filtering”. Existing profiles keep their current behavior until edited.

#### `0004_source_ip_family.sql`: Source IP protocol family override
- Modified table: `sources`.
- New column: `ip_family`; NULL inherits deployment default, `any` allows dual-stack behavior, `ipv4` or `ipv6` restricts connections strictly.
- Backward compatibility: NULL restores prior global behavior.

#### `0005_ladder.sql`: Ladder-based proxy recovery
- Modified tables: `proxies`.
- New columns: `ladder_at`, `ladder_step`; removed fixed columns `second_chance_at`, `recheck_15m_at`, `recheck_30m_at`, `recheck_1h_at`.
- Business reason: move from four hard-coded recheck timestamps to a configurable ladder of delays controlled externally. Step 0 is the second chance; steps 1..N represent subsequent retries.
- Backfill: every non-NULL old column maps to one `(ladder_at, ladder_step)` pair before being dropped. Exactly one could be non-NULL at a time.
- New index: composite index on `(status, ladder_at)` keeping quarantine-ladder scans efficient.
- Fallback note: after restart, applications must read `ladder_step` and `ladder_at`; the old step-specific columns no longer exist.

**Section sources**
- [0003_profile_countries.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0003_profile_countries.sql)
- [0004_source_ip_family.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0004_source_ip_family.sql)
- [0005_ladder.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql)

### Group 3: T2 Recency, T2 Failure Suppression, and Index Performance

#### `0006_t2_recency.sql`: T2 attempt recency index
- New index: partial index on `probe_results(proxy_id, checked_at)` where `probe_kind = 't2'`.
- Business reason: replace random ordering so a large pool stops leaving proxies without verified tunnels for long periods. Unchecked proxies come first; oldest last T2 attempt follows.

#### `0007_t2_block_t1_after_t2_fail.sql`: T1 suppression after T2 failure
- Modified table: `proxies`.
- New column: `last_t2_failed_at`; nullable marker meaning “no recent T2 failure”.
- New index: `idx_proxies_t2_block`.
- Behavior: once the latest T2 attempt fails, proxy T1 checks are skipped until a successful T2 clears it. The T2 recency batch is therefore the only escape path back to normal operation.

#### `0008_proxies_updated_at_index.sql`: Proxy list pagination performance
- New index: descending composite index on `proxies(updated_at DESC, id DESC)`.
- Business reason: administrative listing and pagination previously scanned the full table. This is also the first migration whose cost scales with the size of `proxies`.

```mermaid
flowchart TD
    Start(["Probe T2 candidate selection"]) --> CheckT2["Has recent failed T2?"]
    CheckT2 -->|Yes| BlockT1["Skip T1 channel"]
    CheckT2 -->|No| AllowT1["Normal T1 sampling"]
    AllowT1 --> NextCycle["Continue cycling"]
    BlockT1 --> T2Retry["Schedule next T2 attempt"]
    T2Retry --> Successful{"Next T2 successful?"}
    Successful -->|Yes| ClearBlock["Clear last_t2_failed_at"]
    ClearBlock --> AllowT1
    Successful -->|No| BlockT1
```

**Diagram sources**
- [0007_t2_block_t1_after_t2_fail.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0007_t2_block_t1_after_t2_fail.sql)
- [0006_t2_recency.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0006_t2_recency.sql)

**Section sources**
- [0006_t2_recency.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0006_t2_recency.sql)
- [0007_t2_block_t1_after_t2_fail.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0007_t2_block_t1_after_t2_fail.sql)
- [0008_proxies_updated_at_index.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0008_proxies_updated_at_index.sql)

### Group 4: Fetch Durability, URI Path Preservation, and T2 Kind Coverage

#### `0009_fetch_log_duration.sql`: Fetch duration field
- Modified table: `fetch_log`.
- New column: `duration_ms`, representing wall-clock time from start of fetch including retries and backoff.
- Backward compatibility: older log rows have NULL; operator views must tolerate absent measurements.

#### `0010_proxies_raw_path.sql`: Preserve parsed URI path segment
- Modified table: `proxies`.
- New column: `raw_path TEXT`.
- Business reason: previous deployments stored the model’s raw path but lacked the backing column, causing subscription rebuilds to drop the URI path segment. For example, `trojan://…/ws` became `trojan://…`, changing the client-side endpoint.
- Compatibility: pre-migration rows contain NULL; post-insertion rows carry either a true path or an empty string for URIs without one.

#### `0011_t2_unverified_kind.sql`: Treat unverified T2 attempts as attempts
- Modified index: `idx_probe_t2_last`.
- Change: replaced old partial index with one covering both `t2` and `t2_unverified`.
- Business reason: when the tunnel engine never produced a verdict, the proxy still needed to stay out of the probe-recency head. Without widening the index, those rows remained candidates forever.

**Section sources**
- [0009_fetch_log_duration.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0009_fetch_log_duration.sql)
- [0010_proxies_raw_path.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0010_proxies_raw_path.sql)
- [0011_t2_unverified_kind.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0011_t2_unverified_kind.sql)

### Group 5: Geo Backfill Hygiene and Explicit Backfills

#### `0012_proxies_geo_attempts.sql`: Prevent hopeless hosts from starving new rows
- Modified table: `proxies`.
- New columns: `geo_attempts`, `last_geo_attempt_at`.
- New index: `idx_proxies_geo_attempt`.
- Business reason: a stale or missing GeoIP database made some hosts permanently unmatched. Without a marker, every backfill pass retried them and consumed budget reserved for never-attempted rows. Now recently attempted hosts are temporarily skipped.
- Compatibility: zero consecutive failures and NULL last attempt time mean “never tried yet”.

#### `0013_backfill_last_t2_failed_at.sql`: Correct T1 block semantics for existing databases
- Backfill migration: updates `proxies.last_t2_failed_at` based on the most recent T2-related history entry.
- Business reason: `0007` created a column that looked like “no T2 failure” for every pre-existing proxy, so the T1 query continued serving known untunnellable proxies. This migration reads the actual latest T2-related attempt and sets the blocker accordingly.
- Compatibility note: NULL remains meaningful for three cases: never had T2 history, latest T2 was successful, or history was trimmed before migration visibility.

```mermaid
flowchart TD
    Start(["Run backfill for T2 failure stamp"]) --> FindLatest["For each proxy, find latest T2-related attempt"]
    FindLatest --> LastAttempt{"Latest attempt failed?"}
    LastAttempt -->|Yes| MarkFailed["Set last_t2_failed_at = timestamp"]
    LastAttempt -->|No| KeepNull["Leave as NULL"]
    MarkFailed --> Done(["Backfill complete"])
    KeepNull --> Done
```

**Diagram sources**
- [0013_backfill_last_t2_failed_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0013_backfill_last_t2_failed_at.sql)

**Section sources**
- [0012_proxies_geo_attempts.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql)
- [0013_backfill_last_t2_failed_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0013_backfill_last_t2_failed_at.sql)

### Group 6: Denormalization, Attempt Stamps, and Fetch Journal Improvements

#### `0014_proxies_last_t2_checked_at.sql`: Denormalize T2 recency
- Modified table: `proxies`.
- New column: `last_t2_checked_at`; persisted even after journal trimming so trimmed proxies do not look untested again.
- New index: `idx_proxies_last_t2_checked_at(last_t2_checked_at, id)`.
- Business reason: moves from a correlated MAX over `probe_results` to a directly readable property, reducing probe candidate-scanning cost.

#### `0015_sources_last_attempt_at.sql`: Visible last-fetch moment
- Modified table: `sources`.
- New column: `last_attempt_at`, updated by both success and failure outcomes.
- Difference from existing `last_fetched_at`: the latter tracks only successful fetches; this new column gives operators a fresher operational signal.

#### `0016_fetch_log_attempts.sql`: Retry count alongside duration
- Modified table: `fetch_log`.
- New column: `attempts INTEGER`; NULL for historic rows.
- Business reason: distinguishes one very slow upstream request from many fast-but-retried ones.

#### `0017_fetch_log_failure_indexes.sql`: Faster failure browsing
- New indexes:
  - Partial index for failures: `fetch_log(fetched_at)` where `ok = 0`.
  - Error-class index: `fetch_log(error_class, fetched_at)`.
- Rationale: the admin failure views scan by time; partial and class indexes prevent full-table scans over mostly-successful journal rows.

**Section sources**
- [0014_proxies_last_t2_checked_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0014_proxies_last_t2_checked_at.sql)
- [0015_sources_last_attempt_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0015_sources_last_attempt_at.sql)
- [0016_fetch_log_attempts.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0016_fetch_log_attempts.sql)
- [0017_fetch_log_failure_indexes.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0017_fetch_log_failure_indexes.sql)

### Group 7: Port Constraint Rebuild, Source Access Tokens, Pagination Index Upgrade, and Unknown-Country Inclusion

#### `0018_proxies_port_check.sql`: Enforce valid dialable ports
- Rebuilt table: `proxies_new` copies only rows with a valid port range, then replaces `proxies`.
- Constraint: new `CHECK (port BETWEEN 1 AND 65535)`.
- Transaction control: explicitly marks `-- no-transaction`, manually controls `PRAGMA foreign_keys`, recreates child relationships defensively, and rebuilds every index.
- Deletion policy: invalid `proxies` rows are removed along with orphaned children from `proxy_source_links`, `probe_results`, `speed_results`, and `probe_requests`.
- Rollback safety: a mid-rebuild crash rolls back; a post-commit replay is harmless due to `IF EXISTS` guards and the restricted copy predicate.

#### `0019_sources_access_token.sql`: Secure source public endpoint
- Modified table: `sources`.
- New column: `access_token`, storing a hash rather than plaintext.
- Compatibility: legacy plain-text values continue verifying against the hasher until they are refreshed into hashed form.

#### `0020_fetch_log_keyset_index.sql`: Keyset pagination index
- New index: `idx_fetch_time_id ON fetch_log(fetched_at, id)`.
- Removed index: `idx_fetch_time`; replaced because keyset pagination requires both components of the sort key.
- Business reason: fetch-journal screens now use stable cursor pagination instead of `LIMIT/OFFSET`.

#### `0021_profiles_include_unknown_country.sql`: Unknown-country subscription behavior
- Modified table: `profiles`.
- New column: `include_unknown_country INTEGER NOT NULL DEFAULT 0`.
- Business reason: previously, the option existed only in the model/document formats. Importing `true` silently dropped at persistence time. This makes the flag visible to the database layer.
- Default: disabled, preserving historical behavior where unspecified country proxies remain filtered out when `countries` is configured.

**Section sources**
- [0018_proxies_port_check.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql)
- [0019_sources_access_token.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql)
- [0020_fetch_log_keyset_index.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0020_fetch_log_keyset_index.sql)
- [0021_profiles_include_unknown_country.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0021_profiles_include_unknown_country.sql)

### Group 8: Speed Measurement and Egress Trace

#### `0022_proxies_speed_trace.sql`: Probe speed and Cloudflare trace fields
- Modified table: `proxies`.
- New columns:
  - `speed_at`: when the last speed measurement occurred.
  - `egress_ip`, `cf_colo`, `cf_loc`, `cf_warp`: selected Cloudflare `/cdn-cgi/trace` fields.
  - `trace_json`: remaining trace fields as JSON.
  - `egress_country`, `egress_asn`, `egress_asn_org`: server-side GeoIP backfill for the egress IP.
  - `egress_geo_attempts`, `last_egress_geo_attempt_at`: GeoIP backfill hygiene following the `0012` pattern.
- New indexes:
  - `idx_proxies_speed` on `speed_mbps`.
  - `idx_proxies_egress_country` on `egress_country`.
  - `idx_proxies_colo` on `cf_colo`.
- Backward compatibility: all new probe-driven fields are nullable; a proxy with no measurement remains unaffected by filters.
- Separation of responsibility: the probe writes measurable fields; GeoIP facts for egress addresses are backfilled by the server and must not pass through the probe’s narrow authorizer.

**Section sources**
- [0022_proxies_speed_trace.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql)

## Database Schema Model
The central entities evolve together. The diagram below summarizes the final relationships reached through `0022`:

```mermaid
erDiagram
  SOURCES {
    text id PK
    text slug UK
    text name
    text url
    integer enabled
    text encoding
    text input_format
    text protocols
    integer cache_ttl_seconds
    text tags
    text pipeline
    text headers
    integer created_at
    integer updated_at
    integer last_fetched_at
    text last_error
    text error_class
    text ip_family
    text last_attempt_at
    text access_token
  }

  PROFILES {
    text id PK
    text slug UK
    text access_token
    text name
    text output_format
    text pipeline
    integer enabled
    integer created_at
    integer updated_at
    text countries
    integer include_unknown_country
  }

  PROFILE_SOURCES {
    text profile_id FK
    text source_id FK
    integer position
  }

  PROXIES {
    integer id PK
    text fingerprint UK
    text scheme
    text name
    text host
    integer port
    text credential
    text params
    text unknown_params
    text raw_line
    text geo_country
    text geo_city
    text geo_asn
    text resolved_ip
    text status
    integer fail_count
    integer last_checked_at
    integer last_alive_at
    integer quarantined_at
    integer removed_at
    integer latency_ms
    real speed_mbps
    integer created_at
    integer updated_at
    integer ladder_at
    integer ladder_step
    integer last_t2_failed_at
    text raw_path
    integer geo_attempts
    integer last_geo_attempt_at
    integer last_t2_checked_at
    integer speed_at
    text egress_ip
    text cf_colo
    text cf_loc
    text cf_warp
    text trace_json
    text egress_country
    text egress_asn
    text egress_asn_org
    integer egress_geo_attempts
    integer last_egress_geo_attempt_at
  }

  PROXY_SOURCE_LINKS {
    integer proxy_id FK
    text source_id FK
    integer seen_at
  }

  PROBE_RESULTS {
    integer id PK
    integer proxy_id FK
    integer checked_at
    integer ok
    integer latency_ms
    text error
    text probe_kind
  }

  SPEED_RESULTS {
    integer id PK
    integer proxy_id FK
    integer measured_at
    integer latency_ms
    integer jitter_ms
    real loss_pct
    real download_mbps
    real upload_mbps
    text tool
  }

  FETCH_LOG {
    integer id PK
    text source_id FK
    integer fetched_at
    integer ok
    integer http_status
    integer bytes
    integer proxies_found
    text error
    text error_class
    integer duration_ms
    integer attempts
  }

  META {
    text key PK
    text value
  }

  PROFILES ||--o{ PROFILE_SOURCES : contains
  SOURCES ||--o{ PROFILE_SOURCES : feeds
  PROXIES ||--o{ PROXY_SOURCE_LINKS : belongs_to
  PROXIES ||--o{ PROBE_RESULTS : probed_by
  PROXIES ||--o{ SPEED_RESULTS : measured_by
  SOURCES ||--o{ FETCH_LOG : generates
```

**Diagram sources**
- [0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)
- [0002_probe_requests.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql)
- [0005_ladder.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql)
- [0007_t2_block_t1_after_t2_fail.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0007_t2_block_t1_after_t2_fail.sql)
- [0009_fetch_log_duration.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0009_fetch_log_duration.sql)
- [0010_proxies_raw_path.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0010_proxies_raw_path.sql)
- [0012_proxies_geo_attempts.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql)
- [0016_fetch_log_attempts.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0016_fetch_log_attempts.sql)
- [0019_sources_access_token.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql)
- [0021_profiles_include_unknown_country.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0021_profiles_include_unknown_country.sql)
- [0022_proxies_speed_trace.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql)

## Dependency Analysis
The migration order is not merely chronological by filename; it encodes explicit data dependencies:

| Migration | Depends On | Relationship |
|---|---|---|
| `0002` | `0001` | Adds probe requests referencing `proxies.id`. |
| `0003` | `0001` | Extends `profiles`; relies on existing subscription rendering. |
| `0004` | `0001` | Extends `sources`; extends existing fetch and header model. |
| `0005` | `0001` | Mutates `proxies` lifecycle fields, mapping them into `ladder_at`/`ladder_step`. |
| `0006` | `0001` | Extends `probe_results` index and querying strategy. |
| `0007` | `0001` | Requires existing `last_t2_failed_at` absence contract. |
| `0008` | `0001` | Performance-only extension. |
| `0011` | `0006` | Widens the T2 slice to include `t2_unverified`. |
| `0012` | `0001` | Adds backfill hygiene to `proxies`. |
| `0013` | `0007` | Repairs the semantic gap left by the preceding migration. |
| `0014` | `0013` | Further depends on existing T2 history semantics. |
| `0015` | `0001` | Operates independently on `sources`. |
| `0016` | `0009` | Complements `duration_ms` with a retry-count counterpart. |
| `0017` | `0001`, `0016` | Adds secondary journal indexes. |
| `0018` | All earlier `proxies` extensions | Rebuilds `proxies` and preserves every prior column except port validation. |
| `0019` | Independent on `sources`. |
| `0020` | Independent on `fetch_log`. |
| `0021` | Independent on `profiles`. |
| `0022` | `0001` + speed pipeline expectations | Uses `speed_mbps` reserved since `0001`. |

```mermaid
graph LR
    I["0001"] --> P2["0002"]
    I --> P3["0003"]
    I --> P4["0004"]
    I --> P5["0005"]
    I --> P6["0006"]
    I --> P7["0007"]
    I --> P8["0008"]
    P6 --> P11["0011"]
    I --> P12["0012"]
    P7 --> P13["0013"]
    P13 --> P14["0014"]
    I --> P15["0015"]
    P9["0009"] --> P16["0016"]
    I --> P17["0017"]
    P12 --> P18["0018"]
    P18 --> P22["0022"]
    I --> P19["0019"]
    I --> P20["0020"]
    I --> P21["0021"]
```

**Diagram sources**
- [0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)
- [0005_ladder.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql)
- [0013_backfill_last_t2_failed_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0013_backfill_last_t2_failed_at.sql)
- [0018_proxies_port_check.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql)

**Section sources**
- [0005_ladder.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql)
- [0013_backfill_last_t2_failed_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0013_backfill_last_t2_failed_at.sql)
- [0018_proxies_port_check.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql)

## Performance Considerations
- `0008` was the first migration with cost proportional to `proxies`. Because sqlx holds a write transaction for its statements, the probe waits for server readiness rather than starting concurrently.
- Partial indexes limit growth cost: `t2` and failure-oriented indexes cover a small subset of rows.
- The keyset index upgrade for `fetch_log` removes duplicate ordering indexes to avoid redundant write amplification.
- Geo and egress backfill bookkeeping prevents hopeless hosts from consuming every backfill cycle.
- The `0018` table rebuild reconstructs all indices; during that transaction the schema migration may hold locks across several statements.
- `speed_mbps`, `egress_country`, and `cf_colo` receive new indexes tuned for administrator filters and pipeline sorting.

[No sources needed since this section aggregates performance themes already analyzed above]

## Troubleshooting Guide

### Migration Ordering and Checksum Validation
- sqlx embeds SHA-384 checksums of every migration file. If a migrated database later sees a different checksum, it raises a `VersionMismatch` error.
- Default behavior: refuse to start and report that a new migration file is needed.
- Opt-in mode: if `[database].allow_checksum_repair` is enabled, the migration path re-stamps only the stored checksums and leaves schema rows unchanged.

```mermaid
flowchart TD
    A["Application calls migrate()"] --> B["_sqlx_migrations has version N?"]
    B -->|No| Apply["Apply and store checksum for version N"]
    B -->|Yes| Compare["Compare stored SHA-384 with embedded file SHA-384"]
    Compare -->|Match| Continue["Continue with next version"]
    Compare -->|Mismatch| Policy{"Check repair policy"}
    Policy -->|Refuse| Fail["Error: VersionMismatch"]
    Policy -->|Allow| Repair["Re-stamp checksums only"]
    Repair --> Continue
```

**Diagram sources**
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)

**Section sources**
- [repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)
- [migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)

### When Applied and Actual Schemas Diverge
Possible divergences and their meanings:

| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| `VersionMismatch` or “previously applied but modified” | A migration file changed after a prior successful apply. | Stop writers, inspect the exact changed files, and decide between comment-only repair via `repair_migration_checksums.rs` or a proper new migration for DDL changes. |
| Migration stopped midway | Partially applied transaction or process interruption. | Inspect `_sqlx_migrations` for dirty rows. Do not blindly re-run repair; restore from backup unless confident about the dirty state. |
| Rows missing after migration | Voluntary cleanup or deletion performed by a migration (e.g., invalid proxy ports). | Accept as intended for safe-destructive migrations such as `0018`. Verify with a pre-upgrade backup. |
| Application starts but schema looks old | Operator downgraded to a build that does not embed newer migrations. | Restart using the original version or re-apply newer migrations by upgrading the binary. |

### Recovery Procedure Using the Repair Utility
Prerequisites:
- A working copy of the same repository containing the exact migration files that produced the error.
- The SQLite database path (defaults to `fumox.db` from the default configuration, but can be supplied as an argument).
- No other process writing the SQLite database while the utility runs.

Safe usage flow:
1. Stop application writers. For production services, stop both `fumox-server` and `fumox-probe` to guarantee exclusive access.
2. Create a filesystem backup of the SQLite database file, including `-wal` and `-shm` sidecar files if present.
3. Run `repair_migration_checksums.rs` pointing at the database path.
4. Review the printed list of re-stamped versions and confirm no unexpected versions were touched.
5. Verify the WAL checkpoint succeeded. If the utility reports a busy checkpoint, close other readers, then re-run once.
6. Start the application. Confirm startup logs show successful database pool creation and normal initialization.
7. Check application log output for migration messages, warnings, or errors before proceeding.
8. Validate a small number of known rows, notably `_sqlx_migrations` entries and any migration-dependent values. The test coverage verifies that the repair is opt-in, refuses by default, names affected versions, and leaves the schema untouched.

Verification after repair:
- Ensure `_sqlx_migrations` has matching checksums for the embedded migration set.
- Confirm the breadcrumb key `migrations_repaired` is only present when opt-in was used.
- Verify a subsequent application startup performs a clean migration pass.
- Re-check that the utility is a no-op when executed again on a clean database.

Rollback strategy:
- Always prefer restoring the backed-up SQLite file before making permanent changes.
- Avoid editing already-applied migration files. If a DDL change was edited in place, a checksum repair only hides the difference; it does not re-apply the new structure.
- If rollback occurs, verify both the server and probe reconnect successfully and that service logs indicate expected state rather than repeated migration contention.

Privacy considerations during diagnostics:
- `proxies.credential`, source headers, and raw URI lines may contain authentication material.
- Log inspection utilities, export endpoints, and diagnostic outputs should redact secrets before display or collection.
- The server includes logging redaction helpers for sensitive outbound operations, but operators must additionally redact credentials from exported database dumps or attached log attachments.

**Section sources**
- [repair_migration_checksums.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/examples/repair_migration_checksums.rs)
- [migration_repair.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/tests/migration_repair.rs)
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)

## Conclusion
Fumox’s migrations form a coherent story: starting with subscription modeling and normalized proxy records, then evolving a probing system that distinguishes quick reachability from actual tunnel validity; moving fixed quarantine schedules behind a ladder; adding durable fetch metadata; hardening proxy transport constraints; enabling per-source access control and richer profile filtering; improving indexing for admin UIs and pipeline filters; and finally adding speed and egress trace attributes.

For production operators, the essential upgrade checklist is: stop writers, back up the SQLite file and sidecars, watch schema migration logs, restart both server and probe, validate startup health, check known rows such as migration metadata, and redact sensitive fields when publishing diagnostics. When checksums diverge, treat the mismatch as a protective signal rather than a routine condition: confirm whether the change was comment-only, use the repair utility only with opt-in awareness, and introduce a fresh migration file for real schema changes.

[No sources needed since this section summarizes earlier analysis]

## Appendices

### Upgrade Checklist for Production Operators
1. Read release notes for destructive migrations (especially `0018`, which deletes invalid proxy rows).
2. Stop scheduled fetchers and running probe processes.
3. Snapshot the SQLite database file and sidecars.
4. Deploy the new binary.
5. Observe startup logs for:
   - Successful pool creation.
   - WAL and synchronous settings.
   - Migration completion or refusal reasons.
6. After startup, confirm:
   - No repeated checksum errors.
   - Normal subscription refresh behavior.
   - Expected proxy statuses and probe activity.
7. Inspect a few known rows:
   - `_sqlx_migrations` versions and checksums where accessible through diagnostic or repair verification.
   - Representative source, fetch log, probe result, and proxy rows if required by post-upgrade validation.
8. Monitor logs for 1–2 scheduled cycles to ensure no unexpected deletions or failures.

### Known Migration-Focused Verification Points

| Checkpoint | What to Verify | Related Migration(s) |
|---|---|---|
| Ladder fields | `ladder_step` and `ladder_at` populated where old recheck timestamps existed. | `0005_ladder.sql` |
| T2 blocking | Proxies failing T2 have the appropriate blocker stamp. | `0007_t2_block_t1_after_t2_fail.sql`, `0013_backfill_last_t2_failed_at.sql` |
| Raw path presence | Reconstructed subscriptions include the original URI path segment. | `0010_proxies_raw_path.sql` |
| Duration and attempt counts | Recent fetch logs carry nonzero values; historic rows tolerate NULL. | `0009_fetch_log_duration.sql`, `0016_fetch_log_attempts.sql` |
| Valid ports | No active proxy rows use an out-of-range port after upgrade. | `0018_proxies_port_check.sql` |
| Source access token hashing | Public source endpoints requiring tokens are protected by hashed storage. | `0019_sources_access_token.sql` |
| Keyset pagination | Fetch journal screens use `(fetched_at, id)` cursor navigation. | `0020_fetch_log_keyset_index.sql` |
| Unknown-country setting | Imported `include_unknown_country` survives persistence. | `0021_profiles_include_unknown_country.sql` |
| Speed and trace fields | Recently measured proxies expose speed timestamps and egress/cloudflare columns. | `0022_proxies_speed_trace.sql` |

**Section sources**
- [0005_ladder.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql)
- [0007_t2_block_t1_after_t2_fail.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0007_t2_block_t1_after_t2_fail.sql)
- [0009_fetch_log_duration.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0009_fetch_log_duration.sql)
- [0010_proxies_raw_path.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0010_proxies_raw_path.sql)
- [0013_backfill_last_t2_failed_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0013_backfill_last_t2_failed_at.sql)
- [0016_fetch_log_attempts.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0016_fetch_log_attempts.sql)
- [0018_proxies_port_check.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql)
- [0019_sources_access_token.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql)
- [0020_fetch_log_keyset_index.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0020_fetch_log_keyset_index.sql)
- [0021_profiles_include_unknown_country.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0021_profiles_include_unknown_country.sql)
- [0022_proxies_speed_trace.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql)