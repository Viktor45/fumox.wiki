# Sources and Profiles

<cite>
**Referenced Files in This Document**
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [sources_repo.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs)
- [profiles_repo.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs)
- [fetcher.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs)
- [ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs)
- [scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
- [serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [admin_sources_handler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs)
- [admin_profiles_handler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Concepts: Sources vs Profiles](#core-concepts-sources-vs-profiles)
4. [Source Data Model](#source-data-model)
5. [Profile Data Model](#profile-data-model)
6. [Data Flow Architecture](#data-flow-architecture)
7. [Source Ingestion Lifecycle](#source-ingestion-lifecycle)
8. [Profile Query Lifecycle](#profile-query-lifecycle)
9. [Concrete Examples](#concrete-examples)
10. [Dependency Analysis](#dependency-analysis)
11. [Performance Considerations](#performance-considerations)
12. [Troubleshooting Guide](#troubleshooting-guide)
13. [Conclusion](#conclusion)

## Introduction

Fumox separates proxy collection from proxy serving. **Sources** are the collectors: they point at external feeds, download raw proxy lists, parse them, apply filters and pipeline rules, reconcile results into the central proxy table, and record fetch health. **Profiles** are the consumers: they select which proxies should be served, how to transform them, and what subscription output format clients receive.

A useful mental model is a factory assembly line:

- Sources are upstream supply contracts that bring raw parts (proxy entries) into the factory.
- The reconciliation step sorts, de-duplicates, status-maps, and stores those parts in inventory.
- Profiles are packaging stations that select items from inventory and assemble client-facing products.

```mermaid
flowchart TD
    A["External Proxy Feeds"] --> B["Sources<br/>URL + Headers + Auth + Schedule"]
    B --> C["Fetcher<br/>HTTP + SSRF Guard + Retries"]
    C --> D["Ingest Pipeline<br/>Decode → Parse → Filter → Reconcile"]
    D --> E["Central Proxy Store"]
    E --> F["Profiles<br/>Output Format + Countries + Access Control"]
    F --> G["Subscription Endpoints"]
    G --> H["Clients / Subscriptions"]
```

**Diagram sources**
- [fetcher.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L60)
- [ingest.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L1-L80)
- [serve.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L40)

## Project Structure

The relevant implementation is split across three layers:

| Layer | Responsibility | Key Files |
|---|---|---|
| Core models and repositories | Domain types, persistence mapping, and data access for Source and Profile | `fumox-core/src/models.rs`, `fumox-core/src/repo/sources.rs`, `fumox-core/src/repo/profiles.rs` |
| Server ingestion and scheduling | Background fetching, retry/backoff logic, journaling, and geo resolution | `fumox-server/src/fetcher.rs`, `fumox-server/src/ingest.rs`, `fumox-server/src/scheduler.rs` |
| Public API and Admin UI | Subscription endpoint routing, profile composition handling, source administration | `fumox-server/src/serve.rs`, `fumox-server/src/admin/handlers/sources.rs`, `fumox-server/src/admin/handlers/profiles.rs` |

```mermaid
graph TB
    subgraph "Core"
        M["Domain Models<br/>(Source, Profile, OutputFormat)"]
        RS["Source Repository"]
        RP["Profile Repository"]
    end

    subgraph "Server"
        SCH["Scheduler"]
        FE["Fetcher"]
        IN["Ingest"]
        SV["Public Subscription Router"]
        ASH["Admin Handlers"]
        APH["Admin Handlers"]
    end

    subgraph "External"
        UP["Upstream Proxy Providers"]
        CLI["Proxy Clients"]
    end

    M --> RS
    M --> RP
    SCH --> FE
    SCH --> IN
    FE --> UP
    IN --> RS
    SV --> RP
    SV --> RP
    ASH --> RS
    APH --> RP
    CLI --> SV
```

**Diagram sources**
- [scheduler.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L40)
- [fetcher.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L60)
- [ingest.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L1-L80)
- [serve.rs:150-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L150-L180)
- [admin_sources_handler.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L1-L30)
- [admin_profiles_handler.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L1-L30)

**Section sources**
- [scheduler.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L40)
- [fetcher.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L60)
- [ingest.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L1-L80)
- [serve.rs:150-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L150-L180)
- [admin_sources_handler.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L1-L30)
- [admin_profiles_handler.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L1-L30)

## Core Concepts: Sources vs Profiles

### What a Source Is

A Source answers these questions:

- **Where** does the raw proxy list come from?
- **How** is it fetched?
- **What formats and protocols** are accepted?
- **When** should it refresh?
- **How** do its errors behave?
- **What has changed since the last successful run**?

The source configuration contains the URL, request configuration including authentication headers, IP family constraints, protocol allowlists, encoding and input format hints, tags, optional transformation pipeline references, and TTL-based caching controls.

### What a Profile Is

A Profile answers these questions:

- **Which name and identifier** identify this subscription for operators and clients?
- **Which output format** should be returned: URI list, Base64-encoded document, Clash YAML, or sing-box JSON?
- **Is this profile currently enabled**?
- **Who may access it**: slug path, access token, or both?
- **What filters apply**: country selection and whether unknown-country proxies are included?
- **What transformation pipeline** applies before emitting output?

### Key Distinction

| Aspect | Source | Profile |
|---|---|---|
| Direction | Inbound (consumes upstream) | Outbound (emits downstream) |
| Identity | Provider feed contract | Client output contract |
| Primary key fields | URL, encoding, input format | Output format, countries, pipeline |
| Health tracking | Last attempt, error class, schedule backoff | Enabled/disabled toggle |
| Typical count per deployment | Multiple providers | Multiple output variants |
| Subscription role | Produces canonical proxy entries | Serves final subscription output |
| Error visibility | Fetch logs, last error, error class | Exposes stale responses with warning headers |

**Section sources**
- [models.rs:1000-1173](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1000-L1173)
- [admin_sources_handler.rs:100-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L100-L200)
- [admin_profiles_handler.rs:60-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L60-L160)

## Source Data Model

The source domain is defined centrally in `fumox-core`, while repository code persists and reconstructs it. Below is the conceptual attribute table for a source.

| Attribute | Meaning | Behavior |
|---|---|---|
| `id` | Internal surrogate key assigned by the application | Unique row identity; used for lifecycle operations |
| `slug` | Optional human-friendly URL segment | Not required; when present it can participate in public routes |
| `access_token` | Per-source endpoint authentication secret | Stored as a hash in the database |
| `name` | Human-readable label displayed in the admin panel | Required string for operators |
| `url` | Upstream proxy feed location | Subject to SSRF protection, max length checks, and redirect limits |
| `enabled` | Whether the scheduler considers it for background refresh | Disabled sources remain persisted but are not scheduled |
| `encoding` | Transport payload encoding such as Auto or Base64 | Determines how the downloaded bytes are decoded |
| `input_format` | Override for the parser when the content type cannot be guessed | Applies only to inbound parsing |
| `protocols` | Allowed proxy schemes such as vless, vmess, trojan | Empty means no protocol filter; unsupported schemes are dropped during ingestion |
| `cache_ttl_seconds` | Time-to-live for a successful fetch | Short-circuits refreshes until the TTL elapses |
| `tags` | JSON array of classification labels | Supports admin filtering and display |
| `pipeline` | Compressed processing steps applied to entries | Optional; stored as JSON text mapped through repository helpers |
| `headers` | Authentication and custom HTTP request headers | Stored as JSON; masked from UI representations |
| `ip_family` | IPv4-only, IPv6-only, or unfiltered restriction | Affects fetcher behavior and proxy storage |
| `created_at` / `updated_at` | Row timestamps | Updated on administrative writes; creation time is preserved |
| `last_fetched_at` | Timestamp of the last successful fetch | Used for freshness short-circuiting |
| `last_error` | Text description of the most recent failure | Read from the current source state, not always from an old log entry |
| `error_class` | Coarse category: network, http_server, or http_client | Enables grouped journaling and scheduling backoff |

### Request Configuration Details

Sources attach request configuration to their URL through headers and encoding settings. The server’s fetcher enforces:

- Maximum URL length.
- Maximum number of redirects.
- Per-fetch wall-clock budget.
- Max retry cap.
- SSRF policy checks so private, loopback, link-local, or wrong-family addresses are refused.
- Environment-proxy bypass so the vetted address remains pinned during resolution.

This ensures the URL passed into the source is the same URL connected to.

### Retry and Failure Semantics

Not every fetch failure is retried:

| Failure Type | Recoverable | Why |
|---|---:|---|
| Transient network error | Yes | May succeed later |
| HTTP server error | Yes | Back-end may recover |
| Permanent network error | No | Malformed URL or unusable target |
| Response too large | No | Body size property does not change with retries |
| SSRF policy rejection | No | Refusal is a property of the target |

The fetcher records attempt counts on classified failures so operators can see how many HTTP requests occurred inside one ingestion attempt.

```mermaid
classDiagram
    class Source {
        +String id
        +Option~String~ slug
        +Option~String~ access_token
        +String name
        +String url
        +bool enabled
        +Encoding encoding
        +Option~InputFormat~ input_format
        +Vec~Scheme~ protocols
        +i64 cache_ttl_seconds
        +Option~Vec~String~~ tags
        +Option~Value~ pipeline
        +Option~BTreeMap~ String, String ~~ headers
        +Option~IpFamily~ ip_family
        +i64 created_at
        +i64 updated_at
        +Option~i64~ last_fetched_at
        +Option~String~ last_error
        +Option~ErrorClass~ error_class
    }

    class FetchFailure {
        +attempts() u32
        +is_recoverable() bool
        +error_class() ErrorClass
        +http_status() Option<u16>
        +set_attempts(u32) void
        +http_client_why(u16, Option~&str~~) FetchFailure
    }

    Source --> FetchFailure : "records last_error and error_class"
```

**Diagram sources**
- [sources_repo.rs:1-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L100)
- [fetcher.rs:60-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L60-L160)

**Section sources**
- [sources_repo.rs:1-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L100)
- [fetcher.rs:1-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L160)
- [admin_sources_handler.rs:300-450](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L300-L450)

## Profile Data Model

The Profile domain type lives next to other wire-name enums in the core models layer. Its persistence layer stores enabled state, timestamps, access control, name, output format, country filters, and pipeline configuration.

| Attribute | Meaning | Behavior |
|---|---|---|
| `id` | Internal surrogate key | Unique profile identity |
| `slug` | Optional URL segment | Changes affect public links |
| `access_token` | Per-subscription authentication secret | Stored hashed alongside source tokens |
| `name` | Operator-visible name | Displayed in list and form |
| `output_format` | Selected subscription encoder | Supported values include uri_list, base64, clash, sing_box |
| `pipeline` | Transformation definition | Stored as compressed JSON; optional |
| `countries` | Normalized country-code allowlist | Trims whitespace, uppercases, deduplicates, ignores blanks |
| `include_unknown_country` | Whether ungeo-proxied entries are included | Defaults false in configuration parsing |
| `enabled` | Subscription availability | Toggle updates atomically without rewriting unrelated fields |
| `created_at` / `updated_at` | Persistence timestamps | Updated on changes; never altered by query rendering |

### Access Controls

Profiles expose two access-control primitives:

1. **Path-based access**: The slug becomes part of the `/sub/{token-or-slug}` route when configured.
2. **Token-based access**: The profile carries its own secret separate from any shared endpoint-level mechanism.

Both the source and profile repository layers store tokens as hashed values, so secrets never pass through the database write path in plain form.

### Country Filtering

The country list goes through a normalization routine that preserves order but removes duplicate codes after trimming and uppercasing. If no countries are configured, no geographic country filter is applied. The `include_unknown_country` flag is distinct from the country list and specifically governs proxies whose geolocation could not be resolved.

```mermaid
classDiagram
    class Profile {
        +String id
        +Option~String~ slug
        +Option~String~ access_token
        +String name
        +OutputFormat output_format
        +Option~Value~ pipeline
        +Vec~String~ countries
        +bool include_unknown_country
        +bool enabled
        +i64 created_at
        +i64 updated_at
    }

    class ProfileRepository {
        +create(executor, profile) Result
        +update(executor, profile) Result
        +upsert_with_sources(pool, profile, sources, is_new) Result
        +toggle_enabled(pool, id) Result
    }

    Profile --> ProfileRepository : "persisted through"
```

**Diagram sources**
- [profiles_repo.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L1-L120)

**Section sources**
- [profiles_repo.rs:1-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L1-L180)
- [admin_profiles_handler.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L1-L120)

## Data Flow Architecture

The relationship between Source and Profile is intentionally indirect. Sources populate the canonical proxy store; Profiles pull from that store. This separation avoids making profiles responsible for upstream discovery or connection health.

```mermaid
sequenceDiagram
    participant Scheduler as "Scheduler"
    participant Source as "Source"
    participant Fetcher as "Fetcher"
    participant Ingest as "Ingest"
    participant Store as "Proxy Store"
    participant Profile as "Profile"
    participant Public as "Public Endpoint"
    participant Client as "Client"

    Note over Scheduler,Source: Ingestion Path
    Scheduler->>Source: Evaluate due + TTL + backoff
    Source->>Fetcher: Download URL with auth + headers
    Fetcher-->>Source: Payload or classified failure
    Source->>Ingest: Decode → Parse → Filter → Reconcile
    Ingest->>Store: Persist canonical proxies

    Note over Public,Client: Subscription Path
    Client->>Public: GET /sub/profile-id
    Public->>Profile: Load profile + output format
    Public->>Store: Query enabled proxies matching profile
    Profile-->>Public: Final transformed response
    Public-->>Client: Subscription body
```

**Diagram sources**
- [scheduler.rs:200-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L200-L350)
- [ingest.rs:80-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L80-L200)
- [serve.rs:150-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L150-L220)

**Section sources**
- [scheduler.rs:200-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L200-L350)
- [ingest.rs:80-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L80-L200)
- [serve.rs:150-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L150-L220)

## Source Ingestion Lifecycle

An ingestion pass is end-to-end for one source: fetch, decode, parse, filter, reconcile, journal, and update the source’s fetch stamp.

### Freshness Short-Circuit

If a source already has a successful `last_fetched_at` that is younger than `cache_ttl_seconds`, the fetch step is skipped. The database snapshot is considered fresh enough, so the operation returns success without touching the network. Forced refreshes from the admin interface bypass this rule.

```mermaid
flowchart TD
    Start([Start ingest_source]) --> Fresh{"last_fetched_at younger than TTL?"}
    Fresh -->|Yes| SkipFetch["Skip HTTP fetch"]
    SkipFetch --> OkShortCircuit["Return success with zero new proxies"]
    Fresh -->|No| Fetch["Download + decode + parse"]
    Fetch --> FetchOK{"Successful payload?"}
    FetchOK -->|No| JournalFailure["Journal classified failure"]
    FetchOK -->|Yes| Reconcile["Filter, merge, reconcile"]
    Reconcile --> StoreOK{"Persist successful?"}
    StoreOK -->|Yes| Success["Journal success, update last_fetched_at, enqueue probe queue"]
    StoreOK -->|No| StorageError["Journal storage failure"]
    JournalFailure --> End([End])
    OkShortCircuit --> End
    Success --> End
    StorageError --> End
```

**Diagram sources**
- [ingest.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L1-L120)

### Scheduler Decision Logic

The scheduler does not blindly invoke every source every 30 seconds. It uses three layered checks:

1. Has the ordinary TTL elapsed since the last successful fetch?
2. Does the journal indicate recent consecutive failures?
3. Has exponential backoff elapsed since the latest attempt?

Additionally, a successful admin edit resets backoff eligibility because an updated source implies its configuration may have been corrected.

| Condition | Behavior |
|---|---|
| TTL not elapsed | Wait for next sweep |
| First fetch or history absent | Allow when TTL is due |
| Journal unreadable | Hold source back |
| Recent failures without sufficient backoff | Delay next attempt |
| Source updated since last failed attempt | Clear previous backoff |

**Section sources**
- [ingest.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L1-L200)
- [scheduler.rs:40-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L40-L180)

## Profile Query Lifecycle

Profile queries do not touch upstream provider URLs. They read the already-reconciled proxy store and assemble the requested output format.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Router as "Public Router"
    participant ProfileRepo as "Profile Repository"
    participant ProxyRepo as "Proxy Repository"
    participant Cache as "Response Cache"
    participant Client2 as "Client"

    Client->>Router: GET /sub/{profile-token-or-slug}
    Router->>ProfileRepo: Load enabled profile by id or slug
    Router->>Cache: Check rendered output
    alt Cache hit
        Cache-->>Router: Rendered document
    else Cache miss
        Router->>ProxyRepo: Query enabled proxies matching profile filters
        ProxyRepo-->>Router: Canonical proxy rows
        Router->>Client: Assemble format-specific response
    end
    Router-->>Client: 200 response with optional stale/parse-warning headers
    Client2->>Router: GET /export/ready/{token}
    Router-->>Client2: Special live-ready export
```

**Diagram sources**
- [serve.rs:150-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L150-L220)

### Outcome Mapping

The public router maps backend conditions to HTTP behavior:

| Backend Condition | Client Response | Caching |
|---|---|---|
| Recoverable source errors | DB snapshot marked stale | Cached |
| Unrecoverable HTTP client error | Forwards upstream status | Not cached |
| Parse error | Stale snapshot or empty valid output | Warning header added |
| All proxies quarantined or removed | Empty valid output | Warning header added |
| Format-incompatible entries | Output + skipped-count header | Partially cached |

**Section sources**
- [serve.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L80)
- [serve.rs:150-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L150-L220)

## Concrete Examples

### Example A: One Source Pulling From Multiple Upstream Providers

In practice, administrators create multiple source rows, one per upstream provider. Each source retains its own URL, headers, and schedule. During ingestion, the scheduler independently evaluates each source’s TTL and failure backoff. During output, profile queries consume the combined result from the central proxy store rather than the individual upstreams.

| Provider | Source URL Pattern | Notes |
|---|---|---|
| Free proxy aggregator | Public list page | Often requires no authentication; may return varied formats |
| Premium subscription | Token-bearing share URL | Uses source `headers` or encoded token |
| Private team share | Organization-scoped endpoint | Requires authorization header and restricted IP family |
| Geo-aware exporter | Region-filtered endpoint | Constrained through source `protocols` or pipeline drop rules |

All four would reconcile into the same proxy table. A single profile could serve a consolidated view; another profile might restrict to a subset of protocols or countries.

### Example B: Multiple Profiles Serving Different Clients

Imagine these subscription contracts:

| Client | Profile Purpose | Output Format | Selection Rule |
|---|---|---|---|
| Mobile app default | Standard proxy list | URI list | All eligible proxies |
| Corporate Clash dashboard | Structured config | Clash YAML | Preferred regions, higher confidence |
| Desktop sing-box client | Modern structured format | sing_box JSON | Regional filter, pipeline transformations |
| Legacy importer | Machine-read bundle | Base64 | Narrow scope for migration |

Each profile defines its own output format, enabled state, and access token. None of the profiles perform HTTP fetches themselves; they transform and serve whatever reconciled proxies exist.

### Example C: Conflict Resolution Between Source and Profile

| Question | Resolved By | Reason |
|---|---|---|
| “Can this upstream feed be refreshed?” | Source + Scheduler | Depends on URL, enabled state, TTL, and backoff |
| “Which upstreams contributed?” | Central proxy store reconciliation | Proxies are normalized before being selected |
| “Which proxies should my client see?” | Profile + Output Format | Depends on country, pipeline, enabled state, and format support |
| “Is the answer stale?” | Source fetch timestamp + public router | Stale responses can still be served with warning headers |
| “Why did this source fail?” | Source repository + fetch log | Last error and error class describe the feed, not client output |

## Dependency Analysis

The dependency direction is deliberately one-way: ingestion moves from Source → Fetcher → Ingest → Proxy Store, while profile rendering moves from Public Endpoint → Profile → Proxy Store. There is no reverse edge requiring the proxy store to understand upstream subscription endpoints.

```mermaid
graph LR
    Source["Source<br/>url, headers, ttl, protocols"] --> Fetcher["Fetcher<br/>HTTP + SSRF + retries"]
    Fetcher --> Ingest["Ingest<br/>decode + parse + reconcile"]
    Ingest --> ProxyStore["Proxy Store"]
    Profile["Profile<br/>format + countries + enabled"] --> ProfileRepo["Profile Repository"]
    ProfileRepo --> ProxyStore
    PublicAPI["Public API<br/>/sub, /src, /export/*"] --> ProfileRepo
    PublicAPI --> ProxyStore
```

**Diagram sources**
- [sources_repo.rs:80-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L80-L160)
- [profiles_repo.rs:100-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L100-L180)
- [ingest.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L1-L120)
- [serve.rs:150-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L150-L220)

**Section sources**
- [sources_repo.rs:80-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L80-L160)
- [profiles_repo.rs:100-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L100-L180)
- [serve.rs:150-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L150-L220)

## Performance Considerations

Sources and profiles optimize different concerns.

### Source Optimization

- **TTL-driven refresh short-circuiting** avoids unnecessary network calls.
- **Concurrent source refreshing** bounded by a semaphore prevents the server from exhausting resources.
- **Exponential backoff for failures** reduces upstream hammering while keeping the scheduler responsive.
- **Per-fetch wall-clock budgets** ensure long-running or hanging upstreams cannot hold concurrency permits indefinitely.
- **Dedicated in-flight guards** avoid duplicate refreshes triggered by repeated admin clicks.

### Profile Optimization

- **Profile-enabled toggles** allow quick disablement without deletion.
- **Country normalization** reduces redundant storage and avoids ambiguous filters.
- **Access-token hashing** protects stored credentials without exposing them to templates or queries unnecessarily.
- **Public endpoint outcomes** distinguish recoverable vs unrecoverable errors, allowing clients to reuse stale cache data when safe.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Source Fails to Refresh

Check the following attributes in source configuration and repository state:

| Symptom | Likely Source Attribute | Action |
|---|---|---|
| Never refreshed | `enabled = false` | Enable the source |
| Immediately skipped | `last_fetched_at` within `cache_ttl_seconds` | Increase TTL or use forced refresh |
| Scheduled backoff | Consecutive failures visible in logs | Inspect URL, headers, protocol compatibility |
| Repeated transient failure | `error_class = network` or `http_server` | Treat as recoverable; wait for backoff |
| Repeated client refusal | `error_class = http_client` | Inspect upstream policy or SSRF rejection |

The admin handler exposes a source card showing encoding, IP family, tags, TTL, timestamps, last error, error class, enabled state, and whether a token is configured.

### Subscription Returns Stale Content

Stale responses are sometimes intentional. When a source error is recoverable, the public router may return the database snapshot with a stale indicator instead of failing completely. Use the following indicators:

- Check whether the source’s last error class is recoverable.
- Confirm the profile is enabled.
- Verify the requested profile token or slug exists.
- Observe the public endpoint’s documented stale/warning semantics.

### Unexpected Proxies Are Missing

Missing proxies can originate in either stage:

| Stage | Filter | Effect |
|---|---|---|
| Source ingestion | `protocols` allowlist | Non-matching schemes are discarded |
| Source ingestion | Pipeline drop rules | Entries filtered out before reconciliation |
| Source ingestion | Drop-gate policy | Alters alive-linger linkage behavior |
| Profile output | `countries` list | Non-listed countries excluded |
| Profile output | `include_unknown_country` | Unknown geolocation may be excluded |
| Profile output | Output format limitations | Some encoders cannot express all proxy parameters |

**Section sources**
- [admin_sources_handler.rs:100-250](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L100-L250)
- [serve.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L40)
- [profiles_repo.rs:60-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L60-L140)

## Conclusion

Sources and Profiles are complementary subsystems with clear boundaries:

- **Sources define ingestion**: where to connect, how to authenticate, what to accept, when to retry, and how to report health.
- **Profiles define presentation**: what to serve, in what format, to whom, under which filters, and whether they are active.

The most important design insight is that they do not tightly couple upstream networks to downstream subscriptions. A provider may fail, recover, or rotate URLs, while a client continues consuming a stable profile endpoint. Conversely, operators can introduce many output contracts around the same reconciled proxy store without changing upstream contracts.

Operational best practices follow naturally from this architecture:

1. Configure one Source per upstream provider.
2. Keep Source URLs, headers, TTLs, and protocol filters tight against actual feeds.
3. Create one Profile per consumer or distribution contract.
4. Limit Profile country lists and pipelines to what clients require.
5. Use access tokens for sensitive subscriptions and slugs only for predictable public routing.
6. Monitor Source fetch health separately from Profile availability.
7. Treat stale profile responses as informational unless the client needs strict freshness.