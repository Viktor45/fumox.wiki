# Administrative Panel API

<cite>
**Referenced Files in This Document**
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs)
- [auth.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs)
- [security.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/security.rs)
- [sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs)
- [profiles.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs)
- [settings.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/settings.rs)
- [pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs)
- [logs.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/logs.rs)
- [import_export.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs)
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Authentication and Security](#authentication-and-security)
6. [Administrative Routes](#administrative-routes)
7. [Detailed Endpoint Reference](#detailed-endpoint-reference)
8. [Error Formats and Common Pitfalls](#error-formats-and-common-pitfalls)
9. [Client Automation Guidance](#client-automation-guidance)
10. [Conclusion](#conclusion)

## Introduction
This document describes the administrative web panel exposed under `/admin`. The service is a single-user server; there is no user table, no per-user account database, and the login credential is the global `[admin].token` configured through `FUMOX_ADMIN__TOKEN` or the TOML file. Anyone who can supply that token to the panel’s listener can operate the entire system: sources, profiles, pipelines, settings, logs, import/export, proxy inventory, and live event subscription.

The panel runs on a separate loopback address by default (see the README and the server configuration), but it may be fronted by a reverse proxy behind TLS. Because the session is stateless and HMAC-signed, operator cookies remain valid until expiration or revocation unless explicitly cleared or invalidated by logout or token rotation.

[No sources needed since this section summarizes without analyzing specific files]

## Project Structure
At runtime, the binary builds two routers:
- A public listener served by `fumox-server`, handling subscriptions, health checks, and export links.
- An admin listener created only when `[admin]` is enabled and carries a non-empty token, mounted at `/admin`.

Inside the admin router, middleware applies in this outer-to-inner order:
1. Host allowlist enforcement.
2. Flash capture and per-IP rate limiting.
3. Static security headers.
4. CSRF protection.
5. Session authentication.
6. Resource handlers.

```mermaid
graph TB
  Client["Admin client<br/>browser or automation tool"] --> Router["/admin router"]
  Router --> HostGate["Host allowlist guard"]
  HostGate --> RateLimit["Per-IP rate limiter"]
  RateLimit --> SecurityHeaders["Security headers middleware"]
  SecurityHeaders --> CsrfCsrf["CSRF protector"]
  CsrfCsrf --> AuthCheck["Session authenticator"]
  AuthCheck --> Handlers["Resource handlers"]
```

**Diagram sources**
- [mod.rs:842-1022](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L842-L1022)
- [security.rs:18-51](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/security.rs#L18-L51)

**Section sources**
- [main.rs:129-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L129-L200)
- [mod.rs:842-1022](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L842-L1022)

## Core Components
- **Single-user identity**: The admin session derives an HMAC key from the effective `[admin].token`. Rotating the token recalculates the effective session key and bumps a server-side revocation epoch, invalidating all previously issued sessions.
- **HMAC session cookie**: The value has the form `v2.{expiry}.{mac}` and is signed over its version and expiry using the epoch-mixed session key. Both expiry and MAC are constant-time compared.
- **Revocation epoch**: Stored in the metadata table; bumped on logout and during admin-token rotation. Pre-epoch cookies are rejected entirely, not granted their normal lifetime.
- **CSRF tokens**: Deterministically derived from the session cookie itself and a CSRF-specific purpose tag. They bind each session to its expected request submission.
- **Per-IP rate limits**: One limiter for login, one for other admin operations. Trusted CIDRs let a reverse proxy pass per-client forwarding headers.
- **Body size limit**: The router-wide default body limit matches the CSRF inspection buffer limit (`1 MiB`).
- **Static assets**: `app.css`, `app.js`, and a vendored `htmx.min.js` are embedded and returned with `private, max-age=3600`; dynamic pages keep `no-store`.
- **Template renderer**: Askama renders every page; template errors become logged 500 HTML responses, never leaked into fragments.

**Section sources**
- [auth.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L1-L200)
- [mod.rs:587-675](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L587-L675)
- [mod.rs:1008-1085](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L1008-L1085)
- [security.rs:18-51](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/security.rs#L18-L51)

## Architecture Overview
The admin panel is a server-rendered interface backed by SQLite through `fumox-core`. It does not expose a conventional REST JSON-only API; most endpoints render HTML forms, fragments, lists, or templates. Programmatic consumers should therefore treat them as HTML/form endpoints rather than JSON APIs, unless explicitly documented below as returning JSON.

```mermaid
sequenceDiagram
    participant Browser as "Operator browser"
    participant Panel as "/admin router"
    participant Auth as "auth module"
    participant DB as "SQLite pool"
    participant Repo as "fumox-core repository layer"
    
    Browser->>Panel: POST /admin/login
    Panel->>Auth: verify login credentials
    Auth->>DB: read/write session epoch
    Auth-->>Browser: Set-Cookie fumox_session
    Note over Browser,Auth: Subsequent requests carry the HMAC session cookie.
    Browser->>Panel: GET /admin/sources/new
    Panel->>Auth: require_auth() + csrf_protect()
    Auth->>DB: read session epoch
    Panel->>Repo: list sources if rendering filtered list
    Repo-->>Panel: Source rows
    Panel-->>Browser: HTML form or template response
```

**Diagram sources**
- [mod.rs:842-1022](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L842-L1022)
- [auth.rs:130-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L130-L200)
- [main.rs:129-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L129-L200)

## Authentication and Security

### Identity model
There is no user table. The sole long-lived administrator secret is `[admin].token`. Every successful login produces an HMAC-signed session cookie scoped to the admin domain path. All state-changing routes also require a CSRF context for safe browser usage.

| Property | Value |
|---|---|
| Cookie name | `fumox_session` |
| Cookie format | `v2.{unix_expiry_seconds}.{sha256_hex_mac}` |
| MAC input | Optional `v2.` prefix plus expiry, signed with the epoch-mixed session key |
| Session key derivation | SHA-256 of the literal purpose tag `fumox-admin-session` plus admin token |
| CSRF key derivation | SHA-256 of the literal purpose tag `fumox-admin-csf` plus admin token |
| SameSite attribute | Not set explicitly in the shown implementation; clients must include cookies with cross-site requests as usual |
| HttpOnly | Yes |
| Secure | Follows `[admin].secure_cookies`; defaults to `false`, overridden to `true` by the example Compose deployment when TLS termination is expected |
| Path | Scoped to the panel’s admin route group via the `Set-Cookie` helper |
| Expiry | Configured through `[admin].session_ttl_hours` |
| Revocation mechanism | Bumpable server-side `meta` row `admin_session_epoch`, mixed into the HMAC key |

Important implications:
- After changing `[admin].token`, any already-open browser tabs hold a cookie whose effective key will change. Logout invalidates it immediately by bumping the epoch; otherwise it remains valid until TTL expires.
- A copied cookie survives process restarts because the HMAC includes the server-side revocation epoch. It dies either after epoch bump/logout or upon expiry.
- On plain HTTP, `[admin].secure_cookies` must be `false`, otherwise browsers drop the cookie and redirect to `/admin/login` repeatedly.
- Behind a trusted reverse proxy, set both `[server].trust_proxy_ips` and `[admin].trust_proxy_ips` so per-IP rate limiting and scheme/host decisions distinguish operators instead of collapsing to the proxy IP.

### Login flow
```mermaid
sequenceDiagram
    participant UI as "Login form"
    participant Admin as "/admin/login"
    participant Auth as "auth::login_submit"
    participant Epoch as "session epoch store"
    participant Cookie as "Response cookie"
    
    UI->>Admin: GET /admin/login
    Admin-->>UI: HTML login page<br/>with hidden _csrf
    UI->>Admin: POST /admin/login<br/>{token, _csrf, next}
    Admin->>Auth: Verify token against live config
    Auth->>Epoch: Read current epoch
    Auth->>Cookie: issue_session(key, ttl, epoch)
    Auth-->>UI: Redirect to next (default /admin)
```

**Diagram sources**
- [mod.rs:887-899](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L887-L899)
- [auth.rs:160-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L160-L200)

#### `GET /admin/login`
- **Purpose:** Render login page.
- **Requires:** None (no session required).
- **Query parameters:** Optional `?next=` allowing safe redirects to paths starting with `/admin`.
- **Response:** HTML login form containing:
  - Hidden CSRF token field named `_csrf`.
  - Hidden or visible `next` target.
  - `Token` text input.
- **Status codes:**
  - `200 OK` when the login page is rendered.
  - `302 Found` redirect after successful POST.
- **Pitfall:** If `[admin].secure_cookies=false` and the operator accesses the panel over HTTPS terminated at a proxy, omitting `X-Forwarded-Proto=https` and trust-proxy configuration can make generated links and security behaviour inconsistent.

#### `POST /admin/login`
- **Required context:** Same-site request. CSRF `_csrf` must be the deterministic MAC computed from the CSRF key and the session cookie; there is no prior session, so the login form computes its CSRF based on an empty session, making the token bound to the absence of a cookie.
- **Body (form-encoded):**
  | Field | Required | Type | Meaning |
  |---|---:|---|---|
  | `token` | Yes | String | Live `[admin].token` |
  | `_csrf` | Yes | String | CSRF token matching the expected session-less MAC |
  | `next` | No | String | Safe redirect target, validated to start with `/admin` |
- **Response behavior:**
  - Success: `302 Found` to validated `next` (default `/admin`) with a signed `fumox_session` cookie.
  - Invalid credential: Renders the same form with a translated error message; status is normally `200` while re-rendering the error page, not a generic 401 JSON.
- **Rate limiting:** Subject to the per-IP login rate limiter before the handler processes the token.
- **Idempotency:** Logging in repeatedly with a valid token refreshes or reissues the session cookie. There is no “already logged in” error semantics that a non-browser consumer should depend on.
- **Common pitfall:** Sending a JSON body instead of `application/x-www-form-urlencoded` causes form parsing to fail.

**Section sources**
- [mod.rs:887-899](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L887-L899)
- [auth.rs:160-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L160-L200)
- [README.md:85-109](https://github.com/viktor45/fumox/blob/main/README.md#L85-L109)

### Logout
#### `POST /admin/logout`
- **Requires authentication:** Yes, via `fumox_session`.
- **Requires CSRF:** Yes, via the standard CSRF header mechanism.
- **Body:** Usually empty; uses the `_csrf` token from the surrounding authenticated HTML document.
- **Response:** `302 Found` redirect to `/admin`.
- **Side effects:**
  - Clear session cookie (`fumox_session` set to expired).
  - Bump server-side session epoch, invalidating copies of the cookie still in transit.
- **Idempotency:** Safe to call repeatedly; the cookie is cleared every time, and the epoch increment is monotonic regardless of failure to persist.
- **Stateful note:** Even if epoch persistence fails, the response clears the local cookie, breaking the calling tab.

**Section sources**
- [auth.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L1-L200)
- [mod.rs:920-951](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L920-L951)

### Flash messages
#### `GET /admin/flash`
- **Requires authentication:** Yes.
- **Payload:** No payload.
- **Response schema:**
  - JSON when a flash message exists: `{ "message": string, "level": string }`
  - Empty response (status often depends on transport/headers when no flash is present).
- **Use case:** Plain-browser redirects cannot attach arbitrary session text securely; this endpoint lets the refreshed page display one toast from a previous action.

**Section sources**
- [mod.rs:502-587](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L502-L587)

## Administrative Routes

### Route ownership summary

| Group | Responsibility | Main URL pattern |
|---|---|---|
| Authentication | Login, logout, flash retrieval | `/admin/login`, `/admin/logout`, `/admin/flash` |
| Sources | CRUD, toggle, refresh, delete, dry-run, fetch log | `/admin/sources*` |
| Profiles | CRUD, toggle, delete, composition preview | `/admin/profiles*` |
| Settings | Overview, edit, create from defaults, save | `/admin/settings*` |
| Pipeline editor | Preview, mode switch, preset, row manipulation | `/admin/pipeline/*` |
| Log viewing | Global fetch journal | `/admin/logs/fetch` |
| Import/Export | Download/import configuration snapshot | `/admin/export`, `/admin/import`, `/admin/import/alive-token` |
| Dashboard utilities | Top-N selection, language/theme preferences | `/set-dash-top-n`, `/set-lang`, `/set-theme` |
| Event stream | Server-Sent Events for scheduler/fetch lifecycle | `/admin/events` |
| Proxies | Inventory, detail, reset, measurement, bulk operations | `/admin/proxies*` |
| Static assets | Embedded CSS, JS, htmx | `/admin/static/*` |
| Templates/rendered pages | Dashboards, proxies, probe overview, templates referenced by handlers | `/admin/*` |

All routes except `/admin/login` and static asset GETs reside under the authentication+CSRF stack.

**Section sources**
- [mod.rs:587-951](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L587-L951)

## Detailed Endpoint Reference

### Authentication and session management

#### `GET /admin/login`
Rendered here; see the Authentication section above for full requirements and body/response notes.

#### `POST /admin/login`
See Authentication section above.

#### `POST /admin/logout`
See Authentication section above.

#### `GET /admin/flash`
See Flash messages section above.

#### `POST /set-lang`
Sets the preferred language cookie. Requires authentication and CSRF. Payload is form-encoded. Response usually redirects back to the caller’s intended page.

#### `POST /set-theme`
Sets the theme preference cookie. Requires authentication and CSRF.

#### `POST /set-dash-top-n`
Sets the dashboard top-N count cookie. Requires authentication and CSRF.

These preference setters are intentionally listed alongside session-management concerns because they mutate cookies used across the panel but do not create persistent backend records.

**Section sources**
- [mod.rs:920-951](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L920-L951)

### Sources

#### `GET /admin/sources`
List sources with optional filters.

- **Required context:** Valid admin session.
- **Query parameters:**
  | Parameter | Type | Meaning |
  |---|---|---|
  | `enabled` | String | Accepts `on`, `true`, `1` for true; `off`, `false`, `0` for false; omitted means no filter |
  | `err` | String | Non-empty integer like `1` shows sources with errors |
  | `tag` | String | Filter by exact tag |
  | `q` | String | Free query filter applied to source listings |
- **Response:** HTML page listing sources; secret parts of URLs are masked at render time.
- **Error mapping:** Database errors become server-error responses, not structured JSON.

#### `GET /admin/sources/new`
Render the create-source form. The pipeline widget is initially blank.

#### `POST /admin/sources/new`
Create a source.

- **Body (form-encoded):**
  | Field | Required | Type | Notes |
  |---|---|---|---|
  | `name` | Yes | String | Validated length/allowable values |
  | `slug` | No | String | Unique slug; validates slug format |
  | `access_token` | No | String | Optional endpoint protection token |
  | `url` | Yes | String | Subscription origin URL |
  | `enabled` | No | Boolean-ish | Checkbox sends literal values |
  | `encoding` | No | String | Default `auto` when creating |
  | `input_format` | No | String | Parser override |
  | `ip_family` | No | String | Preferred family |
  | `protocols` | No | Repeated | Selectable schemes such as `vless`, `vmess`, etc. |
  | `cache_ttl_seconds` | No | Numeric | Default `3600` |
  | `tags` | No | String | Comma-separated tags |
  | `headers` | No | Multi-line string | Header pairs; secrets are restored only when their stored mask is preserved |
  | Pipeline fields | Varies | See pipeline editor contract | `ped_*` form keys built by the editor |
- **Validation:** All non-empty trimmed values are validated per-field; validation returns the same HTML form with per-field errors and status `422 Unprocessable Entity` equivalents carried as form-render failures.
- **Secret handling:** Stored access tokens are hashes. Masked values and URL userinfo/query redaction markers round-trip transparently so the operator does not need to retype unchanged secrets.
- **SSRF vetting:** Create always evaluates the submitted URL and preferred IP family through the SSRF gate.
- **Response:** Success redirects to the new source detail. Errors replay the form with localized messages.

#### `GET /admin/sources/{id}`
Source detail card showing aggregated statistics, last error, enablement, and recent fetch log entries.

#### `GET /admin/sources/{id}/edit`
Edit an existing source. Returns the same form prepopulated from the stored source, with masked secrets and the pipeline widget initialized from the stored pipeline JSON. Missing IDs return a localized not-found result.

#### `POST /admin/sources/{id}/edit`
Update a source. Schema mirrors the create form. Behavior:
- If the URL and preferred IP family were unchanged, the existing SSRF decision stands.
- Otherwise, SSRF vetting runs again.
- Access token follows the placeholder logic: unchanged placeholder keeps stored token, empty clears it, otherwise validates minimum length and token charset rules.
- Composition and headers behave as described for create.
- Successful update saves to disk/database and redirects.

#### `POST /admin/sources/{id}/toggle`
Toggle enablement of a source. Idempotent: submitting again leaves it in the posted state.

#### `POST /admin/sources/{id}/refresh`
Immediately trigger a background fetch for this source through the scheduler. Intended for HTMX-triggered page updates.

#### `GET /admin/sources/{id}/refresh-status`
Poll the running refresh task for the source. Returns HTML fragment or page content driven by the scheduler state.

#### `POST /admin/sources/{id}/delete`
Delete a source. Irreversible from the caller’s point of view.

#### `POST /admin/sources/{id}/dry-run`
Execute the fetch pipeline without storing results, sharing the process’s fetcher so the same SSRF and connection policy apply as scheduled fetches.

- **Body (form-encoded):** Source fields identical to create/update.
- **Response:** HTML preview of whether validation, parsing, filtering, and compilation succeed. It is not a stable JSON diff.
- **Failure behavior:** Errors appear as a rendered region rather than raw stack traces; malformed internal previews are handled gracefully.

**Section sources**
- [mod.rs:587-631](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L587-L631)
- [sources.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L1-L200)
- [sources.rs:200-600](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L200-L600)

### Profiles

#### `GET /admin/profiles`
List profiles together with counts and source composition state.

#### `GET /admin/profiles/new`
Create profile form. Lists all available sources and initializes a blank pipeline builder for profile mode.

#### `POST /admin/profiles/new`
Create a profile.

- **Body (form-encoded):**
  | Field | Required | Type | Meaning |
  |---|---|---|---|
  | `name` | Yes | String | Profile name |
  | `slug` | No | String | Public link handle; unique among profiles |
  | `access_token` | No | String | Protects `/sub/{profile-slug-or-id}`; validated for minimum length and safety |
  | `output_format` | Yes | Enum | `uri_list`, `base64`, `clash`, `sing_box` |
  | `countries` | No | String | Comma-separated ISO 3166-1 alpha-2 codes; empty means no country filter |
  | `include_unknown_country` | No | Boolean-ish | Whether unmatched countries stay included |
  | `enabled` | No | Boolean-ish | Enablement flag |
  | Pipeline builder fields | Varies | See pipeline editor contract | Same `ped_*` contract |
- **Validation:**
  - Name and slug follow shared validators.
  - Selected source IDs are verified against the database.
  - Token placeholder semantics: unchanged placeholder keeps stored hash; empty clears; otherwise validated like other tokens.
- **Response:** Redirect on success, HTML form replay with per-field errors on failure.

#### `GET /admin/profiles/{id}`
Profile detail including dedup/stats and output preview truncated to approximately 50 lines.

#### `GET /admin/profiles/{id}/edit`
Edit profile form. Handles slug-change warning because it affects public subscriber links.

#### `POST /admin/profiles/{id}/edit`
Update profile. Uses the saved slug to detect broken-link risk.

#### `POST /admin/profiles/{id}/toggle`
Toggle profile enablement.

#### `POST /admin/profiles/{id}/delete`
Delete profile.

**Section sources**
- [mod.rs:587-631](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L587-L631)
- [profiles.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L1-L200)
- [profiles.rs:200-600](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L200-L600)

### Settings editor

#### `GET /admin/settings`
Read-only overview of the effective configuration grouped by owning process (`server`, `probe`, `shared`). Displays the active config file path, writability status, environment-locked hints, and banners when reading the file failed or writing is impossible.

#### `GET /admin/settings/edit`
Render editable form backed by the on-disk TOML. Preserves comments through `toml_edit`. The page carries:
- A fingerprint of the file from which the form was rendered.
- Environment-locked fields disabled in the UI and excluded from the written document.
- Banner indicating unwritable mounts or file load failures.

#### `POST /admin/settings/create`
Bootstrap `config/app.toml` from the built-in reference if no file exists.

#### `POST /admin/settings/update`
Atomic write of the edited TOML and reload the in-memory configuration.

- **Required body fields (representative):**
  | Area | Example keys | Notes |
  |---|---|---|
  | Server | `server.bind`, `server.trust_proxy_ips`, `server.trust_proxy_header`, `server.allowed_hosts`, `server.rate_limit.limit`, `server.rate_limit.unit` | List keys use newline-separated values; rate limit is split into numeric part and unit |
  | Database | `database.path`, `database.busy_timeout_ms`, `database.max_connections` | File path and numeric tuning knobs |
  | Fetch | `fetch.connect_timeout_secs`, `fetch.read_timeout_secs`, `fetch.max_response_bytes`, `fetch.max_concurrency`, `fetch.max_retries`, `fetch.retry_base_backoff_ms`, `fetch.user_agent` | Timeouts and concurrency parameters |
  | Ingest/Geo/Network/Probe/Retention/Admin/Log | Full blocks representable in `AppConfig` | Each field maps through the registry |
  | Metadata sent back | `fingerprint` | Prevents stale-file overwrite |
- **Behavior after success:**
  - Reload merged configuration from disk.
  - Refresh live host allowlist.
  - Emit warnings if secure-cookies configuration would expose session data over public binding.
- **Idempotency:** Writing the same valid TOML twice is idempotent. Stale fingerprints are rejected to avoid overwriting another editor’s changes.

**Section sources**
- [mod.rs:232-355](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L232-L355)
- [settings.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/settings.rs#L1-L200)
- [settings.rs:200-400](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/settings.rs#L200-L400)

### Pipeline editor actions

These endpoints drive the inline builder widget and do not directly persist sources or profiles; the editor state rides in the `ped_*` form fields.

| Endpoint | Method | Purpose | Key parameters/body | Response |
|---|---|---|---|---|
| `/admin/pipeline/preview` | POST | Generate and validate compiled pipeline for preview | Form fields carry current builder state | HTML fragment inside `#ped-preview` |
| `/admin/pipeline/rows` | POST | Add or remove rule rows | Query: `section=rename|drop`, optional `remove=index`; form carries full builder state | HTML fragment inside `#ped-rows` |
| `/admin/pipeline/mode` | POST | Switch between builder and raw-mode editing | Query: `profile=1`, `to=` indicates target mode | HTML fragment `_widget.html` |
| `/admin/pipeline/preset` | POST | Load known presets | Query: `profile=1`, `name=` | Widget fragment; unknown names produce localized not-found |

- **Authentication/CSRF:** All four are POSTs inside the protected admin router.
- **Status codes:** Always `200 OK` with `text/html`; rendering errors go through the same `render_html` 500 path rather than a custom error protocol.

**Section sources**
- [mod.rs:657-671](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L657-L671)
- [pipeline.rs:1-248](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L1-L248)

### Log viewing

#### `GET /admin/logs/fetch`
Global fetch journal screen.

- **Query parameters:**
  | Parameter | Type | Meaning |
  |---|---|---|
  | `result` | String | `ok` shows successes, `error` shows failures, omitted shows everything |
  | `class` | String | Error-class filter selected from known classes |
  | `source` | String | Narrow to one source ID |
  | `per_page` | Number | Page size |
  | `cur` | Base64url token | Cursor combining direction, timestamp, and row ID |
- **Behavior:**
  - Direction is encoded in the cursor: forward (`f`) or backward (`b`).
  - Invalid cursors are ignored and the first page is shown.
  - Pagination is keyset-based for consistent performance on growing journals.
- **Response:** HTML page with navigable rows and navigation links carrying preserved filters.

Also accessed from source detail logs via the shared helper, which uses the same cursor encoding and paging helpers.

**Section sources**
- [mod.rs:652-656](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L652-L656)
- [logs.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/logs.rs#L1-L200)

### Import and export

#### `GET /admin/export`
Download a complete source/profile configuration snapshot.

- **Response:** Versioned JSON archive.
- **Contents:** Sources and profiles with original references, slugs, masks/hashes of tokens, formats, pipelines, IP families, encoding, protocols, tags, and settings. Runtime identifiers such as timestamps and last-error metadata are excluded from the export model definition.
- **Security note:** Export documentation says the file includes request headers in clear text; it must be treated as sensitive even though the persisted token values are hashed. The implementation notes the download hint and that secrets are included where headers are exported.

#### `GET /admin/import`
Show the import page describing constraints.

#### `POST /admin/import`
Import configuration from uploaded JSON.

- **Request:**
  | Field | Type | Description |
  |---|---|---|
  | `payload` | String | JSON document containing versioned export data |
- **Constraint:** Raw body is still capped by the router limit (`1 MiB`).
- **Semantics:**
  - New objects are created; existing rows are never overwritten.
  - Fresh UUID-like ids replace originals; profile source references are remapped accordingly.
  - Slug collisions cause only the slug to be dropped, not the object.
  - References absent from the file are excluded from profile compositions.
  - Multiple source rows referencing the same external entry are a hard validation error.
  - Validation is all-or-nothing: a hard error yields a `422` and writes nothing.
  - Transient DNS problems are transient errors and do not prevent import.
  - Database write phase is transactional.
- **Response:** HTML page indicating success and any warnings.

#### `/admin/import/alive-token`
Get/post confirmation page to rotate the capability token used by public alive-ready export links. Rotation invalidates previously published links.

**Section sources**
- [mod.rs:657-671](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L657-L671)
- [import_export.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L1-L200)

### Dashboard top-N queries
Dashboard aggregation endpoints are wired through the admin router and the `dash_top_n` module. Their presentation lives in the admin UI; the exact JSON payloads are generated for dashboard cards.

Because these routes are grouped under protected administration, they share the session and CSRF middleware boundary, but their concrete response contracts are tied to the dashboard view layer.

**Section sources**
- [mod.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L1-L150)
- [mod.rs:920-951](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L920-L951)

### Event-stream subscription (SSE)

#### `GET /admin/events`
Subscribe to a Server-Sent Events stream delivering scheduler and fetch lifecycle events.

- **Required context:** Valid admin session.
- **Response:** Text/event-stream SSE frames.
- **Lifecycle:**
  - Keep-alive frames ensure the idle stream stays connected.
  - Frames carry event types identifying pipeline steps, source fetch progress, and related metadata.
- **Client behavior:**
  - Treat the stream as unauthenticated beyond the initial cookie hand-off.
  - Reconnect on network disconnects with bounded retry backoff.
  - Do not treat individual event bodies as a strict stable API: they reflect internal publisher semantics.
- **Shutdown:** Long-running streams contribute to process drain behavior; a drain deadline prevents the process from waiting forever.

**Section sources**
- [mod.rs:868-881](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L868-L881)
- [main.rs:44-83](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L44-L83)

### Static assets
| URL | Method | Content-Type | Caching |
|---|---:|---|---|
| `/admin/static/app.css` | GET | `text/css; charset=utf-8` | `private, max-age=3600` |
| `/admin/static/app.js` | GET | `application/javascript; charset=utf-8` | `private, max-age=3600` |
| `/admin/static/htmx.min.js` | GET | `application/javascript; charset=utf-8` | `private, max-age=3600` |

Dynamic responses receive `no-store` unless the handler overrides `Cache-Control`.

**Section sources**
- [mod.rs:1023-1085](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L1023-L1085)
- [security.rs:18-51](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/security.rs#L18-L51)

### Templates and additional rendered screens
Several template-backed pages exist:
- `/admin`: dashboard.
- `/admin/proxies`, `/admin/proxies/{id}`: proxy inventory and detail.
- `/admin/probe`: probe overview.
- `/admin/profiles/*` and `/admin/sources/*` forms and details.
- `/admin/settings*`, `/admin/import*`.
- `/admin/logs/fetch`.

These are primarily HTML templates; automation code should not rely on their DOM structure unless integrating specifically through the admin panel as a real browser.

**Section sources**
- [mod.rs:587-671](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L587-L671)

## Error Formats and Common Pitfalls

### Expected response shapes
Most admin endpoints return HTML, not JSON. Clients should not assume JSON bodies for ordinary admin actions. Exceptions documented as JSON-returning endpoints are rare and should be treated as the explicit exception rather than the general case.

Typical outcomes:
- `200 OK`: HTML form, list page, fragment, or SSE stream.
- `302 Found`: Redirect after login, logout, create, update, or similar actions.
- `422 Unprocessable Entity` or equivalent form-failure status: Validation errors on forms are generally reported back in the HTML form with localized per-field messages.
- `404 Not Found`: Missing resource such as a source, profile, or unknown pipeline preset.
- `400 Bad Request`: Disallowed Host header after trusted-proxy evaluation.
- `429 Too Many Requests`: Per-IP rate limiter exceeded (login limiter or admin limiter).
- `500 Internal Server Error`: Template rendering bugs, unexpected server-side failures, or malformed internal fragments.

### Cookie and CSRF pitfalls
- **Stale session after epoch bump:** Changing `[admin].token` bumps the revocation epoch and invalidates cookies. Clients must redirect to `/admin/login` after noticing repeated 401/redirect loops or session rejection.
- **Cookie expiration:** Expired `fumox_session` cookies are rejected; refresh the login page and resubmit the token.
- **Secure cookie mismatch:** When accessing HTTPS terminated behind a proxy with `[admin].secure_cookies=true`, omitting `X-Forwarded-Proto=https` and trusting headers makes the panel think it is insecure and refuse the cookie.
- **SameSite expectation:** Automated HTTP libraries must send the `Cookie: fumox_session=...` header explicitly for cross-origin calls; some tools suppress cookies by default.
- **CSRF-only requirement:** CSRF-aware clients should copy the `_csrf` token from the current HTML document. For programmatic flows outside a real browser, remember that the login page generates CSRF against an empty session, so automated automation should treat the login flow as a sequence of stateful transactions rather than independent JSON requests.

### Rate-limit pitfalls
- Both the login endpoint and the rest of `/admin` have per-IP rate limits. Behind a reverse proxy, configure trusted proxy IPs and the forwarded-header policy so the limits distinguish clients.
- Without trusted CIDR configuration, all operators behind one proxy share one bucket.

### Import pitfalls
- Upload size is limited to the router body cap.
- JSON must match the supported export schema version.
- Hard validation errors abort the entire transaction; partial success is not committed.

**Section sources**
- [mod.rs:842-1022](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L842-L1022)
- [auth.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/auth.rs#L1-L200)
- [import_export.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L1-L120)

## Client Automation Guidance

### Recommended automation model
Treat the panel as a stateful multi-step workflow:
1. Start with an unauthenticated GET of the desired page to obtain CSRF state.
2. Extract `_csrf` from the rendered document.
3. Submit form-encoded requests with the correct `Content-Type`.
4. Preserve the `fumox_session` cookie through the process’s HTTP client.
5. Detect redirects and follow them safely.
6. Handle HTML error pages rather than JSON error structures.
7. Retry only on retriable conditions: timeouts, rate-limited responses, and recoverable network failures.

### Creating a source: sample automation scenario
```http
GET /admin/sources/new HTTP/1.1
Host: admin.example.com
Cookie: fumox_session=<valid-cookie>

HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
<!-- Form contains a hidden "_csrf" field -->

POST /admin/sources/new HTTP/1.1
Host: admin.example.com
Content-Type: application/x-www-form-urlencoded
Cookie: fumox_session=<valid-cookie>

name=Test%20feed&slug=test-feed&url=https://example.com/list.json&encoding=auto&cache_ttl_seconds=3600&_csrf=<csrf-from-page>
```
Expected result: a redirect to `/admin/sources/{id}`; follow the final location to confirm creation.

### Editing settings: sample automation scenario
```http
GET /admin/settings/edit HTTP/1.1
Host: admin.example.com
Cookie: fumox_session=<valid-cookie>

<!-- Returned form contains the current fields and a fingerprint -->

POST /admin/settings/update HTTP/1.1
Host: admin.example.com
Content-Type: application/x-www-form-urlencoded
Cookie: fumox_session=<valid-cookie>

server.bind=0.0.0.0:8081&server.rate_limit.limit=100&server.rate_limit.unit=min&fingerprint=<original-fingerprint>
```
Validate the presence of the saved configuration in subsequent GET requests. If the fingerprint changed externally, reject the save and ask the operator to reload the form.

### Running a pipeline dry run: sample automation scenario
```http
POST /admin/sources/<source-id>/dry-run HTTP/1.1
Host: admin.example.com
Content-Type: application/x-www-form-urlencoded
Cookie: fumox_session=<valid-cookie>

url=https://example.com/feed&encoding=auto&protocols=vless&protocols=vmess&pipeline_section=keep_all&_csrf=<csrf-from-current-form>
```
Expected result: an HTML preview section describing validation result. A non-HTML `Application Error` response indicates a server-side bug; inspect panel logs.

### Viewing fetch logs
Retrieve `/admin/logs/fetch?result=all` with the admin cookie. Pagination uses a base64url cursor: extract the `cur` parameter from generated links. Retry pagination links if the stream becomes unstable, but preserve the current filters across navigations.

### Subscribing to `/admin/events`
```http
GET /admin/events HTTP/1.1
Host: admin.example.com
Cookie: fumox_session=<valid-cookie>
Accept: text/event-stream
```
Process event frames sequentially. On TCP or HTTP-level disconnect, reconnect with exponential backoff. Do not treat an intermediate frame missing or in unexpected order as fatal; recover by discarding buffered state until the stream emits a fresh lifecycle event.

### Programmatic automation against a reverse proxy
- Terminate TLS at the proxy.
- Set `[admin].secure_cookies=true`.
- Configure `[server].trust_proxy_ips` and `[admin].trust_proxy_ips` with the proxy CIDR(s).
- Set `[server].trust_proxy_header` and `[admin].trust_proxy_header` consistently to honor `X-Forwarded-Proto` and the chosen forwarding header family.
- Configure `[server].allowed_hosts` and `[admin].allowed_hosts` to your admin hostname.
- Send automation requests through the same HTTP client; reuse its connection and cookie jar.
- Add retries with jitter for transient failures; avoid tight polling loops against `/admin/events` or pipeline refresh status.
- Never cache or publish export files longer than necessary; they contain configuration and possibly secret-bearing headers.
- After rotating `[admin].token`, invalidate all automation sessions and force a re-login.

[No sources needed since this section provides general guidance]

## Conclusion
The administrative panel is deliberately simple: one token, one operator, and direct control over sources, profiles, pipelines, settings, logs, imports, exports, and live scheduling events. Its security model relies on an HMAC-signed, epoch-backed session cookie and a CSRF token derived from that session.

Automated consumers should prioritize correctness and resilience over mimicking the human browser exactly: authenticate once, preserve cookies, submit form-encoded data, respect CSRF for HTML flows, handle HTML errors and redirects, protect export artifacts, and plan for epoch bumps, cookie expirations, and reverse-proxy forwarding requirements.

[No sources needed since this section summarizes without analyzing specific files]