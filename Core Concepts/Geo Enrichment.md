# Geo Enrichment

<cite>
**Referenced Files in This Document**   
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [repair-geo-stamps.sh](https://github.com/viktor45/fumox/blob/main/scripts/repair-geo-stamps.sh)
- [lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [db.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs)
- [geo.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs)
- [0012_proxies_geo_attempts.sql](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql)
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [geo_download.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs)
- [geo_backfill.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
Fumox enriches each proxy host with geographic context from MaxMind’s free GeoLite2 databases and then incorporates those facts into display names and filtering rules. The system downloads, verifies, caches, and queries two `.mmdb` files:

| File | Kind stored by Fumox | Enrichment contributed by this file |
|---|---|---|
| `GeoLite2-City.mmdb` | Country code, country name, city name | Continent and country; city name when available for an IP block |
| `GeoLite2-ASN.mmdb` | Autonomous System number and organization | ASN text (`AS{n}`) and operator name |

The older separate `GeoLite2-Country.mmdb` is not read. If only one database loads successfully, Fumox operates in a degraded but functional mode (for example, ASN-only enrichment when only the ASN database is present). When neither database is available, geo enrichment automatically degrades to no-op; it does not prevent startup or normal operation.

This document explains the download lifecycle, on-disk cache behavior, lookup path, stored fields, scheduled backfill, privacy implications, configuration options, performance trade-offs, corruption detection, and operational repair procedures.

**Section sources**
- [README.md:17-44](https://github.com/viktor45/fumox/blob/main/README.md#L17-L44)
- [geo.rs:8-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L8-L24)

## Project Structure
The geolocation feature spans two crates and supporting deployment artifacts:

- **Library layer**: Shared models, configuration, MaxMind reader access, DNS + SSRF integration, and process-wide database registry are in `fumox-core`.
- **Server layer**: Startup download, background backfill, scheduler interaction, and egress enrichment are in `fumox-server`.
- **Deployment layer**: Docker Compose defines the shared `/shared/geo` volume where the databases live and sets `FUMOX_GEO__DB_DIR=/shared/geo`, overriding any path in `app.toml`.
- **Operations scripts**: A one-shot repair script clears corrupted or obsolete geo stamps so the startup backfill can re-resolve them safely.

```mermaid
graph TB
    Client["Client / Sub Request"] --> Server["fumox-server"]
    Server --> CoreGeo["fumox-core geo resolver"]
    CoreGeo --> MmdbCity["GeoLite2-City.mmdb<br/>country + city"]
    CoreGeo --> MmdbAsn["GeoLite2-ASN.mmdb<br/>asn + org"]
    Server --> Cache["Per-host in-memory cache"]
    Server --> DB["SQLite (WAL)"]
    Scheduler["Scheduler loop"] --> Server
    Backfill["Geo backfill pass"] --> DB
    Backfill --> CoreGeo
```

**Diagram sources**
- [geo.rs:260-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L260-L350)
- [geo_backfill.rs:15-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L15-L60)
- [main.rs:507-524](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L507-L524)

**Section sources**
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [docker-compose.yml:14-35](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L14-L35)
- [docker-compose.yml:61-68](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L61-L68)

## Core Components

### Geo Resolver and GeoInfo
The resolver maps a hostname or literal address to `GeoInfo`:

| Field | Meaning | Source | Availability condition |
|---|---|---|---|
| `ip` | Resolved canonical address used by the dial path | DNS resolution through the shared SSRF pipeline | Available whenever the name resolves to at least one usable IP |
| `country_code` | ISO 3166-1 alpha-2 code (for example, `DE`) | City database | City database loaded and IP covered by a record |
| `country_name` | English country name | City database | City database loaded and record provides it |
| `city_name` | City name | City database | City database loaded and record includes a city |
| `asn` | Numeric autonomous system number | ASN database | ASN database loaded and IP covered by a record |
| `asn_org` | AS organization name | ASN database | ASN database loaded and record includes an organization |

A row may be enriched even if only some fields are known. For example, an ASN lookup can succeed while the City database has no entry for that IP block; the resulting fact still counts as enriched.

**Section sources**
- [geo.rs:25-98](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L25-L98)
- [geo.rs:260-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L260-L350)

### Name Template Expansion
Geographic facts are embedded into display names through a template language. Placeholders supported by the geo layer include:

| Placeholder | Result |
|---|---|
| `{flag}` | Unicode flag emoji derived from `country_code` |
| `{country}` | English country name; falls back to ISO code if no name is present |
| `{city}` | City name, empty when unavailable |
| `{asn}` | Canonical `AS{n}` text |
| `{asn_org}` | Organization name, empty when unavailable |
| `{name}` | Original proxy name passed by the caller |

Whitespace-only fragments between empty values are collapsed and removed, so missing city or ASN does not leave double separators. Unknown placeholders stay verbatim rather than disappearing, which lets validation detect misconfigured templates.

```mermaid
flowchart TD
    Start(["Template input"]) --> Parse["Split into literal segments and {placeholders}"]
    Parse --> Resolve{"Place key"}
    Resolve -->|flag, country, city, asn, asn_org| Lookup["Look up GeoInfo fields"]
    Resolve -->|name| UseOriginal["Use original proxy name"]
    Resolve -->|unknown| Literal["Keep placeholder text verbatim"]
    Lookup --> Collapse["Collapse whitespace and drop pure separators"]
    Literal --> Collapse
    UseOriginal --> Collapse
    Collapse --> End(["Rendered display name"])
```

**Diagram sources**
- [geo.rs:200-330](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L200-L330)

**Section sources**
- [geo.rs:100-235](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L100-L235)

### Database Registry and Corruption Detection
Each process opens the City and ASN database files once per configured directory. The registry compares the new file sizes and modification times against the saved stamp before keeping an already opened reader. If the filesystem shows a different version after startup, the next lookup reloads the files from disk, so a newly installed `.mmdb` can take effect without restart.

When opening a database:

- Missing file → no facts from that kind, no startup failure.
- Present but unreadable → a warning is logged and that kind is skipped.
- Corrupt or wrong-format file → treated as unreadable and skipped.
- Atomic update → because the downloader installs into place atomically, readers never see a half-written file; they switch to the previous or the new complete copy depending on timing.

```mermaid
stateDiagram-v2
    [*] --> Opening
    Opening --> Loaded : "valid .mmdb"
    Opening --> SkippedKind : "missing"
    Opening --> WarnAndSkip : "unreadable or corrupt"
    Loaded --> ReloadOnChange : "size or mtime changed"
    ReloadOnChange --> LoadingNew
    LoadingNew --> Loaded : "new valid copy"
    LoadingNew --> SkippedKind : "new file missing"
    LoadingNew --> WarnAndSkip : "new file corrupt/unreadable"
```

**Diagram sources**
- [geo.rs:300-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L300-L420)

**Section sources**
- [geo.rs:260-445](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L260-L445)

## Architecture Overview
At startup, Fumox performs three overlapping operations under a single time budget:

1. **Download GeoLite2 files** into the configured database directory, skipping when auto-download is disabled or when the operator provides files manually.
2. **Bind listeners** even if the download did not finish within the budget.
3. **Start a background backfill pass** that fills the `proxies.geo_*` columns for historical rows that are missing data.

The public subscription endpoints therefore remain responsive even when mirrors are slow or unreachable; geo enrichment becomes gradually available as the process boots and backfills.

```mermaid
sequenceDiagram
    participant Init as "Startup"
    participant Downloader as "Geo Downloader"
    participant Service as "Server Listener"
    participant Backfill as "Background Backfill"
    participant DB as "SQLite"
    participant Resolver as "Geo Resolver"

    Init->>Downloader: Spawn database download task
    Init->>Service: Bind listeners<br/>within startup download budget
    Service-->>Init: Ready (possibly without geo)
    Init->>Backfill: Spawn backfill pass
    loop Backfill pass
        Backfill->>DB: Query rows missing geo facts
        DB-->>Backfill: Page of proxies
        alt Host is known to a loaded database
            Backfill->>Resolver: Resolve host through SSRRF + MMDB
            Resolver-->>Backfill: GeoInfo
            Backfill->>DB: Store country, city, ASN
        else Host unknown or retry window active
            Backfill->>DB: Mark attempt / skip temporarily
        end
    end
```

**Diagram sources**
- [main.rs:507-524](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L507-L524)
- [main.rs:683-697](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L683-L697)
- [geo_backfill.rs:25-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L25-L120)
- [geo_download.rs:73-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L73-L92)

**Section sources**
- [README.md:17-44](https://github.com/viktor45/fumox/blob/main/README.md#L17-L44)
- [main.rs:507-524](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L507-L524)
- [main.rs:683-697](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L683-L697)

## Detailed Component Analysis

### Download Lifecycle
Fumox manages two GeoLite2 databases:

| Database kind | Expected filename | Metadata type checked inside `.mmdb` |
|---|---|---|
| City | `GeoLite2-City.mmdb` | `GeoLite2-City` |
| ASN | `GeoLite2-ASN.mmdb` | `GeoLite2-ASN` |

#### Initial Check and Validation
Before downloading, each file is inspected:

- If the file is absent, truncated, broken, or contains unexpected metadata, it is replaced.
- If the file is reasonably fresh (younger than 30 days), it may be reused as-is.
- Older files are considered candidates for refresh.

The implementation treats the first field of the MaxMind metadata block (`database_type`) as a required product match. This prevents a mirror that serves the ASN database under the City filename from silently replacing the country/city lookup with the wrong contents.

#### Download Rules
Every downloaded stream is guarded:

- Maximum transfer size: 512 MiB.
- Per-download timeout: 20 minutes.
- Connect timeout: 15 seconds.
- Redirect hop limit: five hops.
- Allowed redirect targets: `github.com` plus operators’ configured mirror host and standard GitHubusercontent subdomains.
- Content format check: required MaxMind marker string near the end of the file.
- Optional SHA-256 pin: listed checksums must match before installation.
- Atomic install: written to a temporary file first, then renamed into place.

These constraints exist because the downloaders run unattended and handle content from sources that could be compromised or mis-typed.

```mermaid
flowchart TD
    Start(["Startup check"]) --> AutoOff{"auto_download enabled?"}
    AutoOff -->|No| Manual["Operator provides .mmdb files"]
    AutoOff -->|Yes| Writable{"db_dir writable?"}
    Writable -->|No| SkipDbDir["Skip automatic download"]
    Writable -->|Yes| CheckFiles["Inspect existing .mmdb files"]
    CheckFiles --> Fresh{"File newer than 30 days and valid?"}
    Fresh -->|Yes| UseExisting["Use existing database"]
    Fresh -->|No| FetchUrl{"Download URL configured?"}
    FetchUrl -->|No| LogWarn["Warn and leave manual fallback"]
    FetchUrl -->|Yes| Download["HTTP(S) stream to temp file"]
    Download --> Validate["Validate size, marker, redirects, optional SHA-256"]
    Validate --> Valid{"Valid?"}
    Valid -->|Yes| Install["Atomic rename into db_dir"]
    Valid -->|No| RetryNextStart["Skip; partial temp may be cleaned"]
```

**Diagram sources**
- [geo_download.rs:38-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L38-L92)
- [geo_download.rs:94-133](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L94-L133)
- [geo_download.rs:135-176](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L135-L176)

**Section sources**
- [README.md:17-44](https://github.com/viktor45/fumox/blob/main/README.md#L17-L44)
- [geo_download.rs:1-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L1-L24)
- [geo_download.rs:30-92](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L30-L92)
- [geo_download.rs:94-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L94-L200)

### In-Memory Caching Strategy
Two `moka` async caches serve different purposes:

| Cache | Key | Value | TTL |
|---|---|---|---|
| `facts` | Hostname | Positive lookup or “no database record” verdict | `[geo].cache_ttl_secs`, default 6 hours |
| `dns_failures` | Hostname | DNS error reason | Hardcoded 10 minutes (`NEGATIVE_TTL`) |

The positive/negative distinction matters: a hostname that fails to resolve is transient feed noise and is cached briefly, while a resolved address that the database does not know is a legitimate fact about that address and persists longer.

For large feeds, the resolver also caps concurrent host lookups at 32. This limits the cost of asynchronous DNS resolution, which can block for up to `[geo].dns_timeout_secs` per unresolved domain.

#### Storage Implications
The default cache allows 16,384 entries. Each entry stores a string key and either a compact `GeoInfo` reference or a short “no record” value; however, the underlying `.mmdb` files themselves remain on disk and are mapped by the OS page cache. The process-wide database registry ensures that all resolvers share already-opened readers, avoiding another ~80 MB read per route through the system.

```mermaid
flowchart TD
    Entry(["Resolve(host)"]) --> Dns["DNS via SSRF"]
    Dns --> Resolved{"Resolved?"}
    Resolved -->|No| NegCache["Check negative DNS cache"]
    NegCache --> ReturnNeg["Return DnsFailed"]
    Resolved -->|Yes| FactsCache["Check GeoInfo cache"]
    FactsCache --> Hit{"Hit?"}
    Hit -->|Yes| ReturnFacts["Return cached facts/no-record"]
    Hit -->|No| OpenDb["Load City/ASN databases if needed"]
    OpenDb --> Lookups["MMDB lookup(s)"]
    Lookups --> Merge["Merge known fields"]
    Merge --> SetCache["Write facts or no-record"]
    SetCache --> ReturnPos["Return GeoInfo"]
```

**Diagram sources**
- [geo.rs:13-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L13-L24)
- [geo.rs:470-610](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L470-L610)
- [config.rs:2119-2137](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L2119-L2137)

**Section sources**
- [geo.rs:13-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L13-L24)
- [geo.rs:468-610](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L468-L610)
- [config.rs:1017-1098](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1017-L1098)
- [config.rs:2119-2137](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L2119-L2137)

### Scheduled Backfill and Repair
Ingestion computes geo facts for new or updated proxies, but gaps can still appear when:

- A proxy was inserted before Geo was enabled.
- The server ran with geo disabled.
- An earlier lookup failed.
- Only part of the expected data was recorded.
- A bug or schema change left columns NULL despite enrichment logic expecting otherwise.

The backfill walks missing rows oldest-first, batches them, respects concurrency limits, stops when its wall-clock budget expires, and logs how many rows remain. Rows whose host is permanently unknown to any loaded database are marked so later passes do not repeatedly consume the budget.

The associated migration adds:

| Column | Type | Purpose |
|---|---|---|
| `geo_attempts` | Integer | Number of consecutive failed geo lookups |
| `last_geo_attempt_at` | Unix timestamp | When the last attempt occurred |

An index on `last_geo_attempt_at` keeps the retry-window filtering efficient.

```mermaid
flowchart TD
    StartPass(["Backfill pass starts"]) --> Active{"Geo resolver active?"}
    Active -->|No| ExitSkipped["Exit without work"]
    Active -->|Yes| Page["Load page of missing rows"]
    Page --> Empty{"Any rows?"}
    Empty -->|No| ExitDone["Exit: no more work"]
    Empty -->|Yes| Resolve["Resolve hosts concurrently<br/>≤ GEO_LOOKUP_CONCURRENCY"]
    Resolve --> Success{"Lookup succeeded?"}
    Success -->|Yes| Store["Store returned GeoInfo fields"]
    Success -->|No| Mark["Mark attempt; schedule retry"]
    Store --> MoreHasMore{"More pages?"}
    Mark --> MoreHasMore
    MoreHasMore -->|Yes| Page
    MoreHasMore -->|No| ExitSummary["Log updated / remaining counts"]
```

**Diagram sources**
- [geo_backfill.rs:15-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L15-L120)
- [0012_proxies_geo_attempts.sql:1-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql#L1-L17)

**Section sources**
- [geo_backfill.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L1-L120)
- [0012_proxies_geo_attempts.sql:1-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql#L1-L17)
- [db.rs:1-33](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/db.rs#L1-L33)

### Configuration Reference
The `[geo]` section controls how Fumox obtains and uses GeoLite2 data.

| Setting | Default | Behavior |
|---|---:|---|
| `enabled` | `true` | Master switch for geo enrichment |
| `db_dir` | `config` | Directory scanned for `.mmdb` files |
| `cache_max_entries` | `16384` | Maximum hosts in the process-wide geo cache |
| `cache_ttl_secs` | `21600` (6 hours) | How long a positive or no-record host verdict stays cached |
| `dns_timeout_secs` | `5` | Timeout for the hostname-to-IP step; also acts as the default SSRF DNS timeout when `[network].dns_timeout_secs` is unset |
| `startup_download_budget_secs` | `60` | How long startup may wait for GeoLite2 downloads; clamped to 300 seconds maximum |
| `auto_download` | `true` | Whether Fumox downloads the databases itself |
| `download_urls` | Built-in GitHub release URLs | Mapping from filename to download URL |
| `sha256` | Empty map | Optional checksum pin per filename |

#### Compose-Specific Path
In the provided Docker Compose configuration, the geo directory environment variable overrides the TOML default:

- `FUMOX_GEO__DB_DIR=/shared/geo`
- The server container mounts `fumox-geo:/shared/geo`.
- The GeoLite2 files are therefore managed through the named volume, not `./config`.

If you override `FUMOX_CONFIG`, remember that the environment variable outranks `app.toml`; dropping `.mmdb` files into `./config` will not make Fumox see them unless it actually reads that path.

#### Recommended Mirror Options
For restricted networks, configure private `download_urls` pointing to an internal mirror of the same filenames. If you have a pinned MaxMind build:

- Keep `auto_download = true` so Fumox validates and atomically installs the file.
- Set per-file `sha256` values for integrity protection.
- Alternatively, set `auto_download = false` and place verified `.mmdb` files directly into `[geo].db_dir`; Fumox never writes when auto-download is off.

```mermaid
flowchart TD
    Config["[geo] settings"] --> Enabled{"enabled?"}
    Enabled -->|No| Disabled["No geo lookups"]
    Enabled -->|Yes| Mode{"auto_download?"}
    Mode -->|False| Manual["Operator places .mmdb files in db_dir"]
    Mode -->|True| Mirrors["Use download_urls + sha256"]
    Mirrors --> Installed["Database available on disk"]
    Manual --> Installed
    Installed --> Resolver["Process opens MMDB readers"]
```

**Diagram sources**
- [config.rs:1017-1098](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1017-L1098)
- [config.rs:2113-2156](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L2113-L2156)
- [docker-compose.yml:61-68](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L61-L68)

**Section sources**
- [config.rs:1017-1098](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1017-L1098)
- [config.rs:2113-2156](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L2113-L2156)
- [docker-compose.yml:57-76](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L57-L76)

### Data Model Fields Persisted by Geo Enrichment
Geo facts are normalized and persisted alongside other proxy identity and health information. Conceptually, the relevant enrichment fields represent:

| Field | Type | Notes |
|---|---|---|
| Resolved IP | String | The IP selected for connection; kept even when no database record exists |
| Country code | Nullable string | ISO 3166-1 alpha-2; populated by City database |
| Country name | Nullable string | English name; populated by City database |
| City name | Nullable string | Populated by City database when available |
| ASN | Canonical string | Stored as plain text such as `AS13335`, not raw numeric bytes |
| ASN organization | Nullable string | Operator name from ASN database |
| Attempt counter | Integer | Counts consecutive failed geo attempts |
| Last geo attempt time | Integer | Unix timestamp controlling retry-backoff window |

The stored ASN representation is intentionally canonicalized so comparisons across ingest paths, the admin panel, and cleanup logic agree.

The exact SQLite schema lives under migrations and model code; the comment above summarizes how these fields behave during enrichment and backfill.

**Section sources**
- [geo.rs:35-98](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L35-L98)
- [geo_backfill.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L1-L30)
- [0012_proxies_geo_attempts.sql:1-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/migrations/0012_proxies_geo_attempts.sql#L1-L17)

### Privacy Considerations
Geo enrichment depends on DNS resolution followed by a local IP lookup. Operators should understand the privacy boundary:

- Fumox resolves hostnames owned by upstream subscription providers or target proxy hosts.
- It then looks up the resolved IP in locally cached MaxMind files; it does not send requestor IPs or query strings to MaxMind.
- The resolver chooses the same address family and candidate address that the dial path would use, so the enrichment describes the actual network endpoint being contacted, not every sibling record behind the same DNS name.
- Negative DNS results and failed database lookups are still cached for bounded periods, so repeated probes of the same unstable host may appear in logs and cache entries.
- Because enrichment is tied to proxied host addresses, sensitive infrastructure can become visible through proxy display names, logs, reports, or exported subscriptions. Treat `.mmdb` files as containing operational metadata.
- Retain or encrypt the Fumox database and volumes according to your organization’s retention policy for hosted proxy identities.
- Prefer a controlled internal mirror or preloaded `.mmdb` files when compliance requires limiting outbound requests from workers.

**Section sources**
- [geo.rs:8-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L8-L24)
- [geo.rs:500-610](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L500-L610)

## Dependency Analysis
The following dependencies connect the major parts of the geolocation feature:

```mermaid
graph LR
    AppConfig["AppConfig::geo"] --> GeoConfig["GeoConfig"]
    GeoConfig --> GeoResolver["GeoResolver"]
    GeoConfig --> DownloadScheduler["geo_download::ensure_geo_databases"]
    GeoResolver --> MaxMindDb["MaxMind Reader"]
    GeoResolver --> SsrfRes["ssrf::lookup_with_timeout"]
    MainRs["server main"] --> GeoDownloader["spawn_geo_download"]
    MainRs --> GeoBackfill["backfill_missing_geo_within_budget"]
    GeoResolver --> BackendsRegistry["process-wide .mmdb registry"]
```

**Diagram sources**
- [config.rs:1017-1098](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1017-L1098)
- [main.rs:683-697](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L683-L697)
- [main.rs:507-524](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L507-L524)
- [geo.rs:300-445](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L300-L445)
- [geo_backfill.rs:15-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L15-L60)

**Section sources**
- [config.rs:1017-1098](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1017-L1098)
- [geo.rs:300-445](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L300-L445)
- [main.rs:507-524](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L507-L524)

## Performance Considerations

### Database Size Impact
- The City database is approximately 70–80 MB. Both City and ASN readers are loaded once per process and shared across routes and concurrent jobs.
- Memory pressure comes primarily from the process mapping the `.mmdb` files and the Rust heap holding `GeoInfo` references, not from duplicating the full database in application memory.
- Avoid enabling multiple unrelated instances unnecessarily if memory is constrained, since each process maintains its own registry of opened readers.

### CPU and I/O Trade-offs
- Reading the database is fast once memory-mapped; DNS resolution is generally the larger variable cost for domains.
- Caching per-host results avoids repeated DNS and MMDB work for hosts appearing often in subscription feeds.
- Increasing `cache_max_entries` reduces recomputation but increases RSS proportionally.
- Lowering `cache_ttl_secs` improves freshness after updates but increases lookups under heavy traffic.
- Higher `GEO_LOOKUP_CONCURRENCY` helps large backfill passes when hosts are unknown, but it also multiplies concurrent DNS sockets; Fumox caps it at 32.

### Accuracy vs Resource Consumption
| Goal | Recommendation | Effect |
|---|---|---|
| Lower startup latency | Accept partial geo at first; rely on backfill | Listeners bind faster; enrichment improves over the startup budget window |
| Reduce bandwidth | Use internal mirror or `auto_download = false` | Fewer outbound requests; requires manual distribution |
| Improve name accuracy | Run periodic backfill and ensure both databases load | Country, city, and ASN facts are filled progressively |
| Limit memory usage | Keep default or tune `cache_max_entries` conservatively | Reduces peak RSS at the cost of recomputation |
| Minimize cold-start latency | Preload `.mmdb` in `/shared/geo` | Bypasses first-start download penalty |

**Section sources**
- [geo.rs:13-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L13-L24)
- [geo.rs:260-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L260-L350)
- [geo.rs:470-610](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L470-L610)
- [geo_download.rs:40-52](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L40-L52)
- [config.rs:2119-2137](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L2119-L2137)

## Troubleshooting Guide

### Geo Enrichment Is Completely Disabled
**Symptoms:** Names show no flag, country, city, or ASN. Logs mention geo enrichment disabled or no databases.

**Checks:**
1. Verify `[geo].enabled` is `true`.
2. Confirm that `db_dir` points at a writable directory containing the correct filenames.
3. Check whether the server is running without a database: the resolver state may be `disabled`, `no databases`, `degraded`, or `ready`.
4. In Docker Compose, verify `FUMOX_GEO__DB_DIR` is mounted as `/shared/geo` and the volumes are attached.

**Resolution:** Enable geo, mount the volumes, or preload `.mmdb` files before start.

**Section sources**
- [geo.rs:445-495](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L445-L495)
- [README.md:17-44](https://github.com/viktor45/fumox/blob/main/README.md#L17-L44)
- [docker-compose.yml:61-68](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L61-L68)

### Download Failed or Stalled
**Symptoms:** Warning that database download failed; database age remains old; partial `.tmp` files in the directory.

**Likely causes:**
- Network restriction or blocked GitHub/GitHubusercontent.
- Mirror down or throttled link.
- Missing `download_urls` entry for one database kind.
- Optional `sha256` mismatch leaves the previous file untouched.
- Budget exceeded.

**Resolution:**
- Configure a reliable internal mirror URL.
- Pin `sha256` when mirroring custom builds.
- Verify outbound HTTPS access to configured mirrors.
- Inspect `_MAX_AGE` semantics: stale files trigger re-download.
- Remove orphaned `.tmp` files only after stopping the server; the built-in cleanup ignores live downloads based on file age.

**Section sources**
- [geo_download.rs:30-52](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L30-L52)
- [geo_download.rs:94-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L94-L200)
- [config.rs:2143-2156](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L2143-L2156)

### Database Is Corrupted or Wrong Format
**Symptoms:** Server starts but skips one or both databases; log warns about an unreadable `.mmdb` file.

**Detection mechanism:**
- Read-time failure produces a warning and marks that database kind unavailable.
- On restart, atomic renames replace the old file; the next lookup detects changed size/mtime and reopens.
- Bad content fails the internal MaxMind marker and metadata-type check rather than becoming a partially trusted lookup.

**Repair steps:**
1. Stop the server if you need to inspect or remove a damaged file.
2. Delete the corrupted `.mmdb`.
3. Restart the server to allow the downloader to fetch a fresh copy, or replace it manually if `auto_download = false`.
4. Ensure the file is named exactly `GeoLite2-City.mmdb` or `GeoLite2-ASN.mmdb`.

**Section sources**
- [geo.rs:340-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L340-L420)
- [geo_download.rs:1-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_download.rs#L1-L24)

### Backfilled Records Remain NULL or Contain Old Values
**Cause:** Historical rows predating geo support, interrupted ingestion, or a known migration defect paired geo stamps with the wrong host list.

**Procedure using the repair script:**
1. Stop both `fumox-server` and `fumox-probe`.
2. Run the repository script so it backs up the database and clears NULL-prone geo columns in batches.
3. Restart the server.
4. Watch the startup backfill log for updated/remaining counts.

The backup path permissions, symlink refusals, and control-character validation protect credentials stored alongside proxy records.

```mermaid
flowchart TD
    Start(["Run repair script"]) --> Stop["Ensure server + probe are stopped"]
    Stop --> Backup["VACUUM INTO backup with restrictive umask"]
    Backup --> Count["Count affected rows"]
    Count --> ClearBatch["Batch-update geo_country/city/asn to NULL"]
    ClearBatch --> Verify["Verify remaining stamped rows"]
    Verify --> Restart["Restart server"]
    Restart --> Backfill["Startup geo backfill re-resolves hosts"]
    Backfill --> Done(["Corrected fields repopulated"])
```

**Diagram sources**
- [repair-geo-stamps.sh:1-50](https://github.com/viktor45/fumox/blob/main/scripts/repair-geo-stamps.sh#L1-L50)
- [repair-geo-stamps.sh:140-209](https://github.com/viktor45/fumox/blob/main/scripts/repair-geo-stamps.sh#L140-L209)
- [geo_backfill.rs:15-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/geo_backfill.rs#L15-L60)

**Section sources**
- [repair-geo-stamps.sh:1-50](https://github.com/viktor45/fumox/blob/main/scripts/repair-geo-stamps.sh#L1-L50)
- [repair-geo-stamps.sh:70-110](https://github.com/viktor45/fumox/blob/main/scripts/repair-geo-stamps.sh#L70-L110)
- [repair-geo-stamps.sh:140-209](https://github.com/viktor45/fumox/blob/main/scripts/repair-geo-stamps.sh#L140-L209)

### IPv4 vs IPv6 Differences
The resolver follows the same decision path used by the connection layer: it selects the address family vetted by the shared SSRF policy before performing the GeoIP lookup. Consequently, enrichment reflects the IP family actually chosen for transport, not every possible result for the hostname.

Implications:
- A dual-stack proxy can produce different country, city, or ASN facts depending on whether the system dials IPv4 or IPv6.
- If only one database contains the selected family’s range, only those facts populate.
- Negative or DNS failures are cached independently for the failing resolution, not mixed with successful address facts.
- To reproduce client behavior accurately, observe which address family the dial path picks before consulting logs or exports.

**Section sources**
- [geo.rs:8-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L8-L24)
- [geo.rs:470-610](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L470-L610)

### Restricted Network Environment
When outbound access to the configured mirrors is blocked:

| Approach | Steps |
|---|---|
| Internal mirror | Replace `download_urls` with a trusted CDN, package manager, or artifact repository serving the same filenames |
| Offline deployment | Set `auto_download = false` and copy validated `.mmdb` files into the configured `db_dir`, which Docker Compose maps to `/shared/geo` |
| Checksum pinning | Add the corresponding `sha256` entries to reject unsigned or drifted downloads |
| Controlled rotation | Replace both files during a planned maintenance window so the atomic install and metadata check validate them together |
| Backup strategy | Include the SQLite volume and the `/shared/geo` volume in backups; neither directory belongs in source control |

**Section sources**
- [config.rs:1045-1059](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1045-L1059)
- [config.rs:2143-2156](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L2143-L2156)
- [docker-compose.yml:21-35](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L21-L35)

## Conclusion
Fumox’s geo enrichment is an optional, resilient enhancement rather than a hard dependency. At startup it downloads or validates GeoLite2 City and ASN databases under strict size, redirect, checksum, and format guards, then shares the open readers across the process. Requests receive per-host cached facts, including country code, country name, city, ASN, and organization where available. Historical gaps are repaired by a budget-bounded background backfill that distinguishes temporary lookup failures from permanent “host unknown” cases.

For production deployments, prefer a controlled internal mirror or preloaded `.mmdb` files, keep the geo and data volumes in your backup routine, align `cache_ttl_secs` with your expected enrichment refresh cadence, and monitor logs for the four geo states: disabled, no databases, degraded, and ready. When corruption or stale records occur, use the provided repair script followed by a server restart to let the backfill rebuild accurate host-based facts.