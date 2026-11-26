# Sources and Profiles Management

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [crates/fumox-core/src/models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [crates/fumox-core/src/repo/sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs)
- [crates/fumox-core/src/repo/profiles.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs)
- [crates/fumox-server/src/admin/handlers/sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs)
- [crates/fumox-server/src/admin/handlers/profiles.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs)
- [crates/fumox-core/src/config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [locales/en.toml](https://github.com/viktor45/fumox/blob/main/locales/en.toml)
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
This document explains how to manage subscription sources and profiles end-to-end using the Fumox admin panel, plus what happens beneath the surface. A **source** is a URL that returns a proxy list; a **profile** is a named subscription endpoint composed from one or more sources and rendered as a concrete output format.

At a high level:
- You create one or more sources, configure where to fetch them and how to interpret their payload.
- You assemble those sources into one or more profiles, choosing an output format, optional access token, slug, country filter, enabled state, and pipeline overrides.
- The server periodically refreshes enabled sources, parses and normalizes proxies, applies pipelines, performs health checks, and serves stable subscription URLs for clients.

**Section sources**
- [USERGUIDE.md:41-100](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L41-L100)
- [USERGUIDE.md:280-365](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L280-L365)

## Project Structure
The relevant implementation spans two crates:
- `fumox-core` defines domain models (`Source`, `Profile`), persistence, migrations, and validation helpers.
- `fumox-server` implements the admin HTTP handlers, templates, and UI flows around creation, editing, toggling, refreshing, and deleting.

```mermaid
graph TB
    subgraph "Admin Panel"
        AdminSources["Sources Handlers<br/>list / new / edit / toggle / refresh / delete"]
        AdminProfiles["Profiles Handlers<br/>list / new / edit / toggle / delete"]
    end

    subgraph "Core Models & Storage"
        Models["Domain Models<br/>Source, Profile, Encoding, InputFormat, OutputFormat"]
        RepoSources["Sources Repository<br/>CRUD + fetch-stamp tracking"]
        RepoProfiles["Profiles Repository<br/>CRUD + composition + enable toggle"]
    end

    DB[("SQLite Database")]
    Client["Your Proxy Client"]

    Client -->|"GET /sub/{id}"| AdminProfiles
    AdminProfiles --> RepoProfiles
    RepoProfiles --> RepoSources
    RepoSources --> Models
    RepoProfiles --> Models
    RepoSources --> DB
    RepoProfiles --> DB
```

**Diagram sources**
- [crates/fumox-server/src/admin/handlers/sources.rs:180-260](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L180-L260)
- [crates/fumox-server/src/admin/handlers/profiles.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L1-L120)
- [crates/fumox-core/src/models.rs:500-780](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L500-L780)
- [crates/fumox-core/src/repo/sources.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L200)
- [crates/fumox-core/src/repo/profiles.rs:1-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L1-L180)

**Section sources**
- [USERGUIDE.md:41-100](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L41-L100)

## Core Components
### Source Model
A source carries its identity (`id`, optional `slug`, optional `/src` access token), fetching configuration, ingestion filters, metadata, and status:
- Name (string up to 200 characters).
- Slug (optional; used for `/src/{slug}`).
- Access token (optional; protects `/src`).
- URL (`http(s)` subscription source; private-address SSRF vetting during form save).
- Enabled flag.
- Response encoding: `auto`, `plain`, or `base64`.
- Pinned input format: auto-detect, URI list, Clash YAML, or sing-box JSON.
- Protocol allowlist (e.g., `vless`, `vmess`, `trojan`, `ss`, `hysteria2`, `tuic`, `mieru`, `socks5`, `naive`, `snell`, `anytls`); empty means accept all supported schemes.
- Cache TTL (seconds; scheduler period and cache freshness).
- Tags (comma-separated labels shown in the list filter).
- Pipeline JSON (per-source processing rules).
- Extra headers (secret `Key: value` map; usually authorization).
- IP family preference: default, strict IPv4, or strict IPv6.
- Status fields: last fetched time, last error, error class.

**Section sources**
- [crates/fumox-core/src/models.rs:500-575](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L500-L575)
- [USERGUIDE.md:540-576](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L540-L576)

### Profile Model
A profile is a named combination of sources and output rules:
- Name, optional slug, optional `/sub` access token.
- Output format: URI list, Base64-encoded URI list, Clash, or sing-box.
- Pipeline overrides applied on top of per-source pipelines.
- Country filter (ISO 3166-1 alpha-2 codes); while set, only countries in the list are served.
- Flag controlling whether unknown-country proxies may be included when the country filter is set.
- Enabled flag and timestamps.

**Section sources**
- [crates/fumox-core/src/models.rs:710-760](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L710-L760)
- [crates/fumox-core/src/repo/profiles.rs:10-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L10-L70)

## Architecture Overview
The user workflow begins at the admin panel and flows through handlers into repository methods backed by SQLite. The server also runs a scheduler to periodically fetch enabled sources, which affects both profile output and public endpoints.

```mermaid
sequenceDiagram
    participant Operator as "Operator"
    participant AdminPanel as "Admin Panel"
    participant SrcHandler as "Sources Handler"
    participant ProfHandler as "Profiles Handler"
    participant RepoS as "Sources Repository"
    participant RepoP as "Profiles Repository"
    participant Scheduler as "Background Fetcher"
    participant DB as "SQLite"

    Operator->>AdminPanel: Open Sources → New
    AdminPanel->>SrcHandler: GET /admin/sources/new
    SrcHandler-->>AdminPanel: Empty source form with defaults

    Operator->>AdminPanel: Submit validated source
    AdminPanel->>SrcHandler: POST /admin/sources/new
    SrcHandler->>RepoS: validate + create source row
    RepoS->>DB: INSERT sources
    RepoS-->>SrcHandler: created
    SrcHandler-->>Operator: Redirect to card after immediate refresh queued

    Operator->>AdminPanel: Open Profiles → New
    AdminPanel->>ProfHandler: GET /admin/profiles/new
    ProfHandler-->>AdminPanel: Profile form with sources checklist

    Operator->>AdminPanel: Submit profile
    AdminPanel->>ProfHandler: POST /admin/profiles/new
    ProfHandler->>RepoP: upsert_with_sources(profile, composition)
    RepoP->>RepoP: INSERT profile + profile_sources
    RepoP->>DB: transaction commit
    ProfHandler-->>Operator: Redirect to profile detail
```

**Diagram sources**
- [crates/fumox-server/src/admin/handlers/sources.rs:230-340](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L230-L340)
- [crates/fumox-server/src/admin/handlers/profiles.rs:300-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L300-L420)
- [crates/fumox-core/src/repo/profiles.rs:140-178](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L140-L178)

**Section sources**
- [USERGUIDE.md:56-100](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L56-L100)
- [USERGUIDE.md:495-576](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L495-L576)

## Detailed Component Analysis

### Creating a Source
#### User Workflow
1. Open **Sources → New**.
2. Enter a name and a subscription URL.
3. Optionally configure:
   - Slug, source access token for `/src`.
   - Response encoding, pinned input format, protocol allowlist.
   - IP family preference.
   - Cache TTL, tags, extra headers, pipeline rules.
4. Save. The form validates every field before writing. If valid, the row is persisted and an immediate fetch is enqueued.

#### Validation and Safety Rules
- **Name**: validated through shared logic; excessive length produces a per-field error.
- **Slug**: optional, URL-safe identifier. Duplicate slugs are rejected.
- **Source access token**: optional; if typed, it must satisfy minimum-length and URL-safety caps because it guards a public endpoint. An unchanged placeholder keeps the stored hashed token; empty clears it.
- **URL**: required, bounded length, then SSRF-poled against deployment policy and the configured IP family. Editing without changing the URL and family skips live DNS/hosting checks; creating always vets. Userinfo passwords and credential-bearing query parameters are masked and restored correctly.
- **Encoding**: empty maps to `auto`; invalid values raise a localized error.
- **Input format**: empty means auto-detect; invalid names raise an error.
- **Protocols**: each selected scheme is validated; unknown protocols produce errors but known ones remain selected.
- **TTL**: whole seconds in range `60–86400`; defaults back to 3600 when invalid.
- **Tags**: comma-separated list validated as tags.
- **Headers**: one `Key: value` line per header; missing colon, empty key, duplicate keys, invalid syntax, or placing a display mask under another key all produce explicit errors.
- **IP family**: empty means “default”, otherwise `any`, `ipv4`, or `ipv6`; unknown strings fail validation.

#### Connection Validation and Testing
There is no separate dry-run endpoint exposed by the analyzed handlers. URL and header safety are checked on save; successful submission queues an immediate refresh rather than returning a dedicated test result. Errors during that refresh appear in the source’s polling status and its fetch log.

**Section sources**
- [crates/fumox-server/src/admin/handlers/sources.rs:180-340](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L180-L340)
- [crates/fumox-server/src/admin/handlers/sources.rs:575-814](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L575-L814)
- [crates/fumox-server/src/admin/handlers/sources.rs:710-790](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L710-L790)
- [crates/fumox-server/src/admin/handlers/sources.rs:820-1137](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L820-L1137)

### Editing a Source
Editing differs from creating in two important ways:
- Secrets in the stored URL and headers are masked; masks are restored only under their original key and pair. Changing a field lets the save re-SSRF-vet it.
- Changes that affect how payloads are fetched reset the fetch stamp so the next scheduled or manual fetch treats the source as stale.

Editable fields include slug, name, URL, enabled state, encoding, input format, protocols, TTL, tags, headers, pipeline, IP family, and source access token. Cosmetic edits such as name, slug, or tags do not reset the fetch stamp.

```mermaid
flowchart TD
    Start(["Source Edit Submitted"]) --> RestoreSecrets["Restore masked URL/password/query and header masks"]
    RestoreSecrets --> ValidateFields["Validate name, slug, token, URL, encoding, format, protocols,<br/>TTL, tags, headers, IP family"]
    ValidateFields --> Valid{"All valid?"}
    Valid -->|No| ReplayErrors["Replay form with localized per-field errors"]
    Valid -->|Yes| CompareStored["Compare submitted fetch-relevant columns with stored stamp"]
    CompareStored --> Stale{"Fetch settings changed?"}
    Stale -->|Yes| ResetStamp["Set last_fetched_at NULL for later stale detection"]
    Stale -->|No| KeepStamp["Keep previous timestamp"]
    ResetStamp --> Persist["UPDATE sources (token hashed)"]
    KeepStamp --> Persist
    Persist --> Done(["Saved"])
```

**Diagram sources**
- [crates/fumox-core/src/repo/sources.rs:210-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L210-L320)
- [crates/fumox-server/src/admin/handlers/sources.rs:620-814](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L620-L814)

**Section sources**
- [crates/fumox-core/src/repo/sources.rs:200-380](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L200-L380)
- [crates/fumox-server/src/admin/handlers/sources.rs:595-814](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L595-L814)

### Toggling and Refreshing a Source
#### Toggle Enable/Disable
- Use the **Enabled** badge on the source detail card.
- The toggle flips the database flag atomically, updates the timestamp, resets the fetch stamp, invalidates processed source outputs, and returns a swapped HTMX fragment with the new badge and form state.
- Enabling a disabled source makes it eligible for the background scheduler; disabling prevents future polls.

#### Refresh Now
- Press **Refresh now** on the source detail page to enqueue an immediate fetch.
- Immediate refreshes are deduplicated through the scheduler channel; if the queue is full or unavailable, the operator sees a translated toast instead of a confusing success.
- The page polls `_status.html` while running and shows elapsed time, wall-clock budget hint, success timestamp, or the latest stored error.

```mermaid
sequenceDiagram
    participant Operator as "Operator"
    participant Card as "Source Detail Card"
    participant Toggle as "/admin/sources/{id}/toggle"
    participant Delete as "/admin/sources/{id}"
    participant Repo as "Sources Repository"
    participant Cache as "Processor Cache"
    participant Scheduler as "Scheduler"

    Operator->>Card: Click Enabled toggle
    Card->>Toggle: HTMX PUT
    Toggle->>Repo: UPDATE enabled = NOT enabled
    Repo-->>Toggle: updated row
    Toggle->>Cache: invalidate_processed_for_source(id)
    Toggle-->>Card: Badge + toggle form fragment

    Operator->>Card: Click Refresh now
    Card->>Scheduler: try_send(id)
    alt Channel available
        Scheduler-->>Card: Accepted
    else Queue full or closed
        Scheduler-->>Card: Busy/unavailable toast
    end
```

**Diagram sources**
- [crates/fumox-server/src/admin/handlers/sources.rs:1650-1750](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L1650-L1750)
- [crates/fumox-server/src/admin/handlers/sources.rs:1824-1950](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L1824-L1950)

**Section sources**
- [crates/fumox-core/src/repo/sources.rs:320-380](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L320-L380)
- [crates/fumox-server/src/admin/handlers/sources.rs:1650-1950](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L1650-L1950)

### Removing a Source
Deleting a source removes the source row and disconnects linked proxies. A cleanup sweep then decides what to do with disconnected proxies depending on configuration (`drop_gate`, `removed_as_unknown`). It does not immediately purge everything unless configured to do so.

After deletion, proxies that were still fed by other sources keep their links and state; only the unlinked proxy feed is affected.

**Section sources**
- [USERGUIDE.md:740-795](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L740-L795)
- [crates/fumox-core/src/repo/sources.rs:560-580](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L560-L580)

### Status Inspection and Logs
#### Source Detail Page
The source detail card exposes:
- Displayable fields: id/slug path, masked URL, serving path `/src/{slug or id}`, masked headers, pipeline summary, selected protocols.
- Status fields: enabled flag, tag set, encoding, pinned input format, IP family, TTL, last-fetched timestamp, last-error message, error class, whether `/src` has a token.
- Aggregates showing linked proxy counts.
- The first page of the recent fetch log (page-sized, not browsable from the card itself; use the main Fetch Log screen for journal navigation).

#### Per-Source Fetch Log Fragment
- Shows recent fetch rows returned by the repository’s recent-log query.
- Is refreshed via HTMX after manual refresh or actions.
- If the source disappears while loading the log, the same “source not found” behavior is reused.

#### Public Endpoint Error Semantics for Last-Fetch Outcomes
For `/sub` and `/src`, the last-fetch error class determines response behavior:
- Network or upstream-server failures: serve last-good snapshot with `X-Fumox-Stale: true`.
- Parse errors on HTTP 200: serve last-good snapshot or empty valid config, with `X-Fumox-Warning: parse-error`.
- Permanent client-style upstream failures: pass upstream status code through; not cached.
- All proxies quarantined/removed: valid empty config with warning.
- Output-format incompatibility: output subset with skipped-count warnings.

**Section sources**
- [crates/fumox-server/src/admin/handlers/sources.rs:1400-1530](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L1400-L1530)
- [crates/fumox-server/src/admin/handlers/sources.rs:1530-1650](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L1530-L1650)
- [USERGUIDE.md:650-740](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L650-L740)

### Creating a Profile
#### User Workflow
1. Open **Profiles → New**.
2. Enter a name and optionally set:
   - Slug (part of `/sub/{slug}`).
   - Access token (guards `/sub`).
   - Output format.
   - Countries.
   - Enabled flag.
3. Select sources from the composition checklist and set merge order.
4. Optionally configure pipeline overrides through the tri-state editor.
5. Save. Validation is performed before the profile row and its source composition are committed together.

#### Target Formats
Available output formats:
- `uri_list`: plain text, one proxy URI per line.
- `base64`: same list Base64-encoded.
- `clash`: Clash/Mihomo YAML.
- `sing_box`: sing-box JSON.

Each format is localized and described by its machine name and a short content description in tooltips. If none apply, the service falls back appropriately when generating the generated response.

**Section sources**
- [USERGUIDE.md:500-540](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L500-L540)
- [crates/fumox-server/src/admin/handlers/profiles.rs:180-300](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L180-L300)
- [crates/fumox-core/src/models.rs:740-780](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L740-L780)

### Editing a Profile
Editing preserves sensitive token semantics:
- A placeholder indicates a stored hashed token; unchanged placeholder means “keep current token”.
- Empty token field clears it.
- Typed tokens go through minimum-length and URL-safe validation.
- Changing the slug breaks existing `/sub/{slug}` subscriber links; the handler logs and flashes a warning indicating old and new paths.

Pipeline overrides follow the same validator as creation. Country filters and source compositions are validated and written through repository helpers.

```mermaid
flowchart TD
    Begin(["Profile Form Submitted"]) --> ParseFields["Parse name, slug, token, output_format,<br/>countries, enabled, pipeline, composition"]
    ParseFields --> ValidateTokens["Validate token if present"]
    ValidateTokens --> ValidateCountries["Validate ISO country codes"]
    ValidateCountries --> ValidateComposition["Batch-lookup sources + reject missing ids"]
    ValidateComposition --> BuildProfile["Build Profile + saved_slug"]
    BuildProfile --> UpsertTx{"Create or Update"}
    UpsertTx --> Insert["INSERT profile + profile_sources"]
    UpsertTx --> Update["UPDATE profile + replace_sources"]
    Insert --> InvalidateCache["Invalidate profile rendering cache"]
    Update --> CheckSlug{"Slug changed?"}
    CheckSlug -->|Yes| FlashWarn["Flash slug-change warning"]
    CheckSlug -->|No| Redirect["Redirect to detail"]
    InvalidateCache --> Redirect
```

**Diagram sources**
- [crates/fumox-server/src/admin/handlers/profiles.rs:380-560](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L380-L560)
- [crates/fumox-core/src/repo/profiles.rs:140-240](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L140-L240)

**Section sources**
- [crates/fumox-server/src/admin/handlers/profiles.rs:380-950](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L380-L950)
- [crates/fumox-core/src/repo/profiles.rs:140-240](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L140-L240)

### Toggling a Profile
Profile enable/disable uses a targeted update that flips only the enabled column and records the update timestamp. It returns the new boolean and updated timestamp. The list view reflects the enabled state immediately.

**Section sources**
- [crates/fumox-core/src/repo/profiles.rs:230-270](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L230-L270)

### Removing a Profile
Deleting a profile removes its row and the associated composition entries. Its subscription endpoint stops working; underlying sources and proxies remain untouched.

**Section sources**
- [crates/fumox-core/src/repo/profiles.rs:220-240](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L220-L240)

### Generating Subscription URLs
- `/sub/{id or slug}` serves the assembled and encoded profile output.
- If the profile has an access token, append `?token=…` or send `Authorization: Bearer …` in your proxy client.
- If the profile has no slug, its opaque id appears in the link; a slug is preferable for human readability and stable links.
- Profile-level access tokens do not extend to `/src`; sources can guard `/src/{id or slug}` with their own access token.

Response behavior depends on source fetch outcomes and output compatibility, including stale snapshots, parse warnings, quarantine warnings, skipped incompatible entries, and upstream status passthrough.

**Section sources**
- [USERGUIDE.md:495-540](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L495-L540)
- [USERGUIDE.md:650-740](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L650-L740)

## Dependency Analysis
Source and profile repository layers depend on common domain models and the SQLite connection pool. Handlers depend on repositories, i18n, CSRF, pipeline-editor helpers, and caching.

```mermaid
graph LR
    HandlerSrc["Handlers/Sources"] --> RepoS["Repo/Sources"]
    HandlerProf["Handlers/Profiles"] --> RepoP["Repo/Profiles"]
    RepoS --> Models["Models: Source"]
    RepoP --> Models
    RepoP --> RepoS
    HandlerProf --> RepoP
    HandlerSrc --> Fetcher["Fetcher Policy + SSRF/Vetting"]
    Fetcher --> NetCfg["Network / DNS Timeout"]
    RepoS --> DbPool[("DbPool → SQLite")]
    RepoP --> DbPool
```

**Diagram sources**
- [crates/fumox-server/src/admin/handlers/sources.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L1-L120)
- [crates/fumox-server/src/admin/handlers/profiles.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L1-L120)
- [crates/fumox-core/src/repo/sources.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L40)
- [crates/fumox-core/src/repo/profiles.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L1-L40)

Coupling and cohesion characteristics:
- Repositories encapsulate schema-specific SQL and model mapping; domain models are database-agnostic.
- Handlers avoid reading secrets directly into templates; they mask credentials and pass presentation-only structs.
- Token storage avoids logging or serializing secrets; hashes are used.
- Composition writes are atomic to keep profile rows consistent with `profile_sources`.

Potential circular dependencies:
- `profiles::upsert_with_sources` calls both `create`/`update` and composition setters; no cycle is observed in these files.
- `sources.rs` and `profiles.rs` share a common base module and `models`; there is no direct mutual repository dependency except composition linkage.

External integration points:
- Admin security and rate limits are enforced before handlers operate.
- Network vetting uses DNS timeout derived from configuration.
- Subscription responses honor cache stale-while-revalidate semantics behind the public listener.

**Section sources**
- [crates/fumox-core/src/repo/sources.rs:200-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L200-L420)
- [crates/fumox-core/src/repo/profiles.rs:140-270](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L140-L270)
- [crates/fumox-core/src/config.rs:180-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L180-L220)

## Performance Considerations
- **TTL-based scheduling**: the scheduler does not poll on a fixed clock for a source; it waits at least the cache TTL since the last successful fetch. A failed attempt does not make the stored payload appear fresh.
- **Backoff on failure**: failed attempts record `last_attempt_at`; successful stores reset `last_fetched_at`, allowing the next scheduled run to fetch sooner. This prevents endlessly hammering broken sources.
- **Stale response caching**: the subscription response cache holds the last good result for transient failures, avoiding repeated regeneration until the scheduler refetches successfully.
- **Batched reads**: `/sub` reads multiple sources in one query and aggregates ready-proxy counts efficiently across many profiles.
- **HTMX swaps**: toggling and refresh status reduce page reload traffic and render fragments consistently with initial markup.

Operational recommendations:
- Keep TTL values reasonable relative to source churn; too low increases upstream load, too high delays recovery of dead feeds.
- Monitor the dashboard’s source error table, failure reasons, and the Fetch Journal for recurring network, HTTP client, storage, or parse issues.
- Avoid setting a very strict IP family unless you know the source resolves under exactly that stack; misconfiguration triggers a source error on every fetch.

**Section sources**
- [crates/fumox-core/src/repo/sources.rs:210-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L210-L320)
- [crates/fumox-core/src/repo/sources.rs:520-600](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L520-L600)
- [USERGUIDE.md:610-740](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L610-L740)

## Troubleshooting Guide
### Invalid or Restricted URL
- **Empty URL**: produces a required-field error.
- **Too long**: produces a maximum-length error.
- **Private address policy**: if `[admin].allow_private_urls` is false, local/private destinations are rejected with a localized URL-problem message.
- **DNS/TLS resolution or unsafe target**: handled through the fetcher’s policy; the same error path is surfaced as a URL validation error when saving.

**Section sources**
- [crates/fumox-server/src/admin/handlers/sources.rs:740-814](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L740-L814)

### SSL Issues
SSL handshake errors during actual fetching become fetch outcomes and are recorded on the source row. They surface:
- As a refresh-status error on the detail page.
- In the per-source fetch log snippet.
- Via the source’s `last_error` and `error_class`.

On public requests, this may manifest as a stale snapshot, parse error, or upstream-pass-through behavior depending on the exact failure class.

**Section sources**
- [crates/fumox-core/src/repo/sources.rs:520-600](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L520-L600)
- [USERGUIDE.md:650-740](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L650-L740)

### Malformed Payload
If an upstream returns HTTP 200 but content cannot be parsed:
- The source is marked with a parse error.
- Public `/sub` returns the last good snapshot when available, otherwise an empty valid config.
- Warning headers indicate parse failure.
- Operators should inspect the fetch log and either adjust input format pins or the parsing pipeline.

**Section sources**
- [USERGUIDE.md:650-710](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L650-L710)

### Header and Authentication Problems
- Missing colon in a header line: field error listing the offending line.
- Empty header key: field error.
- Duplicate header names: field error reporting the duplicated key.
- Mask placed under a wrong header name: field error asking the operator to type the value again.
- Invalid header map: shared validation reports a localized message.

**Section sources**
- [crates/fumox-server/src/admin/handlers/sources.rs:820-1060](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L820-L1060)

### Invalid Source or Profile Compositions
- Unknown protocol names in a source’s protocol allowlist produce errors.
- A selected source id not found in the database produces a composition error.
- A deleted source referenced by a profile fails the batch lookup.
- A malformed pipeline section produces a pipeline error, replayed alongside other per-field messages.

**Section sources**
- [crates/fumox-server/src/admin/handlers/sources.rs:950-1000](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L950-L1000)
- [crates/fumox-server/src/admin/handlers/profiles.rs:420-560](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L420-L560)

### Rate Limiting and Backoff
- Too many requests from one IP return `429 Too Many Requests` on subscription endpoints.
- Failed sources receive growing backoff; the scheduler picks them up again once the window expires.

**Section sources**
- [USERGUIDE.md:680-710](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L680-L710)

### Migration and Format Change Notes
When changing formats or input/parsing behavior after data exists:
- **Changing source input format**: treated as a fetch-relevant change; the fetch stamp is reset so the next ingest re-fetches and reparses according to the new pin.
- **Changing source encoding**: likewise changes the fetch stamp and will cause re-fetch and reingest.
- **Changing source pipeline**: resets the stamp; ingestion replays the new rules.
- **Changing profile output format**: changes `/sub/{id or slug}` output but does not retroactively rewrite already normalized proxies; it alters how they are encoded and filtered when generating the next subscription response.
- **Changing profile countries**: takes effect immediately on the next request.
- **Changing profile slug**: invalidates the previous subscriber link; the admin panel warns the operator of the breakage.
- **Legacy profile tokens**: earlier rows may still hold plain-text tokens; a repository helper rewrote legacy tokens into hashes. The verification layer continues to work with either form during transition, but the recommended operation is to ensure tokens have been migrated.

**Section sources**
- [crates/fumox-core/src/repo/sources.rs:210-320](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L210-L320)
- [crates/fumox-core/src/repo/profiles.rs:200-270](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/profiles.rs#L200-L270)
- [crates/fumox-server/src/admin/handlers/profiles.rs:880-950](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L880-L950)

### Where to Inspect Results
- **Dashboard**: source/proxy totals, recent fetch success rate, probe heartbeat, top failure reasons.
- **Sources → Fetch log**: complete journal of every fetch attempt, including bytes, proxies found, and error class.
- **Profiles → Detail**: preview of the first 50 output lines and computed deduplication stats.
- **Proxies**: global browser to inspect lifecycle status, geo, probe history, and per-proxy diagnostics.

**Section sources**
- [USERGUIDE.md:720-820](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L720-L820)

## Conclusion
Sources and profiles are complementary configuration objects. Sources describe where and how proxy lists arrive; profiles decide which of those sources compose a stable subscription and how it is rendered.

Best practices for day-to-day management:
- Pin input formats only when necessary; leave auto-detect when upstreams vary.
- Keep protocols restrictive enough to drop unwanted schemes, but broad enough to avoid silently rejecting known nodes.
- Prefer slugs for readable, predictable subscription URLs, but understand that changing one breaks subscriber links.
- Use a profile access token whenever the generated endpoint leaves your internal network.
- Rely on the source detail page, refresh status polling, and the fetch journal to diagnose connectivity, SSL, and parsing failures.
- Treat format changes as operational events: they reschedule fetches and may change public output semantics.