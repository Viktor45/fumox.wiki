# Data Lifecycle and Retention Policies

<cite>
**Referenced Files in This Document**
- [retention.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs)
- [proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [fetch_log.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs)
- [probe.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs)
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [0022_proxies_speed_trace.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql)
- [scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Operational Tuning Guidance](#operational-tuning-guidance)
10. [Retention and Privacy Obligations](#retention-and-privacy-obligations)
11. [Conclusion](#conclusion)

## Introduction
This document describes the data lifecycle and retention policies for Fumox’s SQLite backend. It focuses on three categories of data:

- **Near-catalog state:** proxy entries, represented by fingerprint-based rows that are normalized from fetched source results and refreshed when sources are reconciled. They also carry probe state, geo-enrichment fields, speed traces, and health metadata.
- **Configuration:** source entries, profile entries, and link records. These are relatively stable until an operator edits them or a reconciliation pass updates identity fields.
- **Diagnostics and analytics:** fetch logs (append-only diagnostic journal), probe request queue rows, probe result history, speed traces, and Cloudflare trace enrichment data.

Retained data balances operational visibility with database growth. The design distinguishes between shared journals cleaned by both the server and probe daemon, and content deletion reserved for the server, because the probe daemon is intentionally restricted to write only proxy health status through an authorizer.

## Project Structure
The relevant code spans two Rust crates:

- `fumox-core` defines domain models, repository abstractions, SQLite migrations, shared retention logic, and access functions for fetch logs, proxies, probe queues, probe histories, profiles, and sources.
- `fumox-server` orchestrates background work: periodic source refreshes, geo backfilling, administrative handlers, admin templates, event buses, caching, fetching, ingestion, and the scheduler that triggers retention sweeps.

```mermaid
graph TB
    subgraph "fumox-server"
        Scheduler["Background scheduler<br/>source TTL sweep + retention"]
        AdminHandlers["Admin HTTP handlers<br/>proxy/source/profile/log UI"]
    end

    subgraph "fumox-core"
        RepoFetchLog["Repository: fetch logs"]
        RepoProbes["Repository: probe queue/history"]
        RepoProxies["Repository: proxies and links"]
        Models["Domain models<br/>Status, Scheme, timestamps"]
        Migrations["SQLite migrations"]
        SharedRetention["Shared retention logic"]
    end

    DB[("SQLite (WAL mode)<br/>proxies / sources / profiles / probes / fetch logs")]

    AdminHandlers --> DB
    Scheduler --> RepoProxies
    Scheduler --> RepoProxies
    Scheduler --> RepoFetchLog
    Scheduler --> SharedRetention
    RepoProxies --> DB
    RepoProbes --> DB
    RepoFetchLog --> DB
    Models --> RepoProxies
    Models --> RepoProbes
    Models --> RepoFetchLog
    Migrations --> DB
```

**Diagram sources**
- [scheduler.rs:15-18](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L15-L18)
- [scheduler.rs:449-461](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L449-L461)
- [retention.rs:1-16](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L16)
- [proxies.rs:1-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L31)
- [fetch_log.rs:1-26](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L26)
- [probe.rs:4-8](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L4-L8)

**Section sources**
- [scheduler.rs:15-18](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L15-L18)
- [retention.rs:1-16](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L16)
- [proxies.rs:1-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L31)
- [fetch_log.rs:1-26](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L26)
- [probe.rs:4-8](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L4-L8)

## Core Components
This section maps each lifecycle category to its primary storage and processing responsibilities.

| Category | Primary Tables / Records | Stability | Main Writers | Retention Behavior |
|---|---|---|---|---|
| Near-catalog proxy state | `proxies`, `proxy_source_links` | Refreshed by reconciliation; probe owns lifecycle fields | Server ingest/reconcile, probe state machine | Not automatically evicted unless moved into the terminal `removed` tier |
| Configuration | `sources`, `profiles`, related link/state | Relatively stable | Admin operators, ingest paths | No automatic retention |
| Source diagnostics | `fetch_log` | Append-only per fetch attempt | Server fetcher | Purged by age cutoff |
| Probe queue | `probe_requests` | Transient priority queue | Reconciler enqueues unknown proxies; probe drains it | Settled rows pruned; stale rows purged by age cutoff |
| Probe history | `probe_results` | Diagnostic snapshot per check | Probe daemon | Purged by age cutoff |
| Analytical snapshots | `proxies.speed_mbps`, `speed_at`, trace enrichment columns | Measured periodically and updated on demand | Probe; egress GeoIP backfilled by server | No dedicated bulk purge; retained with proxy row but may become analytically stale |

```mermaid
flowchart TD
    SourceFetch["Source fetch succeeds"] --> Normalize["Normalize entries<br/>fingerprint/name/host/port/params/raw"]
    Normalize --> UpsertProxies["Upsert identities<br/>geo enrichment preserved"]
    UpsertProxies --> LinkScan["Stamp/link active proxies<br/>unlink absent ones"]
    LinkScan --> HealthDecisions{"Reconciliation policy?"}
    HealthDecisions -->|"Keep alive linger"| KeepProbeOwned["Leave probe-owned lifecycle alone"]
    HealthDecisions -->|"Strict policy"| RemoveUnlinked["Move unlinked inactive proxies to removed"]
    KeepProbeOwned --> EnqueueUnknown["Enqueue unknown T1-probeable proxies"]
    RemoveUnlinked --> EnqueueUnknown
    EnqueueUnknown --> ProbeQueue["probe_requests"]
    EnqueueUnknown --> Dashboards["Dashboard / subscription responses<br/>use proxied status"]
    ProbeQueue --> ProbeCheck["T1/T2/speed/trace checks"]
    ProbeCheck --> History["probe_results + updated timestamps"]
```

**Diagram sources**
- [proxies.rs:1-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L31)
- [proxies.rs:337-399](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L337-L399)
- [probe.rs:613-634](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L613-L634)
- [models.rs:91-142](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L91-L142)

**Section sources**
- [proxies.rs:1-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L31)
- [proxies.rs:337-399](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L337-L399)
- [probe.rs:613-634](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L613-L634)
- [models.rs:91-142](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L91-L142)

## Architecture Overview
Data moves through a controlled pipeline from upstream source materialization into durable SQLite state, then into queries used by the admin dashboard, subscriptions, and monitoring views.

```mermaid
sequenceDiagram
    participant Fetcher as "Server fetcher"
    participant Ingest as "Ingest / reconciliation"
    participant Proxies as "Proxy repository"
    participant Queue as "Probe repository"
    participant Daemon as "Probe daemon"
    participant Dashboard as "Admin dashboard / APIs"
    participant SQLite as "SQLite WAL"

    Fetcher->>Ingest: Normalized source result
    Ingest->>Proxies: reconcile_source(entries, geo, policy, now)
    Proxies->>SQLite: Upsert identities and geo stamp
    Proxies->>SQLite: Update proxy_source_links
    Proxies-->>Ingest: Inserted, updated, unlinked, removed counts
    Ingest->>Queue: enqueue_checks(unknown, T1-probeable, limit, now)
    Queue->>SQLite: INSERT ... ON CONFLICT requested_at
    Daemon->>Queue: select_queued_checks(limit)
    Daemon->>SQLite: probe_result inserts (T1/T2/speed/trace)
    Daemon->>Proxies: update health/timestamps via probe path
    Dashboard->>SQLite: Reads status, ladder, quarantine, speed, geo
```

**Diagram sources**
- [scheduler.rs:449-461](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L449-L461)
- [proxies.rs:337-399](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L337-L399)
- [probe.rs:613-634](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L613-L634)
- [probe.rs:433-539](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L433-L539)

The key architectural contract is that reconciliation owns proxy identity and feed membership, while the probe state machine owns lifecycle fields such as `status`, `fail_count`, quarantine timers, ladder state, failure timestamps, and last-checked timestamps.

**Section sources**
- [scheduler.rs:449-461](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L449-L461)
- [proxies.rs:1-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L31)
- [probe.rs:613-634](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L613-L634)

## Detailed Component Analysis

### Proxy Entries and Lifecycle State
A proxy record is a near-catalog entry keyed by `fingerprint`. Each source fetch normalizes the upstream format, preserves credentials and raw representation, and merges geo facts using `COALESCE` so transient lookup failures do not erase previous values.

Lifecycle states are explicit and ordered:

| State | Meaning | Typical Transition |
|---|---|---|
| `unknown` | Freshly ingested, or reset by admin | Initial state after insertion/revival |
| `alive` | TCP/TLS health check succeeded, but not fully verified as a ready tunnel | T1 success without successful T2 |
| `ready` | Tunnel verified; assigned while latest T2 check succeeded | Successful T2 |
| `quarantine` | Failed ladder escalated; waiting for recheck delay | Consecutive failed probes reach the configured fail limit |
| `removed` | Terminal retirement | End of quarantine ladder, admin removal, or reconciliation policy |

Important stateful columns include:

- `status`, `fail_count`: owned by the probe state machine.
- `quarantined_at`, `ladder_at`, `ladder_step`: quarantine scheduling and ladder step.
- `last_checked_at`, `last_alive_at`, `latency_ms`: T1 timing and health.
- `last_t2_failed_at`, `last_t2_checked_at`: recency and block of pending T2 attempts.
- `removed_at`: when retirement occurred; used by the TTL cleanup.
- `egress_ip`, `cf_colo`, `cf_loc`, `cf_warp`, `trace_json`: Cloudflare trace enrichment written by the probe.
- `egress_country`, `egress_asn`, `egress_asn_org`: server-side egress GeoIP backfill fields.
- `speed_mbps`, `speed_at`: speed measurement value and timestamp.

```mermaid
classDiagram
    class ProxyRow {
        +i64 id
        +string fingerprint
        +string scheme
        +string name
        +string host
        +i64 port
        +string credential
        +string params
        +string unknown_params
        +string raw_line
        +string raw_path
        +string geo_country
        +string geo_city
        +string geo_asn
        +i64 geo_attempts
        +i64 last_geo_attempt_at
        +string resolved_ip
        +string status
        +i64 fail_count
        +i64 last_checked_at
        +i64 last_alive_at
        +i64 quarantined_at
        +i64 ladder_at
        +i64 ladder_step
        +i64 removed_at
        +i64 latency_ms
        +f64 speed_mbps
        +i64 speed_at
        +string egress_ip
        +string cf_colo
        +string cf_loc
        +string cf_warp
        +string trace_json
        +string egress_country
        +string egress_asn
        +string egress_asn_org
        +i64 egress_geo_attempts
        +i64 last_egress_geo_attempt_at
        +i64 last_t2_failed_at
        +i64 created_at
        +i64 updated_at
        +to_entry() ProxyEntry
    }

    class ProxyStatus {
        <<enum>>
        Unknown
        Alive
        Ready
        Quarantine
        Removed
    }

    ProxyRow --> ProxyStatus : "uses status"
```

**Diagram sources**
- [proxies.rs:77-202](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L77-L202)
- [models.rs:91-142](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L91-L142)

**Section sources**
- [proxies.rs:77-202](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L77-L202)
- [models.rs:91-142](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L91-L142)
- [0022_proxies_speed_trace.sql:1-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L1-L32)

### Fetch Logs as Appended Diagnostics
A fetch log row represents one fetch attempt. It stores source identity, wall-clock timestamp, outcome, HTTP-level result, byte count, normalized proxy count, error text, optional error classification, duration, and retry count where available.

Fetch logging is append-only. The main operations are:

- Record one attempt.
- Display recent attempts for one source.
- Display global recent journal entries.
- Page the journal with keyset pagination over `(fetched_at, id)` to avoid expensive offset scans.
- Count recent successes and total fetches over a time window.
- Purge entries before a cutoff.

The delete implementation batches deletions rather than issuing a single unbounded statement. This reduces lock hold time and prevents one massive commit from growing the WAL too heavily.

```mermaid
flowchart TD
    Start(["Fetch attempt"]) --> LogAttempt["Append fetch_log row"]
    LogAttempt --> Success{"Success?"}
    Success -->|Yes| ScheduleRefresh["Respect cache TTL<br/>and backoff policy"]
    Success -->|No| Backoff["Increment consecutive failures<br/>apply exponential backoff ceiling"]
    ScheduleRefresh --> DueCheck["Next due = max(TTL, backoff)"]
    Backoff --> DueCheck
    DueCheck --> Monitor["Dashboard shows success counts<br/>and recent errors"]
    Monitor --> Rotate["Retention purges before cutoff"]
```

**Diagram sources**
- [fetch_log.rs:26-81](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L26-L81)
- [fetch_log.rs:462-485](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L462-L485)
- [scheduler.rs:41-98](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L41-L98)

**Section sources**
- [fetch_log.rs:26-81](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L26-L81)
- [fetch_log.rs:462-485](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L462-L485)
- [scheduler.rs:41-98](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L41-L98)

### Probe Queue, History, Speed Traces, and Analytics
The probe repository manages four closely related areas:

1. **Priority queue (`probe_requests`):** freshly inserted or revived unknown proxies are queued for prioritized checking; requeueing refreshes `requested_at`, so newest requests rise.
2. **History (`probe_results`):** per-check diagnostic journal including probe kind, timestamp, success flag, latency, and error reason.
3. **Speed traces:** speed measurements and Cloudflare trace enrichment are persisted directly on the proxy row with companion timestamps and analysis indexes.
4. **Aggregations:** rolling success totals, failure reason rankings, and failure counts by kind.

The queue drain uses `p.last_t2_failed_at IS NULL` so that proxies under a pending T2 failure are handled according to T2-priority rules rather than being treated as ordinary unknown candidates. The settled-queue cleanup removes queue rows for proxies no longer in the `unknown` state. Stale queue rows older than the configured cutoff are purged separately.

Speed and trace data live on the same row as the proxy; this avoids a separate long-lived analytics table, but means their retention is tied to whether the proxy itself survives, not to an independent analytic TTL.

```mermaid
flowchart TD
    QueueEntry["probe_requests(proxy_id, requested_at)"] --> Drain["select_queued_checks<br/>status = 'unknown'<br/>not blocked by last_t2_failed_at"]
    Drain --> Check["Probe: T1 / T2 / speed / trace"]
    Check --> WriteHistory["INSERT probe_results"]
    WriteHistory --> StampT2["Update last_t2_checked_at"]
    StampT2 --> Dashboard["Dashboard: success rate / top failures"]
    Drain --> Cleanup["purge_settled_checks()<br/>and purge_requests_before(cutoff)"]
```

**Diagram sources**
- [probe.rs:613-634](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L613-L634)
- [probe.rs:433-539](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L433-L539)
- [probe.rs:663-689](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L663-L689)
- [probe.rs:573-590](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L573-L590)
- [0022_proxies_speed_trace.sql:18-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L18-L32)

**Section sources**
- [probe.rs:613-634](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L613-L634)
- [probe.rs:433-539](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L433-L539)
- [probe.rs:663-689](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L663-L689)
- [0022_proxies_speed_trace.sql:1-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L1-L32)

### Retention Policy Entry Point and Shared Windows
Shared retention logic centralizes the policy constants and cutoff computation. It exists so the server and probe daemon cannot drift apart on what “older than the window” means.

Key elements:

- `fetch_log_days`: days of fetch log retention.
- `queue_stale_days`: days beyond which abandoned probe queue rows are considered stale.
- `cutoff(now, days)`: clamps zero to at least one day, computes the cutoff in seconds, and uses saturation arithmetic so malformed windows cannot wrap into the future.
- `sweep_shared_journals`: runs fetch log rotation, settles already-lived queue rows, then rotates too-old queue rows.
- `purge_stale_removed_proxies`: deletes `removed` proxies past a TTL cutoff; zero disables the purge entirely.

```mermaid
flowchart TD
    Now["Now"] --> Windows["RetentionWindows<br/>fetch_log_days, queue_stale_days"]
    Windows --> Cutoff["cutoff(now, days)"]
    Cutoff --> RotateLogs["rotate_fetch_log(before)"]
    Cutoff --> SettleQueue["drop_settled_probe_requests()"]
    Cutoff --> RotateStale["rotate_stale_probe_requests(before)"]
    RotateLogs --> Outcome["RetentionOutcome"]
    SettleQueue --> Outcome
    RotateStale --> Outcome
    RemovedTTL["removed_proxies_days"] --> RemovedPurge["purge_stale_removed_proxies()"]
```

**Diagram sources**
- [retention.rs:23-64](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L23-L64)
- [retention.rs:66-134](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L66-L134)
- [retention.rs:136-187](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L136-L187)

**Section sources**
- [retention.rs:23-64](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L23-L64)
- [retention.rs:66-134](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L66-L134)
- [retention.rs:136-187](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L136-L187)

### Server-Scheduled Retention
The server's background scheduler has three primary loops: source refresh sweep, geo backfill, and retention sweep. The source refresh loop runs every 30 seconds and applies source TTL plus exponential backoff on repeated failures.

The retention sweep:

- Uses `[probe].retention_interval_secs`.
- Calls shared `sweep_shared_journals` for `fetch_log` and `probe_requests`.
- Calls server-only `purge_stale_removed_proxies` based on `[retention].removed_proxies_days`.
- Stores a server retention stamp so the dashboard can see whether cleanup has run successfully.

The sweep is spawned as a detached slot task so bounded deletions do not stall the refresh channel or subsequent scheduled work.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> RefreshSweep : "every 30 s"
    Running --> GeoBackfill : "periodic interval"
    Running --> RetentionSweep : "[probe].retention_interval_secs"
    RefreshSweep --> Running
    GeoBackfill --> Running
    RetentionSweep --> Running
    Running --> [*]
```

**Diagram sources**
- [scheduler.rs:15-18](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L15-L18)
- [scheduler.rs:449-461](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L449-L461)
- [scheduler.rs:584-598](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L584-L598)
- [scheduler.rs:647-662](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L647-L662)

**Section sources**
- [scheduler.rs:15-18](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L15-L18)
- [scheduler.rs:449-461](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L449-L461)
- [scheduler.rs:584-598](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L584-L598)
- [scheduler.rs:647-662](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L647-L662)

### Deletion and Trimming Strategies
Fumox uses two kinds of destructive operations:

1. **Rotation/pruning of diagnostic journals and queues.** These are bounded batch deletes designed to be safe around ongoing writes.
2. **Hard deletes of removed proxies.** Only the server performs these because deleting subscription content violates the probe daemon’s write scope.

#### Journal Rotation
Fetch logs are deleted in batches of approximately 10,000 rows using an inner `SELECT id ORDER BY id LIMIT ?` wrapper. Probe history uses a batch size of approximately 1,000 because the history table can grow very quickly. Queue pruning combines immediate cleanup of settled requests and age-based pruning of stale ones.

#### Removed Proxy Pruning
The `PURGE_STALE_SQL` deletes proxies where:

- `status = 'removed'`
- `removed_at <= cutoff`
- Limited by a configured batch size

The unfiltered admin button deletes all `removed` rows, relying on foreign-key cascade to remove linked and historic tables as well. This is explicitly documented as the only hard delete in the system and is guarded in the admin interface.

```mermaid
flowchart TD
    StartCleanup["Start retention run"] --> CheckEnabled{"[retention].removed_proxies_days > 0?"}
    CheckEnabled -->|No| SkipRemove["Skip proxy deletion"]
    CheckEnabled -->|Yes| BatchDelete["Batch DELETE<br/>status='removed'<br/>removed_at <= cutoff"]
    BatchDelete --> Cascade["ON DELETE CASCADE:<br/>links + histories"]
    SkipRemove --> Report["Report retained and rotated counts"]
    Cascade --> Report
```

**Diagram sources**
- [proxies.rs:2562-2607](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L2562-L2607)
- [retention.rs:153-187](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L153-L187)

**Section sources**
- [proxies.rs:2562-2607](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L2562-L2607)
- [retention.rs:153-187](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L153-L187)

## Dependency Analysis
The retention package depends on three repository modules and delegates actual SQL behavior to them. The server scheduler wraps that dependency in configuration-driven scheduling.

```mermaid
graph LR
    Retention["repo::retention"]
    FetchLog["repo::fetch_log"]
    ProbeRepo["repo::probe"]
    ProxiesRepo["repo::proxies"]
    ServerScheduler["server::scheduler"]
    SQLite["SQLite"]

    Retention --> FetchLog
    Retention --> ProbeRepo
    Retention --> ProxiesRepo
    ServerScheduler --> Retention
    ServerScheduler --> ProxiesRepo
    FetchLog --> SQLite
    ProbeRepo --> SQLite
    ProxiesRepo --> SQLite
```

**Diagram sources**
- [retention.rs:18-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L18-L20)
- [scheduler.rs:449-461](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L449-L461)
- [scheduler.rs:647-662](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L647-L662)

### Coupling and Safety Constraints
- Reconciliation writes `proxies` and `proxy_source_links` inside one transaction with `BEGIN IMMEDIATE`, avoiding snapshot upgrades that could collide with concurrent process commits.
- The probe authorizer denies `DELETE FROM proxies`; therefore, the server alone may permanently retire removed proxies.
- Retention and regular writes use bounded batches to reduce SQLite write-lock contention.
- Proxy status and quarantine transitions are owned by the probe path; reconciliation does not touch lifecycle state except when reconciliation policy moves proxies into `removed`.
- Geo stamps are paired with entries; if more stamps than entries arrive, the pass refuses to continue, preventing misaligned country/ASN assignment.

**Section sources**
- [proxies.rs:337-399](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L337-L399)
- [retention.rs:1-16](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L16)
- [retention.rs:153-187](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L153-L187)
- [proxies.rs:470-482](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L470-L482)

## Performance Considerations
The SQLite layer is deliberately tuned for multi-process WAL operation and controlled concurrency:

- WAL mode with configurable synchronous level.
- Foreign keys enabled.
- Connection-level `busy_timeout` to turn lock collisions into manageable waits instead of immediate errors.
- Bounded connection pools.
- Bypass retries for schema migration contention so migrations do not immediately crash the probe startup.

Query performance considerations include:

| Operation | Performance Characteristic | Notes |
|---|---|---|
| Proxy upsert | Batched in chunks of 250 identities | Balances SQLite bind-variable and compound select limits while keeping WAL write lock short enough to coexist with probe writes |
| Fetch log paging | Keyset pagination by `(fetched_at, id)` | Avoids offset scanning for large journals |
| Probe history aggregation | Rolling time filters | Requires attention to `checked_at` index usage for expensive dashboards |
| Speed and egress filtering | Indexes added on `speed_mbps`, `cf_colo`, and `egress_country` | Pipeline and admin filters rely on these columns |
| Batch deletions | Separate inner query with ordering and limit | Prevents one transaction from holding the write lock across millions of rows |
| Large reconciliation | Abandoned on busy timeout | The caller observes a busy error rather than leaving the pass half-committed |

```mermaid
flowchart TD
    HighWriteRate["High proxy churn<br/>or many probes"] --> Concern["Long WAL transactions<br/>lock contention<br/>WAL growth"]
    HighWriteRate --> Mitigation["Batch upserts / batches<br/>bounded deletes"]
    Concern --> Mitigation
    Mitigation --> Result["Shorter critical sections<br/>less WAL blast<br/>healthier concurrent access"]
```

[No sources needed since this diagram shows conceptual workload behavior rather than specific code statements]

**Section sources**
- [db.rs:1-26](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L26)
- [db.rs:94-136](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L94-L136)
- [proxies.rs:337-399](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L337-L399)
- [0022_proxies_speed_trace.sql:18-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L18-L32)

## Troubleshooting Guide
Use these safe manual checks before enabling destructive retention or running cleanup operations.

### Before Running Fetch Log Retention
- Verify fetch-log growth and tail age.
- Count recently failed entries by error class.
- Confirm the expected retention window.

Safe checks include counting rows newer than the retention cutoff, counting failed entries globally or per source, and inspecting the most recent entries’ `fetched_at` column.

### Before Running Probe History Retention
- Confirm probe-history table size.
- Check whether probe activity is still occurring by looking at the newest `checked_at` timestamp.
- Ensure historical aggregation windows will remain useful after deletion.

### Before Removing Stale Queue Rows
- Confirm whether probe work is still happening.
- Check for unusually old `requested_at` values.
- Verify the number of entries whose proxy is already out of `unknown`.

### Before Purging Removed Proxies
- Because cascading deletions remove links and potentially related historic data through foreign keys, confirm:
  - How many rows have `status = 'removed'`.
  - How many of those satisfy the `removed_at` cutoff.
  - Whether administrators have audit reasons to retain removed items beyond the configured window.
- Test with the current retention window rather than first running the unfiltered admin purge.

### Example Manual Checks
These patterns describe readable diagnostic queries; they are not provided as copyable SQL:

- Count pending logs outside the retention window for a given source.
- Count all probe history rows within the last N hours.
- Count probe history rows older than a cutoff.
- Count queue entries older than the queue staleness cutoff.
- Count removed proxies older than the configured removed-window cutoff.
- Count removed proxies overall, regardless of age.
- Count probes in `unknown`, `quarantine`, or `removed` state.
- Inspect the top few failed probe errors in the current retention window.

For the probe page, the probe repository exposes aggregate counts suitable for dashboards, including success totals over a rolling window and ranked failure reasons. Fetch logs expose grouped totals across a rolling window for fetch statistics.

**Section sources**
- [fetch_log.rs:485-554](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L485-L554)
- [probe.rs:573-590](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L573-L590)
- [probe.rs:628-634](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L628-L634)
- [probe.rs:663-689](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L663-L689)
- [proxies.rs:2562-2607](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L2562-L2607)

## Operational Tuning Guidance
Retention tuning should balance three factors: capacity, observability, and workload impact.

### Capacity vs Retention Length
- Increase retention days for fetch logs and probe histories if you frequently need incident investigation, root-cause diagnosis, or compliance audits.
- Decrease them if the database or WAL files are approaching storage limits.
- Remember that fetch logs and probe history are append-heavy and benefit from automated rotation; keep them large enough to be useful but small enough that rotation finishes safely.

### Proxy Churn vs Cleanup Window
- A high-churn environment creates frequent reconciliation passes. Keep the reconciliation upsert chunking strategy intact, as it is tuned for SQLite bind and compound-select limits.
- For the removed-proxy window, set a non-zero value only if you want automatic hard deletion. A zero window disables automatic deletion and leaves removed proxies reversible indefinitely.
- Larger removed-proxy windows give more recovery time but allow more cascade-sensitive data to survive.

### Diagnostic Needs vs Cache Eviction
- Probe history is the best place to investigate individual proxy behavior. If dashboards show insufficient detail, increase `probe_results` retention rather than expanding live data that drives subscriptions.
- Speed traces are analytical snapshots. Short `speed_interval_secs` means more measurement writes but richer recent analytics. Longer intervals reduce maintenance cost.
- Geo lookups are resilient to transient failures through `geo_attempts` and null-preserving `COALESCE`. A failure burst should not be tuned away by erasing stored geography; instead, tune GeoIP backfill budgets.

### Scheduler Cadence
- `[probe].retention_interval_secs` controls how often the server’s sweep runs. A shorter cadence keeps databases closer to the desired shape but adds periodic scan overhead.
- Do not confuse this with source refresh cadence, which is per-source TTL and failure backoff.
- The server runs the shared journal sweep and its own removed-proxy sweep on the same retention tick; ensure the resulting load does not compete with heavy ingestion or probe backlog spikes.

### Vacuum and WAL Cleanup Trade-offs
- SQLite WAL mode keeps old pages in the `.wal` file until checkpoints and readers advance. Frequent rotation still benefits from eventual checkpointing and cleanup.
- Bulk vacuuming can help reclaim space, but heavy operations should be scheduled during low-traffic periods because they interact with read and write traffic.
- Prefer incremental batch deletions, as implemented here, before resorting to aggressive vacuum strategies.
- Direct bulk modification should be rare. Use the provided repository methods and retention settings rather than ad hoc `DELETE` statements that bypass retention semantics or audit trails.

[No sources needed since this section provides general guidance based on previously analyzed design]

## Retention and Privacy Obligations
Sensitive data appears in several layers:

- Credential fields are stored on proxy entries.
- Raw URI line data is stored so feeds can be reconstructed and debugged.
- Geo-enrichment values such as country, city, ASN, and egress IP/country/ASN may reveal user or infrastructure location.
- Speed traces can contain network routing information.
- Error messages may carry diagnostic details.

Privacy-preserving behaviors present in the codebase include:

- `ProxyRow.Debug` masks credentials and replaces the raw feed line with its length instead of printing secrets.
- Geo lookups use `None` as “unknown,” not as “erase,” protecting previously stored facts against transient resolution failures.
- Egress GeoIP fields are server-generated and outside the probe daemon’s allowed-write scope.
- Retention is centralized so both server and daemon share consistent windows and do not independently diverge on “old.”

To tailor privacy further:

- Exclude sensitive raw lines or full URIs from application logs and metrics even though database storage remains necessary for functional tracing.
- Redact sensitive message fragments before exporting fetch or probe diagnostics.
- Treat geo and egress fields as personal or operational location data under applicable regulations.
- Retain fast-evicting cache-like data, such as recent probe decisions, for shorter periods, while retaining audit-grade diagnostics for longer periods if required by compliance.
- Avoid merging sensitive diagnostic exports into cheap-to-access caches.

Compliance may require:

- Longer retention for audit logs such as fetch failures and probe verdicts.
- Stronger protection or exclusion of fields containing credentials, full raw URIs, precise geolocation, or internal network topology.
- Distinct retention classes: operational diagnostics, compliance audit evidence, and ephemeral cache data.

```mermaid
flowchart TD
    Input["Upstream source"] --> Secrets["Credentials + raw line"]
    Input --> Geo["Geo/IP enrichment"]
    Secrets --> AuditAudit["Audit retention<br/>sensitive fields excluded from logs"]
    Geo --> Compliance["Compliance review<br/>location data protected"]
    AuditAudit --> Storage["Durable store<br/>retained by policy"]
    Compliance --> Storage
```

[No sources needed since this diagram shows conceptual data handling]

**Section sources**
- [proxies.rs:77-202](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L77-L202)
- [proxies.rs:337-399](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L337-L399)
- [retention.rs:1-16](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L16)
- [0022_proxies_speed_trace.sql:1-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L1-L32)

## Conclusion
Fumox treats proxy entries as near-catalog state refreshed from sources, source and profile entries as stable configuration, fetch logs as append-only diagnostics, probe history as analytical snapshots, and speed traces as diagnostic enrichment tied to proxy rows. Retention is split into shared journal pruning for the server and probe and server-only physical deletion of the `removed` tier.

Safety is built into the boundaries:

- Reconciliation owns identity and feed linkage.
- The probe owns health lifecycle state.
- Retention windows clamp to safe defaults and use saturation arithmetic.
- Batch deletions avoid long WAL holds.
- The probe daemon cannot perform proxy deletion.
- Geo and credential exposure is partially mitigated through masking, null preservation, and scoped authorizers.

Operationally, start from default retention windows appropriate to your storage capacity and probe frequency, then widen or narrow them based on debugging needs, audit requirements, and observed retention workload. Prefer existing repository methods and retention configuration, validate manually with conservative counts, and avoid direct bulk mutations except during carefully reviewed administrative recovery.