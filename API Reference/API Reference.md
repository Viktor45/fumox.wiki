# API Reference

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [alive_export.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs)
- [admin/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs)
- [admin/auth.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs)
- [admin/handlers/probe.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/probe.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Listeners and Security Model](#listeners-and-security-model)
3. [Public Subscription Endpoints](#public-subscription-endpoints)
4. [Health Check](#health-check)
5. [Public Healthy-Proxy Export Endpoints](#public-healthy-proxy-export-endpoints)
6. [Administrative Endpoints](#administrative-endpoints)
7. [Error Handling, Retry Semantics, and Rate Limits](#error-handling-retry-semantics-and-rate-limits)
8. [Performance and Caching Expectations](#performance-and-caching-expectations)
9. [Programmatic Integration Guide](#programmatic-integration-guide)
10. [Appendix: Response Headers and Status Codes](#appendix-response-headers-and-status-codes)

## Introduction
Fumox aggregates proxy subscription sources, normalizes entries into a shared proxy model, applies configurable pipeline filtering, and serves results over HTTP. It exposes two listeners by design:

| Listener | Default address | Purpose | Exposed publicly? |
|---|---|---|---|
| Public listener | `0.0.0.0:8080` | `/sub/{id}`, `/src/{id}`, `/export/*`, `/healthz` | Yes – these are what clients poll |
| Admin panel listener | `127.0.0.1:8081` | Server-side-rendered administration UI at `/admin/*` | No by default; use SSH or a TLS reverse proxy with host validation |

The public listener answers requests fast and caches rendered output in memory. The admin listener is intended for local operator use and has its own authentication, CSRF protection, and per-IP rate limits. A fresh deployment requires setting `FUMOX_ADMIN__TOKEN`; without it, the admin panel still binds but responds 404 to every path.

```mermaid
flowchart LR
    CLIENT["Client / Integrator<br/>proxy apps, automation tools"] --> PUBLIC["Public listener<br/>GET /sub · GET /src · GET /export · GET /healthz"]
    OPERATOR["Operator browser or scraper"] --> ADMIN["Admin panel listener<br/>/admin/login ... /admin/*"]
    PUBLIC --> DB[("SQLite (WAL)<br/>sources · profiles · proxies · logs")]
    ADMIN --> DB
```

**Diagram sources**
- [main.rs:11-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L11-L15)
- [main.rs:154-165](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L154-L165)
- [serve.rs:162-207](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L162-L207)

**Section sources**
- [README.md:1-63](https://github.com/viktor45/fumox/blob/main/README.md#L1-L63)
- [USERGUIDE.md:49-111](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L49-L111)
- [main.rs:11-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L11-L15)
- [main.rs:154-175](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L154-L175)

## Listeners and Security Model
Fumox intentionally separates unauthenticated data consumers from authenticated administrators.

| Category | Routes | Authentication | Typical caller |
|---|---|---:|---|
| Public subscription | `GET /sub/{id}` | Optional per-profile secret (`token` query parameter or `Authorization: Bearer`) | Proxy clients such as v2rayN, Clash/Mihomo, sing-box |
| Source feed | `GET /src/{id}` | Optional per-source secret (`token` or bearer) | Operators or tooling that need one source |
| Health liveness | `GET /healthz` | None | Orchestration health probe |
| Healthy-proxy export | `GET /export/alive/{token}`, `GET /export/ready/{token}` | Capability token + Host allowlist check | External dashboard, monitoring system, CDN edge cache |
| Administrative | All `/admin/*` | Session cookie (`fumox_session`) protected by login, CSRF, and rate limiting | Operator browser or authenticated automation client |

Important security properties for public endpoints:

- Profile and source secrets are stored as hashes. The submitted value is hashed and compared in constant time.
- The optional secret can be sent as `?token=...` or `Authorization: Bearer ...`.
- A missing or wrong profile/source secret returns `403 Forbidden`.
- Repeated failed secret checks are additionally counted against a separate public-listener auth-failure rate limit.
- Public exports require both a valid capability token *and* an allowed `Host` header. A wrong host and a wrong token return the same `404` body so callers cannot distinguish which part of the gate failed.

For the admin panel:

- Session cookies use `Path=/admin`, `HttpOnly`, `SameSite=Lax`, and optionally `Secure`.
- Logout rotates the server-side revocation epoch, invalidating copied session cookies.
- Every mutable POST requires `_csrf`, a token derived from the session cookie and live admin HMAC key.
- Two per-IP rate limits exist: one strict window for `POST /admin/login`, and another for the rest of the panel.

**Section sources**
- [serve.rs:162-207](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L162-L207)
- [serve.rs:358-407](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L358-L407)
- [admin/mod.rs:574-714](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L574-L714)
- [admin/mod.rs:736-755](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L736-L755)
- [admin/auth.rs:74-103](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L74-L103)
- [admin/auth.rs:194-204](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L194-L204)
- [admin/auth.rs:497-568](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L497-L568)

## Public Subscription Endpoints

### `GET /sub/{id}`

Serves a merged subscription based on a profile. The response format is fixed by the profile itself and cannot be selected through the URL.

| Property | Value |
|---|---|
| Method | `GET` |
| Path | `/sub/{id}` |
| Path parameter | `id`: profile ID or slug. IDs are 12-character tokens; slugs are human-readable identifiers like `/sub/my-list` |
| Query parameters | `format=`: **forbidden**; `token=`: required only when the profile defines an access token |
| Content-Type | Determined by the profile's chosen output format (e.g., URI list, Base64, Clash YAML, sing-box JSON) |
| Auth | Optional per-profile secret via `token=` or `Authorization: Bearer <secret>` |
| Idempotent | Yes |
| Cacheable by intermediaries | Only `200` responses are cached internally; callers should follow their protocol's caching rules |

#### Request examples

```bash
curl -sS https://subscriptions.example.com/sub/aB3kMxNqR9sT
curl -sS "https://subscriptions.example.com/sub/profile-slug?token=secret-token"
curl -sSI https://subscriptions.example.com/sub/aB3kMxNqR9sT \
  --header "Authorization: Bearer secret-token"
```

#### Error responses

| Status | Meaning | Body notes |
|---:|---|---|
| `400 Bad Request` | `?format=` was used | Text explaining that format selection is not supported |
| `403 Forbidden` | Missing or invalid profile access token | Text: `"access token is missing or invalid"` |
| `404 Not Found` | Profile does not exist, is disabled, export link host/token mismatch (export paths), or other routing miss | Usually textual `"profile not found"` or similar |
| `429 Too Many Requests` | Public-listener or auth-failure window exhausted | Includes `Retry-After: seconds` |
| `503 Service Unavailable` | Cold render timeout / leader unavailable | Includes `Retry-After` |
| `5xx` | Database error, malformed pipeline, or internal rendering failure | Message varies; some unrecoverable upstream statuses pass through from sources |

#### Performance expectations

- Successful `200` responses are served from an in-memory processed cache whenever possible.
- On a cache miss, one request becomes the single render leader; subsequent waiters observe the result instead of independently recomputing the full profile.
- Stale snapshots may be returned immediately while background refresh runs behind them; the response marks staleness with an extra header rather than forcing re-computation on every request.
- Typical cold rendering reads profiles, linked source IDs, proxy rows from SQLite, then applies the per-source and profile-level pipeline before encoding.

```mermaid
sequenceDiagram
    participant Client as "Caller"
    participant Public as "/sub/{id} handler"
    participant Cache as "Rendered cache"
    participant DB as "SQLite"
    participant Pipeline as "Filter/dedup/sort/encode"

    Client->>Public: GET /sub/{id}[?token=...]
    Public->>Cache: get(profile_key)
    alt Fresh entry
        Cache-->>Public: Rendered
        Public-->>Client: 200 + payload
    else Cached stale entry
        Cache-->>Public: Old entry
        Public->>Public: Spawn background revalidation
        Public-->>Client: 200 + X-Fumox-Stale: true
    else Cache miss
        Public->>DB: Load profile, members, proxies
        Public->>Pipeline: Apply merged pipeline
        Pipeline-->>Public: Rendered
        Public-->>Client: 200 or upstream status
    end
```

**Diagram sources**
- [serve.rs:358-407](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L358-L407)
- [serve.rs:630-930](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L630-L930)

**Section sources**
- [serve.rs:358-407](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L358-L407)
- [serve.rs:630-930](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L630-L930)
- [serve.rs:1140-1194](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1140-L1194)
- [serve.rs:1581-1629](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1581-L1629)

### `GET /src/{id}`

Serves a raw feed derived from one source. The source’s own enabled state, access token, and pipeline apply.

| Property | Value |
|---|---|
| Method | `GET` |
| Path | `/src/{id}` |
| Path parameter | `id`: source ID or slug |
| Query parameters | `format=`: **forbidden**; `token=`: required only when the source row defines an access token |
| Content-Type | Output format selected by the source configuration |
| Auth | Optional per-source secret via `token=` or `Authorization: Bearer <secret>` |
| Idempotent | Yes |

#### Request examples

```bash
curl -sS https://subscriptions.example.com/src/xY7pQmK3vZwA
curl -sSI https://subscriptions.example.com/src/example-source \
  --header "Authorization: Bearer source-secret"
```

#### Behavior and errors

- A disabled source is treated as not found.
- An unsupported `?format=` parameter produces `400 Bad Request`.
- An incorrect secret returns `403 Forbidden`.
- Unrecoverable source fetching errors (classified as an unrecoverable HTTP client error) may be surfaced with the upstream response code rather than the last successful snapshot.
- Like subscriptions, responses are cached by source identity for repeated requests.

**Section sources**
- [serve.rs:590-665](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L590-L665)
- [serve.rs:682-892](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L682-L892)

### Format selection note

Both `/sub/{id}` and `/src/{id}` select format through their stored profile or source configuration, not through URL parameters. Rejecting `?format=` protects consumers from accidentally generating non-cacheable, unexpected, or unparsable payloads and makes the endpoint contract stable and cache-friendly.

## Health Check

### `GET /healthz`

A minimal liveness probe for orchestrators and container runtime probes. It performs exactly one trivial database read against a dedicated connection pool and includes geo-state information in the response body.

| Property | Value |
|---|---|
| Method | `GET` |
| Path | `/healthz` |
| Query parameters | None |
| Success status | `200 OK` |
| Failure status | `503 Service Unavailable` when the database check times out, fails, or the pool is busy |
| Response body | Plaintext starting with either `ok\n` or a reason line, followed by `geo: ...` |
| Intended caller | Container/runtime healthcheck, orchestrator liveness probe |
| Should expose process readiness | No. It deliberately measures only connectivity to SQLite within a short acquisition deadline |

#### Request example

```bash
curl -sS http://localhost:8080/healthz
```

Expected successful response body shape:

```text
ok
geo: ready
```

On failure:

```text
database unavailable
geo: off
```

or

```text
database busy
geo: degraded
```

**Key behaviors:**

- Uses a dedicated connection pool sized to one connection so health probing never competes with the general render workload.
- Waits up to 2 seconds for a database acquire.
- Does not test source fetches, ingestion, probes, meow-rs, or the admin panel.
- The liveness route is registered *after* the public rate-limit middleware so a saturated request budget returns `429` to ordinary requests but does not make a probe fail because of unrelated subscriber load.

**Section sources**
- [main.rs:47-53](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L47-L53)
- [serve.rs:201-258](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L201-L258)
- [serve.rs:162-207](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L162-L207)

## Public Healthy-Proxy Export Endpoints

These endpoints deliver large plain-text proxy feeds without requiring operator authentication. Instead, they depend on:

1. A **capability token** generated on first startup and persisted in the metadata store.
2. A **Host allowlist**: the `Host` header must match an entry under `[server].allowed_hosts`. When no allowlist is configured, these endpoints effectively accept any host.

There are two tiers:

| Endpoint | Meaning |
|---|---|
| `GET /export/alive/{token}` | Plain URL list of proxies whose status is `alive` (direct TCP/TLS reachability). |
| `GET /export/ready/{token}` | Plain URL list of proxies whose status is `ready` (T2 tunnel-checked through meow-rs). |

| Property | Value |
|---|---|
| Method | `GET` |
| Path | `/export/alive/{token}` or `/export/ready/{token}` |
| Path parameter | `token`: export capability token (hex-encoded capability value, not the per-profile/profile-source secret) |
| Query parameters | `download=1`: sets a file-download disposition header |
| Content-Type | Always `text/plain` (plain URL list) |
| Secret | The URL path embeds the exported capability token |
| Additional authorization | Host allowlist checked by the export layer |
| Maximum size | Configurable ceiling (`export_max_rows`); larger datasets produce truncated output and a truncation warning |
| Idempotent | Yes |

#### Example invocations

```bash
curl -sSH "Host: vpn.example.com" \
  https://subscriptions.example.com/export/alive/HxR4fT2nKyVzPmDqS8Ua
curl -sSH "Host: vpn.example.com" \
  "https://subscriptions.example.com/export/ready/HxR4fT2nKyVzPmDqS8Ua?download=1"
```

#### Error behavior

| Condition | Status | Body |
|---|---:|---|
| Wrong capability token | `404` | `"link not found"` |
| Host not in allowlist | `404` | `"link not found"` |
| Invalid/malformed Host | `404` | `"link not found"` |
| Correct host but unsupported query (e.g., `?format=`) | `400` | Error mentioning that export is always plain URL list |
| Internal export render/database error | `500` | `"internal server error"` |

Host-gate and token-gate failures return the same 404 plaintext so observers cannot discover whether a token ever existed. If the capability token is rotated from the admin panel, both export links become invalid immediately.

#### Caching

The export tier renders are cached under distinct keys (`export:alive`, `export:ready`). Truncation for oversized feeds is logged once per tier; excessive growth triggers a truncation warning.

```mermaid
sequenceDiagram
    participant Client as "Export consumer"
    participant Gateway as "Public listener"
    participant Export as "Export handler"
    participant HostGate as "Host allowlist"
    participant Token as "Capability token"
    participant Cache as "Export cache"
    participant DB as "Proxies table"

    Client->>Gateway: GET /export/<tier>/<token>
    Gateway->>HostGate: validate Host
    alt Host rejected
        HostGate-->>Gateway: reject
        Gateway-->>Client: 404 "link not found"
    else Host ok
        Gateway->>Token: verify hex token
        alt Token invalid
            Token-->>Gateway: reject
            Gateway-->>Client: 404 "link not found"
        else Token ok
            Gateway->>Cache: get(export:<tier>)
            alt Hit
                Cache-->>Gateway: Rendered
                Gateway-->>Client: 200 url_list
            else Miss
                Gateway->>DB: Stream limited proxies by status
                DB-->>Gateway: Rows
                Gateway-->>Client: 200 url_list
            end
        end
    end
```

**Diagram sources**
- [alive_export.rs:220-354](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L220-L354)
- [alive_export.rs:364-451](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L364-L451)

**Section sources**
- [alive_export.rs:83-162](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L83-L162)
- [alive_export.rs:220-354](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L220-L354)
- [alive_export.rs:384-513](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L384-L513)

## Administrative Endpoints

All administrative endpoints live under `/admin` and run behind the admin panel listener. They assume a human-browser workflow unless explicitly described below.

### Admin router and shared protections

| Route pattern | Handler(s) | Method | Authenticated? | CSRF required? | Notes |
|---|---|---:|---:|---:|---|
| `/admin/login` | Login form & submit | `GET`, `POST` | No | No | Shows session-scoped CSRF; redirects after success |
| `/admin/static/app.css` | Static CSS | `GET` | No | No | Browser-vendored asset |
| `/admin/static/app.js` | Static app script | `GET` | No | No | CSP-compatible, cached locally for 1 hour |
| `/admin/static/htmx.min.js` | Vendored htmx | `GET` | No | No | Offline-capable static asset |
| `/admin/events` | SSE event stream | `GET` | Yes | No | Long-lived event-stream endpoint |
| `/admin/logout` | Logout handler | `POST` | Yes | Yes | Rotates session revocation epoch |
| `/admin/settings/*` | Settings handlers | Form-based updates | Yes | Yes | Live settings reload without restart |
| Source CRUD | Various handlers | Form-based | Yes | Yes | Create, edit, delete sources |
| Profile CRUD | Various handlers | Form-based | Yes | Yes | Create, edit, delete profiles |
| Pipeline editing | Handlers + editor utilities | Form-based | Yes | Yes | Source and profile pipeline management |
| Log viewing | Handlers | GET/HTMX fragments | Yes | No | Dashboard and log pages |
| Import / export | Handlers | Form-based | Yes | Yes | Backup and restore of Fumox data |
| Dashboard | HTML templates | GET/fragment refresh | Yes | No | Overview of sources, proxies, probes, retention |
| Probe helpers | Probe handler | Various forms | Yes | Yes | Dry-run and probe-related actions |
| Alive-token rotation | Handlers | Form-based | Yes | Yes | Generates new export capability token |

#### Shared authentication and CSRF contract

- **Authentication**: The server-side session cookie name is `fumox_session`. It is scoped to `/admin`, `HttpOnly`, `SameSite=Lax`, and follows the `[admin].secure_cookies` setting.
- **Session revocation**: Logout bumps a persistent session epoch mixed into the session MAC, rejecting copied cookies issued before the bump.
- **CSRF**: Every mutating POST validates `_csrf` against a value derived from the live CSRF HMAC key and the current session cookie value.
- **Rate limiting**: `POST /admin/login` uses a strict per-IP window; all other `/admin/*` requests share a broader panel limiter. Cross-site requests are rejected without consuming a bucket.
- **Host validation**: An `[admin].allowed_hosts` allowlist is enforced before logging in. Forwarded hosts are trusted only from declared proxy CIDRs using the configured forwarding header.

#### Practical programmatic integration patterns for admin

1. Start with `GET /admin/login` and parse the initial page for the hidden `_csrf` field and current session cookie.
2. Submit `POST /admin/login` with `token=<admin-token>&_csrf=<csrf-value>` inside the session cookie.
3. For subsequent mutations, copy both the session cookie and the fresh CSRF token.
4. Read `Retry-After` on `429`; honor the remaining seconds instead of retrying immediately.
5. Use an HTMX-aware HTTP client or scrape the rendered HTML if integrating outside the intended web flow. There is no formal `/admin` REST API.

```mermaid
sequenceDiagram
    participant Bot as "Automation client"
    participant Admin as "Admin router"
    participant Auth as "Auth middleware"
    participant Session as "Session & CSRF"
    participant Handler as "Form handler"

    Bot->>Admin: GET /admin/login
    Admin-->>Bot: HTML form with _csrf

    Bot->>Admin: POST /admin/login?<form-data>
    Admin->>Auth: rate_limit()
    Admin->>Session: validate csrf + token
    Session-->>Auth: session created
    Auth-->>Handler: proceed
    Handler-->>Bot: 303 See Other → /admin

    Bot->>Admin: POST /admin/settings/update
    Admin->>Auth: authenticate + rate_limit
    Admin->>Session: csrf_protect
    Session-->>Handler: valid
    Handler-->>Bot: Redirect or updated form
```

**Diagram sources**
- [admin/mod.rs:736-755](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L736-L755)
- [admin/auth.rs:355-368](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L355-L368)
- [admin/auth.rs:497-568](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L497-L568)
- [admin/auth.rs:646-758](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L646-L758)

**Section sources**
- [admin/mod.rs:574-714](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L574-L714)
- [admin/mod.rs:736-869](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L736-L869)
- [admin/auth.rs:68-103](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L68-L103)
- [admin/auth.rs:182-186](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L182-L186)
- [admin/auth.rs:194-204](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L194-L204)
- [admin/auth.rs:271-427](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L271-L427)

### Event stream endpoint

| Property | Value |
|---|---|
| Method | `GET` |
| Path | `/admin/events` |
| Authentication | Required session |
| CSRF | Not required for the stream |
| Protocol | Server-Sent Events (SSE) |
| Lifecycle | Long-lived; drops when the client disconnects |
| Purpose | Deliver scheduler and probe lifecycle events to the admin panel or compatible subscribers |
| Retries | Clients should reconnect on drop; missed events are acceptable because event delivery is best-effort and the UI polls on its own cadence |
| Errors | Typically closed by the application; no structured HTTP error envelope is defined in this API surface |

```mermaid
flowchart TD
    Connect["Connect GET /admin/events"] --> Subscribe["Subscribe to event bus"]
    Subscribe --> Active["Stream sends scheduler/probe events"]
    Active --> Dropped{"Client disconnected?"}
    Dropped -->|"Yes"| Reconnect["Handle closure and reconnect with backoff"]
    Dropped -->|"No"| Active
    Reconnect --> Subscribe
```

**Diagram sources**
- [admin/mod.rs:56-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L56-L57)
- [admin/mod.rs:694-694](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L694-L694)
- [admin/handlers/probe.rs:789-794](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/probe.rs#L789-L794)

**Section sources**
- [admin/mod.rs:56-57](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L56-L57)
- [admin/mod.rs:694-694](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L694-L694)
- [admin/handlers/probe.rs:789-794](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/probe.rs#L789-L794)

## Error Handling, Retry Semantics, and Rate Limits

### Public-listener rate limits

| Limiter | Scope | Effect |
|---|---|---|
| General public window | Every public-request path | Returns `429 Too Many Requests` when exceeded |
| Auth-failure window | Failed secret checks on `/sub`, `/src`, and export capability checks | Returns `429` after exhausting the stricter window |
| Retry guidance | Most retryable refusal | `Retry-After` header in whole seconds |

A well-behaved client should:

1. Honor `Retry-After`.
2. Add random jitter when retrying retries.
3. Prefer exponential backoff across successive failures.
4. Treat `429` as temporary and not escalate credentials or panic.
5. Avoid retry loops on `400 Bad Request` or `403 Forbidden` unless input changes.

### Administrative rate limits

The admin panel also applies per-IP rate limiting:

- Login failures are counted aggressively so brute-force attempts block quickly.
- A successful login refunds the slot used by that attempt so normal operator traffic is not punished.
- Cross-site navigations are rejected without counting toward the login budget.
- Static assets under `/admin/static` are exempt from authentication counting.

```mermaid
flowchart TD
    Start(["Request"]) --> Classify{"Is 429 from Retry-After?"}
    Classify -->|Yes| Wait["Wait Retry-After seconds ± jitter"]
    Classify -->|No| IsErr{"Status > 300?"}
    IsErr -->|No| Done["Return payload"]
    IsErr -->|Yes| IsFatal{"400 or 403?"}
    IsFatal -->|Yes| Stop["Do not retry blindly"]
    IsFatal -->|No| Backoff["Backoff × multiplier"]
    Backoff --> Cap["Cap at maximum retry interval"]
    Cap --> Decide{"Max retries reached?"}
    Decide -->|No| Wait
    Decide -->|Yes| Fail["Fail operation and report status/response body"]
    Wait --> Start
```

**Diagram sources**
- [serve.rs:1611-1629](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1611-L1629)
- [serve.rs:1631-1638](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1631-L1638)
- [admin/auth.rs:355-368](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L355-L368)
- [admin/auth.rs:422-495](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L422-L495)

**Section sources**
- [serve.rs:319-407](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L319-L407)
- [serve.rs:1611-1629](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1611-L1629)
- [admin/auth.rs:355-368](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L355-L368)
- [admin/auth.rs:422-495](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L422-L495)

## Performance and Caching Expectations

### Subscription cache model

The subscription rendering pipeline is backed by an in-memory cache:

| State | What the client sees | Background work |
|---|---|---|
| Hot hit | Immediate `200` from cache | None |
| Stale hit | Current snapshot marked `X-Fumox-Stale: true` | One background refresh |
| Miss | Single render leader computes the result; other waiters observe the same answer | Leader renders synchronously under the shared deadline |
| Timeout | Temporary `503` with `Retry-After` | Render leader dropped after `WAIT_FOR_LEADER` |
| Invalidated mid-render | Leader writes to a generation-guarded cache slot; superseding invalidations can cause one additional render later | Generation prevents stale pre-change rows from becoming fresh |

Additional characteristics:

- Only `200` responses enter the processed cache.
- Failed renders publish a verdict so repeated waiting clients receive the known failure instead of restarting the render loop indefinitely.
- Render timeouts produce retryable `503` responses.
- The cache stores parsed, filtered, deduplicated, and encoded representations, so ordinary requests normally avoid database scans and network fetching.

### Export performance

Healthy-proxy exports are separate from the profile renderer:

- Each tier (`alive`, `ready`) uses its own cache key.
- Responses are always plain text.
- Truncated exports warn rather than silently failing.
- The capability token lookup and host gate happen before loading proxies, so misused or attacker URLs do not scan the database unnecessarily.

### Health probe isolation

`/healthz` uses a dedicated one-connection database pool. This distinguishes process liveness from ordinary request saturation.

```mermaid
stateDiagram-v2
    [*] --> Miss
    Miss --> Leader : "Begin inline render claim"
    Leader --> Stored : "Render succeeds and put succeeds"
    Leader --> Timeout : "Render deadline exceeded"
    Leader --> Failure : "Render returns non-200"
    Stored --> CacheHit : "Subsequent request"
    CacheHit --> RefreshInProgress : "Freshness expired"
    RefreshInProgress --> StaleHit : "Serve stale snapshot now"
    StaleHit --> RefreshComplete : "Background task finishes"
    Timeout --> WaitingClients : "Publish retryable failure"
    Failure --> WaitingClients
    WaitingClients --> CacheHit : "Next fresh or stale entry"
```

**Diagram sources**
- [serve.rs:630-930](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L630-L930)
- [serve.rs:1140-1194](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1140-L1194)

**Section sources**
- [serve.rs:630-930](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L630-L930)
- [serve.rs:904-929](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L904-L929)
- [alive_export.rs:384-451](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L384-L451)
- [serve.rs:201-258](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L201-L258)

## Programmatic Integration Guide

### Subscriber clients (profile subscriptions)

Use a regular HTTP client. You do not need to implement your own parser unless you want to inspect headers:

```bash
curl -o subscription.yaml https://subscriptions.example.com/sub/my-profile \
  --header "Accept: application/x-yaml"
```

Guidance:

- Never append `?format=...`.
- Include `token=` or the bearer authorization header only when required.
- Monitor `X-Fumox-Stale`, `X-Fumox-Warning`, and `X-Fumox-Skipped`.
- Do not retry blindly on `403`, `400`, or `404` unless the secret, profile, or destination changes.
- Use the profile’s documented base URL; slugs and nanoid-style tokens are interchangeable ways to reach the same profile.

### Source consumers

Same pattern as subscriptions, but keyed by a source token/slug and returning a single-source feed. Do not expect merged profile output.

### External integrators of healthy-proxy exports

Treat these as long-lived capability links:

```bash
curl -sSH "Host: export-dashboard.example.com" \
  https://subscriptions.example.com/export/alive/LINK_TOKEN \
  -o proxies.txt
```

Guidance:

- Send the configured Host header expected by `[server].allowed_hosts`.
- Rotate the export token from the admin panel to invalidate compromised links.
- Validate content size against `export_max_rows`.
- Do not rely on query strings other than `download=1`.
- If a host is not configured in the allowlist, the endpoint will return `404` regardless of token validity.

### Automated admin sessions

Only recommended for controlled environments:

1. Retrieve `/admin/login` and extract the current CSRF token.
2. `POST /admin/login` with the admin token and CSRF field inside the session cookie.
3. Persist the session cookie and refresh the CSRF token for each subsequent form submission or fragment.
4. Respect `429` with `Retry-After`.
5. Use `POST /admin/logout` when automation completes, especially if multiple bots share the backend IP.

```mermaid
sequenceDiagram
    participant CI as "CI / automation"
    participant Panel as "/admin/*"

    CI->>Panel: GET /admin/login
    Panel-->>CI: Page with _csrf
    CI->>Panel: POST /admin/login (token + _csrf + cookie)
    Panel-->>CI: 303 redirect
    CI->>Panel: POST /admin/settings/update (_csrf + cookie)
    Panel-->>CI: Updated page
    CI->>Panel: POST /admin/logout
    Panel-->>CI: Clear session
```

**Diagram sources**
- [admin/mod.rs:744-755](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L744-L755)
- [admin/auth.rs:775-787](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L775-L787)

## Appendix: Response Headers and Status Codes

### Public headers

| Header | Presence | Meaning |
|---|---:|---|
| `Content-Type` | Always | Payload format |
| `Retry-After` | On many `429`, some `503` | Seconds until next retry |
| `X-Fumox-Stale` | Optional on subscriptions | Last snapshot is older than the latest scheduled refresh |
| `X-Fumox-Warning` | Optional | Comma-separated warnings such as `parse-error`, `all-proxies-quarantined`, or `incompatible-entries-skipped` |
| `X-Fumox-Skipped` | Optional | Count of entries omitted because the target format cannot represent them |
| `Set-Cookie` | Export/admin endpoints | Session, preference, or capability-cookie management where relevant |
| `Location` | Redirections | Target path; admin uses safe `?next=` values guarded against open redirection |

### Common status codes

| Code | Where encountered | Recommended action |
|---:|---|---|
| `200` | Normal successful response | Parse payload according to `Content-Type` |
| `301/302/303` | Redirects, login/logout, next flows | Follow once; handle the final location |
| `400` | Unsupported format parameter, unreadable admin body | Do not retry without changing request data |
| `403` | Wrong profile/source/export secret, bad CSRF, cross-site admin request | Check credentials, session, or browser-origin assumptions |
| `404` | Missing profile, disabled profile, wrong export host/token, unknown admin route | Inspect resource existence or export gateway configuration |
| `429` | Rate limited | Honor `Retry-After`, reduce rate, and add jitter |
| `500` | Internal error | Report, do not spin retries without exponential backoff |
| `503` | Busy database probe, render in progress/timeout | Retry with backoff; short-term transient |

### Pagination

Most administrative admin screens are server-rendered HTMX pages rather than paginated JSON APIs. Pagination and page sizing there typically appear through UI preferences and fragments exposed to the browser, not as documented client-facing pagination parameters. For programmatic needs, use:

- `/sub/{id}` and `/src/{id}` for normalized proxy lists formatted for proxy clients.
- `/export/{alive,ready}/{token}` for bulk plain-url exports subject to the configured row cap.
- Logs and raw database records are primarily consumed by the operator, scripts around backups, or platform-native tools, not as a stable external API.

**Section sources**
- [serve.rs:1175-1194](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1175-L1194)
- [serve.rs:1581-1638](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1581-L1638)
- [alive_export.rs:220-354](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L220-L354)
- [admin/mod.rs:736-869](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L736-L869)