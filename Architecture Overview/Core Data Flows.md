# Core Data Flows

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
- [fetcher.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs)
- [ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs)
- [ingest_core.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs)
- [serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [cache.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs)
- [geo_download.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs)
- [main_probe.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
- [fetch_log.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs)
- [proxies_repo.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [geo_core.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Data Flow: Source Ingestion](#data-flow-source-ingestion)
6. [Data Flow: Subscription Requests](#data-flow-subscription-requests)
7. [Data Flow: Health Checking](#data-flow-health-checking)
8. [Data Flow: Geo Enrichment](#data-flow-geo-enrichment)
9. [Synchronous vs Asynchronous Boundaries](#synchronous-vs-asynchronous-boundaries)
10. [Error Handling and Inspection Points](#error-handling-and-inspection-points)
11. [Performance Characteristics](#performance-characteristics)
12. [Conclusion](#conclusion)

## Introduction
Fumox is a proxy-subscription service built as a Tokio workspace containing three crates:

| Crate | Responsibility |
|---|---|
| `fumox-core` | Shared domain logic, configuration, SQLite repository abstractions, parsers, formatters, geo resolver, and model types used by both the server and probe processes. |
| `fumox-server` | The subscription server plus admin panel; owns the scheduler, HTTP handlers, in-memory rendering cache, fetcher, background geo downloader, and SSE event bus. |
| `fumox-probe` | A restart-safe health-check daemon that executes T1 TCP/TLS checks, optional T2 tunnels through meow-rs, speed tracing, and lifecycle state transitions. |

The workspace root binds the three crates and declares common dependencies (Tokio + Axum, Reqwest, Sqlx, MaxMind DB, moka cache, Askama templates, base64, regex, etc.). The README confirms the intended operation: scheduled source refreshes, real-time filtering, and structured subscriptions served over HTTP.

**Section sources**
- [README.md:1-122](https://github.com/viktor45/fumox/blob/main/README.md#L1-L122)
- [Cargo.toml:1-141](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L141)

## Project Structure

```mermaid
graph TB
    subgraph "Process: fumox-server"
        SrvMain["Server process<br/>main.rs"]
        Sched["Scheduler<br/>scheduler.rs"]
        Fetcher["Fetcher<br/>fetcher.rs"]
        Ingester["Ingest pipeline<br/>ingest.rs"]
        PublicApi["Public API & admin router<br/>serve.rs"]
        ProcCache["Processed output cache<br/>cache.rs"]
        GeoDL["Geo Lite2 downloader<br/>geo_download.rs"]
        GeoRes["MaxMind geo resolver"]
    end

    subgraph "Process: fumox-probe"
        ProbeMain["Probe main loop<br/>main_probe.rs"]
        Meow["meow-rs REST engine"]
    end

    subgraph "Persistent Layer"
        Sqlite["SQLite<br/>proxies<br/>sources<br/>fetch_log<br/>probe_requests"]
        MMDB["MaxMind .mmdb files"]
    end

    Sched --> Fetcher
    Sched --> Ingester
    Ingester --> Sqlite
    PublicApi --> ProcCache
    PublicApi --> Sqlite
    PublicApi --> GeoRes
    GeoDL --> Sqlite
    ProbeMain --> Sqlite
    ProbeMain --> Meow
    Ingester --> GeoRes
    GeoDL --> MMDB
    GeoRes --> MMDB
    SrvMain --> Sched
    SrvMain --> PublicApi
    SrvMain --> GeoDL
```

**Diagram sources**
- [main.rs:12-53](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L12-L53)
- [scheduler.rs:1-28](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L28)
- [fetcher.rs:1-26](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L26)
- [ingest.rs:1-46](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L1-L46)
- [serve.rs:1-49](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L49)
- [cache.rs:1-29](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L1-L29)
- [geo_download.rs:1-26](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L1-L26)
- [main_probe.rs:1-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L36)

## Core Components
This document treats four principal data flows as the core subsystems:

| Flow | Main Modules | Persistent Tables | Key External Dependency |
|---|---|---|---|
| Source ingestion | `scheduler`, `fetcher`, `ingest`, `repo::fetch_log`, `repo::proxies`, `repo::sources` | `proxies`, `proxy_source_links`, `fetch_log`, `sources.last_fetched_at / last_error` | Remote feed URL |
| Subscription requests | `serve`, `pipeline`, `formats`, `cache` | None per request (read-only) except profiling/admin queries | Local repository and rendered cache |
| Health checking | `fumox-probe::main`, `t1`, `meow`, `speed`, `repo::probe`, `repo::retention` | `proxies.status / fail_count / ladder_*`, `probe_requests` | Optional meow-rs |
| Geo enrichment | `geo_download`, `geo`, `ingest`, `admin` panels where geo data is displayed | `proxies.geo_*`, `meta` startup/download bookkeeping | MaxMind GeoLite2 `.mmdb` files |

These components are coordinated at process startup: the server bootstrap loads configuration, creates a pooled SQLite connection, applies migrations, initializes geo download, constructs the `Fetcher`, starts the scheduler task, and builds public and admin routers before binding listeners.

**Section sources**
- [main.rs:56-118](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L56-L118)
- [proxies_repo.rs:1-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L33)

## Architecture Overview

```mermaid
sequenceDiagram
    participant Admin as "Admin UI"
    participant Server as "fumox-server"
    participant Scheduler as "Background scheduler"
    participant Fetcher as "HTTP fetcher"
    participant Feed as "External feed"
    participant Ingester as "Source ingest"
    participant DB as "SQLite"
    participant Cache as "Rendered-output cache"
    participant Client as "Client app"
    participant Probe as "fumox-probe"
    participant Meow as "meow-rs"

    Admin->>Server: "Refresh" request
    Server->>Scheduler: "refresh_tx.send(id)"
    Scheduler->>Fetcher: "fetch(url)"
    Fetcher->>Feed: "GET / HTTPS"
    Feed-->>Fetcher: "payload"
    Fetcher-->>Scheduler: "FetchedPayload / FetchFailure"
    Scheduler->>Ingester: "ingest_source(source, force)"
    Ingester->>Ingester: "detect format → parse"
    Ingester->>Ingester: "apply pipeline filters/transformation"
    Ingester->>DB: "upsert proxies / links / timestamps"
    Ingester->>DB: "INSERT fetch_log"
    Note over Ingester,DB: "New inserts may be priority-probed"

    Client->>Server: "GET /sub/{id}"
    Server->>Cache: "lookup(sub:key)"
    alt cache hit and fresh
        Cache-->>Server: "Rendered(status/body/headers)"
        Server-->>Client: "Clash YAML / sing-box JSON / URIs / base64"
    else stale
        Cache-->>Server: "Stale entry"
        Server->>Client: "Return stale immediately"
        Server->>Server: "schedule inline re-render"
    end
    Server->>DB: "query active proxies"
    Server->>Ingester: "pipeline + formatting"
```

**Diagram sources**
- [scheduler.rs:1-28](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L28)
- [fetcher.rs:27-125](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L27-L125)
- [ingest.rs:57-127](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L57-L127)
- [serve.rs:1-49](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L49)
- [cache.rs:31-97](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L31-L97)
- [fetch_log.rs:1-22](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L22)

The architecture has a clear split between asynchronous background work and synchronous HTTP request handling. Background tasks drive network-heavy ingestion and probing; HTTP handlers primarily assemble queries, transform rows into response formats, and either serve cached responses or trigger an inline render behind a leader wait. The probe is its own process and communicates with the server only indirectly through SQLite and, optionally, meow-rs.

## Data Flow: Source Ingestion

### End-to-end sequence

```mermaid
sequenceDiagram
    participant Sched as "scheduler::run"
    participant Due as "Due-source selection"
    participant F as "Fetcher.fetch"
    participant Feed as "Remote feed"
    participant Parsers as "Format detection + parser"
    participant Pipeline as "CompiledPipeline"
    participant Repo as "proxies.reconcile_source"
    participant Log as "fetch_log.insert"
    participant Sources as "sources.update"

    Sched->>Sched: "Every 30 s sweep"
    Sched->>Due: "Load enabled sources"
    Due->>Sources: "SELECT sources"
    Sources-->>Due: "enabled sources"
    Due->>Due: "ttl_due + failure_backoff"
    Due-->>Sched: "due set"
    loop one due source
        Sched->>Ingester: "ingest_source(..., force)"
        alt TTL still fresh
            Ingester-->>Sched: "Ok { no fetch }"
        else due
            Ingester->>Parsers: "GET payload"
            Parsers->>F: "HTTP with SSRF protection"
            F->>Feed: "GET url"
            alt success
                Feed-->>F: "bytes"
                F-->>Parsers: "FetchedPayload"
                Parsers->>Parsers: "detect Clash / sing-box / plain / uri"
                Parsers-->>Parsers: "Vec<ProxyEntry>"
                Parsers->>Pipeline: "filter / transform / drop"
                Pipeline-->>Repo: "kept entries (+ kept_geo)"
                Repo->>Repo: "fingerprint-based upsert"
                Repo-->>Ingester: "ReconciliationStats"
                Ingester->>Log: "ok=true, proxies_found, bytes, duration_ms"
                Ingester->>Sources: "last_fetched_at"
                Note over Ingester: "Outcome: downloaded"
            else network/http/server error
                F-->>Parsers: "FetchFailure"
                Parsers->>Log: "ok=false, error_class"
                Parsers-->>Ingester: "Err(InspectOutcome)"
            end
        end
    end
```

**Diagram sources**
- [scheduler.rs:1-115](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L115)
- [fetcher.rs:1-153](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L153)
- [ingest.rs:57-181](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L57-L181)
- [proxies_repo.rs:1-44](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L44)

### Step-by-step trace

1. **Scheduled sweep:** Every 30 seconds the scheduler loads enabled sources and decides which ones are due using `ttl_due`. A source whose last attempt failed is additionally held back by exponential backoff derived from recent `fetch_log` rows; the policy doubles each consecutive failure but caps after 120 × 30 seconds (one hour). A new successful row clears the streak.
2. **Forced refresh bypass:** The admin "Refresh now" action sends a source id over a bounded mpsc channel (`REFRESH_CHANNEL_CAP = 64`). The receiver wakes the scheduler loop, which always hits the network, but per-source in-flight guards prevent duplicate concurrent fetches. An enforced minimum interval protects against rapid clicks.
3. **TTL short-circuit:** If `source_is_fresh(now, last_fetched_at, ttl)` returns true, `ingest_source` returns immediately without touching the network. `last_fetched_at` is only updated *after* parsing and reconciliation succeed, so a transient parse or storage failure cannot suppress future non-forced retries for a full TTL.
4. **Download:** `Fetcher::fetch` performs SSRF validation, capped redirects, size checks, and retry with capped exponential backoff. The whole wall-clock budget for one fetch is `MAX_FETCH_BUDGET = 180` seconds, preventing a broken upstream from holding a scheduler concurrency permit forever. Failures are classified as `network`, `http_server`, or `http_client`; `ResponseTooLarge` counts as server behavior.
5. **Format detection and parsing:** The module comments describe a feed → decode → parse flow into `ProxyEntry`. Supported formats include Clash YAML and sing-box variants, plain URIs, SS, and VMess, parsed under separate modules; unrecognizable or empty content becomes a soft parse failure rather than a crash.
6. **Pipeline filtering:** After parsing, compiled pipeline rules filter, transform, normalize parameters, map ASNs, and drop unwanted entries. Drop-rule semantics follow `IngestPolicy`: when `[ingest].drop_gate` is enabled, a source whose rules discard an entry detaches it without retaining an alive link; otherwise only the probe controls retirement.
7. **Database reconciliation:** `proxies::reconcile_source` upserts entries by fingerprint, refreshes mutable metadata (name, params, raw_line, raw_path, geo facts), updates `proxy_source_links.seen_at` for every retained entry, and marks orphaned rows removed according to the active policy. Inserted IDs may be enqueued for priority probing depending on `refresh_check_limit`.
8. **History recording:** Successful ingests insert an `ok=true` `FetchLogRow` with `proxies_found`, byte count, measured duration, and attempt count. Failed fetches record `ok=false`, the classified `error_class`, and any human-readable error. Parse failures use a separate journal path with a parse-specific message.
9. **Backfill signals:** Successfully reconciled rows can enqueue newly inserted probes. A periodic retention sweep cleans old journal entries from `fetch_log` and `probe_requests` alongside source refresh operations.

### Tables touched

| Table | Operation | Meaning |
|---|---:|---|
| `sources` | Read for enabled list; update `last_fetched_at` | Controls scheduling freshness and backoff history boundaries |
| `proxies` | Upsert by fingerprint; write geo, status metadata; possibly mark `removed` | Final candidate store consumed by subscription rendering and probing |
| `proxy_source_links` | Write `seen_at` for retained entries; delete missing links | Connects a proxy to its owning feed |
| `fetch_log` | Insert per attempt | Operator-journaled feed health and ingestion duration/attempts |

### Error paths

| Failure class | Cause | Behavior | Where operators inspect |
|---|---|---|---|
| `permanent network` | Malformed URL, unsupported scheme, unusable address | Not recoverable; skipped per retry | Source `last_error`, `fetch_log.error_class = Network` |
| Transient network | DNS failure, dial timeout | Retried within budget and schedule | Scheduler backoff, global fetch journal |
| `http_server` | Non-success upstream or oversized response | Retried unless response exceeded cap | Source page, fetch-log filters |
| `http_client` | SSRF block, redirect-loop, client misrouting | Terminal per-class retry decision; unrecoverable paths return original status without caching | Detailed reason in `fetch_log.error` and source error field |
| Parse failure | Unrecognized format, malformed content, zero lines | Soft failure; does not overwrite `last_fetched_at` unless reconciliation succeeds | Source status page; parse-error warning path in subscriptions |
| Storage failure | Database constraint or SQL failure | Journaled separately from successful storage | `StorageFailed` outcome logged by caller |

### Operator inspection points

- **Source list/detail pages** show enablement, TTL, last fetched timestamp, last error, and next retry time when backoff applies.
- **Global fetch journal** supports filtering by ok/error_class/source_id with keyset pagination; order is newest by `fetched_at`, id tie-breaker.
- **Per-source journal** shows attempts for that source.
- **Dashboard** surfaces health information derived from the probe lanes described below.

**Section sources**
- [scheduler.rs:15-115](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L15-L115)
- [scheduler.rs:117-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L117-L200)
- [fetcher.rs:1-153](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L153)
- [ingest.rs:57-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L57-L200)
- [ingest_core.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)
- [fetch_log.rs:1-22](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L22)
- [proxies_repo.rs:1-44](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L44)

## Data Flow: Subscription Requests

### End-to-end sequence

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Router as "serve.rs router"
    participant Handler as "/sub or /src handler"
    participant Rate as "Per-IP rate limiter"
    participant Cache as "Caches.produced"
    participant Render as "Inline renderer"
    participant Repo as "Repository query"
    participant Pipe as "Compiled pipeline"
    participant Format as "Output formatter"

    Client->>Router: "GET /sub/{id} or GET /src/{id}"
    Router->>Rate: "Apply per-IP limit"
    Rate-->>Router: "allow or 429"
    Router->>Handler: "extract id, query, conn info"
    Handler->>Cache: "lookup profile/key"
    alt Hit and fresh
        Cache-->>Handler: "Rendered(status/body/headers)"
        Handler-->>Client: "200 with cached body"
    else Miss or stale
        alt Has stale entry
            Cache-->>Handler: "stale Rendered"
            Handler-->>Client: "200 + X-Fumox-Stale: true"
            Handler->>Render: "schedule background re-render"
        else No entry
            Handler->>Render: "wait for leader (bounded)"
            Render->>Repo: "query active candidates"
            Repo-->>Render: "rows"
            Render->>Pipe: "filter / transform / sort"
            Pipe-->>Render: "candidates"
            Render->>Format: "format as Clash / sing-box / URIs / base64"
            Format-->>Render: "body + content type"
            Render->>Cache: "store Rendered(fresh_until)"
            Render-->>Handler: "rendered"
        end
        Handler-->>Client: "final 200 response"
    end
```

**Diagram sources**
- [serve.rs:46-132](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L46-L132)
- [cache.rs:31-97](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L31-L97)

### Response-format decision logic

| Request | Endpoint pattern | Output produced |
|---|---|---|
| Subscription | `/sub/{token|slug}` | Profile-driven format; Clash YAML or sing-box JSON are primary targets. |
| Raw source | `/src/{token|slug}` | Same family, but sourced from a particular source snapshot instead of a profile. |
| Health export | `/export/alive/{token}`, `/export/ready/{token}` | Capability-tokened aggregate lists. |
| Liveness | `/healthz` | Process-level liveness endpoint independent of renderer load. |

The handler documentation states that `?format=` is forbidden for subscription endpoints because the profile owns the format decision. Clients therefore receive the configured Clash YAML, sing-box JSON, plain URIs, or base64 representation as determined by the requested resource.

### Cache behavior

| Situation | Cache result | Response behavior |
|---|---|---|
| Fresh cache entry | `Rendered.is_fresh` | Direct 200 response with stored body and headers. |
| Stale entry | Entry exists but older than `RENDER_FRESHNESS_CAP_SECS` | Return stale body immediately, set `X-Fumox-Stale: true`, schedule inline re-render. |
| Cache miss, existing inline leader | Leader claim registered | Wait bounded by `WAIT_FOR_LEADER = 30` seconds; winner writes cache, waiters share result. |
| New key being rendered inline | Inline render state registered | Invalidations observe the key’s source index and supersede pre-change renders via generation bumps. |
| Inline render fails | Failed-result TTL of 5 seconds | Repeated requests reuse the same failure verdict instead of repeatedly hitting failing paths. |
| All proxies quarantined or removed | Valid empty output | Returns empty valid body plus `X-Fumox-Warning: all-proxies-quarantined`. |
| Unexpressible entries | Formatted body | Returns warnings and `X-Fumox-Skipped` count of incompatible entries. |

Only positive 200 responses enter the processed cache. Negative outcomes for certain error classes (e.g., unrecoverable client errors) bypass caching and surface the upstream status code or appropriate warnings.

**Section sources**
- [serve.rs:1-49](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L49)
- [serve.rs:132-190](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L132-L190)
- [cache.rs:31-122](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L31-L122)

## Data Flow: Health Checking

### Probe lifecycle overview

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Alive : "T1 TCP/TLS reachability"
    Unknown --> Ready : "T2 tunneled connectivity"
    Unknown --> Quarantine : "fail_count threshold reached"
    Alive --> Ready : "Optional T2 verification"
    Alive --> Quarantine : "failure or unverified T2"
    Ready --> Quarantine : "T2 failure or backoff expiry"
    Quarantine --> Unknown : "ladder step delay"
    Quarantine --> Unknown : "probing revived removal as configured"
    Alive --> Unknown : "scheduled sample check"
    Ready --> Unknown : "scheduled sample check"
```

**Diagram sources**
- [main_probe.rs:1-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L36)
- [proxies_repo.rs:57-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L57-L140)

### Four-pass cycle

| Pass | Candidate set | Work performed | Results written |
|---|---|---|---|
| 1. Quarantine drain | Rows past their `ladder_at` | Promote ladder step toward revival | Updated `ladder_step`, `ladder_at`, potentially revive |
| 2. Priority queue | Newly inserted proxies from ingestion drain | Priority probe of recently seen candidates | Fast-path status transition |
| 3. T1 sample | Selected `unknown`/`alive` samples | TCP connect and TLS handshake | Status, latency, fail counters, `latency_ms`, `last_checked_at` |
| 4. T2 tunnel batch | Candidates eligible for tunnel check | meow-rs REST calls, with backoff if engine unavailable | `status`, `speed_mbps`, `trace_json`, `egress_ip/colo/loc/warp`, `last_t2_failed_at`, `probe_requests` |

### Sequence trace

```mermaid
sequenceDiagram
    participant Probe as "fumox-probe::main"
    participant DB as "SQLite"
    participant Probes as "probe repo"
    participant T1 as "TCP/TLS checker"
    participant Guard as "BatchGuard"
    participant Tunnel as "MeowClient"

    Probe->>DB: "BEGIN probe cycle"
    Probe->>Probes: "select quarantine-due rows"
    Probes-->>Probe: "due rows"
    Probe->>DB: "advance ladder / revive"

    Probe->>Probes: "drain priority queue"
    Probes-->>Probe: "newly inserted proxy ids"
    Probe->>T1: "sample connect + TLS"
    T1-->>Probe: "reachable, latency"
    Probe->>DB: "update status, fail_count, timing"

    Probe->>Probe: "select T2 candidates"
    alt meow-rs available
        loop batch
            Probe->>Tunnel: "POST tunnel test"
            alt success
                Tunnel-->>Probe: "speed + trace"
                Probe->>DB: "update speed, trace, egress, last checked"
            else ServiceUnavailable
                Tunnel->>Guard: "record_unavailable"
            end
        end
        Probe->>DB: "batch liveness ping"
    else backoff armed
        Proxy->>Guard: "skip meow-rs"
        DB->>DB: "mark rows temporarily unavailable"
    end
    Probe->>DB: "commit cycle"
```

**Diagram sources**
- [main_probe.rs:1-145](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L145)

### meow-rs unavailability handling

The probe defines a per-batch `BatchGuard` tracking confirmed engine-unavailable events. Up to `MEOW_ABORT_THRESHOLD = 3` such events abort the rest of the batch under `MEOW_ABORT_REASON = "meow-rs became unavailable mid-batch"`; additional blips (per-request ServiceUnavailable counted up to `MEOW_BLIP_THRESHOLD`) do not charge proxy failures. At batch end a single liveness ping classifies the collected outcomes and arms process-wide backoff so subsequent batches skip meow-rs until the engine recovers. Verdicts are mirrored into the `meta` table so restarts resume the correct backoff state.

When T2 is unavailable or the batch is aborted, rows are recorded as unverified rather than directly quarantined. This preserves fair attribution of probe failures to actual proxy reachability rather than temporary engine outages.

### Speed tracing and history

Speed measurement reads the proxy’s response body as a stream and counts bytes chunk-by-chunk without writing the payload to disk. Trace facts (egress IP, Cloudflare colocation, location country, WARP state) are attached to the proxy row. Each attempt is journaled under `probe_requests`, allowing historical inspection of why a proxy entered or left a given state lane.

**Section sources**
- [main_probe.rs:1-145](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L145)
- [proxies_repo.rs:100-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L100-L180)

## Data Flow: Geo Enrichment

### Start-up and download

```mermaid
flowchart TD
    Start(["Server start"]) --> CheckEnabled{"geo.enabled and auto_download?"}
    CheckEnabled -->|No| RunResolver["Build GeoResolver with provided files"]
    CheckEnabled -->|Yes| ValidateDir{"db_dir present and writable?"}
    ValidateDir -->|No| WarnBad["Log warning, continue without auto-download"]
    ValidateDir -->|Yes| CleanupTmp["Remove orphaned .tmp files"]
    CleanupTmp --> CitySlot["Ensure GeoLite2-City.mmdb"]
    CitySlot --> AsnSlot["Ensure GeoLite2-ASN.mmdb"]
    AsnSlot --> BuildResolver["Build GeoResolver"]
    CheckEnabled --> BuildResolver
    WarnBad --> BuildResolver
```

**Diagram sources**
- [geo_download.rs:1-26](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L1-L26)
- [geo_download.rs:68-133](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L68-L133)
- [main.rs:78-86](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L78-L86)

### Per-host lookup

```mermaid
flowchart TD
    Host["Proxy host"] --> DNSStep["Resolve host via SSRF-aware DNS"]
    DNSStep --> VetIP["Pick vetted resolved IP"]
    VetIP --> CheckDbDir{"MMDB file exists?"}
    CheckDbDir -->|No| NullResult["Return empty GeoInfo"]
    CheckDbDir -->|Yes| ReadMMDB["Open shared Backends.Reader"]
    ReadMMDB --> CountryCity["Country/city lookup"]
    ReadMMDB --> ASN["ASN lookup"]
    CountryCity --> Merge["Merge GeoInfo (country, city, ASN)"]
    ASN --> Merge
    Merge --> Result["Cached fact for host"]
```

**Diagram sources**
- [geo_core.rs:1-29](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L29)
- [geo_core.rs:52-78](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L52-L78)

### Detailed description

| Phase | Module | Behavior |
|---|---|---|
| Database availability | `geo_download::ensure_geo_databases` | Checks whether auto-download is enabled, the directory is writable, and skips downloading otherwise. |
| File validation | `geo_download` | Streams up to `MAX_MMDB_BYTES = 512 MiB`, verifies the MinMind metadata marker and declared database type, validates SHA-256 when configured, and atomically renames the temp file. |
| Resolver construction | `fumox-core::geo::GeoResolver` | Opens one reader per directory once; degrades to a no-op if no database can be opened, logging a warning. |
| Host resolution | `geo.rs` | Resolves domains through the shared SSRF resolver, vets addresses, and caches results per host. DNS-negative and lookup-failure paths have separate TTL semantics. |
| Name templating | `geo.rs` | Formats display names using `{flag} {country} {city} {asn} {asn_org} {name}` plus speed/trace placeholders. |

Concurrent lookups are bounded by `GEO_LOOKUP_CONCURRENCY = 32` so large feeds cannot spawn thousands of sockets. Lookups happen mainly during ingestion, keeping admin filters and dashboard geography responsive.

### Tables touched

| Table | Column family | Purpose |
|---|---:|---|
| `proxies` | `geo_country`, `geo_city`, `geo_asn` | Persistent geo facts for the proxy’s host. |
| `proxies` | `geo_attempts`, `last_geo_attempt_at` | Backoff and audit fields around geo lookups. |
| `proxies` (engine side) | `egress_country`, `egress_asn`, `egress_asn_org` | Egress-side enrichment persisted by the server’s backfill path. |
| `meta` | Startup/download keys | Indicates whether geo databases were present and how download/backfill progress is tracked. |

**Section sources**
- [geo_download.rs:68-181](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L68-L181)
- [geo_core.rs:1-78](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L78)
- [geo_core.rs:88-181](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L88-L181)
- [proxies_repo.rs:34-78](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L34-L78)

## Synchronous vs Asynchronous Boundaries

| Boundary | Direction | Semantics |
|---|---|---|
| Scheduler ↔ HTTP handlers | Asynchronous dispatch | Handlers do not block HTTP waits on ingestion; ingestion runs in the spawned `scheduler::run` task. Refresh actions send an id on a bounded channel; excess clicks are dropped. |
| Fetcher ↔ Feed network | Asynchronous I/O | `reqwest` calls with rustls, gzip, brotli, streaming, and query support are awaited inside the scheduler’s concurrency-bounded workload. |
| Subscription handler ↔ Repository | Mostly synchronous transactional reads | Rendering is CPU-bound and uses the local pool; heavy network is absent. A leader-wait mechanism lets concurrent requests share one inline render result. |
| Scheduler ↔ Caches | Asynchronous invalidation | Ingesters invalidate processed cache entries for affected profiles; readers read stale-while-revalidate. |
| HTTP handlers ↔ Scheduler | Fire-and-forget channel | Admin refresh requests do not await fetch completion; they signal the scheduler. |
| Probe ↔ Server | Loose coupling via SQLite | The probe reads and writes the same database and observes meow-rs independently. There is no direct RPC from the server into the probe. |
| Probe ↔ meow-rs | Asynchronous REST calls | Batched T2 checks, with per-request retries, a batch-level liveness probe, and backoff state persisted in `meta`. |

The scheduler is intentionally isolated from the public listener: a stuck feed or slow upstream cannot starve HTTP serving. Conversely, a blocked probe does not stop the subscription server; only its probe-related status transitions and traces are delayed.

**Section sources**
- [main.rs:56-118](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L56-L118)
- [scheduler.rs:15-87](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L15-L87)
- [serve.rs:92-132](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L92-L132)
- [cache.rs:31-97](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L31-L97)
- [main_probe.rs:1-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L36)

## Error Handling and Inspection Points

### Source ingestion errors

| Symptom | Likely cause | Inspection route |
|---|---|---|
| Source never enters due set again | Permanent client-side rejection (SSRF, malformed URL) or sustained failure-history unreadable | Source detail page, global fetch log filtered by source |
| Frequent exponential backoff | Sustained `http_server` or transient network errors | History table of recent attempts; `next_retry_at` computed from journal |
| `parse_error` repeated without `last_fetched_at` advancing | Well-formed HTTP 200 body but unrecognized or empty proxy list | Per-source fetch log error/message; verify format mapping |
| Large response repeatedly rejected | Oversized remote payload beyond cap | `fetcher.rs` error classification and response-size guard |
| Admin Refresh now does not change output immediately | Stale cache still being invalidated or inline render blocked | Admin preview and dashboard; scheduler logs should show queued work |

### Subscription errors

| Symptom | Meaning | User-facing indicators |
|---|---|---|
| `X-Fumox-Stale: true` | Returned an older cached version while re-render proceeds | Expected under load or after recent ingestion |
| Empty subscription | All proxies quarantined or removed | Warning header `all-proxies-quarantined` |
| Partial subscription | Some entries could not be expressed in target format | `incompatible-entries-skipped` warning with count in `X-Fumox-Skipped` |
| Original upstream status | Unrecoverable HTTP-client failure | Not cached; returned directly by handler |
| Parse-warning subscription | Remote payload parsed but flagged as problematic | `X-Fumox-Warning: parse-error` |

### Probe errors

| Symptom | Meaning | Inspector |
|---|---|---|
| T1 unreachable, but no quarantine yet | Consecutive failure counter has not reached threshold | Dashboard proxy cards; history view |
| `unverified` lane entry after T2 batch | Batch had all failures and engine reliability could not be proven | Probe history and quarantine decision log |
| Missing trace facts | meow-rs was unavailable or the tunnel did not complete measurement | Recent `probe_requests` rows; dashboard trace columns |
| Backlogged quota pressure | Cycle exceeding 0.75 of the period budget | Probe logs indicating lane budgets expiring |

### Geo enrichment errors

| Symptom | Meaning | Action |
|---|---|---|
| Warning about missing/unwritable `db_dir` | Auto-download disabled or unsafe directory | Place files in the configured volume (`/shared/geo` in Compose defaults) or configure `[geo].db_dir`. |
| Download failed | Mirror unreachable, checksum mismatch, unauthorized, truncated | Provide files manually; confirm `geo.download_urls` and `sha256`. |
| Geo name unchanged | Host resolved but not in any `.mmdb`, or resolver degraded | Verify MaxMind license and database validity; monitor resolver logs. |

**Section sources**
- [fetcher.rs:125-231](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L125-L231)
- [fetch_log.rs:158-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L158-L200)
- [serve.rs:1-49](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L49)
- [main_probe.rs:82-145](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L82-L145)
- [geo_download.rs:129-181](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L129-L181)

## Performance Characteristics

| Subsystem | Bottleneck control | Observed bound |
|---|---:|---|
| Fetching | Global source-concurrency semaphore; per-fetch budget | 180 seconds wall-clock budget per source fetch including retries and backoff |
| Scheduling | Sweep cadence | 30-second intervals |
| Retry backoff | Exponential doubling limited to one hour | Prevents hammering dead feeds |
| Geo lookup | Concurrency cap | 32 parallel host resolvers per pass |
| Geo download | Streaming cap and age policy | 512 MiB ceiling; ~1-month maximum database age before reload |
| Rendered output cache | Byte-weighted capacity | 64 MiB processed-cache ceiling; 30-second render freshness window |
| Failed render cache | Fixed failure TTL | 5-second cooldown for failing inline renders |
| Probe cycle | Budget is three quarters of the period | Leaves room for sleep gaps and avoids overlapping cycles |
| Admin refresh channel | Bounded channel capacity | 64 pending refreshes; excess drops avoid queue starvation |
| Subscription cache | Size-based eviction, idle timeout | 24-hour idle safety net for abandoned cache entries |

The design favors predictable upper bounds over aggressive performance: scheduler permits, fetch budgets, response caps, concurrency caps, fixed caches, and strict redirect/size validation.

**Section sources**
- [scheduler.rs:15-87](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L15-L87)
- [fetcher.rs:30-52](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L30-L52)
- [geo_core.rs:68-78](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L68-L78)
- [geo_download.rs:78-126](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L78-L126)
- [cache.rs:59-97](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L59-L97)
- [cache.rs:134-176](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L134-L176)
- [main_probe.rs:126-145](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L126-L145)

## Conclusion

The four principal data flows share a consistent design philosophy:

1. **Source ingestion** is asynchronous, bounded, and fully journaled. It transforms heterogeneous feeds into normalized `ProxyEntry` values, persists them under stable fingerprints, and records both success and failure histories.
2. **Subscription requests** are synchronous HTTP workflows backed by an in-memory, byte-capped rendered cache with stale-while-revalidate semantics and targeted invalidation keyed by source ownership.
3. **Health checking** is a separate process with a stateful lifecycle. T1 reachability provides coarse survival information; optional T2 tunneling adds speed, geographic egress context, and richer diagnostics, with a fallback when meow-rs is unavailable.
4. **Geo enrichment** is optional and best-effort. Download occurs at startup, with safe streaming, checksums, and atomic installation; runtime lookups are concurrent, address-sensitive, and strongly cached so they do not degrade subscription throughput.

Operators diagnose ingestion and scheduling through the scheduler’s backoff logic and the global/per-source `fetch_log`; diagnostics for subscription quality come from response headers and warnings; health behavior is visible through dashboard statuses and `probe_requests` history; geo problems appear in startup logs and through the absence of `geo_*` fields on proxy rows. Together, these flows make Fumox a layered transformation pipeline: external feeds → normalized proxies → filtered subscriptions → measurable health states → enriched metadata.