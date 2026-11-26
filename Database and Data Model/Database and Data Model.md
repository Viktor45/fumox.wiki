# Database and Data Model

<cite>
**Referenced Files in This Document **
- [0001_initial.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql)
- [0002_probe_requests.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql)
- [0003_profile_countries.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0003_profile_countries.sql)
- [0004_source_ip_family.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0004_source_ip_family.sql)
- [0005_ladder.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql)
- [0006_t2_recency.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0006_t2_recency.sql)
- [0007_t2_block_t1_after_t2_fail.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0007_t2_block_t1_after_t2_fail.sql)
- [0008_proxies_updated_at_index.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0008_proxies_updated_at_index.sql)
- [0009_fetch_log_duration.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0009_fetch_log_duration.sql)
- [0010_proxies_raw_path.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0010_proxies_raw_path.sql)
- [0011_t2_unverified_kind.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0011_t2_unverified_kind.sql)
- [0012_proxies_geo_attempts.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql)
- [0013_backfill_last_t2_failed_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0013_backfill_last_t2_failed_at.sql)
- [0014_proxies_last_t2_checked_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0014_proxies_last_t2_checked_at.sql)
- [0015_sources_last_attempt_at.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0015_sources_last_attempt_at.sql)
- [0016_fetch_log_attempts.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0016_fetch_log_attempts.sql)
- [0017_fetch_log_failure_indexes.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0017_fetch_log_failure_indexes.sql)
- [0018_proxies_port_check.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql)
- [0019_sources_access_token.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql)
- [0020_fetch_log_keyset_index.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0020_fetch_log_keyset_index.sql)
- [0021_profiles_include_unknown_country.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0021_profiles_include_unknown_country.sql)
- [0022_proxies_speed_trace.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql)
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [params.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/params.rs)
- [token.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/token.rs)
- [repo/proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [repo/fetch_log.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs)
- [repo/sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs)
- [repo/retention.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs)
- [fetcher.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs)
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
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
10. Appendices

## Introduction
This document describes the SQLite data model behind Fumox, a proxy subscription service. The database holds source definitions, profile compositions, normalized proxy records, health-check history, probe requests, speed measurement outcomes, source fetch journals, and a few auxiliary key-value rows used by the server and probe daemon. It explains entity relationships, primary keys, foreign keys, indexes, constraints, column semantics, nullable fields, lifecycle transitions, access patterns used by the fetcher and probe workers, cleanup policies, migration behavior, backup considerations, direct inspection guidance, and data privacy for credentials and MaxMind lookups.

The schema is maintained incrementally through 22 migrations. Most business rules are not expressible as pure SQLite constraints: status transitions, quarantine ladders, retry budgets, dedup identity, protocol aliases, JSON structure validation, and privacy guards live in the Rust repository and application code.

## Project Structure
Fumox uses one persistent SQLite file shared by two long-running processes:
- `fumox-server`: orchestrates source fetching, pipeline processing, profile rendering, admin UI, ingestion, and some backfill tasks.
- `fumox-probe`: drains proxy health checks, runs T1/T2 tunnel tests and speed traces, and writes probe results.

Both processes run against the same WAL-enabled database. Server connections have full write scope. Probe connections are restricted by a SQLite authorizer installed per connection: they may change proxy health metadata but cannot rewrite source URLs, profiles, or credential-heavy content.

```mermaid
graph TB
    Admin["Admin UI"]
    SourceClient["Subscription clients"]
    Server["fumox-server"]
    Probe["fumox-probe"]
    SQLite["SQLite (WAL mode)<br/>shared database file plus sidecars"]
    Meta["meta (key-value)"]

    Admin --> Server
    SourceClient --> Server
    Server --> SQLite
    Probe --> SQLite
    SQLite --- Meta
```

**Diagram sources**
- [db.rs:18-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L18-L120)

**Section sources**
- [db.rs:18-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L18-L120)

## Core Components
The logical data model covers seven areas:

| Area | Primary table(s) | Purpose | Owned by |
|---|---|---|---|
| Sources | `sources` | Defines subscription feeds, encoding, format hints, headers, protocols, IP family, access token, fetch state | Server repository |
| Profiles | `profiles`, `profile_sources` | Declares which sources are merged, output format, countries filter, access token, enablement | Server repository |
| Proxies | `proxies` | Normalized proxy records, network address, geo enrichment, status/lifecycle, latency/speed, egress trace | Ingest + probe workers |
| Links | `proxy_source_links` | Maps proxies to the sources that produced them | Ingestion reconciliation |
| Health checks | `probe_results`, `probe_requests` | Priority queue and historical results of TCP/TLS/T2/speed checks | Probe worker |
| Speed results | `speed_results` | Full bandwidth/jitter/loss measurements | Probe worker |
| Fetch journal | `fetch_log` | One row per HTTP attempt with result, size, duration, retries | Fetcher |
| Service state | `meta` | Arbitrary key/value service configuration | Both processes |

The most important relationship is many-to-many between sources and proxies through `proxy_source_links`. A proxy is identified across sources by `fingerprint`, which is a stable hash over the parsed protocol identity rather than an arbitrary URI text.

```mermaid
erDiagram
  SOURCES ||--o{ PROXY_SOURCE_LINKS : "produces"
  PROXIES ||--o{ PROXY_SOURCE_LINKS : "appears_in"
  PROXIES ||--o{ PROBE_RESULTS : "health_history"
  PROXIES ||--o{ SPEED_RESULTS : "bandwidth_measurements"
  PROFILES ||--o{ PROFILE_SOURCES : "uses"
  SOURCES ||..|| PROFILES : "merged_into"
  PROXIES ||--o{ PROBE_REQUESTS : "queued_for_probe"

  SOURCES {
    TEXT id PK
    TEXT slug UK
    TEXT name
    TEXT url
    INTEGER enabled
    TEXT encoding
    TEXT input_format
    TEXT protocols
    INTEGER cache_ttl_seconds
    TEXT tags
    TEXT pipeline
    TEXT headers
    TEXT ip_family
    INTEGER created_at
    INTEGER updated_at
    INTEGER last_fetched_at
    TEXT last_error
    TEXT error_class
  }

  PROFILES {
    TEXT id PK
    TEXT slug UK
    TEXT access_token
    TEXT name
    TEXT output_format
    TEXT pipeline
    INTEGER enabled
    INTEGER created_at
    INTEGER updated_at
    TEXT countries
    INTEGER include_unknown_country
  }

  PROXY_SOURCE_LINKS {
    INTEGER proxy_id FK
    TEXT source_id FK
    INTEGER seen_at
  }

  PROXIES {
    INTEGER id PK
    TEXT fingerprint UK
    TEXT scheme
    TEXT name
    TEXT host
    INTEGER port
    TEXT credential
    TEXT params
    TEXT unknown_params
    TEXT raw_line
    TEXT geo_country
    TEXT geo_city
    TEXT geo_asn
    TEXT resolved_ip
    TEXT status
    INTEGER fail_count
    INTEGER last_checked_at
    INTEGER last_alive_at
    INTEGER quarantined_at
    INTEGER ladder_at
    INTEGER ladder_step
    INTEGER removed_at
    INTEGER latency_ms
    REAL speed_mbps
    INTEGER speed_at
    TEXT egress_ip
    TEXT cf_colo
    TEXT cf_loc
    TEXT cf_warp
    TEXT trace_json
    TEXT egress_country
    TEXT egress_asn
    TEXT egress_asn_org
    INTEGER last_t2_failed_at
    INTEGER last_t2_checked_at
    TEXT raw_path
    INTEGER geo_attempts
    INTEGER last_geo_attempt_at
    INTEGER egress_geo_attempts
    INTEGER last_egress_geo_attempt_at
    INTEGER created_at
    INTEGER updated_at
  }

  PROBE_RESULTS {
    INTEGER id PK
    INTEGER proxy_id FK
    INTEGER checked_at
    INTEGER ok
    INTEGER latency_ms
    TEXT error
    TEXT probe_kind
  }

  SPEED_RESULTS {
    INTEGER id PK
    INTEGER proxy_id FK
    INTEGER measured_at
    INTEGER latency_ms
    INTEGER jitter_ms
    REAL loss_pct
    REAL download_mbps
    REAL upload_mbps
    TEXT tool
  }

  FETCH_LOG {
    INTEGER id PK
    TEXT source_id FK
    INTEGER fetched_at
    INTEGER ok
    INTEGER http_status
    INTEGER bytes
    INTEGER proxies_found
    TEXT error
    TEXT error_class
    INTEGER duration_ms
    INTEGER attempts
  }

  META {
    TEXT key PK
    TEXT value
  }
```

**Diagram sources**
- [0001_initial.sql:9-163](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L9-L163)
- [0002_probe_requests.sql:7-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql#L7-L12)
- [0003_profile_countries.sql:3-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0003_profile_countries.sql#L3-L5)
- [0004_source_ip_family.sql:3-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0004_source_ip_family.sql#L3-L5)
- [0005_ladder.sql:9-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql#L9-L30)
- [0010_proxies_raw_path.sql:3-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0010_proxies_raw_path.sql#L3-L12)
- [0012_proxies_geo_attempts.sql:3-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql#L3-L17)
- [0014_proxies_last_t2_checked_at.sql:3-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0014_proxies_last_t2_checked_at.sql#L3-L36)
- [0015_sources_last_attempt_at.sql:3-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0015_sources_last_attempt_at.sql#L3-L10)
- [0016_fetch_log_attempts.sql:3-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0016_fetch_log_attempts.sql#L3-L11)
- [0019_sources_access_token.sql:3-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql#L3-L10)
- [0022_proxies_speed_trace.sql:3-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L3-L32)

**Section sources**
- [0001_initial.sql:9-163](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L9-L163)
- [0002_probe_requests.sql:7-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql#L7-L12)
- [0018_proxies_port_check.sql:3-135](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql#L3-L135)

## Architecture Overview
At runtime, data flows from remote sources into the database through ingestion and then moves outward through profiles. Meanwhile, the probe worker keeps proxy status fresh and periodically measures throughput.

```mermaid
sequenceDiagram
    participant Upstream as "Source upstream"
    participant Fetcher as "Server fetcher"
    participant Repo as "Repository layer"
    participant DB as "SQLite"
    participant Probe as "Probe worker"

    Fetcher->>Upstream: "GET configured URL"
    Upstream-->>Fetcher: "HTTP response or failure"
    Fetcher->>Repo: "journal fetch outcome and timing"
    Repo->>DB: "INSERT fetch_log"
    Repo->>DB: "UPDATE sources.last_* and error_class"
    Repo->>DB: "UPSERT proxies by fingerprint"
    Repo->>DB: "Write/update proxy_source_links"
    Repo->>DB: "Queue unknown probeable proxies"
    Probe->>DB: "SELECT priority queue + coverage samples"
    Probe->>DB: "INSERT probe_results"
    Probe->>DB: "UPDATE proxies status + timestamps"
    Probe->>DB: "Optionally update speed and trace columns"
```

**Diagram sources**
- [fetcher.rs:22-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L22-L160)
- [repo/sources.rs:174-247](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L174-L247)
- [repo/fetch_log.rs:72-112](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L72-L112)
- [repo/proxies.rs:195-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L195-L350)
- [main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)

The probe worker does four passes each cycle: quarantine rechecks, the newly queued `unknown` proxies, a sample of T1 candidates, and a recency-prioritized batch of T2 tunnel checks. Each pass participates in a shared quota and wall-clock budget.

**Section sources**
- [main.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L60)
- [main.rs:440-620](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L440-L620)
- [db.rs:18-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L18-L120)

## Detailed Component Analysis

### Sources
**Schema summary**
- `id`: primary key, text identifier; also used as part of `/src/{id}` when no slug is set.
- `slug`: optional human-readable path token; unique.
- `name`: required display name.
- `url`: required feed endpoint; immutable once inserted except through admin settings.
- `enabled`: boolean stored as integer, default active.
- `encoding`: MIME/transfer hint (`plain`, `base64`, `auto`).
- `input_format`: optional override for expected payload format; `NULL` means auto-detect.
- `protocols`: JSON array of allowed schemes; `NULL` means allow all.
- `cache_ttl_seconds`: TTL around source payloads before forced refresh.
- `tags`: JSON array.
- `pipeline`: JSON pipeline definition from the admin editor.
- `headers`: JSON extra HTTP headers.
- `ip_family`: optional per-source IPv4/IPv6/dual-stack selector inherited by fetchers.
- `created_at` / `updated_at`: Unix seconds.
- `last_fetched_at`: timestamp of last successful fetch; only advanced on success.
- `last_error` / `error_class`: human/readable failure and its classification.
- `access_token`: optional hashed public endpoint token.

**Indexes**
- `id` primary key.
- `slug` unique.
- `idx_sources_enabled` supports filtering inactive sources.

**Repository behavior**
- Creation hashes the optional access token before storing it.
- Protocols, tags, headers, and pipeline are serialized as JSON using repository helpers.
- Changing certain fields marks `last_fetched_at` stale so the next scheduled refresh reloads the source even if TTL has not expired.
- Fetcher updates both success and failure states; failures advance `last_attempt_at` but not `last_fetched_at`.
- Invalid enum strings in persisted enum columns are treated as corrupted values and must be repaired by rewriting the row through the application.

| Column | Type | Nullable | Meaning | Constraints |
|---|---|---:|---|---|
| `id` | TEXT | No | Persistent source identifier | PRIMARY KEY |
| `slug` | TEXT | Yes | Optional user-friendly alias | UNIQUE |
| `name` | TEXT | No | Display name | NOT NULL |
| `url` | TEXT | No | Subscription endpoint | NOT NULL |
| `enabled` | INTEGER | No | 0 or 1 | NOT NULL |
| `encoding` | TEXT | No | `plain`, `base64`, `auto` | DEFAULT `auto` |
| `input_format` | TEXT | Yes | Optional format hint | |
| `protocols` | TEXT | Yes | JSON list of accepted schemes | |
| `cache_ttl_seconds` | INTEGER | No | Seconds | DEFAULT `3600` |
| `tags` | TEXT | Yes | JSON list | |
| `pipeline` | TEXT | Yes | JSON pipeline rules | |
| `headers` | TEXT | Yes | JSON extra headers | |
| `ip_family` | TEXT | Yes | Deployment default unless overridden | |
| `created_at` | INTEGER | No | Unix timestamp | NOT NULL |
| `updated_at` | INTEGER | No | Unix timestamp | NOT NULL |
| `last_fetched_at` | INTEGER | Yes | Last success time | |
| `last_error` | TEXT | Yes | Last message | |
| `error_class` | TEXT | Yes | Network/server/client/parse/error-class enum | |
| `access_token` | TEXT | Yes | Hashed public endpoint secret | |

**Sample row**
| Field | Example |
|---|---|
| `id` | `aBcDeFgHiJkL` |
| `slug` | `main-subscription` |
| `name` | `Main provider` |
| `url` | `https://example.com/sub/aBc...` |
| `enabled` | `1` |
| `encoding` | `auto` |
| `input_format` | `NULL` |
| `protocols` | `["vless","vmess","trojan"]` |
| `cache_ttl_seconds` | `3600` |
| `tags` | `["production"]` |
| `created_at` | `1700000000` |
| `updated_at` | `1700000001` |
| `last_fetched_at` | `1700003600` |
| `access_token` | `sha256$<64 hex>` |

**Privacy note**: `url` can contain embedded secrets depending on upstream design. More relevant to this table is `access_token`, which stores a `sha256$<hex>` value; the unhashed form is never written. Old plain-text tokens remain supported for transition compatibility but should eventually be re-hashed.

**Section sources**
- [0001_initial.sql:14-39](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L14-L39)
- [0004_source_ip_family.sql:3-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0004_source_ip_family.sql#L3-L5)
- [0015_sources_last_attempt_at.sql:3-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0015_sources_last_attempt_at.sql#L3-L10)
- [0019_sources_access_token.sql:3-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql#L3-L10)
- [repo/sources.rs:174-247](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L174-L247)
- [token.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/token.rs#L1-L80)

### Profiles and Source Composition
**Schema summary**
- `profiles.id`, `slug`, `name`, `output_format`, `pipeline`, `enabled`, timestamps follow the same id/slug/boolean pattern as sources.
- `profiles.access_token`: optional hashed token guarding the combined `/sub/{id}` or `/sub/{slug}` endpoint.
- `profiles.countries`: JSON array of uppercase ISO 3166-1 alpha-2 codes; `NULL` or empty means no filter.
- `profiles.include_unknown_country`: whether proxies without resolved country stay in the list even when countries are set.
- `profile_sources.profile_id` and `profile_sources.source_id` form a composite primary key linking multiple sources to one profile in order. `position` determines merge priority. Foreign keys cascade delete both link rows and their referenced source/profile rows.

```mermaid
flowchart TD
    Start(["Start profile render"]) --> LoadProfile["Load profile"]
    LoadProfile --> HasCountries{"countries set?"}
    HasCountries -->|No| MergeSources["Merge sources by position"]
    HasCountries -->|Yes| FilterCountry["Keep proxies matching profiles.countries"]
    FilterCountry --> IncludeUnknown{"include_unknown_country?"}
    IncludeUnknown -->|Yes| IncludeGeoUnknown["Also keep proxies with NULL geo_country"]
    IncludeUnknown -->|No| DropGeoUnknown["Drop proxies with NULL geo_country"]
    MergeSources --> Output["Encode subscription"]
    IncludeGeoUnknown --> Output
    DropGeoUnknown --> Output
```

**Diagram sources**
- [0001_initial.sql:42-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L42-L71)
- [0003_profile_countries.sql:3-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0003_profile_countries.sql#L3-L5)
- [0021_profiles_include_unknown_country.sql:3-7](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0021_profiles_include_unknown_country.sql#L3-L7)

| Field | Type | Nullable | Meaning | Constraints |
|---|---|---:|---|---|
| `id` | TEXT | No | Profile ID or output token | PRIMARY KEY |
| `slug` | TEXT | Yes | Human-readable alias | UNIQUE |
| `access_token` | TEXT | Yes | SHA-256 hash of profile endpoint token | |
| `name` | TEXT | No | Display name | NOT NULL |
| `output_format` | TEXT | No | `uri_list`, `base64`, `clash`, `sing_box` | NOT NULL, DEFAULT `uri_list` |
| `pipeline` | TEXT | Yes | JSON overrides | |
| `enabled` | INTEGER | No | Default active | NOT NULL |
| `countries` | TEXT | Yes | Allowed country list | |
| `include_unknown_country` | INTEGER | No | Keep geo-unknown proxies | DEFAULT `0` |
| `created_at` / `updated_at` | INTEGER | No | Unix seconds | NOT NULL |

**Privacy note**: `access_token` is stored as `sha256$<hex>`. A leaked database exposes only a preimage-resistant hash of the token, not its plaintext. The verification flow accepts legacy plaintext rows during migration, but production values are hashed.

**Section sources**
- [0001_initial.sql:42-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L42-L71)
- [0003_profile_countries.sql:3-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0003_profile_countries.sql#L3-L5)
- [0019_sources_access_token.sql:3-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql#L3-L10)
- [0021_profiles_include_unknown_country.sql:3-7](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0021_profiles_include_unknown_country.sql#L3-L7)
- [token.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/token.rs#L1-L60)

### Proxies: Identity, Address, Geo, Lifecycle, Speed, and Trace
**Identity and normalization**
- `id`: internal surrogate primary key.
- `fingerprint`: stable unique key derived from normalized protocol identity. Duplicates are upserted; mutable attributes such as parameters or display name may refresh while ownership rules preserve first-writer semantics where appropriate.
- `scheme`: canonical lowercase wire scheme, including protocol aliases handled by the domain model.
- `host`, `port`: dialing target. Port must satisfy a CHECK constraint `BETWEEN 1 AND 65535`; invalid port rows were rebuilt out during migration 0018.
- `credential`: per-scheme secret fragment (UUID, password, user/pass). This is sensitive data and is masked in repository debug output.
- `params` and `unknown_params`: two JSON maps representing recognized and unrecognized parameters; they are decoded into structured parameters by parameter helpers.
- `raw_line`: original decoded subscription line for debugging and recovery.
- `raw_path`: preserved URI path segment; introduced after discovering that rebuilding subscriptions could drop paths such as `/ws`.

**Geo enrichment**
- `geo_country`, `geo_city`, `geo_asn`, `resolved_ip` are filled by the server pipeline and backfills.
- A `None` field means “unknown,” not “cleared”; transient lookup failures do not overwrite previously stored facts.
- `geo_attempts` and `last_geo_attempt_at` bookkeep repeated unsuccessful lookups so hopeless hosts stop consuming backfill budget.
- Egress fields (`egress_ip`, `cf_colo`, `cf_loc`, `cf_warp`, `trace_json`, `egress_country`, `egress_asn`, `egress_asn_org`) are probe/wire-side observations; server-side GeoIP is backfilled separately.

**Lifecycle transitions**
The effective statuses are `unknown`, `alive`, `ready`, `quarantine`, and `removed`.

```mermaid
stateDiagram-v2
    [*] --> unknown
    unknown --> alive : "T1 reachability check passes"
    alive --> ready : "successful T2 tunnel check"
    alive --> unknown : "admin reset"
    unknown --> quarantine : "fail_limit consecutive T1 fails"
    alive --> quarantine : "same rule"
    ready --> alive : "failed or unavailable T2 clears tunnel confidence"
    quarantine --> alive : "ladder recheck succeeds"
    quarantine --> removed : "ladder recheck fails"
    alive --> removed : "ingest removal policy or admin action"
    unknown --> removed : "ingest removal policy or admin action"
    removed --> unknown : "revival: ingest option or admin reset"
```

**Diagram sources**
- [models.rs:47-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L47-L120)
- [repo/proxies.rs:120-195](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L120-L195)

**Lifetime columns**
- `status`: current tier.
- `fail_count`: consecutive failed checks.
- `last_checked_at`: latest generic probe result timestamp.
- `last_alive_at`: last confirmed reachable probe timestamp.
- `quarantined_at`: when quarantine started.
- `ladder_at` / `ladder_step`: generalized quarantine recheck schedule replacing earlier fixed-delay columns.
- `removed_at`: when terminal removal occurred.

**Speed and trace columns**
- `latency_ms`: previous fallback metric.
- `speed_mbps` / `speed_at`: measured download bandwidth and measurement time.
- `egress_ip`, `cf_colo`, `cf_loc`, `cf_warp`: selected Cloudflare trace fields.
- `trace_json`: additional trace data.
- `egress_country`, `egress_asn`, `egress_asn_org`: egress GeoIP information.

**T1 suppression**
Once a T2 attempt fails, `last_t2_failed_at` blocks new T1 candidates until the next successful T2 clears it. This prevents the probe from repeatedly marking a tunnel-unreachable proxy as merely “TCP alive.”

| Field | Type | Nullable | Meaning | Important constraints |
|---|---|---:|---|---|
| `id` | INTEGER | No | Internal row ID | PRIMARY KEY AUTOINCREMENT |
| `fingerprint` | TEXT | No | Stable normalized identity | UNIQUE |
| `scheme` | TEXT | No | Protocol scheme | NOT NULL |
| `name` | TEXT | No | Display name | DEFAULT `''` |
| `host` | TEXT | No | Target hostname/IP | NOT NULL |
| `port` | INTEGER | No | Dialing port | NOT NULL; CHECK `1..=65535` |
| `credential` | TEXT | No | Secret fragment | DEFAULT `''`; sensitive |
| `params` | TEXT | Yes | Recognized parameters | JSON |
| `unknown_params` | TEXT | Yes | Pass-through parameters | JSON |
| `raw_line` | TEXT | Yes | Original subscription line | |
| `geo_*` | TEXT | Yes | Country/city/ASN/resolved IP | NULL = unknown |
| `status` | TEXT | No | Status tier | DEFAULT `unknown` |
| `fail_count` | INTEGER | No | Consecutive failures | DEFAULT `0` |
| `last_checked_at` | INTEGER | Yes | Last probe moment | |
| `last_alive_at` | INTEGER | Yes | Last successful connectivity time | |
| `quarantined_at` | INTEGER | Yes | Quarantine start | |
| `ladder_at` | INTEGER | Yes | Next ladder step deadline | |
| `ladder_step` | INTEGER | No | Ladder position | DEFAULT `0` |
| `removed_at` | INTEGER | Yes | Removal moment | |
| `latency_ms` | INTEGER | Yes | Previous latency metric | |
| `speed_mbps` / `speed_at` | REAL / INTEGER | Yes | Bandwidth measurement | |
| `egress_ip`, `cf_*`, `trace_json` | TEXT | Yes | Cloudflare/meow trace data | |
| `egress_country/asn/org` | TEXT | Yes | Server GeoIP of egress | |
| `last_t2_failed_at` | INTEGER | Yes | T1 block marker | NULL = no recent failure |
| `last_t2_checked_at` | INTEGER | Yes | Denormalized last T2 attempt | |
| `raw_path` | TEXT | Yes | Preserved URI path | NULL before migration 0010 |
| `geo_attempts`, `last_geo_attempt_at` | INTEGER/INTEGER | Yes | Geo lookup retry bookkeeping | |
| `egress_geo_attempts`, `last_egress_geo_attempt_at` | INTEGER/INTEGER | Yes | Egress GeoIP retry bookkeeping | |
| `created_at` / `updated_at` | INTEGER | No | Unix timestamps | NOT NULL |

**Indexes**
- `fingerprint` unique.
- `idx_proxies_status`, `idx_proxies_hostport`, `idx_proxies_scheme`, `idx_proxies_country`: query and admin filter support.
- `idx_proxies_ladder(status, ladder_at)` for quarantine scheduling.
- `idx_proxies_t2_block(last_t2_failed_at)` for T1 suppression candidate selection.
- `idx_proxies_updated_at(updated_at DESC, id DESC)` for admin paginated listing.
- `idx_proxies_geo_attempt(last_geo_attempt_at)` for geo backfill window.
- `idx_proxies_last_t2_checked_at(last_t2_checked_at, id)` for T2 recency sampling.
- `idx_proxies_speed`, `idx_proxies_egress_country`, `idx_proxies_colo` for pipeline and admin filters.

**Sample row**
| Field | Example |
|---|---|
| `id` | `42` |
| `fingerprint` | `e3b0c442...` (normalized hash) |
| `scheme` | `vless` |
| `name` | `DE Frankfurt vless` |
| `host` | `de.example.org` |
| `port` | `443` |
| `credential` | `uuid-string-or-password` |
| `params` | `"{\"encryption\":\"none\",\"security\":\"tls\"}"` |
| `geo_country` | `DE` |
| `status` | `ready` |
| `latency_ms` | `23` |
| `speed_mbps` | `42.5` |
| `speed_at` | `1700003700` |
| `egress_ip` | `203.0.113.10` |
| `cf_colo` | `FRA` |
| `cf_loc` | `DE` |
| `cf_warp` | `off` |
| `last_t2_failed_at` | `NULL` |
| `last_t2_checked_at` | `1700003700` |

**Section sources**
- [0001_initial.sql:74-142](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L74-L142)
- [0005_ladder.sql:9-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql#L9-L30)
- [0007_t2_block_t1_after_t2_fail.sql:3-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0007_t2_block_t1_after_t2_fail.sql#L3-L11)
- [0008_proxies_updated_at_index.sql:3-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0008_proxies_updated_at_index.sql#L3-L12)
- [0010_proxies_raw_path.sql:3-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0010_proxies_raw_path.sql#L3-L12)
- [0012_proxies_geo_attempts.sql:3-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql#L3-L17)
- [0014_proxies_last_t2_checked_at.sql:3-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0014_proxies_last_t2_checked_at.sql#L3-L36)
- [0018_proxies_port_check.sql:3-135](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql#L3-L135)
- [0022_proxies_speed_trace.sql:3-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L3-L32)
- [models.rs:16-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L16-L120)
- [repo/proxies.rs:52-194](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L52-L194)
- [params.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/params.rs#L1-L60)

### Proxy-to-Source Links
`proxy_source_links.proxy_id` and `proxy_source_links.source_id` form a composite primary key. `seen_at` marks the most recent reconciliation timestamp for that source-proxy pair. Deleting a proxy cascades away its links; deleting a source cascades away links pointing to it. Reconciliation stamps existing links and deletes unmatched ones, optionally retiring probes that lose every source link according to the active ingest policy.

| Field | Type | Nullable | Meaning |
|---|---|---:|---|
| `proxy_id` | INTEGER | No | Foreign key to `proxies.id` |
| `source_id` | TEXT | No | Foreign key to `sources.id` |
| `seen_at` | INTEGER | No | Unix second of latest reconciliation |

**Section sources**
- [0001_initial.sql:116-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L116-L140)
- [repo/proxies.rs:195-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L195-L350)

### Health-Check Queue and History
`probe_requests` is a priority queue keyed by `proxy_id`. It holds `requested_at` and self-cleans via foreign-key cascade when the underlying proxy disappears. On startup, the probe drains newest-first and then falls back to random sampling; old settled entries and entries older than the configured queue window are purged by retention.

`probe_results` is append-only history. Each row identifies a proxy, the check time, success indicator, optional latency, error text, and kind:
- `tcp` or `tls`: T1 reachability check.
- `t2`: tunnel-level test through meow-rs.
- `t2_unverified`: a T2 attempt whose tunnel engine did not produce a verdict.
- `speed`: reserved historically; full speed tables live in `speed_results`.

A partial index on `(proxy_id, checked_at)` covers only T2 and unverified T2 attempts, making the recency batch efficient despite `probe_results` being large overall.

| Field | Type | Nullable | Meaning |
|---|---|---:|---|
| `id` | INTEGER | No | Autoincremented journal ID |
| `proxy_id` | INTEGER | No | Referenced proxy |
| `checked_at` | INTEGER | No | Unix second |
| `ok` | INTEGER | No | Boolean result |
| `latency_ms` | INTEGER | Yes | Present on reachable checks |
| `error` | TEXT | Yes | Failure explanation |
| `probe_kind` | TEXT | No | `tcp`, `tls`, `t2`, `t2_unverified`, `speed` |

**Section sources**
- [0001_initial.sql:145-162](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L145-L162)
- [0002_probe_requests.sql:3-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql#L3-L12)
- [0006_t2_recency.sql:3-14](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0006_t2_recency.sql#L3-L14)
- [0011_t2_unverified_kind.sql:3-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0011_t2_unverified_kind.sql#L3-L10)

### Speed Results
`speed_results` captures a richer performance snapshot alongside the single `speed_mbps` shortcut on `proxies`. It includes latency, jitter, packet loss percentage, and per-direction throughput, plus the measurement tool name. It is referenced through standard foreign-key cascade rules.

| Field | Type | Nullable | Meaning |
|---|---|---:|---|
| `id` | INTEGER | No | Autoincremented measurement ID |
| `proxy_id` | INTEGER | No | Referenced proxy |
| `measured_at` | INTEGER | No | Unix second |
| `latency_ms` | INTEGER | Yes | Round-trip delay estimate |
| `jitter_ms` | INTEGER | Yes | Delay variation |
| `loss_pct` | REAL | Yes | Lost traffic fraction |
| `download_mbps` | REAL | Yes | Measured downlink |
| `upload_mbps` | REAL | REAL | Measured uplink |
| `tool` | TEXT | No | Defaults to built-in speed tester |

**Section sources**
- [0001_initial.sql:166-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L166-L180)

### Fetch Log
Each fetch attempt is recorded with result, HTTP metadata, byte count, number of proxies found in the payload, error text, error class, total duration, and total attempt count. The log supports:
- Global newest-first pagination.
- Per-source recent-fetch views.
- Failures filtered by `ok`, `error_class`, or `source_id`.
- Keyset paging over `(fetched_at, id)` instead of page-number offsets.

| Field | Type | Nullable | Meaning |
|---|---|---:|---|
| `id` | INTEGER | No | Journal row ID |
| `source_id` | TEXT | No | Origin source |
| `fetched_at` | INTEGER | No | Unix second |
| `ok` | INTEGER | No | Success or failure |
| `http_status` | INTEGER | Yes | HTTP status when available |
| `bytes` | INTEGER | Yes | Response body size |
| `proxies_found` | INTEGER | Yes | Number of normalized proxies parsed |
| `error` | TEXT | Yes | Failure detail |
| `error_class` | TEXT | Yes | Coarse failure bucket |
| `duration_ms` | INTEGER | Yes | Wall-clock duration including retries |
| `attempts` | INTEGER | Yes | Number of HTTP retries |

**Indexes**
- Composite `(source_id, fetched_at)` and global `fetched_at` scans.
- Partial index for failures `WHERE ok = 0`.
- Index over `error_class` with newest-first scan.
- Composite keyset index `(fetched_at, id)`; older plain-time index replaced.

**Section sources**
- [0001_initial.sql:182-199](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L182-L199)
- [0009_fetch_log_duration.sql:3-7](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0009_fetch_log_duration.sql#L3-L7)
- [0016_fetch_log_attempts.sql:3-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0016_fetch_log_attempts.sql#L3-L11)
- [0017_fetch_log_failure_indexes.sql:3-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0017_fetch_log_failure_indexes.sql#L3-L15)
- [0020_fetch_log_keyset_index.sql:3-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0020_fetch_log_keyset_index.sql#L3-L11)
- [repo/fetch_log.rs:7-165](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L7-L165)

### Auxiliary Table: `meta`
`meta(key, value)` stores simple service state as key-value pairs. Examples include backoff state persisted by the probe and counter-style service metrics. Inserts use upsert-on-conflict semantics; counters cast themselves safely when malformed.

**Section sources**
- [0001_initial.sql:203-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L203-L210)
- [repo/mod.rs:83-185](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/mod.rs#L83-L185)
- [main.rs:470-530](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L470-L530)

## Dependency Analysis

```mermaid
graph LR
    Sources["sources"] --> Links["proxy_source_links"]
    Proxies["proxies"] --> Links
    Proxies --> Results["probe_results"]
    Proxies --> Speed["speed_results"]
    Sources --> Logs["fetch_log"]
    Profiles["profiles"] --> PLinks["profile_sources"]
    Proxies --> Req["probe_requests"]
```

**Diagram sources**
- [0001_initial.sql:42-199](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L42-L199)
- [0002_probe_requests.sql:7-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql#L7-L12)

Key dependencies and coupling:
- `proxy_source_links` couples proxies and sources bidirectionally through two foreign keys and enforces referential integrity on deletion.
- Health and speed tables depend on `proxies`; their child rows are dropped with the parent because of cascade deletes.
- Fetch journal depends on `sources`, but is append-only and retained by rotation, not by immediate foreign-key cascade.
- Repository layers provide strong cohesion within table families, with explicit queries rather than ORM indirection; the domain models define protocol/status enumerations independently of SQL.

Potential circular concerns:
- There are no circular foreign-key references.
- Circular concern is mostly operational: the same SQLite file is written concurrently by server and probe under WAL; excessive lock contention causes `SQLITE_BUSY`, which the pool retries through `busy_timeout`.

**Section sources**
- [0001_initial.sql:42-199](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L42-L199)
- [db.rs:18-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L18-L120)

## Performance Considerations

Important performance characteristics of the schema:

| Concern | Behavior and Optimization |
|---|---|
| Multi-process writing | WAL mode, foreign keys enabled, and `busy_timeout` configured at connection creation. Server and probe share the file. |
| Large source ingestion | Upsert batches are capped at 250 entries to respect SQLite variable limits; reconciliation runs inside one `BEGIN IMMEDIATE` transaction so readers see a consistent link state. |
| Admin proxy list | Indexed by `(updated_at DESC, id DESC)` so default paged browsing avoids full table scans. |
| Probe queue | New `unknown` proxies are queried newest-first; settlement and age-based retention prevent unbounded growth. |
| T2 sampling | Uses denormalized `last_t2_checked_at` plus a partial history index instead of correlated MAX over large tables for each candidate. |
| Fetch journal | Keyset paging avoids OFFSET; partial and composite indexes optimize failure browsing. |
| Geo/Egress backfill | Retry counters avoid repeatedly attempting unreachable hosts, protecting newer targets from being starved. |
| Migration cost | Schema migrations run in transactions; rebuild migrations like port validation deliberately disable foreign keys and recreate affected indexes. |

```mermaid
flowchart TD
    Start(["Retention sweep"]) --> Cutoff["Compute cutoff(now, window)"]
    Cutoff --> PurgeFetch["Delete fetch_log older than window"]
    PurgeFetch --> Settle["Drop probe_requests whose proxy left unknown"]
    Settle --> Stale["Drop probe_requests older than queue_stale_days"]
    Stale --> RemovedTTL{"removed_proxies_days == 0?"}
    RemovedTTL -->|Yes| End([Done])
    RemovedTTL -->|No| PurgeRemoved["Batch-delete proxies removed longer than window"]
    PurgeRemoved --> End
```

**Diagram sources**
- [repo/retention.rs:18-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L18-L200)

**Section sources**
- [db.rs:55-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L55-L120)
- [repo/proxies.rs:230-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L230-L350)
- [0008_proxies_updated_at_index.sql:3-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0008_proxies_updated_at_index.sql#L3-L12)
- [0014_proxies_last_t2_checked_at.sql:3-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0014_proxies_last_t2_checked_at.sql#L3-L36)
- [0017_fetch_log_failure_indexes.sql:3-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0017_fetch_log_failure_indexes.sql#L3-L15)
- [0018_proxies_port_check.sql:3-135](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql#L3-L135)
- [repo/retention.rs:34-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L34-L200)

## Troubleshooting Guide

### Backup and File Layout
- Back up the main file and its SQLite sidecars together: `<database>.db`, `<database>.db-wal`, and `<database>.db-shm`.
- Because the server creates files with restrictive permissions on Unix, ensure the backup target preserves ownership and modes.
- Do not copy while another process writes unless you use consistent filesystem snapshots or shut down processes. An online hot backup should prefer a prepared strategy such as copying through an LVM snapshot or filesystem snapshot tool rather than naive `cp` during active writes.

### Inspecting Without Breaking WAL Mode
- Open the database read-only for inspection: `sqlite3 -readonly "<path>"`.
- Use `PRAGMA journal_mode;` and `PRAGMA wal_checkpoint(TRUNCATE);` cautiously; checkpointing forces writers to wait and can cause spikes. Avoid truncating during peak ingestion or probing.
- Do not manually edit `journal_mode`, `foreign_keys`, `busy_timeout`, or checksum rows. Connection setup owns these settings.
- Use `PRAGMA integrity_check;` for a consistency diagnostic before and after repair migrations.
- For bulk inspection, export only needed slices by time or source to avoid locking a very large journal scan.

### Recovering Corrupted Enum JSON Fields
- `sources.encoding`, `input_format`, `protocols`, `tags`, `headers`, `pipeline`, and related enum-like JSON columns should be repaired through the application whenever possible. Saving the corrected value through the admin path rewrites those fields with proper serializers.
- If only the affected row is known, replace the column with valid JSON or `NULL` where permitted. Do not guess string enums directly if the repository validates them elsewhere.

### Repairing Manual Migrations
- Migration 0018 is a table rebuild gated by `-- no-transaction`; it safely skips invalid ports and cleans orphaned child rows. Running it again is safe.
- Migration 0011 drops and recreates a partial index because SQLite cannot widen partial indexes in place.
- Backfill migrations rely on `probe_results`; if history was trimmed, the missing rows are handled by subsequent T2 probes resuming the stamp.

### Debugging Fast Query Degradation
If an administrative list or retention sweep suddenly becomes slow, verify that indexes have survived a restore or rebuild:
- Proxy listing: index on `(updated_at DESC, id DESC)`.
- Fetch journal paging: index on `(fetched_at, id)`.
- Failure browsing: partial index `WHERE ok = 0` and `error_class` scan.
- T2 candidate selection: partial history index plus denormalized `last_t2_checked_at`.
- Geo backfill: index on `last_geo_attempt_at`.

**Section sources**
- [db.rs:55-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L55-L120)
- [0011_t2_unverified_kind.sql:3-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0011_t2_unverified_kind.sql#L3-L10)
- [0018_proxies_port_check.sql:3-135](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql#L3-L135)
- [0020_fetch_log_keyset_index.sql:3-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0020_fetch_log_keyset_index.sql#L3-L11)
- [repo/retention.rs:34-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L34-L200)

## Conclusion
Fumox’s SQLite data model separates stable subscription content from volatile health and performance telemetry. Sources and profiles express intent; `proxies` and their links encode normalized identity and provenance; probe tables record health evolution; fetch journal provides observability; `meta` holds lightweight service state. The most important business rules (protocol scheme aliases, status transitions, quarantine ladder progression, T1 suppression after failed T2, retry budgets, dedup identity, privacy guards around credentials and tokens, and geo/backfill retry windows) are enforced by the repository and application layers, not by bare SQL constraints.

For operators, the practical priorities are:
- Treat the database file and its WAL sidecars as a single unit during backups.
- Repair damaged fields through the application path so serialization and validation remain consistent.
- Inspect the database read-only and avoid manual manipulation of transaction-scoped PRAGMAs.
- Monitor retention sweeps and probe queue ages to bound growth.
- Protect exported databases because credentials and sensitive connection information can appear outside protected access-token columns.

## Appendices

### Recommended Access Patterns

#### Read replica consideration
There is currently no built-in read-replica strategy. All processes connect directly to the single SQLite file. If a future deployment needs to scale reads:
- Route admin/administrative and profile-render reads through the server process rather than attaching additional SQLite writers.
- Copy the database via a consistent filesystem snapshot for reporting workloads that need independent analysis.
- Do not expose the SQLite file over a network service; replicate only through the documented import/export tools or a controlled export path.
- Remember that WAL readers can overlap writes, but heavy concurrent scanning increases I/O pressure.

#### Direct inspection examples
These describe intended operations conceptually rather than prescribing exact commands:
- List recent failures for a single source: select from `fetch_log` joined to `sources`, filter by failure and `source_id`, order by `fetched_at DESC, id DESC`, limit.
- Find quarantine-due proxies: select from `proxies` where `status = 'quarantine'` and `ladder_at <= now`, ordered by `ladder_at`.
- Count proxies by status and country: aggregate from `proxies` grouped by `status` and `geo_country`, skipping NULL country as needed.
- Inspect probe history for a proxy: select `probe_results` by `proxy_id` ordered by `checked_at`, preferring the partial T2 subset when evaluating tunnel health.
- Check pending probe queue age: select from `probe_requests` ordered by `requested_at`, comparing with the configured stale window.

[No sources needed since this section summarizes usage patterns without analyzing new files]