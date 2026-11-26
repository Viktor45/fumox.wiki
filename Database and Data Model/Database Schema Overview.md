# Database Schema Overview

<cite>
**Referenced Files in This Document**   
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [bootstrap.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs)
- [sqlite_guard.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs)
- [mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs)
- [sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs)
- [profiles.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs)
- [proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [probe.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs)
- [fetch_log.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs)
- [retention.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs)
- [0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)
- [0002_probe_requests.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql)
- [0005_ladder.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql)
- [0019_sources_access_token.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql)
- [0022_proxies_speed_trace.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction

Fumox uses SQLite as its single, shared data store for both the `fumox-server` process and the separate `fumox-probe` daemon. The database is opened in write-ahead logging (WAL) mode with foreign keys enabled and a configurable busy timeout so that concurrent upserts do not fail immediately when two processes try to write at the same time; instead, one writer waits within the configured timeout before giving up.

The schema itself is versioned through SQLx migrations under `crates/fumox-core/migrations`. Domain entities such as sources, profiles, proxies, probes, fetch logs, retention state, and auxiliary history are modelled as tables and indexes; Rust code in `crates/fumox-core/src/models.rs` describes the runtime types used by parsers and pipeline logic, while repository functions in `crates/fumox-core/src/repo/*` encapsulate how those types map to tables and queries.

High-level ownership:

| Area | Primary owner | Database representation |
|---|---|---|
| Source definitions | Server administrator | `sources`, plus optional per-source access token, header, protocol and IP-family configuration |
| Profile definitions and composition | Server administrator | `profiles` and `profile_sources` |
| Proxy identity and subscription content | Ingestion from `sources` | `proxies`, `proxy_source_links` |
| Probe history and scheduling queue | Probe daemon | `probe_results`, `probe_requests` |
| Source ingestion journal | Server ingestion pipeline | `fetch_log` |
| Service metadata and cross-process stamps | Server and probe | `meta` |
| Cleanup state | Shared retention logic | Mostly `meta` entries plus deletions across journals |

## Project Structure

At the boundary between application code and the database, Fumox is organized into four layers visible in this document:

1. **Database lifecycle (`db.rs`):** connection pool setup, WAL and foreign-key configuration, file permission hardening, migration lock, and migration execution.
2. **Domain models (`models.rs`):** protocol schemes, proxy lifecycle status, timestamps, and other business types shared by both binaries without exposing SQLite-specific details.
3. **Repository layer (`repo/*`):** table-scoped read/write functions that own all multi-statement operations and expose typed rows to callers.
4. **Migrations (`migrations/*.sql`):** the canonical definition of every table, index, and column evolution.

```mermaid
graph TB
    App["Server / Probe applications"] --> Bootstrap["Shared bootstrap<br/>and config reporting"]
    App --> Repo["Repository layer"]
    Repo --> Db["Connection pool<br/>migration helper"]
    Repo --> Models["Domain models and enums"]
    Db --> Migrations["SQLx migrations"]
    Repo --> Tables["SQLite tables"]
    Models -. maps to .-> Tables
```

**Diagram sources**
- [db.rs:12-16](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L12-L16)
- [bootstrap.rs:8-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L8-L40)
- [mod.rs:1-18](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs#L1-L18)

Key responsibilities by module:

- `db.rs`: Opens shared and probe-specific pools, applies migrations, enforces an exclusive migration lock through a sidecar file, protects WAL sidecars, and rejects symlink databases on Unix.
- `models.rs`: Encapsulates scheme names, proxy statuses, error classes, IP families, timestamps, and other values represented as string literals or booleans in SQLite.
- `repo/mod.rs`: Central query helpers, bind-safe filter builder, `meta` key-value API, JSON serialization helpers, and transaction boundaries.
- `repo/sources.rs`, `repo/profiles.rs`, `repo/proxies.rs`, `repo/probe.rs`, `repo/fetch_log.rs`, `repo/retention.rs`: Table-specific CRUD, ingestion reconciliation, probe journaling, and cleanup routines.
- Migration files: Define schemas, add columns, replace fixed ladder logic with a generic ladder, and extend proxy storage with speed-measurement and Cloudflare trace fields.

**Section sources**
- [db.rs:1-37](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L37)
- [bootstrap.rs:8-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L8-L40)
- [mod.rs:1-18](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs#L1-L18)

## Core Components

### Connection Lifecycle

A normal server pool is created through `connect_pool`, which validates `max_connections`, pre-creates the parent directory, creates the database file with restrictive permissions on Unix, sets WAL mode and synchronous mode, enables foreign keys, installs `busy_timeout`, creates the SQLite pool, secures sidecar files, and logs the result.

```mermaid
flowchart TD
    Start(["Start"]) --> Validate["Validate max_connections"]
    Validate --> Prepare["Prepare database directory and file"]
    Prepare --> Configure["Configure SqliteConnectOptions:<br/>WAL, foreign_keys, synchronous, busy_timeout"]
    Configure --> Pool["Create SqlitePool"]
    Pool --> SecureSidecars["Secure WAL sidecar permissions"]
    SecureSidecars --> Ready(["DbPool ready"])
```

**Diagram sources**
- [db.rs:42-139](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L42-L139)

For the probe process, `connect_probe_pool` first opens an unrestricted pool, applies the schema using `migrate_with`, retries only on transient busy-lock errors caused by another process starting at the same time, drops the open pool, and then returns a new pool whose connections have the SQLite authorizer installed. This matters because migration DDL may rewrite the schema and move rows even though ordinary probe writes are restricted afterward.

The authorizer allows the probe to insert and delete rows in the bookkeeping tables it owns (`probe_results`, `probe_requests`, `fetch_log`) and to insert into `meta`; on `proxies` it permits updates only to health, quarantine, latency, ladder, speed trace, and related timestamp columns. It denies creation of schema objects, arbitrary schema mutations, attachment of additional databases, and writes to protected columns such as subscription credentials or server-derived egress GeoIP facts.

**Section sources**
- [db.rs:42-139](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L42-L139)
- [db.rs:140-201](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L140-L201)
- [sqlite_guard.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs#L1-L35)
- [sqlite_guard.rs:55-116](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs#L55-L116)
- [sqlite_guard.rs:119-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs#L119-L160)

### Migration Execution

Migrations are embedded by the build via `sqlx::migrate!`. `migrate` delegates to `migrate_with`, which wraps the run in an advisory lock file beside the database so that simultaneous server and probe startup cannot apply the same migration twice; sqlite does not lock a file during migration, so this sidecar lock serializes the migrator only.

Migration execution retries on busy contention with bounded exponential backoff. If the applied checksum disagrees with a migration file, the default behavior refuses to boot and names the affected version; an opt-in re-stamp path repairs stored checksums from the on-disk files but does not rerun already-applied migrations. After success, Fumox stores the current schema version in `meta.schema_version`.

The recommended operational discipline is: never edit an already applied migration file. New changes go into a new migration script. Comment-only edits can be repaired intentionally if the operator understands the risk of hiding real DDL drift.

```mermaid
sequenceDiagram
    participant Process as "Server / Probe"
    participant Migrator as "Embedded Migrator"
    participant Lock as "Sidecar migration lock"
    participant DB as "SQLite file"
    
    Process->>Lock: Acquire advisory lock
    Lock-->>Process: Granted or timeout
    Process->>Migrator: Run migrations
    Migrator->>DB: Execute pending versions
    alt Checksum mismatch
        Migrator->>DB: Read applied checksums
        DB-->>Migrator: Stored versions
        Migrator->>DB: Repair checksums (opt-in)
        Note over Migrator,DB: Re-run after repair
    end
    Process->>DB: Persist meta.schema_version
    Process->>Lock: Release advisory lock
```

**Diagram sources**
- [db.rs:298-463](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L298-L463)

**Section sources**
- [db.rs:298-463](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L298-L463)

## Architecture Overview

Fumox separates configuration and business state from persistence queries. A caller gets a `SqlitePool` from `db.rs`, obtains connections through `sqlx`'s async API, and calls repository functions. Repository functions assemble safe SQL, bind values, execute inside transactions where required, convert rows onto domain structs, and surface `crate::Result` errors. Raw SQL is not exposed across the repository boundary except as compile-time constants or bound parameters.

```mermaid
classDiagram
    class Config {
        +path
        +max_connections
        +busy_timeout_ms
        +synchronous
        +allow_checksum_repair
    }

    class DatabaseConfig {
        <<database configuration>>
    }

    class Pool {
        +begin()
        +begin_with(sql)
        +query()
    }

    class MigrationHelper {
        +connect_pool(cfg)
        +connect_probe_pool(cfg)
        +embedded_migrator()
        +migrate(pool)
        +migrate_with(pool, repair)
    }

    class Repository {
        +sources::*
        +profiles::*
        +proxies::*
        +probe::*
        +fetch_log::*
        +retention::*
    }

    class Models {
        +Source
        +Profile
        +ProxyEntry
        +Scheme
        +ProxyStatus
        +FetchLogEntry
    }

    MigrationHelper --> Pool : "creates"
    Repository --> Pool : "reads/writes"
    Repository --> Models : "maps to/from"
    Models --> Config : "describes values"
```

**Diagram sources**
- [db.rs:12-37](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L12-L37)
- [mod.rs:1-18](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs#L1-L18)
- [models.rs:8-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L8-L35)

This separation lets the ingress pipeline, admin endpoints, dashboard templates, and the probe daemon share one source of truth without each component managing raw SQL directly.

**Section sources**
- [db.rs:12-37](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L12-L37)
- [mod.rs:1-18](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs#L1-L18)
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)

## Detailed Component Analysis

### Entity Graph and Table Ownership

The core tables form the main body graph. Links connect many-to-one subscription flows (`sources` → `proxies`) and profile compositions (`profiles` → `sources`). Journals and queues capture time-series state. Metadata carries lightweight service settings.

```mermaid
erDiagram
    SOURCES ||--o{ PROFILE_SOURCES : "composes"
    PROFILES ||--o{ PROFILE_SOURCES : "composed of"
    PROFILES ||--o{ PROXIES : "renders merged output from"
    SOURCES ||--o{ PROXY_SOURCE_LINKS : "publishes entries"
    PROXIES ||--o{ PROXY_SOURCE_LINKS : "links to sources"
    PROXIES ||--o{ PROBE_RESULTS : "journal attempts"
    PROXIES ||--o{ SPEED_RESULTS : "measurement history"
    PROXIES ||--o{ PROBE_REQUESTS : "queue check request"
    SOURCES ||--o{ FETCH_LOG : "fetch attempts"
    META {
        text key PK
        text value
    }
```

Notes about the diagram:

- `FETCH_LOG` does not link to `PROXIES` directly; it links to `SOURCES`, recording the success of ingestion rather than individual proxy parsing.
- `PROFILE_SOURCES` exists as part of the profile rendering model. It expresses which subscriptions contribute rows to a generated profile.
- `PROBE_RESULTS`, `SPEED_RESULTS`, and `META` are not shown as foreign-key relationships in the initial entity sketch; `probe_results` references `proxies`, while `speed_results` is kept conceptually separate here since speed tracing was later folded into the row-backed model described below.
- `META` has no explicit foreign-key relationship to other tables. It is a key-value store for configuration snapshots, heartbeat stamps, retention outcomes, and similar cooperative state.

#### Operational vs Lookup / Cache State

Operational tables:

| Table | Role | Primary update pattern |
|---|---|---|
| `sources` | Configuration for inbound feeds | Admin create/update; ingestion touches success/error columns |
| `profiles` | Subscription bundles rendered for consumers | Admin create/update/delete/toggle |
| `profile_sources` | Ordered composition | Transactionally replaced |
| `proxies` | Normalized identity and lifecycle state | Upserted by ingestion; mutated by probe and engine work |
| `proxy_source_links` | Feed-to-proxy linkage and recency | Per-ingestion reconciliation |
| `probe_results` | Health and tunnel-check journal | Probe daemon |
| `meta` | Key-value service state | Both processes read/write different keys |

Auxiliary/history-oriented tables:

| Table | Role | Retention strategy |
|---|---|---|
| `probe_requests` | Priority queue for newly unknown proxies | Settled rows and stale rows are removed |
| `probe_results` | Probe attempt log | Purged according to shared window |
| `speed_results` | Historical measurement outcome | Used alongside probe-related state; retention driven by the daemon's journal rotation context |
| `fetch_log` | Ingestion attempt journal | Purged according to shared window |
| Ladder state | Quarantine schedule stored directly on `proxies` | Cleared when a proxy leaves quarantine or becomes `removed` |

**Section sources**
- [0001_initial.sql:11-161](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L11-L161)
- [0002_probe_requests.sql:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql#L1-L12)

### Sources

Sources define where Fumox pulls proxies. Each row holds the identifier, slug, name, URL, encoding, input format, protocol allowlist, cache TTL, tags, pipeline rules, extra HTTP headers, IP family, timestamps, last-success metadata, last error, and error class. Later migrations added `ip_family`, `access_token`, and `last_attempt_at`.

Important repository behaviors:

- Creation binds `access_token` through a hashing helper so the plain secret is not written to the database.
- JSON columns are serialized through a dedicated helper; on reads, corrupted JSON produces parse errors carrying the row identity so they can be diagnosed and healed by re-saving the row.
- An unguarded read projection called `FetchStampRow` is used to compare settings changes without fully mapping enum columns. This allows the settings update to succeed even when the stored value is malformed, letting operators fix corrupt rows.
- Changes that affect fetch semantics reset `last_fetched_at`, forcing the next ingestion to fetch the source again.

**Section sources**
- [0001_initial.sql:11-34](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L11-L34)
- [0019_sources_access_token.sql:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql#L1-L10)
- [sources.rs:12-97](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L12-L97)
- [sources.rs:101-238](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L101-L238)

### Profiles and Source Composition

Profiles group multiple sources and present them as subscription outputs. They support slug-based URLs, optional access tokens, output formats, pipeline overrides, country filters, enabled state, and timestamps. The intermediate table `profile_sources` records which sources participate and in what merge order.

Key patterns:

- The profile’s access token is stored as a hash. Legacy deployments that still hold plain-text tokens remain operable until `hash_legacy_tokens` rewrites them.
- `upsert_with_sources` opens an `BEGIN IMMEDIATE` transaction so the profile and its full source composition are committed atomically.
- `set_sources` completely replaces the existing composition by deleting old rows and inserting the new ordered list; callers passing a connection can join this step with the profile row update in one transaction.
- `replace_sources` executes this replacement in its own transaction, explicitly acquiring the WAL write lock early to avoid a deferred read-to-write upgrade failing with `SQLITE_BUSY_SNAPSHOT`.

```mermaid
flowchart TD
    AdminInput["Admin submits profile and sources"] --> BeginTx["BEGIN IMMEDIATE"]
    BeginTx --> WriteProfile["Write profiles row"]
    WriteProfile --> ReplaceLinks["DELETE + INSERT profile_sources"]
    ReplaceLinks --> Commit["COMMIT"]
    Commit --> Render["Profile render consumes composition"]
```

**Diagram sources**
- [profiles.rs:166-241](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L166-L241)
- [profiles.rs:344-405](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L344-L405)

**Section sources**
- [0001_initial.sql:35-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L35-L55)
- [profiles.rs:12-89](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L12-L89)
- [profiles.rs:166-241](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L166-L241)
- [profiles.rs:344-405](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L344-L405)

### Proxies: Identity, Status, and Quarantine Ladder

Proxies represent normalized subscription nodes. They carry stable identifiers, scheme, host, port, credential, parameters, original feed line, geo information, resolved IP, lifecycle flags, timestamps, latency, speed, and newer Cloudflare trace fields. A large number of indexes exist to support admin filtering and frequent lookup patterns.

Lifecycle states:

| State | Meaning |
|---|---|
| `unknown` | Not yet checked; fresh entries start here |
| `alive` | First-layer reachability succeeded, but no confirmed second-tier tunnel |
| `ready` | Successful T2 tunnel check; the strongest available operational state |
| `quarantine` | Repeated failures scheduled a retry ladder |
| `removed` | Terminal; either admin removal or failed through the end of the ladder |

The quarantine system now uses a generic ladder: `ladder_at` is the next scheduled check timestamp, and `ladder_step` selects the delay. Step 0 is the “second chance,” positive integers are subsequent rechecks, and past the final configured delay a proxy is retired to `removed`. The older per-delay columns were migrated away by migration `0005_ladder`, including a backfill to preserve their state in the new representation.

Ingestion reconciles proxies against one source in a single transaction:

1. Look up fingerprints already present.
2. Batch upsert entry rows with chunk-sized multi-row inserts to limit write-lock duration.
3. Stamp the latest `seen_at` timestamp for still-present links.
4. Delete source links not stamped.
5. Optionally retire proxies left without any link, depending on ingest policy.

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Alive : "T1 check succeeds"
    Alive --> Ready : "T2 tunnel check succeeds"
    Alive --> Quarantine : "fail_limit reached"
    Ready --> Alive : "T2 fails"
    Quarantine --> Ready : "ladder recheck succeeds"
    Quarantine --> Removed : "final ladder step fails"
    Removed --> Unknown : "revival allowed or manual reset"
    ReservedState --> ReservedState : "Reserved future lane"
```

**Diagram sources**
- [models.rs:78-153](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L78-L153)
- [proxies.rs:1-65](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L65)
- [0005_ladder.sql:1-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql#L1-L31)

Constraints enforced by SQLite:

- Primary keys: `sources.id`, `profiles.id`, `probe_results.id`, `speed_results.id`, `fetch_log.id`, `meta.key`.
- Unique keys: `sources.slug`, `proxies.fingerprint`, composite primary keys on `profile_sources(profile_id, source_id)` and `proxy_source_links(proxy_id, source_id)`.
- Foreign keys cascade deletes from profiles and sources to links, and from proxies to journal tables.

Constraints enforced by Rust:

- Enum values such as scheme, input format, protocol names, proxy status, and error class are parsed/validated through domain parsers before being persisted.
- Access tokens are hashed before storing on disk.
- Settings change detection is performed in Rust.
- The quarantine ladder and retirement transitions use consistent constant SET fragments.
- Column lists and static WHERE fragments use `AssertSqlSafe` bindings rather than string interpolation with user values.

**Section sources**
- [models.rs:78-153](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L78-L153)
- [0001_initial.sql:57-108](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L57-L108)
- [0005_ladder.sql:1-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql#L1-L31)
- [0022_proxies_speed_trace.sql:1-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L1-L32)
- [proxies.rs:1-108](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L108)
- [proxies.rs:315-352](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L315-L352)

### Probe Results, Speed Trace, and Queue

Probe results are a simple append-only journal with one row per attempted health check. Rows record the proxy, timestamp, success, optional latency, error text, and check kind. Kinds include TCP/TLS reachability checks, T2 tunnel checks, unverified T2 attempts, traces, and reserved speed measurements.

The server enqueues newly ingested `unknown` proxies into `probe_requests`. The probe drains that priority queue at the start of each cycle before falling back to its random sampling strategy. Stale queue rows and settled rows are cleaned by the shared retention sweep.

Speed trace information is stored directly on the `proxies` row. When the probe measures speed or traces Cloudflare egress facts, it writes `speed_mbps`, `speed_at`, `egress_ip`, `cf_colo`, `cf_loc`, `cf_warp`, remaining trace fields as JSON, and the egress GeoIP derived fields managed by the server. The probe authorizer is granted permission to update these specific columns.

```mermaid
sequenceDiagram
    participant Ingest as "Ingestion"
    participant ProxyRepo as "Proxies repository"
    participant ProbeQueue as "probe_requests"
    participant Daemon as "Probe daemon"
    participant Journal as "probe_results"
    participant ProxyRow as "proxies"
    
    Ingest->>ProxyRepo: reconcile_source(entries)
    ProxyRepo->>ProxyQueue: enqueue unknown proxies
    note over ProxyQueue: Server enqueues, probe drains
    
    loop Every probe cycle
        Daemon->>ProbeQueue: Pop newest unknown requests
        Daemon->>Journal: Insert probe result
        alt Tunnel check
            Daemon->>ProxyRow: Update ladder / status / latency
        else Speed or trace
            Daemon->>ProxyRow: Update speed_* / trace_* columns
        end
    end
```

**Diagram sources**
- [0002_probe_requests.sql:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql#L1-L12)
- [probe.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L1-L35)
- [probe.rs:273-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L273-L350)
- [sqlite_guard.rs:60-116](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs#L60-L116)

Common repository patterns:

- `insert` into `probe_results` begins a transaction, writes the journal row, and then computes and applies recency stamps.
- Timestamp updates use non-decreasing merges for fields such as `last_t2_checked_at`.
- Large batch placeholder lists are constructed programmatically and data is always bound.
- The probe’s limited write surface is declared once as rules and reviewed whenever a new writable column is added.

**Section sources**
- [0002_probe_requests.sql:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql#L1-L12)
- [0022_proxies_speed_trace.sql:1-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L1-L32)
- [probe.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L1-L35)
- [probe.rs:273-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L273-L350)
- [sqlite_guard.rs:55-116](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs#L55-L116)

### Fetch Logs

Fetch log rows record each ingestion attempt, including HTTP status, response bytes, recognized proxy count, error, error class, optional measured duration, and optional attempt count. Indexes support recent-by-source listing and global time-ordered administration views.

Typical read pattern:

- Newest-first ordering uses `fetched_at DESC, id DESC`.
- Filtering is assembled through `WhereFilter` with whitelist-clause construction.
- Pagination breaks ties between rows written in the same second by including the row `id`.

```mermaid
flowchart TD
    FilterParams["ok? / error_class / source_id"] --> BuildClauses["Build compiled-time WHERE fragments"]
    BuildClauses --> BindValues[".bind(user_values)"]
    BindValues --> ListQuery["List page with ORDER BY fetched_at DESC, id DESC"]
```

**Diagram sources**
- [0001_initial.sql:144-158](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L144-L158)
- [fetch_log.rs:58-107](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L58-L107)
- [fetch_log.rs:121-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L121-L200)

**Section sources**
- [0001_initial.sql:144-158](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L144-L158)
- [fetch_log.rs:12-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L12-L36)
- [fetch_log.rs:58-107](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L58-L107)
- [fetch_log.rs:121-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L121-L200)

### Retention

Retention consolidates the logic for rotating old journal data and purging stale or settled probe queue entries. The shared sweep deletes fetch-log entries before a cutoff, removes settled probe-request rows, and removes overly old stale probe-request rows. A separate server-side function physically removes proxies that have been in the `removed` state longer than the configured retention window.

Cutoff calculation clamps zero days to one day and saturates subtraction for absurd inputs, avoiding accidental future cut-offs. Removal of `removed` proxies is disabled by setting the window to zero.

```mermaid
flowchart TD
    Now["Current unix timestamp"] --> Cutoffs["Compute cutoff(fresh_window)<br/>and cutoff(queue_stale_window)"]
    Cutoffs --> RotateFetchLog["Delete fetch_log < before"]
    RotateFetchLog --> DropSettled["Drop settled probe_requests"]
    DropSettled --> RotateStale["Delete probe_requests < stale_cutoff"]
    RotateStale --> RecordOutcome["Record counts and first error"]
```

**Diagram sources**
- [retention.rs:24-62](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L24-L62)
- [retention.rs:77-126](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L77-L126)

**Section sources**
- [retention.rs:1-23](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L23)
- [retention.rs:24-62](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L24-L62)
- [retention.rs:77-126](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L77-L126)

## Dependency Analysis

```mermaid
graph LR
    FumoxCore["fumox-core"] --> Sqlx["sqlx"]
    FumoxCore --> Libsqlite3Sys["libsqlite3-sys"]
    FumoxServer["fumox-server"] --> FumoxCore
    FumoxProbe["fumox-probe"] --> FumoxCore
    Subscriptions["Subscription sources"] --> FumoxServer
    Consumers["/sub consumers"] --> FumoxServer
    Meow["meow-rs probe engine"] --> FumoxProbe
```

Direct dependencies relevant to the database layer:

- `sqlx` provides the connection pool, migrations, prepared statements, and SQLite type mapping.
- `libsqlite3-sys` exposes the low-level SQLite C API so the probe can install an authorizer.
- `tracing` and `tracing-subscriber` report connectivity, migration progress, contention, and retention outcomes.
- Internal modules are split by feature: models, repository, ingest, parsers, bootstrap, TLS, and security.

External integration points:

- Remote subscription sources accessed by the ingestion pipeline.
- Meow-rs called by the probe for T2 tunnel checks and speed measurement.
- Optional GeoIP and ASN lookups, referenced indirectly through proxy and speed-trace enrichment.

Potential circular dependencies are avoided by keeping SQLite-specific helpers in `db.rs`, repository implementations in `repo/`, and reusable models in `models.rs`. Repository modules call into sibling repositories (`retention` calls `fetch_log`, `probe`, and `proxies`) but do not import connection setup.

**Section sources**
- [Cargo.toml:1-13](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L13)
- [Cargo.toml:54-75](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L54-L75)
- [Cargo.toml:77-94](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L77-L94)
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)

## Performance Considerations

### SQLite WAL Mode

WAL mode is chosen deliberately for a multi-process workload. It allows readers to coexist with writers and keeps SQLite busy-waiting through `busy_timeout` rather than failing immediately with a lock error. WAL also generates sidecar `.wal` and possibly `.shm` files, which the code tightens to the same permissions as the main database file.

Practical implications:

- Writers should not hold long-running transactions that block other processes.
- Multi-statement ingestion batches are important; the code comments explicitly cap bulk upserts at 250 rows to reduce WAL write-lock contention with the probe daemon.
- `BEGIN IMMEDIATE` is preferred over deferred transactions wherever there is a known write ahead of a potentially slow read, because upgrading a snapshot transaction to write can produce `SQLITE_BUSY_SNAPSHOT`, which `busy_timeout` does not cover.

### Expected Indexing Rationale

Indexes reflect real usage rather than adding ad hoc coverage for every column:

| Index | Purpose |
|---|---|
| `idx_sources_enabled` | Fast enable/disable filtering |
| `idx_proxies_status` | Query by proxy lifecycle state |
| `idx_proxies_hostport` | Host/port lookups |
| `idx_proxies_scheme` | Protocol-group selection |
| `idx_proxies_country` | Country filtering, particularly for admin UI |
| `idx_links_source` | Scan links by source during reconciliation |
| `idx_probe_proxy_time` | Timeline scans for one proxy |
| `idx_probe_time` | Global age-based pruning and retention |
| `idx_speed_proxy_time` | Speed-history timeline |
| `idx_fetch_source_time` | Recent-fetch browsing per source |
| `idx_fetch_time` | Global fetch journal chronology |
| `idx_probe_requests_time` | Queue sorting by requested timestamp |
| `idx_proxies_updated_at` | Updated-at based scans |
| `idx_proxies_ladder` | Quarantine scheduling scan |
| `idx_proxies_speed` | Pipeline speed filter/sort |
| `idx_proxies_egress_country` | Egress country filter |
| `idx_proxies_colo` | Cloudflare colo filter |

Additional indexes introduced by later migrations reflect pipeline filtering and administrative inspection needs rather than strict referential integrity.

**Section sources**
- [0001_initial.sql:25-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L25-L33)
- [0001_initial.sql:108-161](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L108-L161)
- [0005_ladder.sql:23-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql#L23-L31)
- [0022_proxies_speed_trace.sql:25-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L25-L32)

### Row Size and Growth Expectations

For a single-node deployment:

- `sources` and `profiles` are small configuration tables. Their JSON columns (`tags`, `pipeline`, `headers`, `protocols`, `countries`) grow with the size of configuration structures rather than user payloads.
- `proxies` is likely the largest table. Each row contains hostname, port, credential data, JSON parameter sets, optional original feed lines, GeoIP strings, status fields, timestamps, and speed-trace fields. A feed with tens of thousands of nodes will grow proportional to that node count.
- `proxy_source_links` grows with proxy × active-source pairs. A proxy published by many sources increases link cardinality quadratically only to the number of sources per proxy.
- `probe_results` grows linearly with the number of attempted checks. It is designed as a rolling journal and must be rotated by retention; otherwise it can become very large.
- `fetch_log` grows linearly with fetch attempts, including retries and retries caused by network issues.
- `speed_results` historically adds history, while the latest speed measurement is stored directly on `proxies` via `speed_mbps` and `speed_at`.
- `meta` remains extremely small.

Retention windows should be configured according to the expected check frequency. A high-volume feed with aggressive checking can generate many probe-result rows quickly. Long retention for audit purposes is possible but requires adequate storage and periodic rotation.

[No sources needed since this section aggregates documented table characteristics without analyzing new file contents]

### Synchronous Mode

The default `NORMAL` synchronous mode offers durability against process crashes in WAL mode without forcing every commit to flush synchronously like `FULL`. Operators who want stricter disk durability can select `Full`, accepting higher commit latency. The chosen mode is logged at connection startup.

**Section sources**
- [db.rs:99-139](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L99-L139)

## Troubleshooting Guide

### Diagnosing Locking Issues

Common symptoms:

- Startup hangs while applying migrations.
- Ingestion reports “the write lock stayed busy” and abandons a pass.
- Admin actions fail intermittently under concurrent loads.
- The probe reports busy errors while writing its journal.

Likely causes:

- Another process still holds a transaction containing a long-running statement or large ingestion batch.
- Multiple migrations started at the same time.
- A deferred transaction upgraded too late under WAL.
- Excessive concurrency relative to SQLite’s locking model.

Recovery steps:

1. Confirm whether `fumox-server`, `fumox-probe`, or another process is running.
2. Stop write-heavy operations temporarily.
3. Check logs for busy timeouts and migration retries.
4. Reduce connection pool size or ingestion batch sizes if contention is frequent.
5. Avoid opening long-running administrative SELECTs across the production pool unless appropriate.

The code documents why the probe avoids `busy_timeout` covering `BEGIN IMMEDIATE` upgrades: a read-then-write snapshot upgrade fails with a specific SQLite busy snapshot condition, which the busy timer does not resolve. The fix is to acquire the write lock upfront.

**Section sources**
- [db.rs:42-139](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L42-L139)
- [proxies.rs:315-352](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L315-L352)
- [db.rs:335-463](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L335-L463)

### Safe Inspection with SQLite

Recommended approach:

1. Stop Fumox services so no process holds a WAL writer or reader.
2. Prefer copying the entire data directory, including the main database file and its `.wal`/`.shm` sidecars, to a read-only location.
3. Use `sqlite3` against the stopped copy.
4. Inspect the schema with commands such as `.schema` or by querying `sqlite_master`.
5. Run targeted `SELECT` queries against tables needing diagnosis.
6. Never point a direct inspector at a live database file while Fumox writes to it; concurrent access can interfere with checkpointing and locking.

Do not copy just the main database file from a live WAL-capable instance expecting it to contain the current in-memory view. The `.wal` and `.shm` files are part of the coherent database state.

### Backup Strategy

Two conceptual approaches are supported by the schema layout:

- Logical dump: use `sqlite3` to export a logical dump of selected tables or the whole database against a stopped or snapshot copy. This is safest for recovery and migration testing.
- File backup: copy the data directory contents when the database is closed or after a controlled stop. Ensure the main file, `.wal`, and `.shm` files are included.

The documentation mentions `SELECT sqlccl` as a tool concept; however, the precise command depends on the SQLite client in use. Administrators should follow their organization’s SQLite backup procedures, ensuring atomic copies when not stopping services.

### Avoiding Corruption During Direct Inspection

Risks include:

- Modifying data outside Fumox without preserving enum constraints or JSON validity.
- Changing access-token columns directly without considering the hashed storage format.
- Moving or partially copying WAL sidecars.
- Running `sqlite3` against a live process.
- Editing applied migration files, which invalidates SQLx’s checksum validation.

Safe practices:

- Back up before inspecting or changing anything.
- Only use read-only queries during troubleshooting.
- Treat sensitive fields such as `credential`, `unknown_params`, `raw_line`, profile access tokens, and source access tokens as secrets.
- Do not edit `sqlite_master`, `_sqlx_migrations`, or other internal pages manually.

**Section sources**
- [0019_sources_access_token.sql:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql#L1-L10)
- [models.rs:78-153](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L78-L153)
- [proxies.rs:78-108](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L78-L108)

### Diagnosing Migration Failures

Symptoms:

- Boot stops with a migration checksum mismatch.
- Migration repeatedly retries due to busy locks.
- A previous migration appears stale after an accidental file edit.

Diagnosis:

1. Identify the version named in the error message.
2. Determine whether the migration file was edited after being applied.
3. If it was a comment-only edit, use the repair utility or start the process once with the checksum-repair option.
4. If it was a genuine DDL edit, create a new migration and deploy it through normal upgrade paths.
5. Check the `meta.migrations_repaired` key when re-stamping has been attempted.

```mermaid
flowchart TD
    Start["Migration starts"] --> Migrate["Run embedded migrations"]
    Migrate --> Mismatch{"Checksum mismatch?"}
    Mismatch -->|Yes + Refuse| Error["Stop boot and show version"]
    Mismatch -->|Yes + Allow| Repair["Re-read stored checksums"]
    Repair --> Retry["Retry migration"]
    Retry --> Success{"Still fails?"}
    Success -->|Yes| Report["Report original mismatch + repair failure"]
    Success -->|No| Done["Persist schema version"]
    Mismatch -->|No| Done
```

**Diagram sources**
- [db.rs:335-463](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L335-L463)

**Section sources**
- [db.rs:335-463](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L335-L463)
- [db.rs:563-594](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L563-L594)

## Conclusion

Fumox’s database design is straightforward because most complexity lives in the repository and process-coordination layer rather than in ad hoc application queries. WAL mode, foreign keys, busy timeouts, batched upserts, indexed filtering, and an explicit SQLite authorizer together support a realistic operational workload with a server owning subscription state and a probe owning only diagnostic health state.

For operators, the practical takeaway is:

- Treat SQLite as a shared single node store between `fumox-server` and `fumox-probe`.
- Manage schema changes exclusively through migrations; never edit applied files.
- Plan retention for high-cardinality journals such as `probe_results` and `fetch_log`.
- Inspect and back up against stopped or offline copies.
- Guard access tokens and proxy credentials conceptually; do not assume plaintext visibility means insecurity is absent from backups.

[No sources needed since this section summarizes without analyzing specific files]