# Output Formats and Subscription Endpoints

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [cache.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs)
- [pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs)
- [lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [params.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/params.rs)
- [formats/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs)
- [formats/clash.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs)
- [formats/singbox.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs)
- [profiles.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs)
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
This document explains Fumox's output formatting and subscription endpoints: how filtered, enriched, and health-checked proxies are converted into Clash/Mihomo YAML, sing-box JSON, plain URI lists, or base64-encoded strings according to profile configuration. It documents the public `/sub/{id}` and `/src/{id}` URL patterns, query parameters, response headers, content types, access tokens, caching, header handling for upstream proxy sources, and behavior under load. It also provides client integration pointers and guidance for diagnosing malformed or unexpected subscriptions.

The subscription surface is intentionally format-driven by profile configuration rather than per-request overrides: clients receive the format that a profile owns (URI list, base64, Clash, or sing-box). The processing pipeline is applied before encoding, so clients see only proxies selected by protocol filters, country allowlists, health rules, and other pipeline steps configured on the source and/or profile.

**Section sources**
- [README.md:5-18](https://github.com/viktor45/fumox/blob/main/README.md#L5-L18)
- [USERGUIDE.md:40-83](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L40-L83)

## Project Structure
Fumox splits shared logic from HTTP serving:

- `fumox-core` models, parsers, formatters, geo resolution, fingerprinting, storage accessors, and pipeline types.
- `fumox-server` loads configuration, runs background fetchers, serves `/sub`, `/src`, `/healthz`, and exposes the admin panel.
- `fumox-probe` is a separate health-check daemon that drives meow-rs tunnel checks; this document focuses on the server-side rendering path.

```mermaid
graph TB
    CLIENT["Proxy Client"] --> SUB["GET /sub/{id}<br/>Profile-based rendering"]
    CLIENT --> SRC["GET /src/{id}<br/>Single-source rendering"]
    CLIENT --> HEALTH["GET /healthz"]
    SUB --> ROUTER["Public Router"]
    SRC --> ROUTER
    HEALTH --> ROUTER
    ROUTER --> SERVE["serve.rs<br/>Caching + Endpoint Handlers"]
    SERVE --> PIPE["Pipeline<br/>filter → rename → geo → health → dedup → sort"]
    SERVE --> ENCODER["Formatter Layer"]
    ENCODER --> CLASH["Clash/Mihomo YAML"]
    ENCODER --> SINGBOX["sing-box JSON"]
    ENCODER --> URILIST["Plain URI List"]
    ENCODER --> BASE64["Base64 Blob"]
    PIPE --> DB["SQLite"]
    GEO["Geo Resolver"] --> PIPE
```

**Diagram sources**
- [serve.rs:150-195](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L150-L195)
- [serve.rs:500-850](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L850)
- [serve.rs:900-1284](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L900-L1284)
- [formats/mod.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L30)

**Section sources**
- [main.rs:1-58](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L58)
- [serve.rs:150-195](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L150-L195)
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)

## Core Components
- **Subscription router**: Registers `/sub/{id}`, `/src/{id}`, public export endpoints, and `/healthz` behind a rate-limit layer.
- **Profile resolver**: Loads a profile by token or slug, enforces enabled state, and optionally checks its access token.
- **Source resolver**: Loads a source by token or slug for single-source feeds and applies its own pipeline.
- **Cache layer**: Provides hit/stale/miss paths with stale-while-revalidate, inline render singleflighting, generation-guarded writes, and source-scoped invalidation.
- **Processing pipeline**: Merges source and profile pipelines, applies filters, renaming, geo enrichment, health filtering, deduplication, sorting, and caps.
- **Encoders**: Convert processed `ProxyEntry` instances into the profile-selected output format while reporting skipped incompatible entries.

Key implementation anchors:
- Public routing and endpoint handlers live in [serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs).
- Cache model, staleness policy, inline renders, and invalidation live in [cache.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs).
- Pipeline merging, compilation, apply/finalize, and issue reporting live in [pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs).
- Shared output-format helpers, name deduplication, supported-scheme counts, and encoder skeletons live in [formats/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs).
- Clash/Mihomo-specific mapping lives in [formats/clash.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs).
- sing-box-specific outbound mapping lives in [formats/singbox.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs).
- Profile and source domain types and `OutputFormat` live in [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs) and [profiles.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs).
- Parameter semantics used by encoders and pipeline live in [params.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/params.rs).

**Section sources**
- [serve.rs:150-205](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L150-L205)
- [serve.rs:500-850](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L850)
- [cache.rs:4-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L4-L70)
- [formats/mod.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L40)

## Architecture Overview
A subscription request follows one of two tracks:

| Path | Purpose | Selected outputs |
|---|---|---|
| `GET /sub/{token-or-slug}` | Render a profile’s selected sources through merged and profile-level pipeline rules. | Any profile-defined format: `uri_list`, `base64`, `clash`, `sing_box`. |
| `GET /src/{token-or-slug}` | Render a single source’s current persisted proxies after health filtering. | Plain URI list; the source’s TTL determines freshness. |
| `GET /healthz` | Liveness probe independent of subscription cache saturation. | Internal process health, not dependent on rendered output size. |

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Router as "Public Router"
    participant Handler as "serve_sub or serve_src"
    participant Cache as "Processed Caches"
    participant Db as "Database"
    participant Geo as "Geo Resolver"
    participant Encoder as "Format Encoder"

    Client->>Router: "GET /sub/{id}?token=...&filters=..."
    Router->>Handler: "Resolve id and rate limit"
    Handler->>Db: "Load profile or source"
    alt /sub
        Handler->>Db: "Load profile member sources"
    end
    Handler->>Cache: "Get cached rendered result"
    alt cache miss or stale
        Handler->>Db: "Read linked proxies and metadata"
        Handler->>Handler: "Merge profiles/sources → filter → geo → health → dedup → sort"
        Handler->>Geo: "Enrich geography where available"
        Handler->>Encoder: "Encode according to profile format"
        Handler->>Cache: "Store 200 result"
    end
    Handler-->>Client: "HTTP {status} + Content-Type + X-Fumox-*"
```

**Diagram sources**
- [serve.rs:500-850](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L850)
- [serve.rs:900-1284](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L900-L1284)
- [cache.rs:246-260](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L246-L260)

## Detailed Component Analysis

### Public Subscription Endpoints

#### Profile endpoint: `/sub/{token-or-slug}`

- Method: `GET`
- Format selection: Fixed by the profile. A `?format=` query parameter is rejected with HTTP 400.
- Optional authentication: If the profile row stores an access token, the request must provide `?token=` or `Authorization: Bearer <token>`. Authentication uses constant-time verification against a stored hash.
- Response statuses:
  - `200 OK` when the pipeline produces a valid output, even if every remaining proxy is quarantined or removed.
  - `404 Not Found` for unknown or disabled profiles.
  - `403 Forbidden` when an optional access token is missing or incorrect.
  - `429 Too Many Requests` when the global public rate limiter rejects the request.
  - Unrecoverable upstream error (`http_client`) returns the originating status code without caching it.

```mermaid
flowchart TD
    Start["Incoming GET /sub/{id}"] --> CheckFormat{"?format= present?"}
    CheckFormat -->|Yes| Reject400["Return 400<br/>\"format fixed by profile\""]
    CheckFormat -->|No| LoadProfile["Load profile by token or slug"]
    LoadProfile --> Enabled{"Enabled?"}
    Enabled -->|No| NotFound["Return 404"]
    Enabled -->|Yes| TokenCheck{"Profile requires token?"}
    TokenCheck -->|Yes| VerifyToken{"Query or Authorization matches?"}
    VerifyToken -->|No| Forbidden["Return 403"]
    VerifyToken -->|Yes| CacheLook["Checked caches"]
    TokenCheck -->|No| CacheLook
    CacheLook --> Fresh{"Fresh entry?"}
    Fresh -->|Yes| Return200["Return 200"]
    Fresh -->|No| Revalidate["Stale serve + background re-render"]
```

**Diagram sources**
- [serve.rs:500-570](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L570)
- [serve.rs:647-726](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L647-L726)

**Section sources**
- [serve.rs:500-634](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L634)

#### Source endpoint: `/src/{token-or-slug}`

- Method: `GET`
- Format selection: Always plain URI list, regardless of profile configuration.
- Optional authentication: Each source can independently require an access token checked from `?token=` or `Authorization: Bearer`.
- Health selection: Only `alive` and `ready` proxies are emitted for a `/src` snapshot. Unknown, quarantine, and removed proxies are excluded even if the source pipeline would otherwise allow them.
- Staleness indicator: Responds with `X-Fumox-Stale: true` when recent feed problems indicate the current snapshot may be older than expected (network errors, HTTP-server-side failures, or storage write failures).

```mermaid
flowchart TD
    SrcStart["Incoming GET /src/{id}"] --> SrcNotFound{"Source exists and enabled?"}
    SrcNotFound -->|No| Src404["Return 404"]
    SrcNotFound -->|Yes| SrcToken{"Source requires token?"}
    SrcToken -->|Yes| SrcVerify{"Query or Authorization matches?"}
    SrcVerify -->|No| SrcForbidden["Return 403"]
    SrcVerify -->|Yes| SrcLoad["Load source and compiled pipeline"]
    SrcToken -->|No| SrcLoad
    SrcLoad --> ReadRows["Load linked proxies for this source"]
    ReadRows --> FilterAlive["Keep Alive or Ready"]
    FilterAlive --> ApplyPipe["Apply source pipeline"]
    ApplyPipe --> EncodeUri["Encode plain URI list"]
    EncodeUri --> SrcHeaders["Add source warnings and interval"]
```

**Diagram sources**
- [serve.rs:590-666](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L590-L666)
- [serve.rs:1200-1284](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1200-L1284)

**Section sources**
- [serve.rs:590-666](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L590-L666)
- [serve.rs:1158-1284](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1158-L1284)

#### Health endpoint: `/healthz`

- Method: `GET`
- Purpose: Container liveness and orchestration probes.
- Behavior: Added after the public rate-limit layer so a saturated subscription endpoint does not cause a healthy instance to appear unhealthy. Its database pool is reserved separately and is not driven by subscription render volume.

**Section sources**
- [serve.rs:195-255](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L195-L255)

### Processing Pipeline and Output Selection

#### Input formats and normalized proxy model

Fumox ingests multiple input representations:

| Input representation | Parser location | Normalized type |
|---|---|---|
| URI lists, scheme links | `parsers` | `ProxyEntry` |
| Clash/Mihomo input YAML | `parsers::clash` | `ProxyEntry` |
| sing-box input JSON | `parsers::singbox` | `ProxyEntry` |

Each `ProxyEntry` carries:

| Field | Meaning |
|---|---|
| `scheme` | Protocol such as `vless`, `vmess`, `trojan`, `ss`, `hysteria2`, `tuic`, `mieru`, `socks5`, `naive`, `snell`, `anytls`. |
| `name` | Display name used for deduplicated suffixing (not part of the fingerprint). |
| `host`, `port` | Network endpoint. |
| `credential` | Scheme-dependent secret (UUID, password, or encoded credentials). |
| `params` | Ordered, original parameters so round-trip fidelity can preserve unknown values. |
| `raw_path` | Path segment preserved verbatim for some protocols. |
| `fingerprint()` | Deterministic identity derived from protocol, host, port, credential, and security parameters, not display name. |

The fingerprint is what prevents duplicate nodes across names and sources; name changes alone do not create new entries.

```mermaid
classDiagram
    class ProxyEntry {
        +Scheme scheme
        +string name
        +string host
        +uint16 port
        +string credential
        +Param[] params
        +string raw_path
        +string raw_line
        +fingerprint() string
        +param(key) Option~string~
    }

    class Param {
        +string key
        +string value
        +bool known
        +bool bare
    }

    class Scheme {
        +as_str() string
        +is_probeable() bool
        +all() Scheme[]
    }

    ProxyEntry --> Scheme : "protocol"
    ProxyEntry --> Param : "ordered parameters"
```

**Diagram sources**
- [models.rs:12-83](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L12-L83)
- [models.rs:315-372](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L315-L372)

**Section sources**
- [models.rs:12-83](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L12-L83)
- [models.rs:315-372](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L315-L372)

#### Profile-to-pipeline relationship

A profile has:

| Attribute | Role |
|---|---|
| ID and optional human-readable slug | Used as the subscription path. |
| `output_format` | Selects `uri_list`, `base64`, `clash`, or `sing_box`. |
| `pipeline` | JSON pipeline rules. Source-level pipeline is merged under the profile pipeline. |
| `countries` | Optional country allowlist. Unknown-country proxies are excluded unless the profile enables `include_unknown_country`. |
| `enabled` | Disabled profiles are treated as not found. |
| `access_token` | Optional bearer token required for `/sub/{id}`. |

Profile persistence and loading are implemented around a repository layer whose read/write columns include `output_format`, `pipeline`, `countries`, and `include_unknown_country`.

```mermaid
classDiagram
    class Profile {
        +string id
        +string name
        +string slug
        +OutputFormat output_format
        +Json pipeline
        +String[] countries
        +bool include_unknown_country
        +bool enabled
        +Option hash access_token
    }

    class OutputFormat {
        +UriList
        +Base64
        +Clash
        +SingBox
        +as_str() string
        +parse(string) Result
    }

    class ProfileRepo {
        +get(pool, id)
        +get_sources(pool, profile_id)
        +composition(pool, profile_id)
        +dedup_stats(pool, profile_id)
    }

    Profile --> OutputFormat : "declares output"
    ProfileRepo --> Profile : "persists and loads"
```

**Diagram sources**
- [models.rs:682-759](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L682-L759)
- [profiles.rs:7-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L7-L50)
- [profiles.rs:76-146](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L76-L146)

**Section sources**
- [models.rs:682-759](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L682-L759)
- [profiles.rs:7-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L7-L50)
- [profiles.rs:76-146](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L76-L146)

#### Filter, sort, and cap ordering

For a profile endpoint:

1. Resolve profile member sources in profile order.
2. Disable or vanished sources are dropped.
3. For each member, merge its source pipeline under the profile pipeline and compile it once.
4. Load all linked proxies from SQLite.
5. Build `Candidate` objects with parsed and canonical parameters.
6. Record pre-filter health tiers before applying any transformations.
7. Apply source-per-step filters, then profile-enrichment steps such as country allowlists.
8. Merge results in profile order.
9. Deduplicate using the normalized proxy fingerprint.
10. Sort: profile-level explicit sort wins; otherwise the first member that set a sort wins; otherwise source order remains stable.
11. Apply profile-level finalize rules, including global limits/caps.
12. Encode using the profile's chosen format.

This ordering matters because the source `limit.count` is already applied per source during `apply`, while the profile-level finalizer performs the merged cap.

**Section sources**
- [serve.rs:920-1056](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L920-L1056)

#### Encoded output

| Output format | Server response | Supported schemes in output | Skipping rule |
|---|---|---|---|
| `uri_list` | Plaintext lines containing scheme URLs | All normalized schemes | None; unsupported schemes never occur because normalization supports all decoded protocols. |
| `base64` | Base64 blob that decodes to URI list text | All normalized schemes | Same as URI list. |
| `clash` | `proxies:` YAML fragment compatible with mihomo/Clash | vless, vmess, trojan, ss, hysteria2, socks5, snell, anytls | Unsupported schemes (`naive`, `tuic`, `mieru`) are skipped; count reported via `X-Fumox-Skipped`. |
| `singbox` | `outbounds:` JSON array compatible with sing-box | vless, vmess, trojan, ss, hysteria2, socks5 | Unsupported schemes (`naive`, `tuic`, `mieru`, `snell`, `anytls`) are skipped; count reported via `X-Fumox-Skipped`. |

The skipped count is computed at encode time: structured formats only emit entries their mapper can represent; URI and base64 formats express every normalized scheme.

**Section sources**
- [formats/mod.rs:30-66](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L30-L66)
- [formats/clash.rs:14-66](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs#L14-L66)
- [formats/singbox.rs:13-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs#L13-L60)
- [serve.rs:1385-1444](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1385-L1444)

#### Duplicate names in structured formats

Structured outputs use unique identifiers (`name` in Clash, `tag` in sing-box). If duplicates remain after schema-driven deduplication, later occurrences get suffixed as `(2)`, `(3)`, etc. Name deduplication operates only on kept entries and is bounded to avoid quadratic CPU cost for hostile inputs.

```mermaid
flowchart TD
    Names["Entries with names"] --> Seen{"Name already taken?"}
    Seen -->|No| Keep["Use original name"]
    Seen -->|Yes| Suffix["Find lowest unused (N) suffix"]
    Suffix --> Keep
    Keep --> Emit["Emit mapped value with final name"]
```

**Diagram sources**
- [formats/mod.rs:68-106](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L68-L106)

**Section sources**
- [formats/mod.rs:68-106](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L68-L106)

### Query Parameters

| Parameter | Scope | Effect |
|---|---|---|
| `token` | Profile or source endpoint | Required only when the profile/source row defines an access token. Acceptable either as query or `Authorization: Bearer`. |
| `format` | Subscription endpoints | Explicitly forbidden. Error responses reject `/sub` and `/src` when `?format=` is present. |
| Other common filters | Through pipeline rules and profile configuration | Protocol filters, regex rename, ASN/drop/keep rules, health filters, country filters, sorting, and limits belong to the source or profile pipeline, not these URL query keys. |

Protocol and transport selection should be configured as pipeline filters or profile pipeline settings rather than as direct URL parameters.

**Section sources**
- [serve.rs:500-540](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L540)
- [serve.rs:590-620](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L590-L620)

### Response Headers and Status Semantics

| Header | Presence / Meaning |
|---|---|
| `Content-Type` | `text/yaml; charset=utf-8` for Clash, `application/json` for sing-box, `text/plain; charset=utf-8` for URI lists and base64 blobs. |
| `profile-title` | Cleaned profile name intended as a subscription title for mihomo-compatible clients. |
| `profile-update-interval` | Human-readable update schedule; for profiles, calculated from member source intervals. |
| `X-Fumox-Stale` | Set when previous ingestion problems suggest the served rows could be outdated: network errors, upstream server errors, or storage write errors. |
| `X-Fumox-Warning` | Comma-separated diagnostic flags, e.g., `parse-error`, `all-proxies-quarantined`, `incompatible-entries-skipped`. |
| `X-Fumox-Skipped` | Present when `incompatible-entries-skipped` applies; gives the number of entries the target format cannot express. |

Status codes:
- `200`: Successful pipeline output, even if zero proxies remain.
- `400`: Request misuse (primarily disallowed `?format=`).
- `403`: Missing or invalid access token.
- `404`: Unknown or disabled resource.
- `429`: Rate-limited.
- Upstream non-cachable failure: Propagated from source fetcher outcome for `http_client` cases.

```mermaid
flowchart TD
    Outcome["Pipeline outcome"] --> WarnNone{"Any warning?"}
    WarnNone -->|No| HeadersOk["Write standard headers"]
    WarnNone -->|Yes| AddWarn["Append X-Fumox-Warning"]
    AddWarn --> Skipped{"Unsupported format entries?"}
    Skipped -->|Yes| AddSkipped["Append X-Fumox-Skipped"]
    Skipped -->|No| StaleCheck{"Any stale data?"}
    AddSkipped --> StaleCheck
    HeadersOk --> StaleCheck
    StaleCheck -->|Yes| AddStale["Append X-Fumox-Stale: true"]
    StaleCheck -->|No| Done["Return status and body"]
    AddStale --> Done
```

**Diagram sources**
- [serve.rs:1158-1218](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1158-L1218)

**Section sources**
- [serve.rs:1158-1218](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1158-L1218)
- [serve.rs:1385-1444](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1385-L1444)

### Caching and Stale-While-Revalidate

The cache has two layers relevant to output:

1. **Raw snapshot cache**: Stores fetched upstream responses keyed by source identity.
2. **Processed cache**: Stores the rendered subscription bytes keyed by `/sub` or `/src` identifier.

Only successful `200` responses are placed into the processed cache. Staleness is determined by `fresh_until`; requests can check whether a cached entry is still fresh. When stale, the server answers immediately with the old body while triggering a background re-render guarded by a singleflight claim. If the leader render times out, waiters receive retryable error responses instead of holding connections open indefinitely.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant P as "Process"
    participant R as "Renderer"

    C->>P: "GET /sub/{id}"
    P->>P: "Fetch processed cache"
    alt cached and fresh
        P-->>C: "200 + cached body"
    else cached but stale
        P-->>C: "200 + stale body"
        P->>R: "Spawn background re-render"
        R->>P: "On success: replace cached entry"
        R->>P: "On failure: mark invalidated if required"
    else cache miss
        P->>P: "Claim inline render singleflight"
        P->>R: "Render once, then put into cache if 200"
        P-->>C: "200 + rendered body"
    end
```

**Diagram sources**
- [serve.rs:647-905](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L647-L905)
- [cache.rs:4-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L4-L70)

Important behaviors:
- Background renders are single-flighted per key; concurrent cold requests share one renderer.
- Stale snapshots remain useful and are returned while recovery occurs.
- Invalidations based on source updates remove only processed keys that depend on affected sources.
- A failed inline render publishes its verdict to subsequent waiters so repeated errors do not trigger another full pipeline render per request.

**Section sources**
- [serve.rs:647-905](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L647-L905)
- [cache.rs:212-260](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L212-L260)
- [cache.rs:320-372](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L320-L372)

### Header Handling in Source Data

When source data contains structured blocks such as HTTP transports or proxy-authenticated proxies, Fumox preserves and normalizes those fields. In Clash/YAML flows, parameters like `Host` inside a `headers` block are read using shared helpers that accept both lower and capitalized spellings. Transport options such as WebSocket or gRPC options are parsed once into structured mappings and then passed through safely to output encoders.

These values influence:

- Whether a Clash/Mihomo client can connect to the origin.
- Whether sing-box needs custom `transport` objects.
- How a proxy behaves through intermediaries.
- How fingerprints collapse identical configurations that differ only cosmetically.

**Section sources**
- [params.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/params.rs#L1-L40)
- [params.rs:92-162](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/params.rs#L92-L162)
- [formats/clash.rs:40-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs#L40-L110)
- [formats/singbox.rs:60-130](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs#L60-L130)

### Configuration Points for Filters and Protocol Selection

Configuration affects output through several layers:

| Layer | What to configure | Effect on output |
|---|---|---|
| Source fetch settings | Fetch URL, scheduled refresh TTL, decoding behavior, TLS/SSRF policies | Controls which proxies enter the database and how often the snapshot is refreshed. |
| Source pipeline | Protocol filter, regex rename, geo, health, drop rules, per-source limits | Shapes one source’s contribution before merging. |
| Profile pipeline | Merged under source pipeline; can override behavior and set post-merge finalizer | Controls cross-source sorting, dedup, limits, and final output shaping. |
| Profile output format | `uri_list`, `base64`, `clash`, `sing_box` | Determines serialization language and which formats can express supported schemes. |
| Country filter | Comma-separated country codes | Keeps only matching geo facts; hidden until confirmed. |
| `include_unknown_country` | Boolean flag | Allows proxies without a determined country when country filtering is active. |

Relevant repository references:

- Profile rows persist `output_format`, `pipeline`, `countries`, and `include_unknown_country`.
- Composition queries link profiles, sources, positions, and proxy statistics for the admin interface.
- The default output format is URI list.

**Section sources**
- [profiles.rs:7-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L7-L50)
- [profiles.rs:76-146](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L76-L146)
- [profiles.rs:400-414](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L400-L414)
- [models.rs:736-759](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L736-L759)

### Practical Client Integration Examples

The following examples describe the operations a client should perform. They focus on operational flow rather than reproducing repository source code.

#### Configure a proxy client using a profile

1. Choose a profile that selects the desired protocols and outputs.
2. Set the client subscription URL to `https://your-fumox.example.com/sub/{profile-id}`.
3. If the profile requires a token, append `?token=<access-token>` or send `Authorization: Bearer <access-token>`.
4. Allow the client to interpret profile headers:
   - `profile-title` should populate the subscription label.
   - `profile-update-interval` helps explain refresh cadence.
5. Watch for warnings:
   - `parse-error` means one or more sources produced data the server could parse but flagged.
   - `all-proxies-quarantined` means proxies exist, but every candidate is hidden by health or retention rules.
   - `incompatible-entries-skipped` means some normalized proxies were dropped because the selected format lacks corresponding node definitions.
   - `X-Fumox-Stale` suggests the server’s last ingestion was unhealthy.

#### Use a source-specific endpoint

Use `/src/{source-id}` when you want a lightweight, always-URI-list snapshot of one source. Clients expecting plain proxy links prefer this endpoint because it never depends on profile output format choices.

#### Diagnose a malformed subscription

- If your client reports an unknown format, confirm the profile’s `output_format`, not the absence of `?format=`.
- If the response is 403, check whether the profile or source requires an access token and whether your client sends it correctly.
- If the response is 404, verify the profile/source exists and is enabled.
- If your client receives zero nodes:
  - Inspect `X-Fumox-Warning` for `all-proxies-quarantined`.
  - Confirm health probing is running and T1/T2 checks are able to reach the targets.
  - Check protocol filters and keep/drop rules.
  - For `clash` or `sing_box`, inspect `X-Fumox-Skipped` to determine whether the schema mismatch caused empty-looking output.
- If upstream data is missing, check whether `X-Fumox-Stale: true` appears. That indicates recent ingestion problems or an older stored snapshot.

[No sources needed since this section aggregates behavior documented above without quoting specific implementations]

## Dependency Analysis

The output path depends on several internal modules:

```mermaid
graph LR
    Serve["serve.rs"] --> Models["models.rs"]
    Serve --> RepoProfiles["repo/profiles.rs"]
    Serve --> RepoProxies["repo/proxies.rs"]
    Serve --> Params["params.rs"]
    Serve --> FormatsMod["formats/mod.rs"]
    FormatsMod --> FormatsClash["formats/clash.rs"]
    FormatsMod --> FormatsSingbox["formats/singbox.rs"]
    Serve --> PipelineMod["pipeline.rs"]
    Serve --> Cache["cache.rs"]
    Models --> Geo["geo.rs"]
```

Key observations:

- Formatters depend on shared `params.rs` so fingerprint and emitted field values agree.
- Encoders depend on `models.ProxyEntry` and `models.Scheme`.
- Routing and response building in `serve.rs` depend on repository accessors for profiles, sources, and proxies.
- Cache invalidation is source-scoped: only processed keys referencing an affected source are dropped.
- Profile composition and listing use the same repository accessor that renders live subscriptions, keeping admin previews consistent with served output.

**Diagram sources**
- [serve.rs:500-634](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L634)
- [formats/mod.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L40)

**Section sources**
- [serve.rs:920-1056](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L920-L1056)
- [cache.rs:336-372](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L336-L372)

## Performance Considerations

- **Cache hit path**: Hot requests return cached bodies without recomputing the pipeline or scanning the full source list.
- **Stale-while-revalidate**: Stale snapshots continue serving under load while a background renderer prepares fresher output.
- **Inline singleflight**: Cold keys run one renderer; concurrent waiters receive a single result or published failure verdict.
- **Leader timeout**: Long-running renders are capped; slow leaders cause retryable responses rather than connection starvation.
- **Processed-cache capacity**: Entries are measured by byte weight; only `200` responses are stored.
- **Freshness bound**: Processed render freshness is capped so rapidly changing membership does not hold stale-but-infinite TTL entries forever.
- **Rate limiting**: Public endpoints are rate-limited; `/healthz` bypasses the consumer-facing response budget so orchestrators do not restart healthy servers due to high subscription traffic.
- **Encoding cost**: Structured encoders skip unsupported schemes once and report skipped counts rather than failing hard.
- **Name deduplication complexity**: Generic deduplication avoids quadratic CPU usage by maintaining taken-name sets and counters instead of restarting index searches for every collision.

Practical guidance under load:

1. Prefer a small number of well-sized profiles over thousands of tiny ones.
2. Place long-lived, expensive pipelines behind a reverse proxy with appropriate cache-control when possible.
3. Do not poll `/healthz` excessively; it is intentionally designed to survive subscription cache saturation.
4. Avoid treating `X-Fumox-Stale: true` as a hard failure: it indicates a potentially older snapshot, not necessarily zero output.
5. If many clients subscribe to the same profile, reuse the same profile URL; cache invalidations are targeted at source changes.

**Section sources**
- [serve.rs:30-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L30-L35)
- [serve.rs:647-905](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L647-L905)
- [cache.rs:48-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/cache.rs#L48-L70)
- [formats/mod.rs:68-106](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L68-L106)

## Troubleshooting Guide

| Symptom | Likely Cause | What to inspect |
|---|---|---|
| `400 Bad Request` containing format prohibition | A client passed `?format=` to `/sub` or `/src`. | Remove the parameter; choose a profile that outputs the desired format. |
| `403 Forbidden` | Profile or source requires an access token. | Supply `?token=` or `Authorization: Bearer`. |
| `404 Not Found` | Profile or source is unknown or disabled. | Verify the profile/source exists, is enabled, and was not renamed/removed. |
| Zero or fewer proxies than expected | Pipeline filters, health status, country allowlist, or unsupported scheme for the output format. | Check `X-Fumox-Warning` and `X-Fumox-Skipped`. Review pipeline filters and the target format’s supported schemes. |
| `X-Fumox-Stale: true` | Previous feed ingestion encountered recoverable problems. | Inspect the source’s recent fetch logs and source connectivity. |
| `parse-error` warning | An ingested payload had structural issues. | Inspect the upstream source line or structured feed. |
| All proxies quarantined | Health filters removed candidates due to probe behavior. | Review T1/T2 health status, quarantine thresholds, and `include_unknown_country`. |
| Client cannot consume Clash or sing-box output | The profile’s `output_format` does not match the client. | Change the profile or choose another profile with the matching format. |
| Base64 subscription looks corrupted | The base64 field is expected to decode to a URI list; downstream misconfiguration can misinterpret the body. | Confirm the client treats the endpoint as a base64 subscription format rather than plaintext. |

Common root causes related to output selection:

- Using `/sub` when you need `/src`, or vice versa.
- Expecting `?format=` to switch outputs.
- Configuring protocols as URL parameters rather than pipeline filters.
- Setting a country filter without enabling `include_unknown_country`.
- Selecting a structured format that cannot represent a scheme you rely on.

**Section sources**
- [serve.rs:500-620](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L620)
- [serve.rs:1158-1284](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1158-L1284)
- [formats/mod.rs:30-66](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L30-L66)

## Conclusion
Fumox separates ingestion from presentation: sources and profiles define what proxies are included, while profiles define how they are presented. Public endpoints enforce predictable security and observability: `?format=` is forbidden, optional access tokens protect private profiles and sources, and `X-Fumox-*` headers communicate staleness and diagnostics without hiding valid empty outputs.

For reliable client integration:

- Assign one profile per client use case.
- Use `/sub/{id}` for multi-source, profile-controlled output.
- Use `/src/{id}` when you need a single-source URI list.
- Match profile `output_format` to your client.
- Monitor warning headers and staleness indicators rather than assuming silence means no work is happening.
- Configure protocol selection, filtering, and sorting through the pipeline and profile configuration rather than URL query parameters.

[No sources needed since this section summarizes previously analyzed behavior]