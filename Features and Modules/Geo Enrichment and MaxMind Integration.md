# Geo Enrichment and MaxMind Integration

<cite>
**Referenced Files in This Document**
- [geo.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs)
- [config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [proxy repo](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [geo_download.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs)
- [geo_backfill.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs)
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [scheduler.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs)
</cite>

## Table of Contents

1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Administrator Responsibilities](#administrator-responsibilities)
9. [Privacy and Data Handling](#privacy-and-data-handling)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Conclusion](#conclusion)

## Introduction

Fumox enriches proxy records with geographic data from MaxMind’s GeoLite2 MMDB files during ingestion and background backfills. The enrichment pipeline converts a proxy host name into an IP address, performs a country, city, or autonomous-system lookup against one or more loaded database files, caches the result per host, and attaches the outcome to display names and persisted columns such as `geo_country`, `geo_city`, `geo_asn`, and `resolved_ip`.

The system is intentionally optional:

- A missing or unreadable database does not prevent Fumox from starting or processing proxies.
- Missing coordinates are acceptable; only coordinate validity matters when location-based queries are used.
- If no usable database is available, geo enrichment degrades gracefully.
- Country filters require the City database because that file carries country facts; profiles using them enforce startup validation.

Administrators may provide databases by hand or configure automatic download from MaxMind mirrors. Downloaded files are validated by content format, expected database type, redirect policy, size limit, and optional SHA-256 checksum.

## Project Structure

The geo feature spans two crates:

| Layer | Responsibility | Primary Files |
|---|---|---|
| Core models and resolver | Domain model for geo facts, caching, MaxMind reading, template rendering, DNS integration | [`geo.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs), [`models.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs) |
| Configuration and persistence schema | Admin-controlled keys, defaults, ranges, migration fields for geo columns | [`config.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs), [`proxy repo`](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs) |
| Server startup and download | Early background database download and file validation | [`geo_download.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs), [`main.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs) |
| Background backfill | Repeated batch walk of proxies missing geo columns | [`geo_backfill.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs), [`scheduler.rs`](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs) |

```mermaid
graph TB
    subgraph "Server Startup"
        main_main["main.rs"]
        downloader["geo_download.rs<br/>ensure_geo_databases"]
        backfill_scheduler["scheduler.rs<br/>periodic backfill trigger"]
    end

    subgraph "Core Runtime"
        resolver["geo.rs<br/>GeoResolver"]
        backends["Backends<br/>opened .mmdb readers"]
        cache["In-memory Cache<br/>host → verdict"]
        ssrf["SSRF resolver<br/>DNS + vetted IP"]
        maxmind["MaxMind MMDB reader"]
    end

    subgraph "Storage"
        db_pool["SQLite pool"]
        proxies_repo["proxies.rs<br/>geo columns and retry stamps"]
        db_files["[geo].db_dir/*.mmdb"]
    end

    main_main --> downloader
    main_main --> resolver
    main_main --> backfill_scheduler

    resolver --> cache
    resolver --> ssrf
    resolver --> backends
    backends --> maxmind
    backends --> db_files

    resolver --> proxies_repo
    backfill_scheduler --> db_pool
    backfill_scheduler --> resolver
```

**Diagram sources**
- [main.rs:470-520](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L470-L520)
- [geo_download.rs:100-115](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L100-L115)
- [geo_backfill.rs:33-54](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L33-L54)
- [scheduler.rs:584-605](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L584-L605)
- [geo.rs:611-691](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L611-L691)
- [geo.rs:774-850](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L774-L850)

**Section sources**
- [geo.rs:1-43](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L43)
- [geo_download.rs:1-43](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L1-L43)
- [main.rs:470-520](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L470-L520)

## Core Components

### Geo Information Model

A resolved host produces a `GeoInfo` containing:

- Resolved IP address (or original host when it is literal)
- Country code (`ISO-3166-1 alpha-2`)
- English country name
- City name
- ASN
- AS organization

This record is separate from whether the value appears in a display name. Template placeholders merge these facts with the original proxy name and speed/trace metadata; empty values collapse cleanly so a proxy known only by ASN still renders correctly.

| Field | Source Database | Persistence Column | Notes |
|---|---:|---|---|
| Country code | City | `geo_country` | Used by country allowlists and filters |
| Country name | City | `geo_country` | Displays the English name; ISO code falls back if unavailable |
| City | City | `geo_city` | Absent for whole ASN blocks where the database has no city |
| ASN | ASN | `geo_asn` | Stored as canonical `AS{n}` text |
| ASN organization | ASN | Not directly stored | Available via templates and display resolution |

**Section sources**
- [geo.rs:28-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L28-L70)
- [geo.rs:201-316](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L201-L316)
- [models.rs:89-164](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L89-L164)

### Resolver and Caching

`GeoResolver` is the shared lookup object:

- It owns an in-memory cache for positive and negative geo outcomes.
- DNS failures are cached separately with a shorter time-to-live than geo verdicts.
- Each entry stores the resolved IP so a caller can persist the address even when the database does not know it.
- Concurrent lookups for the same host are single-flighted through Moka.
- Concurrency across different hosts is bounded at 32 lookups per pass.

```mermaid
sequenceDiagram
    participant Caller as "Ingest / Backfill / Admin API"
    participant Resolver as "GeoResolver"
    participant Cache as "Host Cache"
    participant SSFR as "SSRF Resolver"
    participant DBReader as "MMDB Reader"

    Caller->>Resolver: resolve(host)
    Resolver->>Cache: get(normalized_host)
    alt cached
        Cache-->>Caller: GeoInfo or NoRecord
    else unknown
        Resolver->>Cache: resolve_with_singleflight()
        Resolver->>SSFR: DNS lookup + vetting
        alt DNS failed
            SSFR-->>Resolver: failure
            Resolver->>Cache: short-lived negative TTL
            Caller-->>Caller: No facts, name did not resolve
        else IP resolved
            Resolver->>DBReader: country/city + ASN lookup
            alt record found
                DBReader-->>Resolver: merged facts
                Resolver->>Cache: long-lived geo verdict
                Caller-->>Caller: GeoInfo attached
            else no record
                DBReader-->>Resolver: none
                Resolver->>Cache: geo-negative verdict
                Caller-->>Caller: No facts, but resolved IP may be saved
            end
        end
    end
```

**Diagram sources**
- [geo.rs:611-691](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L611-L691)
- [geo.rs:774-900](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L774-L900)
- [geo.rs:901-1046](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L901-L1046)

**Section sources**
- [geo.rs:527-610](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L527-L610)
- [geo.rs:611-691](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L611-L691)
- [geo.rs:774-900](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L774-L900)

### Backend Registry and File Changes

Databases are opened through a process-wide registry keyed by directory path. Each open operation checks:

- Whether the City reader exists
- Whether the ASN reader exists
- Modification timestamps and sizes

If the filesystem snapshot differs from the registry stamp, the registry reloads the readers on the next use. This means an atomic rename of a fresh `.mmdb` file can take effect without restarting the process.

```mermaid
flowchart TD
    Start(["Open Backends"]) --> ReadMeta["Read City and ASN file metadata"]
    ReadMeta --> Compare{"Registry stamp matches?"}
    Compare -->|Yes| UseCached["Use existing opened readers"]
    Compare -->|No| OpenCity["Try opening City database"]
    OpenCity --> TryASN["Try opening ASN database"]
    TryASN --> CheckEmpty{"At least one readable?"}
    CheckEmpty -->|No| ReturnNone["Return None — no active backend"]
    CheckEmpty -->|Yes| StoreStamp["Store new size/mtime stamp"]
    StoreStamp --> ReturnArc["Return Arc<Backends>"]
```

**Diagram sources**
- [geo.rs:418-525](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L418-L525)
- [geo.rs:691-734](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L691-L734)

**Section sources**
- [geo.rs:418-525](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L418-L525)
- [geo.rs:691-734](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L691-L734)

## Architecture Overview

The lifecycle begins at server startup, before listeners bind, then continues through request handling and scheduled backfill jobs.

```mermaid
flowchart TD
    S1["Process start"] --> Cfg["Load AppConfig<br/>geo.enabled, db_dir, auto_download,<br/>download_urls, sha256, cache_ttl_secs"]
    Cfg --> D1["Spawn geo_download task"]
    Cfg --> R1["Build GeoResolver<br/>open .mmdb files"]
    R1 --> Gate["Startup gate:<br/>country filter requires City DB"]
    D1 --> L1["Listeners bound<br/>start serving"]
    G1{"Database ready with country?"}
    Gate -->|No country and profile needs it| Abort["Abort startup"]
    Gate -->|OK| Continue["Continue"]
    L1 --> I1["Ingestion resolves host → IP → GeoInfo"]
    L1 --> U1["Admin panel resolves hosts on demand"]
    L1 --> B1["Scheduled geo backfill"]
    B1 --> W["Write geo_country, geo_city, geo_asn<br/>retry stamps, attempt counters"]
```

**Diagram sources**
- [main.rs:470-520](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L470-L520)
- [main.rs:685-694](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L685-L694)
- [scheduler.rs:584-605](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L584-L605)

**Section sources**
- [main.rs:470-520](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L470-L520)
- [main.rs:685-710](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L685-L710)
- [scheduler.rs:584-605](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L584-L605)

## Detailed Component Analysis

### Database Download Pipeline

The downloader runs independently from listener binding. Its responsibilities are:

1. Honor `[geo].enabled` and `[geo].auto_download`.
2. Verify that `[geo].db_dir` exists and is writable.
3. Clean orphan temporary download files older than one day.
4. For each required database (City and ASN):
   - Skip if there is no configured URL.
   - Check whether the installed file is present, plausible, and younger than 30 days.
   - Validate the MaxMind metadata marker and `database_type`.
   - Stream up to 512 MiB from an HTTPS-only mirror.
   - Restrict redirects to trusted hosts.
   - Compare the file against an operator-provided SHA-256 when configured.
   - Atomically replace the target file.

```mermaid
flowchart TD
    Start(["ensure_geo_databases"]) --> Enabled{"geo.enabled<br/>and auto_download?"}
    Enabled -->|No| ReturnSkip["Skip download loop"]
    Enabled --> Writable["Check db_dir writability"]
    Writable --> Orphans["Remove .tmp downloads older than 24 hours"]
    Orphans --> Slot{"Per database slot"}
    Slot --> Fresh{"File present,<br/>valid marker, correct type,<br/>younger than 30 days?"}
    Fresh -->|Yes| NextSlot["Next database"]
    Fresh -->|No| Redirect["Validate HTTPS<br/>and redirect hosts"]
    Redirect --> Stream["Stream body capped at 512 MiB"]
    Stream --> Content["Check MaxMind marker<br/>and database_type"]
    Content --> Checksum{"SHA-256 pinned?"}
    Checksum -->|No| Install["Atomic rename to destination"]
    Checksum -->|Yes| Hash["Streamed file hash must match"]
    Hash --> Install
    Install --> Done("Done")
```

**Diagram sources**
- [geo_download.rs:100-115](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L100-L115)
- [geo_download.rs:258-347](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L258-L347)
- [geo_download.rs:452-650](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L452-L650)

Key constants and protections:

| Setting or Limit | Behavior | Why |
|---|---|---|
| `MAX_AGE` = 30 days | Triggers refresh | Keeps database freshness bounded |
| `CONNECT_TIMEOUT` = 15 seconds | Per-download TCP connect timeout | Prevents slow connect hangs |
| `DOWNLOAD_TIMEOUT` = 20 minutes | Whole download ceiling | Mirrors throttle large MMDB files |
| `MAX_MMDB_BYTES` = 512 MiB | Response cap | Stops unbounded disk growth |
| `MAX_REDIRECTS` = 5 | HTTP redirect hop limit | Limits redirect abuse |
| `REDIRECT_HOSTS` | Allows github.com and `.githubusercontent.com` plus the configured mirror host | Ensures release assets do not unexpectedly follow arbitrary URLs |
| `METADATA_MARKER` and `db_type` check | Verifies `.mmdb` and its declared product | Avoids silently installing an HTML error page or another provider’s file |
| Optional `sha256` | Installed only if computed hex matches | Adds provenance beyond the format check |

**Section sources**
- [geo_download.rs:1-43](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L1-L43)
- [geo_download.rs:100-115](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L100-L115)
- [geo_download.rs:258-347](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L258-L347)
- [geo_download.rs:452-650](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L452-L650)

### Lookup During Ingestion

During ingestion, every new or updated proxy row can be stamped with geographic information. The pipeline:

1. Takes the raw host.
2. Runs it through the SSRF resolver so the chosen IPv4/IPv6 address matches what Fumox dials.
3. Looks up country/city from the City database and ASN from the ASN database.
4. Normalizes the ASN into canonical `AS{n}` form.
5. Uses the resulting stamp alongside other source-derived metadata.

The repository writes missing values with `COALESCE`, preserving existing country or ASN columns unless the update provides newer facts. Geo attempts and timing counters are reset when any fact column is refreshed, allowing future retries for previously empty rows.

```mermaid
sequenceDiagram
    participant Feed as "Proxy Feed"
    participant Ingest as "Ingestion Pipeline"
    participant Resolver as "GeoResolver.resolve"
    participant Repo as "Repository Upsert"

    Feed->>Ingest: proxy host, port, params
    Ingest->>Resolver: resolve(host)
    alt host has facts
        Resolver-->>Ingest: GeoInfo
        Ingest->>Repo: upsert with COALESCE(geo_country, geo_city, geo_asn)
        Repo-->>Ingest: success
    else host resolved but no record
        Resolver-->>Ingest: NoRecord with resolved IP
        Ingest->>Repo: upsert without geo columns, optionally store resolved IP
    else DNS failed
        Resolver-->>Ingest: DNS failure
        Ingest->>Repo: skip geo stamping
    end
```

**Diagram sources**
- [geo.rs:824-900](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L824-L900)
- [proxy repo:475-525](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L475-L525)

**Section sources**
- [geo.rs:1-43](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L43)
- [proxy repo:475-525](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L475-L525)

### Background Geo Backfill

The backfill exists for rows that entered the database before geo was available, before a database existed, after a lookup previously returned no facts, or after partial enrichment occurred. It:

- Queries proxies missing any obtainable fact according to the currently loaded database mask.
- Uses oldest primary-key ordering to give precedence to stale rows.
- Pages 500 rows at a time.
- Resolves up to 32 hosts concurrently per page.
- Respects a wall-clock budget derived from `[geo].startup_download_budget_secs`.
- Marks rows whose lookup finds no record so they are skipped for six hours.
- Commits results atomically within transactions.
- Logs the number of updated rows, remaining count, elapsed milliseconds, and whether the budget ended early.

```mermaid
flowchart TD
    Ticked["Scheduler tick"] --> Active{"Geo resolver active?"}
    Active -->|No| EndSkip["Skip this backfill pass"]
    Active --> Query["list_missing_geo(cursor, BATCH, mask)"]
    Query --> BatchGot{"Page received?"}
    BatchGot -->|No| EndFail["Exit pass; logged warning"]
    BatchGot --> Resolve["buffered(GEO_LOOKUP_CONCURRENCY) resolve_host"]
    Resolve --> Outcome{"Outcome per row"}
    Outcome -->|Skipped by budget| LeaveMissing["Leave missing"]
    Outcome -->|No facts| MarkAttempt["Mark attempt timestamp"]
    Outcome -->|Has facts| ApplyUpdate["update_geo"]
    ApplyUpdate --> Commit["Begin transaction, commit all pages"]
    CountRemaining["Count remaining rows by mask"]
    LogSummary["Log updated, remaining, elapsed_ms"]
```

**Diagram sources**
- [geo_backfill.rs:33-163](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L33-L163)
- [geo_backfill.rs:164-303](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L164-L303)

**Section sources**
- [geo_backfill.rs:1-163](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L1-L163)
- [geo_backfill.rs:164-303](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L164-L303)
- [geo.rs:495-525](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L495-L525)
- [proxy repo:692-727](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L692-L727)

### Startup Budgets and Scheduler Timing

There are two distinct budgets and schedules:

| Phase | Budget or Interval | Purpose | Behavior |
|---|---:|---|---|
| Geo download wait | `[geo].startup_download_budget_secs`, capped at 300 seconds | Keeps listeners from waiting too long | Listeners bind first; download keeps running in the background |
| Geo backfill run | Same budget value used as duration | Limits how much work happens around startup | Background task starts after listeners bind |
| Periodic backfill | Scheduled interval driven by scheduler | Continues filling remaining rows | Skips missed ticks and uses a bounded concurrency shape matching ingest |

When profiles filter by country but the resolver cannot supply country facts, startup fails loudly rather than returning empty results.

**Section sources**
- [main.rs:470-520](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L470-L520)
- [main.rs:520-595](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L520-L595)
- [scheduler.rs:584-605](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/scheduler.rs#L584-L605)

## Dependency Analysis

### Configuration Dependencies

All geo behavior originates from `[geo]` configuration:

| Key | Type | Default or Constraint | Meaning |
|---|---|---|---|
| `geo.enabled` | Boolean | Built-in default | Master switch for geo enrichment |
| `geo.db_dir` | Path | Built-in default | Directory searched for `.mmdb` files |
| `geo.cache_max_entries` | Unsigned integer | Built-in default | Maximum hosts in the in-memory resolver cache |
| `geo.cache_ttl_secs` | Unsigned integer | 1–2,592,000 | TTL for geo verdicts |
| `geo.dns_timeout_secs` | Unsigned integer | 1–60 | Timeout for DNS during geo lookup |
| `geo.startup_download_budget_secs` | Unsigned integer | Bounded internally by 300 | Wait budget before listeners bind |
| `geo.auto_download` | Boolean | Built-in default | Whether to download from mirrors automatically |
| `geo.download_urls` | Map | Built-in default maps canonical filenames to public release assets | Mirror selection |
| `geo.sha256` | Map | Empty by default | Optional checksum pinning |

The resolver also depends on `network.dns_timeout_secs`; when zero, it follows `[geo].dns_timeout_secs`, never falling below one second.

**Section sources**
- [config.rs:1017-1098](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1017-L1098)
- [config.rs:1099-1180](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1099-L1180)
- [config.rs:1205-1249](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1205-L1249)

### Resolver, Repository, and Display Name Dependencies

```mermaid
classDiagram
    class GeoResolver {
        +new(config)
        +state()
        +is_active()
        +fact_mask()
        +resolve(host)
        +resolve_detailed(host)
        -backends()
        -resolve_once()
        -resolve_uncached()
    }

    class Backends {
        +city
        +asn
        +mask()
        +is_empty()
        +shared(dir)
    }

    class GeoInfo {
        +ip
        +country_code
        +country_name
        +city_name
        +asn
        +asn_org
        +has_facts()
    }

    class RepositoryRow {
        +geo_country
        +geo_city
        +geo_asn
        +geo_attempts
        +resolved_ip
    }

    class ProxyNameTemplate {
        +flag
        +country
        +city
        +asn
        +asn_org
        +name
        +speed
        +colo
        +loc
        +warp
        +egress_flag
        +egress_country
        +egress_asn
    }

    GeoResolver --> Backends : "reads"
    GeoResolver --> GeoInfo : "returns"
    GeoResolver --> RepositoryRow : "stamps"
    ProxyNameTemplate --> GeoInfo : "renders into names"
```

**Diagram sources**
- [geo.rs:611-900](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L611-L900)
- [geo.rs:418-525](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L418-L525)
- [geo.rs:201-316](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L201-L316)
- [models.rs:89-164](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L89-L164)

**Section sources**
- [geo.rs:418-900](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L418-L900)
- [models.rs:89-164](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L89-L164)

## Performance Considerations

| Concern | Implementation | Administrative Tuning |
|---|---|---|
| Slow DNS | Single-flight per normalized host name, with a dedicated failure cache | `[geo].dns_timeout_secs` |
| Large feeds fan out too many lookups | `GEO_LOOKUP_CONCURRENCY = 32` | Keep default; increasing risks exhausting sockets for very large batches |
| Repeated host names | Host-cache TTL controlled by `[geo].cache_ttl_secs` | Increase when hosts repeat heavily; decrease when geo data changes rapidly |
| Negative DNS responses | Cached for 10 minutes | Tune indirectly by considering feed churn patterns |
| MMDB reads | Readers opened once per directory, shared via process-wide registry | Provide both City and ASN when possible; avoid changing `db_dir` frequently |
| Background backlog | Batch size 500, concurrent capped lookups, wall-clock budget | Adjust startup budget only when you need earlier completion |
| Disk pressure | 512 MiB streaming cap + atomic temp files | Use reliable storage for `[geo].db_dir` and ensure free space exceeds one MMDB file |

The cache TTL default aligns with the periodic backfill cadence so that a host becomes eligible for re-resolution after the normal pass. Negative DNS entries deliberately expire sooner because an unreleased hostname may appear later in the same feed.

**Section sources**
- [geo.rs:20-28](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L20-L28)
- [geo.rs:563-610](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L563-L610)
- [geo.rs:774-900](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L774-L900)
- [geo_backfill.rs:18-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L18-L60)
- [geo_download.rs:14-38](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L14-L38)

## Administrator Responsibilities

### Choosing a Delivery Mode

Administrators choose between two modes:

| Mode | How `.mmdb` files arrive | Who controls URLs and checksums | When to use |
|---|---|---|---|
| Automatic download | Fumox fetches from `[geo].download_urls` and validates format/checksum | Operator supplies `download_urls` and optionally `sha256` | Networks with direct internet access and trust in configured mirrors |
| Manual provision | Operator copies files into `[geo].db_dir` before startup | Operator manages local files or mounted volumes | Firewalled deployments, private mirror mirrors, air-gapped systems |

Automatic download can be disabled globally with `[geo].auto_download = false`. Even when enabled, individual slots skip download if their canonical filename has no configured URL.

### Database Ownership

MaxMind distribution terms apply wherever operators obtain GeoLite2 files. Typical administrative duties include:

- Obtaining licenses for the GeoLite2 City and ASN datasets.
- Downloading or provisioning updated MMDB files regularly.
- Recording the current SHA-256 for each database.
- Updating `geo.download_urls` when moving to another mirror or internal proxy.
- Mounting a persistent volume under `[geo].db_dir`.
- Ensuring the process user has read access and write permission for automatic mode, or read-only access for manual mode.
- Monitoring startup logs, scheduler logs, and dashboard status.
- Rotating expired or outdated database files before service restarts.

### Configuration Paths

| Area | Relevant Keys |
|---|---|
| Enable/disable | `geo.enabled` |
| File location | `geo.db_dir` |
| Download control | `geo.auto_download` |
| Mirror selection | `geo.download_urls` |
| Provenance pinning | `geo.sha256` |
| Caching | `geo.cache_max_entries`, `geo.cache_ttl_secs` |
| DNS timing | `geo.dns_timeout_secs`, `network.dns_timeout_secs` |
| Startup delay | `geo.startup_download_budget_secs` |

Environment variables use the `FUMOX_` prefix and double-underscore section separators. Unknown variables abort startup, helping administrators catch typos early.

**Section sources**
- [config.rs:1017-1098](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1017-L1098)
- [config.rs:1181-1249](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1181-L1249)
- [geo_download.rs:1-43](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L1-L43)

### Update Schedule

Recommended practice:

- Rotate the MMDB files before the instance restarts, or set `auto_download = true` with a monitored mirror URL.
- If downloading automatically, set a reasonable `startup_download_budget_secs` based on mirror latency and bandwidth.
- Prefer a short startup budget if public listeners must become responsive quickly; let the background download finish later.
- If using manual files, establish a deployment procedure to place new City and ASN databases together and rotate them as a unit.

The built-in download logic triggers when a file is absent, malformed, incorrectly typed, or older than 30 days. The loader itself does not schedule daily automated updates; a supervisor, systemd timer, container orchestrator, or cron job should monitor and trigger a restart or placement step.

### Monitoring Download Status

Administrators should watch for:

| Symptom | Likely Cause | Action |
|---|---|---|
| `no GeoLite2 database could be opened yet` | `[geo].db_dir` is empty, wrong path, permissions issue, or files are not MMDB format | Inspect directory contents and ownership |
| `GeoLite2 database download failed` | Network unreachable, mirror returns HTTP error, redirect policy refused, payload not an MMDB | Inspect `download_urls` and mirror health |
| `checksum mismatch` | Stale `sha256`, changed mirror content, corrupted download | Refresh the expected hash |
| `download exceeds the N byte cap` | Mirror response is not a real MMDB | Investigate mirror identity |
| Geo state is `degraded` | Only ASN database is loaded | Add City database if country filtering is needed |
| Geo state is `no databases` | Neither database opened | Provision both City and ASN, or correct `db_dir` |
| `profiles filter by country, but no GeoLite2 City database is available` | Profile allows countries but City database is missing | Install City database or remove country filter |

**Section sources**
- [geo.rs:638-691](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L638-L691)
- [geo.rs:691-734](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L691-L734)
- [main.rs:520-595](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L520-L595)
- [geo_download.rs:312-450](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L312-L450)

## Privacy and Data Handling

Geo enrichment processes proxy host names and their resolved IP addresses. While enrichment is enabled:

- The host name is resolved synchronously through the SSRF resolver.
- The resulting IP is looked up against MaxMind’s binary index.
- Positive geo findings are cached in memory.
- DNS failures are cached separately with a shorter lifetime.
- The resolved IP may be stored alongside the proxy row even when no database record is found.
- Database contents remain on disk in `[geo].db_dir`; they are not included in the application’s committed source tree.

Operators should consider:

- Do not expose sensitive query parameters inside `geo.download_urls`; the downloader redacts URLs in log output, but secrets are still sent to mirrors.
- Pin checksums when possible so a compromised or replaced mirror asset cannot be silently installed.
- Avoid storing private client identifiers in proxy hostnames intended for international feeds if the operator cannot otherwise control downstream exposure.
- Treat geographic attributes such as country and ASN as potentially identifying when combined with other proxy metadata.
- Review retention settings for proxies and fetch logs alongside any geo-related diagnostic output.

The resolver treats DNS failure differently from “no record”:

- **DNS failed**: The name could not be resolved; this says nothing useful about geography.
- **No record**: The IP resolved successfully but the MMDB had no geo record; this is a factual absence and retained longer in cache than transient DNS failures.

**Section sources**
- [geo.rs:1-43](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L43)
- [geo.rs:527-610](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L527-L610)
- [geo.rs:774-900](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L774-L900)
- [geo_download.rs:480-520](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L480-L520)

## Troubleshooting Guide

### Expired or Stale Databases

**Symptoms:**
- Database marked stale or repeatedly downloaded.
- Country or city fields stop updating.
- Country filters return fewer or no results after MaxMind releases new versions.

**Checks:**
1. Confirm the MMDB files’ modification times and sizes.
2. Verify both City and ASN files exist when country and ASN enrichment are desired.
3. Confirm `geo.auto_download` points to a working mirror or that manually placed files match the expected filename and format.
4. If checksum-pinning is configured, confirm the stored hash matches the current MMDB build.

**Resolution:**
- Replace or rotate MMDB files before restart, or fix mirror configuration.
- Update `geo.sha256` if switching to a new dataset build.
- Restart Fumox so loaders open the new files.

**Section sources**
- [geo_download.rs:220-347](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L220-L347)
- [geo_download.rs:452-550](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L452-L550)

### File Permissions

**Symptoms:**
- `db_dir is not writable` or the database file stays absent.
- Automatic mode reports manual fallback advice.
- Manual mode works but automatic download fails on install.

**Checks:**
- Is `[geo].db_dir` the expected persistent mount?
- Can the runtime user create a probe file inside it?
- Are `.mmdb` files readable by the process?
- Are they regular files rather than broken symlinks?

**Resolution:**
- Create or mount the directory before startup.
- Set owner/group and read/write permissions suitable for the process user.
- For manual mode, ensure the directory is mounted read-only after files are copied.
- Clear leftover `.mmdb.*.tmp` files only if you are sure the download is no longer active.

**Section sources**
- [geo_download.rs:170-218](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L170-L218)
- [geo_download.rs:371-450](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L371-L450)

### Lookup Latency

**Symptoms:**
- Ingestion stalls on large feeds.
- Geo backfill logs indicate the budget elapsed.
- Host resolution appears slower than expected.

**Likely Causes:**
- DNS latency.
- Too many unique hosts exceeding the concurrency cap.
- Large backlog not finished within the startup budget.
- Cache miss for very high-cardinality hosts.

**Resolution:**
- Measure DNS performance outside Fumox; tune `geo.dns_timeout_secs` and `network.dns_timeout_secs`.
- Avoid increasing concurrency far beyond 32 unless the deployment can support the resulting DNS/socket load.
- Allow additional backfill passes; repeated scheduled runs fill the remaining backlog.
- Ensure the host list contains repeated hosts; deduplicated feeds benefit more from caching.
- Reduce unnecessary debug logging so latency-sensitive paths are not overwhelmed.

**Section sources**
- [geo.rs:20-28](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L20-L28)
- [geo_backfill.rs:14-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L14-L60)
- [geo_backfill.rs:164-303](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L164-L303)

### Inconsistent Geolocation Across Regions

Possible causes include:

1. **Database version drift:** Different installations or restarts load different MMDB versions.
2. **Region-specific MMDB providers:** Some providers distribute slightly different mappings from MaxMind’s official builds.
3. **Incomplete datasets:** An ASN-only installation has no country/city; a City-only installation has no ASN.
4. **CDN-hosted proxies:** Multiple regions or anycast IPs may map to different physical locations over time.
5. **Cache TTL window:** A host remains in cache until `cache_ttl_secs`; before expiration, old results appear stable even if the underlying IP moved.
6. **Country filter mismatch:** Profiles comparing `geo_country` require the City database; degraded installations may filter unpredictably.

**Resolution:**
- Standardize the MMDB source and rotation policy across instances.
- Record and pin checksums to reproduce exact dataset states.
- Avoid relying solely on city-level accuracy for CDN endpoints.
- Monitor geo state through logs or admin health reporting.
- Adjust `cache_ttl_secs` only when operators understand the trade-off between stability and freshness.

**Section sources**
- [geo.rs:495-525](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L495-L525)
- [geo.rs:638-691](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L638-L691)
- [geo.rs:611-691](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L611-L691)

### Missing or Invalid Coordinates

The implementation distinguishes several cases:

| Scenario | Behavior |
|---|---|
| Host does not resolve | Returns DNS-failed outcome; not treated as a geo record |
| Host resolves to a valid IP | Passes SSRF vetting before lookup |
| IP has no MMDB record | Returns `NoRecord`; preserves resolved IP for storage; negative geo result is cached |
| Coordinate precision is low | City field may be empty; country code/name may still be available |
| City is missing | Templates render country and ASN but leave city empty |
| Country is required by a profile | Startup gate refuses service if City database is unavailable |

**Section sources**
- [geo.rs:824-900](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L824-L900)
- [main.rs:595-684](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L595-L684)
- [geo.rs:495-525](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L495-L525)

## Conclusion

Fumox integrates GeoLite2 enrichment as an optional enhancement designed to improve proxy visibility without risking availability. The design separates responsibility clearly:

- The server module handles safe downloading, mirror constraints, and validation.
- The core resolver owns host resolution, MaxMind reading, caching, and display-name formatting.
- The backfill walks incomplete proxy rows periodically rather than blocking the service forever.
- The configuration surface exposes knobs for download behavior, cache sizing, timeouts, and manual versus automatic database provisioning.

Operational reliability comes from treating database availability as best-effort while guarding critical operations such as country-based profile startup. Administrators should document their MMDB sourcing policy, keep checksums current, monitor logs for download and resolver state changes, and plan backfills around realistic throughput and network conditions.