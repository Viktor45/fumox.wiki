# Public Export Endpoints

<cite>
**Referenced Files in This Document **
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [alive_export.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs)
- [proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Endpoints at a Glance](#endpoints-at-a-glance)
3. [Authentication and Token Model](#authentication-and-token-model)
4. [Request Processing Pipeline](#request-processing-pipeline)
5. [Query Parameters and Response Formats](#query-parameters-and-response-formats)
6. [HTTP Status Codes and Error Responses](#http-status-codes-and-error-responses)
7. [Cache Behavior and Headers](#cache-behavior-and-headers)
8. [Rate-Limiting and Host Validation](#rate-limiting-and-host-validation)
9. [Proxy Subset Definitions](#proxy-subset-definitions)
10. [Performance Considerations for Large Proxy Sets](#performance-considerations-for-large-proxy-sets)
11. [Token Rotation Guidance](#token-rotation-guidance)
12. [Client Examples](#client-examples)
13. [Implementation References](#implementation-references)

## Introduction

Fumox exposes two public, capability-token–protected proxy export endpoints:

- `GET /export/alive/{token}`: exports every proxy whose current tier is alive.
- `GET /export/ready/{token}`: exports only verified-ready proxies whose most recent T2 tunnel check succeeded.

These are not ordinary subscription sources. They are dedicated snapshot exports that operate against the database without going through source fetching, administrative CRUD, or profile composition. Their output format is always plain `url_list`; the response body can optionally be served as an attachment when the query parameter `?download=1` is present.

The repository’s README summarizes these alongside other public routes, while the server’s public router explicitly registers both `/export/alive/{token}` and `/export/ready/{token}` under `GET`. The handler documentation also explains that the capability token is shared by both endpoints and that rotating it immediately invalidates both links.

**Section sources**
- [README.md:1-45](https://github.com/viktor45/fumox/blob/main/README.md#L1-L45)
- [serve.rs:1-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L55)
- [serve.rs:185-207](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L185-L207)
- [alive_export.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L1-L40)

## Endpoints at a Glance

| Endpoint | HTTP method | Path pattern | Authentication model | Primary subset | Typical content type |
|---|---:|---|---|---|---|
| Alive export | `GET` | `/export/alive/{token}` | Capability token via path segment | T1-alive proxies without a fresh successful T2 | `text/plain; charset=utf-8` |
| Ready export | `GET` | `/export/ready/{token}` | Capability token via path segment | Proxies whose latest T2 tunnel check succeeded | `text/plain; charset=utf-8` |

Both endpoints:

- Accept only `GET`.
- Require a valid capability token in the URL path.
- Reject unsupported `?format=` query parameters with `400 Bad Request`.
- Return a plain-text `url_list` when successful.
- Are subject to per-IP rate limiting and optional host-header validation.
- Do not inherit a source Time-To-Live because they do not correspond to a fetchable source row.
- Cache rendered bodies until their freshness timestamp expires.

```mermaid
flowchart TD
    Client["Client"] --> Alive["GET /export/alive/{token}"]
    Client --> Ready["GET /export/ready/{token}"]
    Alive --> Middleware["Host gate, token gate, format check,<br/>process-wide rate limiter"]
    Ready --> Middleware
    Middleware --> CacheCheck["Check cached render"]
    CacheCheck -->|Fresh| CachedResponse["Return cached url_list"]
    CacheCheck -->|Expired or missing| Render["Run bounded query for chosen tier"]
    Render --> Truncation["Apply [server].export_max_rows limit"]
    Truncation --> HeaderCalculation["Compute X-Fumox-Export-* headers"]
    HeaderCalculation --> PutCache["Store processed cache entry"]
    PutCache --> SuccessResponse["Return 200 url_list"]
```

[No diagram sources since this diagram shows conceptual request routing rather than mapping one-to-one to a single file's structure]

## Authentication and Token Model

### Capability Token Location

The authentication model is intentionally simple but deliberately opaque to external callers:

- Both endpoints use the same capability token.
- The token appears as a required path parameter: `/export/alive/{token}` and `/export/ready/{token}`.
- There is no Authorization header requirement for these endpoints.
- There is no role-based access control on the public route; authorization means “the presented token matches the stored capability token.”

### Storage and Process Memory

The token is persisted under the metadata key used by the alive-export functionality, with an initialization fallback that generates a new identifier if no row exists yet. On first use, the process loads the token into an in-process read/write-guarded cache. This avoids reading the metadata store on every request.

A rotation operation writes a new value back into persistent storage and replaces the in-process copy, so both the admin interface and the public listener observe the rotated token immediately. A failed token comparison uses constant-time equality so that timing differences cannot hint whether the prefix matched.

| Aspect | Behavior |
|---|---|
| Secret form in memory | Plain readable string after initial load |
| Secret form in database (capability token) | Stored directly in `meta` under the alive-export metadata key, then cached in process |
| Rotation | Writes a fresh identifier to storage and refreshes the process-local cache |
| Failed token result | `404 Not Found`, indistinguishable from an unknown or expired link |
| Unknown or malformed host | Also returns `404 Not Found`, not `403` |
| Internal token lookup failure | `500 Internal Server Error` |

```mermaid
sequenceDiagram
    participant C as "Client"
    participant H as "Export Handler"
    participant T as "TokenCache"
    participant D as "Metadata Store"
    participant R as "Rate Limiter"

    C->>H: GET /export/alive/{presented_token}
    H->>T: current(pool)
    alt First access
        T->>D: Read alive-export token
        D-->>T: Stored token or create one
        T->>T: Save in process-local cache
    end
    T-->>H: Expected token
    H->>H: Constant-time compare expected vs presented
    alt Match
        H->>R: Continue normally
    else Mismatch
        H->>R: Record auth-failure signal
        H-->>C: 404 Not Found
    end
```

**Diagram sources**
- [alive_export.rs:222-246](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L222-L246)
- [alive_export.rs:303-340](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L303-L340)
- [alive_export.rs:252-287](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L252-L287)

**Section sources**
- [alive_export.rs:120-167](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L120-L167)
- [alive_export.rs:252-287](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L252-L287)
- [alive_export.rs:303-340](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L303-L340)

## Request Processing Pipeline

Each export request follows a guarded pipeline. Host validation and token validation happen before any body rendering work begins, which is important: rejection must never reveal whether a known token was used against an unconfigured host or vice versa.

```mermaid
flowchart TD
    Start(["Public listener receives GET"]) --> RateLimit["Process-wide per-IP rate limiter"]
    RateLimit --> HostGate["Validate Host allowlist"]
    HostGate -->|Reject| NotFoundA["404 Not Found<br/>same as unknown token"]
    HostGate --> TokenGate["Load and compare capability token"]
    TokenGate -->|Missing or error| InternalError["500 Internal Server Error"]
    TokenGate -->|Mismatch| NotFoundB["404 Not Found + auth-failure signal"]
    TokenGate --> FormatCheck["Reject ?format="]
    FormatCheck -->|Present| BadRequest["400 Bad Request"]
    FormatCheck --> CacheLookup["Check processed cache"]
    CacheLookup -->|Fresh| RespondCached["Return cached response"]
    CacheLookup -->|Stale or absent| SingleFlight["Single-flight leader render or timeout"]
    SingleFlight --> QueryTier["Query selected proxy tier<br/>with exported row cap"]
    QueryTier --> Serialize["Serialize url_list entries"]
    Serialize --> ComputeHeaders["Set export counters and truncation flags"]
    ComputeHeaders --> ApplyDisposition["Attach download filename if requested"]
    ApplyDisposition --> Respond["200 text/plain url_list"]
```

**Diagram sources**
- [serve.rs:173-207](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L173-L207)
- [alive_export.rs:222-301](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L222-L301)
- [alive_export.rs:425-505](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L425-L505)

### Route Registration

The public router registers the live handlers under `crate::alive_export`:

- `/sub/{id}`
- `/src/{id}`
- `/export/alive/{token}` → `alive_export::serve`
- `/export/ready/{token}` → `alive_export::serve_ready`

All requests entering the public router pass through a common rate-limiting middleware layer before reaching these handlers.

**Section sources**
- [serve.rs:173-207](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L173-L207)
- [serve.rs:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L10)

## Query Parameters and Response Formats

### Supported Parameter

| Parameter | Required | Accepted values | Behavior |
|---|---:|---|---|
| `format` | No | Any | Always rejected with `400 Bad Request`. Export responses are not generic subscriptions where the client picks a serializer. |
| `download` | No | Empty or `1` | Attaches `Content-Disposition` containing a stable filename such as `fumox-alive-{date}.txt` or `fumox-ready-{date}.txt`. |

Other query parameters are ignored; clients should not rely on undocumented keys.

### Response Body

On success:

- Status: `200 OK`.
- Content type: `text/plain; charset=utf-8`.
- Body: Fumox’s `url_list` serialization of one or more proxy rows.
- Optional attachment: When `?download=1`, the body is accompanied by a generated attachment filename based on the tier and UTC date.

The body always contains the URL lines produced by the exporter, preceded by header metadata written once for the whole render. If some rows could not be converted to an entry, they are silently skipped during rendering and recorded elsewhere in telemetry.

### Download Filename Pattern

The attachment name encodes:

1. The fixed `fumox-` prefix.
2. Either `alive` or `ready`.
3. The current UTC calendar date.

For example, a ready export downloaded on November 26, 2026 would typically use a filename like `fumox-ready-2026-11-26.txt`.

**Section sources**
- [alive_export.rs:222-301](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L222-L301)
- [alive_export.rs:356-366](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L356-L366)
- [alive_export.rs:425-505](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L425-L505)

## HTTP Status Codes and Error Responses

| Situation | Status | Meaning and guidance |
|---|---:|---|
| Successful export | `200 OK` | Returns `text/plain; charset=utf-8`. Check headers for truncation and total count information. |
| `Host` header not allowed | `404 Not Found` | Response text is `"link not found"` to avoid distinguishing host misconfiguration from invalid tokens. |
| Invalid or unknown token | `404 Not Found` | Response text is `"link not found"`. This is by design to prevent endpoint enumeration through different statuses. |
| Missing capability token record during processing | `500 Internal Server Error` | Indicates internal state or persistence failure loading the expected token, not a normal client error. |
| Unsupported `?format=` | `400 Bad Request` | Export format is fixed; omit the parameter. |
| Token lookup database error | `500 Internal Server Error` | Same as general internal failure for this path. |
| General render failure | `500 Internal Server Error` | The handler logs the underlying render error and hides implementation details. |
| Overall public rate limit exceeded | `429 Too Many Requests` | Applied by the public listener’s middleware for all registered public endpoints. |

The design deliberately keeps unauthorized access responses looking like not-found responses. This avoids leaking existence signals about specific capability tokens or hosts.

**Section sources**
- [alive_export.rs:222-301](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L222-L301)
- [alive_export.rs:288-340](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L288-L340)

## Cache Behavior and Headers

### Process-Wide Render Freshness Cache

Export responses are written to the application’s shared processed cache with a fixed freshness window. The handler defines `EXPORT_TTL_SECS` using the same freshness-cap value used by subscription endpoints.

Important characteristics:

- Cache key includes the export tier (`alive` or `ready`).
- Only fresh cached entries are served.
- Expired entries trigger re-rendering.
- Stale exports are intentionally not served as backups because a download is a snapshot by definition; serving an old snapshot silently is worse than serving a slower fresh one.
- Multiple simultaneous requests for an expired entry are collapsed behind a single-flighted render claim, with a deadline after which a waiter renders independently rather than waiting forever.

### Response Headers

Successful responses include standard subscription-style headers plus export-specific metadata:

| Header | Meaning |
|---|---|
| `nodes count` | Number of proxy entries serialized into the returned body. |
| `X-Fumox-Export-Total` | Tier size calculated in the same request. |
| `X-Fumox-Export-Truncated` | Set to `true` when the configured row ceiling truncated the list. |
| `Content-Disposition` | Present only when `?download=1`; sets the filename. |

The `X-Fumox-Export-Total` header is especially useful because response-body-only consumers cannot tell from the number of URL lines alone whether they received all proxies or only the first N due to the row ceiling.

### Truncation Notification

If the tier has more rows than `[server].export_max_rows`, the response:

1. Adds the header `X-Fumox-Export-Truncated: true`.
2. Includes the full tier count in `X-Fumox-Export-Total`.
3. Inserts a human-readable truncation notice inside the body indicating the configured limit and suggesting that `[server].export_max_rows` be raised.
4. Records a limited-rate warning so repeated large tiers do not flood logs.

**Section sources**
- [alive_export.rs:368-424](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L368-L424)
- [alive_export.rs:425-532](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L425-L532)

## Rate-Limiting and Host Validation

### Per-IP Rate Limiting

The public router applies its own rate-limiting middleware globally before individual handlers run. Fumox maintains:

- A general public listener rate limiter.
- A stricter rate limiter for authentication failures.

Per-IP identities are derived using trusted proxy configuration, so operators exposing Fumox behind reverse proxies should configure:

- `[server].trust_proxy_ips`: trusted upstream CIDRs.
- `[server].trusted_header`: which header supplies the forwarded client address.

Without this, all traffic may appear to come from the reverse proxy’s IP address and share one budget.

### Authentication Failure Rate Limit

Invalid capability tokens are flagged internally so the middleware can treat them with the stricter `auth_fail_rate_limit`. Clients performing rapid retries after token loss will hit the rate limiter sooner than ordinary successful requests.

### Host Allowlist

Both export endpoints validate the incoming `Host` header against `[server].allowed_hosts`. When the allowlist is non-empty:

- Missing or disallowed `Host` values receive `404 Not Found`.
- The response does not indicate whether the mismatch is caused by the wrong host or the wrong token.
- Repeated mismatches are de-duplicated and logged in bounded windows to avoid log flooding.

The README emphasizes configuring `[server].allowed_hosts` behind a reverse proxy so that exported URLs and attacker-controlled headers remain safe.

```mermaid
graph TB
    Client["Client"] --> PublicRouter["Public Router"]
    PublicRouter --> RateLimitMiddleware["Per-IP Rate Limiter"]
    RateLimitMiddleware --> AliveHandler["Alive Export Handler"]
    RateLimitMiddleware --> ReadyHandler["Ready Export Handler"]
    AliveHandler --> HostAllowlist["Host Allowlist Gate"]
    ReadyHandler --> HostAllowlist
    HostAllowlist --> TokenGate["Capability Token Gate"]
    TokenGate --> DatabasePool["Database Pool"]
    TokenGate --> ProcessCache["Processed Render Cache"]
```

**Diagram sources**
- [serve.rs:173-207](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L173-L207)
- [alive_export.rs:288-340](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L288-L340)

**Section sources**
- [serve.rs:93-151](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L93-L151)
- [serve.rs:173-207](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L173-L207)
- [README.md:72-94](https://github.com/viktor45/fumox/blob/main/README.md#L72-L94)

## Proxy Subset Definitions

The two exports expose disjoint subsets based on proxy health tiers maintained by Fumox’s probing pipeline.

| Endpoint | Tier definition | Approximate meaning |
|---|---|---|
| `/export/alive/{token}` | Alive tier | T1-alive proxies that do not currently belong to the verified ready tier. |
| `/export/ready/{token}` | Ready tier | Proxies whose latest T2 tunnel check succeeded. |

The repository models the tier choice as an internal enum with two variants, so adding new export tiers is compiler-checked and does not fall through to an unspecified path.

Behind the scenes, the export renderers call distinct repository functions:

- Ready export uses the ready-list query and ready-count query.
- Alive export uses the alive-list query and alive-count query.

The broader proxy repository also distinguishes `PROXY_STATUS_ALIVE` and status checks involving both `alive` and `ready`, showing that readiness depends on T2-level verification beyond simple liveness.

**Section sources**
- [alive_export.rs:70-86](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L70-L86)
- [alive_export.rs:455-475](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L455-L475)
- [proxies.rs:100-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L100-L140)
- [proxies.rs:2014-2069](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L2014-L2069)
- [proxies.rs:3062-3115](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3062-L3115)

## Performance Considerations for Large Proxy Sets

### Row Ceiling

The primary safety boundary is `[server].export_max_rows`. This cap is applied at query time rather than filtering all rows into memory afterwards. It bounds both database work and response size.

For large proxy sets:

- Increase `[server].export_max_rows` cautiously when clients expect complete lists.
- Prefer clients that respect `X-Fumox-Export-Truncated`; do not assume a small response necessarily means few proxies.
- Monitor `X-Fumox-Export-Total` to distinguish empty exports from truncated ones.

### Fixed Cache Window

Exports do not derive TTL from a backing source, so they use the shared render-freshness cap. This means:

- Short bursts of concurrent downloads collapse onto one render through the inline-render claim mechanism.
- After the window expires, requests may need to rebuild the export.
- A wedged leader render is abandoned after its internal deadline, allowing another worker to render itself instead of holding open indefinitely.

### Database Pressure

When both alive and ready endpoints are exercised simultaneously or repeatedly:

- Each tier has its own processed-cache entry.
- Both still execute a bounded database query on cache miss.
- The pool caps how many distinct concurrent renders can occur.
- Disjoint tiers mean healthy queries and ready queries can overlap safely within pool limits.

### Serialization Cost

The render loop converts each selected database row into a serializable proxy entry. Malformed rows are skipped rather than failing the entire export, but a very high skip ratio should be investigated in deployment logs because it indicates degraded data in the proxy table.

**Section sources**
- [alive_export.rs:23-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L23-L40)
- [alive_export.rs:368-424](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L368-L424)
- [alive_export.rs:425-532](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L425-L532)
- [alive_export.rs:507-532](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L507-L532)

## Token Rotation Guidance

Rotation is designed for operational use cases where a capability token may have been exposed in logs, bookmarks, analytics, or client-side configurations.

### How Rotation Works

1. The operator rotates the token through the supported administrative workflow.
2. The new token is persisted to the alive-export metadata key.
3. The in-process token cache is refreshed with the new value.
4. Both `/export/alive/{token}` and `/export/ready/{token}` immediately stop accepting the old token.

Because the admin panel and the public service share the same `ExportState`, a rotation cannot leave only one side updated.

### Operational Best Practices

- Rotate only when you suspect exposure or regularly according to your secret management policy.
- Update all consuming systems simultaneously because the old link dies immediately.
- Treat `404 Not Found` from either export endpoint as a strong signal that the link has changed.
- Do not rotate merely because an ordinary request is slow; that is more likely a cache, rate-limit, or database issue.
- Avoid placing capability tokens in broad-access locations (application analytics, unsecured logs, browser history) unless those locations are protected.
- Keep the public listener behind a reverse proxy with appropriate TLS termination and host validation.

### Rotation Flow

```mermaid
flowchart TD
    Operator["Operator or automation"] --> AdminPanel["Admin Panel"]
    AdminPanel --> Rotate["Generate new capability token"]
    Rotate --> Persist["Write to alive-export metadata row"]
    Persist --> Refresh["Update process-local token cache"]
    Refresh --> OldLinks["Old /export/alive and /export/ready links fail with 404"]
    Rotate --> UpdateClients["Update all consumer configurations"]
    UpdateClients --> NewLinks["New links become accepted"]
```

**Diagram sources**
- [alive_export.rs:120-167](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L120-L167)
- [alive_export.rs:134-167](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L134-L167)

**Section sources**
- [alive_export.rs:5-22](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L5-L22)
- [alive_export.rs:120-167](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L120-L167)
- [alive_export.rs:134-167](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L134-L167)

## Client Examples

### Basic Curl Usage

Replace `<host>`, `<scheme>`, and `<token>` with actual values:

```bash
curl --fail-with-body \
  -H "Host: <host>" \
  "<scheme>://<host>/export/alive/<token>"
```

This requests the alive export with the correct `Host` header expected by the host allowlist.

### Downloading as Attachment

```bash
curl --fail-with-body \
  -o fumox-ready-$(date +%Y-%m-%d).txt \
  -H "Host: <host>" \
  "<scheme>://<host>/export/ready/<token>?download=1"
```

The `-o` flag saves the attached file locally using a date-based filename matching what the server would propose.

### Validating Total Count Before Reading Full Body

Clients that support HTTP inspection should:

1. Fetch headers first.
2. Inspect `X-Fumox-Export-Total` and `X-Fumox-Export-Truncated`.
3. Decide whether to proceed or report truncation to the operator.
4. Read the full body only after confirming it meets capacity requirements.

```bash
curl -sS --include \
  -H "Host: <host>" \
  "<scheme>://<host>/export/ready/<token>" | head
```

Inspect the resulting headers for `X-Fumox-Export-Total` and whether truncation is reported.

### Error Cases

**Missing token:**

```bash
curl --fail-with-body \
  -H "Host: <host>" \
  "<scheme>://<host>/export/alive/"
```

Expected behavior: a `404 Not Found` response.

**Wrong token:**

```bash
curl --fail-with-body \
  -H "Host: <host>" \
  "<scheme>://<host>/export/ready/bad-token"
```

Expected behavior: a `404 Not Found` response, treated as an auth failure for rate-limit purposes.

**Unsupported format:**

```bash
curl --fail-with-body \
  -H "Host: <host>" \
  "<scheme>://<host>/export/alive/<token>?format=json"
```

Expected behavior: `400 Bad Request` with an explanation that the export is always a plain `url_list`.

**Unknown or stale capability token after rotation:**

After rotation, repeat the previous calls using the new token propagated to clients. An old token produces the same `404 Not Found` used for unknown tokens.

**Section sources**
- [alive_export.rs:222-301](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L222-L301)
- [alive_export.rs:356-366](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L356-L366)
- [alive_export.rs:425-505](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L425-L505)

## Implementation References

| Topic | File and location |
|---|---|
| Public route registration | `crates/fumox-server/src/serve.rs` |
| `AppState` wiring for export listeners | `crates/fumox-server/src/serve.rs` |
| Public rate-limiter types and construction | `crates/fumox-server/src/serve.rs` |
| Live export handler | `crates/fumox-server/src/alive_export.rs` |
| Verified-ready export handler | `crates/fumox-server/src/alive_export.rs` |
| Capability token persistence and rotation | `crates/fumox-server/src/alive_export.rs` |
| Process-local token cache | `crates/fumox-server/src/alive_export.rs` |
| Export freshness TTL and render caching | `crates/fumox-server/src/alive_export.rs` |
| Export truncation and metadata headers | `crates/fumox-server/src/alive_export.rs` |
| Repository proxy read queries | `crates/fumox-core/src/repo/proxies.rs` |
| Proxy row model and lifecycle fields | `crates/fumox-core/src/repo/proxies.rs` |
| Public endpoint overview | `crates/fumox-server/src/serve.rs` |
| Deployment security and host configuration advice | `README.md` |

**Section sources**
- [serve.rs:1-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L55)
- [serve.rs:93-151](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L93-L151)
- [serve.rs:173-207](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L173-L207)
- [alive_export.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L1-L40)
- [alive_export.rs:120-167](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L120-L167)
- [alive_export.rs:222-340](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L222-L340)
- [alive_export.rs:425-532](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L425-L532)
- [proxies.rs:100-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L100-L140)
- [proxies.rs:2014-2069](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L2014-L2069)
- [README.md:72-94](https://github.com/viktor45/fumox/blob/main/README.md#L72-L94)