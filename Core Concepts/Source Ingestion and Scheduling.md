# Source Ingestion and Scheduling

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs)
- [config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [ssrf.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ssrf.rs)
- [fetch_log.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs)
- [fetcher.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs)
- [scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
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
9. [Conclusion](#conclusion)

## Introduction

Fumox is a proxy-list aggregation system. It retrieves external subscription feeds, decodes them into normalized proxies, evaluates their health, removes stale results, and exposes live proxy sets through subscription endpoints. This document explains the internal ingestion path that turns a configured source URL into stored, queryable proxies.

At a high level, each source defines where to fetch an upstream feed, how long its contents are fresh, and network constraints such as timeouts, retries, and IP family preferences. Every sweep, the scheduler decides which enabled sources may be refreshed. The fetcher performs one HTTP retrieval per attempt, validating URLs, resolving hosts, enforcing SSRF policy, following redirects safely, applying time and size limits, and retrying recoverable failures with exponential backoff. After retrieval, the pipeline parses, validates, normalizes, reconciles, and writes results. The result of every attempt is journaled in `fetch_log` so operators can inspect success or failure, response size, duration, attempts made, and human-readable error messages.

The overall data-flow intent is:

```mermaid
flowchart TD
  A["Source configuration"] --> B["Scheduler trigger<br/>TTL + backoff"]
  B --> C["Fetch attempt<br/>HTTP download"]
  C --> D["Parse format"]
  D --> E["Validate proxies"]
  E --> F["Normalize"]
  F --> G["Repository write<br/>reconcile source"]
  G --> H["Status update<br/>last_fetched_at / logs"]
```

This flow is not a single synchronous function. Different crates own different phases, coordinated by the server's scheduler. The documentation below maps those phases to their code locations.

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Project Structure

Two Rust crates contribute most directly to source ingestion and scheduling:

| Path | Responsibility |
|---|---|
| `crates/fumox-server/src/fetcher.rs` | HTTP fetch with SSRF protection, redirects, retries, backoff, timeout handling, and size caps. |
| `crates/fumox-server/src/scheduler.rs` | Periodic scan, concurrency control, in-flight deduplication, forced-refresh throttling, per-source failure backoff, and overall ingest budgets. |
| `crates/fumox-core/src/config.rs` | Application configuration, including `[fetch]`, `[network]`, `[geo]`, default values, environment override rules, and DNS-timeout selection. |
| `crates/fumox-core/src/ingest.rs` | Policy for whether proxies dropped from a feed should keep alive during probe evaluation or be retired. |
| `crates/fumox-core/src/ssrf.rs` | DNS resolution with bounded concurrency and timeout, host decoration stripping, literal-parsing helpers, IP vetting, and denial reasons. |
| `crates/fumox-core/src/repo/fetch_log.rs` | Journal schema row, insertion, recent reads, keyset paging, filtering, count queries, and retention-safe deletion. |

The project README describes Fumox conceptually: it fetches proxy lists from many sources, filters and refines them in real time, and serves structured subscriptions. Configuration defaults and environment variables are declared at the application layer; concrete network behavior is implemented beneath `fumox-server`.

**Section sources**
- [README.md:1-12](https://github.com/viktor45/fumox/blob/main/README.md#L1-L12)
- [README.md:105-110](https://github.com/viktor45/fumox/blob/main/README.md#L105-L110)

## Core Components

### Fetcher: Network Retrieval and Safe Download

The fetcher is the boundary between untrusted upstream URLs and the rest of Fumox. It wraps reqwest but does not delegate redirections or proxy settings to it automatically. Its responsibilities include:

- Accepting an absolute URL, optional request headers, and an optional per-source IP family preference.
- Parsing and vetting every hop through the shared SSRF address policy.
- Pinning the vetted IP address into the HTTP client so DNS rebinding cannot change the destination after validation.
- Manually following up to five redirect hops rather than using a generic policy.
- Enforcing a maximum URL length.
- Rejecting unsupported schemes such as anything other than HTTP or HTTPS.
- Connecting with explicit connection and read timeouts.
- Streaming the response body under a hard byte cap to guard against decompression bombs.
- Treating HTTP 5xx, 408 (request timeout), and 429 (rate limiting) as server-side failures that may be retried.
- Retrying recoverable failures once per loop iteration until the configured maximum is reached.
- Applying exponential backoff starting from the configured base.
- Limiting retries globally so even misconfigured values cannot park tasks indefinitely.
- Sharing a single wall-clock budget across every attempt, every sleep, and every reconnect.

```mermaid
classDiagram
    class Fetcher {
        -FetchConfig config
        -Duration dns_timeout
        -HostResolver resolver
        -Duration budget
        +default_family() IpFamily
        +new(config, allow_private_urls, dns_timeout) Fetcher
        +fetch(url, headers, family) Result~FetchedPayload, FetchFailure~
        #backoff_delay(attempt) Duration
        #build_client(host, addr, deadline) reqwest::Client
        #vet_hop(current, family) VettedHop
        #send_hop(current, hop, headers, origin, withheld, deadline) reqwest::Response
    }

    class SsrfResolver {
        -bool allow_private_urls
        -Duration dns_timeout
        +resolve_and_vet(host, family) Result~IpAddr, SsrfRejection~
    }

    class HostResolver {
        <<trait>>
        +resolve_and_vet(host, family) Future~Result~IpAddr, SsrfRejection~~
    }

    class FetchedPayload {
        +u16 http_status
        +u64 bytes
        +bytes body
        +u32 attempts
    }

    class FetchFailure {
        +is_recoverable() bool
        +error_class() ErrorClass
        +attempts() u32
        +http_status() Option<u16>
    }

    class SsrfRejection {
        +string reason
        +SsrfRejectionKind kind
    }

    Fetcher --> HostResolver : "uses"
    SsrfResolver ..|> HostResolver : "implements"
    Fetcher --> SsrfRejection : "returns on rejection"
    Fetcher --> FetchFailure : "returns on failure"
    Fetcher --> FetchedPayload : "returns on success"
```

**Diagram sources**
- [fetcher.rs:201-352](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L201-L352)
- [fetcher.rs:589-1080](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L589-L1080)

Key implementation characteristics:

| Area | Behavior |
|---|---|
| Redirect handling | Followed manually through a bounded loop; automatic policy is disabled so SSRF checks run for every hop. |
| Headers across redirects | Source-configured headers stay attached only while the current hop matches the configured origin. Redirects away from the origin make later requests anonymous unless explicitly handled elsewhere. |
| Per-attempt duration stamping | The final payload includes `attempts`, reflecting first try plus all retries. Older journal rows written without timing information have `None` for `duration_ms` and `attempts`. |
| Budget exhaustion | If retries exhaust the total wall-clock budget, a dedicated budget-exhaustion failure replaces the last HTTP failure; it is logged with the effective budget used. |
| Backoff calculation | Base milliseconds multiplied by 2 raised to the attempt index, capped at 60 seconds. |
| Maximum retries | Configured value capped at 16; values above the cap emit a warning describing both the configured and applied numbers. |
| Wall-clock budget | Default maximum is 180 seconds per fetch attempt chain. This is shown to the admin panel as the running refresh limit. |
| Response streaming | Decoded response bytes are measured after transport-level decoding and compressed-body handling. A body exceeding `max_response_bytes` produces a large-response failure rather than loading the entire payload. |
| Error classification | Failures fall into `Network`, `HttpServer`, or `HttpClient`; response-too-large is classified as server-like because repeated fetches will still exceed the limit. |

**Section sources**
- [fetcher.rs:1-197](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L197)
- [fetcher.rs:201-352](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L201-L352)
- [fetcher.rs:589-1080](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L589-L1080)

### Scheduler: Periodic Trigger and Backoff Control

The scheduler runs a regular sweep every 30 seconds. On each sweep it asks which enabled sources have exceeded their freshness window and then ingests them concurrently, limited by `[fetch].max_concurrency`.

Its important controls are:

| Control | Effect |
|---|---|
| Sweep interval | Default 30 seconds between scheduled scans. |
| TTL freshness | Determined from `cache_ttl_seconds` and `last_fetched_at`. The scheduler defers exactly what the ingest module calls `source_is_fresh`. |
| Concurrency limit | A global semaphore owns concurrent fetch-and-reconcile work units. |
| Per-source in-flight guard | Prevents duplicate fetches for the same source while also bypassing backoff when triggered through the immediate-refresh channel. |
| Forced-refresh rate limit | Two immediate requests less than five seconds apart for the same source are rejected; the earlier accepted request wins. |
| Failure backoff | Sources whose latest attempts failed are delayed beyond the normal TTL. |
| Backoff growth | Doubling per consecutive failure, with a ceiling of 3600 seconds. |
| Configuration reset signal | Updating a source clears old failure state enough that corrected configuration is retried immediately. |
| Overall ingest budget | Covers waiting for a concurrency permit, fetching, parsing, and reconcile; an over-budget task is abandoned instead of pinning a permit forever. |
| Journal retention | Periodically purges `fetch_log` and related queues in deployments without the separate probe daemon. |

```mermaid
flowchart TD
  A["Scheduled tick every 30 s"] --> B["Load enabled sources"]
  B --> C{"Is cache ttl due?"}
  C -- No --> J["Skip source"]
  C -- Yes --> D{"Journal readable and failing?"}
  D -- No --> E["Start ingest if not already in flight"]
  D -- Yes --> F{"Has failure backoff elapsed?"}
  F -- No --> K["Hold backoff log message"]
  F -- Yes --> E
  E --> L["Acquire global concurrency permit"]
  L --> M["Acquire per-source in-flight guard"]
  M --> N["Run ingest cycle"]
  N --> O["Write fetch log"]
  O --> P["Update source status"]
```

**Diagram sources**
- [scheduler.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L120)
- [scheduler.rs:201-590](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L201-L590)

Important sequence:

```mermaid
sequenceDiagram
  participant Tick as "Scheduler tick"
  participant DB as "Sources table"
  participant History as "Fetch-log history"
  participant State as "SchedulerState"
  participant Ingest as "IngestEnv"
  participant Fetcher as "Fetcher.fetch"
  participant Repo as "Repository write"
  participant Log as "fetch_log.insert"

  Tick->>DB: Load enabled sources
  Tick->>Tick: Check cache_ttl_seconds vs last_fetched_at
  Tick->>History: Read recent failures (optional)
  Tick->>State: Try per-source in-flight mark
  State-->>Tick: Mark granted or duplicate
  Tick->>State: Wait for concurrency permit
  Tick->>Ingest: Start ingestion under ingest_budget
  Ingest->>Fetcher: fetch(url, headers, ip_family)
  Fetcher-->>Ingest: Payload or FetchFailure
  Ingest->>Repo: Parse, validate, normalize, reconcile
  Repo-->>Ingest: Updated proxy rows
  Ingest->>Log: Insert journal entry
  Log-->>Tick: Completion
  Tick->>State: Remove in-flight marker
```

**Diagram sources**
- [scheduler.rs:201-590](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L201-L590)
- [fetcher.rs:201-589](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L201-L589)
- [fetch_log.rs:42-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L42-L70)

The scheduler's failure-backoff computation is intentionally cautious:

- It reads up to eight recent fetch-log rows for a failing source.
- If reading fails, the source is held back rather than turned into a retry storm.
- New rows with no recorded failure classify the source as healthy again.
- If the source's configuration was updated after the last failure, backoff is cleared.
- Otherwise, backoff equals a base delay doubled by the number of consecutive failures, capped at one hour.

```mermaid
flowchart TD
  Start(["Check source"]) --> Fresh{"Is TTL due?"}
  Fresh -- No --> Skip["Not due yet"]
  Fresh -- Yes --> JournalOK{"Can read failure history?"}
  JournalOK -- No --> Hold["Hold: history unreadable"]
  JournalOK -- Yes --> FirstRow{"Newest row exists?"}
  FirstRow -- No --> Proceed["Proceed: never fetched or purged"]
  FirstRow -- Yes --> Count["Count leading consecutive failures"]
  Count --> Updated{"Updated after last attempt?"}
  Updated -- Yes --> Proceed
  Updated -- No --> Wait{"Backoff elapsed?"}
  Wait -- No --> Hold
  Wait -- Yes --> Proceed
```

**Diagram sources**
- [scheduler.rs:60-198](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L60-L198)
- [scheduler.rs:201-247](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L201-L247)

**Section sources**
- [scheduler.rs:1-590](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L590)

### Fetch Logging: Success, Failure, Size, Duration, Attempts, and Error Messages

Every fetch attempt writes one record to the `fetch_log` table. The record includes:

| Field | Meaning |
|---|---|
| `source_id` | Affected source. |
| `fetched_at` | Unix timestamp of the attempt. |
| `ok` | Whether the fetch eventually succeeded. |
| `http_status` | Upstream HTTP status when available. |
| `bytes` | Number of decoded response bytes on success. |
| `proxies_found` | Number of proxies found after parsing; may be absent for early failures. |
| `error` | Human-readable error string when present. |
| `error_class` | Coarse classification (`network`, `http_server`, or `http_client`). |
| `duration_ms` | Measured wall-clock time of the attempt in milliseconds, including retries and sleeps. |
| `attempts` | Number of HTTP attempts attempted before success or terminal failure. |

The logging layer deliberately separates the static journal entry from optional timing. Timing values can be `None` for older rows, test fixtures, or callers that do not measure duration. This allows newer measurements to round-trip through database read fields without changing the public insert API.

The admin-facing journal uses keyset pagination over `fetched_at` and primary key `id`, avoiding expensive SQL `OFFSET` scans. Global views can be filtered by success, error class, or source. Deletion is performed in batches of 10,000 so retained journals do not grow unbounded in a server-only deployment.

```mermaid
flowchart TD
  A["Fetch outcome"] --> B["Build FetchLogEntry"]
  B --> C["Build FetchTiming<br/>duration_ms, attempts"]
  C --> D["insert(pool, entry, timing)"]
  D --> E["SELECT * FROM fetch_log<br/>WHERE source_id = ?"]
  E --> F["Admin journal<br/>filter + paginate"]
  D --> G["Retention purge<br/>DELETE in batches"]
```

**Diagram sources**
- [fetch_log.rs:42-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L42-L70)
- [fetch_log.rs:201-653](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L201-L653)

**Section sources**
- [fetch_log.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L120)
- [fetch_log.rs:201-653](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L201-L653)

### Ingestion Policy: Live Proxies versus Feed Churn

The ingestion policy determines whether a proxy that disappeared from a new feed keeps its existing lifecycle or is retired. It combines two inputs:

1. The global drop gate setting `[ingest].drop_gate`.
2. Whether the source itself defines drop rules.

When the drop gate is closed and the source has no explicit drop rules, vanished entries keep alive status and are retired only by probe verdicts. When either condition enables dropping, feed-defined rules may retire corresponding proxies. The policy also defines the live tier set preserved during reconciliation: `alive`, `ready`, `unknown`, and `quarantine`.

```mermaid
flowchart TD
  Start["New feed received"] --> DropGate{"Global drop gate open?"}
  DropGate -- No --> HasRules{"Source has drop rules?"}
  DropGate -- Yes --> RetireIfRule["Apply drop rules"]
  HasRules -- Yes --> RetireIfRule
  HasRules -- No --> KeepLive["Keep live tiers linked"]
  RetireIfRule --> End["Normalized proxy set"]
  KeepLive --> End
```

**Diagram sources**
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)

**Section sources**
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)

### SSRF Protection: DNS Timeouts, Address Vetting, and Resolution Limits

SSRF protection applies both in the source fetcher and in the probe's dial gate. For ingestion, it is invoked per redirect hop.

Its core guarantees are:

- The operator-supplied URL is parsed.
- Only `http` and `https` schemes are accepted.
- The host is resolved with a bounded timeout taken from `[network].dns_timeout_secs`, falling back to `[geo].dns_timeout_secs` when unset, with a minimum of one second.
- Concurrent DNS resolutions are capped at 16 to avoid OS-resolver overload.
- Returned IP addresses are truncated to 64 records.
- Private, loopback, link-local, CGNAT, documented testing, cloud metadata, and other unsafe ranges are rejected according to a closed enumeration of denial reasons.
- The resolved connect address is pinned into the HTTP client via hostname-to-IP mapping, closing the rebinding gap between check and connect.
- Environment HTTP/HTTPS proxy configuration is disabled.
- Manual redirect handling ensures every hop passes the same policy check.

The effective DNS timeout comes from application configuration rather than being a free parameter, ensuring both the fetcher and the probe share the same security-bound DNS latency.

```mermaid
flowchart TD
  A["Raw URL"] --> Parse["Parse scheme and host"]
  Parse --> AllowedScheme{"HTTP or HTTPS?"}
  AllowedScheme -- No --> SchemeError["Permanent network error"]
  AllowedScheme -- Yes --> Resolve["DNS lookup with timeout"]
  Resolve --> Sanitize{"Truncate and sanitize host"}
  Sanitize --> VET{"IP vetting against policy"}
  VET -- No --> Rejection["SSRF rejection with DenialReason"]
  VET -- Yes --> Pin["Pin host to vetted IP"]
  Pin --> Dial["Send HTTP request"]
```

**Diagram sources**
- [ssrf.rs:1-198](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ssrf.rs#L1-L198)
- [config.rs:151-171](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L151-L171)
- [fetcher.rs:201-352](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L201-L352)

**Section sources**
- [ssrf.rs:1-198](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ssrf.rs#L1-L198)
- [config.rs:151-171](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L151-L171)

## Architecture Overview

The end-to-end ingestion path spans these layers:

```mermaid
graph TB
  Admin["Admin configuration"] --> Config["Application config"]
  Config --> Scheduler["Background scheduler"]
  Scheduler --> State["In-flight + rate-state"]
  Scheduler --> Fetcher["Fetcher"]
  Fetcher --> SSRAF["SSRF address policy"]
  Fetcher --> HTTP["reqwest HTTP client"]
  Scheduler --> IngestPolicy["Ingest policy"]
  IngestPolicy --> Repo["Repository write"]
  Scheduler --> LogRepo["Fetch-log repository"]
  Repo --> DB[("SQLite")]
  LogRepo --> DB
```

This is a conceptual view of the integration points. Actual boundaries are:

| Layer | Module | Primary role |
|---|---|---|
| Configuration | `fumox-core/config.rs` | Defaults, env overrides, cross-field validation, DNS-timeout wiring. |
| SSRF policy | `fumox-core/ssrf.rs` | DNS timeout/bounded concurrency, address vetting, denial reasons. |
| Fetcher | `fumox-server/fetcher.rs` | HTTP retrieval, redirect handling, retries, backoff, size cap, error classification. |
| Scheduler | `fumox-server/scheduler.rs` | Sweep, TTL/backoff decisions, concurrency, ingestion budget, forced refresh. |
| Ingest policy | `fumox-core/ingest.rs` | Which feed-removed proxies keep their probe-managed lifecycle. |
| Fetch-log persistence | `fumox-core/repo/fetch_log.rs` | Write/read/filter/purge fetch logs. |

The scheduler obtains enabled sources from the database, consults the journal only for sources where the last recorded attempt failed, and runs ingestion under an overall budget and a global concurrency semaphore. The fetcher handles all network-level safety and retry logic; the scheduler coordinates process-level backoff, deduplication, and observability.

**Diagram sources**
- [scheduler.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L120)
- [fetcher.rs:1-197](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L197)
- [ssrf.rs:1-95](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ssrf.rs#L1-L95)
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)
- [fetch_log.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L120)

## Detailed Component Analysis

### Fetching Flow: Validation, Decode, Auto-Detection Boundary

The fetcher accepts a raw source URL and returns a `FetchedPayload` containing the decoded HTTP status, byte count, and body bytes. Several validations occur before the network call:

1. URL length must fit within a hard limit.
2. Scheme must be HTTP or HTTPS.
3. Host must be present.
4. Host resolution is time-bounded and concurrency-limited.
5. Resolved address must pass SSRF policy.
6. Client construction disables automatic redirects and environment-proxy settings.
7. Hostname is resolved to the chosen IP and pinned.

On success, the fetcher counts attempts and returns a flat byte buffer. It does not itself inspect the body content type or parse formats; format-specific parsing occurs downstream during ingestion.

```mermaid
flowchart TD
  Start(["Fetcher.fetch"]) --> ParseUrl["Parse and validate URL"]
  ParseUrl --> ResolveVet["Resolve and vet host"]
  ResolveVet --> BuildClient["Build pinned client"]
  BuildClient --> SendHop["Send request"]
  SendHop --> Status{"HTTP status"}
  Status -->|3xx| Redirect["Follow redirect safely"]
  Status -->|5xx/408/429| ServerFail["Retriable server failure"]
  Status -->|Other| ClientFail["Client failure"]
  Status -->|2xx| StreamBody["Stream body under byte cap"]
  StreamBody --> Return["Return FetchedPayload"]
```

**Diagram sources**
- [fetcher.rs:589-1080](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L589-L1080)

Although the user objective mentions “response decoding” and “format auto-detection”, the fetcher’s contract ends at the decoded HTTP body buffer. Format parsing is delegated to downstream ingest stages and parsers such as Clash, Sing-box, shadowsocks URI, and VMess implementations under `fumox-core/src/formats` and `fumox-core/src/parsers`. The fetcher itself performs transport-layer compression handling by enabling gzip and Brotli in the client builder and counting decoded response bytes.

**Section sources**
- [fetcher.rs:589-1080](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L589-L1080)

### Retry and Backoff Algorithm

The retry loop runs inside `Fetcher::fetch`. On every non-successful result, it:

- Increments the attempt counter.
- Marks attempts on the returned failure.
- Checks whether the configured maximum retries have been exhausted.
- Checks whether the failure is recoverable.
- Skips sleeping if the remaining fetch budget would be violated.
- Logs a redacted URL, attempt number, backoff duration, and failure.
- Waits for the exponential backoff delay.
- Continues the loop.

Recoverable failures include transient-looking server errors and temporary network failures. Permanent failures include unparseable URLs, unsupported schemes, missing hosts, SSRF blocks, oversized responses, and certain unrecoverable client errors.

The backoff formula is exponential from a millisecond-based base, not seconds. This means small base values produce subsecond retries suitable for local or fast upstream feeds.

```mermaid
flowchart TD
  A["Attempt n"] --> Outcome{"Success?"}
  Outcome -- Yes --> Return["Return payload"]
  Outcome -- No --> Classify["Classify failure"]
  Classify --> Recoverable{"Recoverable?"}
  Recoverable -- No --> Fail["Return failure"]
  Recoverable -- Yes --> Maxed{"Max retries reached?"}
  Maxed -- Yes --> Fail
  Maxed -- No --> Budget{"Enough budget left?"}
  Budget -- No --> Timeout["Return budget-exhausted error"]
  Budget -- Yes --> Delay["Sleep exponential backoff"]
  Delay --> Next["Attempt n+1"]
```

**Diagram sources**
- [fetcher.rs:201-352](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L201-L352)
- [fetcher.rs:589-1080](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L589-L1080)

Maximum backoff and retry caps exist independently:

- The retry-base multiplier uses powers of two.
- Each individual backoff delay is at most 60 seconds.
- `max_retries` is capped at 16.
- The total wall-clock budget is at most 180 seconds by default.

These three bounds prevent a misconfigured source from holding concurrency permits, database connections, or scheduler locks indefinitely.

**Section sources**
- [fetcher.rs:1-197](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L197)
- [fetcher.rs:201-352](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L201-L352)

### Scheduler Backoff and Scheduled Trigger Logic

Beyond the fetcher’s retry loop, the scheduler applies a coarse-grained backoff between successful and failed ingestion cycles of the same source. This protects the upstream from being re-scanned too often after a persistent failure.

Key behaviors:

- Only enabled sources are considered.
- Freshness is checked against `last_fetched_at` and `cache_ttl_seconds`.
- Journal-backed failure history adds additional wait time only for failing sources.
- A read error for the journal is treated conservatively as “unreadable,” causing a hold.
- Successful rows clear consecutive-failure chains.
- Recent source updates bypass the earned backoff so corrected configuration is tested immediately.
- Immediate refreshes are gated by both per-source deduplication and a minimum five-second spacing rule.
- Concurrency is enforced through a Tokio semaphore sized from `[fetch].max_concurrency`.

The schedule is represented logically as:

| Step | Source field or state | Decision rule |
|---|---|---|
| Enabled | `enabled` column | Not due if disabled. |
| TTL check | `cache_ttl_seconds`, `last_fetched_at` | Due when cache age exceeds TTL. |
| Healthy | Last fetch succeeded | Retry immediately after TTL. |
| Failing with history | Consecutive failures in `fetch_log` | Double base backoff, up to one hour. |
| Just edited | `updated_at` newer than failure timestamp | Clear backoff, retry now. |
| Immediate refresh | Admin channel request | Allowed once per five seconds per source. |

```mermaid
stateDiagram-v2
  [*] --> Unknown
  Unknown --> Due : "Enabled and TTL expired"
  Due --> Running : "Permits acquired"
  Running --> Failed : "Fetch or ingestion failed"
  Running --> Fetched : "Successful ingest"
  Failed --> Holding : "Failure backoff active"
  Holding --> Due : "Backoff elapsed or source updated"
  Fetched --> Waiting : "Cache TTL valid"
  Waiting --> Due : "TTL expired"
```

**Diagram sources**
- [scheduler.rs:60-198](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L60-L198)
- [scheduler.rs:201-590](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L201-L590)

**Section sources**
- [scheduler.rs:60-198](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L60-L198)
- [scheduler.rs:201-590](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L201-L590)

## Dependency Analysis

This section maps how the components depend on each other and where integration points could fail.

```mermaid
graph LR
  Config["AppConfig<br/>config.rs"] --> Scheduler["Scheduler<br/>scheduler.rs"]
  Config --> Fetcher["Fetcher<br/>fetcher.rs"]
  Models["Source model"] --> Scheduler
  Scheduler --> Fetcher
  Fetcher --> SSRAF["SSRF policy<br/>ssrf.rs"]
  SSRAF --> Config
  Scheduler --> IngestPolicy["Ingest policy<br/>ingest.rs"]
  Scheduler --> FetchLogRepo["Fetch-log repo<br/>repo/fetch_log.rs"]
  Scheduler --> DBPool["Database pool"]
  Fetcher --> DBPool
  IngestPolicy --> DBPool
```

Coupling observations:

- **Fetcher to SSRF**: tightly coupled for safety, but the resolver trait allows tests to simulate refusals.
- **Scheduler to fetcher**: loose coupling through the asynchronous `fetch` function; scheduler owns process-level scheduling, fetcher owns request-level correctness.
- **Scheduler to ingest policy**: policy is passed through ingest configuration so feed churn behavior remains central rather than duplicated in scheduler logic.
- **Fetch log**: independent write-read layer owned by the core crate; scheduler consumes it only for failure-history computation and retention.
- **DNS timeout**: computed centrally in `AppConfig::ssrf_dns_timeout` so fetcher and probe share the same bound.

Potential failure modes visible in the code:

| Component | Failure mode | Evidence in behavior |
|---|---|---|
| Fetcher | Budget exhaustion after retries | Returns specialized budget-exhausted error instead of sleeping past deadline. |
| Fetcher | Redirect loop | Reports a fixed 508 Loop Detected after maximum hops. |
| Fetcher | Redacted credentials leak risk | Uses helper to redact URLs in log messages. |
| SSRF | Resolver overload | Limited to 16 concurrent resolutions; answer truncated to 64 IPs. |
| SSRF | Long-term DNS stall | Lookup wrapped with timeout; unresolved failures return textual diagnostics. |
| Scheduler | Broken journal query | Holds back the source and emits a warn-level diagnostic. |
| Scheduler | Stale scheduler sweep | Tracks skipped ticks so operators can see if background work lags. |
| Scheduler | Task panic leaves in-flight state | Uses `Drop`-based guards keyed by source ID. |
| Fetch log | Expensive admin scanning | Uses keyset cursors and batch deletes. |

**Diagram sources**
- [config.rs:151-171](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L151-L171)
- [fetcher.rs:201-589](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L201-L589)
- [scheduler.rs:201-590](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L201-L590)
- [ssrf.rs:1-198](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ssrf.rs#L1-L198)
- [fetch_log.rs:201-653](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L201-L653)

**Section sources**
- [fetcher.rs:201-589](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L201-L589)
- [scheduler.rs:201-590](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L201-L590)
- [ssrf.rs:1-198](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ssrf.rs#L1-L198)

## Performance Considerations

For global proxy aggregation, tuning should preserve safety boundaries first, then adjust aggressiveness.

### Recommended Tuning Directions

| Scenario | Suggested focus | Rationale |
|---|---|---|
| Aggressive refresh for unreliable sources | Lower `cache_ttl_seconds`, raise `connect_timeout_secs`, raise `read_timeout_secs`, increase `max_retries`, lower `retry_base_backoff_ms` | Unstable upstreams benefit from faster detection and retries, but SSRF and redirect limits remain essential. |
| Conservative polling for stable feeds | Higher `cache_ttl_seconds`, moderate timeouts, fewer retries | Reduces load on reliable providers and prevents unnecessary CPU and bandwidth use. |
| Network congestion at startup | Increase `INGEST_BUDGET_HEADROOM` indirectly through scheduler design choices, or reduce `max_concurrency` | Prevents many slow fetches from blocking immediate refreshes and retention sweeps. |
| DNS instability | Raise `network.dns_timeout_secs`, keep max-concurrency low | Avoids overwhelming resolvers while giving hostile or slow authoritative servers a bounded wait. |
| Slow upstreams producing large responses | Reduce `max_response_bytes` and/or tighten `read_timeout_secs` | Prevents a large decoded body from consuming memory even if HTTP connectivity succeeds. |

### Important Constraints That Should Not Be Disabled Blindly

| Constraint | Why it matters |
|---|---|
| Redirect loop cap (five hops) | Prevents infinite redirect attacks and wasted retries. |
| URL-length cap | Prevents crafted subscription links from growing through redirects. |
| SSRF policy enforcement | Blocks private, loopback, link-local, cloud metadata, and other sensitive destinations. |
| Environment proxy bypass | Ensures egress goes to the vetted host, not an unintended system proxy. |
| Per-fetch budget | Keeps one source from occupying a concurrency permit forever. |
| Journal retention cleanup | Prevents fetch-log accumulation from locking SQLite WAL space. |

The relationship among scheduler and fetcher budgets is intentionally layered. The scheduler estimates worst-case fetch work and adds headroom; the fetcher enforces its own stricter budget around retries and backoff. An operation should not rely only on one layer because they protect different parts of the pipeline.

[No sources needed since this section provides general guidance derived from previously analyzed files]

## Troubleshooting Guide

### Common Failures and Their Likely Causes

| Symptom | Where to look | Likely interpretation |
|---|---|---|
| Persistent `SSRF policy blocked the resolved address` | Fetcher logs | The resolved IP belongs to a denied range, or the requested IP family has no usable address. |
| `invalid URL` or `unsupported scheme` | Fetcher logs, source URL | Malformed source configuration. |
| `redirect chain longer than ... hops` | Fetcher logs | Upstream redirect loop or misconfiguration. |
| Frequent HTTP 408 or 429 | Fetcher logs and upstream status | Transient server errors; fetcher retries them but may exhaust retries/budget. |
| `budget_exhausted` | Fetcher logs | Accumulated retries, backoffs, and connects ran out of the 180-second budget. |
| Never scheduled after failures | Scheduler diagnostics and fetch log | Backoff may still be active; check `next_retry_at` and consecutive failures. |
| Duplicate fetches after “Refresh now” clicks | Scheduler in-flight logs | Forced refreshes are spaced by five seconds per source. |
| Large response with zero proxies | Fetch log, parse-stage errors later | Fetch succeeded but parsing/normalization produced no usable entries. |
| Missing `duration_ms` or `attempts` | Legacy fetch-log rows or incomplete instrumentation | Older rows were written before those optional timing columns existed. |

### Interpreting Fetch Logs

When diagnosing a failed ingestion, start with these columns:

1. `fetched_at`: tells you whether the scheduler ever attempted the source.
2. `ok`: distinguishes successful from failed attempts.
3. `error_class`: groups the failure at a coarse level (`network`, `http_server`, `http_client`) for dashboard filtering.
4. `http_status`: indicates whether the upstream answered, especially useful for distinguishing transport errors from HTTP errors.
5. `error`: carries human-readable detail, including synthesized causes such as SSRF policy, oversized URLs, or redirect-loop reporting.
6. `bytes`: indicates how much decoded body was accepted, helping distinguish “no data” from “too much data”.
7. `proxies_found`: only meaningful after parsing; absence means the attempt failed before normalization.
8. `duration_ms`: helps identify whether retries and backoff dominated the timeline.
9. `attempts`: shows whether the fetcher retried internally or only the scheduler retried across intervals.

Useful admin operations include filtering the global journal by `error_class`, isolating one source by `source_id`, selecting only failures, and navigating pages with keyset cursors.

### Debugging Failed Ingestions

A recommended diagnostic order:

1. Confirm the source is enabled.
2. Confirm its TTL is actually due; if `last_fetched_at` exists but cache age is still low, the scheduler should not refresh it.
3. If the last attempts failed, check whether the backoff has elapsed.
4. Inspect the latest `fetch_log` row for the source.
5. Check `error_class` first to classify broadly, then `error` for specifics.
6. Compare `duration_ms` with configured timeouts:
   - Very small durations usually mean local or short-circuit failures.
   - Very large durations near the budget suggest retries, DNS stalls, slow upstreams, or large bodies.
7. Check `attempts`: a count higher than one means the fetcher itself retried.
8. If the error mentions SSRF, inspect the source URL, target host resolution, and IP family.
9. If redirects are involved, look for redirect-chain, URL-length, or anonymized-header problems.
10. If parsing fails downstream, inspect proxy count; a successful fetch returning zero proxies may indicate invalid feed content.

### Tuning Network Timeouts for Global Proxy Aggregation

Global aggregators often face mixed-quality upstreams. Use the following reasoning:

- `connect_timeout_secs` should reflect typical TCP/TLS handshake latency, plus DNS latency when applicable.
- `read_timeout_secs` should cover downloading a full compliant feed once; it is reduced dynamically by the remaining fetch budget per request.
- `retry_base_backoff_ms` is best tuned relative to the upstream’s retry strategy. Small bases suit aggressive upstream recovery; larger bases reduce amplification when many Fumox instances poll the same source.
- `max_retries` should account for transient failures but honor the global cap of 16.
- `cache_ttl_seconds` should match how quickly the upstream changes. Stable feeds may be refreshed minutes or hours after fetch; unstable or curated feeds may need more aggressive TTLs.
- `max_response_bytes` acts as a decompression-defense cap; lowering it reduces memory pressure but risks rejecting valid large directories.
- `max_concurrency` should balance source diversity against upstream provider capacity and server resources.

Configuration values come from `app.toml` and can be overridden by `FUMOX_*` environment variables, with the loader validating unknown keys to catch typos.

**Section sources**
- [fetcher.rs:1-197](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L197)
- [fetcher.rs:201-589](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L201-L589)
- [scheduler.rs:60-198](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L60-L198)
- [scheduler.rs:201-590](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L201-L590)
- [fetch_log.rs:42-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L42-L120)
- [fetch_log.rs:201-653](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L201-L653)
- [config.rs:151-171](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L151-L171)
- [config.rs:966-1004](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L966-L1004)

## Conclusion

Fumox’s ingestion architecture separates safety, scheduling, fetch reliability, and persistence clearly. The fetcher guarantees that every outbound connection is preceded by SSRF-aware validation and stays within strict time, retry, redirect, and size limits. The scheduler enforces process-wide resource controls and protects upstreams from excessive polling by combining TTL freshness, backoff, concurrency limits, and per-source in-flight guards. Fetch logs provide an operator-facing record of outcomes, sizes, durations, and categorized errors, while retention cleanup prevents journals from growing without bound.

For most operational scenarios, the safest starting point is conservative polling for stable feeds and targeted aggression only for known-unreliable sources. Always keep SSRF protections, redirect limits, response-size caps, and per-fetch budgets intact; tune TTLs, retries, and backoffs around the upstream’s expected behavior rather than disabling safety boundaries.

[No sources needed since this section summarizes without analyzing specific files]