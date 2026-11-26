# Background Fetching and Scheduling

<cite>
**Referenced Files in This Document**   
- [scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
- [fetcher.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs)
- [config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs)
- [sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs)
- [fetch_log.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs)
- [retention.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [System Architecture](#system-architecture)
3. [Background Scheduling Lifecycle](#background-scheduling-lifecycle)
4. [Fetcher and HTTP Execution](#fetcher-and-http-execution)
5. [Result Ingestion, Journaling, and Backoff](#result-ingestion-journaling-and-backoff)
6. [Configuration Reference](#configuration-reference)
7. [Data Models and Persistence](#data-models-and-persistence)
8. [UI Badges and Admin Navigation](#ui-badges-and-admin-navigation)
9. [Performance Characteristics](#performance-characteristics)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Conclusion](#conclusion)

## Introduction

Fumox periodically refreshes proxy sources so administrators can consume updated lists through profiles and subscription endpoints. The background fetching subsystem is split into three cooperating layers:

| Layer | Responsibility | Main files |
|---|---|---|
| Scheduler | Picks enabled sources that are due, enforces concurrency, per-source backoff, forced refresh throttling, journal retention, and failure-history queries. | `crates/fumox-server/src/scheduler.rs` |
| Fetcher | Executes one URL with SSRF protection, IPv4/IPv6 policy, redirect vetting, timeouts, decompression-safe streaming, retry backoff, and error classification. | `crates/fumox-server/src/fetcher.rs` |
| Ingester | Coordinates fetch → decode → parse → reconcile → database update → probe queue → journal entry. It also owns source freshness logic and stores result metrics. | `crates/fumox-server/src/ingest.rs` |

The scheduler runs indefinitely alongside the server process. Every ~30 seconds it scans enabled sources and fetches those whose configured cache time has expired; sources whose last attempt failed are additionally held back by an exponential failure backoff. An administrator can trigger an immediate refresh per source, which bypasses ordinary backoff but still honors a short minimum interval between two forced refreshes.

## System Architecture

```mermaid
graph TB
    subgraph "Server Background Tasks"
        TICK["Scheduler tick<br/>Every 30 s"]
        RETENTION["Retention sweep"]
        FORCED["Refresh now channel"]
    end

    subgraph "Scheduling"
        SWEEP["Sweep enabled sources"]
        DUE["Apply TTL + failure backoff"]
        SEMAPHORE["[fetch].max_concurrency"]
        GUARD["Per-source in-flight guard"]
    end

    subgraph "Ingest Pipeline"
        INGEST["ingest_source()"]
        FRESH["source_is_fresh()"]
        FETCH["fetcher.fetch()"]
        PARSE["Decode / Parse / Filter"]
        RECON["Reconcile / Write sources"]
        QUEUE["Priority probe queue"]
        JOURNAL["Write fetch_log + source row"]
    end

    subgraph "External Targets"
        UPSTREAM["Source URL"]
        DNS["DNS resolver"]
        DB["SQLite (sources, fetch_log,<br/>probe_requests, proxies)"]
    end

    TICK --> SWEEP
    RETENTION --> DB
    FORCED --> SWEEP
    SWEEP --> DUE
    DUE --> SEMAPHORE
    SEMAPHORE --> GUARD
    GUARD --> INGEST
    INGEST --> FRESH
    FRESH --> FETCH
    FETCH --> UPSTREAM
    FETCH --> DNS
    FETCH --> PARSE
    PARSE --> RECON
    RECON --> QUEUE
    RECON --> JOURNAL
    INGEST --> DB
    PARSE --> DB
```

**Diagram sources**
- [scheduler.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L200)
- [ingest.rs:90-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L90-L200)
- [fetcher.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L120)

## Background Scheduling Lifecycle

The scheduler owns several periodic activities around one main loop:

| Periodic activity | Frequency | Purpose |
|---|---:|---|
| Source sweep | 30 seconds | Find enabled sources whose TTL since last successful fetch has elapsed. |
| Retention sweep | `[probe].retention_interval_secs`, minimum 60 seconds | Delete old `fetch_log` rows, settled/stale probe request rows, and optionally purge removed-proxy rows. |
| Geo backfill | Every 6 hours | Resolve missing egress and target geo data within a bounded budget. |
| Forced refresh channel | Asynchronous event from admin UI | Immediately schedule a refresh for a particular source id, subject to deduplication and throttling. |

### Sweep and Due-Check Flow

```mermaid
flowchart TD
    Start(["Scheduler tick"]) --> LoadEnabled["Load all enabled sources"]
    LoadEnabled --> ForEach["For each enabled source"]
    ForEach --> TtlCheck{"TTL since last success<br/>has elapsed?"}
    TtlCheck -->|No| Skip["Not due"]
    TtlCheck -->|Yes| HasErrors{"Has previous error_class?"}
    HasErrors -->|No| IsDue["Mark as due"]
    HasErrors -->|Yes| ReadHistory["Read recent fetch_log rows"]
    ReadHistory --> HistoryOk{"History readable?"}
    HistoryOk -->|No| HeldBack["Hold source back:<br/>do not risk more requests"]
    HistoryOk -->|Yes| CountFails["Count consecutive failures<br/>from newest row backwards"]
    CountFails --> Backoff{"Has the exponential backoff<br/>elapsed since last attempt?"}
    Backoff -->|No| HeldBack
    Backoff -->|Yes| IsDue
    Skip --> Next["Next source"]
    HeldBack --> Next
    IsDue --> Collect["Collect due sources"]
    Next --> Collect
    Collect --> Semaphore["Acquire semaphore up to [fetch].max_concurrency"]
    Semaphore --> Guard["Try per-source in-flight guard"]
    Guard --> Ingest["Spawn ingest task"]
```

**Diagram sources**
- [scheduler.rs:130-300](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L130-L300)

Key scheduling decisions:

- Ordinary refreshes require both TTL expiration *and* backoff expiration.
- If the source has no previous error record, only TTL applies.
- If fetch history cannot be read, the source is conservatively held back instead of being retried immediately.
- A source whose configuration was changed after its last failure is treated as already eligible because `updated_at` takes precedence over backoff.
- Concurrency is global across sources via `[fetch].max_concurrency`; every queued task waits on the same semaphore.
- Per-source duplicate fetches are prevented: the same source id may only have one active ingestion at a time.
- Forced refreshes cannot fire again until five seconds have passed since the previous accepted forced refresh.

### Forced Refresh Behavior

The admin panel sends a source identifier to the scheduler over a bounded channel. The handler:

1. Looks up the source row.
2. Rejects unknown ids.
3. Applies the forced-refresh throttle.
4. Acquires the per-source in-flight guard.
5. Publishes `FETCH_QUEUED` if a permit must be waited for.
6. Publishes `FETCH_STARTED` once the fetch begins.
7. Publishes either `FETCH_DONE` or `FETCH_FAILED` when complete.
8. Classifies ingest panics as a `panic` error class.

This distinction matters for operators: “queued” means a concurrency permit is unavailable; “started” means the fetch has actually begun; “failed” covers network, server, client, parse, storage, timeout, and panic cases.

**Section sources**
- [scheduler.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L200)
- [scheduler.rs:591-1018](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L591-L1018)

## Fetcher and HTTP Execution

The fetcher is responsible for safely retrieving one source URL. Its most important design contract is:

- Only `http` and `https` URLs are allowed.
- Hosts are resolved under the configured DNS timeout.
- Every resolved address is vetted against SSRF rules before connection.
- The chosen IP address is pinned into the `reqwest` client via hostname resolution override, closing the DNS rebinding window between vetting and dial.
- Environment proxies (`HTTP_PROXY`, `ALL_PROXY`, etc.) are explicitly disabled.
- Redirect responses are followed manually, at least up to five hops, so each hop is re-vetted.
- Response streaming is limited to `[fetch].max_response_bytes`.
- Network and recoverable server errors retry exponentially.
- Permanent client errors, malformed addresses, unsupported schemes, oversized URLs, and response-size violations do not retry.

### Retry and Budget Policy

```mermaid
flowchart TD
    Entry(["fetch(url, headers, ip_family)"])
    Entry --> CheckBudget["Set wall-clock deadline<br/>MAX_FETCH_BUDGET = 180 s"]
    CheckBudget --> BuildHop["Vet host + resolve + SSRF gate"]
    BuildHop --> Send["Send HTTPS request with timeouts"]
    Send --> Status{"Status code"}
    Status -->|"3xx"| Redirect["Follow redirect manually"]
    Redirect --> MaxRedirects{"Within redirect limit?"}
    MaxRedirects -->|Yes| BuildHop
    MaxRedirects -->|No| TooMany["Fail with 508 Loop Detected"]
    Status -->|"5xx, 408, 429"| Retryable{"Recoverable?"}
    Status -->|"Other non-2xx"| ClientErr["Client error"]
    Retryable -->|Yes| Backoff["Exponential base × 2^attempt"]
    Retryable -->|No| FailPermanent["Fail without retry"]
    Backoff --> EnoughTime{"Backoff fits in remaining budget?"}
    EnoughTime -->|Yes| Sleep["Sleep then retry"]
    EnoughTime -->|No| BudgetExhausted["Fail with budget exhausted"]
    Sleep --> BuildHop
    ClientErr --> FailPermanent
    Status -->|"200 OK"| Stream["Stream body up to size cap"]
    Stream --> Success["Return FetchedPayload"]
```

**Diagram sources**
- [fetcher.rs:80-240](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L80-L240)
- [fetcher.rs:260-589](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L260-L589)

Important execution characteristics:

| Parameter | Bound | Effect |
|---|---|---|
| `connect_timeout_secs` | Fixed per-request | Controls TCP/TLS handshake. |
| `read_timeout_secs` | Combined with scheduler ingest budget | Acts as whole-request timeout per attempt. |
| `max_retries` | Effective maximum 16 plus one initial attempt | Excessive values are capped with a warning. |
| `retry_base_backoff_ms` | Doubles each attempt, capped at 60 seconds | Base exponential delay. |
| MAX_FETCH_BUDGET | 180 seconds hard ceiling | Entire fetch, including retries and sleeps. |
| MAX_REDIRECTS | 5 hops | Prevents redirect loops. |
| MAX_URL_LEN | 2048 bytes | Prevents URL explosion during redirects. |
| max_response_bytes | Configurable size cap | Protects against decompression bombs and large payloads. |
| ip_family | `any`, `ipv4`, or `ipv6` | Strict selection after SSRF vetting. |

SSRF rejection has two forms:

- **Policy**: The host resolves to a private, link-local, loopback, or otherwise disallowed address.
- **Transient**: DNS resolution failed or timed out; this is classified as transient enough to potentially retry depending on outer retry policy.

Both rejected paths report an HTTP-style client error in fetch logs with status 403 and a reason explaining why the address was refused, rather than leaving the operator guessing about an upstream status.

**Section sources**
- [fetcher.rs:1-240](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L240)
- [fetcher.rs:240-589](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L240-L589)
- [config.rs:1100-1240](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1100-L1240)

## Result Ingestion, Journaling, and Backoff

### Ingest Stages

One ingestion run follows a strict sequence. Importantly, the `last_fetched_at` timestamp is written only after successful parse and database reconciliation, so a transient storage failure does not prevent future non-forced refreshes.

1. **Freshness check** – If the payload is still fresh according to `[cache_ttl_seconds]` and the call is not forced, skip fetch entirely.
2. **Fetch** – Execute HTTP retrieval with retry backoff.
3. **Parse** – Decode and classify content (URI list, Clash YAML, sing-box JSON, etc.).
4. **Filter** – Apply protocol allowlists and pipeline drop rules.
5. **Reconcile** – Insert, update, or remove proxy rows in SQLite.
6. **Probe queue** – Enqueue newly inserted `unknown` proxies for priority health checking.
7. **Journal** – Record fetch attempt, success, byte count, duration, attempts, and error metadata.

```mermaid
sequenceDiagram
    participant Scheduler as "Scheduler"
    participant Ingester as "ingest_source"
    participant Fetcher as "Fetcher"
    participant Parser as "Format parser"
    participant Repo as "Repositories"
    participant Db as "SQLite"
    participant Logs as "Event bus"

    Scheduler->>Ingester: ingest_source(source, force?)
    Ingester->>Ingester: source_is_fresh(now, last_fetched_at, ttl)
    alt Fresh snapshot
        Ingester-->>Scheduler: Ok { duration_ms=None }
    else Not fresh
        Ingester->>Fetcher: fetch(url, headers, family)
        Fetcher->>Db: DNS + SSRF gate + connect
        Fetcher-->>Ingester: Payload or classified error
        alt Successful fetch
            Ingester->>Parser: decode/parse/filter
            Ingester->>Repo: reconcile proxies
            Repo->>Db: insert/update/remove
            Ingester->>Logs: FETCH_DONE
            Repo->>Db: write fetch_log + source timestamps
        else Fetch or parse failure
            Ingester->>Repo: journal_failure / journal_parse_failure
            Ingester->>Logs: FETCH_FAILED
        end
    end
```

**Diagram sources**
- [ingest.rs:90-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L90-L200)
- [scheduler.rs:860-1018](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L860-L1018)

### Failure Classification and Recoverability

The system deliberately separates two concepts:

- **Error class** – How the journal groups the failure: `network`, `http_server`, or `http_client`.
- **Recoverability** – Whether the fetcher will retry that specific failure.

| Failure kind | Error class | Recoverable? | Typical fix |
|---|---|---:|---|
| DNS failure | `network` | Depends on `permanent` flag | Resolver or DNS config |
| SSL/TLS failure | `network` | Usually temporary unless certificate is invalid | Certificate authority, chain, SNI, time |
| Timeout | `network` | Temporarily recoverable | Improve latency or adjust timeouts |
| 401 / 403 / 404 / malformed URL | `http_client` | No | Fix URL, credentials, or feed existence |
| Oversized URL after redirect | `http_client` | No | Remove redirect chains |
| SSRF-blocked address | `http_client` | No | Adjust `allow_private_urls` or source URL |
| 5xx server error | `http_server` | Yes | Upstream recovery |
| 408 request timeout | `http_server` | Yes | Transient server load |
| 429 too many requests | `http_server` | Yes | Rate-limit backoff |
| Response exceeds size cap | `http_server` | No | Increase `max_response_bytes` only if safe |

Note that 401/403/404 are considered terminal for retries because changing the request repeatedly cannot plausibly make a dead endpoint succeed. This is separate from scheduler-level backoff: even though scheduler backoff treats such entries as failures, they remain permanent from the fetcher’s perspective.

### Backoff Formula

The scheduler’s backoff uses exponential growth starting at 60 seconds, doubling for consecutive failures, capped at 1 hour. This makes repeated failure less harmful than constant 30-second sweeps while ensuring that a recovered endpoint is eventually retried.

| Consecutive failures | Minimum backoff |
|---:|---:|
| 1 | 60 seconds |
| 2 | 120 seconds |
| 3 | 240 seconds |
| 4 | 480 seconds |
| 5 | 960 seconds |
| ... | Doubling continues |
| ≥12 | 3600 seconds |

If there are no recorded failures, only ordinary TTL matters. If there is no journal history, only TTL matters.

**Section sources**
- [ingest.rs:90-300](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L90-L300)
- [ingest.rs:340-360](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L340-L360)
- [scheduler.rs:60-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L60-L180)
- [scheduler.rs:420-600](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L420-L600)

## Configuration Reference

All configuration is layered: built-in defaults, optional TOML file, then `FUMOX_*` environment variables with `__` as section separator. Unknown keys cause startup validation errors to catch typos early.

### Source Fetch Schedule

| Setting | Scope | Meaning |
|---|---|---|
| `[fetch].max_concurrency` | Global | Number of sources fetched simultaneously. |
| `[fetch].user_agent` | Default per-fetch | User-Agent header unless overridden per source. |
| `[fetch].ip_family` | Default per-source | Preferred IP family: `any`, `ipv4`, or `ipv6`. |

Per-source settings:

| Field | Storage | Effect |
|---|---|---|
| `cache_ttl_seconds` | `sources.cache_ttl_seconds` | Time between successful fetches before normal refresh. |
| `encoding` | `sources.encoding` | Expected input encoding (`auto`, `plain`, `base64`). |
| `input_format` | `sources.input_format` | Force URI list, Clash YAML, or sing-box JSON. |
| `protocols` | `sources.protocols` | Allowlist of supported schemes (`vless`, `trojan`, etc.). |
| `tags` | `sources.tags` | Administrative tags for filtering. |
| `pipeline` | `sources.pipeline` | Processing rules including drop rules. |
| `headers` | `sources.headers` | Extra HTTP headers such as `Authorization`. |
| `ip_family` | `sources.ip_family` | Override the deployment default for this source. |

### Timeout and Retry Settings

| Setting | Meaning |
|---|---|
| `[fetch].connect_timeout_secs` | TCP/TLS connection timeout. |
| `[fetch].read_timeout_secs` | Whole-request timeout applied per attempt. |
| `[fetch].max_response_bytes` | Hard decompressed-response size cap. |
| `[fetch].max_retries` | Maximum recoverable retries; effective ceiling is 16. |
| `[fetch].retry_base_backoff_ms` | Initial exponential backoff step. |

The overall per-ingest budget is derived from `(connect + read) × (retries + 1)`, clamped to the fetcher’s 180-second ceiling, plus 120 seconds of headroom for database work. Once that budget expires, the ingestion is abandoned and reported as a timeout.

### DNS, Proxy, and Network Settings

| Setting | Meaning |
|---|---|
| `[network].dns_timeout_secs` | DNS lookup timeout used by SSRF and geolocation; zero falls back to `[geo].dns_timeout_secs`, minimum one second. |
| `[server].trust_proxy_ips` | CIDRs trusted to set forwarded-client headers. |
| `[server].trust_proxy_header` | Which forwarded header the trusted peer writes. |
| `[server].rate_limit.limit` | Public request rate limiting. |
| `[server].auth_fail_rate_limit.limit` | Brute-force protection for access-token failures. |

Environment proxies are intentionally disabled for source fetchers to avoid routing traffic outside the vetted address path.

### Retention Settings

| Setting | Effect |
|---|---|
| `[retention].fetch_log_days` | Delete `fetch_log` entries older than this window. |
| `[retention].removed_proxies_days` | Periodically delete permanently removed proxies past this TTL. Zero disables automatic deletion. |
| `[probe].queue_stale_days` | Delete `probe_requests` older than this window. |
| `[probe].retention_interval_secs` | How often the retention sweep runs. |

The shared retention sweep runs in this order:

1. Purge `fetch_log` older than the window.
2. Drop settled `probe_requests` for proxies no longer in `unknown`.
3. Drop stale `probe_requests` beyond their age window.
4. On the server side, additionally purge removed-proxy rows past their removal TTL.

**Section sources**
- [config.rs:1100-1300](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1100-L1300)
- [config.rs:201-582](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L201-L582)
- [retention.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L120)

## Data Models and Persistence

### Source Row State

The `Source` model contains all state used during scheduled refresh:

| Field | Role in fetching |
|---|---|
| `enabled` | Scheduler scans only enabled rows. |
| `url` | Fetch target. |
| `encoding` / `input_format` | Decode strategy. |
| `protocols` | Protocol filter. |
| `cache_ttl_seconds` | TTL freshness threshold. |
| `pipeline` | Parsing and drop-stage processing. |
| `headers` | Extra HTTP request headers. |
| `ip_family` | Address-family preference. |
| `created_at` / `updated_at` | Edit tracking and admin change detection. |
| `last_fetched_at` | Last successful fetch timestamp. |
| `last_error` | Most recent human-readable error shown in UI. |
| `error_class` | Coarse failure category. |

Changes to fetch-relevant fields invalidate the freshness stamp, so the next refresh performs a new network fetch. Cosmetic changes like name or slug do not reset `last_fetched_at`.

### Fetch Log Columns

| Column | Meaning |
|---|---|
| `source_id` | Source row identity. |
| `fetched_at` | Attempt timestamp. |
| `ok` | Success indicator. |
| `http_status` | Upstream status if available. |
| `bytes` | Response size before parsing. |
| `proxies_found` | Number of kept proxies produced. |
| `error` | Human-readable failure message. |
| `error_class` | Network/server/client group. |
| `duration_ms` | Wall-clock attempt duration. |
| `attempts` | Total HTTP attempts for one ingest run. |

### Retention Outcome

| Field | Meaning |
|---|---|
| `fetch_log` | Rows removed from `fetch_log`. |
| `probe_requests` | Rows removed from `probe_requests`. |
| `error` | First retention failure encountered. |

**Section sources**
- [models.rs:530-700](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L530-L700)
- [fetch_log.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L120)
- [sources.rs:201-360](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L201-L360)
- [retention.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L120)

## UI Badges and Admin Navigation

Operators interact with the subsystem through three primary views:

| View | What it shows | How to navigate |
|---|---|---|
| Sources list | Enabled/disabled toggle, name, URL, TTL, last-fetched timestamp, latest error class, linked proxy count. | Admin panel → Sources |
| Source detail | Full settings, logs, last error, and forced refresh control. | Click a source in the Sources list |
| Global fetch log | Paged, filtered view of all fetch attempts. | Admin panel → Logs → Fetch logs |
| Probe dashboard | Scheduler cycle timestamp, retention rotation results, retention errors, query counts. | Admin panel → Probe |

Badge semantics:

- **Last error** on the source card is sourced from `sources.last_error`.
- **Error class badge** is sourced from `sources.error_class`.
- **Fetching/in-flight** status comes from the scheduler’s in-flight source map, which includes tasks waiting for concurrency permits.
- **Duration badges** appear where attempts measure real time, including refresh outcomes and fetch log entries.
- **Next retry hint** is computed from the scheduler’s failure history and displayed beside failing sources so operators can distinguish “held by backoff” from “never tried again.”

The fetch log supports filtering by:

- Success or failure.
- Exact error class.
- Single source.
- Keyset-based pagination.

**Section sources**
- [scheduler.rs:1018-1200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1018-L1200)
- [fetch_log.rs:120-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L120-L320)
- [sources.rs:360-500](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L360-L500)

## Performance Characteristics

### Concurrency Bounding

A high `[fetch].max_concurrency` value can saturate outbound connections and overload upstream providers. Each concurrent fetch holds:

- One semaphore permit.
- One per-source in-flight mark.
- One ingest budget (network + parse + database).
- Memory for the response body up to `[fetch].max_response_bytes`.

The scheduler itself drains every spawned ingestion task, which prevents runaway task accumulation inside one sweep, but the global limit remains essential.

### CPU, Memory, and Disk

- Source listing is ordered by creation and does not paginate; very large source catalogs increase scan cost.
- Fetch logs are paged using keyset cursors to avoid offset-heavy queries.
- Retention deletes `fetch_log` in batches of 10,000 to avoid holding the SQLite lock and WAL unbounded.
- Probe queue cleanup distinguishes settled entries from globally stale entries.
- Geo backfill is independent, detached, and bounded to avoid interfering with public request latency.

### Tuning Recommendations

| Symptom | Recommended adjustment |
|---|---|
| Upstream provider returns 429 | Reduce `[fetch].max_concurrency` or increase `[fetch].retry_base_backoff_ms`. |
| Frequent timeouts | Increase `connect_timeout_secs` and `read_timeout_secs` only if latency is expected, or investigate DNS/network. |
| Very large responses crash parser or memory | Lower `max_response_bytes` to protect the process. |
| Same source never retries | Verify whether it reached the 16-retry cap, hit the 180-second budget, or has a permanent error class. |
| Scheduler appears stuck | Check whether retained sweeps are skipped or a background task panicked. |
| Fetch log grows without bound | Reduce `fetch_log_days` or increase retention frequency. |

**Section sources**
- [scheduler.rs:591-1018](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L591-L1018)
- [fetch_log.rs:480-500](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L480-L500)
- [fetcher.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L60-L120)

## Troubleshooting Guide

### Flaky Sources

**Symptoms:**
- Intermittent `http_server` errors.
- Delayed success after several attempts.
- Repeated retries across successive scheduler sweeps.

**Likely causes:**
- Temporary upstream congestion, scaling events, or CDN blips.
- Rate limiting returning 408/429.
- Misconfigured retry base backoff causing bursts.

**Diagnosis:**
- Open Admin → Logs → Fetch logs and filter by source.
- Compare `duration_ms`, `attempts`, and `http_status`.
- Confirm whether the final error is `http_server` (potentially recoverable) or `http_client`/`network permanent` (likely terminal).

**Actions:**
- If 429 is common, reduce `[fetch].max_concurrency` or increase `[fetch].retry_base_backoff_ms`.
- Avoid increasing retries above the supported ceiling; higher values are silently capped.
- If the backend legitimately needs more wall-clock time, consider a shorter `[fetch].max_retries` and a larger budget-aware setup; however, note the hard 180-second limit.

### DNS Resolution Failures

**Symptoms:**
- Errors reporting DNS resolution failure or inability to resolve.
- `network` error class with transient behavior.
- Sometimes working, sometimes failing.

**Likely causes:**
- Container/container runtime DNS.
- Private DNS service unavailable.
- Extremely slow resolver exceeding `[network].dns_timeout_secs` fallback.

**Diagnosis:**
- Check fetch logs for network error messages.
- Inspect `[network].dns_timeout_secs`. If zero, verify `[geo].dns_timeout_secs`.
- Remember the DNS timeout is clamped to at least one second.

**Actions:**
- Ensure DNS resolvers are reachable from the process host.
- Consider setting `[network].dns_timeout_secs` explicitly rather than relying on the geo fallback.
- Verify environment DNS configuration of the container or systemd sandbox.

### TLS and Certificate Errors

**Symptoms:**
- SSL handshake failure.
- Invalid certificate chain.
- Missing intermediate CA.
- Wrong hostname vs certificate.

**Likely causes:**
- Self-signed certificate for test environments.
- Expired certificates.
- Missing intermediate CA bundle.
- SNI mismatch.

**Diagnosis:**
- Look for a `network` error from the fetch layer.
- Confirm the source URL uses HTTPS and the certificate chain is valid.
- Check server clocks and timezone-related expiry issues.

**Actions:**
- Install a valid certificate chain.
- Avoid exposing internal services behind public-facing HTTPS without proper trust anchors.
- Do not disable TLS checks; the system does not provide an insecure TLS bypass for source fetchers.

### Network Proxies

**Symptoms:**
- Connections leave the expected host/IP.
- Unexpected proxy negotiation behavior.
- Traced connections do not match the source URL host.

**Likely behavior:**
- Source fetchers explicitly ignore environment proxy settings.
- The vetted address is pinned to the request.
- The redirect loop is manual so every hop is re-validated.

**Actions:**
- Do not rely on `HTTP_PROXY`/`ALL_PROXY` for source fetching.
- If an external proxy must be used, deploy an egress proxy in front of the server and ensure the proxy itself is reachable directly.
- Review the fetch logs for SSRF-blocking errors or redirect-chain warnings.

### Excessive Retries

**Symptoms:**
- Long-lived failures lasting close to 3 minutes.
- Large backoff logs.
- Persistent `fetch_failed` events.

**Likely causes:**
- Very large `[fetch].max_retries`.
- Large base backoff.
- Recovering server keeps returning transient errors.

**Diagnosis:**
- Check `attempts` in fetch log.
- Compare measured duration with MAX_FETCH_BUDGET.
- Review whether the failure is `http_server` or `http_client`/`permanent network`.

**Actions:**
- Cap `[fetch].max_retries` at a practical number.
- Tune `[fetch].retry_base_backoff_ms`.
- Treat permanent client or URL-parse failures differently from transient server errors.

### Retention Problems

**Symptoms:**
- Fetch log grows rapidly.
- Rotation reports warnings.
- Dashboard says retention sweep is behind.

**Diagnosis:**
- Check Admin → Probe for the server retention stamp.
- Observe whether `fetch_log rotation failed` or `removals rotation failed` errors are present.
- Review `[retention].fetch_log_days` and `[probe].retention_interval_secs`.

**Actions:**
- Lower `fetch_log_days` for environments with frequent testing.
- Increase retention sweep frequency for very high-volume deployments.
- Investigate SQLite permissions and disk space when rotation fails.

**Section sources**
- [fetcher.rs:200-589](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L200-L589)
- [scheduler.rs:300-600](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L300-L600)
- [retention.rs:120-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L120-L220)
- [ingest.rs:200-360](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L200-L360)

## Conclusion

Fumox’s background fetching subsystem is designed to be conservative about resource use and visibility about failure. The scheduler decides whether a source is due using TTL plus recent error history, the fetcher executes requests behind robust SSRF protection and retry bounds, and the ingester publishes structured results to both SQLite and a UI-driven event stream.

For reliable operation:

- Choose `[fetch].max_concurrency` based on upstream capacity rather than maximum parallelism.
- Keep backoff reasonable so flakiness does not turn into a burst storm.
- Use `fetch_log_days` to keep diagnostics useful without letting logs grow indefinitely.
- Rely on error-class, attempt count, and duration metrics rather than only the final status when diagnosing intermittent sources.
- Treat permanent network and URL-parse failures as configuration problems, not normal upstream volatility.