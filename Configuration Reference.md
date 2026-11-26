# Configuration Reference

<cite>
**Referenced Files in This Document **
- [config/app.toml](https://github.com/viktor45/fumox/blob/main/config/app.toml)
- [crates/fumox-core/src/config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [crates/fumox-core/src/config_writer.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Configuration File and Resolution Order](#configuration-file-and-resolution-order)
3. [Schema Overview](#schema-overview)
4. [Server Settings](#server-settings)
5. [Database Settings](#database-settings)
6. [Fetcher (Fetch) Settings](#fetcher-fetch-settings)
7. [Ingestion Settings](#ingestion-settings)
8. [Geo Enrichment Settings](#geo-enrichment-settings)
9. [Network and Speed Measurement Settings](#network-and-speed-measurement-settings)
10. [Admin Panel Settings](#admin-panel-settings)
11. [Probe Settings](#probe-settings)
12. [Meow Proxy Kernel Settings](#meow-proxy-kernel-settings)
13. [Retention Settings](#retention-settings)
14. [Logging Settings](#logging-settings)
15. [Validation Rules and Cross-Field Checks](#validation-rules-and-cross-field-checks)
16. [Environment Variables, Secrets, and SSRF Controls](#environment-variables-secrets-and-ssrf-controls)
17. [Hot Reload and Restart Behavior](#hot-reload-and-restart-behavior)
18. [Saving Through the Admin Interface](#saving-through-the-admin-interface)
19. [Examples: Minimal and Hardened Production Configurations](#examples-minimal-and-hardened-production-configurations)
20. [Troubleshooting Common Validation Failures](#troubleshooting-common-validation-failures)
21. [Conclusion](#conclusion)

## Introduction

This document is a configuration reference for Fumox. It covers every top-level section defined in `config/app.toml` and validated by `crates/fumox-core/src/config.rs`. The supported sections are:

| Section | Purpose |
| --- | --- |
| `server` | Public subscription listener, rate limits, host allowlist, and export ceiling |
| `database` | SQLite path, concurrency, durability, busy timeout, and migration checksum policy |
| `fetch` | HTTP source fetching: timeouts, response size limit, concurrency, retries, user agent, and IP family policy |
| `ingest` | Priority queue sizing, drop-gate behavior, and revive semantics for removed proxies |
| `geo` | MaxMind GeoLite2 enrichment, local cache, startup download budget, mirrors, and DNS timeout |
| `network` | SSRF DNS timeout, speed measurement targets, trace endpoint, and probe-facing network behavior |
| `admin` | Authentication token, session lifetime, rate limiting, locale directory, forwarded-header trust, and secure cookie behavior |
| `probe` | Health-check cycle schedule, quarantine ladder, private-target gate, heartbeat interval, concurrency, backlog guidance, and retention cadence |
| `meow` | meow-rs proxy kernel REST API address and authentication, configuration path, test URL(s), tunnel timeout, backoff, and IPv6 mode |
| `retention` | How long probe results, fetch logs, and removed proxies are kept |
| `log` | Console logging level per process: `fumox-server` (`log.server`) and `fumox-probe` (`log.probe`) |

All settings have built-in defaults. A project default may differ from a value written in `config/app.toml`: the file documents this project's shipped defaults; the code's built-in fallback is consulted when the key is absent.

**Section sources**
- [crates/fumox-core/src/config.rs:59-78](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L59-L78)

## Configuration File and Resolution Order

The TOML file is resolved in strongest-to-weakest order:

1. The `--config` CLI argument passed to either binary. An explicit flag must point to an existing file; otherwise loading fails with a “not found” error.
2. The `FUMOX_CONFIG` environment variable, if present and non-empty. An empty value is treated as unset.
3. The default path `config/app.toml`, resolved against the process working directory (`/app` inside the container).

If no file is supplied and `config/app.toml` does not exist, the service runs on built-in defaults plus any overrides provided through environment variables. This is a normal out-of-the-box run, not an error.

```mermaid
flowchart TD
    Flag["CLI --config"] --> Exists{"Exists?"}
    Exists -->|Yes| Loaded["Load TOML"]
    Exists -->|No| Err["Config file not found"]
    Flag -->|Not set| EnvVar["FUMOX_CONFIG"]
    EnvVar --> Empty{"Set and non-empty?"}
    Empty -->|Yes| EnvPath["Read path and require existence"]
    EnvPath --> Found{"Found?"}
    Found -->|Yes| Loaded
    Found -->|No| MissingEnv["Missing config set via env var"]
    EnvVar -->|No or empty| Default["config/app.toml"]
    Default --> Present{"Present?"}
    Present -->|Yes| Loaded
    Present -->|No| Defaults["Built-in defaults only"]
```

**Diagram sources**
- [crates/fumox-core/src/config.rs:113-154](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L113-L154)

### Environment Override Format

Every `FUMOX_*` environment variable is mapped to a dotted configuration path:

| Environment Variable Syntax | Mapped Configuration Path | Example |
| --- | --- | --- |
| `FUMOX_SECTION__KEY` | `section.key` | `FUMOX_ADMIN__TOKEN=secret` |
| Array values | JSON arrays | `FUMOX_SERVER__TRUST_PROXY_IPS='["10.0.0.0/8"]'` |
| Rate limits | Quoted strings such as `120/min` | `FUMOX_ADMIN__RATE_LIMIT="120/min"` |

Important notes:

- Arrays are **JSON arrays**, not comma-separated text (except `[meow].test_url`, which accepts either form).
- Section and key names become lowercase after processing.
- Unknown `FUMOX_*` variables stop the process. There are special exceptions for deployment-only environment names such as `FUMOX_PUBLIC_PORT` and `FUMOX_ADMIN_BIND`, whose purpose is outside application configuration.
- Once an environment variable shadows a setting, the admin settings editor marks that field read-only; editing it through the UI cannot persist into the file.

**Section sources**
- [crates/fumox-core/src/config.rs:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L12)
- [crates/fumox-core/src/config.rs:550-580](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L550-L580)
- [crates/fumox-core/src/config.rs:598-725](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L598-L725)

## Schema Overview

At the top level, `AppConfig` contains all accepted sections. Every struct uses unknown-field rejection, so a typo in a section name produces a configuration load error rather than silently ignoring the block.

```mermaid
classDiagram
    class AppConfig {
        +ServerConfig server
        +DatabaseConfig database
        +FetchConfig fetch
        +IngestConfig ingest
        +GeoConfig geo
        +NetworkConfig network
        +AdminConfig admin
        +ProbeConfig probe
        +MeowConfig meow
        +RetentionConfig retention
        +LogConfig log
        +ssrf_dns_timeout() Duration
    }

    ServerConfig
    DatabaseConfig
    FetchConfig
    IngestConfig
    GeoConfig
    NetworkConfig
    AdminConfig
    ProbeConfig
    MeowConfig
    RetentionConfig
    LogConfig

    AppConfig --> ServerConfig
    AppConfig --> DatabaseConfig
    AppConfig --> FetchConfig
    AppConfig --> IngestConfig
    AppConfig --> GeoConfig
    AppConfig --> NetworkConfig
    AppConfig --> AdminConfig
    AppConfig --> ProbeConfig
    AppConfig --> MeowConfig
    AppConfig --> RetentionConfig
    AppConfig --> LogConfig
```

**Diagram sources**
- [crates/fumox-core/src/config.rs:59-78](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L59-L78)
- [crates/fumox-core/src/config.rs:816-858](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L816-L858)
- [crates/fumox-core/src/config.rs:927-949](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L927-L949)
- [crates/fumox-core/src/config.rs:966-996](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L966-L996)
- [crates/fumox-core/src/config.rs:877-901](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L877-L901)
- [crates/fumox-core/src/config.rs:1017-1062](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1017-L1062)
- [crates/fumox-core/src/config.rs:1116-1186](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1116-L1186)
- [crates/fumox-core/src/config.rs:1236-1288](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1236-L1288)
- [crates/fumox-core/src/config.rs:1353-1425](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1353-L1425)
- [crates/fumox-core/src/config.rs:1450-1493](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1450-L1493)
- [crates/fumox-core/src/config.rs:1532-1549](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1532-L1549)
- [crates/fumox-core/src/config.rs:1595-1609](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1595-L1609)

**Section sources**
- [crates/fumox-core/src/config.rs:59-78](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L59-L78)

## Server Settings

| Option | Type | Default | Valid Values / Range | Purpose and Behavior |
| --- | --- | --- | --- | --- |
| `bind` | Socket address string | `0.0.0.0:8080` | Any bindable host:port | Public listener serving `/sub/{id}`, `/src/{id}`, `/healthz`, and the alive/export endpoints. |
| `trust_proxy_ips` | List of CIDRs or IPs | `[]` | Zero or more entries; no entry may cover all addresses | Reverse proxy CIDRs trusted to forward the real client identity. When empty, forwarded headers are ignored entirely. |
| `trust_proxy_header` | Enum | `none` | `none`, `xff`, `forwarded`, `both` | Which forwarded header names the rate-limit client. `both` requires both headers to agree. |
| `allowed_hosts` | List of hostname/IP strings | `[]` | Hostnames, IPv4 literals, or bracketed IPv6 literals; port suffixes are ignored with a warning | Permits specific `Host` headers. Empty means any host is accepted today; setting it pins export links to your own domain. |
| `export_max_rows` | Unsigned 32-bit integer | `50000` | `1..=4294967295` | Hard row ceiling on `/export/alive/{token}` and `/export/ready/{token}` bodies. These endpoints lack an upstream count cap, unlike `/sub` and `/src`. A value of zero is raised to one before use because SQLite treats zero or negative limits as unbounded. |
| `rate_limit` | Composite rate limit | `300/min` | Count `1..=1000000`; window is `sec`, `min`, `hour`, or `day` | Fixed-window, per-IP limit for public requests except failed token checks. A bare integer without a time unit reads as per minute. |
| `auth_fail_rate_limit` | Composite rate limit | `30/min` | Same range as `rate_limit` | Protects against brute-force attempts against protected profiles, driven by failed access-token checks returning HTTP 403. |

Interaction highlights:

- `trust_proxy_header` has no effect unless `trust_proxy_ips` also names a reverse proxy; otherwise the peer address is used regardless.
- A `trust_proxy_ips` entry covering every address (`/0` or `::/0`) fails startup validation because it lets any caller choose its own rate-limit key.
- Export endpoints are cached for 30 seconds, so body changes may lag behind real-time status updates.

Environment override syntax examples:

- `FUMOX_SERVER__BIND="0.0.0.0:8080"`
- `FUMOX_SERVER__ALLOWED_HOSTS='["fumox.example.com"]'`
- `FUMOX_SERVER__RATE_LIMIT="500/min"`

**Section sources**
- [config/app.toml:22-62](https://github.com/viktor45/fumox/blob/main/config/app.toml#L22-L62)
- [crates/fumox-core/src/config.rs:816-858](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L816-L858)
- [crates/fumox-core/src/config.rs:466-492](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L466-L492)

## Database Settings

| Option | Type | Default | Valid Values / Range | Purpose and Behavior |
| --- | --- | --- | --- | --- |
| `path` | Path string | `fumox.db` | Directory must exist and be writable | SQLite path using WAL mode. Relative paths resolve against the process working directory (`/app` inside the container). Both server and probe write this database, so they must share the same filesystem path. |
| `busy_timeout_ms` | Unsigned 32-bit milliseconds | `30000` | `100..=60000` | SQLite busy lock wait time. Required for two-process operation; without it the second process receives `SQLITE_BUSY` immediately instead of waiting. |
| `max_connections` | Unsigned 32-bit connections | `8` | `1..=1024` | SQLite connection pool size. Because SQLite serializes writes, performance gains from large values are uncommon past modest sizes. |
| `synchronous` | Enum | `normal` | `normal`, `full` | Durability mode. `normal` protects WAL files against process crashes; `full` performs `fsync` per commit and survives power loss or OS crash at higher cost. |
| `allow_checksum_repair` | Boolean | `false` | `true`, `false` | Whether a migration whose stored checksum no longer matches the source file may be re-stamped in place. Off by default to prevent accidentally treating a comment edit as a schema change. If mismatch occurs, start with the flag enabled for one run only, or use the repair utility. |

Security and durability note:

Changing `synchronous` to `full` is a deployment decision affecting every committed transaction. It should match the backup strategy and expected failure modes rather than being selected purely for performance benchmarks.

Environment override syntax examples:

- `FUMOX_DATABASE__PATH="/shared/fumox.db"`
- `FUMOX_DATABASE__BUSY_TIMEOUT_MS=60000`
- `FUMOX_DATABASE__MAX_CONNECTIONS=16`

**Section sources**
- [config/app.toml:66-117](https://github.com/viktor45/fumox/blob/main/config/app.toml#L66-L117)
- [crates/fumox-core/src/config.rs:915-951](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L915-L951)
- [crates/fumox-core/src/config.rs:927-949](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L927-L949)

## Fetcher (Fetch) Settings

| Option | Type | Default | Valid Values / Range | Purpose and Behavior |
| --- | --- | --- | --- | --- |
| `connect_timeout_secs` | Unsigned seconds | `10` | `1..=600` | Maximum time waiting to connect to a feed or external resource. |
| `read_timeout_secs` | Unsigned seconds | `30` | `1..=3600` | Response-read timeout for source fetches. |
| `max_response_bytes` | Unsigned bytes | `10485760` | Minimum `1024`; no upper bound | Decompression-bomb guard. Prevents extremely large feeds from consuming memory. |
| `max_concurrency` | Unsigned usize | `4` | `1..=1024` | Parallel outbound HTTP requests. Higher values can trigger upstream rate limiting or 429 responses; lower values can stall feeds with many URLs. |
| `max_retries` | Unsigned 32-bit retries | `2` | `0..=16` | Applies only to recoverable error classes such as network or server errors. |
| `retry_base_backoff_ms` | Unsigned milliseconds | `500` | `0..=60000` | Base delay for exponential retry backoff. Zero means no delay before the first attempt. |
| `user_agent` | String | `"fumox/0.2.0"` | No parser range | User-Agent sent with feed requests. Built-in default comes from the binary version; removing the line restores compile-time derivation. Per-source headers take precedence. |
| `ip_family` | Enum | `any` | `any`, `ipv4`, `ipv6` | Default IP protocol family for resolving feed targets. `any` is dual-stack, preferring IPv4 then falling back to IPv6. The chosen family is strict: if no address exists in that family, resolution fails. |

SSRF-related behavior is shared with the `network.dns_timeout_secs` setting: the SSRF pipeline resolves a supplied hostname before dialing, preventing direct IP bypass for named hosts.

Environment override syntax examples:

- `FUMOX_FETCH__CONNECT_TIMEOUT_SECS=30`
- `FUMOX_FETCH__MAX_RESPONSE_BYTES=20971520`
- `FUMOX_FETCH__IP_FAMILY="ipv4"`

**Section sources**
- [config/app.toml:121-161](https://github.com/viktor45/fumox/blob/main/config/app.toml#L121-L161)
- [crates/fumox-core/src/config.rs:966-996](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L966-L996)

## Ingestion Settings

| Option | Type | Default | Valid Values / Range | Purpose and Behavior |
| --- | --- | --- | --- | --- |
| `refresh_check_limit` | Unsigned 32-bit rows | `100` | `0..=10000` | Number of newly inserted `unknown` proxies queued per source refresh. Zero means they are not enqueued for priority checking. |
| `drop_gate` | Boolean | `true` | `true`, `false` | Controls whether a pipeline `drop` rule actively removes alive proxies belonging to that source. With `true`, a removed-or-lost proxy is deleted during the next refresh once the rule applies. With `false`, probes remove it after repeated failures. |
| `removed_as_unknown` | Boolean | `false` | `true`, `false` | Determines what happens when a `removed` proxy reappears in a feed. `false` keeps it terminal until manually reset or purged. `true` resets fail counters and quarantine state to pristine `unknown` and requeues it for probing. |

Cross-field safety:

The loader validates that the priority queue drains faster than it is populated. Specifically, the hourly drain rate derived from `probe.sample_size` and `probe.cycle_interval_secs` must not be smaller than `ingest.refresh_check_limit`; otherwise the queue grows without bound.

Environment override syntax examples:

- `FUMOX_INGEST__REFRESH_CHECK_LIMIT=50`
- `FUMOX_INGEST__DROP_GATE=true`
- `FUMOX_INGEST__REMOVED_AS_UNKNOWN=true`

**Section sources**
- [config/app.toml:162-206](https://github.com/viktor45/fumox/blob/main/config/app.toml#L162-L206)
- [crates/fumox-core/src/config.rs:877-901](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L877-L901)
- [crates/fumox-core/src/config.rs:493-516](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L493-L516)

## Geo Enrichment Settings

| Option | Type | Default | Valid Values / Range | Purpose and Behavior |
| --- | --- | --- | --- | --- |
| `enabled` | Boolean | `true` | `true`, `false` | Enables MaxMind GeoLite2 lookup by node IP, exposing country, city, and AS data. If no usable database file is available, enrichment disables itself with a warning but the server remains running. |
| `db_dir` | Path string | `config` | Existing directory required | Directory containing `.mmdb` databases. Relative paths resolve against the process working directory (`/app` in containers). In production, mount an absolute path to a read-only volume. |
| `cache_max_entries` | Unsigned entries | `16384` | `0..=10000000` | In-memory moka cache capacity for host→geo verdicts. Entries are small, typically a few megabytes even at maximum capacity. |
| `cache_ttl_secs` | Unsigned seconds | `21600` | `1..=2592000` | TTL for positive and negative geo lookups (default six hours). Expired entries are re-resolved without restarting the process. |
| `dns_timeout_secs` | Unsigned seconds | `5` | `1..=60` | Timeout for DNS resolution during geolocation enrichment. |
| `startup_download_budget_secs` | Unsigned seconds | `60` | `0..=300` | Startup phase waits up to this duration for missing GeoLite2 downloads while binding listeners. After budget expiry, download continues in the background and the current run starts without geo enrichment. |
| `auto_download` | Boolean | `true` | `true`, `false` | Whether the server downloads GeoLite2 databases at startup when files are missing or stale. With `false`, the operator provides `.mmdb` files externally and fumox never writes to `db_dir`. |
| `download_urls` | Map | P3TERX GitHub releases | Absolute HTTPS URLs keyed by filename | Download mirrors for `GeoLite2-City.mmdb` and `GeoLite2-ASN.mmdb`. Operators may replace them with internal mirrors or their own MaxMind-hosted archives. |
| `sha256` | Optional map | Not enabled | Filename → SHA-256 string | When provided, a downloaded database installs only if its hash matches. Unlisted files install after basic format validation. Use when hosting custom mirrors. |

Important operational note for Docker Compose deployments:

The compose stack overrides `geo.db_dir` through the `FUMOX_GEO__DB_DIR` environment variable, so the TOML value is not applied there. Database files belong in the `fumox-geo` volume mounted at `/shared/geo`.

**Section sources**
- [config/app.toml:208-275](https://github.com/viktor45/fumox/blob/main/config/app.toml#L208-L275)
- [crates/fumox-core/src/config.rs:1017-1062](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1017-L1062)
- [crates/fumox-core/src/config.rs:1082-1101](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1082-L1101)

## Network and Speed Measurement Settings

| Option | Type | Default | Valid Values / Range | Purpose and Behavior |
| --- | --- | --- | --- | --- |
| `dns_timeout_secs` | Unsigned seconds | `0` | `0..=60` | Timeout for the SSRF address policy resolver. Zero means inherit from `geo.dns_timeout_secs`; final value is at least one second. Used by both the probe's target gate and the server's fetcher. |
| `speed_enabled` | Boolean | `true` | `true`, `false` | Enables download speed measurement for proxies passing T2 delay checks. Result is stored as `speed_mbps` and `speed_at` on the proxy row. A failed measurement does not change proxy status. |
| `speed_url` | URL string | Cloudflare speed endpoint | Must contain `{bytes}` placeholder; optional `{rand}` | Primary synthetic download endpoint accessed through the proxy under test. |
| `speed_backup_url` | URL string | Edge compute speed endpoint | May be empty to disable; otherwise same contract as primary | Retry endpoint when the primary request fails over HTTP, connect, TLS, or read. |
| `speed_bytes` | Unsigned bytes | `26214400` | `1..=1073741824` | Payload size sent as `{bytes}`. Smaller sizes reduce throughput precision rather than cause hangs because a time ceiling applies. |
| `speed_time_ceiling_secs` | Unsigned seconds | `15` | `1..=600` | Maximum time spent measuring one download. Partial payloads still produce a truthful throughput measurement. |
| `speed_concurrency` | Unsigned usize | `4` | `1..=16` | Concurrent speed measurements. Each uses a listener declared in the meow bootstrap configuration. Container quotas are sized around the default `4`. |
| `speed_interval_secs` | Unsigned seconds | `86400` | `60..=604800` | Minimum interval between fresh speed measurements. Daily re-measures avoid wasting proxy traffic on numbers that rarely change overnight. |
| `trace_url` | URL string | Cloudflare trace endpoint | Must be valid absolute `http(s)` URL with a host | Trace endpoint fetched through the freshly checked proxy; returns key-value facts about egress identity. |
| `trace_fields` | Comma-separated string or array | `["ip","colo","loc","warp","http","tls","fl","gateway"]` | Lowercase identifiers | Selected fields from the trace answer. The first four map to dedicated columns; additional fields are stored as one JSON object. Empty disables trace collection. |

Validation constraints include requiring only `http` or `https` schemes and disallowing hostless URLs. Unknown template placeholders other than `{bytes}` and `{rand}` also fail configuration loading.

Environment override syntax examples:

- `FUMOX_NETWORK__DNS_TIMEOUT_SECS=10`
- `FUMOX_NETWORK__SPEED_ENABLED=false`
- `FUMOX_NETWORK__TRACE_URL="https://custom-trace.example.org/trace"`

**Section sources**
- [config/app.toml:277-408](https://github.com/viktor45/fumox/blob/main/config/app.toml#L277-L408)
- [crates/fumox-core/src/config.rs:1116-1186](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1116-L1186)
- [crates/fumox-core/src/config.rs:236-297](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L236-L297)
- [crates/fumox-core/src/config.rs:155-163](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L155-L163)

## Admin Panel Settings

| Option | Type | Default | Valid Values / Range | Purpose and Behavior |
| --- | --- | --- | --- | --- |
| `enabled` | Boolean | `true` | `true`, `false` | Whether the admin panel is active. A falsy panel answers 404. |
| `token` | Secret string | Empty string | Any secret value | Acts as the panel password. An empty string or the placeholder `"change-me"` completely disables the panel until a real value is set. On loopback, the placeholder only disables the panel; on non-loopback binds it triggers a startup error. |
| `bind` | Socket address string | `127.0.0.1:8081` | Bindable host:port | Separate listener for the admin panel. It must not be directly exposed to untrusted networks unless explicitly configured behind a reverse proxy with its own security controls. |
| `session_ttl_hours` | Unsigned hours | `168` | `1..=8760` | Lifetime of the admin session cookie, capped at one year. |
| `rate_limit` | Composite rate limit | `120/min` | Count `1..=1000000`; window `sec/min/hour/day` | Per-IP rate limit for admin endpoints except login. |
| `login_rate_limit` | Composite rate limit | `5/min` | Same range as `rate_limit` | Stricter per-IP rate limit protecting the login form against brute-force attacks. |
| `locales_dir` | Path string | `locales` | Directory containing `<code>.toml` files | Locale catalogs loaded at restart. Current selection comes from a `lang` cookie. Missing codes fall back to a default language. |
| `trust_proxy_ips` | List of CIDRs or IPs | `[]` | Zero or more non-wildcard entries | Trusted reverse proxy addresses for the admin panel's per-IP rate limit. Empty means forwarded headers are ignored. |
| `trust_proxy_header` | Enum | `none` | `none`, `xff`, `forwarded`, `both` | Which forwarding header names the admin per-IP key. |
| `allowed_hosts` | List of hostnames/IP strings | `[]` | Hostname or literal IP list | Per-request host allowlist for the admin panel. Empty accepts any host. |
| `secure_cookies` | Boolean | `false` | `true`, `false` | Set to `true` only when TLS terminates at a reverse proxy reaching the admin listener over HTTPS. Plain HTTP ignores `Secure` cookies and causes redirects loops. |

Critical security behaviors:

- Without `allowed_hosts`, the `/export/alive/{token}` and `/export/ready/{token}` export URLs and some rendered admin URLs can reflect whatever `Host` header reaches the listener.
- Behind a reverse proxy, both `server.trust_proxy_ips`/`admin.trust_proxy_ips` and `server.allowed_hosts`/`admin.allowed_hosts` normally need to be set correctly.
- The server refuses to start when `admin.enabled` is true, `admin.token` is unset or equals the placeholder, and `admin.bind` is not loopback.
- Setting `secure_cookies=true` behind plain HTTP prevents successful login because browsers do not accept `Secure` cookies over unencrypted connections.

Environment override syntax examples:

- `FUMOX_ADMIN__TOKEN="<strong-secret>"`
- `FUMOX_ADMIN__BIND="127.0.0.1:8081"`
- `FUMOX_ADMIN__SECURE_COOKIES=true`
- `FUMOX_ADMIN__ALLOWED_HOSTS='["fumox.example.com"]'`

**Section sources**
- [config/app.toml:409-453](https://github.com/viktor45/fumox/blob/main/config/app.toml#L409-L453)
- [crates/fumox-core/src/config.rs:1236-1288](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1236-L1288)
- [crates/fumox-core/src/config.rs:165-194](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L165-L194)

## Probe Settings

| Option | Type | Default | Valid Values / Range | Purpose and Behavior |
| --- | --- | --- | --- | --- |
| `cycle_interval_secs` | Unsigned seconds | `60` | `1..=86400` | Interval between probe cycles. |
| `sample_size` | Unsigned 32-bit samples | `50` | `0..=100000` | Number of proxies randomly sampled per cycle. Zero pauses sample processing and quarantine draining. |
| `fail_limit` | Unsigned 32-bit failures | `2` | `1..=32` | Consecutive failed checks before quarantine. New proxies begin with T1 checks; T2 failures contribute to the same counter. |
| `connect_timeout_secs` | Unsigned seconds | `5` | `1..=600` | T1 TCP connect timeout. |
| `tls_timeout_secs` | Unsigned seconds | `5` | `1..=600` | T1 TLS handshake timeout. |
| `concurrency` | Unsigned usize | `8` | `1..=1024`; value below one raises to one | Outbound connection concurrency. The admin backlog banner caps recommendations at 64 even when queue depth suggests higher. |
| `heartbeat_interval_secs` | Unsigned seconds | `30` | `1..=86400`; runtime raises values below five to five | Probe heartbeat cadence. Under ten seconds saves little because metadata-key push frequency and admin death detection already operate above that cadence. |
| `second_chance_min_hours` | Unsigned hours | `2` | `0..=8760` | Minimum scheduling window for quarantined proxy rechecks after quarantine. |
| `second_chance_spread_hours` | Unsigned hours | `1` | `0..=8760` | Randomized spread added to the minimum. Zero schedules all quarantined proxies exactly at the minimum, causing burstiness. |
| `recheck_delays_secs` | Integer array | `[900]` | Up to 16 entries; each `1..=2592000` seconds | Staircase of increasing delays between failed quarantine rechecks. The last step permanently removes the proxy. Empty array deletes immediately after a failed second chance. |
| `queue_stale_days` | Unsigned days | `7` | `0..=365`; zero reads as one | Age threshold for priority-queue entries. Old rows are purged during daily rotation. |
| `backlog_target_drain_minutes` | Unsigned minutes | `60` | `5..=1440` | Target drain time shown in the admin probe page. When current settings exceed it, the page recommends concrete changes to `sample_size`, `cycle_interval_secs`, or `concurrency`. |
| `retention_interval_secs` | Unsigned seconds | `86400` | `60..=604800` | Retention rotation cadence. Eight-six-thousand-four-hundred pairs it with daily retention windows. |
| `allow_private_targets` | Boolean | `false` | `true`, `false` | By default, the probe rejects loopback, link-local, RFC1918, and CGNAT targets originating from feeds. Enabling allows connecting to private networks, which is only appropriate for isolated test infrastructure where all feed-supplied targets are known-safe. |

Private targets interact directly with SSRF protection: enabling this flag opens outbound targeting beyond public addresses and should be treated as an explicit security opt-in.

Environment override syntax examples:

- `FUMOX_PROBE__CONCURRENCY=16`
- `FUMOX_PROBE__FAIL_LIMIT=1`
- `FUMOX_PROBE__ALLOW_PRIVATE_TARGETS=false`

**Section sources**
- [config/app.toml:455-615](https://github.com/viktor45/fumox/blob/main/config/app.toml#L455-L615)
- [crates/fumox-core/src/config.rs:1353-1425](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1353-L1425)

## Meow Proxy Kernel Settings

| Option | Type | Default | Valid Values / Range | Purpose and Behavior |
| --- | --- | --- | --- | --- |
| `api_addr` | Socket address string | `127.0.0.1:9090` | Bound socket address | REST API address of the meow-rs proxy kernel. Fumox does not manage meow-rs lifecycle; it calls the API and reloads configuration through `PUT /configs`. |
| `api_token` | Secret string | Empty string | Any secret or empty string | Access token sent as `Authorization: Bearer` to meow-rs. Empty leaves meow-rs unauthenticated for that controller path. Never expose the API address directly. |
| `config_path` | Path string | `/shared/meow.yaml` | Readable file path | Location of meow-rs's own YAML configuration in the typical Compose layout. Adjust when volumes are rearranged. |
| `test_url` | String, array, or comma-separated string | `["https://www.gstatic.com/generate_204"]` | One or more absolute `http(s)` URLs | Endpoints tested through the proxy under test. One address is picked per cycle. Invalid scheme, empty host, or private IP (unless allowed) fails loading. |
| `timeout_secs` | Unsigned seconds | `7` | `1..=600` | Delay check timeout and proxy tunnel budget. A separate HTTP client timeout adds margin above this value. |
| `backoff_initial_secs` | Unsigned seconds | `60` | `1..=86400` | Backoff delay when meow-rs is unavailable. Doubles per consecutive failure until reaching the maximum. |
| `backoff_max_secs` | Unsigned seconds | `900` | `1..=86400` | Upper bound of the exponential backoff. Cannot be less than `backoff_initial_secs`; otherwise loading fails. |
| `ipv6` | Boolean | `false` | `true`, `false` | Controls whether AAAA records are queried when meow constructs configuration. Because proxy addresses are pinned to vetted IP literals, changing it matters mainly for IPv6-only egress or an AAAA-only test URL. |

The loader validates the ordering of meow backoff settings and enforces strict URL contracts for `test_url` entries.

Environment override syntax examples:

- `FUMOX_MEOW__API_ADDR="127.0.0.1:9090"`
- `FUMOX_MEOW__API_TOKEN="<meow-token>"`
- `FUMOX_MEOW__TEST_URL='["https://example.test/ok"]'`

**Section sources**
- [config/app.toml:616-664](https://github.com/viktor45/fumox/blob/main/config/app.toml#L616-L664)
- [crates/fumox-core/src/config.rs:1450-1493](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1450-L1493)
- [crates/fumox-core/src/config.rs:1605-1690](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1605-L1690)

## Retention Settings

| Option | Type | Default | Valid Values / Range | Purpose and Behavior |
| --- | --- | --- | --- | --- |
| `probe_results_days` | Unsigned days | `7` | `1..=3650` | Days of probe result history retained. Below one is rejected. |
| `fetch_log_days` | Unsigned days | `7` | `1..=3650` | Days of source-fetch logs retained. |
| `removed_proxies_days` | Unsigned days | `0` | `0..=3650` | Automatic purge age for proxies remaining in `removed` status. Zero disables automatic purge, keeping them reversible through the admin panel indefinitely. The server sweep performs this cleanup, not the probe daemon. |

Retention rotation for `probe_results_days` and `fetch_log_days` generally runs daily to align with the one-day rotation cadence expected elsewhere in the system.

Environment override syntax examples:

- `FUMOX_RETENTION__PROBE_RESULTS_DAYS=30`
- `FUMOX_RETENTION__FETCH_LOG_DAYS=30`
- `FUMOX_RETENTION__REMOVED_PROXIES_DAYS=90`

**Section sources**
- [config/app.toml:666-686](https://github.com/viktor45/fumox/blob/main/config/app.toml#L666-L686)
- [crates/fumox-core/src/config.rs:1532-1549](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1532-L1549)
- [crates/fumox-core/src/config.rs:441-451](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L441-L451)

## Logging Settings

| Option | Type | Default | Valid Values | Purpose and Behavior |
| --- | --- | --- | --- | --- |
| `server` | Log level string | `info` | `error`, `warn`, `info`, `debug`, `trace` | Console log level for `fumox-server`. |
| `probe` | Log level string | `info` | Same levels | Console log level for `fumox-probe`. |

Each process reads its own key. Full `RUST_LOG` directives take precedence over the configuration file. At `info`, the probe writes a periodic progress message; moving to `warn` suppresses it.

Environment override syntax example:

- `FUMOX_LOG__SERVER="debug"`
- `FUMOX_LOG__PROBE="warn"`

**Section sources**
- [config/app.toml:688-712](https://github.com/viktor45/fumox/blob/main/config/app.toml#L688-L712)
- [crates/fumox-core/src/config.rs:1557-1609](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1557-L1609)

## Validation Rules and Cross-Field Checks

Configuration loading performs two kinds of validation:

1. Per-field validation and parsing, including enum checks, URL parsing, boolean/string/range parsing, and type-specific deserialization.
2. Post-parsing cross-field validation through `AppConfig::validate`, which runs bounds checks and semantic relationships.

### Numeric Bounds Checking

Every numeric setting has an accepted range corresponding to the admin editor's form bounds. Values outside these ranges fail startup, ensuring that a value the editor would reject cannot sneak through via direct file edits. Representative rules:

| Setting Path | Accepted Range | Rationale |
| --- | --- | --- |
| `server.export_max_rows` | `1..=4294967295` | Prevents SQLite interpreting zero or negative limits as unlimited exports |
| `server.rate_limit.limit` | `1..=1000000` | Guards against unreasonable public traffic ceilings |
| `server.auth_fail_rate_limit.limit` | `1..=1000000` | Brute-force throttle ceiling |
| `database.busy_timeout_ms` | `100..=60000` | Two-process SQLite locking requirement |
| `database.max_connections` | `1..=1024` | SQLite connection pool |
| `fetch.connect_timeout_secs` | `1..=600` | Source connectivity budget |
| `fetch.read_timeout_secs` | `1..=3600` | Source read budget |
| `fetch.max_response_bytes` | minimum `1024` | Decompression-bomb defense |
| `fetch.max_concurrency` | `1..=1024` | Feed fetcher parallelism |
| `fetch.max_retries` | `0..=16` | Retry limiter |
| `fetch.retry_base_backoff_ms` | `0..=60000` | Exponential retry base |
| `ingest.refresh_check_limit` | `0..=10000` | Priority queue enqueue ceiling |
| `geo.cache_max_entries` | `0..=10000000` | In-memory geo cache size |
| `geo.cache_ttl_secs` | `1..=2592000` | Geo verdict lifetime |
| `geo.dns_timeout_secs` | `1..=60` | Geo DNS query timeout |
| `geo.startup_download_budget_secs` | `0..=300` | Startup download budget |
| `network.dns_timeout_secs` | `0..=60` | SSRF resolution timeout |
| `network.speed_bytes` | `1..=1073741824` | Speed payload size |
| `network.speed_time_ceiling_secs` | `1..=600` | Speed measurement deadline |
| `network.speed_concurrency` | `1..=16` | Parallel speed tests |
| `network.speed_interval_secs` | `60..=604800` | Speed measurement cooldown |
| `admin.session_ttl_hours` | `1..=8760` | Session cookie lifetime, max one year |
| `admin.rate_limit.limit` | `1..=1000000` | Admin endpoint throttle |
| `admin.login_rate_limit.limit` | `1..=1000000` | Login brute-force throttle |
| `probe.cycle_interval_secs` | `1..=86400` | Probe cadence |
| `probe.sample_size` | `0..=100000` | Sample work per cycle |
| `probe.fail_limit` | `1..=32` | Quarantine transition threshold |
| `probe.connect_timeout_secs` | `1..=600` | Probe connectivity budget |
| `probe.tls_timeout_secs` | `1..=600` | Probe TLS budget |
| `probe.concurrency` | `1..=1024` | Probe outbound parallelism |
| `probe.heartbeat_interval_secs` | `1..=86400` | Admin heartbeat monitoring cadence |
| `probe.second_chance_min_hours` | `0..=8760` | Quarantine recovery baseline |
| `probe.second_chance_spread_hours` | `0..=8760` | Quarantine jitter budget |
| `probe.queue_stale_days` | `0..=365` | Priority queue lifetime |
| `probe.retention_interval_secs` | `60..=604800` | Retention rotation cadence |
| `probe.backlog_target_drain_minutes` | `5..=1440` | Suggested backlog tuning target |
| `meow.timeout_secs` | `1..=600` | Tunnel budget |
| `meow.backoff_initial_secs` | `1..=86400` | Backoff floor |
| `meow.backoff_max_secs` | `1..=86400` | Backoff ceiling |
| `retention.probe_results_days` | `1..=3650` | Probe result retention |
| `retention.fetch_log_days` | `1..=3650` | Fetch log retention |
| `retention.removed_proxies_days` | `0..=3650` | Removed proxy purge age |

### Cross-Field Constraints

| Constraint | Rule | Failure Message |
| --- | --- | --- |
| Meow backoff ordering | `meow.backoff_max_secs >= meow.backoff_initial_secs` | Names both invalid values |
| Placeholder admin token exposure | Enabled panel + placeholder token + non-loopback bind | Startup aborts unless token is replaced or panel disabled |
| Private test URL in meow | `meow.test_url` entries resolve to loopback/RFC1918/link-local unless `probe.allow_private_targets=true` | Fails unless the flag explicitly allows private targets |
| Speed/trace URL contract | Speed and trace URLs must be valid `http(s)` with a host; speed URLs must contain `{bytes}` and only expand `{bytes}` and `{rand}` | Names the offending setting |
| Trusted proxy CIDRs | Both `server.trust_proxy_ips` and `admin.trust_proxy_ips` entries must be valid CIDRs or host addresses, and none may be wildcard (`/0`) | Names the invalid entry |
| Priority queue drain rate | Hourly drain derived from `probe.sample_size` and `probe.cycle_interval_secs` must handle `ingest.refresh_check_limit` | Names the setting and its conflicting parameters |

```mermaid
flowchart TD
    LoadTOML["Load TOML"] --> MergeEnv["Merge environment variables"]
    MergeEnv --> ParseConfig["Parse and deserialize"]
    ParseConfig --> ValidateBounds["Validate numeric bounds"]
    ValidateBounds --> CrossChecks["Cross-field checks"]
    CrossChecks --> TokenCheck{"Enabled panel<br/>placeholder token<br/>non-loopback bind?"}
    TokenCheck -->|Yes| Error1["Startup error"]
    TokenCheck -->|No| TrustProxyCheck{"Wildcard trusted CIDR?"}
    TrustProxyCheck -->|Yes| Error2["Invalid CIDR"]
    TrustProxyCheck -->|No| MeowURLCheck{"Private test URL<br/>private gate disabled?"}
    MeowURLCheck -->|Yes| Error3["Unsafe test URL"]
    MeowURLCheck -->|No| QueueCheck{"Priority queue drains?"}
    QueueCheck -->|No| Error4["Queue grows without bound"]
    QueueCheck -->|Yes| Ready["LoadedConfig"]
```

**Diagram sources**
- [crates/fumox-core/src/config.rs:165-194](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L165-L194)
- [crates/fumox-core/src/config.rs:298-317](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L298-L317)
- [crates/fumox-core/src/config.rs:466-516](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L466-L516)

**Section sources**
- [crates/fumox-core/src/config.rs:165-194](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L165-L194)
- [crates/fumox-core/src/config.rs:204-297](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L204-L297)
- [crates/fumox-core/src/config.rs:298-516](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L298-L516)

## Environment Variables, Secrets, and SSRF Controls

### Secret Handling

Two credentials appear in configuration:

| Secret | Where Stored | Redacted Output |
| --- | --- | --- |
| `admin.token` | `admin.token` | Replaced by a redaction marker in printed configuration dumps |
| `meow.api_token` | `meow.api_token` | Also redacted in printed configuration dumps |

These are the only secrets embedded in the application configuration model documented here. Deployment secrets managed externally (for example, the container’s compose configuration or operating-system secret stores) should not be duplicated unnecessarily.

### SSRF Protection Layers

| Layer | Controlled By | Behavior |
| --- | --- | --- |
| Source and probe address resolution | `network.dns_timeout_secs` | DNS resolution is performed as part of the address policy before dialing. |
| Public listener host validation | `server.allowed_hosts` | Can restrict `/export/alive` and `/export/ready` URLs to the operator's domain. |
| Forwarded client identity | `server.trust_proxy_ips` and `server.trust_proxy_header` | Only declared proxy addresses and headers may affect the public per-IP rate limit. |
| Admin forwarded client identity | `admin.trust_proxy_ips` and `admin.trust_proxy_header` | Same trust contract for admin per-IP rate limiting. |
| Private probe targets | `probe.allow_private_targets` | Rejects loopback, link-local, RFC1918, and CGNAT targets from feeds by default. |
| Meow test URL destinations | `meow.test_url` | Private IPs fail unless `probe.allow_private_targets=true`. |
| Speed/trace URL contract | `network.speed_url`, `network.speed_backup_url`, `network.trace_url` | Restricted to valid `http(s)` URLs with a hostname; unknown template tokens are rejected. |
| Geo DNS resolution | `geo.dns_timeout_secs` | Separate timeout from the SSRF resolution path. |

### Safe Operation Checklist

- Put a real value in `admin.token` before exposing the admin listener beyond loopback.
- Set `server.allowed_hosts` and `admin.allowed_hosts` to the intended public hostname when reachable through a reverse proxy.
- Add only the reverse proxy's CIDR to `server.trust_proxy_ips` and `admin.trust_proxy_ips`.
- Choose `trust_proxy_header` only after confirming the reverse proxy configuration.
- Keep `probe.allow_private_targets=false` unless every feed-supplied target is known to belong to your infrastructure.
- Set `admin.secure_cookies=true` only when the admin listener is reached via TLS terminated at a reverse proxy.

**Section sources**
- [crates/fumox-core/src/config.rs:727-740](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L727-L740)
- [crates/fumox-core/src/config.rs:165-297](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L165-L297)

## Hot Reload and Restart Behavior

| Change Method | Takes Effect |
| --- | --- |
| Editing `config/app.toml` directly | Next process restart |
| Adding or modifying `FUMOX_*` environment variables | Restart required; variables are read at startup |
| Saving through the admin *Edit settings* interface | Next process restart |
| Passing `--print-config` | Prints effective merged configuration without starting the service |
| Passing `--config <path>` | Loads another TOML file at startup |

Fumox does not implement dynamic configuration hot reload. Even though `EditableConfig` preserves comments and whitespace when writing through the admin interface, the running process does not reread the configuration. Changes made through the admin settings editor remain dormant until the binary restarts.

This is important for:

- Changing listener ports.
- Rotating `admin.token`.
- Modifying `server.allowed_hosts`.
- Updating `database.path`.
- Enabling or disabling features such as `geo.enabled` or `probe.allow_private_targets`.
- Adjusting rate limits after deployment changes.

**Section sources**
- [crates/fumox-core/src/config.rs:550-580](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L550-L580)

## Saving Through the Admin Interface

The admin panel's settings editor uses round-trip persistence that aims to keep the operator's original comments, blank lines, and key ordering intact.

Key behaviors:

- The document is parsed once per editor request.
- Changes are held in memory until the request commits.
- Saving takes an exclusive advisory lock on a sibling lock file.
- If the on-disk file changed between load and save, the write is refused with a conflict error.
- Commits prefer an atomic rename; filesystems without rename support fall back to direct writes.
- The resulting document is parsed and validated with the same rules binaries enforce at startup, so the success message implies a safe restart.
- Write failures distinguish among unwritable directories, parse errors, structural conflicts, malformed keys, concurrent modifications, and documents that would not pass startup validation.

```mermaid
sequenceDiagram
    participant Editor as "Browser"
    participant Admin as "Admin Settings Handler"
    participant Writer as "EditableConfig"
    participant Disk as "TOML Filesystem"

    Editor->>Admin: "Edit settings (dotted key, value)"
    Admin->>Writer: "load(file_path)"
    Writer->>Disk: "Read TOML and acquire advisory lock"
    Disk-->>Writer: "DocumentMut with comments"
    Admin->>Writer: "set(dotted_key, value)"
    Admin->>Writer: "save()"
    Writer->>Disk: "Compare saved fingerprint with current file"
    alt File unchanged
        Writer->>Disk: "Write temporary file"
        Writer->>Disk: "Rename atomically"
        Disk-->>Writer: "Success"
        Writer-->>Admin: "Success toast"
        Admin-->>Editor: "Settings updated"
    else File changed or invalid document
        Writer-->>Admin: "Conflict or invalid-document error"
        Admin-->>Editor: "Error message"
    end
```

**Diagram sources**
- [crates/fumox-core/src/config_writer.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L1-L30)
- [crates/fumox-core/src/config_writer.rs:69-146](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L69-L146)
- [crates/fumox-core/src/config_writer.rs:200-240](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L200-L240)

Safe migration procedure for `config/app.toml`:

1. Start by backing up the existing file.
2. Edit locally first or use the admin editor only when comfortable with the change.
3. If you edit the file outside the admin panel, validate it by restarting the service in a staging environment or by inspecting startup errors.
4. If the admin editor reports `Conflict`, reload the settings page and apply the change again.
5. If a saved document shows `InvalidDocument`, fix the failing key reported in the message, because the same validation runs at startup.
6. Do not leave `admin.token` at the placeholder when the listener is publicly reachable.

**Section sources**
- [crates/fumox-core/src/config_writer.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L1-L30)
- [crates/fumox-core/src/config_writer.rs:69-146](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L69-L146)
- [crates/fumox-core/src/config_writer.rs:200-240](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L200-L240)

## Examples: Minimal and Hardened Production Configurations

### Minimal Production Configuration

A minimal viable production file could omit most options and only configure the essential items shown below. All omitted settings fall back to the built-in defaults in `config.rs`, not necessarily to the values shown in `config/app.toml`.

Conceptual structure (values correspond to recommended production choices, not copy-paste content):

- `admin.token`: a strong random secret, not empty and not `"change-me"`.
- `admin.bind`: loopback address, such as `127.0.0.1:8081`.
- `server.bind`: production socket or `0.0.0.0:8080` only when exposed through a trusted reverse proxy.
- `server.allowed_hosts`: the public hostname used for export links.
- `database.path`: absolute path under a durable, writable volume.
- `database.busy_timeout_ms`: at least `10000`, commonly around `30000` when multiple processes compete for SQLite.
- `database.synchronous`: `full` when power-loss durability matters.
- `probe.allow_private_targets`: `false` in production.
- `server.trust_proxy_ips` and `admin.trust_proxy_ips`: the reverse proxy's actual CIDR.
- `server.trust_proxy_header` and `admin.trust_proxy_header`: set only after configuring the reverse proxy.
- `server.export_max_rows`: high enough for observed tier sizes to avoid truncation.
- `fetch.max_response_bytes`: tuned above expected feed sizes while retaining decompression-bomb protection.

Production considerations:

- Prefer environment variables for secrets like `admin.token` and `meow.api_token`.
- Mount the database under a persistent volume accessible to both `fumox-server` and `fumox-probe`.
- Provide GeoLite2 databases in a read-only volume when `geo.auto_download=false`.
- Enable TLS termination at a reverse proxy and set `admin.secure_cookies=true` only behind HTTPS.

### Hardened Production Configuration

A hardened production configuration should include the following safeguards in addition to operational tuning:

| Area | Hardened Recommendation |
| --- | --- |
| Admin authentication | Never leave `admin.token` empty or at `"change-me"` |
| Admin listener | Bind to loopback; expose only through SSH tunnel or reverse proxy |
| Admin cookies | Use `admin.secure_cookies=true` only behind TLS termination |
| Host validation | Set `server.allowed_hosts` and `admin.allowed_hosts` to the intended domain |
| Forwarded identity | Configure `trust_proxy_ips` to the proxy CIDR; do not use `0.0.0.0/0` or `::/0` |
| Forwarded header choice | Name only the header actually written by the reverse proxy |
| SSRF probes | Keep `probe.allow_private_targets=false` |
| Speed/trace endpoints | Use absolute `https` endpoints with well-known hosts |
| Source fetchers | Tune `max_response_bytes` and `max_concurrency`; enable retries cautiously |
| Database durability | Use `database.synchronous=full` when backups tolerate slower commits |
| Migration safety | Leave `database.allow_checksum_repair=false`; investigate checksum mismatches explicitly |
| Retention | Review `retention.*_days` according to storage and compliance requirements |
| Logging | Use `log.server=info` normally and increase to `debug` temporarily for troubleshooting |
| Geo databases | Either provide validated `.mmdb` files and set `geo.auto_download=false`, or protect mirror URLs and checksums |

Note: the exact TOML contents should be assembled from the official defaults and the operator's environment, rather than copied from this document. The repository ships `config/app.toml` as documentation and reference values; operators are encouraged to derive a minimal subset and override the rest through environment variables.

[No sources needed since this section combines previously analyzed settings into operational examples]

## Troubleshooting Common Validation Failures

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| “Placeholder admin token” startup error | `admin.enabled=true`, `admin.token` empty or `"change-me"`, and `admin.bind` is not loopback | Set a real token or disable the panel |
| “Environment variable ... names no configuration key” | Typo in `FUMOX_` variable, wrong section, or moved key | Check case, double underscore separator, and available leaf keys |
| “... is outside the accepted range ...” | Value outside the admin-editor range | Adjust within the documented bounds |
| “... is larger than what the probe drains in an hour” | Priority queue inflow exceeds drain capacity | Increase `probe.sample_size` or decrease `ingest.refresh_check_limit`, or tune `probe.cycle_interval_secs` |
| “... is not a CIDR or an IP address” | Invalid `trust_proxy_ips` entry | Use a netmask or a bare IP |
| “... covers every address” | Wildcard trusted proxy entry | Replace `/0` with a real subnet |
| “meow.test_url entry points at ...” | Test endpoint resolves to a private address with private gate disabled | Use a public test URL or set `probe.allow_private_targets=true` only for isolated testing |
| Speed or trace URL error | Invalid URL, unsupported scheme, missing host, or unknown placeholder | Use `http(s)` URLs with a hostname and only `{bytes}` and `{rand}` in speed URLs |
| “config file set via FUMOX_CONFIG not found” | Explicitly requested file does not exist | Correct the path or omit the variable to use the default |
| Admin settings save conflict | Another process modified `config/app.toml` between load and save | Reload the settings page and resubmit |
| Settings not taking effect after saving | Fumox does not reload configuration live | Restart the service or pod |
| Geo enrichment disabled | Missing or invalid `.mmdb` file | Place databases in `geo.db_dir` or adjust `geo.auto_download`; consult logs for the warning |

Additional diagnostics:

- Use `cargo run -p fumox-server -- --print-config` and the equivalent probe command to review the merged configuration with secrets redacted.
- Inspect startup logs for the resolved config file path.
- For migration checksum mismatches, follow the documented flow: identify the version named in the error, review migration files, and rerun only after confirming the database schema matches the source.
- For `SQLITE_BUSY`, raise `database.busy_timeout_ms` or reduce contention across processes rather than disabling locking.

**Section sources**
- [crates/fumox-core/src/config.rs:727-740](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L727-L740)
- [crates/fumox-core/src/config.rs:667-725](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L667-L725)
- [crates/fumox-core/src/config.rs:298-516](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L298-L516)
- [crates/fumox-core/src/config_writer.rs:69-146](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L69-L146)

## Conclusion

Fumox's configuration is intentionally conservative: every setting has a default, unknown keys are rejected, unsafe defaults protect SSRF-sensitive areas, and cross-field validation prevents common misconfigurations such as an insecure admin token, a public wildcard trusted proxy, a starvation-prone priority queue, or an unsafe speed/test URL.

For safe operations:

- Treat `admin.token` as the most critical configuration secret.
- Pin export and admin hosts through `allowed_hosts`.
- Trust forwarded headers only from explicitly named proxy CIDRs.
- Keep `probe.allow_private_targets=false` in production.
- Persist the database and GeoLite2 databases under durable or read-only volumes, respectively.
- Restart after any configuration change.
- Use environment variables for secrets and deployment-dependent values, knowing they shadow file values and hide those fields from the admin editor.
- Migrate `config/app.toml` by reviewing validation errors and validating the edited file before restarting production.

[No sources needed since this section summarizes the preceding analysis]