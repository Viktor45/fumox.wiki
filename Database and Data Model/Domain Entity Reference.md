# Domain Entity Reference

<cite>
**Referenced Files in This Document**
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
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
- [sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs)
- [profiles.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs)
- [proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [probe.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs)
- [fetch_log.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs)
- [retention.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Entities and Repository APIs](#core-entities-and-repository-apis)
4. [Architecture Overview](#architecture-overview)
5. [Source Lifecycle Model](#source-lifecycle-model)
6. [Profile Configuration Model](#profile-configuration-model)
7. [Proxy Entity Model](#proxy-entity-model)
8. [Probe Results, T1/T2 Lanes, and Ladder State](#probe-results-t1t2-lanes-and-ladder-state)
9. [Fetch Log and Retention State](#fetch-log-and-retention-state)
10. [Dependency Analysis](#dependency-analysis)
11. [Performance Considerations](#performance-considerations)
12. [Data Sensitivity and Secure Viewing Guide](#data-sensitivity-and-secure-viewing-guide)
13. [Troubleshooting Guide](#troubleshooting-guide)
14. [Conclusion](#conclusion)

## Introduction
This document describes Fumox’s primary data domain as implemented by its repository layer. The entities covered are:

| Concept | Database Tables | Repository Module | Notes |
|---|---|---|---|
| Source | `sources` | [`sources.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs) | Discovery origin; stores URL, access controls, fetch state, and per-source processing configuration. |
| Profile | `profiles`, `profile_sources` | [`profiles.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs) | Named combination of sources, output format, country filters, and optional subscription access token. |
| Proxy | `proxies`, `proxy_source_links` | [`proxies.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs) | Normalized proxy record with lifecycle status, health counters, geo enrichment, speed/everyday trace fields, and deduplication identity. |
| Probe outcome | `probe_results`, `speed_results` | [`probe.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs) | Health-check journal with T1 reachability, T2 tunnel checks, unverified tunnel attempts, traces, and speed measurements. |
| Fetch log | `fetch_log` | [`fetch_log.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs) | Attempt-at-a-time journal of source retrievals used for the admin fetch journal and scheduler failure windows. |
| Retention | Cross-cutting across tables | [`retention.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs) | Journal age-based sweeps, stale queue cleanup, and TTL-based removal of physically deleted proxies. |

The database is a SQLite instance shared by the server and probe processes. Migrations define the stable schema, while Rust structs represent domain concepts. The repository layer performs persistence mapping, normalization, validation, indexing-aware queries, retention, and operational transitions such as quarantine and removal.

**Section sources**
- [db.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L40)
- [0001_initial.sql:1-164](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L1-L164)

## Project Structure
Fumox separates domain logic into multiple crates:

```mermaid
graph TB
    subgraph "fumox-core"
        Models["Domain models<br/>models.rs"]
        DB["SQLite pool / migration guards<br/>db.rs"]
        RepoSources["Sources repository<br/>repo/sources.rs"]
        RepoProfiles["Profiles repository<br/>repo/profiles.rs"]
        RepoProxies["Proxies repository<br/>repo/proxies.rs"]
        RepoProbe["Probe results & queue<br/>repo/probe.rs"]
        RepoFetch["Fetch log repository<br/>repo/fetch_log.rs"]
        RepoRetention["Retention sweeper<br/>repo/retention.rs"]
        Migrations["Migrations 0001..0022"]
    end

    subgraph "fumox-server"
        ServerHandlers["Admin, pipeline, ingest,<br/>scheduler handlers"]
    end

    Models --> RepoSources
    Models --> RepoProfiles
    Models --> RepoProxies
    Models --> RepoFetch
    DB --> RepoSources
    DB --> RepoProfiles
    DB --> RepoProxies
    DB --> RepoProbe
    DB --> RepoFetch
    RepoRetention --> RepoFetch
    RepoRetention --> RepoProbe
    RepoRetention --> RepoProxies
    Migrations --> DB
    ServerHandlers --> RepoSources
    ServerHandlers --> RepoProfiles
    ServerHandlers --> RepoProxies
    ServerHandlers --> RepoProbe
    ServerHandlers --> RepoFetch
    ServerHandlers --> RepoRetention
```

**Diagram sources**
- [db.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L40)
- [models.rs:485-700](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L485-L700)
- [sources.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L80)
- [profiles.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L1-L60)
- [proxies.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L45)
- [probe.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L1-L40)
- [fetch_log.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L40)
- [retention.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L40)

**Section sources**
- [db.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L120)
- [0001_initial.sql:1-164](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L1-L164)

## Core Entities and Repository APIs

### Schema Graph

```mermaid
erDiagram
    SOURCES {
      text id PK
      text slug UK
      text name
      text url
      integer enabled
      text encoding
      text input_format
      text protocols
      integer cache_ttl_seconds
      text tags
      text pipeline
      text headers
      text ip_family
      integer created_at
      integer updated_at
      integer last_fetched_at
      text last_error
      text error_class
      text access_token
      integer last_attempt_at
    }

    PROFILES {
      text id PK
      text slug UK
      text access_token
      text name
      text output_format
      text pipeline
      text countries
      integer include_unknown_country
      integer enabled
      integer created_at
      integer updated_at
    }

    PROFILE_SOURCES {
      text profile_id FK
      text source_id FK
      integer position
    }

    PROXIES {
      integer id PK
      text fingerprint UK
      text scheme
      text name
      text host
      integer port
      text credential
      text params
      text unknown_params
      text raw_line
      text raw_path
      text geo_country
      text geo_city
      text geo_asn
      text resolved_ip
      text status
      integer fail_count
      integer last_checked_at
      integer last_alive_at
      integer quarantined_at
      integer ladder_at
      integer ladder_step
      integer removed_at
      integer latency_ms
      real speed_mbps
      integer speed_at
      text egress_ip
      text cf_colo
      text cf_loc
      text cf_warp
      text trace_json
      text egress_country
      text egress_asn
      text egress_asn_org
      integer geo_attempts
      integer last_geo_attempt_at
      integer last_t2_failed_at
      integer last_t2_checked_at
      integer egress_geo_attempts
      integer last_egress_geo_attempt_at
      integer created_at
      integer updated_at
    }

    PROXY_SOURCE_LINKS {
      integer proxy_id FK
      text source_id FK
      integer seen_at
    }

    PROBE_RESULTS {
      integer id PK
      integer proxy_id FK
      integer checked_at
      integer ok
      integer latency_ms
      text error
      text probe_kind
    }

    SPEED_RESULTS {
      integer id PK
      integer proxy_id FK
      integer measured_at
      integer latency_ms
      integer jitter_ms
      real loss_pct
      real download_mbps
      real upload_mbps
      text tool
    }

    FETCH_LOG {
      integer id PK
      text source_id FK
      integer fetched_at
      integer ok
      integer http_status
      integer bytes
      integer proxies_found
      text error
      text error_class
      integer duration_ms
      integer attempts
    }

    PROBE_REQUESTS {
      integer proxy_id PK,FK
      integer requested_at
    }

    PROFILES ||--o{ PROFILE_SOURCES : "composition"
    SOURCES ||--o{ PROFILE_SOURCES : "selected by position"
    PROXIES ||--o{ PROXY_SOURCE_LINKS : "produced by one or more sources"
    SOURCES ||--o{ PROXY_SOURCE_LINKS : "produces entries"
    PROXIES ||--o{ PROBE_RESULTS : "health history"
    PROXIES ||--o{ SPEED_RESULTS : "speed history"
    PROXIES ||--o{ PROBE_REQUESTS : "enqueue health check"
    SOURCES ||--o{ FETCH_LOG : "fetch attempts"
```

**Diagram sources**
- [0001_initial.sql:1-164](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L1-L164)
- [0002_probe_requests.sql:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql#L1-L12)
- [0003_profile_countries.sql:1-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0003_profile_countries.sql#L1-L5)
- [0004_source_ip_family.sql:1-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0004_source_ip_family.sql#L1-L5)
- [0005_ladder.sql:1-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql#L1-L31)
- [0006_t2_recency.sql:1-14](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0006_t2_recency.sql#L1-L14)
- [0007_t2_block_t1_after_t2_fail.sql:1-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0007_t2_block_t1_after_t2_fail.sql#L1-L11)
- [0010_proxies_raw_path.sql:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0010_proxies_raw_path.sql#L1-L12)
- [0012_proxies_geo_attempts.sql:1-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql#L1-L17)
- [0014_proxies_last_t2_checked_at.sql:1-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0014_proxies_last_t2_checked_at.sql#L1-L36)
- [0015_sources_last_attempt_at.sql:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0015_sources_last_attempt_at.sql#L1-L10)
- [0016_fetch_log_attempts.sql:1-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0016_fetch_log_attempts.sql#L1-L11)
- [0018_proxies_port_check.sql:1-135](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql#L1-L135)
- [0019_sources_access_token.sql:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql#L1-L10)
- [0021_profiles_include_unknown_country.sql:1-7](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0021_profiles_include_unknown_country.sql#L1-L7)
- [0022_proxies_speed_trace.sql:1-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L1-L32)

### Identifier Summary

| Entity | Primary Key | Business Identity | Nullable Meaning | Owner Relationship |
|---|---|---|---|---|
| Source | `sources.id` (`TEXT`) | Assigned `nanoid(12)` identifier; may double as the `/src/{id}` endpoint token if no slug is set. | No. | Created and owned by administrators. |
| Profile | `profiles.id` (`TEXT`) | Assigned `nanoid(12)` identifier; may double as the `/sub/{id}` token if no slug is set. | No. | Created and owned by administrators. |
| Profile-source link | `(profile_id, source_id)` | Ordered composition entry. | No. | A profile owns this membership. |
| Proxy | `proxies.id` (`INTEGER AUTOINCREMENT`) | Internal row identifier. | No. | Not directly human-visible. |
| Proxy dedup key | `proxies.fingerprint` (`TEXT UNIQUE`) | Stable normalized identity based on scheme, address, port, credential, and recognized parameters. | No. | Computed from the parsed proxy line, not supplied by an operator. |
| Source-proxy link | `(proxy_id, source_id)` | Membership of a proxy in a specific source’s discovery result. | No. | Reconciled after each successful source fetch. |
| Probe result | `probe_results.id` (`INTEGER AUTOINCREMENT`) | Append-only attempt record. | No. | Owned by the probe daemon. |
| Speed result | `speed_results.id` (`INTEGER AUTOINCREMENT`) | Append-only speed measurement. | No. | Owned by the probe/speed testing path. |
| Fetch log | `fetch_log.id` (`INTEGER AUTOINCREMENT`) | Append-only fetch attempt. | No. | Owned by the server’s fetch pipeline. |
| Probe request queue | `probe_requests.proxy_id` (`INTEGER PRIMARY KEY`) | One pending T1-health enqueue per proxy row. | No. | Dropped automatically when its proxy is deleted. |

**Section sources**
- [0001_initial.sql:1-164](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L1-L164)
- [0002_probe_requests.sql:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0002_probe_requests.sql#L1-L12)
- [models.rs:351-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L351-L420)
- [models.rs:485-700](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L485-L700)

## Architecture Overview

At runtime, there are three important data writers sharing the same SQLite file:

1. **Server**: Sources, profiles, source-proxy links, fetch logs, administrative state changes (enable/disable/remove/revive), and some metadata.
2. **Probe daemon**: Proxy health outcomes, speed/traces, and proxy-level health counters.
3. **Backfill tasks**: Geo enrichment and egress GeoIP enrichment driven by server-side availability.

```mermaid
sequenceDiagram
    participant Admin as "Administrator"
    participant Server as "Server process"
    participant Repo as "Repository layer"
    participant SQLite as "SQLite database"
    participant Probe as "Probe daemon"

    Admin->>Server: Configure source or profile
    Server->>Repo: Upsert Source or Profile
    Repo->>SQLite: Write source/profile rows
    Note over Repo,SQLite: Secret tokens are hashed before write

    Server->>Repo: Fetch enabled source
    Repo->>SQLite: Record FetchOutcome::Success/Failure
    Repo->>SQLite: Upsert proxies + source-proxy links
    Repo->>SQLite: Enqueue probe_requests for newly known proxies

    Probe->>SQLite: Read probe queue
    Probe->>SQLite: Write probe_results
    Probe->>SQLite: Update health counters, ladder, and lifecycle

    Server->>Repo: Admin toggle remove/revive
    Repo->>SQLite: Mark removed or move back to unknown
```

**Diagram sources**
- [db.rs:35-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L35-L120)
- [sources.rs:530-620](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L530-L620)
- [proxies.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L45)
- [probe.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L1-L40)

**Section sources**
- [db.rs:35-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L35-L120)
- [retention.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L80)

## Source Lifecycle Model

### Source Data Model

| Field | Type | SQL Semantics | Immutable/Mutable | Semantic Meaning |
|---|---:|---|---|---|
| `id` | `TEXT` | `PRIMARY KEY` | Immutable | Assigned identifier; doubles as public `/src/{id}` when slug is absent. |
| `slug` | `TEXT` | Unique | Mutable | Optional human-readable `/src/{slug}` identifier. |
| `access_token` | `TEXT` | Nullable | Mutable | Stored hash of the endpoint token; `NULL` means `/src/{...}` is public. |
| `name` | `TEXT` | Required | Mutable | Display name. |
| `url` | `TEXT` | Required | Mutable | Subscription endpoint fetched during discovery. |
| `enabled` | `INTEGER` | Required, default `1` | Mutable | Controls whether the source participates in discovery and ingestion. |
| `encoding` | `TEXT` | Required, defaults to `auto` | Mutable | Expected payload encoding: `plain`, `base64`, or `auto`. |
| `input_format` | `TEXT` | Nullable | Mutable | Explicitly pinned input type; `NULL` means auto-detect between URI list, Clash YAML, and sing-box JSON. |
| `protocols` | `TEXT` | Nullable | Mutable | JSON array of accepted schemes; `NULL` means every supported scheme. Empty lists are normalized to `NULL`. |
| `cache_ttl_seconds` | `INTEGER` | Required | Mutable | Cache expiry control for the source payload. |
| `tags` | `TEXT` | Nullable | Mutable | JSON string array. |
| `pipeline` | `TEXT` | Nullable | Mutable | Serialized per-source processing rules. |
| `headers` | `TEXT` | Nullable | Mutable | Serialized HTTP header map. Secret values must never be exposed in responses. |
| `ip_family` | `TEXT` | Nullable | Mutable | Per-source IP family override: `any`, `ipv4`, `ipv6`; `NULL` uses deployment default. |
| `created_at` | `INTEGER` | Required | Immutable | Unix seconds. |
| `updated_at` | `INTEGER` | Required | Immutable for normal upserts | Updated only by explicit writes; also advanced on success fetch outcome. |
| `last_fetched_at` | `INTEGER` | Nullable | Success-only stamp | Last time a valid payload was received; never moved backward by failures. |
| `last_attempt_at` | `INTEGER` | Nullable | Mutable | Moment of both success and failure attempts; introduced after the initial schema. |
| `last_error` | `TEXT` | Nullable | Mutable | Message of the most recent failure. |
| `error_class` | `TEXT` | Nullable | Mutable | Enum value corresponding to application error categories. |

Representative logical row shape:

| id | slug | access_token | name | url | enabled | input_format | protocols | last_fetched_at | last_attempt_at | last_error | error_class |
|---|---|---|---|---|---:|---|---|---:|---:|---|---|
| `srcA123456789a` | `paid-eu` | `sha256$...` | Paid EU feed | `https://example.com/sub` | `1` | `sing_box_json` | `["vless","trojan","vmess"]` | `1763155200` | `1763158800` | NULL | NULL |

### Source Lifecycle Fields

```mermaid
flowchart TD
    Start["Create or update source row"] --> Enabled{"enabled?"}
    Enabled -->|No| SkipFetch["Skip discovery and ingestion"]
    Enabled -->|Yes| Fetch["Fetch URL"]
    Fetch --> Success{"Response OK?"}
    Success -->|Yes| SuccessPath["Write last_fetched_at, last_attempt_at, clear last_error/error_class"]
    Success -->|No| FailurePath["Write last_attempt_at, last_error, error_class; leave last_fetched_at unchanged"]
    SuccessPath --> Parsed["Ingest proxies + links"]
    FailurePath --> End(["End"])
    Parsed --> End
```

**Diagram sources**
- [0015_sources_last_attempt_at.sql:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0015_sources_last_attempt_at.sql#L1-L10)
- [sources.rs:530-620](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L530-L620)

Key business invariants enforced beyond SQL constraints:

- `last_fetched_at` is written only for successes via `record_fetch_outcome`; it is advanced with `COALESCE`, so older successful runs do not replace newer ones.
- `last_attempt_at` is updated for both success and failure, allowing operators to distinguish “the last success” from “we last tried”.
- `last_error` and `error_class` are overwritten only for failures.
- `protocols` and empty lists are normalized consistently so storage does not retain behaviorally equivalent empty representations.
- The access-token field is always stored as a hash through the token module, and sensitive model fields such as `headers` are skipped when serializing the domain model.

Typical query patterns:

- List active sources: filter by `enabled = 1`.
- Filter failures: scan `fetch_log` joined to `sources.error_class` and `ok = 0`.
- Check freshness: read `last_fetched_at` alongside `last_attempt_at`.
- Toggle: flip `enabled` without rewriting all other fields.

**Section sources**
- [0001_initial.sql:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L1-L60)
- [0004_source_ip_family.sql:1-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0004_source_ip_family.sql#L1-L5)
- [0015_sources_last_attempt_at.sql:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0015_sources_last_attempt_at.sql#L1-L10)
- [0019_sources_access_token.sql:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0019_sources_access_token.sql#L1-L10)
- [models.rs:485-620](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L485-L620)
- [sources.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L120)
- [sources.rs:530-640](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L530-L640)

## Profile Configuration Model

### Profile Data Model

| Field | Type | SQL Semantics | Immutable/Mutable | Meaning |
|---|---:|---|---|---|
| `id` | `TEXT` | `PRIMARY KEY` | Immutable | Assigned identifier. |
| `slug` | `TEXT` | Unique | Mutable | Human-readable subscription reference. |
| `access_token` | `TEXT` | Nullable | Mutable | Hashed token required to access the merged profile; `NULL` means public. |
| `name` | `TEXT` | Required | Mutable | Display name. |
| `output_format` | `TEXT` | Required, defaults to `uri_list` | Mutable | Target document format. |
| `pipeline` | `TEXT` | Nullable | Mutable | Pipeline overrides applied above per-source pipeline configuration. |
| `countries` | `TEXT` | Nullable | Mutable | JSON array of uppercase ISO alpha-2 codes; `NULL` or empty means no country filtering. |
| `include_unknown_country` | `INTEGER` | Required, default `0` | Mutable | When countries are configured, controls whether rows with no determined country are included. |
| `enabled` | `INTEGER` | Required, default `1` | Mutable | Profile participation flag. |
| `created_at` | `INTEGER` | Required | Immutable | Creation timestamp. |
| `updated_at` | `INTEGER` | Required | Immutable for ordinary writes | Updated on profile mutations. |

Representative logical row shape:

| id | slug | access_token | name | output_format | countries | include_unknown_country | enabled |
|---|---|---|---|---|---|---:|---:|
| `prfB987654321c` | `team-export` | `sha256$...` | Team export | `clash` | `["DE","US"]` | `0` | `1` |

### Profile Source Composition

| Column | Type | Constraint | Meaning |
|---|---|---|---|
| `profile_id` | `TEXT` | Foreign-key semantics via consistent IDs | Owning profile. |
| `source_id` | `TEXT` | Consistent source ID reference | Source contributing proxies. |
| `position` | `INTEGER` | Required, default `0` | Merge order; lower values appear first. |

Repository guarantees:

- Creating or updating a profile and setting its sources happen inside one transaction using `BEGIN IMMEDIATE`, so the relationship is atomic.
- The country list is normalized: trimmed, uppercased, blanks removed, duplicates preserved once while preserving original order.
- An empty country list is stored as `NULL`.
- `toggle_enabled` flips the enabled flag atomically and returns the new state together with the updated timestamp, avoiding full-row rewrite.

Common operations backed by repositories:

- Create/upsert profile with composition.
- Toggle enable/disable.
- Normalize country allowlist and store as canonical JSON.
- Select profile outputs filtered to configured countries at runtime where the serving code honors the filter.

**Section sources**
- [0001_initial.sql:62-85](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L62-L85)
- [0003_profile_countries.sql:1-5](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0003_profile_countries.sql#L1-L5)
- [0021_profiles_include_unknown_country.sql:1-7](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0021_profiles_include_unknown_country.sql#L1-L7)
- [models.rs:620-700](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L620-L700)
- [profiles.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L1-L120)
- [profiles.rs:230-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L230-L320)

## Proxy Entity Model

### Proxy Row Semantics

| Field | Type | Nullable | Ownership / Responsibility | Meaning |
|---|---|---:|---|---|
| `id` | `INTEGER` | No | Database | Surrogate identity. |
| `fingerprint` | `TEXT` | No | Parsed domain model | Stable dedup key across feeds. |
| `scheme` | `TEXT` | No | Parsed | Protocol kind. |
| `name` | `TEXT` | No by column, empty-string default | Parsed/pipeline | Display name. |
| `host` | `TEXT` | No | Parsed | Host/address part. |
| `port` | `INTEGER` | No | Parsed + migrated constraint | Dialable port; now constrained to `1..=65535`. |
| `credential` | `TEXT` | No by column, empty-string default | Parsed secret | Scheme-dependent secret. Never serialized externally. |
| `params` | `TEXT` | Yes | Parsed/domain model | Recognized protocol parameters as JSON. |
| `unknown_params` | `TEXT` | Yes | Parsed/domain model | Unrecognized parameter passthrough. |
| `raw_line` | `TEXT` | Yes | Ingest/debug | Original subscription line containing credentials. |
| `raw_path` | `TEXT` | Yes | Parsed | URI path segment, restored in a later migration. |
| `geo_country` | `TEXT` | Yes | Backfill | ISO country code. |
| `geo_city` | `TEXT` | Yes | Backfill | City when available. |
| `geo_asn` | `TEXT` | Yes | Backfill | ASN value when available. |
| `resolved_ip` | `TEXT` | Yes | Backfill | Last resolved address. |
| `status` | `TEXT` | No, default `unknown` | Probe lifecycle | Current health/lifecycle tier. |
| `fail_count` | `INTEGER` | No, default `0` | Probe | Consecutive failed checks. |
| `last_checked_at` | `INTEGER` | Yes | Probe | Timestamp of last check that wrote health state. |
| `last_alive_at` | `INTEGER` | Yes | Probe | Most recent confirmation of aliveness. |
| `quarantined_at` | `TEXT` → `INTEGER` nullable here | Yes | Probe | Start of quarantine period. |
| `ladder_at` | `INTEGER` | Yes | Quarantine scheduler | Next ladder step time. |
| `ladder_step` | `INTEGER` | No, default `0` | Quarantine scheduler | Step index, starting at second chance. |
| `removed_at` | `INTEGER` | Yes | Administrative/ingestion finalizer | When permanently retired. |
| `latency_ms` | `INTEGER` | Yes | Probe | Last latency observation. |
| `speed_mbps` | `REAL` | Yes | Probe/speed task | Last speed measurement. |
| `speed_at` | `INTEGER` | Yes | Speed trace columns | When the last speed measurement was recorded. |
| `egress_ip` | `TEXT` | Yes | Trace enrichment | Cloudflare trace egress IP. |
| `cf_colo` | `TEXT` | Yes | Trace enrichment | IATA code. |
| `cf_loc` | `TEXT` | Yes | Trace enrichment | Apparent country. |
| `cf_warp` | `TEXT` | Yes | Trace enrichment | WARP state. |
| `trace_json` | `TEXT` | Yes | Trace enrichment | Saved extra trace fields. |
| `egress_country` | `TEXT` | Yes | Server GeoIP backfill | Country for the egress IP. |
| `egress_asn` | `TEXT` | Yes | Server GeoIP backfill | Autonomous system. |
| `egress_asn_org` | `TEXT` | Yes | Server GeoIP backfill | Organization name. |
| `geo_attempts` | `INTEGER` | No, default `0` | Geo backfill | Consecutive failed geo lookups. |
| `last_geo_attempt_at` | `INTEGER` | Yes | Geo backfill | Last geo lookup attempt time. |
| `last_t2_failed_at` | `INTEGER` | Yes | T2 lane logic | Recent T2 failure blocks T1 until cleared. |
| `last_t2_checked_at` | `INTEGER` | Yes | T2 recency | Denormalized last T2 attempt time. |
| `egress_geo_attempts` | `INTEGER` | No, default `0` | Egress backfill | Bookkeeping for egress GeoIP failures. |
| `last_egress_geo_attempt_at` | `INTEGER` | Yes | Egress backfill | Last egress GeoIP lookup attempt. |
| `created_at` | `INTEGER` | No | Ingestion | First seen time. |
| `updated_at` | `INTEGER` | No | Many writers | Latest observable mutation time. |

#### Proxy Status Enumeration

| Status | Meaning | Owner | Can Be Reached From |
|---|---|---|---|
| `unknown` | Not yet checked or deliberately reset. | Probe lifecycle | Fresh ingress, revival, reset actions. |
| `alive` | Connectivity verified but lacking a confirmed T2 success since then. | Probe | T1 success. |
| `ready` | Confirmed alive plus latest successful T2. | Probe | Successful T2. |
| `quarantine` | Failed repeatedly according to the configured fail ladder. | Probe ladder | Repeated failures. |
| `removed` | Terminal retirement for this run; may be revived conditionally. | Administrative action or post-ingestion link cleanup | Bulk removal, absence from source, end of recheck ladder revival policy. |

Proxy statuses do not overlap: `alive` denotes T1 liveness without fresh T2 confirmation, while `ready` requires a successful T2. Any subsequent failed T2 demotes a ready proxy back toward `alive`; it does not charge the regular T1 fail budget when its own lane decides that the T2 result is relevant to health progression.

#### Representative Proxy Row

Logical example with representative values:

| id | fingerprint | scheme | host | port | status | fail_count | last_checked_at | last_t2_checked_at | geo_country | speed_mbps |
|---|---|---|---|---:|---|---:|---:|---:|---|---:|
| `100042` | sha256-vless+... | `vless` | `proxy.example.net` | `443` | `ready` | `0` | `1763158200` | `1763157000` | `DE` | `32.5` |

#### Source Linking and Deduplication

- `proxies.fingerprint` is unique, so the same connection line discovered from multiple sources merges into one proxy row.
- `proxy_source_links.seen_at` records the most recent appearance in each source.
- After reconciliation:
  - Present entries keep or refresh their link timestamp.
  - Missing links for that source pass are removed.
  - If a proxy loses all links and the ingestion policy allows, it can transition toward removal; if no links remain, the probe lanes cannot select it either.

#### Port Validation

Migration 0018 enforces that `port` is between 1 and 65535. Invalid legacy rows remain in a dropped backup table after rebuild; children of invalid proxies are cleaned so foreign keys can be re-enabled under correct physical constraints.

#### Representative SELECT Patterns

Typical read patterns used by the system:

- Admin list ordered by update time:
  ```sql
  SELECT * FROM proxies ORDER BY updated_at DESC, id DESC LIMIT ? OFFSET ?;
  ```
- T1 candidate sampling:
  ```sql
  SELECT p.* FROM proxies p
  WHERE p.status IN ('unknown', 'alive')
    AND EXISTS(SELECT 1 FROM proxy_source_links l WHERE l.proxy_id = p.id)
    AND p.scheme NOT IN ('tuic', 'mieru')
    AND p.last_t2_failed_at IS NULL
  ```
- T2 candidate selection:
  ```sql
  SELECT p.* FROM proxies p
  WHERE (p.status IN ('alive','ready') OR (p.status = 'unknown' AND p.scheme = 'hysteria2'))
    AND p.scheme IN (...)
    AND EXISTS(SELECT 1 FROM proxy_source_links l WHERE l.proxy_id = p.id)
  ORDER BY last_t2_checked_at ASC, id ASC
  LIMIT ?
  ```
- Due quarantine sweep:
  ```sql
  SELECT * FROM proxies
  WHERE status = 'quarantine'
    AND ladder_at IS NOT NULL
    AND ladder_at <= ?
    AND scheme NOT IN (...)
  ```

**Section sources**
- [0001_initial.sql:87-158](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0001_initial.sql#L87-L158)
- [0005_ladder.sql:1-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql#L1-L31)
- [0007_t2_block_t1_after_t2_fail.sql:1-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0007_t2_block_t1_after_t2_fail.sql#L1-L11)
- [0008_proxies_updated_at_index.sql:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0008_proxies_updated_at_index.sql#L1-L12)
- [0010_proxies_raw_path.sql:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0010_proxies_raw_path.sql#L1-L12)
- [0012_proxies_geo_attempts.sql:1-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql#L1-L17)
- [0014_proxies_last_t2_checked_at.sql:1-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0014_proxies_last_t2_checked_at.sql#L1-L36)
- [0018_proxies_port_check.sql:1-135](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0018_proxies_port_check.sql#L1-L135)
- [0022_proxies_speed_trace.sql:1-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L1-L32)
- [models.rs:351-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L351-L420)
- [models.rs:1-170](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L170)
- [proxies.rs:1-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L110)
- [proxies.rs:2190-2295](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L2190-L2295)
- [proxies.rs:3062-3210](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3062-L3210)
- [proxies.rs:3210-3280](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3210-L3280)

## Probe Results, T1/T2 Lanes, and Ladder State

### Health-Check Journal

| Column | Type | Meaning |
|---|---|---|
| `id` | `INTEGER` | Append-only sequence number. |
| `proxy_id` | `INTEGER` | Semantic owner of the health attempt. |
| `checked_at` | `INTEGER` | Unix timestamp of the check. |
| `ok` | `INTEGER` | `0` or `1` for health verdicts. |
| `latency_ms` | `INTEGER` | May be present for unreachable or partially observable checks. |
| `error` | `TEXT` | Diagnostic message on failure. |
| `probe_kind` | `TEXT` | Kind of check performed. |

Supported kinds:

| Kind | Meaning | Affects Lifecycle? |
|---|---|---|
| `tcp` | TCP/TLS reachability check (T1). | Yes. |
| `tls` | TLS-specific reachability variant (historical T1-related kind). | Yes. |
| `t2` | Verified tunnel check. | Yes; can promote to `ready` and demote a failing result. |
| `t2_unverified` | Tunnel attempt produced no verdict because the tunnel engine was unavailable. | Counts as an attempt and advances recency, but does not charge the fail budget. |
| `trace` | Diagnostic trace collection. | No lifecycle transition. |
| `speed` | Download-speed measurement. | Journals reason but does not drive health status transitions. |

Representative historical rows:

| id | proxy_id | checked_at | ok | latency_ms | probe_kind | note |
|---:|---:|---:|---:|---:|---|---|
| `200001` | `100042` | `1763157000` | `0` | `NULL` | `t2` | Tunnel down; clears readiness and blocks T1 lane. |
| `200002` | `100042` | `1763157600` | `1` | `14` | `tcp` | T1 connectivity restored. |
| `200003` | `100042` | `1763158200` | `1` | `23` | `t2` | Tunnel recovered; promotes to `ready`. |

### T1 and T2 Candidate Selection

```mermaid
flowchart TD
    T1Start["Select T1 candidates"] --> Eligible["Status unknown or alive<br/>Has source link<br/>Scheme is probeable<br/>Not blocked by recent T2 failure"]
    Eligible --> Sample["Pick bounded window<br/>Shuffle to random subset"]
    Sample --> Queue["Enqueue T1 checks"]

    T2Start["Select T2 candidates"] --> EligibleT2["Alive or ready, or unknown hysteria2<br/>Has source link<br/>Scheme supports T2"]
    EligibleT2 --> Order["Order by oldest last T2 attempt first<br/>Never-checked rows sort first"]
    Order --> Batch["Return batch limited by config"]
    Batch --> QueueT2["Schedule verified T2 tunnel checks"]
```

**Diagram sources**
- [0006_t2_recency.sql:1-14](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0006_t2_recency.sql#L1-L14)
- [0007_t2_block_t1_after_t2_fail.sql:1-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0007_t2_block_t1_after_t2_fail.sql#L1-L11)
- [0011_t2_unverified_kind.sql:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0011_t2_unverified_kind.sql#L1-L10)
- [0014_proxies_last_t2_checked_at.sql:1-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0014_proxies_last_t2_checked_at.sql#L1-L36)
- [proxies.rs:3062-3210](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3062-L3210)

### Quarantine Ladder

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Alive : "T1 or probeable success"
    Unknown --> Ready : "Successful T2"
    Alive --> Ready : "Successful T2"
    Alive --> Quarantine : "Consecutive failures reach limit"
    Ready --> Alive : "Failed T2 demotion"
    Ready --> Quarantine : "Consecutive failures reach limit"
    Quarantine --> Quarantine : "Next ladder step scheduled"
    Quarantine --> Removed : "End-of-ladder policy or repeated final stage"
    Unknown --> Removed : "Administrative remove"
    Alive --> Removed : "Administrative remove"
    Ready --> Removed : "Administrative remove"
    Removed --> Unknown : "Revive with source link"
```

**Diagram sources**
- [0005_ladder.sql:1-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql#L1-L31)
- [proxies.rs:2190-2295](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L2190-L2295)
- [proxies.rs:3210-3280](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3210-L3280)

Important behaviors:

- The ladder replaced fixed `second_chance_at`, `recheck_15m_at`, `recheck_30m_at`, and `recheck_1h_at` columns with a generic `ladder_at` timestamp and `ladder_step` index.
- Exactly one of these old timestamps was non-NULL per row historically, so migration 0005 mapped them cleanly and dropped them.
- T1 suppression after a failed T2 persists until a successful T2 clears `last_t2_failed_at`.
- Revival moves a terminal `removed` row back to `unknown` only if it still has a source link.
- Successful checks can choose the target status; successful T2 promotion sets `ready`, while other successes generally move toward `alive`, except that `ready` is protected against accidental demotion by T1 success alone.
- T2 success is the only path that clears the recent T2 failure marker that suppresses T1 scheduling.

**Section sources**
- [0005_ladder.sql:1-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql#L1-L31)
- [0006_t2_recency.sql:1-14](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0006_t2_recency.sql#L1-L14)
- [0011_t2_unverified_kind.sql:1-10](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0011_t2_unverified_kind.sql#L1-L10)
- [0013_backfill_last_t2_failed_at.sql:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0013_backfill_last_t2_failed_at.sql#L1-L40)
- [0014_proxies_last_t2_checked_at.sql:1-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0014_proxies_last_t2_checked_at.sql#L1-L36)
- [probe.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L1-L60)
- [proxies.rs:3062-3280](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3062-L3280)

## Fetch Log and Retention State

### Fetch Log Model

| Column | Type | Nullable | Meaning |
|---|---|---:|---|
| `id` | `INTEGER` | No | Sequence ID used as a cursor tiebreaker. |
| `source_id` | `TEXT` | No | Semantic owner source. |
| `fetched_at` | `INTEGER` | No | Attempt timestamp, Unix seconds. |
| `ok` | `INTEGER` | No | Success indicator. |
| `http_status` | `INTEGER` | Yes | HTTP status code if available. |
| `bytes` | `INTEGER` | Yes | Response body size. |
| `proxies_found` | `INTEGER` | Yes | Number of recognized proxies extracted. |
| `error` | `TEXT` | Yes | Diagnostic error text. |
| `error_class` | `TEXT` | Yes | Application error category. |
| `duration_ms` | `INTEGER` | Yes | Wall-clock duration including retries/backoff. |
| `attempts` | `INTEGER` | Yes | HTTP retry count, including first try. |

Representative rows:

| id | source_id | fetched_at | ok | http_status | bytes | proxies_found | error_class | duration_ms | attempts |
|---:|---|---:|---:|---:|---:|---:|---|---:|---:|
| `300001` | `srcA123456789a` | `1763158700` | `0` | `0` | `NULL` | `NULL` | `network` | `3210` | `3` |
| `300002` | `srcA123456789a` | `1763158800` | `1` | `200` | `12400` | `47` | `NULL` | `895` | `1` |

### Pagination-Friendly Cursor

The global fetch journal screen uses a composite keyset cursor over `(fetched_at, id)` so pages are deterministic and gap-free:

- Newest page boundary: previous `fetched_at` and `id`.
- Direction is newest-first.
- Tiebreaking by `id` avoids repeating or dropping rows written within the same second.

```mermaid
flowchart TD
    LoadPage["Load page with FetchLogFilter"] --> Count["Count matching rows"]
    Count --> BuildSeek["Build seek predicate:<br/>(fetched_at, id) relative to cursor"]
    BuildSeek --> Query["SELECT projected columns<br/>ORDER BY fetched_at DESC, id DESC"]
    Query --> PageRows["Return up to N rows"]
```

**Diagram sources**
- [fetch_log.rs:90-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L90-L210)
- [0020_fetch_log_keyset_index.sql:1-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0020_fetch_log_keyset_index.sql#L1-L11)

### Error Categories

The code uses a small, strongly typed error category enum for fetch outcomes:

| Category | Meaning |
|---|---|
| Network | Low-level connectivity or DNS failure. |
| Http server | Server responded with an unexpected or problematic response. |
| Http client | Client-side HTTP operation failure. |
| Parse error | Response was retrieved but could not be interpreted as expected. |

The exact set of wire strings comes from the enum’s serialization, ensuring queries and indexes over `error_class` stay consistent with application logic.

### Typical Query Patterns

- Global journal, newest first:
  ```sql
  SELECT f.id, f.source_id, s.name AS source_name,
         f.fetched_at, f.ok, f.http_status, f.bytes,
         f.proxies_found, f.error, f.error_class,
         f.duration_ms, f.attempts
    FROM fetch_log f
   LEFT JOIN sources s ON s.id = f.source_id
   ORDER BY f.fetched_at DESC, f.id DESC
   FETCH/LIMIT ... WITH CURSOR (fetched_at, id)
  ```
- Failures only:
  ```sql
  SELECT * FROM fetch_log
  WHERE ok = 0
  ORDER BY fetched_at DESC, id DESC
  ```
- Error-class view:
  ```sql
  SELECT * FROM fetch_log
  WHERE error_class = ?
  ORDER BY fetched_at DESC, id DESC
  ```

### Retention State

| Concern | Window Definition | Behavior |
|---|---|---|
| `fetch_log_days` | `[retention].fetch_log_rows` converted to days | Rows older than `now - days` are rotated. Zero is clamped to one day. |
| `queue_stale_days` | `[probe].queue_stale_days` converted to days | Stale entries in `probe_requests` older than the cutoff are removed. |
| Settled queue rows | Not age-based | Probe requests whose proxy is no longer `unknown` are dropped. |
| Removed proxies retention | `[retention].removed_proxies_days` | Physically deleted proxies that have been marked `removed` past the cutoff; disabled when zero. |

Both binaries share retention logic, writing stamps into the `meta` key-value table:

| Key | Writer | Payload |
|---|---|---|
| `probe_heartbeat` | Probe daemon | Heartbeat with timestamps and intervals. |
| `meow_last_ok` | Probe daemon | Last successful meow-rs contact. |
| `meow_memory` | Probe daemon | Meow RSS and limits. |
| `last_rotation` | Probe daemon | Rotation counts and optional error. |
| `server_retention` | Server retention | Counts and optional error for server-controlled sweeps. |
| `server_cycle` | Server cycle tracking | Plain-text Unix timestamp. |
| `meow_retry_at` | Shared | Next allowed contact time with the tunnel engine. |
| `meow_backoff_secs` | Shared | Current backoff length. |

**Section sources**
- [0009_fetch_log_duration.sql:1-7](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0009_fetch_log_duration.sql#L1-L7)
- [0016_fetch_log_attempts.sql:1-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0016_fetch_log_attempts.sql#L1-L11)
- [0017_fetch_log_failure_indexes.sql:1-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0017_fetch_log_failure_indexes.sql#L1-L15)
- [0020_fetch_log_keyset_index.sql:1-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0020_fetch_log_keyset_index.sql#L1-L11)
- [fetch_log.rs:1-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L210)
- [retention.rs:1-170](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L170)
- [probe.rs:40-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L40-L120)

## Dependency Analysis

### Import and Module Relationships

```mermaid
graph LR
    Models["models.rs"]
    DB["db.rs"]
    Sources["repo/sources.rs"]
    Profiles["repo/profiles.rs"]
    Proxies["repo/proxies.rs"]
    Probe["repo/probe.rs"]
    FetchLog["repo/fetch_log.rs"]
    Retention["repo/retention.rs"]

    Sources --> Models
    Profiles --> Models
    Proxies --> Models
    Probe --> Proxies
    Probe --> Models
    FetchLog --> Models
    Retention --> FetchLog
    Retention --> Probe
    Retention --> Proxies
    DB --> Sources
    DB --> Profiles
    DB --> Proxies
    DB --> Probe
    DB --> FetchLog
```

**Diagram sources**
- [sources.rs:1-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L20)
- [profiles.rs:1-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L1-L20)
- [proxies.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L25)
- [probe.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L1-L25)
- [fetch_log.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L25)
- [retention.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L25)

### Coupling Summary

- The repository layer is coupled to the SQLite schema defined by migrations rather than ORM relationships.
- External references use semantic identifiers (`id`, `source_id`, `proxy_id`) instead of relying solely on SQL foreign keys.
- The server owns content-write scope; the probe owns health-write scope. The authorizer ensures the probe cannot alter secrets or source configuration.
- Retention coordinates across journals and proxy lifecycle deletions, separating shared cleanup from server-only destructive changes.
- Some dependencies among repositories are intentional: probes depend on proxy selectors, retention depends on all mutable journals, and fetch log consumers rely on consistent cursor keys.

**Section sources**
- [db.rs:35-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L35-L120)
- [retention.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L1-L80)
- [proxies.rs:1-45](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L45)

## Performance Considerations

### Important Indexes

| Table | Index | Purpose |
|---|---|---|
| `sources` | `idx_sources_enabled(enabled)` | Fast enabled/disabled listing. |
| `proxies` | `idx_proxies_status(status)` | Status-based scanning for queues and admin browsing. |
| `proxies` | `idx_proxies_hostport(host, port)` | Host/port lookups. |
| `proxies` | `idx_proxies_scheme(scheme)` | Scheme-based filtering. |
| `proxies` | `idx_proxies_country(geo_country)` | Country-filtered admin/browser scans. |
| `proxies` | `idx_proxies_ladder(status, ladder_at)` | Quarantine due-time selection. |
| `proxies` | `idx_proxies_t2_block(last_t2_failed_at)` | T2-blocked proxy enumeration. |
| `proxies` | `idx_proxies_updated_at(updated_at DESC, id DESC)` | Admin list ordering and pagination. |
| `proxies` | `idx_proxies_last_t2_checked_at(last_t2_checked_at, id)` | T2 recency batching without correlated MAX scans. |
| `proxies` | `idx_proxies_geo_attempt(last_geo_attempt_at)` | Geo backfill retry window. |
| `proxies` | `idx_proxies_speed(speed_mbps)` | Speed filter/sort path. |
| `proxies` | `idx_proxies_egress_country(egress_country)` | Egress country filter. |
| `proxies` | `idx_proxies_colo(cf_colo)` | CF colo filter. |
| `probe_results` | `idx_probe_proxy_time(proxy_id, checked_at)` | Per-proxy timeline. |
| `probe_results` | `idx_probe_time(checked_at)` | Age-based retention scans. |
| `probe_results` partial | `WHERE probe_kind IN ('t2', 't2_unverified')` | Small T2 slice for recency selection. |
| `probe_requests` | `idx_probe_requests_time(requested_at)` | Stale queue rotation. |
| `fetch_log` | `idx_fetch_source_time(source_id, fetched_at)` | Source-local journal access. |
| `fetch_log` | `idx_fetch_time_id(fetched_at, id)` | Keyset-paged global journal. |
| `fetch_log` partial | `idx_fetch_fail(fetched_at) WHERE ok = 0` | Efficient failure scans. |
| `fetch_log` | `idx_fetch_error_class(error_class, fetched_at)` | Error-class views. |

### Complexity Notes

- Admin proxy lists scale with total proxy volume because the primary order includes `updated_at` and `id`. Migration 0008 exists specifically to avoid full-table sorts for each page.
- T2 candidate batches no longer rely on `ORDER BY RANDOM()`; they use denormalized `last_t2_checked_at` with a dedicated index, preventing very large pools from indefinitely delaying tunnel verification.
- Fetch journal keyset pagination avoids expensive offset scans for deeper pages.
- Partial indexes isolate heavy maintenance queries (T2 slice, failure-only scans) to only the needed rows, reducing cost compared to scanning successful majority rows.

**Section sources**
- [0005_ladder.sql:21-31](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0005_ladder.sql#L21-L31)
- [0006_t2_recency.sql:1-14](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0006_t2_recency.sql#L1-L14)
- [0008_proxies_updated_at_index.sql:1-12](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0008_proxies_updated_at_index.sql#L1-L12)
- [0012_proxies_geo_attempts.sql:10-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql#L10-L17)
- [0014_proxies_last_t2_checked_at.sql:28-36](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0014_proxies_last_t2_checked_at.sql#L28-L36)
- [0017_fetch_log_failure_indexes.sql:1-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0017_fetch_log_failure_indexes.sql#L1-L15)
- [0020_fetch_log_keyset_index.sql:1-11](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0020_fetch_log_keyset_index.sql#L1-L11)
- [0022_proxies_speed_trace.sql:25-32](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0022_proxies_speed_trace.sql#L25-L32)

## Data Sensitivity and Secure Viewing Guide

### Sensitive Fields

| Data Class | Examples | Security Implication |
|---|---|---|
| Source URL | Subscription endpoints | May contain query parameters, short-lived tokens, or network paths. |
| Source access token | `sources.access_token` | Stored as hash; should not be displayed in plain form. |
| Profile access token | `profiles.access_token` | Stored as hash; guards `/sub` endpoint access. |
| Proxy credential | `proxies.credential` | Contains passwords, UUIDs, user/pass pairs, or scheme-specific secrets. |
| Raw subscription line | `proxies.raw_line` | May reproduce full subscription URIs containing credentials. |
| Source headers | `sources.headers` | Usually contain authorization headers. |
| Proxy unknown params | `proxies.unknown_params` | Pass-through data may contain secrets. |
| Trace payloads | `trace_json` | Operator-selected extra trace fields could include diagnostic information. |

### Repository-Level Protections

- Secret model fields skip serialization:
  - `Source.headers` and `access_token`.
  - `Profile.access_token`.
  - `ProxyEntry.credential`, `raw_line`, and `canonical`.
- Access tokens are persisted as hashes in the database.
- `ProxyRow` implements a custom `Debug` formatter that redacts `credential` and replaces `raw_line` with its length, helping avoid accidental exposure in diagnostics.
- The SQLite pool file preparation creates the database file with mode `0o600` on Unix and secures WAL and SHM sidecar files accordingly.
- The probe-only pool installs an authorizer denying all writes except proxy health updates.

### Recommended Viewing Practices

1. Never run direct database dumps or copies in production directories accessible to untrusted users.
2. Avoid exporting rows through unredacted logging pipelines.
3. Prefer reading sensitive fields through authenticated admin screens, not raw SQL terminals.
4. Do not paste `raw_line`, full URLs, or subscription tokens into support channels.
5. Treat exported CSVs, backups, or crash diagnostics containing proxy credentials or raw subscription lines as confidential.
6. Rotate source URLs and profile/source access tokens after potential exposure.
7. Restrict filesystem access to the SQLite directory and its parent on Unix-like systems.

**Section sources**
- [db.rs:40-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L40-L120)
- [models.rs:351-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L351-L420)
- [models.rs:485-700](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L485-L700)
- [profiles.rs:60-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L60-L140)
- [sources.rs:40-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L40-L120)
- [proxies.rs:45-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L45-L110)

## Troubleshooting Guide

### Common Diagnostic Questions

| Symptom | Likely Area | Investigation Steps |
|---|---|---|
| Source shows frequent errors but `last_fetched_at` looks old | Source fetch outcome | Compare `last_attempt_at` with `last_fetched_at`; inspect `last_error` and `error_class`. Use the fetch log filtered by that source and failure class. |
| Proxy stays `alive` forever but not `ready` | T2 tunnel checking | Check whether the proxy is selected by `select_t2_candidates`; look at `last_t2_checked_at` and the T2 slice of `probe_results`. Investigate meow-rs heartbeat and `meow_retry_at`. |
| Healthy-looking proxy is not served by profiles | Profile filtering | Verify profile country settings, `include_unknown_country`, and the proxy’s `geo_country`. Confirm the proxy has a source link. |
| Proxy cannot be dialed despite being listed | Port or credential issue | Validate `port BETWEEN 1 AND 65535`; inspect `credential` and `raw_path`; test with `raw_line` separately in a controlled environment. |
| Proxy remains in quarantine | Ladder policy | Inspect `quarantined_at`, `ladder_at`, `ladder_step`, and `fail_count`; confirm whether the next ladder step has fired. |
| Removing proxies does not reduce table size quickly | Removal lifecycle vs physical purge | Check `status = 'removed'` and `removed_at`; automated deletion occurs only after the configured retained lifetime ends. |
| Fetch journal appears out of order or missing pages | Pagination keyset misuse | Ensure clients paginate by `(fetched_at, id)` rather than offset alone; verify the comparator matches newest-first semantics. |
| Retention stops rotating | Persistence stamp or permission issue | Inspect `last_rotation` and `server_retention` meta values; examine first failure messages and process permissions on the SQLite directory. |

### Useful SQL Diagnostics

- Proxies blocked from T1 by a failed T2:
  ```sql
  SELECT id, scheme, host, port, status, last_t2_failed_at
    FROM proxies
   WHERE last_t2_failed_at IS NOT NULL;
  ```
- Quarantine backlog due-now:
  ```sql
  SELECT COUNT(*), MIN(quarantined_at)
    FROM proxies
   WHERE status = 'quarantine'
     AND ladder_at IS NOT NULL
     AND ladder_at <= ?;
  ```
- Fetch failures by category:
  ```sql
  SELECT source_id, error_class, COUNT(*)
    FROM fetch_log
   WHERE ok = 0
   GROUP BY source_id, error_class;
  ```
- Proxies with missing geo after a long time:
  ```sql
  SELECT id, geo_attempts, last_geo_attempt_at, last_egress_geo_attempt_at
    FROM proxies
   WHERE geo_country IS NULL
      OR egress_country IS NULL
   ORDER BY last_geo_attempt_at ASC
   LIMIT 100;
  ```

**Section sources**
- [sources.rs:530-620](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L530-L620)
- [fetch_log.rs:120-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L120-L210)
- [proxies.rs:3062-3280](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L3062-L3280)
- [retention.rs:80-170](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/retention.rs#L80-L170)
- [probe.rs:40-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/probe.rs#L40-L120)

## Conclusion
Fumox’s data domain is intentionally layered:

- The `sources` and `profiles` tables describe configurable discovery and aggregation boundaries, with separate access-control tokens scoped to source and profile endpoints.
- The `proxies` table represents the canonical proxy universe, deduplicated by fingerprint, linked semantically to producing sources, and enriched with geo, speed, trace, and lifecycle metadata.
- The probe lifecycle lives in column state and append-only journal tables rather than complex relational constraints, making probe-driven state transitions explicit and auditable.
- Fetch logs provide fine-grained, keyed, and indexed evidence of source retrieval outcomes.
- Retention applies consistent aging policies to journals and optionally removes physically deleted proxies.

When extending the domain, new columns belong in migrations, new enums should be reflected in all readers and selectors, and any additional secret-bearing field needs serialization and logging protections modeled after the existing credential, header, and token handling.