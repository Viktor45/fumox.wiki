# Request Conventions, Rate Limiting, Errors, and Status Codes

<cite>
**Referenced Files in This Document**   
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [security.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/security.rs)
- [host_gate.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/host_gate.rs)
- [alive_export.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs)
- [config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [auth.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs)
</cite>

## Table of Contents

1. [Introduction](#introduction)
2. [Public API Surface](#public-api-surface)
3. [Request Conventions](#request-conventions)
4. [Host Allowlisting and Trusted Client IPs](#host-allowlisting-and-trusted-client-ips)
5. [Rate Limiting](#rate-limiting)
6. [Authentication Models](#authentication-models)
7. [Error Reference](#error-reference)
8. [Robust Client Behavior](#robust-client-behavior)
9. [Command-Line Examples](#command-line-examples)
10. [Appendix: Configuration Mapping](#appendix-configuration-mapping)

## Introduction

Fumox exposes three HTTP concerns:

| Concern | Listener | Purpose |
|---|---|---|
| Public subscriptions and exports | `[server].bind` | Profiles (`/sub`), sources (`/src`), alive/ready exports (`/export/*`), and liveness checks (`/healthz`) |
| Admin panel | `[admin].bind` | Login, settings, profiles, proxies, sources, logs, probes, import/export, pipeline editor |
| Health probe (CLI-only) | Same as server bind | Container health-check command that verifies `/healthz` and exits without side effects before migrations run |

The public listener is intended for unauthenticated subscription consumers and capability-token consumers. The admin listener handles signed-in operators and must be restricted to trusted infrastructure, typically loopback or an internal proxy.

**Section sources**
- [main.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L120)
- [README.md:1-122](https://github.com/viktor45/fumox/blob/main/README.md#L1-L122)

## Public API Surface

The public router mounts the following routes:

| Method | URL Pattern | Authentication | Response Content | Primary Purpose |
|---|---|---|---|---|
| `GET` | `/sub/{id}` | Access token via path segment | Profile-formatted subscription | Render a profile's filtered proxy list |
| `GET` | `/src/{id}` | Access token via path segment | Source-formatted representation | Return source configuration / metadata |
| `GET` | `/export/alive/{token}` | Capability token via path segment | url_list subset of currently alive proxies | Stable download link for operational use |
| `GET` | `/export/ready/{token}` | Capability token via path segment | url_list subset of verified-ready proxies | Stable download link for operational use |
| `GET` | `/healthz` | None | Simple OK/Unhealthy payload | Liveness readiness probe |

```mermaid
flowchart TD
  A["Client"] --> B["Public listener: /sub/{id}"]
  A --> C["Public listener: /src/{id}"]
  A --> D["Public listener: /export/alive/{token}"]
  A --> E["Public listener: /export/ready/{token}"]
  A --> F["Public listener: /healthz"]
  G["Admin operator"] --> H["Admin listener: /admin/*"]
  I["Container orchestrator"] --> F
```

**Diagram sources**
- [serve.rs:171-203](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L171-L203)
- [alive_export.rs:1-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L1-L55)

### Subscription vs. Form Content Types

- Subscriptions under `/sub`, `/src`, and `/export/*` are request-driven data endpoints that read access tokens from URL paths; they do not consume form bodies.
- The admin panel submits state through HTML forms encoded as `application/x-www-form-urlencoded`.
- Error responses produced by middleware and error pages generally use `text/plain; charset=utf-8`; rendered HTML pages use `text/html; charset=utf-8`; capability-export links return application-specific content types declared by their renderers.

**Section sources**
- [serve.rs:1-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L15)
- [auth.rs:200-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L200-L220)
- [alive_export.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L1-L40)

## Request Conventions

### Shared Rules

| Rule | Public API |
|---|---|
| Methods | All documented endpoints use `GET`. POST is reserved for the admin login and admin mutation endpoints. |
| Secret location | `/sub` uses a path-based access token; `/export/*` uses a process-scoped capability token; neither endpoint uses cookies, query strings, or authorization headers. |
| Subscription format | Must come from the linked profile definition. Query parameters that select a different renderer are rejected. |
| Rate limiting | Every request counts against the public window; failed secret checks additionally count against the stricter auth-failure window. |
| Host validation | Applied if `[server].allowed_hosts` is configured. |
| Time-sensitive headers | Use `If-None-Match` / cache keys where applicable; stale subscriptions are indicated by `X-Fumox-Stale`. |
| 4xx handling | Treat as client-side failures; do not retry indefinitely. Investigate secrets, hosts, and input instead. |
| 429 handling | Wait at least `Retry-After` seconds before retrying; apply backoff for repeated failures. |
| 503 on public `/healthz` | Usually means database/migration/service problems; inspect logs and status rather than immediately retried without backoff. |

```mermaid
flowchart TD
  Start["Incoming GET request"] --> GateHost["Host allowlist<br/>optional gate"]
  GateHost --> KeyedIP["Resolve per-IP key:<br/>peer IP, XFF, Forwarded, trusted CIDRs"]
  KeyedIP --> IncAll["Count against public window<br/>[server].rate_limit"]
  IncAll --> Route["Match /sub, /src, /export, /healthz"]
  Route --> SecretOk{"Secret valid?"}
  SecretOk -->|No| FailAuth["Log failure<br/>count auth-failure window"]
  AuthFailExhausted{"Auth window exhausted?"}
  FailAuth --> AuthFailExhausted
  SecretOk --> Process["Render profile / source / export / health response"]
  AuthFailExhausted --> TooMany["429 + Retry-After"]
  Success["200 or other success"] --> End["Respond"]
```

**Diagram sources**
- [serve.rs:263-333](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L263-L333)
- [security.rs:120-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/security.rs#L120-L200)

**Section sources**
- [serve.rs:171-203](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L171-L203)
- [serve.rs:263-333](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L263-L333)

## Host Allowlisting and Trusted Client IPs

### Host Allowlisting

When `[server].allowed_hosts` contains entries, the host header is canonicalized and validated before normal processing. Entries accept:

- Lowercase domain names with optional trailing dot
- IPv4 literals
- Bracketed IPv6 literals
- A bare host may optionally include one colon followed by a port number; ports are ignored when matching

Rejected cases include a missing host header (when a non-empty allowlist is configured), malformed values such as those containing `@`, non-ASCII bytes, or malformed bracketed IPv6 addresses. Empty `[server].allowed_hosts` accepts all hosts.

This setting protects:

- Public-host routing behavior
- Links returned by the alive/ready exports
- Admin panel URLs derived from the Host header

```mermaid
flowchart TD
  A["Host header"] --> B["Extract raw value"]
  B --> Valid{"Readable as UTF-8?"}
  Valid -->|No| Malformed["Malformed rejection"]
  Valid -->|Yes| Normalize["Lowercase, strip port, normalize brackets,<br/>strip single trailing dot"]
  Normalize --> CheckEmpty["Empty after normalization?"]
  CheckEmpty -->|Yes| Missing["Missing rejection"]
  CheckEmpty -->|No| Allowlist{"Allowed hosts empty?"}
  Allowlist -->|Yes| Pass["Allow"]
  Allowlist -->|No| Match["Compare against allowlist"]
  Match -->|Hit| Pass
  Match -->|Miss| NotAllowed["Not allowed"]
```

**Diagram sources**
- [host_gate.rs:48-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/host_gate.rs#L48-L120)
- [host_gate.rs:160-240](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/host_gate.rs#L160-L240)

**Section sources**
- [host_gate.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/host_gate.rs#L1-L80)
- [host_gate.rs:160-340](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/host_gate.rs#L160-L340)

### Trusted Forward Headers and Client-Key Resolution

The client-key algorithm evaluates these gates in order:

1. `[server].trust_proxy_header` equals `none` → peer address is the client.
2. `[server].trust_proxy_ips` is empty → forwarded headers are never trusted.
3. The TCP peer is not inside any CIDR listed in `[server].trust_proxy_ips` → peer address is the client.
4. `xff` → walk `X-Forwarded-For` right-to-left; stop at the first non-trusted IP.
5. `forwarded` → walk RFC 7239 `Forwarded: for=` right-to-left.
6. `both` → both walks must agree, otherwise fall back to the peer.

Conflicting or opaque entries such as `for=_hidden` or `for=unknown` degrade the key rather than expose them. When degradation occurs behind a trusted peer, the log warns that every client behind that peer shares one rate-limit bucket.

| Setting | Effect |
|---|---|
| `[server].trusted_header` | Also called `TrustedHeader` in code; accepts `none`, `xff`, `forwarded`, or `both` |
| `[server].trust_proxy_ips` | CIDR blocks whose peer is trusted to set the headers |
| Default | Peer address only, preventing clients from changing their own rate-limit identity |

```mermaid
flowchart TD
  Start["Peer socket + headers"] --> HeaderMode{"Trusted header mode"}
  HeaderMode -->|none| Peer["Use peer IP"]
  Start --> ProxyCheck{"Peer in trust CIDRs?"}
  ProxyCheck -->|No| Peer
  ProxyCheck -->|Yes| Mode{"xff, forwarded, or both"}
  Mode --> XFF["Walk X-Forwarded-For right-to-left"]
  Mode --> Fwd["Walk Forwarded: for= right-to-left"]
  Mode --> Both["Both must agree"]
  XFF --> Result{"Client IP found?"}
  Fwd --> Result
  Both --> Result
  Result -->|Yes| Key["Per-IP client key"]
  Result -->|No| Fallback["Use peer; warn about shared bucket"]
  Peer --> End["Key selected"]
  Key --> End
  Fallback --> End
```

**Diagram sources**
- [security.rs:120-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/security.rs#L120-L200)
- [security.rs:200-340](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/security.rs#L200-L340)

**Section sources**
- [security.rs:120-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/security.rs#L120-L200)
- [security.rs:200-360](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/security.rs#L200-L360)
- [config.rs:772-846](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L772-L846)

## Rate Limiting

There are two distinct fixed-window rate limiters on the public listener, plus separate limiter sets for the admin panel.

### Public Listener Rate Limits

| Window | Scope | Trigger | Response | Notes |
|---|---|---|---|---|
| Public requests | Per IP across `/sub`, `/src`, `/export/*` | Every request | `429` when exceeded | Configured by `[server].rate_limit` |
| Authentication failures | Per IP, stricter | Failed access-token or capability check that produces `403` | `429` when exceeded | Configured by `[server].auth_fail_rate_limit` |

Both windows are implemented as fixed windows backed by an in-memory LRU-key cache. Keys expire with the window duration. The `Retry-After` header is an integer count of seconds remaining until the window deadline; it is always at least one second so rapid retries do not spin on the same timestamp.

Only successful `200` responses are cached in the rendering layer; failed responses are not cached, so repeated failures can still trigger rate-limit counters independently of response caching.

```mermaid
flowchart TD
  Req["Public request"] --> CountAll["Public counter increments"]
  CountAll --> Within{"Under public limit?"}
  Within -->|No| Public429["429: public window"]
  Within -->|Yes| SecretCheck{"Access/capability token valid?"}
  SecretCheck -->|No| FailCounter["Auth-failure counter increments"]
  FailCounter --> UnderFail{"Under auth-fail limit?"}
  UnderFail -->|No| Strict429["429: auth-failure window"]
  UnderFail -->|Yes| NormalPath["Return 403 or continue processing"]
  SecretCheck -->|Yes| Respond["Return successful response"]
```

**Diagram sources**
- [serve.rs:120-170](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L120-L170)
- [serve.rs:263-333](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L263-L333)

**Section sources**
- [serve.rs:120-170](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L120-L170)
- [serve.rs:263-333](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L263-L333)
- [security.rs:452-614](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/security.rs#L452-L614)
- [config.rs:819-868](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L819-L868)

### Admin Panel Rate Limits

The admin panel has its own layered limits:

| Endpoint group | Limiter | Description |
|---|---|---|
| `POST /admin/login` | Hard login rate limit | Brute-force protection for the administrator sign-in secret |
| All other admin operations | Soft admin rate limit | Per-IP ceiling for general administrative use |
| `/admin/static/*` assets | Exempt | Prevents CSS/HTMX asset fetching from consuming the operator’s sessionful quota |

Cross-site requests are explicitly rejected without counting against these windows, because unauthenticated cross-site traffic should not exhaust the operator’s legitimate per-IP budget.

Every `429` response from the admin panel carries `Retry-After`, indicating seconds until the window closes.

**Section sources**
- [auth.rs:352-445](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L352-L445)
- [config.rs:1251-1285](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1251-L1285)

## Authentication Models

The system deliberately separates two authentication mechanisms.

### Admin Panel Authentication

| Mechanism | Detail |
|---|---|
| Secret | Operator-supplied `[admin].token`, compared constant-time |
| Session cookie name | `fumox_session` |
| Cookie construction | HMAC-SHA-256 over `{version}.{expires}` |
| Version tag | `v2`, with a pre-transition legacy shape accepted during upgrade |
| Token binding | The HMAC key is derived from the live `[admin].token` |
| Revocation epoch | Persisted counter mixed into the effective session key; bumped on logout and token rotation |
| CSRF protection | `_csrf` form field derived deterministically from a CSRF key and the current session cookie value |
| Cookie attributes | Path `/admin`, `HttpOnly`, `SameSite=Lax`, `Max-Age`, optional `Secure` controlled by `[admin].secure_cookies` |
| Max body size for CSRF inspection | `1 << 20` bytes (1 MiB) |
| Same-origin behavior | Prefers `Sec-Fetch-Site`; falls back to `Origin` vs. `Host` comparison for older clients |
| Session TTL | Configurable; default defined in admin configuration |

Login flow:

```mermaid
sequenceDiagram
  participant Op as "Operator browser"
  participant Admin as "Admin listener"
  participant DB as "Database meta store"

  Op->>Admin: POST /admin/login {token, _csrf}
  Admin->>DB: Read current session epoch
  DB-->>Admin: epoch or error
  Admin->>Admin: Validate token and form
  alt Successful
    Admin->>Admin: Derive session key + MAC
    Admin-->>Op: 303 + Set-Cookie: fumox_session
    Admin->>DB: Increment revocation epoch on logout/token rotation
  else Wrong token
    Admin-->>Op: 422 + login form with error
    Admin->>Admin: Record failed attempt in login limiter
  end
```

**Diagram sources**
- [auth.rs:680-780](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L680-L780)
- [auth.rs:840-920](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L840-L920)

#### Admin Authentication Failure Cases

| Situation | Typical outcome |
|---|---|
| Empty or placeholder admin token | Panel remains disabled |
| No session cookie | Redirect to `/admin/login` |
| Expired or tampered session cookie | Redirect to login |
| Epoch cannot be read | `503 Service Unavailable` because revocation state is unavailable |
| CSRF mismatch on POST | `403 Forbidden`; HTMX requests receive `HX-Redirect` to `/admin/login` |
| Body exceeds CSRF buffer | `400 Bad Request` |
| Cross-site context positively detected | `403 Forbidden` without counting the limiter |

**Section sources**
- [auth.rs:1-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L1-L160)
- [auth.rs:200-280](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L200-L280)
- [auth.rs:352-445](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L352-L445)
- [auth.rs:680-780](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L680-L780)
- [auth.rs:840-920](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L840-L920)

### Public Secret Validation

| Endpoint | Secret type | Where supplied | Rotation effect |
|---|---|---|---|
| `/sub/{access_token}` | Profile access token | URL path | Invalidates the old token immediately |
| `/src/{access_token}` | Source access token | URL path | Invalidates the old token immediately |
| `/export/alive/{capability_token}` | Capability token | URL path | Stored in `meta` and in-process memory; rotation invalidates both alive and ready links at once |
| `/export/ready/{capability_token}` | Capability token | URL path | Same lifetime and rotation semantics as alive |

Export capability tokens are generated on first startup, persisted under a known `meta` key, and kept in process memory so public endpoints avoid a per-request database read. Only the admin interface rotates them. Public endpoints do not use session cookies or CSRF tokens.

Comparison across both public and admin boundaries goes through a constant-time equality helper, including cookie verification and CSRF validation.

**Section sources**
- [alive_export.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L1-L120)
- [security.rs:13-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/security.rs#L13-L25)

## Error Reference

The table below maps HTTP status codes to observable outcomes across the documented APIs.

| Status Code | Public Subscriptions and Exports | Admin Panel | Guidance |
|---|---|---|---|
| `200 OK` | Profile or source fetched successfully | Page rendered or plain operation succeeded | Refresh the next cycle according to the response’s freshness hints or `profile-update-interval` |
| `201 Created` | Not a public endpoint response | May represent creation mutations | Inspect location and response body semantics |
| `301/302/303 Found` | Rare; mostly redirects or refresh indicators | Used for authenticated redirects, login submit, and logout | Follow redirect and resubmit cookies; do not attach admin cookies to unauthenticated calls unless expected |
| `400 Bad Request` | Malformed request inputs, too-large admin POST bodies reaching CSRF middleware | Malformed inputs or body too large while CSRF-inspecting the request | Correct request syntax, headers, or body size |
| `403 Forbidden` | Secret provided but unauthorized (bad access token, bad capability token, Host rejected, cross-site admin request) | CSRF validation failure or positive cross-site signal | Verify credentials, capabilities, cookie validity, and originating origin |
| `404 Not Found` | Resource not present or wrong path | Disabled panel route or nonexistent resource | Check URL, path segments, and whether the admin listener is enabled |
| `408 Request Timeout` | Upstream timeout treated as recoverable in fetcher classification | N/A upstream-oriented | Retries may apply depending on calling layer |
| `413 Payload Too Large` | Very large uploads reaching router-wide or middleware limits | Router-wide limit applies to admin POST bodies | Reduce form or upload size |
| `429 Too Many Requests` | Public window or auth-failure window exhausted; also admin login/general admin exhaustion | Exhausted login or general admin window | Respect `Retry-After`; back off; fix root cause rather than retrying blindly |
| `500 Internal Server Error` | Internal service failure | Internal panel or database failure | Do not retry automatically; investigate server logs |
| `503 Service Unavailable` | Liveness indicates the service is unhealthy, typically database or initialization problems | Epoch unavailable or database-backed session revocation cannot proceed | Inspect database health and startup logs before retrying repeatedly |

### Status Flow Summary

```mermaid
flowchart TD
  A["Response status"] --> B{"Success?"}
  B -->|Yes| OK["Proceed normally"]
  B -->|No| Kind{"Category"}
  Kind -->|Client| C4["4xx: correct input / secret / host"]
  Kind -->|Rate| C429["429: wait Retry-After"]
  Kind -->|Server| D5["5xx: inspect health and logs"]
  C4 --> Action4["Do not auto-retry aggressively"]
  C429 --> Backoff["Back off exponentially and respect Retry-After"]
  D5 --> Health["Check /healthz and logs"]
```

**Diagram sources**
- [serve.rs:263-333](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L263-L333)
- [auth.rs:352-445](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L352-L445)

**Section sources**
- [serve.rs:263-333](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L263-L333)
- [auth.rs:352-445](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L352-L445)
- [alive_export.rs:352-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/alive_export.rs#L352-L420)

## Robust Client Behavior

### Public Subscription Consumers

| Requirement | Reason |
|---|---|
| Treat `403` on `/sub`/`/src` as a credential problem, not a transient backend failure | A bad access token is authoritative |
| Cache only successful renders; treat `X-Fumox-Stale: true` as usable but potentially outdated | Stale snapshots preserve connectivity while sources fail |
| Obey `profile-update-interval` in rendered metadata | Controls how often the producer expects downstream caches to refresh |
| Apply exponential backoff after `429` | Protects against amplifying bursts |
| Never retry arbitrary `4xx` forever | They usually mean incorrect secrets, hosts, or malformed requests |
| Stop retrying unsuccessful capability-token downloads after a small bounded number | Export endpoints serve stable links until rotated or misconfigured |
| Revalidate sessions after admin-initiated rotation | Public capability tokens rotate outside the browser session; operators should update saved export links |

Stale subscription guidance:

- `X-Fumox-Stale: true` signals a stored snapshot was served because of recoverable network issues, HTTP server errors from upstream sources, storage errors, or age gaps relative to feeds.
- The response body remains syntactically valid subscription content; it may just lack the newest proxies.
- Clients should continue honoring the interval hint and re-fetching later rather than interpreting staleness as a hard failure.

### Admin Panel Operators

| Scenario | Expected Behavior | Required Action |
|---|---|---|
| Login succeeds but later returns `403` | Session expired, rotated token, epoch bump, or CSRF mismatch | Reload the page and reauthenticate; obtain a fresh CSRF token from the new session |
| Logout does not appear fully effective | Epoch bump failed to persist; a copied cookie may survive | Log out again, invalidate copies, or rotate the admin token |
| `503` after login attempts | Database epoch store is unreachable | Restore the database before expecting reliable sessions |
| `429` on admin endpoints | Per-IP budget exhausted | Wait `Retry-After`; reduce automation concurrency behind shared NAT IPs |
| Persistent `403` with CSRF warning after rotation | Saved form submission used the old CSRF-derived session token | Reopen the admin page |

### Backoff Strategy Recommendation

A practical client loop should combine several safeguards:

1. Immediate retry only after network-class failures.
2. On `429`, wait at least the `Retry-After` value.
3. After multiple `429`s, multiply the wait with exponential backoff and a jitter cap.
4. Cap the maximum backoff to avoid indefinite suspension.
5. Do not retry unlimited `4xx` responses.
6. Refresh admin sessions after receiving redirects to login.
7. Update exported capability tokens when the operator rotates them from the admin UI.

**Section sources**
- [serve.rs:1-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L15)
- [serve.rs:1174-1248](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1174-L1248)
- [security.rs:320-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/security.rs#L320-L420)
- [auth.rs:352-445](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L352-L445)
- [auth.rs:840-920](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L840-L920)

## Command-Line Examples

### Basic Subscription Request

```bash
curl -i \
  --header "Host: fumox.example.com" \
  "https://fumox.example.com/sub/your-access-token"
```

- Replace `https://fumox.example.com` with the public listener and TLS endpoint.
- Keep `Host` aligned with the configured allowed host.
- Put the profile or source token directly in the path.
- Expect either a formatted subscription response or a 403 when the token is invalid.

### Health Probe

```bash
curl -i "https://fumox.example.com/healthz"
```

- Intended for container orchestrators and load balancers.
- Placed outside the public rate-limit layer so a healthy instance does not falsely restart when its subscription endpoints are throttled.

### Handling 429

```bash
curl -i \
  --header "User-Agent: my-client/1.0" \
  "https://fumox.example.com/sub/valid-token"
```

Example server behavior on the next call within the same exhausted window:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: text/plain; charset=utf-8
Retry-After: 45

Too many requests
```

Wait at least 45 seconds, then retry with backoff.

### Admin Login

```bash
curl -i -X POST \
  --cookie-jar tmp-cookies.txt \
  --data-urlencode "token=YOUR_ADMIN_TOKEN" \
  --data-urlencode "_csrf=FILL_FROM_PAGE" \
  "https://fumox.example.com/admin/login"
```

- Send this only from the admin panel UI or a strictly controlled automation account.
- Always preserve the `fumox_session` cookie returned on successful login.
- If redirected to login after rotating the admin token, authenticate again.

### Reading Administrative Responses Safely

```bash
curl -i \
  --cookie tmp-cookies.txt \
  "https://fumox.example.com/admin/settings"
```

- A missing session results in a redirect to `/admin/login`.
- An HTMX request may receive an `HX-Redirect` header instead of a full redirect.
- CSRF-protected POSTs require the `_csrf` hidden form value bound to the current session cookie.

**Section sources**
- [serve.rs:171-203](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L171-L203)
- [serve.rs:1762-1770](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1762-L1770)
- [auth.rs:680-780](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L680-L780)
- [auth.rs:200-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L200-L220)

## Appendix: Configuration Mapping

| Runtime concern | Configuration path | Meaning |
|---|---|---|
| Public per-IP limit | `[server].rate_limit.limit` | Maximum requests per IP window for `/sub`, `/src`, `/export/*` |
| Public per-IP window duration | `[server].rate_limit.window` | Fixed time span of one public rate limit |
| Auth-failure limit | `[server].auth_fail_rate_limit.limit` | Stricter per-IP window for failed access-token or capability checks |
| Auth-failure window duration | `[server].auth_fail_rate_limit.window` | Duration of one auth-failure rate limit |
| Public trusted-forward declaration | `[server].trusted_header` | Which forwarding header the trusted proxy writes |
| Public proxy CIDRs | `[server].trust_proxy_ips` | Reverse proxies authorized to set forwarded client IPs |
| Public host allowlist | `[server].allowed_hosts` | Allowed Host names/IPs for public listener |
| Export row ceiling | `[server].export_max_rows` | Row limit applied to alive/ready export queries |
| Admin per-IP limit | `[admin].rate_limit.limit` | General admin panel ceiling |
| Admin login limit | `[admin].login_rate_limit.limit` | Hard limit for `POST /admin/login` |
| Admin trusted-forward declaration | `[admin].trusted_header` | Which forwarded header admin trusts |
| Admin proxy CIDRs | `[admin].trust_proxy_ips` | Proxies allowed to write admin client IPs |
| Admin host allowlist | `[admin].allowed_hosts` | Allowed Host names/IPs for admin listener |
| Admin secure cookies | `[admin].secure_cookies` | Enable `Secure` flag only when HTTPS terminates before the admin listener |

Environment-variable conventions:

- Configuration is loaded from `config/app.toml` by default.
- It can be overridden by the `--config` CLI argument or `FUMOX_CONFIG`.
- Environment variables use the `FUMOX_` prefix, with `__` separating sections and keys, e.g. `FUMOX_SERVER__RATE_LIMIT__LIMIT`.
- List-valued environment entries use JSON-array syntax, not comma-separated strings.

**Section sources**
- [config.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L60)
- [config.rs:819-868](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L819-L868)
- [config.rs:1251-1285](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1251-L1285)
- [README.md:1-122](https://github.com/viktor45/fumox/blob/main/README.md#L1-L122)