# Subscription and Export Endpoints

<cite>
**Referenced Files in This Document**   
- [serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [alive_export.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs)
- [config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Endpoint Reference](#detailed-endpoint-reference)
6. [Rate Limiting and Trust Configuration](#rate-limiting-and-trust-configuration)
7. [Caching and Staleness Semantics](#caching-and-staleness-semantics)
8. [Performance Characteristics](#performance-characteristics)
9. [Client Integration Notes](#client-integration-notes)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Conclusion](#conclusion)

## Introduction

Fumox exposes a small public HTTP surface for subscription rendering, feed access, stable health-checked proxy exports, and liveness probing. The relevant routes live on the `server.bind` TCP socket:

| Route | Purpose |
|---|---|
| `GET /sub/{id}` | Render a per-profile subscription whose format is fixed by the profile |
| `GET /src/{id}` | Render source-specific feeds |
| `GET /export/alive/{token}` | Stable capability-gated export of all alive proxies |
| `GET /export/ready/{token}` | Stable capability-gated export of all ready (verified T2 tunnel) proxies |
| `GET /healthz` | Process-level liveness probe |

There are no OpenAPI definitions or content negotiation across these endpoints. Successful requests return **200 OK** with the chosen or default content type. Authentication failures return **403 Forbidden**, missing secrets, slugs, capabilities, hosts, or profiles return **404 Not Found**, unsupported query parameters return **400 Bad Request**, malformed requests and protocol errors return **422 Unprocessable Entity**, server faults return **5xx**, and exhausted rate limits return **429 Too Many Requests**.

These endpoints are deliberately distinct from administrator-only paths. Profile and source subscriptions are publicly routable over HTTPS; the admin panel runs on its own loopback listener when configured.

**Section sources**
- [main.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L45)
- [serve.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L60)

## Project Structure

The public routes are wired together during application startup:

```mermaid
flowchart TD
    CLI["CLI arguments<br/>and config file"] --> Bootstrap["bootstrap::load_or_print()"]
    Bootstrap --> Startup["Application startup"]
    Startup --> DB["Connect pool + run migrations"]
    Startup --> TokenCache["Alive-export token cache<br/>(process memory)"]
    Startup --> Scheduler["Fetcher scheduler task"]
    Startup --> AppState["AppState:<br/>DB, caches, geo,<br/>rate limits,<br/>trusted CIDRs,<br/>allowed hosts,<br/>export state"]
    AppState --> PublicRouter["Public router"]
    PublicRouter --> SubRoute["/sub/{id}"]
    PublicRouter --> SrcRoute["/src/{id}"]
    PublicRouter --> AliveExport["/export/alive/{token}"]
    PublicRouter --> ReadyExport["/export/ready/{token}"]
    PublicRouter --> HealthZ["/healthz"]
```

**Diagram sources**
- [main.rs:75-165](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L75-L165)
- [serve.rs:85-195](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L85-L195)

The server constructs one shared `AppState` that holds:

- The database pool.
- In-process rendered-response caches.
- The geolocation resolver.
- Per-IP rate limiters.
- Trusted reverse-proxy CIDRs and header policy.
- A host allowlist for `/export/alive` and `/export/ready`.
- The export row ceiling and capability-token cache.

The public API is not a single handler function; it is an Axum `Router` layered through the rate-limit middleware and then extended with `/healthz` *after* that layer so exhaustion cannot confuse an orchestrator into restarting a healthy process.

**Section sources**
- [serve.rs:60-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L60-L200)
- [main.rs:120-195](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L120-L195)

## Core Components

### Response caching layer

Both `/sub` and `/src` use a cached serving helper that supports stale-while-revalidate behavior for profile/source render results. A fresh entry is served immediately. A stale entry may be served while a background re-render refreshes it. A miss performs a single-flushed inline render scoped to the sources those renders read. Only responses with status code **200** are persisted in the processed response cache.

The export endpoints do not use this generic path. They have their own processed cache key, a short fixed TTL matching the maximum render-freshness cap (`RENDER_FRESHNESS_CAP_SECS`), and a single-flight leader plus timeout for download bursts. Exports never serve stale bodies; if a cached value is expired, the handler waits briefly for the leader, then independently renders the tier itself.

### Capability token for export links

The capability token used by both `/export/alive` and `/export/ready` is generated once on first startup and stored under the `alive_export_token` meta key. It is also held in process memory so a rotation takes effect everywhere instantly. A request against either link uses constant-time comparison to mitigate timing attacks. If the token lookup fails, the response is **500**; otherwise, wrong tokens return **404**.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Server as "Export handler"
    participant Token as "TokenCache"
    participant DB as "Database"

    Client->>Server: GET /export/alive/{secret}
    Server->>Token: current(pool)
    Token->>DB: SELECT meta where key = 'alive_export_token'
    DB-->>Token: token or creates new one
    Token-->>Server: expected token
    Server->>Server: constant-time compare(expected, secret)
    alt tokens match
        Server->>Server: host gate, cache render, serialize tier
        Server-->>Client: 200 text/plain url_list
    else tokens differ
        Server-->>Client: 404 link not found
    end
```

**Diagram sources**
- [alive_export.rs:133-186](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L133-L186)
- [alive_export.rs:330-376](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L330-L376)

**Section sources**
- [serve.rs:1000-1070](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1000-L1070)
- [alive_export.rs:130-205](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L130-L205)
- [alive_export.rs:320-386](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L320-L386)

## Architecture Overview

```mermaid
graph TB
    Client["Browser / external subscriber / automation"] --> PublicListener["Public listener<br/>server.bind"]
    PublicListener --> RateLayer["Per-IP rate limiter"]
    RateLayer --> Router["Public router"]
    Router --> SubHandler["/sub/{id}<br/>profile resolver + pipeline renderer"]
    Router --> SrcHandler["/src/{id}<br/>source renderer"]
    Router --> AliveHandler["/export/alive/{token}"]
    Router --> ReadyHandler["/export/ready/{token}"]
    AliveHandler --> TierCache["Processed export cache<br/>(fixed TTL)"]
    ReadyHandler --> TierCache
    SubHandler --> ResponseCache["Shared processed response cache"]
    SrcHandler --> ResponseCache
    TierCache --> Database["SQLite"]
    ResponseCache --> Database
    AliveHandler --> Database
    ReadyHandler --> Database
```

**Diagram sources**
- [serve.rs:145-195](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L145-L195)
- [alive_export.rs:190-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L190-L210)

The architecture separates concerns between:

- **Routing:** URL pattern matching and extraction.
- **Security:** rate limiting, trusted-proxy resolution, optional host gating for export endpoints, token verification, and optional per-profile/per-source access tokens.
- **Rendering:** profile merge + pipeline execution for `/sub`, pipeline-only rendering for `/src`, and tiered database queries for exports.
- **Caching:** per-source/stale-while-revalidate caches for subscriptions and fixed-window caches for exports.
- **Persistence:** SQLite-backed profiles, sources, and proxies.

**Section sources**
- [serve.rs:60-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L60-L200)
- [alive_export.rs:15-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L15-L45)

## Detailed Endpoint Reference

### `GET /sub/{id}`

| Property | Definition |
|---|---|
| **Method** | `GET` |
| **Path parameter** | `id`: profile token or slug, URL-encoded if needed |
| **Query parameters** | None accepted except the optional authentication parameter `token`; `?format=` is forbidden |
| **Optional query parameter** | `token`: required only when the profile has a non-NULL access token |
| **Alternative authorization header** | `Authorization: Bearer <value>` |
| **Success status** | `200 OK` |
| **Response body format** | Determined by the profile's `output_format`: plain URI list, Base64, Clash, or Sing Box |
| **Content-Type** | Depends on the output format: `text/plain; charset=utf-8` for URI list or Base64; `text/yaml; charset=utf-8` for Clash; `application/json; charset=utf-8` for Sing Box |
| **Caching** | Processed 200 responses are cached with freshness derived from source TTLs, capped at `RENDER_FRESHNESS_CAP_SECS`; stale-while-revalidate applies |
| **Expected headers on success** | Optional: `profile-title`, `profile-update-interval`, `X-Fumox-Stale`, `X-Fumox-Warning`, `X-Fumox-Skipped` |

#### Routing and security checks

1. Reject `?format=` with **400**.
2. Resolve the profile by token or slug; enable flag must be true.
3. If the profile carries an access token, accept either:
   - Query parameter `token`, or
   - `Authorization: Bearer <value>`.
4. Compare constants; failure sets an auth-failure extension that counts toward `[server].auth_fail_rate_limit` and returns **403**.
5. Look up profile member sources and render through the shared cached pipeline.

```mermaid
flowchart TD
    Start(["GET /sub/{id}"]) --> CheckFormat{"?format= present?"}
    CheckFormat -->|Yes| BadRequest["400 Bad Request"]
    CheckFormat -->|No| LookupProfile["Lookup profile by id"]
    LookupProfile --> Found{"Profile exists<br/>and enabled?"}
    Found -->|No| NotFound["404 Not Found"]
    Found -->|Yes| AuthCheck{"Profile has access_token?"}
    AuthCheck -->|No| Render["Resolve member sources<br/>and render"]
    AuthCheck -->|Yes| ParseAuth{"Parse ?token=<br/>or Authorization header"}
    ParseAuth --> TokenValid{"Constant-time match?"}
    TokenValid -->|No| Forbidden["403 Forbidden"]
    TokenValid -->|Yes| Render
    Render --> Cache["Stale-while-revalidate cache"]
    Cache --> Success["200 OK<br/>profile format"]
```

**Diagram sources**
- [serve.rs:500-565](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L565)

#### Body format and metadata fields

For URI-list-based outputs, Fumox adds a standard comment header block containing:

- `profile-title`: sanitized display name.
- `profile-update-interval`: update interval rounded to whole hours.
- `nodes count`: number of nodes included.
- `generated by`: package version and timestamp.

For Clash and Sing Box outputs, skipped entries may be noted inside the document in addition to the `X-Fumox-Skipped` response header.

#### Status codes

| Code | Meaning |
|---|---|
| `200` | Normal success; content type matches the profile |
| `400` | Unsupported `?format=` parameter |
| `403` | Access token is missing or invalid |
| `404` | Profile token/slug not found, disabled, or missing |
| `429` | Rate limit exhausted |
| `500` | Database lookup failure |

#### Example cURL invocation

```bash
curl --fail-with-body \
  --proto '=https' \
  --tlsv1.3 \
  --cert-type PEM \
  --cacert ca.pem \
  "https://subscription.example.com/sub/<profile-id>"
```

With an access token:

```bash
curl --fail-with-body \
  --proto '=https' \
  --tlsv1.3 \
  "https://subscription.example.com/sub/<profile-id>?token=<access-token>"
```

Or using bearer authorization:

```bash
curl --fail-with-body \
  --proto '=https' \
  --tlsv1.3 \
  -H "Authorization: Bearer <access-token>" \
  "https://subscription.example.com/sub/<profile-id>"
```

**Section sources**
- [serve.rs:500-565](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L565)
- [serve.rs:1132-1210](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1132-L1210)
- [serve.rs:1385-1475](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1385-L1475)

---

### `GET /src/{id}`

| Property | Definition |
|---|---|
| **Method** | `GET` |
| **Path parameter** | `id`: source token or slug |
| **Query parameters** | None accepted; `?format=` is forbidden |
| **Optional authorization** | Per-source access token via `?token=` or `Authorization: Bearer` |
| **Success status** | `200 OK` |
| **Body format** | Always plain URI list |
| **Content-Type** | `text/plain; charset=utf-8` |
| **Caching** | Stale-while-revalidate against the source's `cache_ttl_seconds`; minimum one hour, maximum `RENDER_FRESHNESS_CAP_SECS` |

`/src` renders exactly one source using only its own pipeline and URI-list encoder. It does not merge other sources and does not inherit profile configuration.

Health filtering is stricter than `/sub`: only proxies with status `alive` or `ready` are emitted. Unknown, quarantined, and removed rows are excluded even if the pipeline would otherwise include them.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Handler as "/src/{id}"
    participant Pipeline as "CompiledPipeline"
    participant DB as "Proxies table"

    Client->>Handler: GET /src/<source-id>[?token]
    Handler->>Handler: reject ?format=
    Handler->>DB: resolve source
    alt Source requires access token
        Handler->>Handler: verify token
    end
    Handler->>Pipeline: compile cached pipeline
    Handler->>DB: list_with_source(source_id)
    DB-->>Handler: proxy rows
    Handler->>Handler: filter alive/ready
    Handler->>Pipeline: apply source pipeline
    Handler-->>Client: 200 URI list
```

**Diagram sources**
- [serve.rs:567-630](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L567-L630)
- [serve.rs:1230-1315](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1230-L1315)

#### Status codes

| Code | Meaning |
|---|---|
| `200` | Normal success |
| `400` | Unsupported `?format=` |
| `403` | Source access token missing or invalid |
| `404` | Source not found or disabled |
| `429` | Rate limit exhausted |
| `500` | Internal error |

#### Example cURL invocation

```bash
curl --fail-with-body \
  --proto '=https' \
  --tlsv1.3 \
  "https://subscription.example.com/src/<source-id>"
```

With a source token:

```bash
curl --fail-with-body \
  --proto '=https' \
  --tlsv1.3 \
  "https://subscription.example.com/src/<source-id>?token=<source-access-token>"
```

**Section sources**
- [serve.rs:567-630](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L567-L630)
- [serve.rs:1230-1315](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1230-L1315)

---

### `GET /export/alive/{token}`

| Property | Definition |
|---|---|
| **Method** | `GET` |
| **Path parameter** | `token`: capability token shared by both export endpoints |
| **Query parameters** | `?download=1` triggers a downloadable attachment filename |
| **Supported response formats** | Plain URI list |
| **Success status** | `200 OK` |
| **Content-Type** | `text/plain; charset=utf-8` |
| **Behavior when truncated** | Returns a truncated prefix line, `X-Fumox-Export-Truncated: true`, and `X-Fumox-Export-Total` with the full tier size |

This endpoint serves every currently alive proxy linked to a source. It is a static proxy snapshot, not a real upstream source: it is not scheduled by the fetcher, editable in the admin interface, or selectable into profiles.

Important security properties:

- Both host gating and capability-token checking occur before any database read against the tier.
- A rejected host and a wrong token produce byte-for-byte identical responses, preventing enumeration.
- When an allowlist is configured, an absent or mismatched `Host` header is treated as rejected.
- The capability token is compared in constant time.

#### Headers

| Header | Presence | Meaning |
|---|---:|---|
| `X-Fumox-Export-Total` | Always | Total proxy count for the selected tier |
| `X-Fumox-Export-Truncated` | When capped | `true` when `[server].export_max_rows` cut off rows |
| Cache freshness | Implicit | Fixed `EXPORT_TTL_SECS` window; never served stale |

#### Behavior

1. Validate host against `server.allowed_hosts` (if configured).
2. Validate capability token.
3. Load the cached rendering if fresh; otherwise single-flight one leader.
4. Select `list_alive(pool, limit)` where `limit = max(server.export_max_rows, 1)`.
5. Serialize rows into a URI-list file including the comment header block.
6. Count total alive proxies and write `X-Fumox-Export-Total`.
7. Mark truncated when the capped count is less than the total.

```mermaid
flowchart TD
    Start(["GET /export/alive/{token}"]) --> HostGate{"Host allowed?"}
    HostGate -->|No| NotFoundA["404 link not found"]
    HostGate -->|Yes| TokenGate{"Capability token valid?"}
    TokenGate -->|No| NotFoundB["404 link not found<br/>byte-identical to host rejection"]
    TokenGate -->|Yes| Cache{"Cached render fresh?"}
    Cache -->|Yes| ServeCache["Serve cached body"]
    Cache -->|No| Leader{"Single-flight leader?"}
    Leader -->|Yes| QueryDB["SELECT alive proxies<br/>LIMIT export_max_rows"]
    Leader -->|No| RenderSelf["Render independently after deadline"]
    QueryDB --> CountTier["Count full tier"]
    RenderSelf --> CountTier
    CountTier --> Truncate{"Truncated?"}
    Truncate -->|Yes| AddHeaders["Add X-Fumox-Export-* headers"]
    Truncate -->|No| NoHeaders["No truncation headers"]
    AddHeaders --> Success["200 OK"]
    NoHeaders --> Success
```

**Diagram sources**
- [alive_export.rs:190-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L190-L210)
- [alive_export.rs:320-386](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L320-L386)
- [alive_export.rs:436-550](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L436-L550)

#### Example cURL invocation

List head only:

```bash
curl -I --fail-with-body \
  --proto '=https' \
  --tlsv1.3 \
  "https://subscription.example.com/export/alive/<capability-token>"
```

Download as attachment:

```bash
curl --fail-with-body --location --output proxies-alive.txt \
  --proto '=https' \
  --tlsv1.3 \
  "https://subscription.example.com/export/alive/<capability-token>?download=1"
```

**Section sources**
- [alive_export.rs:15-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L15-L45)
- [alive_export.rs:190-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L190-L210)
- [alive_export.rs:320-386](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L320-L386)
- [alive_export.rs:436-550](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L436-L550)

---

### `GET /export/ready/{token}`

| Property | Definition |
|---|---|
| **Method** | `GET` |
| **Path parameter** | `token`: same capability token as `/export/alive` |
| **Query parameters** | `?download=1` |
| **Success status** | `200 OK` |
| **Body format** | Plain URI list of verified ready proxies |
| **Content-Type** | `text/plain; charset=utf-8` |

`/export/ready/{token}` is the verified twin of the alive export. It contains only proxies whose latest T2 tunnel check succeeded. The two tiers are disjoint: a proxy is considered alive for `/export/alive` when it is alive but does not yet have a fresh successful T2 result.

All export security and performance behaviors apply identically:

- Shared capability token.
- Constant-time token comparison.
- Identical 404 responses for bad host or bad token.
- Fixed TTL cache without staleness.
- SQL-limited rows bounded by `[server].export_max_rows`.
- Export-total and truncation headers.
- Optional host gating.

#### Expected headers

| Header | Meaning |
|---|---|
| `X-Fumox-Export-Total` | Count of ready proxies |
| `X-Fumox-Export-Truncated` | `true` if `[server].export_max_rows` limited results |

#### Example cURL invocation

```bash
curl --fail-with-body \
  --proto '=https' \
  --tlsv1.3 \
  "https://subscription.example.com/export/ready/<capability-token>"
```

Automated health-checked proxy list:

```bash
curl --fail-with-body \
  --proto '=https' \
  --tlsv1.3 \
  -H "Host: vpn.example.com" \
  "https://subscription.example.com/export/ready/<capability-token>"
```

When hosted behind a reverse proxy without a strict `Host` allowlist, omit `Host` unless required by your deployment. When `server.allowed_hosts` is configured, the hostname sent by the client or forwarder must be included and permitted.

**Section sources**
- [alive_export.rs:15-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L15-L45)
- [alive_export.rs:320-386](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L320-L386)
- [alive_export.rs:436-550](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L436-L550)

---

### `GET /healthz`

| Property | Definition |
|---|---|
| **Method** | `GET` |
| **Path** | `/healthz` |
| **Authorization** | None |
| **Success status** | `200 OK` |
| **Failure status** | `503 Service Unavailable` |
| **Response body** | Plaintext starting with `ok`, followed by a line describing geo state |
| **Rate limiting** | Deliberately outside the public rate limiter |
| **Intended use** | Orchestrator or container health check |

The handler reserves its own dedicated database pool connection, acquiring it with a short timeout. A busy pool returns **503** rather than hanging, because a saturated pool is part of the process load and should not cause an orchestrator to repeatedly restart a healthy instance. Geo availability is informational; its absence does not make the endpoint fail.

```mermaid
flowchart TD
    Start(["GET /healthz"]) --> Acquire["Acquire dedicated pool connection<br/>with timeout"]
    Acquire --> Healthy{"Query succeeds within timeout?"}
    Healthy -->|Yes| Success["200 ok + geo state"]
    Healthy -->|No| Degraded["503 + geo state"]
```

**Diagram sources**
- [serve.rs:188-242](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L188-L242)

#### Example cURL invocation

```bash
curl --fail-with-body \
  --proto '=https' \
  --tlsv1.3 \
  "https://subscription.example.com/healthz"
```

#### Operational notes

- An orchestrator should treat **200** as healthy and **503** as degraded.
- A **429** response to `/healthz` is impossible because the liveness route is added after the public rate limiter.
- The response body is intentionally human-readable so an operator can distinguish “no database,” “degraded,” and “geo unavailable” without parsing logs.

**Section sources**
- [serve.rs:188-242](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L188-L242)
- [serve.rs:225-242](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L225-L242)

## Rate Limiting and Trust Configuration

All public requests pass through the `public_rate_limit` middleware before reaching handlers, except `/healthz`. The rate limiter derives its per-IP key according to `[server].trust_proxy_ips` and `[server].trust_proxy_header`.

### Two rate-limit windows

| Scope | Configuration | Default semantics |
|---|---|---|
| All public requests | `[server].rate_limit` | Generous fixed-window ceiling against scraping and broad floods |
| Failed access-token checks | `[server].auth_fail_rate_limit` | Strict window tuned for failed token checks such as repeated 403s |

Both are implemented as independent `RateLimiter` instances with a one-minute sliding window. The general window protects each request, while the auth-failure window protects profiles and sources carrying access tokens.

```mermaid
flowchart TD
    Request["Incoming public request"] --> ExtractKey["Extract client IP"]
    ExtractKey --> TrustedProxy{"From trusted CIDR?"}
    TrustedProxy -->|Yes| ResolveHeader["Read X-Forwarded-For / Forwarded<br/>if explicitly authorized"]
    TrustedProxy -->|No| PeerAddress["Use peer address"]
    ResolveHeader --> Match{"XFF and Forwarded agree?"}
    Match -->|Yes| UseResolved["Use resolved client key"]
    Match -->|No| RejectTrust["Reject forwarded header claim"]
    RejectTrust --> PeerAddress
    UseResolved --> CheckGeneral["Allow against [server].rate_limit"]
    PeerAddress --> CheckGeneral
    CheckGeneral --> Allow{"Allowed?"}
    Allow -->|Yes| Next["Middleware next"]
    Allow -->|No| Throttle["429 Too Many Requests"]
    Next --> Handler["Subscription or export handler"]
    Handler --> FailCheck{"Access token rejected?"}
    FailCheck -->|Yes| AuthFail["Allow against [server].auth_fail_rate_limit"]
    FailCheck -->|No| Response["Normal response"]
```

**Diagram sources**
- [serve.rs:125-142](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L125-L142)
- [config.rs:777-811](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L777-L811)
- [config.rs:826-838](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L826-L838)

### Trusted proxy headers

Operators configure which reverse proxies are trusted to expose real client addresses:

- `[server].trust_proxy_ips`: List of trusted CIDRs. Without this setting, forwarded headers are ignored and every client IP is used directly.
- `[server].trust_proxy_header`: One of `none`, `xff`, `forwarded`, or `both`.
- When `both`, the `X-Forwarded-For` and `Forwarded: for=` values must identify the same address; otherwise the trust claim is rejected.
- Honoring forwarded headers is necessary when Fumox sits behind a load balancer, CDN, ingress controller, or TLS termination proxy.
- Never set `trust_proxy_ips` to allow untrusted networks; forwarded-client spoofing affects the rate-limit identity.

### Host gating

Export endpoints support an additional defense-in-depth gate:

- `[server].allowed_hosts` is an optional allowlist.
- Empty means accept any `Host` header.
- When configured, a mismatched or absent `Host` returns **404** with the exact same response as a wrong capability token.
- Entries match by normalized host only; ports in the configuration are ignored and logged as warnings.
- Malformed `Host` values are canonicalized by the gate; raw untrusted values are never echoed into logs.

This feature is most useful when exporting lists behind an edge service and the operator wants to restrict access to one trusted domain.

**Section sources**
- [serve.rs:125-142](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L125-L142)
- [config.rs:768-811](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L768-L811)
- [config.rs:826-845](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L826-L845)
- [alive_export.rs:215-315](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L215-L315)

## Caching and Staleness Semantics

### `/sub` and `/src` cache behavior

| Situation | Cache response | Headers |
|---|---|---|
| Fresh entry | Immediate hit | None by default |
| Recoverable source error | Stale entry served | `X-Fumox-Stale: true` |
| Network or HTTP server error | Stale entry served | `X-Fumox-Stale: true` |
| Storage error | Stale entry served | `X-Fumox-Stale: true` |
| Parse error | Stale snapshot or empty output | `X-Fumox-Warning: parse-error` |
| All loaded proxies quarantined or removed | Valid empty output | `X-Fumox-Warning: all-proxies-quarantined` |
| Format cannot express entries | Output reduced | `X-Fumox-Warning: incompatible-entries-skipped`, `X-Fumox-Skipped: <count>` |
| Upstream client error | Upstream status returned | Not cached |

Stale-while-revalidate means subscribers see immediate responses during background refreshes instead of a cold-render delay.

#### Staleness and warning header rules

| Header | When present | Meaning |
|---|---|---|
| `X-Fumox-Stale` | Yes | Data comes from a previous successful fetch due to network, server, or storage errors |
| `X-Fumox-Warning` | Yes | One or more comma-separated condition names |
| `X-Fumox-Skipped` | Yes | Number of proxy rows the requested output format cannot represent |

Warnings may combine; for example, a render can be both stale and warn about parse errors.

```mermaid
flowchart TD
    Fetch["Fetch source"] --> Class{"Error class"}
    Class -->|Network | Stale["Serve DB snapshot<br/>X-Fumox-Stale=true"]
    Class -->|HttpServer | Stale
    Class -->|Storage | Stale
    Class -->|HttpClient| ReturnStatus["Return upstream status<br/>Do not cache"]
    Class -->|ParseError| WarningOnly["Serve stale or empty<br/>X-Fumox-Warning=parse-error"]
    Class -->|None| Filter["Apply pipeline"]
    Filter --> AnyHidden{"All proxies hidden?"}
    AnyHidden -->|Yes| Quarantined["Empty output<br/>X-Fumox-Warning=all-proxies-quarantined"]
    AnyHidden -->|No| Encode["Encode to profile format"]
    Encode --> Skipped{"Unsupported entries?"}
    Skipped -->|Yes| SkippedInfo["Output + Warning=...skipped<br/>+ X-Fumox-Skipped: n"]
    Skipped -->|No| Success["200 OK normal response"]
```

**Diagram sources**
- [serve.rs:8-18](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L8-L18)
- [serve.rs:1170-1265](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1170-L1265)

### Export cache behavior

Exports use a different model:

- Cache key is fixed per tier: `export:alive` and `export:ready`.
- TTL is fixed at `EXPORT_TTL_SECS`, matching `RENDER_FRESHNESS_CAP_SECS`.
- Stale exports are **never served**.
- A cold or expired render is single-flighted for one round; waiters timeout after `EXPORT_RENDER_DEADLINE` and render independently if the leader stalls.
- The row ceiling `[server].export_max_rows` is applied in SQL, not in post-processing.
- Truncation is reported through explicit headers and an inline `# truncated:` comment.

This distinction matters operationally: subscription endpoints can serve slightly older data under load, while export downloads are snapshots that prefer correctness and bounded work over absolute freshness.

**Section sources**
- [serve.rs:1000-1135](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1000-L1135)
- [alive_export.rs:15-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L15-L45)
- [alive_export.rs:436-550](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L436-L550)

## Performance Characteristics

### Subscription endpoints

- First hit: profile or source resolution, member-source lookup, pipeline compilation (cached), and render.
- Hot hit: cache lookup returning the already serialized `Rendered` object.
- Cold-to-warm transitions are guarded by a shared in-process cache keyed by profile or source.
- For `/sub`, members are merged in profile order; each source's compiled pipeline is applied individually before deduplication and finalization.
- Country filtering runs before the pipeline’s own sort and limit logic so quarantine verdicts remain correct even when geographic filters remove rows.
- Corrupt proxy rows are skipped and summarized rather than failing the entire render.

### Export endpoints

- A successful request reads a cached response within `EXPORT_TTL_SECS`.
- On cache miss, one leader writes the response; others coalesce behind it until a five-second deadline.
- The backing queries are bounded by `[server].export_max_rows`; an oversized pool cannot produce an unbounded request.
- The tier total is counted separately so clients can detect truncation even when they cannot inspect the full body.
- Repeated host or token rejections cost minimal work and avoid echoing attacker-controlled values.

### Operational recommendations

- Prefer HTTPS termination at a trusted edge proxy.
- Enable `[server].trust_proxy_ips` only behind a controlled proxy topology.
- When exposing `/export/alive` and `/export/ready` directly, set `[server].allowed_hosts`.
- Monitor `X-Fumox-Stale` on subscription consumers; alerts should focus on sustained staleness or recurring parse errors rather than occasional network failures.
- Treat truncated exports as operational signals to raise `[server].export_max_rows`; do not retry endlessly because the tier itself may genuinely be large.
- Retries against `/sub` should honor `Retry-After` when provided by infrastructure and should respect the profile’s update interval.

**Section sources**
- [serve.rs:1000-1170](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1000-L1170)
- [serve.rs:1170-1315](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1170-L1315)
- [alive_export.rs:15-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L15-L45)
- [alive_export.rs:436-550](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L436-L550)

## Client Integration Notes

### Browser-based settings page integration

When integrating `/sub` from a browser-based settings page:

1. Perform the subscription fetch over HTTPS.
2. Do not embed the secret token in repository-tracked HTML or JavaScript when it is sensitive.
3. Submit the token either as:
   - A query parameter `?token=...`, or
   - An `Authorization: Bearer ...` header.
4. Reject `?format=` attempts if you accidentally receive them; servers return **400**.
5. Read response headers before parsing the body:
   - `profile-title` shows the intended profile.
   - `X-Fumox-Stale` indicates whether the data is backed by a stale snapshot.
   - `X-Fumox-Warning` enumerates health or parse issues.
   - `X-Fumox-Skipped` explains missing entries.
6. Handle each supported Content-Type based on the configured profile output.

Recommended user flow:

```mermaid
flowchart TD
    Start["User opens settings"] --> InputProfile["Enter profile id/token"]
    InputProfile --> HasSecret{"Has profile secret?"}
    HasSecret -->|No| Fetch["Fetch /sub/{id}"]
    HasSecret -->|Yes| CollectSecret["Collect access token securely"]
    CollectSecret --> FetchAuth["Send token as ?token= or Authorization header"]
    Fetch --> Success{"200 OK?"}
    FetchAuth --> Success
    Success --> ReadHeaders["Inspect X-Fumox-*, profile-title"]
    ReadHeaders --> ParseBody["Parse format-specific body"]
    ParseBody --> ShowStatus{"Stale or warnings?"}
    ShowStatus -->|Yes| WarnUser["Show warning banner"]
    ShowStatus -->|No| ApplyProfile["Apply profile to device/client"]
    WarnUser --> ApplyProfile
```

[No sources needed since this diagram shows conceptual client workflow, not actual code structure]

### Publicly accessible health-checked proxy list

The recommended automated integration for `/export/ready`:

1. Obtain the stable capability token from the Fumox admin interface or deployment artifact.
2. If behind a host allowlist, send `Host: <vpn.example.com>`.
3. Fetch the URL over HTTPS with retries limited by an exponential backoff.
4. Inspect `X-Fumox-Export-Total` to determine expected size.
5. If `X-Fumox-Export-Truncated` is true, alert operators to increase `[server].export_max_rows`.
6. Download as an attachment when persistence is required.
7. Compare downloaded node count with `nodes count` in the comment header for consistency.
8. Retry only on transport or server errors; do not retry permanently against 404, 403, or malformed input.

Suggested curl automation:

```bash
#!/usr/bin/env bash
set -euo pipefail

TOKEN="<capability-token>"
HOST="vpn.example.com"
OUTFILE="/etc/proxy-lists/healthy-proxies.txt"

response_headers="$(curl -sI --fail-with-body \
  --proto '=https' \
  --tlsv1.3 \
  -H "Host: ${HOST}" \
  "https://subscription.example.com/export/ready/${TOKEN}")"

echo "$response_headers"

curl --location --output "${OUTFILE}" \
  --proto '=https' \
  --tlsv1.3 \
  -H "Host: ${HOST}" \
  "https://subscription.example.com/export/ready/${TOKEN}?download=1"
```

**Section sources**
- [serve.rs:500-630](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L630)
- [alive_export.rs:436-550](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L436-L550)

## Troubleshooting Guide

| Symptom | Likely cause | Action |
|---|---|---|
| `400 Bad Request` | Profile or source endpoint received `?format=` | Remove the query parameter; the format is fixed by profile or source |
| `403 Forbidden` | Missing or invalid profile/source access token | Verify the token hash stored in the profile/source row matches the presented secret |
| `404 Not Found` | Missing profile/source slug, disabled item, invalid capability token, disallowed host, or missing credential | Confirm IDs, enable flags, capability token, `Host`, and trusted proxy settings |
| `429 Too Many Requests` | Exhausted per-IP rate limit | Check `[server].rate_limit`, trust-proxy configuration, and whether many requests share one client key |
| `X-Fumox-Stale: true` | Recoverable source error on last fetch | Investigate upstream, network, or storage errors; do not assume proxies are dead |
| `X-Fumox-Warning: parse-error` | Last parsed payload contained malformed entries | Inspect the source’s latest ingestion log and pipeline configuration |
| `X-Fumox-Warning: all-proxies-quarantined` | Every loaded proxy was quarantined or removed | Run probes and restore proxy health; configuration drops are not represented here |
| `X-Fumox-Warning: incompatible-entries-skipped` | Some entries cannot be expressed in the selected format | Review the `X-Fumox-Skipped` count and consider switching profiles to a richer format |
| `X-Fumox-Export-Truncated: true` | `[server].export_max_rows` limited the export | Increase the server configuration value and restart |
| Export endpoint rejects with same 404 for wrong token and bad host | Intentional side-channel resistance | Inspect server logs under host-gate or token-gate severity rather than relying on response differences |

### Common integration mistakes

- Calling `/sub` with `?format=` to negotiate output.
- Using a browser’s cross-origin cookie-based token flow where the server expects `?token=` or `Authorization: Bearer`.
- Sending forwarded headers from untrusted networks without configuring `[server].trust_proxy_ips`.
- Assuming `/export/ready` includes every alive proxy; it excludes proxies without a fresh successful T2 tunnel check.
- Treating an expired export cache as a permanent 404; re-requesting eventually triggers a fresh render.
- Expecting `/healthz` to obey public rate limits; it does not and is designed for orchestrators.

**Section sources**
- [serve.rs:500-630](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L500-L630)
- [serve.rs:1170-1265](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1170-L1265)
- [alive_export.rs:320-386](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L320-L386)
- [alive_export.rs:436-550](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L436-L550)

## Conclusion

Fumox’s public surface consists of five focused endpoints:

- `/sub/{id}` produces profile-scoped subscriptions in a format determined entirely by the profile.
- `/src/{id}` produces source-scoped URI lists, filtered strictly to live health-checked proxies.
- `/export/alive/{token}` provides a stable, capability-gated snapshot of all alive proxies.
- `/export/ready/{token}` provides a verified twin limited to proxies with a successful T2 tunnel check.
- `/healthz` offers a cheap, rate-limit-safe liveness probe.

Correct operation depends on honoring the prescribed status codes, understanding that subscription caches may be stale under recoverable errors, treating export downloads as bounded snapshots, and configuring rate limits, trusted proxies, and host gates according to the deployment perimeter. Clients should rely on the documented response headers rather than probing for subtle behavioral differences, and should implement graceful retrying, logging, and capacity-aware consumption.