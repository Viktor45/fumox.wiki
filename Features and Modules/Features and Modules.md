# Features and Modules

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [Cargo.toml](https://github.com/viktor45/fumox/blob/main/Cargo.toml)
- [crates/fumox-core/src/lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [crates/fumox-core/src/models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [crates/fumox-core/src/parsers/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs)
- [crates/fumox-core/src/parsers/ss.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs)
- [crates/fumox-core/src/parsers/uri.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs)
- [crates/fumox-core/src/parsers/vmess.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs)
- [crates/fumox-core/src/formats/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs)
- [crates/fumox-core/src/geo.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs)
- [crates/fumox-server/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [crates/fumox-server/src/fetcher.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs)
- [crates/fumox-server/src/scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
- [crates/fumox-server/src/pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs)
- [crates/fumox-server/src/serve.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs)
- [crates/fumox-server/src/admin/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs)
- [crates/fumox-server/src/events.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs)
- [crates/fumox-probe/src/main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Feature Index](#feature-index)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
Fumox is a subscription-oriented proxy relay built as a Rust workspace with three primary crates:

| Crate | Role | Key responsibilities |
|---|---|---|
| `fumox-core` | Shared library | Domain models, parsers, serializers, geometry, persistence contracts, configuration types |
| `fumox-server` | HTTP server + admin panel | Subscription endpoints, ingestion scheduler, export links, admin interfaces, events |
| `fumox-probe` | Health-check daemon | T1 TCP/TLS checks and T2 tunnel checks against meow-rs |

The project reads TOML configuration from `[...].toml`, supports environment-variable overrides such as `FUMOX_ADMIN__TOKEN=secret`, and runs the subscription and admin listeners via `cargo run -p fumox-server` or through the provided Docker Compose stack. GeoLite2 `.mmdb` databases are optional enrichment files downloaded at startup; without them, geo features degrade to a warning rather than failing.

**Section sources**
- [README.md:1-90](https://github.com/viktor45/fumox/blob/main/README.md#L1-L90)
- [Cargo.toml:1-15](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L15)
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)

## Project Structure
```mermaid
graph TB
  FCore["fumox-core<br/>models, parsers, formats, geo, repo"]
  Server["fumox-server<br/>subscriptions, admin, fetcher,<br/>scheduler, serve, pipeline"]
  Probe["fumox-probe<br/>T1/T2 health checks,<br/>meow-rs client"]

  Client["Client or UI"] --> Server
  Probe --> Client
  Server --> FCore
  Probe --> FCore
```

The workspace declares `crates/fumox-core`, `crates/fumox-server`, and `crates/fumox-probe`. The server depends on the core crate but the probe also uses core models and repositories, keeping wire representations and status schemes consistent across processes.

**Diagram sources**
- [Cargo.toml:1-9](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L9)
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [crates/fumox-server/src/main.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L30)
- [crates/fumox-probe/src/main.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L25)

**Section sources**
- [Cargo.toml:1-15](https://github.com/viktor45/fumox/blob/main/Cargo.toml#L1-L15)
- [crates/fumox-core/src/lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)

## Feature Index
This section lists implemented capabilities, their purpose, primary module locations, and common configuration or usage pointers. Each feature maps to a child section for deeper analysis.

| Capability | Role | Primary modules | Configuration / usage pointers |
|---|---|---|---|
| Multi-format input ingestion | Reads Clash YAML, sing-box JSON, Shadowsocks lines, URI schemes, and base64 vmess entries | `parsers/mod.rs`, `parsers/ss.rs`, `parsers/uri.rs`, `parsers/vmess.rs`, `formats/mod.rs` | Parsers follow log-and-skip semantics; unknown or oversized lines are counted but do not fail ingestion |
| Protocol normalization | Maps diverse feeds onto canonical `ProxyEntry` values (scheme, host, port, credential, params) | `models.rs`, `parsers/mod.rs`, `parsers/uri.rs`, `parsers/ss.rs`, `parsers/vmess.rs` | Scheme names are lower-cased; aliases like `hy2` → `hysteria2` normalize protocol selection |
| Output formatting | Emits URI lists, base64, Clash YAML, or sing-box JSON subscriptions | `formats/mod.rs`, `formats/clash.rs`, `formats/singbox.rs` | The profile's output format decides rendering; unsupported schemes are skipped and reported |
| Source management | Stores and queries remote or local feed URLs plus pipeline overrides | Admin handler directory under `admin/handlers/sources.rs`; core repository layer | Sources have TTL-based freshness and error classification |
| Profile and subscription endpoint management | Controls which profiles render and how clients access them | Admin handlers `profiles.rs`; public router `serve.rs` | Endpoints are `GET /sub/{id}` and `GET /src/{id}`; profile settings override source pipeline sections |
| Processing pipelines | Filters, drops, renames, enriches, health-filters, merges, deduplicates, sorts, limits, and encodes proxies | `pipeline.rs`, `formats/mod.rs` | Pipeline schema v1 enforces unknown keys at save time; order starts with parse → filter → drop → rename → geo-enrich |
| Background fetching and scheduling | Fetches enabled sources concurrently with backoff, retries, concurrency control, and retention sweeps | `fetcher.rs`, `scheduler.rs`, `main.rs` | `max_concurrency`, `max_retries`, failure backoff history, forced-refresh throttling, TTL cadence |
| Two-stage health checking | T1 TCP/connect/TLS handshakes then T2 tunnel verification via meow-rs | `fumox-probe/src/main.rs`, `probe/t1.rs`, `probe/meow.rs`, `probe/speed.rs` | Proxy states include `unknown`, `alive`, `ready`, `quarantine`, `removed`; unverified probes receive special journal kinds |
| GeoLite2 enrichment | Resolves hosts to country, city, ASN, and egress data for filtering and name templates | `core/geo.rs`, server bootstrap and pipeline stages | Databases live under `[geo].db_dir`; resolver falls back gracefully when no database file is present |
| Admin authentication and interfaces | SSR HTMX interface behind token-based session + CSRF protection, per-IP rate limiting | `admin/auth.rs`, `admin/mod.rs`, template and presentation layers | Login token comes from `[admin].token`; behind reverse proxies set trust-proxy and allowed-host keys |
| Real-time event streaming | Publishes fetch lifecycle events to SSE consumers and preserves polling fallbacks | `events.rs`, admin routes, scheduler dispatch | Consumers subscribe to `/admin/events`; events include queued, started, done, failed |
| Settings editing | Read/write the active TOML config with preserved comments through the admin editor | `core/config_writer.rs`, `admin/handlers/settings.rs` | Uses editable paths and writability checks; live configuration snapshot updates immediately |
| Import/export tools | Imports structured content into Fumox rows and exports selected snapshots out of the system | Admin import/export handlers, public export endpoints | Public export tokens rotate from the admin panel and persist across restarts |
| Public export endpoints for healthy or verified-ready proxies | Serves large filtered snapshots for clients that want only proven-good candidates | `alive_export.rs`, `serve.rs` | URLs are `/export/alive/{token}` and `/export/ready/{token}` |

**Section sources**
- [crates/fumox-core/src/parsers/mod.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L1-L40)
- [crates/fumox-core/src/models.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L40)
- [crates/fumox-core/src/formats/mod.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L25)
- [crates/fumox-server/src/pipeline.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L25)
- [crates/fumox-server/src/fetcher.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L30)
- [crates/fumox-server/src/scheduler.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L35)
- [crates/fumox-server/src/serve.rs:1-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L20)
- [crates/fumox-server/src/admin/mod.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L1-L25)
- [crates/fumox-server/src/events.rs:1-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L20)
- [crates/fumox-probe/src/main.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L25)

## Architecture Overview
At runtime, the server boots configuration, opens the SQLite pool, applies migrations, spawns the scheduler, initializes caches and GeoLite2 resolution, builds the public subscription router and admin panel, and drains connections on shutdown. The probe runs independently and updates proxy states in the same database.

```mermaid
sequenceDiagram
    participant Operator as "Operator"
    participant Server as "fumox-server main"
    participant Scheduler as "SchedulerState"
    participant Fetcher as "Fetcher"
    participant Core as "fumox-core parsers & formats"
    participant DB as "SQLite"
    participant Admin as "Admin SSE bus"
    participant Probe as "fumox-probe"

    Operator->>Server: Start process
    Server->>DB: Connect and migrate
    Server->>Scheduler: Create background loop
    Scheduler->>Fetcher: Scheduled / forced fetch
    Fetcher->>Core: Ingest parsed entries
    Core-->>Scheduler: Normalized ProxyEntry list
    Scheduler->>DB: Reconcile proxies, logs, timelines
    Scheduler->>Admin: Emit fetch lifecycle events

    Operator->>Probe: Run health-check daemon
    Probe->>DB: Pick overdue or quarantine proxies
    Probe->>DB: Write T1 and T2 results
    Server-->>Admin: Subscribe to real-time events
```

**Diagram sources**
- [crates/fumox-server/src/main.rs:40-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L40-L140)
- [crates/fumox-server/src/scheduler.rs:1-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L50)
- [crates/fumox-server/src/fetcher.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L40)
- [crates/fumox-core/src/parsers/mod.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L1-L35)
- [crates/fumox-server/src/events.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L40)
- [crates/fumox-probe/src/main.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L40)

## Detailed Component Analysis

### Multi-Format Input Ingestion and Protocol Normalization
The ingestion entry point recognizes both structured document formats and individual subscription lines. For line-oriented feeds, each non-comment line is dispatched by scheme prefix, normalized into a shared `ProxyEntry`, and rejected if it exceeds storage or parsing limits.

| Input family | What is supported | Normalization behavior | Main implementation |
|---|---|---|---|
| Clash | YAML documents containing mihomo-style proxies | Structured fields become parameters and structural entries later resolve to URIs where possible | Core formats and parsers under `formats/` and `parsers/clash.rs` |
| sing-box | JSON configurations containing proxy groups | Similar structured normalization and parameter mapping | Core formats and parsers under `formats/` and `parsers/singbox.rs` |
| Shadowsocks | SIP002 and legacy `ss://` lines | Decoded `method:password` credential stored semantically; unknown query parameters pass through | `parsers/ss.rs` |
| Standard URI schemes | `vless`, `trojan`, `hysteria2`, `tuic`, `mieru`, `socks5`, `snell`, `anytls`, `naive+https|quic` | Parameters stored exactly as seen while recognized keys are tracked | `parsers/uri.rs` |
| Base64 vmess | `vmess://base64(JSON)` | JSON fields mapped to host/port/credential/name; numeric/string mismatches tolerated | `parsers/vmesh.rs` |

Key design signals:

- `parse_line` never panics: malformed lines return a logged skip rather than failing the entire ingestion.
- There is an entry cap (`MAX_ENTRIES`) so one payload cannot load millions of database rows.
- Lines longer than the per-line byte limit are dropped before parsing.
- URI-family protocols share tolerant fragment/query splitting because real-world subscriptions frequently violate strict RFC rules.
- Shadowsocks rounds through semantics rather than byte-exact base64, preserving credentials despite padding differences.
- Unknown parameters survive unchanged unless explicitly consumed.

```mermaid
flowchart TD
  Line["Inbound subscription line"] --> Trim["Trim whitespace"]
  Trim --> HasScheme{"Has '://' ?"}
  HasScheme -- "No" --> Unrecognized["Log as unrecognized"]
  HasScheme -- "Yes" --> Dispatch{"Dispatch by scheme"}
  Dispatch --> SS["Shadowsocks parser"]
  Dispatch --> VMess["VMess base64 parser"]
  Dispatch --> URI["URI-spec parser"]
  Dispatch --> NaiveTransport["Naive transport suffix"]
  Dispatch --> Discard["Known-but-discarded schemes"]
  SS --> Entry["Normalized ProxyEntry"]
  VMess --> Entry
  URI --> Entry
  NaiveTransport --> Entry
  Discard --> Skipped["Skip intentionally"]
  Entry --> Store["Persisted after ingest pipeline"]
  Unrecognized --> Log["Counted and skipped"]
```

**Diagram sources**
- [crates/fumox-core/src/parsers/mod.rs:41-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L41-L120)
- [crates/fumox-core/src/parsers/ss.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L1-L40)
- [crates/fumox-core/src/parsers/uri.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L1-L40)
- [crates/fumox-core/src/parsers/vmesh.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L1-L40)

Common usage pointers:

- If a line contains invalid credentials, bad ports, too many parameters, or unsupported field layouts, inspect its error kind: payload, missing field, invalid field, or over-cap.
- Do not assume every protocol can be represented in every output format; structured encoders silently skip incompatible schemes while reporting counts.
- Shadowsocks and vmess entries normalize encoding, but other URI families preserve raw parameter spelling wherever possible.

**Section sources**
- [crates/fumox-core/src/parsers/mod.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L1-L120)
- [crates/fumox-core/src/parsers/ss.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L1-L60)
- [crates/fumox-core/src/parsers/uri.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L1-L120)
- [crates/fumox-core/src/parsers/vmesh.rs:1-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L1-L100)
- [crates/fumox-core/src/formats/mod.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L30)

### Output Formatting and Profile Rendering
Output formatting turns normalized `ProxyEntry` rows into what subscribers actually consume. Plain subscription responses use the profile's configured output format directly. For structured outputs, the encoder first filters out protocols that cannot be expressed, then deduplicates displayed names before delegating to format-specific serializers.

Important concepts:

- `skipped_count` distinguishes whether clients received fewer entries than scanned because the chosen format lacks a representation for certain schemes.
- Name deduplication appends sequential suffixes like `(2)`, `(3)`, while avoiding collision with literal user names.
- Network-related keys such as `type`, `network`, and vmess alter ID are normalized between Clash and sing-box outputs so they remain coherent with deduplication logic.

**Section sources**
- [crates/fumox-core/src/formats/mod.rs:1-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L140)

### Source Management and Background Fetching
Sources represent remote or local feed URLs that feed the system. The fetcher implements secure HTTP download with URL-length caps, redirect limits, response-size caps, exponential backoff, and reattempt gating. Its failure classifications map directly into the journal vocabulary: network, HTTP server, HTTP client, or response too large.

```mermaid
flowchart TD
  Decide{"Source due?"} -->|No| Wait["Wait for TTL"]
  Decide -->|Yes| Concurrency{"Permit available?"}
  Concurrency -->|No| Queue["Queue refresh"]
  Concurrency -->|Yes| Vet["SSRF address vetting"]
  Vet --> Download["Download with retry budget"]
  Download --> SizeOk{"Under byte cap?"}
  SizeOk -->|No| TooLarge["Report ResponseTooLarge"]
  SizeOk -->|Yes| Parse["Ingest and reconcile"]
  Parse --> Update["Write source timestamps/logs"]
  TooLarge --> PersistFailure["Record terminal class"]
  Wait --> Done([Cycle end])
  Queue --> Done
  PersistFailure --> Done
```

**Diagram sources**
- [crates/fumox-server/src/fetcher.rs:1-90](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L90)
- [crates/fumox-server/src/scheduler.rs:35-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L35-L120)

Configuration and operational notes:

- Concurrent fetches are bounded by `max_concurrency`.
- Each fetch has a wall-clock budget covering attempts, retries, and backoff waits.
- Non-recoverable errors include permanent network problems and oversized bodies.
- The scheduler adds failure backoff based on recent consecutive failures up to a capped maximum.
- Forced refresh clicks are deduplicated per source and separated by a minimum interval.
- Retention sweeps keep historical fetch and probe journals from growing without bound.

**Section sources**
- [crates/fumox-server/src/fetcher.rs:1-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L160)
- [crates/fumox-server/src/scheduler.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L200)
- [crates/fumox-core/src/models.rs:120-170](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L120-L170)

### Processing Pipelines
A pipeline defines how sources and profiles shape the final subscription. It validates strictly at save time, ensuring schema stability for both ingestion and serving.

Pipeline stage order:

1. Parse: already happens during ingestion.
2. Filter: protocol, ASN, Cloudflare trace, location, warp state, and insecure-TLS toggles.
3. Drop: remove rows completely rather than hiding them.
4. Rename: apply display-name templates.
5. Geo-enrich: add and compose geographic information into metadata used downstream.
6. Health-filter: exclude rows by health status defensively.
7. Merge and deduplicate: combine multiple source contributions using fingerprints and policy.
8. Sort: deterministic ordering.
9. Limit: cap final row count before encoding.
10. Encode: produce the subscribed document.

Operational guidance:

- Use drop rules instead of `exclude_asns` when you do not want matched rows stored at all.
- Keep unknown placeholders out of pipeline definitions; the loader rejects them.
- The served output size is governed by `limit`, separate from ingestion storage decisions.

**Section sources**
- [crates/fumox-server/src/pipeline.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L60)

### Two-Stage Health Checking via T1 and meow-rs
The probe separates liveness from tunnel correctness:

- **T1**: fast TCP connect and TLS handshake check against `unknown` or `alive` proxies.
- **T2**: actual tunnel test through the meow-rs REST API.

```mermaid
stateDiagram-v2
  [*] --> Unknown
  Unknown --> Alive : "T1 succeeds"
  Unknown --> Quarantine : "Fail ladder reached"
  Alive --> Ready : "Latest T2 check succeeds"
  Alive --> Quarantine : "Failed T2 outcome or T2 unavailable pattern"
  Ready --> Alive : "Later T2 does not succeed"
  Ready --> Quarantine : "Consecutive failures reach quarantine step"
  Quarantine --> Unknown : "Revival schedule expires"
  Removed --> Unknown : "Removed-as-unknown ingest rule or admin reset"
  Alive --> Removed : "Admin removal"
  Quarantine --> Removed : "End of recheck ladder"
```

Important behaviors:

- `tuic` and `mieru` are UDP-only without T2 support and therefore stay permanently `unknown` while passing health filters.
- When meow-rs becomes unavailable mid-batch, the probe aborts the remaining tunnel tasks for that batch and may arm a backoff gate rather than charging unrelated proxies.
- Unverified probing receives special T2-unverified journal records instead of collapsing into the same outcome as ordinary probes.
- All lifecycle state, including quarantine schedules, persists in SQLite so the daemon survives restarts.

**Diagram sources**
- [crates/fumox-core/src/models.rs:40-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L40-L120)
- [crates/fumox-probe/src/main.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L120)

**Section sources**
- [crates/fumox-core/src/models.rs:40-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L40-L120)
- [crates/fumox-probe/src/main.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L200)

### GeoLite2 Enrichment
Geo enrichment connects a proxy host to MaxMind GeoLite2 City and ASN databases. It resolves domains through the shared SSRF resolver, vetting addresses before lookup, and caches facts per host to avoid repeating expensive DNS and file reads.

Capabilities:

- Country, city, ASN number, ASN organization, and egress geography.
- Name templating with flags, countries, cities, ASNs, speed, Cloudflare trace fields, and egress facts.
- Graceful degradation when no valid `.mmdb` file is present.

Configuration tips:

- Place `GeoLite2-City.mmdb` and `GeoLite2-ASN.mmdb` under `[geo].db_dir`.
- The server downloads these at startup if missing and within the configured budget, continuing slower downloads in the background.
- The container volume default mounts a shared geo directory, so files dropped into the image-default path may not be read unless overridden correctly.

**Section sources**
- [README.md:35-78](https://github.com/viktor45/fumox/blob/main/README.md#L35-L78)
- [crates/fumox-core/src/geo.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L60)
- [crates/fumox-core/src/geo.rs:60-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L60-L140)

### Admin Panel Authentication and Interfaces
The admin panel provides a separate loopback listener, SSR templates, localization, theme handling, CSRF validation, and per-IP login and admin rate limiters. Access requires an admin token; if it is empty or explicitly disabled, the router stays alive but answers 404 for admin requests.

Security essentials:

- Session cookies use an HMAC derived from the admin token.
- Behind a reverse proxy, configure `trust_proxy_ips` and `allowed_hosts` for both `server` and `admin`.
- Secure cookies must match the deployment's TLS posture.
- Live configuration changes update the in-process view without restarting, while frozen security-sensitive values such as HMAC keys and rate limiters require care.

**Section sources**
- [crates/fumox-server/src/main.rs:100-170](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L100-L170)
- [crates/fumox-server/src/admin/mod.rs:1-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L1-L140)
- [README.md:62-90](https://github.com/viktor45/fumox/blob/main/README.md#L62-L90)

### Real-Time Event Streaming
The admin panel subscribes to fetch lifecycle events pushed by the scheduler. Events include queued, started, done, and failed notifications carrying identifiers, outcomes, error buckets, timing, and proxy counts.

Design note:

- SSE is an enhancement; normal fragments still poll periodically, so a missed event does not lose state.
- The broadcast channel has limited buffering; dropped events are tolerated because page loads and polls refresh the authoritative state.

**Section sources**
- [crates/fumox-server/src/events.rs:1-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L92)

### Settings Editing
Settings editing reads the resolved config path, detects writability, exposes the current merged configuration through the admin UI, and writes edited TOML while preserving structure. It refreshes `AdminState::live_config` after successful saves so subsequent pages and API accessors see the updated values immediately.

Usage pointers:

- The write operation edits the live path rather than writing to environment variables.
- Environment overrides retain priority; the TOML represents the persistent baseline.
- Creating a defaults-initialized file is offered when the original file is absent but writable.

**Section sources**
- [crates/fumox-server/src/admin/mod.rs:140-250](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L140-L250)

### Import/Export Tools
Import functions accept structured payloads and route them through Fumox ingestion paths. Export functionality covers both admin-driven bulk export and the public capability-token endpoints described below.

Operational notes:

- The public exporter rotates a stable capability token persisted in database metadata and cached in memory.
- Rotating the token in the admin panel changes the effective URL for existing clients only after they revisit or use a new link.

**Section sources**
- [crates/fumox-server/src/main.rs:115-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L115-L140)

### Public Export Endpoints for Healthy or Verified-Ready Proxies
Two public endpoints provide filtered snapshots for external consumers:

| Endpoint | Behavior |
|---|---|
| `/export/alive/{token}` | Serves proxies currently considered alive according to Fumox state. |
| `/export/ready/{token}` | Serves proxies whose latest T2 tunnel test succeeded. |

They use the server's exported maximum row setting and the rotating capability token so the response remains bounded and replay-safe without reading secrets.

Important guidance:

- Keep `allowed_hosts` configured behind reverse proxies so the rendered export URLs resolve to the expected public hostname.
- Rotate the token through the admin panel when you need to invalidate previously published export links.

**Section sources**
- [crates/fumox-server/src/serve.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L60)
- [crates/fumox-server/src/main.rs:115-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L115-L140)

## Dependency Analysis
```mermaid
graph LR
  Client["Subscriber or Admin UI"] --> Serve["Public and Admin Routes"]
  Serve --> Cache["Caches"]
  Serve --> Pipeline["Pipeline"]
  Serve --> GeoResolver["Geo Resolver"]
  Serve --> Repo["Repository Layer"]
  Repo --> DB["SQLite"]
  Scheduler["Background Scheduler"] --> Fetcher["Fetcher"]
  Fetcher --> Repo
  ProbeDaemon["Probe Daemon"] --> Repo
  ProbeDaemon --> Meow["meow-rs"]
```

Coupling observations:

- `fumox-server` and `fumox-probe` are decoupled by shared models and repository contracts in `fumox-core`.
- The scheduler owns fetch lifecycle state; the scheduler and admin panel communicate through a bounded channel and event bus.
- Geo resolution is reusable for both pipeline enrichment and on-demand admin inspection.
- Public and admin routes share `AppState` or `AdminState` constructs to keep configuration, caching, and geo state consistent.

Potential risks:

- Heavy concurrent GeoLite2 lookups are bounded by a fixed concurrency constant.
- Large `/export/*` or long-lived SSE connections contribute to shutdown drain pressure; the main process enforces a drain timeout.
- Overly aggressive forced-refresh activity can hit scheduler channel capacity; sends use bounded send semantics so excess clicks are dropped.

**Diagram sources**
- [crates/fumox-server/src/main.rs:60-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L60-L180)
- [crates/fumox-server/src/serve.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/serve.rs#L1-L80)
- [crates/fumox-server/src/scheduler.rs:1-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L1-L70)
- [crates/fumox-server/src/events.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/events.rs#L1-L40)
- [crates/fumox-probe/src/main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)

## Performance Considerations
- Parser and serializer caps prevent malicious feeds from allocating unlimited memory or database rows.
- Concurrency limits protect both fetcher and geo lookup phases.
- Output encoding skips unsupported schemes once and reports counts instead of silently truncating silently.
- The probe batches T2 requests and guards against meow-rs unavailability so proxy failures are not charged blindly.
- Shutdown drain timeout avoids hanging indefinitely on long-lived administrative connections.
- Template name deduplication uses amortized lookup structures while still guarding against worst-case duplicate naming patterns.

[No sources needed since this section aggregates general performance points without direct file analysis beyond established facts referenced above]

## Troubleshooting Guide
When diagnosing a feature failure, begin by isolating which stage the data fails at:

| Symptom | First places to look | Likely causes |
|---|---|---|
| A subscription serves unexpected data | Pipeline filters, profiles, format compatibility, name deduplication | Protocol not supported in target format; profile-level overrides |
| Rows disappear even though the upstream still carries them | Drop rules, health filters, scheduled health transitions | Rows were dropped at ingestion or removed/quarantined by health |
| A source never refreshes | Scheduler journal, backoff calculation, forced-refresh throttle | Persistent failure backoff, blocked retries, insufficient TTL, concurrency queue |
| An upload reports `ResponseTooLarge` or similar fetch failure | Fetcher error class and attempted status | Body exceeded cap or non-recoverable URL/network problem |
| Geo enrichment is missing | `[geo].db_dir`, startup download budget, resolver cache | Missing `.mmdb` files, incomplete initial download, no valid databases |
| Admin login loops or redirects oddly | `secure_cookies`, `allowed_hosts`, `trust_proxy_ips` | HTTPS vs plaintext mismatch, wrong Host header, reverse proxy not trusted |
| Event stream appears stale | SSE consumer availability, page reload, fragment polling | Events can be dropped when unsubscribed; polls recover state |
| Public export URL points to the wrong host | Reverse proxy headers, `allowed_hosts` configuration | Unconfigured `Host` allowance or forwarded host poisoning |
| Proxy stays `unknown` | Tunnel-only protocols, probe cycle cadence, meow-rs availability | `tuic`/`mieru`, outage of meow-rs, quarantine/unverified path |

**Section sources**
- [crates/fumox-server/src/fetcher.rs:40-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L40-L140)
- [crates/fumox-server/src/scheduler.rs:150-250](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L150-L250)
- [crates/fumox-core/src/geo.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L40)
- [README.md:62-90](https://github.com/viktor45/fumox/blob/main/README.md#L62-L90)
- [crates/fumox-core/src/models.rs:80-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L80-L120)

## Conclusion
Fumox composes ingestion, normalization, pipeline shaping, enrichment, periodic health checking, and multi-format output around a small shared model surface. The strongest practical boundary to understand is that a proxy's stored identity and wire form are normalized into `ProxyEntry`, then transformed independently during ingestion and again during serving. Source feeds are guarded against abuse, health states evolve across two well-defined stages, and the admin panel exposes most lifecycle controls with safe defaults, especially when deployed behind a properly configured reverse proxy.

For deeper investigation, start from the user guide or README for deployment and configuration context, then drill into the relevant feature module listed in the table. The codebase keeps protocol parsing, output serialization, background scheduling, health checking, and administration in clearly separated files, making it possible to reason about inbound feed issues separately from outbound subscriber behavior and operator-facing administration.