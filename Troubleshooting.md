# Troubleshooting

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [docker/README.md](https://github.com/viktor45/fumox/blob/main/docker/README.md)
- [scripts/container-smoke.sh](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh)
- [scripts/smoke-up.sh](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh)
- [scripts/repair-geo-stamps.sh](https://github.com/viktor45/fumox/blob/main/scripts/repair-geo-stamps.sh)
- [scripts/revive-xhttp-proxies.sh](https://github.com/viktor45/fumox/blob/main/scripts/revive-xhttp-proxies.sh)
- [crates/fumox-core/src/ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs)
- [crates/fumox-core/src/parsers/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs)
- [crates/fumox-core/src/repo/probes.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs)
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [crates/fumox-server/src/admin/handlers/logs.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/logs.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Symptom-based Troubleshooting](#symptom-based-troubleshooting)
6. [Where to Look for Logs and Diagnostics](#where-to-look-for-logs-and-diagnostics)
7. [Repair Utilities Reference](#repair-utilities-reference)
8. [Differentiating Failures Across Components](#differentiating-failures-across-components)
9. [Safe Restart, Cache Clearing, and Reproducible Logs](#safe-restart-cache-clearing-and-reproducible-logs)
10. [Conclusion](#conclusion)

## Introduction
This guide is organized around operational symptoms rather than modules. Use it when something about Fumox’s sources, subscriptions, proxies, admin panel, MaxMind databases, or migrations stops behaving as expected. Each symptom section lists likely causes, log entries and UI locations to inspect, diagnostic commands, configuration fixes, and step-by-step remediation actions.

The server is designed with two listeners:
- Public listener on `0.0.0.0:8080` by default, serving subscription endpoints such as `/sub/{id}` and `/src/{id}`, plus the unauthenticated `/healthz`.
- Admin listener on `127.0.0.1:8081` by default, serving the administrative web interface.

Two background processes cooperate through a shared SQLite database:
- `fumox-server` fetches sources, parses them, runs the processing pipeline, caches subscription responses, and serves clients and the admin panel.
- `fumox-probe` performs T1/T2 health checks and updates proxy status; it drives the external meow-rs proxy kernel when configured.

The existing troubleshooting matrix in the user guide should be treated as a quick lookup while this document expands causes, diagnostics, and safe remediation procedures for operators and developers.

**Section sources**
- [USERGUIDE.md:95-129](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L95-L129)
- [docker-compose.yml:1-28](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L28)
- [docker-compose.yml:60-145](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L60-L145)

## Project Structure
Fumox is a Cargo workspace containing three runtime parts:

| Component | Role | Primary Failure Surface |
|---|---|---|
| `fumox-core` | Shared models, storage, migrations, protocol parsers/serializers, geo enrichment, fingerprinting, probe backlog, and repository access | Incorrect parsing, malformed source data, stale geo facts, bad migration state |
| `fumox-server` | HTTP server, scheduler, ingest pipeline, cache, admin panel, logging and security handlers | Source fetching, response caching, auth, admin UI performance, `/healthz`, configuration loading |
| `fumox-probe` | Health-check daemon that writes proxy lifecycle and speed trace data back to SQLite | Probe scheduling, T1/T2 results, meow-rs communication |
| meow-rs (external) | High-performance mihomo/Clash-compatible kernel used by the probe for real tunnel checks | T2 failures, configuration exchange, REST API reachability |

```mermaid
flowchart TB
    Sources["Subscription sources"] --> Fetcher["Source fetcher<br/>fumox-server"]
    Fetcher --> Parsers["Protocol parsers<br/>fumox-core"]
    Parsers --> Ingest["Ingest & reconciliation<br/>fumox-core"]
    Ingest --> DB["SQLite WAL<br/>sources, proxies, profiles, logs"]
    DB --> Server["HTTP server<br/>subscriptions, admin"]
    DB --> Probe["Health probe<br/>fumox-probe"]
    Probe --> Meow["meow-rs REST API"]
    Clients["Proxy clients"] --> Server
    Admin["Admin panel"] --> Server
```

**Diagram sources**
- [USERGUIDE.md:95-129](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L95-L129)
- [USERGUIDE.md:136-185](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L136-L185)

**Section sources**
- [USERGUIDE.md:61-129](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L61-L129)
- [README.md:1-47](https://github.com/viktor45/fumox/blob/main/README.md#L1-L47)

## Core Components
This section maps symptoms to subsystem ownership so you know where to focus your investigation.

| Subsystem | Responsibilities | Failure signatures |
|---|---|---|
| Source fetcher | Schedules periodic refresh, decodes base64 input, honors TTL, headers, encoding, access tokens | Unreachable sources, unauthorized responses, blocked private URLs, rate-limited mirrors, large payloads |
| Protocol parsers | Auto-detects URI lists, Clash YAML, sing-box JSON; parses supported protocols into normalized records | Parse errors despite HTTP 200, anti-bot pages, CDN stubs, unexpected content |
| Ingestion pipeline | Deduplicates by fingerprint, links proxies to sources, applies retention rules, persists geo stamps | Storage errors, duplicate growth, wrong country/ASN for old rows |
| Health checker | T1 direct connect check, T2 tunnel check via meow-rs, quarantine/removal ladder, speed trace | All proxies quarantined, probe backoff, missing or stale speed trace |
| Response formatter | Renders plain URI, base64, Clash/YAML, sing-box JSON according to the profile’s format | Empty subscriptions, warnings like `all-proxies-quarantined`, stale-while-revalidate behavior |
| Geo enrichment | Downloads or loads `.mmdb` files, resolves country/city/ASN, fills egress IP facts | Missing flags, degraded geo state, download failure, no-country allowlist abort |
| Administration UI | Login, settings editor, logs screen, proxy browser, profile/source list, repair helpers | 403 cross-site, redirect loop after login, slow pages, read-only config mount |
| Database layer | Schema migrations, WAL mode, retention cleanup, lock-safe concurrent reads/writes | Migration checksum mismatch, `SQLITE_BUSY`, locked migrations file |

**Section sources**
- [USERGUIDE.md:136-200](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L136-L200)
- [USERGUIDE.md:1600-1650](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1600-L1650)

## Architecture Overview

```mermaid
sequenceDiagram
    participant Client as "Proxy client"
    participant Public as "Public listener :8080"
    participant Scheduler as "Fetch scheduler"
    participant Parser as "Protocol parser"
    participant DB as "SQLite"
    participant Probe as "fumox-probe"
    participant Meow as "meow-rs"

    Client->>Public: GET /sub/{id}
    Public-->>Client: Rendered subscription or cached result
    Note over Public,DB: Background stale-while-revalidate refresh

    Scheduler->>Scheduler: Next scheduled fetch
    Scheduler->>Parser: Fetch + decode source
    Parser->>DB: Upsert normalized proxies
    Scheduler->>DB: Record fetch_log entry

    Probe->>DB: Read proxies
    Probe->>Meow: T2 tunnel request when ready
    Meow-->>Probe: Result
    Probe->>DB: Update status, latency, speed trace
```

**Diagram sources**
- [USERGUIDE.md:136-200](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L136-L200)
- [crates/fumox-server/src/main.rs:75-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L75-L80)
- [crates/fumox-server/src/main.rs:243-297](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L243-L297)

## Symptom-based Troubleshooting

### Symptom: Cannot connect to one or more sources

#### Likely causes
- The source URL is unreachable, blocked by corporate proxy/firewall, or DNS fails.
- The URL requires authentication but lacks an access token or expected header.
- The SSRF guard refuses a loopback or RFC 1918 target because `allow_private_urls` is false.
- The upstream responds successfully but returns HTML instead of a supported proxy list.
- The source is disabled, has a very low TTL, or is caught in error backoff after repeated failures.
- A container deployment cannot resolve internal service names if the server process runs outside the expected compose network.

#### Log entries to inspect
- Global fetch log page under the **Sources** view: look for an `error_class` per row.
- Source-specific log link from its detail card: shows recent successful and failed fetch attempts.
- Standard logging output for fetch scheduler entries, backoff behavior, and transport-level connection failures.
- `/healthz` will not diagnose individual sources, but confirms whether the server started its listeners and migration succeeded.

#### Diagnostic commands
```text
curl -v http://your-host/sub/test-profile-id
curl -I https://the-source-url.example/feed.txt
curl -H "Authorization: Bearer YOUR_ACCESS_TOKEN" https://the-source-url.example/feed.txt
curl http://127.0.0.1:8080/healthz
```

#### Configuration fixes
- Set the correct `access_token` and any required headers in the source configuration.
- Add the upstream’s public hostname to `[server].allowed_hosts` if export/import links are built against a host the public listener does not serve.
- Temporarily enable `allow_private_urls = true` only in isolated test environments when the feed legitimately points at private addresses.
- Tune `[fetch]` TTL and retry behavior for flaky sources.
- Confirm that source URLs do not resolve to loopback/private IPs unless trusted.

#### Remediation steps
1. Confirm connectivity directly with `curl`, including required headers or basic auth.
2. Check whether the source returns HTML instead of URIs. If it does, update filters or disable the broken feed.
3. Inspect the global or per-source fetch logs for the latest failure reason.
4. Verify the source is enabled and its backoff has expired.
5. Retune TTL and pipeline drop rules if the source is noisy.
6. Disable or quarantine the source temporarily if it is consistently broken while you work on a replacement.

**Section sources**
- [USERGUIDE.md:1600-1650](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1600-L1650)
- [USERGUIDE.md:1866-1934](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1866-L1934)
- [crates/fumox-server/src/admin/handlers/logs.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/logs.rs#L1-L60)
- [crates/fumox-server/src/main.rs:243-297](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L243-L297)

### Symptom: Subscription responses fail, are empty, or carry warning/stale indicators

#### Likely causes
- Every surviving proxy is quarantined or removed.
- No proxies passed the pipeline’s protocol, regex, geo, deduplication, or sorting rules.
- A source is failing intermittently, and the cached subscription still contains only stale rows.
- The requested profile has an access token but the client did not supply it.
- The output format is unsupported or incorrectly specified; `?format=` itself is rejected by design.
- Stale-while-revalidate served cached data while a background refresh was in progress.

#### Log entries to inspect
- Profile-level subscription endpoint responses include headers such as:
  - `X-Fumox-Warning: all-proxies-quarantined`
  - `X-Fumox-Stale: true`
- Proxies’ history tab shows the last probe result and timeline.
- Fetch log shows which sources produced entries and whether those entries later disappeared during ingestion reconciliation.

#### Diagnostic commands
```text
curl -i http://127.0.0.1:8080/sub/test-profile-id
curl -i "http://127.0:0.1:8080/sub/test-profile-id?token=TOKEN_VALUE"
curl -s "http://127.0:0.1:8080/sub/test-profile-id?format=clash"
curl -s "http://127.0:0.1:8080/sub/test-profile-id?format="
curl -H "Authorization: Bearer TOKEN_VALUE" http://127.0:0.1:8080/sub/test-profile-id
```

#### Configuration fixes
- Add an access token to the profile or pass it in the query string or `Authorization` header.
- Remove invalid or overly restrictive pipeline filters.
- Ensure at least one source produces usable proxies and that they survive T1/T2 validation.
- Never use `?format=`; create a dedicated profile for each output format.

#### Remediation steps
1. Inspect response headers for `X-Fumox-Warning` and `X-Fumox-Stale`.
2. Open the profile in the admin panel and validate allowed protocols, countries, deduplication, and name template.
3. Validate a single source separately using its source test/dry-run path.
4. Check proxy history for `quarantine` or `removed`.
5. Wait for a background refresh or manually trigger a source refresh.
6. If the cache appears inconsistent, trigger a controlled restart so the server rebuilds its subscription cache.

**Section sources**
- [USERGUIDE.md:1866-1934](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1866-L1934)
- [docker-compose.yml:84-130](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L84-L130)

### Symptom: Proxies are unhealthy, stay quarantined, or never become ready

#### Likely causes
- T1 TCP/TLS probes fail because the proxy address is dead or the port is closed.
- T2 tunnel checks fail because meow-rs is down, misconfigured, or unreachable.
- The meow controller secret does not match what the kernel expects.
- The meow REST API address is wrong for the deployment type (container vs systemd).
- The meow test URL (`[meow].test_url`) is blocked in your network region.
- The proxy is on the fail ladder and waiting for its second-chance delay before being retried.
- XHTTP or other newer transports are stranded in `removed` until the appropriate meow version or revival utility handles them.

#### Log entries to inspect
- `fumox-probe` logs mention probe lanes, backoff, T1/T2 events, and meow retries.
- Individual proxy cards in the **Proxies** page show their status, latency, and failure timeline.
- `/healthz` can show geo-related health but does not reveal individual proxy health.

#### Diagnostic commands
```text
curl http://127.0.0.1:8080/healthz
sqlite3 /app/data/fumox.db "SELECT id, scheme, host, params, status FROM proxies LIMIT 20;"
docker compose logs --tail=200 fumox-probe
podman logs --latest -f fumox-probe
```

#### Configuration fixes
- Verify `[meow].api_addr`: in Docker Compose it must be reachable as `meow:9090`; elsewhere use the actual kernel address.
- Confirm `[meow].config_path` points to the shared volume path, normally `/shared/meow/meow.yaml`.
- Ensure `FUMOX_MEOW__API_TOKEN` matches between the probe and the meow-rs kernel.
- Adjust `[meow].test_url` if the default `https://www.gstatic.com/generate_204` is blocked.
- Review probe intervals and backoff configuration to avoid overloading fragile upstreams.
- For known stranded vless/XHTTP rows, use the provided revival script rather than manual status edits.

#### Remediation steps
1. Check whether T1 and T2 probes are both failing.
2. Confirm meow-rs is healthy and listening on its expected address.
3. Validate the meow controller secret and config path.
4. Check the probe container/service logs for REST API or config exchange errors.
5. Run the revival script in dry-run mode first when older meow versions left XHTTP proxies stranded.
6. After fixing underlying infrastructure, restart services so reconnection and lane assignments happen cleanly.

**Section sources**
- [USERGUIDE.md:1600-1680](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1600-L1680)
- [USERGUIDE.md:1866-1934](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1866-L1934)
- [docker-compose.yml:100-170](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L100-L170)
- [scripts/revive-xhttp-proxies.sh:1-75](https://github.com/viktor45/fumox/blob/main/scripts/revive-xhttp-proxies.sh#L1-L75)

### Symptom: The administration UI is slow

#### Likely causes
- Rendering thousands of proxies or heavy history data without filtering.
- Excessive fetch-log volume being scanned during page load.
- Expensive pipeline previews running against very large source snapshots.
- Large GeoLite2 `.mmdb` files or many pending egress geo resolutions.
- Database contention from simultaneous server and probe writers.
- Slow disk I/O, especially when volumes are thin-provisioned or on unreliable hosts.
- Running multiple smoke or staging stacks on the same machine without resource isolation.

#### Log entries to inspect
- Admin logs handler displays paginated global fetch logs with result, class, and source filters.
- Source-level logs use the same pagination engine, so extremely large historical feeds can slow browsing.
- Container/systemd logs may show delayed shutdown drains, migration locks, or long-running requests.

#### Diagnostic commands
```text
curl http://127.0.0.1:8080/healthz
sqlite3 /app/data/fumox.db ".schema"
sqlite3 /app/data/fumox.db "SELECT COUNT(*) FROM proxies; SELECT COUNT(*) FROM fetch_log;"
journalctl --user -u fumox-server -f --since="5 minutes ago"
docker compose logs --tail=500 fumox-server
```

#### Configuration fixes
- Enable filters in the admin logs and proxies views before rendering large datasets.
- Tune retention policies so `fetch_log` and probe history do not grow indefinitely.
- Keep busy timeout at the shipped default value so server and probe share the database safely.
- Avoid editing configuration while the UI is being polled; save changes only during a maintenance window.

#### Remediation steps
1. Refresh the page once after restarting services to eliminate transient startup queries.
2. Use filter parameters on the fetch-log or proxy list to narrow results.
3. Check whether a scheduled source refresh is running concurrently with the request.
4. Verify the database size and retention policy.
5. If the problem is confined to one environment, compare resources with the container smoke or smoke-up stand.
6. Reproduce the issue with minimal sources and pipelines, then add them back one at a time.

**Section sources**
- [crates/fumox-server/src/admin/handlers/logs.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/logs.rs#L1-L60)
- [USERGUIDE.md:1600-1680](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1600-L1680)
- [USERGUIDE.md:1866-1934](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1866-L1934)

### Symptom: Missing or stale MaxMind databases

#### Likely causes
- The `.mmdb` files are not in `[geo].db_dir`.
- Under Docker Compose, the directory is overridden to `/shared/geo`; placing files in `./config` does nothing.
- The server process lacks write permission to download new databases.
- The mirror is unreachable, rate-limited, or the release asset changed unexpectedly.
- `[geo].auto_download` is false but no files were provided.
- Only one of the expected databases was installed; the City database is required for country names, while the ASN database adds AS information.

#### Log entries to inspect
- Start-up geo download warnings or errors naming the file and failure reason.
- `/healthz` second line indicates geo health: `off`, `no databases`, `degraded`, or `ready`.
- Profiles with a country allowlist may fail to start when geo-enabled but missing the Country/City database.

#### Diagnostic commands
```text
curl -v http://127.0.0.1:8080/healthz
ls -l /shared/geo
docker compose exec server ls -la /shared/geo
sqlite3 /app/data/fumox.db "PRAGMA integrity_check;"
```

#### Configuration fixes
- Place canonical filenames in `[geo].db_dir`:
  - `GeoLite2-City.mmdb`
  - `GeoLite2-ASN.mmdb`
- Under Compose, put them in the `fumox-geo` volume mounted at `/shared/geo`, or remove the `FUMOX_GEO__DB_DIR` override and set `[geo].db_dir`.
- Set `[geo].auto_download = false` only if you will manage downloads yourself.
- Use `[geo].download_urls` to point at an alternative mirror when the built-in mirror is unavailable.

#### Remediation steps
1. Check `/healthz` to determine whether geo is off, missing, degraded, or ready.
2. Verify the directory and permissions for writing new database files.
3. Copy the `.mmdb` files into the correct volume under Compose.
4. Retry a restart; the server downloads missing databases at startup within `[geo].startup_download_budget_secs`.
5. If downloading remains blocked, provide your own MaxMind license or another working mirror.
6. Remember that `GeoLite2-Country.mmdb` is ignored; `GeoLite2-City.mmdb` carries the country information needed.

**Section sources**
- [README.md:31-58](https://github.com/viktor45/fumox/blob/main/README.md#L31-L58)
- [USERGUIDE.md:1600-1650](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1600-L1650)
- [docker-compose.yml:76-120](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L76-L120)
- [docker/README.md:54-86](https://github.com/viktor45/fumox/blob/main/docker/README.md#L54-L86)

### Symptom: Admin authentication issues

#### Likely causes
- No `[admin].token` is set: the panel is intentionally off and responds with 404.
- `[admin].secure_cookies = true` while reaching the panel over plain HTTP: browsers drop the session cookie.
- The reverse proxy changed the `Host` header or sent a cross-site origin, causing `err.cross_site`.
- The token was rotated without clearing active sessions; rotating invalidates sessions immediately.
- A non-browser integration POSTs with an `Origin` header whose host does not match the panel’s `Host`.

#### Log entries to inspect
- Log messages indicating the admin logged in.
- Cross-site rejection messages before CSRF and rate-limit evaluation.
- Redirects following a successful login when cookies are silently dropped.

#### Diagnostic commands
```text
curl -I http://127.0.0.1:8081/admin
curl -I http://127.0.0.1:8081/admin/login
curl -A "TestBrowser" http://127.0.0.1:8081/admin
curl -v -H "Sec-Fetch-Site: same-origin" http://127.0.0.1:8081/admin
```

#### Configuration fixes
- Set a strong `[admin].token`; placeholder values are rejected when bound to a non-loopback address.
- On plain HTTP panels, set `FUMOX_ADMIN__SECURE_COOKIES=false`.
- On TLS-terminated setups, set `FUMOX_ADMIN__SECURE_COOKIES=true`.
- Configure reverse-proxy trust settings:
  - `[server].trust_proxy_ips` and `[admin].trust_proxy_ips`.
  - `[server].trust_proxy_header` and `[admin].trust_proxy_header`.
  - `[server].allowed_hosts` and `[admin].allowed_hosts`.

#### Remediation steps
1. Confirm whether the admin panel is responding at all.
2. If it answers 404, configure `[admin].token`.
3. If login succeeds but redirects back to `/admin/login`, change `secure_cookies` for plain HTTP.
4. If you see `err.cross_site`, fix the reverse proxy’s forwarding behavior and send the panel’s own origin.
5. When rotating tokens, plan for a quiet window because active sessions are invalidated.

**Section sources**
- [README.md:59-92](https://github.com/viktor45/fumox/blob/main/README.md#L59-L92)
- [USERGUIDE.md:1866-1934](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1866-L1934)
- [docker-compose.yml:76-120](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L76-L120)
- [docker/README.md:86-134](https://github.com/viktor45/fumox/blob/main/docker/README.md#L86-L134)

### Symptom: Database migration errors

#### Likely causes
- A migration file changed after it had already been applied, making the stored migration checksum differ from the current file.
- Both the server and probe started at the same time and contended over migration lock files.
- The database is corrupted, missing, or not writable.
- A backup restore introduced a damaged or foreign schema.
- The application attempted migration while a writer still held the database.

#### Log entries to inspect
- Start-up messages about applied migrations differing from files.
- `SQLITE_BUSY` or locking errors during background retention sweeps or schema operations.
- Backup and restore scripts’ explicit error codes and reasons.

#### Diagnostic commands
```text
curl http://127.0.0.1:8080/healthz
sqlite3 /app/data/fumox.db "PRAGMA integrity_check;"
ls -l /app/data/fumox.db*
ls -l fumox.db-migrate.lock
journalctl -u fumox-server -u fumox-probe --since="10 minutes ago"
```

#### Configuration fixes
- Avoid manually editing migration files that have already been applied.
- Restore `[database].busy_timeout_ms` if it was removed or reduced too far.
- Enable `[database].allow_checksum_repair = true` for a single deliberate run only if you understand the risk.
- Stop the server and probe before repairing or restoring the database.

#### Remediation steps
1. Stop both server and probe.
2. Make a WAL-safe online backup before touching anything.
3. Re-apply the intended migration state using the repair binary:
   ```text
   cargo run -p fumox-core --bin repair_migration_checksums -- <database-path>
   ```
4. Restart the server; do not rely on a plain start if the backfill needs to run at process start.
5. If restoring from a snapshot, use the revive restore helper and verify its integrity checks.
6. Resume normal operation and monitor logs for migration and health readiness.

**Section sources**
- [USERGUIDE.md:1866-1934](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1866-L1934)
- [scripts/revive-xhttp-proxies.sh:1-60](https://github.com/viktor45/fumox/blob/main/scripts/revive-xhttp-proxies.sh#L1-L60)
- [docker-compose.yml:120-145](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L120-L145)

## Where to Look for Logs and Diagnostics

| Resource | Purpose | Notes |
|---|---|---|
| `/healthz` | Process health and geo readiness | Used by container healthchecks; exits 0 when OK |
| Global logs screen | View `fetch_log` across all sources | Supports result, class, and source filtering; keyset pagination |
| Per-source log link | Diagnose a specific feed | Shares the same cursor-based log navigation |
| Proxy detail/history | Inspect status, latency, probe history | Shows quarantine, removal, recovery, and speed traces |
| Container/systemd logs | Runtime logs for server and probe | `journalctl --user -u fumox-*` or `docker compose logs` |
| SQLite CLI | Database inspection and backups | Use `.backup`, not raw file copy; keep `-wal` and `-shm` intact |

```mermaid
flowchart TD
    Client["Operator or client"] --> Health["GET /healthz"]
    Operator["Operator"] --> AdminLogs["Admin logs screen"]
    Operator --> ProxyCard["Proxy detail/history"]
    Operator --> DBCLI["sqlite3 inspector"]
    AdminLogs --> FetchLog["Global and per-source fetch journal"]
    DBCLI --> WAL["WAL-safe online backup"]
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:243-297](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L243-L297)
- [crates/fumox-server/src/admin/handlers/logs.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/logs.rs#L1-L60)
- [USERGUIDE.md:1765-1800](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1765-L1800)

**Section sources**
- [crates/fumox-server/src/main.rs:42-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L42-L80)
- [crates/fumox-server/src/admin/handlers/logs.rs:1-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/logs.rs#L1-L140)
- [USERGUIDE.md:1765-1800](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1765-L1800)

## Repair Utilities Reference

### Revive XHTTP proxies
Use this script when older meow-rs versions stranded vless/XHTTP proxies in `removed` and a newer engine can handle them again. It is targeted: it operates on vless rows and supports adoption of unlinked rows only under deliberate options.

```text
# Dry run only
scripts/revive-xhttp-proxies.sh [--dry-run]

# Include unlinked rows and choose their source
scripts/revive-xhttp-proxies.sh --include-unlinked --adopt-source ID_OR_SLUG_OR_NAME [db]

# Restore from a previous snapshot
scripts/revive-xhttp-proxies.sh --restore BACKUP_FILE [db]
```

Key safeguards:
- Requires `sqlite3`.
- Takes a backup before modification.
- Refuses a missing or symlinked target, damaged file, or database still open.
- Validates the backup schema before restore.
- Reports when enqueue limits cap priority revival.

### Repair geo stamps
Use this when country, city, or ASN columns on older rows were paired with the wrong feed entries and need re-resolution from each proxy’s own host.

```text
# Always stop server and probe first
scripts/repair-geo-stamps.sh [path/to/fumox.db]
```

Important notes:
- Creates a restrictive backup beside the database.
- Refuses to run while a server or probe process is visible.
- Clears the three geo stamp columns.
- Requires a server restart after running so the startup geo backfill repopulates values.

### Migration checksum repair
Use this when a previously applied migration file changed after apply.

```text
cargo run -p fumox-core --bin repair_migration_checksums -- <db>
```

This tool:
- Refuses dirty or unapplied migration states.
- Fails when the write-ahead log cannot be checkpointed.
- Has a one-off configuration shortcut for the server, but prefer the explicit repair utility.

**Section sources**
- [scripts/revive-xhttp-proxies.sh:1-75](https://github.com/viktor45/fumox/blob/main/scripts/revive-xhttp-proxies.sh#L1-L75)
- [scripts/repair-geo-stamps.sh:1-70](https://github.com/viktor45/fumox/blob/main/scripts/repair-geo-stamps.sh#L1-L70)
- [USERGUIDE.md:1800-1865](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1800-L1865)

## Differentiating Failures Across Components

```mermaid
flowchart TD
    Start["Problem observed"] --> Public{"Response reachable?"}
    Public -->|No| Listener["Check server bind, ports, firewall, reverse proxy"]
    Listener --> Health["Run /healthz and container/systemd health"]
    Health --> Config["Check configuration, DB mount, permissions"]

    Public -->|Yes| Auth{"Profile requires a token?"}
    Auth -->|Missing| Token["Add ?token=... or Authorization header"]

    Auth -->|Present| Warning{"X-Fumox-Warning present?"}
    Warning -->|All quarantined| HealthCheck["Inspect probe, meow, T2 tests, proxy history"]

    Warning -->|Stale| Cache["Expectation: some sources may still be refreshing"]

    Warning -->|None| Format{"Output valid for client?"}
    Format -->|No| Pipeline["Validate pipeline, format profile, filters"]
    Format -->|Yes| Sources["Focus on fetch and parse layers"]

    Sources --> Fetcher["Fetcher logs: unreachable, unauthorized, private URL"]
    Fetcher --> Parsers["Parser logs: HTTP 200 but wrong content"]
    Parsers --> Ingestion["Ingestion: storage errors, wrong geo stamps, linkage loss"]
```

### Source fetcher
- Suspect when specific sources repeatedly show the same class of error in the fetch log.
- Common causes: authorization failures, private URL refusal, upstream timeouts, non-proxy content.
- Fix: credentials, headers, SSRF policy, TTL tuning, or disabling the source.

### Protocol parsers
- Suspect when the upstream returns HTTP 200 but the source reports a parse error.
- Causes include anti-bot pages, CDN stubs, unexpected serialization, or unsupported formats.
- Fix: inspect the response, update source configuration, adjust encoding/form detection, or replace the source.

### Health checker
- Suspect when `/sub` works but responses contain warnings about quarantined proxies.
- Differentiate T1 vs T2: T1 is basic reachability; T2 exercises the full tunnel through meow-rs.
- Fix probe schedules, meow configuration, controller secret, and test URL reachability.

### Response formatters
- Suspect when clients receive empty lists, incorrect formats, or stale data.
- Staleness is partly expected due to stale-while-revalidate caching behind `/sub`.
- Fix profile format, filters, pipeline rules, and cache refresh timing; avoid invalid format parameters.

```mermaid
flowchart TD
    RawSource["Raw source content"] --> FetcherNode["Fetcher"]
    FetcherNode --> Decoder["Decoder/encoding detection"]
    Decoder --> ParserNode["Parser"]
    ParserNode --> Normalized["Normalized proxy model"]
    Normalized --> Validator["Pipeline validators & filters"]
    Validator --> Formatter["Formatter"]
    Formatter --> Response["Final subscription response"]
```

**Diagram sources**
- [USERGUIDE.md:61-129](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L61-L129)
- [crates/fumox-core/src/ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs)
- [crates/fumox-core/src/parsers/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs)

**Section sources**
- [USERGUIDE.md:61-129](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L61-L129)
- [USERGUIDE.md:1866-1934](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1866-L1934)

## Safe Restart, Cache Clearing, and Reproducible Logs

### Controlled restart
Both binaries shut down gracefully on `SIGTERM`. Restart the whole stack only after stopping the component that owns the mutation, then restart the dependent components in the expected order.

```text
# Docker Compose
docker compose stop server probe
docker compose start server probe

# systemd podman quadlet
systemctl --user stop fumox-worker-pod.service
systemctl --user stop fumox-pod.service
systemctl --user start fumox-pod.service
systemctl --user start fumox-worker-pod.service
```

Avoid restarting frequently just to clear response caches. Fumox uses in-memory caches to answer requests faster while serving a stale-while-revalidate background refresh. A restart is appropriate when backend state, cache contents, or configuration genuinely changed.

### Capturing reproducible logs
1. Reproduce the issue once while observing live logs.
2. Capture standard logging output from both `fumox-server` and `fumox-probe`.
3. Record the exact `/sub` request and response headers without body content if possible.
4. Save fetch log excerpts filtered by result or source.
5. Collect the process start command and configuration path, but omit secrets such as tokens, access keys, and bearer headers.
6. Note deployment mode (Docker Compose, quadlet, systemd), operating system, image tag, and whether a smoke stand was used.
7. Redact sensitive URL parameters before sharing logs externally.

```text
journalctl --user -u fumox-server -u fumox-probe --since="10 minutes ago" --no-pager
docker compose logs --tail=300 fumox-server
docker compose logs --tail=300 fumox-probe
```

### Validating environment and mounts
Use the container smoke test to verify deployment-mount behavior independently of your application data.

```text
scripts/container-smoke.sh [image]
```

It validates:
- Container starts with realistic `/app/data` and `/app/config` mounts.
- `/healthz` responds.
- SQLite database file is created inside the writable data mount.
- A read-only data mount fails predictably instead of appearing alive while writing nothing.

The smoke-up helper creates a disposable stack with shifted ports and generated credentials when testing locally without touching the production stack.

```text
scripts/smoke-up.sh [--no-build] [--show-token]
```

**Section sources**
- [USERGUIDE.md:1900-1934](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1900-L1934)
- [scripts/container-smoke.sh:1-50](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L1-L50)
- [scripts/container-smoke.sh:52-128](https://github.com/viktor45/fumox/blob/main/scripts/container-smoke.sh#L52-L128)
- [scripts/smoke-up.sh:1-40](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L1-L40)
- [scripts/smoke-up.sh:42-110](https://github.com/viktor45/fumox/blob/main/scripts/smoke-up.sh#L42-L110)

## Conclusion
Use the symptom sections above to identify the boundary between network connectivity, configuration, ingestion, parsing, health checking, formatting, geolocation, administration, and database operations. Favor immutable deployment artifacts, predictable volumes, explicit reverse-proxy trust configuration, and reproducible logs. Before mutating the database, always back up with a WAL-safe operation and stop the relevant processes. After repairs, restart the affected services so background jobs, including source scheduling, geo backfill, retention sweeps, and proxy health lanes, begin fresh.