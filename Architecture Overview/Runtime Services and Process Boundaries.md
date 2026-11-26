# Runtime Services and Process Boundaries

<cite>
**Referenced Files in This Document**   
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
- [crates/fumox-core/src/bootstrap.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs)
- [crates/fumox-core/src/config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [crates/fumox-core/src/db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [crates/fumox-core/src/sqlite_guard.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs)
- [crates/fumox-server/src/serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [crates/fumox-server/src/scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
- [crates/fumox-server/src/events.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs)
- [crates/fumox-server/src/admin/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Process Model](#process-model)
3. [Configuration Boundary](#configuration-boundary)
4. [Shared Data Plane: SQLite as the Only Shared Resource](#shared-data-plane-sqlite-as-the-only-shared-resource)
5. [fumox-server: Public Server, Scheduler, and Admin Panel](#fumox-server-public-server-scheduler-and-admin-panel)
6. [fumox-probe: Quarantine, Sampling, Tunnel, and Backoff](#fumox-probe-quarantine-sampling-tunnel-and-backoff)
7. [Architecture Overview](#architecture-overview)
8. [Detailed Component Analysis](#detailed-component-analysis)
9. [Deployment and Shutdown Coordination](#deployment-and-shutdown-coordination)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Conclusion](#conclusion)

## Introduction

Fumox is built around two long-lived Rust processes that share only one durable boundary: an SQLite database in WAL mode. Neither process calls the other over HTTP or any IPC channel at runtime. This separation keeps the request path small and resilient while allowing probe logic, including health checks, sampling, TLS/TCP probing, tunnel verification, quarantine scheduling, and backfill coordination, to run independently, with its own pool sizing, concurrency budget, restart-safe state, and backoff policy.

The server owns the user-visible surface: `/sub`, `/src`, export endpoints, liveness checks, ingestion scheduling for upstream sources, and the SSR-based admin panel. The probe owns dynamic proxy lifecycle state: which proxies are alive, unknown, dead, quarantined, speed-traced, or waiting for T2 validation. Every state transition written by either process is visible to the other after it commits; there is no separate cache layer between them.

## Process Model

```mermaid
graph TB
    Client["External clients"]
    Subscribers["Subscriptions<br/>/sub / src / /export/*"]
    Admin["Admin operator"]
    Upstream["Upstream sources"]
    Meow["meow-rs engine"]
    SQLite["SQLite (WAL)<br/>shared source of truth"]
    Server["fumox-server"]
    Probe["fumox-probe"]

    Client -->|HTTP| Server
    Admin -->|Loopback HTTP + SSE| Server
    Server -->|fetch sources| Upstream
    Probe -->|T1/TLS + T2 batches| Meow
    Server -->|schema + subscription content + journals| SQLite
    Probe -->|proxy health state + results + meta| SQLite
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L120)
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)
- [crates/fumox-core/src/db.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L30)

The diagram captures the actual runtime contract: both processes talk to SQLite, but there is no arrow between them. Direct RPC, message queues, or filesystem notification channels are not part of this production boundary.

## Configuration Boundary

Both binaries share `fumox_core::bootstrap::load_or_print`, which installs the required crypto provider before creating any network client, loads the configuration through `fumox_core::config`, and handles `--print-config`. From a deployment perspective, each process starts with the same layered loader:

1. Built-in defaults.
2. TOML file found by `--config`, then `FUMOX_CONFIG`, then the default `config/app.toml` against the working directory.
3. `FUMOX_`-prefixed environment variables.
4. Explicit deny for unknown names, except explicitly recognized non-config deployment variables such as `FUMOX_PUBLIC_PORT`, `FUMOX_ADMIN_PORT`, and `FUMOX_ADMIN_BIND`.

The shared bootstrap reports:

- Which config file was resolved.
- Whether the file was absent and defaults were used.
- The final database path.
- How many `FUMOX_*` overrides are active.

Because the logging subscriber itself depends on `[log]`, which comes from the merged configuration, the bootstrap deliberately splits configuration loading from tracing installation. That matters for health checking: the server’s health check runs before tracing and migration wiring so that a startup probe can measure schema readiness without triggering persistent side effects inside the process being probed.

```mermaid
flowchart TD
    Start["Process start"] --> Crypto["Install crypto provider"]
    Crypto --> ConfigPath["Resolve config path:<br/>CLI → FUMOX_CONFIG → config/app.toml"]
    ConfigPath --> Load["Merge defaults → file → FUMOX_* env"]
    Load --> Print{"--print-config?"}
    Print -->|Yes| Dump["Print effective TOML (admin token redacted)"]
    Print -->|No| Tracing["Initialize tracing with per-process log level"]
    Tracing --> Report["Log config source and database metadata"]
```

**Diagram sources**
- [crates/fumox-core/src/bootstrap.rs:15-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L15-L60)
- [crates/fumox-core/src/config.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L45)

### Environment Variable Responsibilities

| Area | Variables Used By Both | Meaning and Ownership |
|---|---:|--|
| Config location | `FUMOX_CONFIG` | Points to a TOML file; empty values act as unset. If set explicitly but missing, startup fails. |
| Database layout | `FUMOX_DATABASE__PATH`, related fields under `[database]` | Controls the SQLite file, concurrency, synchronous mode, and busy timeout. |
| Probe tuning | `FUMOX_PROBE__*` | Cycle period, sample size, failure thresholds, timeouts, backlog drains, retention cadence. |
| Meow integration | `FUMOX_MEOW__*` | Engine URL(s), timeout, exponential backoff parameters, allowed private targets. |
| Network safety | `FUMOX_NETWORK__DNS_TIMEOUT_SECS` | Bounded DNS timeout used by both fetcher and probe dial gate. |
| Logging | `FUMOX_LOG__SERVER`, `FUMOX_LOG__PROBE` | Each binary reads its own field from the merged config. |
| Non-config deployment helpers | `FUMOX_PUBLIC_PORT`, `FUMOX_ADMIN_PORT`, `FUMOX_ADMIN_BIND` | Compose/orchestrator ports; ignored by the loader instead of failing on typos. |

Operators must ensure that the *same logical configuration* reaches both processes. A server started with `--config /etc/fumox/server.toml` and a probe started without an explicit `FUMOX_CONFIG` may point at different files if the probe's working directory differs. The bootstrap journal is the first place to look when behavior diverges.

**Section sources**
- [crates/fumox-core/src/bootstrap.rs:15-96](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L15-L96)
- [crates/fumox-core/src/config.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L45)
- [crates/fumox-core/src/config.rs:46-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L46-L110)

## Shared Data Plane: SQLite as the Only Shared Resource

SQLite in WAL mode is the sole durable handshake between `fumox-server` and `fumox-probe`. Every connection enables:

- WAL journaling.
- Foreign key enforcement.
- A busy timeout so concurrent upserts do not immediately fail with `SQLITE_BUSY`.
- Security-sensitive sidecar file permissions.

The server receives a full-write pool. The probe receives a restricted pool created by `connect_probe_pool`. On Unix, the database file and its parent directory are pre-created with restrictive modes before any pool opens it. Permissions are also hardened on WAL and shared-memory sidecars after open.

The authorizer installed by `sqlite_guard` restricts the probe to a carefully enumerated write surface. It permits:

| Table | Allowed Operations | Purpose |
|---|---|---|
| `proxies` | Update health columns only | Alive/dead/quarantined/speed trace state. |
| `probe_results` | Insert/delete rows, drop | Health measurement history. |
| `probe_requests` | Delete rows, drop | Probe request logs. |
| `fetch_log` | Delete rows, drop | Ingestion journal consumed by server retention and backoff calculations. |
| `meta` | All | Restart-safe probe state, including meow-rs backoff gates. |

Schema changes are refused by the guard. Schema application happens before the restricted pool connections exist, using an unrestricted connection and retrying briefly to avoid losing the race with the server performing migrations.

```mermaid
flowchart LR
    SchemaPool["Unrestricted schema pool"] --> Migration["Run migrations<br/>with checksum repair option"]
    Migration --> Restricted["Probe-only pool<br/>authorizer installed"]
    Restricted --> ProxyWrites["proxy health columns"]
    Restricted --> Results["probe_results"]
    Restricted --> Meta["meta"]
    Restricted -.-> Deny["subscription content,<br/>sources,<br/>profiles denied"]
```

**Diagram sources**
- [crates/fumox-core/src/db.rs:60-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L60-L110)
- [crates/fumox-core/src/sqlite_guard.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs#L1-L45)
- [crates/fumox-core/src/sqlite_guard.rs:100-170](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs#L100-L170)

**Section sources**
- [crates/fumox-core/src/db.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L30)
- [crates/fumox-core/src/db.rs:60-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L60-L190)
- [crates/fumox-core/src/sqlite_guard.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs#L1-L45)

## fumox-server: Public Server, Scheduler, and Admin Panel

### Startup Sequence

1. Parse the CLI flags: `--config`, `--print-config`, and `--health-check`.
2. Call `fumox_core::bootstrap::load_or_print`.
3. If `--health-check` is given, connect, run migrations, resolve the public listener bind address, query the configured liveness endpoint, and exit with code 0 or 1.
4. Initialize tracing.
5. Report the resolved config path and database state.
6. Open the full-write SQLite pool.
7. Run schema migrations.
8. Initialize the live export capability token cache.
9. Start optional GeoIP data download.
10. Create the fetcher, scheduler, caches, Geo resolver, in-process event bus, and background refresh task.
11. Build the public routing table (`/sub`, `/src`, `/export/alive`, `/export/ready`, `/healthz`).
12. Optionally build the admin router on loopback.
13. Bind listeners and coordinate graceful shutdown through a bounded drain timeout.

```mermaid
sequenceDiagram
    participant OS as "OS"
    participant Server as "fumox-server main"
    participant Bootstrap as "fumox_core::bootstrap"
    participant DB as "SqlitePool"
    participant Schedule as "Scheduler"
    participant Public as "Public listener"
    participant Admin as "Admin listener"

    OS->>Server: SIGINT/SIGTERM
    Server->>DB: begin graceful shutdown
    Server->>Schedule: close refresh channel
    Schedule-->>Server: finish scheduled tasks
    Public-->>Server: drain pending connections
    Admin-->>Server: drain pending connections
    Server-->>OS: exit after drain deadline
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:35-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L35-L60)
- [crates/fumox-server/src/main.rs:100-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L100-L190)

The server exposes its primary responsibilities as independent concerns:

| Concern | Owner | Notes |
|---|---|---|
| Request routing | `serve.rs` | `/sub`, `/src`, export endpoints, rate limiting, trusted proxies, host gating. |
| Liveness check | `serve.rs` | Shallow database check plus Geo resolver status; intentionally isolated from heavy rendering work. |
| Authentication | `admin/auth.rs` | Login session for the admin panel only. |
| Admin UI | `admin/mod.rs` and templates | SSR panels, settings editor, profile/source/proxy/log views, i18n/themes. |
| Ingestion scheduling | `scheduler.rs` | Every 30 seconds, pick due sources, respect TTL and failure backoff, enforce concurrency limits. |
| Background events | `events.rs` | Broadcast-driven SSE feed to `GET /admin/events`. |
| Geo data | `geo_download.rs` | Startup and periodic download. |
| Backfills | `egress_backfill.rs`, `geo_backfill.rs` | Retrospective enrichment jobs. |

**Section sources**
- [crates/fumox-server/src/main.rs:1-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L190)
- [crates/fumox-server/src/scheduler.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L45)
- [crates/fumox-server/src/events.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L40)

### Public Endpoints

```mermaid
flowchart TD
    Req["Incoming GET /sub/{id} or /src/{id}"] --> Rate["Per-IP rate limiter"]
    Rate --> Auth["Access token check"]
    Auth --> Valid{"Valid token?"}
    Valid -->|No| Forbidden["403 with auth-failure accounting"]
    Valid -->|Yes| CacheHit{"Cache hit?"}
    CacheHit -->|Yes| Cached["Return cached render<br/>plus stale/header warnings"]
    CacheHit -->|No| ReadDB["Read profiles, proxies, sources, pipelines"]
    ReadDB --> Render["Render format and pipeline"]
    Render --> Stale{"Snapshot stale?"}
    Stale -->|Yes| StaleOut["Output + X-Fumox-Stale / warnings"]
    Stale -->|No| OkOut["200 output"]
```

**Diagram sources**
- [crates/fumox-server/src/serve.rs:1-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L50)
- [crates/fumox-server/src/serve.rs:250-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L250-L320)

The server does not call the probe directly. It reads profile configurations, proxy entries, source information, and journal rows from SQLite. The probe writes the health columns those routes ultimately consume.

### Scheduling

The scheduler owns source retrieval and is the server-side half of ingestion:

- A sweep runs every 30 seconds.
- Enabled sources whose `cache_ttl_seconds` has elapsed are picked.
- Concurrency is limited by `[fetch].max_concurrency`.
- Failed sources use exponential backoff, backed by recent `fetch_log` rows.
- Admin-triggered refreshes bypass ordinary backoff and deduplicate in-flight fetches.
- Events flow to `EventBus` for the admin SSE endpoint.
- Journal retention cleanup runs alongside this loop, so a server-only deployment remains bounded.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Due : "TTL elapsed"
    Due --> Queued : "permitted by semaphore"
    Queued --> Started : "permit acquired"
    Started --> Done : "success"
    Started --> Failed : "unrecoverable or recoverable error"
    Failed --> Due : "backoff expired"
    Done --> Idle
```

**Diagram sources**
- [crates/fumox-server/src/scheduler.rs:30-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L30-L160)

**Section sources**
- [crates/fumox-server/src/scheduler.rs:1-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L140)
- [crates/fumox-server/src/serve.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L60)

## fumox-probe: Quarantine, Sampling, Tunnel, and Backoff

The probe is the operational heartbeat. Each cycle performs four passes:

1. **Quarantine dues:** revive or continue escalating proxies stuck on quarantine ladder steps.
2. **Priority queue:** drain freshly inserted proxies before random coverage lanes.
3. **T1 samples:** TCP-connect and optional TLS-handshake probes against `unknown` or `alive` candidates.
4. **T2 tunnel batches:** parallel tests sent through `meow-rs`, prioritized by recency.

All decisions persist their outcome in SQLite. A restarted probe resumes from these persisted states rather than starting blindly.

```mermaid
flowchart TD
    Entry["Start cycle"] --> Quota["Allocate CycleQuota"]
    Quota --> Quarantine["Quarantine lane"]
    Quarantine --> Priority["Priority queue lane"]
    Priority --> T1["T1 sample lanes<br/>TCP / TLS"]
    T1 --> T2{"Meow available?"}
    T2 -->|Yes| Batch["T2 tunnel batch<br/>recency-prioritized"]
    Batch --> Verdict["Aggregate successes/failures/unavailable"]
    T2 -->|No| Abort["Abort row with known reason"]
    Verdict --> Persist["Persist proxy state + probe results"]
    Abort --> Persist
    Persist --> Backoff{"Engine still down?"}
    Backoff -->|Yes| Delay["Engage exponential backoff"]
    Backoff -->|No| Recover["Clear backoff state"]
    Delay --> Exit["End cycle"]
    Recover --> Exit
    Exit --> Wait["Wait until next period"]
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L80)
- [crates/fumox-probe/src/main.rs:180-240](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L180-L240)
- [crates/fumox-probe/src/main.rs:300-442](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L300-L442)

### State Ownership Separation

| State Category | Owner | Persistence Strategy |
|---|---|---|
| Subscription content, pipelines, profiles, sources, tokens | Server | Full-write pool, server-backed ingest and admin edits. |
| Proxy health, fail counters, latency, quarantine schedule, T1/T2 verdicts | Probe | Write-restricted pool, guarded to health-related columns and result tables. |
| Meow-rs outage backoff | Probe | Atomic counters restored from/mirrored into `meta`. |
| Ingestion journal (`fetch_log`) | Server | Consumed by server retention and failure backoff logic. |
| Probe result journals | Probe | Subject to `[retention.probe_results_days]` and server-side retention sweeps. |
| Probe request logs | Probe | Subject to retention sweeps owned by the scheduler even when the probe is stopped. |

This ownership rule is what lets both processes run without coordinating their individual lifecycles. A healthy server without a running probe should serve stale-but-valid snapshots. A running probe without a server should continue updating proxy health and result records; it will simply not be displayed.

### Backoff and Restart Safety

The probe tracks meow-rs availability using two cooperating layers:

- **In-memory state:** `meow_retry_at` and `meow_backoff_secs` prevent continuous contact attempts.
- **SQLite persistence:** mirrored into `meta` so restarts resume the correct pause.
- **Batch-level classification:** multiple per-request unavailability outcomes become an engine outage once the batch-liveness ping confirms it.
- **Recovery path:** successful liveness clears both atomic state and persisted state.

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Unhealthy : "engine unavailable threshold reached"
    Unhealthy --> Backoff : "persist retry_at and backoff_secs"
    Backoff --> Backoff : "retry_at expires<br/>retry liveness"
    Backoff --> Healthy : "liveness succeeds"
    Healthy --> Unhealthy : "batch failure accumulation"
```

**Diagram sources**
- [crates/fumox-probe/src/main.rs:300-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L300-L420)

**Section sources**
- [crates/fumox-probe/src/main.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L80)
- [crates/fumox-probe/src/main.rs:300-442](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L300-L442)

## Architecture Overview

The complete runtime model shows that process boundaries and configuration boundaries align closely:

```mermaid
graph TB
    subgraph "Runtime"
        ServerBin["fumox-server"]
        ProbeBin["fumox-probe"]
    end

    subgraph "Bootstrap"
        Cfg["AppConfig"]
        Log["Tracing per process"]
        Cli["--config / FUMOX_CONFIG / defaults"]
    end

    subgraph "Data"
        Sqlite["SQLite (WAL)"]
        Guard["Authorizer<br/>probe-only writes"]
    end

    subgraph "External"
        Upstream["Source feeds"]
        Meow["meow-rs REST API"]
    end

    Cli --> Cfg
    Cfg --> ServerBin
    Cfg --> ProbeBin
    Log --> ServerBin
    Log --> ProbeBin
    ServerBin --> Sqlite
    ProbeBin --> Sqlite
    ServerBin --> Upstream
    ProbeBin --> Meow
    Sqlite --> Guard
```

**Diagram sources**
- [crates/fumox-core/src/bootstrap.rs:15-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L15-L60)
- [crates/fumox-core/src/config.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L45)
- [crates/fumox-core/src/db.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L30)
- [crates/fumox-core/src/sqlite_guard.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs#L1-L45)

## Detailed Component Analysis

### Configuration Validation Across Processes

Although both processes load the same structure, some fields are more relevant to the server, others to the probe. Notable validations include:

- `meow.backoff_max_secs >= meow.backoff_initial_secs`.
- Placeholder admin token is rejected on a non-loopback bind.
- Private test URLs in `[meow].test_url` require `probe.allow_private_targets = true`.
- Speed and trace URLs require `http`/`https`, a host, valid placeholders, and permitted schemes.
- Numeric ranges are enforced through a centralized bounds map.
- Probe queue configuration cannot let new arrivals grow faster than the expected drain rate.

These checks happen during config merge and early enough to fail before binding sockets or starting expensive loops.

```mermaid
flowchart TD
    Merge["Merged AppConfig"] --> Bounds["Validate numeric ranges"]
    Bounds --> Security["Validate security-sensitive fields"]
    Security --> AdminToken{"Admin placeholder token?"}
    AdminToken -->|On non-loopback| Fail["Reject configuration"]
    AdminToken -->|Safe| PrivateUrls["Validate meow.test_url"]
    PrivateUrls --> SpeedTrace["Validate speed/trace URLs"]
    SpeedTrace --> Queue["Validate probe queue vs drain rate"]
    Queue --> Ready["Ready to start process"]
```

**Diagram sources**
- [crates/fumox-core/src/config.rs:100-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L100-L210)
- [crates/fumox-core/src/config.rs:210-500](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L210-L500)

**Section sources**
- [crates/fumox-core/src/config.rs:90-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L90-L210)
- [crates/fumox-core/src/config.rs:500-620](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L500-L620)

### Administrative Event Flow

The SSE event bus is internal to the server: the scheduler publishes fetch lifecycle notifications and the admin panel subscribes via `GET /admin/events`. No event bus crosses process boundaries.

```mermaid
sequenceDiagram
    participant AdminUI as "Admin browser"
    participant AdminSSE as "/admin/events"
    participant Bus as "EventBus"
    participant Sched as "Scheduler"

    AdminUI->>AdminSSE: "Subscribe (SSE)"
    AdminSSE->>Bus: "subscribe()"
    Sched->>Bus: "publish(FETCH_QUEUED, FETCH_STARTED, FETCH_DONE/FETCH_FAILED)"
    Bus-->>AdminSSE: "Event"
    AdminSSE-->>AdminUI: "SSE frame"
```

**Diagram sources**
- [crates/fumox-server/src/events.rs:1-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L92)

The broadcast channel is intentionally small and allows event drops because polls and page refreshes remain the authoritative view; SSE is an optimization.

**Section sources**
- [crates/fumox-server/src/events.rs:1-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L92)

### Health and Graceful Shutdown

#### Server Shutdown

The server defines a 10-second shutdown drain deadline. Without it, connections such as SSE streams or large exports could block forever, causing the orchestrator to terminate the process instead of letting it log completion.

Shutdown collects:

- The scheduler refresh channel sender.
- The scheduled task handle.
- The scheduler state holding in-flight fetch markers.
- The public and admin listeners.

The order matters: the refresh channel is closed first, workers finish in-flight work, and listeners drain before exiting.

#### Probe Behavior During Shutdown

The probe documents a cycle budget equal to three quarters of the configured period, preventing late cycles from overlapping indefinitely. Its backoff state persists to `meta`, so it does not need a coordinated shutdown hook specifically to preserve meow-rs pauses.

#### Liveness Endpoint

`/healthz` intentionally runs on a dedicated pool with one connection and a short acquire timeout. Heavy rendering work is excluded because load saturation should not be reported as process death.

```mermaid
sequenceDiagram
    participant Orchestrator as "Orchestrator"
    participant Server as "fumox-server"
    participant Pool as "Health pool"
    participant Sqlite as "SQLite"

    Orchestrator->>Server: "GET /healthz"
    Server->>Pool: "Acquire connection (≤2s)"
    Pool->>Sqlite: "SELECT 1"
    Sqlite-->>Pool: "Row"
    Pool-->>Server: "Success"
    Server-->>Orchestrator: "200 ok"

    Note over Orchestrator,Server: Busy or unavailable returns 503 and saturated render pool does not affect health.
```

**Diagram sources**
- [crates/fumox-server/src/serve.rs:200-260](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L200-L260)

**Section sources**
- [crates/fumox-server/src/main.rs:35-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L35-L60)
- [crates/fumox-server/src/serve.rs:200-260](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L200-L260)
- [crates/fumox-probe/src/main.rs:180-240](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L180-L240)

## Deployment and Shutdown Coordination

### What Operators Coordinate

Even though the binaries do not call each other, operators should still coordinate:

| Item | Recommended Rule | Why |
|---|---|---|
| Config paths | Point both processes at the same effective configuration. | Separate paths cause silent divergence in database path, retention windows, and network settings. |
| `FUMOX_CONFIG` | Ensure it resolves identically in each container/service definition. | A missing default can hide that a container uses a different working directory. |
| Database volume | Mount read/write access for both processes. | Both processes create or open the WAL and sidecar files. |
| Probe permissions | Allow the probe to write only its intended tables. | The SQLite authorizer enforces this; deployment ACLs should not grant broader rights. |
| Startup ordering | Migrate before relying on fresh schema features. | Both processes run migrations; migration races for the exclusive writer are retried briefly. |
| Shutdown windows | Leave enough grace time for `/sub` exports and admin SSE streams. | Hard termination skips drain completion and shutdown logging. |

### Container Orchestration

Docker and Kubernetes assets ship example pod and container definitions. They illustrate that:

- `fumox-server` exposes public and admin ports.
- `fumox-probe` is usually not exposed directly.
- Shared volumes carry database, GeoIP, and sometimes meow state.
- Environment variables come from compose or Kubernetes secrets/configmaps.

No manifest creates a direct HTTP dependency between the server and probe containers at startup. The only implicit coupling is the schema version they both expect.

## Troubleshooting Guide

### Misaligned Configurations

**Symptoms:**

- The server shows one database path but the probe creates another.
- One process ignores `FUMOX_*` variables present in the other.
- `--print-config` differs between services.

**Checks:**

1. Run `fumox-server --print-config` and compare it with `fumox-probe --print-config`.
2. Compare the logged `config` path and database `path`.
3. Check whether one service was started with `--config` while the other relied on `FUMOX_CONFIG` or the default.
4. Verify all `FUMOX_*` variables visible to each process in the orchestrator or environment dump.

**Likely causes:**

- Separate compose services with different `working_dir` values.
- Missing or empty `FUMOX_CONFIG`.
- Different shell sessions applying environment overrides only to one daemon.
- Admin panel changing settings through the UI when the process reloaded live configuration differently than the CLI-started instance.

**Resolution:**

Use identical configuration entry points. Prefer passing the same TOML path to both processes, and pin environment overrides explicitly.

**Section sources**
- [crates/fumox-core/src/bootstrap.rs:15-96](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/bootstrap.rs#L15-L96)
- [crates/fumox-core/src/config.rs:60-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L60-L110)

### Migration Ordering Conflicts

**Symptoms:**

- Probe fails to start with `SQLITE_BUSY` during migration.
- Schema mismatch after partial rollout.
- Admin panel renders errors for newly added tables or indexes.

**Behavior:**

- The server owns normal migrations.
- The probe opens an unrestricted connection for migrations before applying the authorizer.
- If the schema migration fails with `SQLITE_BUSY`, the probe retries up to 10 times with one-second sleeps.
- Other errors are immediate and unretried.

**Checks:**

1. Confirm both processes see the same WAL database file.
2. Check migration timestamps and checksums in the migration series.
3. Avoid editing SQLite manually; the project includes a migration-repair tool when needed.
4. Validate rollback strategy: newer probe code may depend on newer schemas than an older server release expects.

**Resolution:**

Coordinate releases by process version, not just image tags, or ensure deployments upgrade servers and probes consistently. Use the migration repair tool only after inspecting the checksum mismatch.

**Section sources**
- [crates/fumox-core/src/db.rs:60-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L60-L110)

### Probe Unable to Write Expected Columns

**Symptoms:**

- The probe updates nothing despite measuring proxies.
- SQLite logs contain an authorizer denial.
- Result tables grow while proxy health rows stay unchanged.

**Cause:**

The probe pool applies an authorizer that denies writes outside its explicit allow-list. If a column name is not whitelisted for `UPDATE proxies`, the probe cannot update it.

**Checklist:**

1. Confirm the change belongs to the probe, not subscription content.
2. Inspect the `rules` table mapping for the `proxies` table and its allowed columns.
3. Verify whether the column is meant to be written by the server’s Geo resolver instead; egress country/asns are server-owned and intentionally not probe-writable.
4. Add the column to the guard rules only if it is genuinely probe-owned state.

**Section sources**
- [crates/fumox-core/src/sqlite_guard.rs:60-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/sqlite_guard.rs#L60-L140)

### Meow-RS Backoff Does Not Clear After Recovery

**Symptoms:**

- T2 checks remain paused after the engine returns.
- Logs show “meow-rs recovered” only after several cycles.
- `meta` contains old `MEOW_RETRY_AT` or `BACKOFF_SECS` keys.

**Expected behavior:**

- Per-batch blips are grouped and classified by the batch liveness ping.
- Once recovery occurs, in-memory state resets and the mirror to `meta` clears the outage stamp.
- Damaged meta values are parsed loosely and treated as absent, but are logged.

**Checks:**

1. Review `meta` keys for invalid numbers.
2. Confirm the probe is actually reaching the engine again; otherwise each cycle will rearm backoff.
3. Check whether multiple ServiceUnavailable outcomes in one batch pushed the abort threshold.

**Section sources**
- [crates/fumox-probe/src/main.rs:300-442](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L300-L442)

### Graceful Shutdown Windows Are Too Short

**Symptoms:**

- Export downloads are truncated.
- Admin SSE stream does not receive the last events.
- Final shutdown logs are omitted.

**Cause:**

The server uses a fixed 10-second drain deadline. Requests without clean closure or very slow writers can delay it, and an external supervisor may kill the process before expiration.

**Recommendations:**

- Increase the orchestrator kill grace period beyond 10 seconds.
- Size database pools and render deadlines appropriately so `/healthz` reflects true liveness, not transient render load.
- Use `/healthz` only for liveness, and higher-level readiness checks separately if the application needs longer warmup or draining behavior.

**Section sources**
- [crates/fumox-server/src/main.rs:35-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L35-L60)
- [crates/fumox-server/src/main.rs:120-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L120-L190)
- [crates/fumox-server/src/serve.rs:200-260](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L200-L260)

## Conclusion

The most important architectural property is that SQLite is not merely a persistence layer; it is the interprocess protocol. `fumox-server` owns request-facing routing, authentication, admin UI, ingestion scheduling, public exports, and subscription content. `fumox-probe` owns proxy health evolution, quarantine transitions, sampling, tunnel verification, and restart-safe backoff state.

This design avoids tight coupling:

- A misbehaving public route cannot crash the probe.
- A probe outage temporarily degrades freshness but does not poison subscription rendering.
- Schema evolution can be observed through migration logs and checksum handling rather than hidden IPC failures.
- Operators diagnose misconfiguration by comparing the two boot journals and shared metadata, rather than tracing cross-process messages that do not exist.

The trade-offs are real. There is no instant cross-process cache, no direct health signal from probe to server, and no single global transaction across fetch ingestion and proxy scoring. Correctness instead relies on committed WAL state, well-bounded concurrency, careful retention policies, and an authorizer that confines the probe to its intended responsibility.