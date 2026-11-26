# Admin Panel and Authentication

<cite>
**Referenced Files in This Document **
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs)
- [auth.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs)
- [security.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/security.rs)
- [flash.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/flash.rs)
- [i18n.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/i18n.rs)
- [theme.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/theme.rs)
- [presentation.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/presentation.rs)
- [en.toml](https://github.com/viktor45/fumox/blob/main/locales/en.toml)
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Navigation and Admin Screens](#navigation-and-admin-screens)
7. [Security Best Practices](#security-best-practices)
8. [Session Management](#session-management)
9. [Internationalization and Theme Support](#internationalization-and-theme-support)
10. [Flash Messages](#flash-messages)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Operational Audit Notes](#operational-audit-notes)
13. [Conclusion](#conclusion)

## Introduction
The Fumox admin panel is a server-side-rendered administrative interface served on its own listener under `/admin`. It provides password-based login using the admin access token, CSRF protection for write operations, per-IP rate limiting, security-hardened HTTP headers, language selection, day/night theme choice, flash notifications, and read-only or mutating administration screens for sources, profiles, proxies, probes, logs, settings, import/export, and live event streams.

New users should:
1. Start Fumox and set `[admin].token`, or use the environment variable `FUMOX_ADMIN__TOKEN`.
2. Open the admin panel at the configured loopback address (by default `http://127.0.0.1:8081/admin`).
3. Enter the token from the active configuration on the sign-in page.
4. Configure trusted proxy addresses and host allowlists when placing the panel behind a reverse proxy.
5. Treat every export file, session cookie, and admin endpoint as sensitive administrative material.

**Section sources**
- [README.md:13-35](https://github.com/viktor45/fumox/blob/main/README.md#L13-L35)
- [README.md:75-115](https://github.com/viktor45/fumox/blob/main/README.md#L75-L115)
- [main.rs:176-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L176-L210)

## Project Structure
The admin system lives in the server crate under `crates/fumox-server/src/admin`. The process starts through `main.rs`, constructs shared state, builds public and admin routers, then runs listeners. The admin router is active only when the admin token is non-empty and admin is enabled; otherwise it binds but responds with no matching routes.

```mermaid
flowchart TD
    Entry["Server startup<br/>main.rs"] --> Bootstrap["Load config,<br/>connect database,<br/>run migrations"]
    Bootstrap --> PublicApp["Build public subscription app<br/>serve.rs"]
    Bootstrap --> AdminRouter{"Admin enabled?"}
    AdminRouter -->|No| DisabledPanel["Admin router exists<br/>but answers 404"]
    AdminRouter -->|Yes| AdminState["Create AdminState<br/>shared dependencies"]
    AdminState --> BuildRouter["Build /admin router<br/>middleware + handlers"]
    RunListeners["Bind listeners:<br/>public + admin"] --> PublicApp
    RunListeners --> BuildRouter
```

**Diagram sources**
- [main.rs:119-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L119-L210)
- [main.rs:210-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L210-L350)
- [mod.rs:736-772](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L736-L772)

The top-level organization is:

| Area | Responsibility |
|---|---|
| `admin/mod.rs` | Shared state, routing, middleware pipeline, helper cookies, host allowlist enforcement, source/profile/proxy/journal/settings/pipeline/import/export route registration |
| `admin/auth.rs` | Session cookie lifecycle, HMAC-signed values, revocation epoch, CSRF token derivation, cross-site checks, per-IP rate limiting, authentication guard |
| `admin/security.rs` | Clickjacking, MIME sniffing, referrer policy, Content-Security-Policy, and default cache control for responses |
| `admin/flash.rs` | In-process one-shot toast store keyed by session value |
| `admin/i18n.rs` | Language catalog loading, fallbacks, cookie-based language selection |
| `admin/theme.rs` | Day/night/auto theme enumeration, cookie persistence, setting handler |
| `admin/presentation.rs` | UI formatting helpers and localized labels for status, error class, timestamps, probe kinds |
| `handlers/*` | Page and action handlers attached to the registered routes |
| `templates/*` | Askama HTML templates including dashboard, login, profile and source forms, list views, probes, logs, settings, and layout files |
| `static/*` | Vendor CSS and JavaScript bundled without a separate build step |

**Section sources**
- [mod.rs:1-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L1-L55)
- [mod.rs:736-772](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L736-L772)
- [security.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/security.rs#L1-L45)
- [flash.rs:1-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/flash.rs#L1-L50)

## Core Components
### Admin State
`AdminState` aggregates all shared resources used by admin handlers: database pool, caches, Geo resolver, scheduler events, fetcher, rate limiters, locale registry, live configuration snapshot, session key derivation, CSRF key derivation, host allowlist, export token cache, journal count cache, and the flash message store.

Important fields include:

| Field or accessor | Meaning |
|---|---|
| `login_limiter` | Per-IP rate limiter for `/admin/login` POST |
| `admin_limiter` | Per-IP rate limiter for other admin paths |
| `trusted_cidrs` | Trusted reverse-proxy CIDRs honored for forwarded client IP |
| `trusted_header` | Declared forwarding header family for both host and client IP resolution |
| `host_allowlist` | Canonicalized allowed hosts for the admin panel |
| `live_config` | Reloadable configuration snapshot after saved settings |
| `locales` | Message catalogs loaded from disk plus embedded defaults |
| `flashes` | One-shot toast messages keyed by session cookie value |
| `session_key()` | HMAC-SHA256-derived key bound to the current admin token |
| `csrf_key()` | Separate HMAC-SHA256-derived key for CSRF tokens |
| `session_ttl()` | Session lifetime taken from live admin configuration |

**Section sources**
- [mod.rs:17-75](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L17-L75)
- [mod.rs:241-345](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L241-L345)

### Routing Pipeline
Every request into `/admin` passes through an explicit middleware stack:

1. Static assets: `/admin/static/app.css`, `/admin/static/app.js`, and `/admin/static/htmx.min.js`.
2. Body size cap of approximately 1 MiB across the whole admin router.
3. Security headers: frame options, content-type sniff prevention, referrer policy, Content-Security-Policy, and conservative cache control.
4. Flash capture: extracts pending flash headers from mutating handlers and stores them in-process.
5. Rate limiting: distinguishes login from general admin activity and rejects cross-site requests before counting.
6. Host allowlist enforcement: evaluates `Host`, and trusted proxy forwarded host, before any handler or expensive logic.
7. Authentication guard: protects protected routes.
8. CSRF validation: validates `_csrf` form fields on POST requests.
9. Handler execution.

```mermaid
flowchart TD
    Raw["HTTP request to /admin*"] --> Routes["Static, login, content routes"]
    Routes --> BodyLimit["Default body size cap"]
    BodyLimit --> SecHeaders["Security response headers"]
    SecHeaders --> FlashCapture["Store flash messages from redirects"]
    FlashCapture --> RateLimit["Per-IP rate limit + cross-site check"]
    RateLimit --> AllowList["Allowed hosts"]
    AllowList --> AuthGuard["Session validation"]
    AuthGuard --> Csrf["CSRF token validation on POST"]
    Csrf --> Handler["Page or action handler"]
```

**Diagram sources**
- [mod.rs:736-772](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L736-L772)
- [security.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/security.rs#L1-L45)

## Architecture Overview
The server exposes two main surfaces:

- Public listener: subscription endpoints like `/sub/{id}`, `/src/{id}`, alive/ready exports, and `/healthz`. These are not authenticated by session and use their own rate limiters and host allowlists.
- Admin listener: the SSR admin panel, independent of the public listener. Its bind address comes from the same configuration structure but is distinct from the public `server.bind` address used by subscription links.

```mermaid
graph TB
    User["Browser or HTMX client"] --> ReverseProxy["Optional reverse proxy"]
    ReverseProxy --> PublicListener["Public listener<br/>subscriptions + health"]
    ReverseProxy --> AdminListener["Admin listener<br/>SSR panel"]
    PublicListener --> PublicRouter["Public router<br/>serve.rs"]
    AdminListener --> AdminRouter["Admin router<br/>admin/mod.rs"]
    AdminRouter --> AuthMiddleware["Auth + CSRF + rate limit"]
    AuthMiddleware --> Database["SQLite database"]
    AdminRouter --> Events["SSE event bus"]
    AdminRouter --> Scheduler["Source refresh scheduler"]
```

**Diagram sources**
- [main.rs:176-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L176-L210)
- [main.rs:210-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L210-L350)
- [serve.rs:160-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L160-L200)
- [mod.rs:736-772](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L736-L772)

## Detailed Component Analysis

### Password-Based Authentication Flow
The admin panel is single-user by design and has no user table. Authorization is based on a cookie signed against the server’s secret admin token, plus a server-side revocation epoch stored in the metadata table.

Key behavior:

- The access token is provided via `[admin].token` or `FUMOX_ADMIN__TOKEN`.
- A successful sign-in mints an HMAC-SHA256 cookie containing a version tag, expiry timestamp, and signature derived from a purpose-bound key.
- The session expiration time comes from the live admin configuration.
- A logout bumps a revocation epoch in the database, causing previously issued cookies to fail verification even if the cookie TTL has not expired.
- Rotating the admin token changes the derived session key immediately and also invalidates prior sessions through the epoch bump.

```mermaid
sequenceDiagram
    participant Browser as "Browser"
    participant Admin as "Admin router"
    participant Auth as "Auth layer"
    participant DB as "Database"

    Browser->>Admin: GET /admin
    Admin->>Auth: require_auth()
    Auth->>DB: read session revocation epoch
    DB-->>Auth: epoch value
    Auth->>Auth: verify session cookie against epoch
    alt Valid session
        Auth-->>Admin: continue
        Admin-->>Browser: dashboard page
    else No session or invalid
        Admin-->>Browser: redirect to /admin/login
    end

    Browser->>Admin: POST /admin/login {token}
    Admin->>Auth: validate token and issue session
    Auth->>DB: optional revocation state
    Auth-->>Admin: create fumox_session cookie
    Admin-->>Browser: redirect to /admin
```

**Diagram sources**
- [auth.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L1-L200)
- [auth.rs:520-600](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L520-L600)
- [auth.rs:569-820](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L569-L820)
- [mod.rs:740-748](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L740-L748)

#### Cookie, Token, and Revocation Mechanics
The session cookie includes:

- Version: distinguishes format upgrades.
- Expiry: Unix timestamp compared to current server time.
- Signature: HMAC over the version/expiry data and derived session key.
- Scope: path `/admin`.
- Security flags: `HttpOnly`; `SameSite=Lax`; optional `Secure` controlled by `[admin].secure_cookies`.
- Lifetime: bounded by `Max-Age` derived from live `session_ttl_hours`.

The revocation epoch is stored under a fixed metadata key. On logout, the server increments this counter; because the effective session key mixes this epoch into the HMAC signing key, old cookies stop verifying. If persisting the epoch fails, the handler still clears the browser cookie but logs that copied cookies may remain valid until timeout.

**Section sources**
- [auth.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L1-L120)
- [auth.rs:200-260](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L200-L260)
- [auth.rs:520-600](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L520-L600)

#### CSRF Protection
Every POST inside the protected admin tree must supply `_csrf` whose value equals the HMAC of the session cookie value and the server-side CSRF key. The CSRF middleware:

- Reads only POST requests.
- Buffers the request body up to the router-wide 1 MiB limit.
- Extracts `_csrf` from the request body.
- Reattaches the original body so downstream handlers can still parse it normally.
- Rejects mismatched tokens, returning either a plain HTML 403 or an `HX-Redirect` to `/admin/login` when HTMX was making the request.

This design avoids server-side per-request CSRF state while tying each form’s token to the session cookie currently held by the browser.

**Section sources**
- [auth.rs:820-960](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L820-L960)
- [auth.rs:260-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L260-L320)

#### Cross-Site Request Detection
Cross-site evidence is not assumed merely because the request arrived. Positive signals checked include:

- `Sec-Fetch-Site: cross-site`.
- An `Origin` header differing from `Host` outside a permitted same-origin GET navigation case.
- Unparsable or suspicious origins such as `Origin: null`.

A positive cross-site detection results in a 403 without consuming the rate-limit bucket. This prevents an unrelated webpage from exhaustively throttling the operator’s address.

**Section sources**
- [auth.rs:260-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L260-L320)
- [auth.rs:320-500](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L320-L500)

#### Client IP Resolution for Rate Limiting
The effective rate-limit identity is resolved through:

1. Direct peer address when no trusted proxy is declared.
2. `X-Forwarded-For` or RFC 7239 `Forwarded:` headers when the connecting peer falls within `[admin].trust_proxy_ips`.
3. The configured `TrustedHeader` value determines which header family is accepted.
4. Invalid trusted entries are warned and dropped rather than widening trust.

When the result degrades to a proxy’s shared peer, the implementation warns that many operators share one rate-limit bucket.

**Section sources**
- [auth.rs:320-360](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L320-L360)
- [mod.rs:367-414](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L367-L414)

### Security Guards and Response Hardening
The response middleware attaches these headers to every admin response:

| Header | Value or Behavior |
|---|---|
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `same-origin` |
| `Content-Security-Policy` | Restricts scripts, styles, images, fonts, connect targets, frames, base URI, and form actions to same origin; allows inline styles required by templates and blocks object embedding |
| `Cache-Control` | `no-store` unless a handler explicitly sets its own cache-control header |

The CSP allows `unsafe-inline` for style sources because the templates ship small inline styles and a `noscript` block; there is no need for inline script permissions because the application script is served as a static asset and dispatches handler calls.

**Section sources**
- [security.rs:1-90](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/security.rs#L1-L90)

### Data Flows for Mutating Actions
A typical mutating admin action follows this flow:

```mermaid
flowchart TD
    FormSubmit["Operator submits _csrf form"] --> CsrfCheck["CSRF middleware reads & validates body"]
    CsrfCheck --> Handler["Handler performs change"]
    Handler --> FlashHeader["Set x-fumox-flash + level headers"]
    FlashHeader --> Redirect["Return redirect or HTMX swap"]
    Redirect --> Capture["capture_flash middleware moves header to session store"]
    Capture --> NextRequest["Browser or HTMX reloads page"]
    NextRequest --> FlashEndpoint["GET /admin/flash returns stored message once"]
```

**Diagram sources**
- [auth.rs:820-960](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L820-L960)
- [mod.rs:414-470](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L414-L470)
- [flash.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/flash.rs#L1-L80)

## Navigation and Admin Screens
The admin router registers the following primary screens and behaviors:

| Path | Method | Purpose |
|---|---|---|
| `/admin` | GET | Dashboard entry point |
| `/admin/sources` | GET | Source inventory |
| `/admin/sources/new` | GET/POST | Create a source |
| `/admin/sources/{id}` | GET | Source detail |
| `/admin/sources/{id}/edit` | GET/POST | Edit a source |
| `/admin/sources/{id}/toggle` | POST | Enable/disable a source |
| `/admin/sources/{id}/refresh` | POST | Refresh a source |
| `/admin/sources/{id}/refresh-status` | GET | Poll refresh progress |
| `/admin/sources/{id}/delete` | POST | Delete a source |
| `/admin/sources/{id}/log` | GET | Fetch log for a source |
| `/admin/sources/{id}/dry-run` | POST | Dry-run fetch or filtering |
| `/admin/profiles` | GET | Profile inventory |
| `/admin/profiles/new` | GET/POST | Create a profile |
| `/admin/profiles/{id}` | GET | Profile detail |
| `/admin/profiles/{id}/edit` | GET/POST | Edit a profile |
| `/admin/profiles/{id}/toggle` | POST | Enable/disable a profile |
| `/admin/profiles/{id}/delete` | POST | Delete a profile |
| `/admin/proxies` | GET | Proxy inventory |
| `/admin/proxies/{id}` | GET | Proxy detail |
| `/admin/proxies/{id}/reset` | POST | Reset proxy state |
| `/admin/proxies/{id}/measure-speed` | POST | Trigger speed measurement |
| `/admin/proxies/{id}/probe-history` | GET | Probe history |
| `/admin/logs/fetch` | GET | Fetch log journal |
| `/admin/probe` | GET | Probe overview |
| `/admin/settings` | GET | Settings overview |
| `/admin/settings/edit` | GET | Edit settings |
| `/admin/settings/create` | POST | Create initial settings file |
| `/admin/settings/update` | POST | Save updated settings |
| `/admin/pipeline/preview` | POST | Preview pipeline output |
| `/admin/pipeline/mode` | POST | Switch pipeline editor mode |
| `/admin/pipeline/preset` | POST | Apply pipeline preset |
| `/admin/pipeline/rows` | POST | Edit pipeline rows |
| `/admin/export` | GET | Export configuration |
| `/admin/import` | GET/POST | Import configuration |
| `/admin/import/alive-token` | GET/POST | Rotate public export token |
| `/admin/events` | GET | Server-Sent Events stream |
| `/admin/flash` | GET | Take stored flash message |
| `/admin/set-lang` | POST | Set UI language |
| `/admin/set-theme` | POST | Set UI theme |
| `/admin/set-dash-top-n` | POST | Set dashboard Top-N preference |
| `/admin/logout` | POST | Clear session and revoke other sessions |

Many paths are grouped into sub-routers: sources and profiles; proxies; journals, probe overview, settings, pipeline editor, import/export, SSE, flash, language/theme/top-N setters, and logout. The trailing slash variant `/admin/` redirects to `/admin`.

**Section sources**
- [mod.rs:470-710](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L470-L710)
- [mod.rs:736-772](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L736-L772)

## Security Best Practices

### Deploy Behind a Reverse Proxy
Recommended proxy responsibilities:

1. Terminate TLS where appropriate so cookies can safely use `Secure`.
2. Forward the real client IP to Fumox through `X-Forwarded-For` or a compatible `Forwarded:` header.
3. Add a sane `Host` header pointing to the public hostname.
4. Avoid allowing arbitrary clients to rewrite upstream-facing headers unless they come from a trusted network.
5. Restrict proxy access to internal networks.
6. Do not expose port `8081` directly to the internet.

Configure the matched values in both admin and public sections so per-IP rate limiting and host-gated URLs work correctly:

| Configuration area | Keys to review |
|---|---|
| Admin panel | `admin.bind`, `admin.enabled`, `admin.token`, `admin.trust_proxy_ips`, `admin.trust_proxy_header`, `admin.allowed_hosts`, `admin.secure_cookies` |
| Public listener | `server.bind`, `server.allowed_hosts`, `server.trust_proxy_ips`, `server.trust_proxy_header` |

**Section sources**
- [README.md:75-115](https://github.com/viktor45/fumox/blob/main/README.md#L75-L115)
- [main.rs:176-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L176-L210)
- [serve.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L40)
- [mod.rs:367-470](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L367-L470)

### Restrict Exposure
Best practices:

- Keep the admin bind address on loopback by default.
- Bind it to an internal-only address if management tools or sidecars need access.
- Use firewall rules or container/network isolation to prevent direct Internet exposure.
- Use the Host allowlist to reject unexpected incoming hosts.
- When running directly over plaintext HTTP, keep `[admin].secure_cookies` disabled so browsers accept the session cookie; when TLS terminates at the proxy, enable the `Secure` flag so cookies are sent only over encrypted connections.

The server emits a warning when the effective live configuration appears to send the admin session cookie in clear text over a public bind.

**Section sources**
- [README.md:75-115](https://github.com/viktor45/fumox/blob/main/README.md#L75-L115)
- [mod.rs:286-345](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L286-L345)
- [mod.rs:414-470](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L414-L470)

### Set Strong Credentials and Rotate Safely
- Generate a long, random, unique admin token.
- Store it securely in the configuration file or secrets manager.
- Rotate the token through `/admin/import/alive-token` for export link rotation, and change `[admin].token` according to operational procedure; rotating the admin token invalidates existing sessions.
- Prefer a single-operator workflow because the panel does not implement multiple user accounts.
- Review audit logs whenever token rotation or logout succeeds, because those actions revoke other active sessions.

**Section sources**
- [auth.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L1-L120)
- [README.md:13-35](https://github.com/viktor45/fumox/blob/main/README.md#L13-L35)
- [README.md:75-115](https://github.com/viktor45/fumox/blob/main/README.md#L75-L115)

### Session Management Recommendations
- Treat the `fumox_session` cookie as confidential.
- Do not paste it into bug reports or logs.
- Avoid copying cookies between machines or browsers.
- Log out after privileged administrative work to bump the session revocation epoch.
- Restart or rotate the admin token if you suspect cookie leakage.
- Prefer HTTPS termination at the proxy and enable `secure_cookies` accordingly.
- Monitor the database for session-related errors, especially when the session epoch cannot be read.

**Section sources**
- [auth.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L1-L120)
- [auth.rs:520-600](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L520-L600)

## Internationalization and Theme Support

### Languages
The admin panel supports internationalized UI strings from TOML catalogs. Shipped defaults include English and Russian. The system loads:

1. Embedded catalogs built into the binary.
2. External `.toml` files placed in `[admin].locales_dir`.
3. Each disk file overlays the embedded catalog key-by-key, so partial overrides do not erase missing keys.

Language selection is persisted in the `fumox_lang` cookie. The default preferred language is Russian when available; otherwise the first available catalog code is used. Unknown or missing language codes fall back to the default language. The UI language is read from the cookie on every request.

```mermaid
flowchart TD
    Default["Embedded en/ru catalogs"] --> Loader["Locales::load(dir)"]
    DiskDir["Disk locales/*.toml"] --> Loader
    Loader --> Catalogs["Merged catalogs<br/>per-key overlay"]
    Request["Incoming request"] --> Cookie["Read fumox_lang cookie"]
    Cookie --> Resolve["Resolve to Lang"]
    Cookie -->|Absent| DefaultLang["Use default language"]
    Template["Askama template"] --> Translate["Lang.t(key)"]
```

**Diagram sources**
- [i18n.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/i18n.rs#L1-L120)
- [mod.rs:21-23](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L21-L23)

### Theme Support
The theme selector supports three values:

| Value | Behavior |
|---|---|
| `auto` | Follows OS color scheme through CSS media queries; this is the default when the cookie is absent or contains an unrecognized value |
| `light` | Forces light theme |
| `dark` | Forces dark theme |

The selected theme is stored in `fumox_theme`, scoped to `/`, marked `HttpOnly`, with `SameSite=Lax` and a one-year maximum age. Unrecognized values degrade gracefully to system preference rather than pinning a broken palette.

**Section sources**
- [theme.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/theme.rs#L1-L120)
- [mod.rs:350-367](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L350-L367)

## Flash Messages
Flash messages are one-shot UI notifications that do not travel in the URL or browser history. For the plain-browser path, a handler can attach:

- `x-fumox-flash`: the encoded message.
- `x-fumox-flash-level`: `ok` or `error`.

The `capture_flash` middleware strips those headers after moving them into the in-process store keyed by the session value. The page retrieves the stored flash only once via `GET /admin/flash`. HTMX workflows can receive the toast through HTMX-specific headers during fragment processing.

Design constraints:

- Capacity is capped.
- Entries expire after five minutes.
- Messages without a session are ignored.
- Only two levels are recognized.
- The payload is never exposed to the browser directly through normal redirects.

**Section sources**
- [flash.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/flash.rs#L1-L120)
- [mod.rs:414-470](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L414-L470)

## Troubleshooting Guide

### Access Denied or Host Not Allowed
Symptoms:

- Every request receives a plain-text error saying the requested host is not allowed.
- The message suggests adding the host to `[admin].allowed_hosts`.

Likely causes:

- The admin panel was accessed directly by its internal hostname or port instead of the expected public hostname.
- The reverse proxy rewrote `Host` without being added to `trust_proxy_ips`.
- The correct forwarded host was not accepted due to a wrong `trust_proxy_header`.

Actions:

1. Check the effective `Host` header seen by Fumox.
2. Add the reverse proxy’s address to `admin.trust_proxy_ips`.
3. Confirm the declared trusted header matches what the proxy writes.
4. Add the expected public hostnames to `admin.allowed_hosts`.
5. Avoid relying on untrusted third-party hosts rewriting the `Host` header.

**Section sources**
- [README.md:75-115](https://github.com/viktor45/fumox/blob/main/README.md#L75-L115)
- [mod.rs:414-470](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L414-L470)
- [en.toml:130-145](https://github.com/viktor45/fumox/blob/main/locales/en.toml#L130-L145)

### Redirect Loops After Login
Symptoms:

- Successful sign-in logs appear, but the browser repeatedly redirects to `/admin/login`.
- Logging in seems to succeed locally but the next request lacks the expected credentials.

Likely causes:

- `secure_cookies` is enabled while accessing the panel over plaintext HTTP. Browsers drop the `Secure` cookie, so subsequent requests have no session.
- The admin bind address or reachable protocol changed after changing settings.
- A reverse proxy terminated TLS locally but did not forward enough connection context, causing the server to believe the panel remains on a public plaintext bind.

Actions:

- For plain `http://127.0.0.1:*`, keep `secure_cookies` disabled.
- When TLS is terminated at a proxy, enable `secure_cookies`.
- Verify the effective live configuration shown on the settings screen.
- Inspect warnings about insecure cookies over a public bind.

**Section sources**
- [README.md:95-115](https://github.com/viktor45/fumox/blob/main/README.md#L95-L115)
- [mod.rs:286-345](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L286-L345)

### Session Loss or Expired Session Errors
Symptoms:

- The page shows a stale CSRF message and asks to reload.
- The operator sees a generic session expiration prompt.
- Other tabs lose access after logout or token rotation.

Likely causes:

- Logout bumped the session revocation epoch, ending prior sessions.
- The admin token was rotated.
- The token changed independently of the panel.
- The database could not persist or read the revocation epoch.
- Cookies were deleted, swapped between browsers, or blocked by strict browser settings.

Actions:

1. Log out explicitly and sign in again.
2. Ensure CSRF state is refreshed before retrying mutations.
3. Confirm the session cookie is present for `/admin`.
4. Avoid sharing the cookie across devices.
5. Investigate database connectivity if the error mentions unavailable session revocation state.
6. Rotate the admin token only as part of a documented credential rotation procedure.

**Section sources**
- [auth.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L1-L200)
- [en.toml:145-165](https://github.com/viktor45/fumox/blob/main/locales/en.toml#L145-L165)

### Localization Display Problems
Symptoms:

- Text appears as placeholder keys.
- Adding a new language has no visible effect.
- Switching languages reverts unexpectedly.
- Russian or English defaults behave differently.

Causes and resolutions:

| Problem | Resolution |
|---|---|
| Missing or empty `locales_dir` | Rely on embedded defaults; verify logs for embedded fallback usage |
| Malformed `.toml` file | Fix syntax; unreadable files are skipped |
| File named incorrectly | Name it `<code>.toml`; the code uses lowercase ASCII language codes |
| Partial translation file | It is intentionally supported: missing keys retain embedded text |
| Unknown language cookie | Falls back to the default language |
| Preferred default differs | Russian is preferred when its catalog loads successfully |

**Section sources**
- [i18n.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/i18n.rs#L1-L200)
- [mod.rs:286-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L286-L320)

### Too Many Requests or Login Blocked
Symptoms:

- Login attempts return 429.
- General admin actions become slow or 429 during bursts.
- Cross-site automated requests cause repeated forbidden responses.

Reasons:

- Brute-force or failed-login accumulation.
- A NAT-shared proxy IP counts toward a single bucket.
- Asset fetches to `/admin/static/*` are excluded from rate-limit accounting, but all other paths including HEAD count.
- Cross-site requests are rejected without counting, but they may still trigger security warnings.

Remedies:

- Wait for the `Retry-After` interval.
- Use the intended operator IP rather than a shared address.
- Configure `trust_proxy_ips` properly when a proxy is present.
- Avoid letting untrusted sites drive admin requests.
- Review audit warnings for repeated failures.

**Section sources**
- [auth.rs:320-568](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L320-L568)

### CSRF Failures
Symptoms:

- A mutation returns 403 with text indicating CSRF failure.
- HTMX pages are redirected to login after a failed POST.

Common reasons:

- The page was opened long ago while the session was refreshed or revoked.
- Another tab logged out or rotated the token.
- A malicious or malformed third-party site attempted a request.
- A cached HTML form carried a stale CSRF field after logout or token rotation.

Resolution:

- Reload the page to obtain fresh form fields.
- Sign in again when the session ended.
- Do not reuse old submitted forms.
- Check audit logs for the originating IP and path.

**Section sources**
- [auth.rs:820-960](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L820-L960)
- [en.toml:155-165](https://github.com/viktor45/fumox/blob/main/locales/en.toml#L155-L165)

### Localization Display Problems Under HTMX
HTMX fragments are often loaded after the full page. When new labels or status values are inserted, templates rely on the presentation helper layer to translate them. If localization appears inconsistent on swapped fragments, ensure the handler supplies the expected status or class values that map to known catalog keys; unknown values intentionally fall back to safe unknown-language labels.

**Section sources**
- [presentation.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/presentation.rs#L1-L200)

## Operational Audit Notes
Useful logging signals for administrators include:

- Failed login attempts attributed to the per-IP rate-limit key.
- Cross-site admin request rejections.
- Rate-limit exhaustion warnings.
- CSRF failures with IP and path information.
- Session epoch persistence failures.
- Admin request-host rejection warnings.
- Unreadable or malformed locale files.
- Insecure-cookie-over-public-bind warnings.

These logs help distinguish an honest mistake, a misconfigured proxy, or hostile activity such as cross-site forgery or brute-force probing.

**Section sources**
- [auth.rs:320-568](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L320-L568)
- [auth.rs:820-960](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L820-L960)
- [i18n.rs:200-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/i18n.rs#L200-L350)
- [mod.rs:414-470](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L414-L470)
- [mod.rs:286-345](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L286-L345)

## Conclusion
The Fumox admin panel implements a compact but deliberate security model for a single-operator administration surface. Authentication relies on an HMAC-bound session cookie and a server-side revocation epoch, protection against common web threats uses CSRF validation and response hardening, and per-IP rate limiting helps defend against brute-force and accidental or hostile request floods. The panel ships with embedded English and Russian translations, external locale override support, day/night theme selection, one-shot flash notifications, and comprehensive administrative screens for sources, profiles, proxies, probes, logs, settings, pipelines, and import/export.

For production use, treat the admin panel as administrative infrastructure: bind it locally, place it behind a properly configured reverse proxy, restrict it to internal networks, set a strong token, configure trusted proxies and host allowlists, choose secure cookie handling according to your TLS termination boundary, manage sessions carefully, and regularly review audit logs. This approach keeps the admin interface usable while minimizing its attack surface.