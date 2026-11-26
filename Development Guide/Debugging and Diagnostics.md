# Debugging and Diagnostics

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [crates/fumox-core/src/config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [crates/fumox-core/src/logging.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs)
- [crates/fumox-core/src/models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [crates/fumox-core/src/repo/fetch_log.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs)
- [crates/fumox-core/src/repo/proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [crates/fumox-core/src/repo/sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs)
- [crates/fumox-core/src/geo.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs)
- [crates/fumox-server/src/scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
- [crates/fumox-server/src/events.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs)
- [crates/fumox-server/src/ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs)
- [crates/fumox-server/src/serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [crates/fumox-server/src/admin/handlers/logs.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/logs.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [System Architecture for Diagnostics](#system-architecture-for-diagnostics)
3. [Logging Configuration and Structured Output](#logging-configuration-and-structured-output)
4. [Request Correlation: /sub, /src, Source Fetches, and Probes](#request-correlation-sub-src-source-fetches-and-probes)
5. [Inspecting the Admin Panel Log Viewer](#inspecting-the-admin-panel-log-viewer)
6. [Common Failure Modes](#common-failure-modes)
7. [Direct SQLite Diagnostics](#direct-sqlite-diagnostics)
8. [Concurrency, Throughput, and Cache Diagnostics](#concurrency-throughput-and-cache-diagnostics)
9. [Operational Command Examples](#operational-command-examples)
10. [Safety-Oriented Diagnostics](#safety-oriented-diagnostics)
11. [Troubleshooting Decision Flow](#troubleshooting-decision-flow)
12. [Conclusion](#conclusion)

## Introduction
This guide explains how to diagnose and troubleshoot Fumox at the operational level. It covers log configuration, request-to-fetch correlation, proxy probing diagnostics, admin panel inspection, direct SQLite queries, async concurrency behavior, performance profiling, and security-sensitive verification.

Fumox is organized as a server, a health-check daemon, a shared core library, and an external meow-rs tunnel engine used only by the probe. The database is SQLite running in WAL mode and is the single source of truth across components. The public listener exposes subscription endpoints and a healthcheck; the admin listener exposes the web interface and events stream.

**Section sources**
- [README.md:1-122](https://github.com/viktor45/fumox/blob/main/README.md#L1-L122)
- [USERGUIDE.md:124-200](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L124-L200)

## System Architecture for Diagnostics
At diagnostic time, distinguish three execution paths:

| Path | Owner | Primary evidence | Typical symptoms |
|---|---|---|---|
| Subscription request | `fumox-server` | Response headers, cache status, profile settings | Empty output, unexpected format, stale snapshot warnings |
| Scheduled source fetch | `fumox-server` scheduler | `fetch_log`, `sources.last_error`, source next-retry field | Repeated errors, backoff delays, missing proxies |
| Health check | `fumox-probe` | `proxies.status`, T1/T2 history, quarantine state | A proxy labeled alive but not usable in traffic |

```mermaid
flowchart TB
    Client["Client or operator"] --> Public["Public listener<br/>/healthz /sub/{id} /src/{id}"]
    Admin["Admin browser"] --> AdminApi["Admin API<br/>log viewer /events"]
    Public --> Profile["Profile pipeline<br/>filters → encode"]
    Profile --> Cache["Render cache"]
    Profile --> DB["SQLite WAL"]
    Scheduler["Source scheduler"] --> DB
    Scheduler --> FetchLog["fetch_log journal"]
    Scheduler --> Sources["sources table"]
    Probe["fumox-probe"] --> DB
    Probe --> Meow["meow-rs REST API"]
    Cache -->|stale snapshots| Public
    DB --- Probe
```

**Diagram sources**
- [USERGUIDE.md:124-200](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L124-L200)
- [crates/fumox-server/src/scheduler.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L40)
- [crates/fumox-server/src/serve.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L40)
- [crates/fumox-probe/src/main.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L30)

### How the Pieces Relate to Debugging
- **Schedule drift**: The scheduler checks enabled sources every 30 seconds, then applies TTL and failure backoff. If a source never succeeds, its retry delay grows from about 60 seconds up to one hour. A “refresh now” request is deduplicated per source with a minimum five-second interval.
- **Async fetch concurrency**: Each successful fetch is run concurrently under a semaphore controlled by `[fetch].max_concurrency`. Backpressure is explicit: queued events are published before permits are taken.
- **Probe throughput**: The probe budgets each cycle to 75% of its configured period, splits work into quarantine, coverage, and tunnel lanes, and caps meow-rs unavailability through a batch guard instead of blaming individual proxies on transient engine failures.

**Section sources**
- [crates/fumox-server/src/scheduler.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L40)
- [crates/fumox-server/src/scheduler.rs:180-240](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L180-L240)
- [crates/fumox-probe/src/main.rs:150-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L150-L220)
- [crates/fumox-probe/src/main.rs:240-310](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L240-L310)

## Logging Configuration and Structured Output

### Where Log Level Comes From
The logging subsystem initializes a tracing subscriber using a filter built from:

1. An optional `RUST_LOG` environment variable.
2. The fallback `[log]` level from application configuration.
3. An embedded directive that silences `sqlx::query` debug output while honoring stronger directives set explicitly by the user.

Important rule: if `RUST_LOG` parses successfully, it completely replaces the default filter. That means setting `RUST_LOG=warn` can unintentionally suppress all component logs unless operators intentionally include target names.

When `RUST_LOG` is absent, empty, whitespace-only, or malformed, the process falls back to the configured log level plus `sqlx::query=warn`. Malformed values are reported to standard error so the operator sees a warning rather than silent misbehavior.

### Practical Logging Guidance
| Goal | Recommended approach | What to inspect |
|---|---|---|
| Quiet production service | Use `[log]` level and avoid overriding with `RUST_LOG` | `info`/`warn`/`error` messages |
| Inspect slow SQL without noisy query text | Set `RUST_LOG=sqlx::query=warn,info` | Only slow or explicit warning-level SQL |
| Investigate config loading | Add the relevant target name or enable debug globally | Config path resolution and validation |
| Preserve an operator’s explicit `RUST_LOG` | Do not replace it in deployment scripts | See stderr fallback message when parsing fails |

```mermaid
flowchart TD
    Start(["Process start"]) --> ReadEnv["Read RUST_LOG"]
    ReadEnv --> Parse{"Parses as EnvFilter?"}
    Parse -->|Yes| UseEnv["Use RUST_LOG verbatim"]
    Parse -->|No| WarnErr["Warn on stderr and fall back"]
    Parse -->|Empty/Missing| UseFallback["Use [log] + sqlx::query=warn"]
    WarnErr --> UseFallback
    UseEnv --> Init["Install tracing subscriber"]
    UseFallback --> Init
    Init --> LogEvents["Filtered log events flow to console"]
```

**Diagram sources**
- [crates/fumox-core/src/logging.rs:1-65](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs#L1-L65)

**Section sources**
- [crates/fumox-core/src/logging.rs:1-65](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs#L1-L65)
- [crates/fumox-core/src/logging.rs:67-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/logging.rs#L67-L120)
- [crates/fumox-core/src/config.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L30)

## Request Correlation: /sub, /src, Source Fetches, and Probes
Correlation starts with what you have at hand.

| You know | Trace with | Evidence to collect |
|---|---|---|
| A bad `/sub/{id}` response | Request URL, profile, and response headers | `X-Fumox-Stale`, `X-Fumox-Warning`, `X-Fumox-Skipped`, and HTTP code |
| A bad `/src/{id}` response | Same as above, treating output as a source preview | Headers plus whether the feed was parsed or served stale |
| A specific source’s failures | Source ID, last error, error class | `sources.id`, `last_fetched_at`, `last_error`, `error_class`, `fetch_log.*` |
| Why a proxy is not ready | Proxy fingerprint, status, and timestamps | `status`, `fail_count`, `last_checked_at`, `last_alive_at`, `last_t2_failed_at` |
| Intermittent connection problems | Multiple attempts, durations, retry counts | `fetch_log.duration_ms`, `fetch_log.attempts`, scheduler next-retry estimate |

### Request Handling Behavior
Subscription and source handlers return different outcomes depending on the underlying problem:

| Problem | Server behavior | Operational meaning |
|---|---|---|
| Recoverable network/server problem | Serve stale snapshot plus `X-Fumox-Stale: true` | Upstream may be down temporarily; fresh data is unavailable |
| Unrecoverable client/network error | Return upstream HTTP status; do not serve cached output | Fix configuration, host access, TLS, or authentication |
| Malformed payload | Stale snapshot or empty output plus parse-warning header | Source content changed format; ingestion should still report soft parse failure |
| All proxies quarantined or removed | Valid empty output plus quarantine warning | Expected after repeated health failures; investigate probes |
| Incompatible entries skipped | Output plus skip count in `X-Fumox-Skipped` | Pipeline drop rules removed entries; expected if formats change |

**Section sources**
- [crates/fumox-server/src/serve.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L40)
- [crates/fumox-server/src/serve.rs:160-230](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L160-L230)

## Inspecting the Admin Panel Log Viewer
The global fetch log page displays recent entries across all sources, including success or failure, the originating source, error classification, HTTP status when available, body size, number of proxies found, error message, duration, and attempt count.

Key features for diagnostics:

| Feature | Diagnostic use |
|---|---|
| Result filter | Quickly show only failures during an incident window |
| Error-class filter | Focus on `network`, `http_server`, `parse_error`, or other classified failure classes |
| Source filter | Narrow the journal to one problematic source |
| Keyset cursor pagination | Efficiently walk large journals without losing rows across retries |
| Duration and attempt columns | Identify long-running or retried fetches |

The view uses base64url-encoded keyset cursuries containing direction, timestamp, and primary-key tiebreaker. Malformed cursor tokens degrade gracefully to the first page. Pagination links preserve current filters percent-encoded in the query string.

```mermaid
flowchart LR
    Browser["Admin browser"] --> LogsPage["Fetch logs page"]
    LogsPage --> FilterApply["Apply result/class/source filters"]
    FilterApply --> Cursor["Encode keyset cursor"]
    Cursor --> QueryDB["Query latest journal rows"]
    QueryDB --> BuildNav["Build next/previous navigation"]
    BuildNav --> Render["Render paginated journal"]
```

**Diagram sources**
- [crates/fumox-server/src/admin/handlers/logs.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/logs.rs#L1-L120)
- [crates/fumox-core/src/repo/fetch_log.rs:80-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L80-L160)

**Section sources**
- [crates/fumox-server/src/admin/handlers/logs.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/logs.rs#L1-L120)
- [crates/fumox-server/src/admin/handlers/logs.rs:120-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/logs.rs#L120-L200)
- [crates/fumox-core/src/repo/fetch_log.rs:1-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L160)

## Common Failure Modes

### Unreachable Source URLs
Symptoms:

- Persistent `fetch_log.ok = 0`.
- `http_status` is often absent for pure DNS or network errors.
- `error` contains connection, timeout, DNS, SSL handshake, or certificate-related information.
- Source row `last_error` holds the most recent classification and message.
- Source is held back by increasing backoff until the configured maximum.

Diagnostics:

1. Inspect `sources.url`, `headers`, `protocols`, and `ip_family`.
2. Check scheduler logs for failed fetch events and retry estimates.
3. Compare `fetch_log.http_status` with upstream expectations.
4. Test reachability from the server hostname; note that SSRF gating and DNS timeouts apply.

Root causes typically include disabled upstream accounts, missing access tokens, changed feed URIs, DNS outage, firewall policy, IPv4/IPv6 mismatch, or excessive latency beyond configured limits.

### Certificate Validation Failures
Symptoms:

- HTTPS fetch errors mentioning certificates, trust stores, or hostname mismatches.
- May alternate between intermittent and persistent failures if a CA bundle or intermediate chain changes.
- Not caused by normal HTTP status codes.

Diagnostics:

1. Confirm the operating system or container trusts the upstream CA.
2. Ensure there is no custom TLS configuration silently forcing insecure behavior.
3. Verify the hostname in `sources.url` matches the certificate subject/SANs.
4. Search logs for SSL/TLS keywords; certificate problems usually surface in the fetch layer.

### Malformed Proxy Lines
Symptoms:

- `fetch_log.proxies_found` is zero or lower than expected.
- Response from `/src/{id}` may still return valid lines from earlier successful sources or a stale snapshot.
- Parser error appears as a soft parse failure, not a server panic.
- Admin fetch logs classify this as a parsing error even though HTTP status may be 200.

Diagnostics:

1. Look at `fetch_log.error` for parser diagnostics.
2. Inspect the raw payload via `/src/{id}` and compare against supported input formats.
3. Check profile pipeline settings for strict drops that reject known protocols.
4. Remember that zero recognized lines is still a soft parse failure, not an unrecoverable network error.

### Failed T1 and T2 Probes
#### T1: Connection and protocol handshake
T1 validates reachability and basic protocol capability over TCP or TLS. Problems here usually point to:

- Closed port.
- Firewall deny.
- Protocol mismatch between the proxy line and what the kernel expects.
- Proxy authentication failure exposed at connection phase.

Evidence includes `proxies.status` falling back toward `alive` or `unknown` after repeated failures, increased `fail_count`, and possibly entry into the quarantine ladder.

#### T2: Tunnel check through meow-rs
T2 runs real proxy tunnel tests through the meow-rs REST endpoint. Its failure semantics are more nuanced:

- Per-request blips are collected across the batch.
- Repeated unavailability aborts remaining tunnel checks mid-batch.
- A full-batch failure does not immediately charge the same fail ladder as confirmed proxy failures if no proxy succeeded in that batch.
- The probe marks relevant rows as unverified when the tunnel engine itself becomes unreliable.

Diagnostics:

1. Verify meow-rs is reachable on its configured REST address.
2. Check probe logs for tunnel rejections, rate-limit responses, or unavailability.
3. Inspect `proxies.status`, especially transitions from `ready` to `alive` or into `quarantine`.
4. Review `proxies.last_t2_failed_at`, `latency_ms`, `speed_mbps`, and trace fields if T2 trace data is available.

**Section sources**
- [crates/fumox-server/src/ingest.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L1-L120)
- [crates/fumox-server/src/ingest.rs:120-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L120-L160)
- [crates/fumox-probe/src/main.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L120)
- [crates/fumox-probe/src/main.rs:120-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L120-L200)
- [crates/fumox-core/src/repo/proxies.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L120)

### GeoIP Lookup Misses
Symptoms:

- Proxy display names lack country, city, ASN, or flags.
- Country filters return fewer results.
- No error stops the server when GeoIP is unavailable.

Reasons:

- Missing `.mmdb` files.
- Corrupted or expired MaxMind databases.
- Host did not resolve to a geolocatable IP.
- Temporary resolver or file-reader failures.
- Database file exists but is outside `[geo].db_dir` or improperly named.

By design, a failing geo lookup does not erase previously stored facts. Transient failures increment an attempt counter but avoid dropping older useful data. The resolver degrades to a no-op with a warning when no database can be opened.

**Section sources**
- [crates/fumox-core/src/geo.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L60)
- [crates/fumox-core/src/geo.rs:80-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L80-L120)
- [crates/fumox-core/src/repo/proxies.rs:20-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L20-L80)
- [README.md:26-65](https://github.com/viktor45/fumox/blob/main/README.md#L26-L65)

### Schedule Drift
Symptoms:

- A source appears “not fetched yet” or its `last_fetched_at` is very old.
- The source keeps failing with exponential backoff.
- Manually refreshing once works but repeatedly returns early due to refresh cooldown.

Checks:

- Is the source enabled?
- Has `cache_ttl_seconds` been updated?
- Did the last attempt occur after the source’s `updated_at`?
- Is `next_retry_at` past the current time?
- Has a forced refresh within the last five seconds been issued?

The scheduler treats “never read” journal history differently from “unreadable” journal history. When the journal cannot be read, the source is deliberately held back rather than turned into a fetch storm.

**Section sources**
- [crates/fumox-server/src/scheduler.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L80)
- [crates/fumox-server/src/scheduler.rs:200-280](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L200-L280)

## Direct SQLite Diagnostics

### Basic Inspection Commands
Run these commands against the mounted SQLite data file. For Docker Compose deployments, open the database volume directory rather than a transient image layer.

```sh
sqlite3 /path/to/fumox.db ".schema"
sqlite3 /path/to/fumox.db "SELECT name FROM sqlite_master WHERE type='table' ORDER BY name;"
sqlite3 /path/to/fumox.db "PRAGMA journal_mode;"
sqlite3 /path/to/fumox.db "PRAGMA wal_checkpoint(RESTART);"
```

### Important Tables
| Table | Purpose | Key diagnostic columns |
|---|---|---|
| `sources` | Subscription inputs | `id`, `name`, `url`, `enabled`, `cache_ttl_seconds`, `last_fetched_at`, `last_error`, `error_class`, `updated_at` |
| `fetch_log` | Scheduled or manual fetch history | `source_id`, `fetched_at`, `ok`, `http_status`, `bytes`, `proxies_found`, `error`, `error_class`, `duration_ms`, `attempts` |
| `proxies` | Normalized proxy records and lifecycle state | `fingerprint`, `status`, `scheme`, `host`, `port`, `fail_count`, `last_checked_at`, `last_alive_at`, `last_t2_failed_at`, `speed_mbps`, `egress_*` |
| `profiles` | Subscription profiles referenced by `/sub` and `/src` | Identifier, enabled state, format, and applied filters |
| `meta` | Process-wide metadata such as retention settings and background job state | Used by retention sweeps and background indicators |

### Inspecting State Safely
Do not copy entire databases to production log directories. Prefer focused SELECT statements and small exports when sharing evidence.

Examples:

```sh
# Recent fetch failures
sqlite3 fumox.db \
  "SELECT id, source_id, fetched_at, http_status, bytes, proxies_found, error_class, duration_ms, attempts\n FROM fetch_log\n WHERE ok = 0\n ORDER BY fetched_at DESC LIMIT 50;"

# Sources whose last scheduled fetch is missing or very old
sqlite3 fumox.db \
  "SELECT id, slug, name, url, enabled, cache_ttl_seconds, last_fetched_at, last_error, error_class, updated_at\n FROM sources\n ORDER BY last_fetched_at ASC NULLS FIRST;"

# Proxies stuck in quarantine
sqlite3 fumox.db \
  "SELECT id, fingerprint, scheme, host, port, status, fail_count, last_checked_at, quarantined_at\n FROM proxies\n WHERE status = 'quarantine'\n ORDER BY quarantined_at DESC LIMIT 50;"

# Proxies never checked since a cutoff
sqlite3 fumox.db \
  "SELECT id, fingerprint, status, last_checked_at\n FROM proxies\n WHERE last_checked_at IS NULL OR last_checked_at < ?\n ORDER BY id LIMIT 100;"
```

### Interpreting Status Indicators
| Field | Meaning | Typical interpretation |
|---|---|---|
| `sources.enabled` | Whether the scheduler should consider the URL | Disabled sources are ignored by schedule scans |
| `sources.last_error` | Most recent source fetch error | Start here when a fetch repeatedly fails |
| `sources.error_class` | Broad failure category for `fetch_log` alignment | Helps distinguish network vs. parse vs. storage problems |
| `proxies.status` | Proxy lifecycle state | `unknown` → not checked; `alive` → T1 pass, T2 not fresh; `ready` → recent T2 pass; `quarantine` → consecutive failures; `removed` → linkless or retired |
| `fetch_log.ok` | Boolean result of the fetch attempt | Always pair with `error_class`, `http_status`, and `duration_ms` |
| `fetch_log.duration_ms` | Wall-clock attempt duration including retries | High values suggest upstream slowness or DNS issues |
| `fetch_log.attempts` | Number of HTTP tries | Retry storms appear as high values and repeated backoffs |

**Section sources**
- [USERGUIDE.md:124-200](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L124-L200)
- [crates/fumox-core/src/repo/fetch_log.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L120)
- [crates/fumox-core/src/repo/sources.rs:1-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L100)
- [crates/fumox-core/src/repo/proxies.rs:60-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L60-L140)
- [crates/fumox-core/src/models.rs:120-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L120-L180)

## Concurrency, Throughput, and Cache Diagnostics

### Debugging Async Tokio Concurrency Issues
Observable signs of contention or wedged work include:

- Long-lived scheduler permits without corresponding completion events.
- Excessive `fetch.queued` events relative to `fetch.started`/`fetch.done`.
- Slow `/sub` renders because an inline render blocks behind a leader while waiting.
- Probe cycles running longer than their budget, causing lane skipping.
- Event buffer saturation, which discards notifications because the channel buffer is intentionally small (64).

Techniques:

1. Enable debug or info logging on the relevant targets.
2. Monitor scheduler event names over time using the SSE stream.
3. Watch `fetch_log.duration_ms` for tasks holding a fetch permit too long.
4. Inspect `proxies.status` distribution to detect stalled probe batches.
5. Avoid assuming every dropped notification indicates permanent loss: polling fragments remain the source of truth.

```mermaid
sequenceDiagram
    participant Scheduler as "Scheduler"
    participant Events as "EventBus"
    participant Worker as "Fetch worker"
    participant DB as "SQLite"
    participant Admin as "Admin SSE"

    Scheduler->>Events: publish "fetch.queued"
    Events-->>Admin: forward "fetch.queued"
    Scheduler->>Worker: acquire concurrency permit
    Worker->>DB: execute fetch+reconcile
    Worker-->>Scheduler: complete
    Scheduler->>Events: publish "fetch.done" or "fetch.failed"
    Events-->>Admin: forward outcome
```

**Diagram sources**
- [crates/fumox-server/src/events.rs:1-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L92)
- [crates/fumox-server/src/scheduler.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L40)

### Tracing Slow Path Handlers
For `/sub` and `/src`:

1. Call the endpoint directly and record elapsed time and headers.
2. Check response headers for staleness or warning signals.
3. Compare cache freshness settings with profile configuration.
4. Check whether the handler waited for a leader.
5. Measure `fetch_log.duration_ms` to separate network wait from render/pipeline cost.
6. Repeat after warming caches to observe baseline inline-render overhead.

The `/healthz` endpoint avoids render load entirely. It uses a dedicated health pool and should not be impacted by ordinary subscription pressure; if it reports unhealthy, suspect database availability or dependency problems rather than cache misses.

### Profiling Probe Throughput
Probe metrics come from:

- Cycle budget usage.
- Quota consumption in quarantine, coverage, and tunnel lanes.
- Batch guard failure counts.
- Meow-rs backoff state in meta tables.
- Per-proxy timing fields when measured.

Look for:

- Many rows where `last_t2_failed_at` is recent but status remains `alive`; this may mean T2 is blocked or returning unverified outcomes.
- High `fail_count` with stable `quarantine` timestamps.
- Low `speed_mbps` variance indicating speed tests were never run.
- Frequent engine abortion messages around tunnel checks.

**Section sources**
- [crates/fumox-server/src/serve.rs:40-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L40-L120)
- [crates/fumox-probe/src/main.rs:200-330](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L200-L330)
- [crates/fumox-server/src/events.rs:1-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L92)

### Interpreting Cache Hit Rates
A healthy subscription loop normally shows high cache hit rates because rendered outputs are cached and refreshed in the background.

Signs of low cache hits:

- Profiles trigger frequent refreshes due to low `cache_ttl_seconds`.
- Frequent source updates invalidate processed entries.
- Large pipelines cause many inline renders.
- Load spikes cause stale-while-revalidate to miss frequently accessed pages.

Distinguish cache misses from backend failures:

- A cached stale response with `X-Fumox-Stale` still proves cache presence.
- A 5xx from upstream should not use cached output; `/src` behaves similarly for source previews when applicable.
- Empty outputs caused by quarantine/removal are valid and indicated by specific warning headers.

**Section sources**
- [crates/fumox-server/src/serve.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L40)
- [crates/fumox-server/src/serve.rs:120-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L120-L200)

## Operational Command Examples

### Healthcheck
```sh
curl -i "http://localhost:8080/healthz"
```
Expected:

- Fast response.
- Not affected by ordinary subscription rendering pressure.
- Indicates liveness; consult logs if database-dependent healthchecks fail.

### Subscription Endpoint
```sh
curl -i "http://localhost:8080/sub/profile-token-or-slug"
curl -i "http://localhost:8080/sub/my-profile?format=sing-box"
```
If the profile forces a fixed output format, additional `format=` parameters are forbidden by the implementation comment. Observe:

- HTTP status.
- `X-Fumox-Stale` for stale-but-available data.
- `X-Fumox-Warning` for parse, quarantine, or incompatible-entry warnings.
- `X-Fumox-Skipped` count for entries removed by encoding constraints.

### Source Preview
```sh
curl -i "http://localhost:8080/src/source-token-or-slug"
```
Treat this as a diagnostic preview of what the ingestion path would produce from the configured source. It is not guaranteed to mirror `/sub` exactly because profiles apply additional filtering, renaming, and encoding.

### Scheduler Events
The admin-side event bus publishes fetch events to the SSE endpoint. Operators can poll or subscribe through the admin interface to observe:

- `fetch.queued`
- `fetch.started`
- `fetch.done`
- `fetch.failed`

These help identify whether a fetch was throttled by concurrency limits, actually emitted outbound I/O, completed, or failed.

**Section sources**
- [crates/fumox-server/src/serve.rs:120-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L120-L200)
- [crates/fumox-server/src/events.rs:1-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L92)

### Reproducing Intermittent Connection Problems
1. Record the source URL, profile, and exact timestamps.
2. Run multiple curl requests across the suspected window.
3. Compare `duration_ms` and `attempts` across repeats.
4. Check whether failures cluster around DNS, TLS, timeouts, or specific upstream HTTP statuses.
5. Validate whether failures follow schedule backoff intervals or random retries.
6. Verify host gate and SSRF settings if the same URL works locally but fails inside the server’s runtime.

## Safety-Oriented Diagnostics

### SSRF Guards
Diagnostic questions:

- Does the source URL or pipeline-transformed URI resolve to a private, loopback, or cloud-metadata address?
- Does the SSRF policy allow the resolved IP family?
- Are DNS timeouts short enough to prevent DNS rebinding-style exhaustion?
- Can operator-configured headers or redirect chains reach internal hosts?

The resolver and dial path share SSRF checks so that diagnostic lookups and actual network paths behave consistently.

**Section sources**
- [crates/fumox-core/src/config.rs:100-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L100-L140)
- [crates/fumox-core/src/geo.rs:10-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L10-L40)

### Host Gating
Host allowlists affect:

- The public listener’s accepted `Host` header.
- Rendered admin URLs.
- Tokenized export URLs generated against the configured host.

Misconfiguration can make externally reachable exports or admin redirects point to attacker-controlled hosts. Verification checklist:

- `server.allowed_hosts` restricts the public listener.
- `admin.allowed_hosts` restricts admin URL generation.
- Reverse proxies set `trust_proxy_ips` so forwarded client IPs are respected.
- HTTPS termination is reflected through `secure_cookies` when cookies must be marked secure.

### Tokenized Export Endpoints
Export endpoints respond to opaque tokens:

- `/export/alive/{token}`
- `/export/ready/{token}`

They must not leak tokens in logs, query strings, or logs from proxy credential fields. Proxy debugging prints redacted credentials and shortened raw lines to prevent leakage through standard debug output.

Operational safety recommendations:

- Rotate export tokens regularly.
- Avoid placing export tokens in widely distributed logs or support tickets.
- Treat exported bodies as potentially containing credentials or sensitive routing data.
- Keep admin token out of regular logs.

**Section sources**
- [README.md:48-100](https://github.com/viktor45/fumox/blob/main/README.md#L48-L100)
- [crates/fumox-server/src/serve.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L40)
- [crates/fumox-core/src/repo/proxies.rs:80-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L80-L160)

## Troubleshooting Decision Flow
```mermaid
flowchart TD
    A["Start diagnosis"] --> B{"Is the issue about /healthz?"}
    B -->|Yes| C["Check database connectivity and dependencies"]
    B -->|No| D{"Is the issue /sub or /src?"}
    D -->|Yes| E["Inspect response headers<br/>staleness, warnings, skips"]
    D -->|No| F{"Is the issue a scheduled source?"}
    E --> G["Identify cache hit vs stale render"]
    F --> H["Check sources.enabled, cache_ttl_seconds,<br/>last_error, error_class"]
    H --> I{"Does fetch_log show retries or parse failure?"}
    I -->|Parse| J["Inspect source format and pipeline filters"]
    I -->|Network| K["Validate URL, DNS, TLS, headers, host gate"]
    G --> L{"Proxies present but not usable?"}
    L -->|Yes| M["Inspect proxies.status, last_t2_failed_at,<br/>probe queue, meow-rs"]
    L -->|No| N["Reproduce curl and validate expected output"]
    M --> O["Diagnose T1 reachability vs T2 tunnel capability"]
```

## Conclusion
Effective Fumox diagnostics depends on separating the three layers (subscription render, scheduled ingestion, and health probing) and correlating them through the SQLite-backed journal and event system. Logs reveal how the process decided what to emit; the database reveals what persisted; the admin panel offers a structured window into both; and direct SQLite inspection provides ground truth.

For repeatable troubleshooting, always anchor evidence to identifiers: source IDs, proxy fingerprints, fetch-log keys, profile identifiers, and Unix timestamps. Avoid copying secrets, raw proxy lines, credentials, or full database dumps into logs. Where necessary, redact sensitive fields and prefer focused queries that reproduce the diagnostic question.