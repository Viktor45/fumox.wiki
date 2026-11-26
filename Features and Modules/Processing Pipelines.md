# Processing Pipelines

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs)
- [handlers/pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs)
- [pipeline_editor.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs)
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Pipeline Configuration Reference](#pipeline-configuration-reference)
7. [Dependency Analysis](#dependency-analysis)
8. [Performance Considerations](#performance-considerations)
9. [Troubleshooting Guide](#troubleshooting-guide)
10. [Conclusion](#conclusion)

## Introduction
Fumox’s processing pipeline transforms raw proxy entries from one or many subscription sources into clean, ordered lists for your clients. Instead of letting every source define its own output format, Fumox parses each entry into a normalized model and then applies an ordered sequence of stages: filtering, discarding, renaming, geo enrichment, health filtering, deduplication, sorting, and size limiting.

The pipeline is represented as JSON stored on both sources and profiles. The profile-level pipeline can override matching sections of the source-level pipeline; this means you can keep shared baseline filters at the source and tune output order, country selection, node names, and limits per profile.

At a high level:
- **Sources** provide subscriptions and optional input pipelines.
- **Profiles** group enabled sources, choose output formats, and optionally apply their own pipeline overrides.
- **The server** parses data through ingestion rules, runs the merged pipeline per source, merges results globally, deduplicates by fingerprint, sorts, applies the final count cap, and encodes the requested subscription format.

**Section sources**
- [README.md:1-60](https://github.com/viktor45/fumox/blob/main/README.md#L1-L60)
- [USERGUIDE.md:1-120](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1-L120)
- [models.rs:1-210](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L210)

## Project Structure
The processing pipeline lives across several crates and modules:

| Layer | Responsibility | Key file(s) |
|---|---|---|
| Domain model | Proxy scheme, health status, normalized entry fields used by parsers and the pipeline | `models.rs` |
| Pipeline engine | Validation, compilation, per-source execution, global finalize/dedup/sort/limit | `pipeline.rs` |
| Admin editor | Builder state, widget rendering, preview generation, row handling | `pipeline_editor.rs` |
| Admin handlers | HTTP endpoints that render widget fragments, previews, presets | `handlers/pipeline.rs` |
| Ingestion policy | Decide whether vanished proxies stay linked when drop rules exist | `ingest.rs` |
| User-facing documentation | Explains pipeline shape, sections, defaults, and admin UI behavior | `USERGUIDE.md`, `README.md` |

```mermaid
graph TB
  SRC["Source subscriptions"] --> INGEST["Ingestion<br/>parse → drop"]
  INGEST --> DB["SQLite database"]
  DB --> PROFILE["Profile + merged pipeline"]
  PROFILE --> PER_SOURCE["Per-source pipeline run"]
  PER_SOURCE --> FINALIZE["Global finalize<br/>dedup → sort → limit"]
  FINALIZE --> ENCODE["Subscription encoding"]
  ENCODE --> CLIENT["Client / proxy app"]
```

**Diagram sources**
- [README.md:20-60](https://github.com/viktor45/fumox/blob/main/README.md#L20-L60)
- [USERGUIDE.md:80-130](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L80-L130)
- [pipeline.rs:944-1008](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L944-L1008)
- [pipeline.rs:1289-1303](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1289-L1303)
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)

**Section sources**
- [pipeline.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L60)
- [pipeline_editor.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L1-L60)
- [handlers/pipeline.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L1-L35)

## Core Components

### Pipeline configuration model
The pipeline document is schema-versioned (`version: 1`) and uses strict deserialization with no unknown keys. Its top-level sections include:
- `filter`: protocol, ASN, trace, egress, and insecure-TLS gates.
- `drop`: regex or ASN discard rules.
- `rename`: regex rewriting over display name, host, port, or query parameters.
- `geo`: enable/disable display-name template rendering.
- `health`: excluded proxy statuses.
- `speed`: measured throughput gate.
- `sort`: output ordering.
- `limit`: final output count cap.

The default pipeline passes entries through, drops insecure-TLS nodes, enriches geo data, excludes `quarantine` and `removed` rows, deduplicates by fingerprint, and preserves source order.

### Entry model
Normalized entries carry the scheme (protocol), host, port, credentials, parameters, parsed identity fingerprint, display name, and health/speed facts. Schemes are case-insensitive aliases with a canonical lowercase wire spelling. Health statuses form a lifecycle hierarchy: `unknown`, `alive`, `ready`, `quarantine`, `removed`.

```mermaid
classDiagram
  class CompiledPipeline {
    +from_json(value)
    +apply_per_source(candidates, geo)
    +finalize(candidates)
    +drop_entries_with_geo(entries, asns, facts, source_id)
    +has_drop_rules() bool
    +sort_explicit() bool
  }

  class FilterConfig {
    +protocols
    +exclude_protocols
    +asns
    +exclude_asns
    +colo
    +exclude_colo
    +loc
    +exclude_loc
    +warp
    +egress_countries
    +egress_asns
    +forbid_insecure
  }

  class RenameRule {
    +match_pattern
    +replace
    +flags
    +target
  }

  class DropRule {
    +match_pattern
    +flags
    +target
    +asns
  }

  class SortConfig {
    +by
    +desc
  }

  class LimitConfig {
    +count
  }

  CompiledPipeline --> FilterConfig : "uses"
  CompiledPipeline --> RenameRule : "compiles"
  CompiledPipeline --> DropRule : "compiles"
  CompiledPipeline --> SortConfig : "uses"
  CompiledPipeline --> LimitConfig : "uses"
```

**Diagram sources**
- [pipeline.rs:988-1008](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L988-L1008)
- [pipeline.rs:1289-1357](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1289-L1357)
- [pipeline.rs:40-62](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L40-L62)
- [pipeline.rs:88-105](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L88-L105)
- [pipeline.rs:106-131](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L106-L131)
- [pipeline.rs:375-460](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L375-L460)

**Section sources**
- [pipeline.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L60)
- [pipeline.rs:682-732](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L682-L732)
- [pipeline.rs:750-875](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L750-L875)
- [models.rs:12-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L12-L40)
- [models.rs:201-340](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L201-L340)

## Architecture Overview
The processing flow has two closely related paths: ingestion and request serving.

```mermaid
sequenceDiagram
    participant Source as "Subscription source"
    participant Server as "fumox-server"
    participant Probe as "fumox-probe"
    participant Storage as "SQLite"

    Source->>Server: Fetch proxy list
    Server->>Storage: Persist parsed entries
    Note over Server,Storage: Per-source pipeline drop rules may retire entries early

    Server->>Probe: Health-check schedule
    Probe-->>Storage: Update status and measurements

    Client->>Server: GET /sub/{profile}
    Server->>Storage: Read profile sources and statuses
    Server->>Server: Apply per-source pipeline steps
    Server->>Server: Global dedup, sort, limit
    Server-->>Client: Encoded subscription
```

**Diagram sources**
- [USERGUIDE.md:80-130](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L80-L130)
- [pipeline.rs:982-1008](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L982-L1008)
- [pipeline.rs:1289-1303](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1289-L1303)
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)

## Detailed Component Analysis

### Pipeline stage order and rule evaluation
The pipeline comment defines one intended sequence: parse → filter → drop → rename → geo-enrich → health-filter → merge+dedup → sort → encode. However, the actual `apply_per_source` implementation adds a speed gate first and reapplies the insecure-TLS check after renaming.

Important details:
- **Speed gate runs first** to reject stale or slow measured proxies before expensive geo lookups.
- **Protocol and ASN trace gates** remove unneeded candidates early.
- **Insecure-TLS check runs twice**: once before rename so the stored value is checked, and again after rename because a rename could introduce an insecure parameter.
- **Drop rules run before rename** so decisions about storage do not depend on later rewrites.
- **Health filtering uses status**, typically excluding `quarantine` and `removed`.
- **Deduplication uses the normalized entry fingerprint**, which deliberately excludes the display name. This means renaming or adding a flag does not create duplicates.
- **Sorting happens after dedup**.
- **Limit applies after sorting**, keeping the top N items in the chosen order.

```mermaid
flowchart TD
    Start["Start with candidate proxies"] --> Speed["Speed gate<br/>measured-throughput gate"]
    Speed --> TraceFilters["Trace and egress filters<br/>colo / loc / warp / egress_geo"]
    TraceFilters --> Protocols["Protocol allowlist/excludelist"]
    Protocols --> AsnFilter["Stored AS-number allowlist/excludelist"]
    AsnFilter --> InsecureCheck1["Check insecure TLS flags"]
    InsecureCheck1 --> Drop["Discard drop rules"]
    Drop --> Rename["Apply rename rules in order"]
    Rename --> InsecureCheck2["Recheck insecure TLS flags"]
    InsecureCheck2 --> Geo["Geo enrichment"]
    Geo --> Health["Exclude unhealthy statuses"]
    Health --> Merge["Merge profile sources"]
    Merge --> Dedup["Deduplicate by fingerprint"]
    Dedup --> Sort["Sort by selected field"]
    Sort --> Limit["Cap output with limit.count"]
    Limit --> Encode["Encode subscription format"]
```

**Diagram sources**
- [pipeline.rs:982-1008](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L982-L1008)
- [pipeline.rs:1011-1090](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1011-L1090)
- [pipeline.rs:1289-1303](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1289-L1303)
- [pipeline.rs:1305-1357](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1305-L1357)

#### Where empty inputs are handled
Empty or null pipeline values resolve to the default pass-through pipeline rather than failing. An empty object `{}` has the same effect: it means “pass through and deduplicate by fingerprint.” Unknown top-level keys still fail validation.

For empty candidate inputs during per-source execution, steps such as speed filtering, protocol filtering, and renaming operate safely on an empty vector without panic. Empty rules like rename or drop also act as pass-throughs for their own section.

#### Dry-run preview versus live pipeline
There are two important concepts:
1. **Admin pipeline preview**: The builder compiles submitted JSON through the same `CompiledPipeline::from_json` validator used on save. It returns structured issues (invalid schema, bad regex, unknown enum) instead of silently failing.
2. **Source dry run**: The admin panel also exposes a source-level dry run that shows what was fetched and parsed, how many were kept, skipped, or errored. Dry-run output focuses on fetching/validation results for a single source, while pipeline preview focuses on rule compilation and the generated pipeline JSON.

**Section sources**
- [pipeline.rs:944-1008](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L944-L1008)
- [pipeline.rs:1289-1357](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1289-L1357)
- [handlers/pipeline.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L1-L35)
- [USERGUIDE.md:1112-1200](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1112-L1200)

### Profile-level and source-level pipeline composition
A pipeline is versioned JSON stored on both source and profile objects. The profile’s pipeline overrides matching top-level sections of the source’s pipeline. This gives two levels of control:
- **Shared source-level pipeline**: Baseline filtering, discard rules, or naming applied consistently for anyone using the source.
- **Profile-level overrides**: Country-based selection, output ordering, node names, and counts tailored to a particular client.

The following composition rules follow directly from the implementation:
- If a profile does not set a section, it inherits the source’s section.
- If a profile explicitly sets a section, it replaces the source’s corresponding section.
- If neither profile nor source provides a valid pipeline document, the system uses the built-in default pipeline.
- The pipeline schema itself uses strict deserialization, so malformed shapes produce localized `PipelineIssue`s rather than partial or silent failure.

```mermaid
flowchart LR
  A["Source pipeline"] --> C["Merged profile pipeline"]
  B["Profile pipeline"] --> C
  C --> Engine["CompiledPipeline"]
```

**Diagram sources**
- [pipeline.rs:1-15](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L15)
- [pipeline.rs:40-62](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L40-L62)
- [USERGUIDE.md:1114-1117](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1114-L1117)

**Section sources**
- [pipeline.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L60)
- [USERGUIDE.md:1114-1117](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1114-L1117)

### Pipeline editor in the admin panel
The admin panel does not treat pipeline JSON as freeform text all the time. Instead, it builds a typed form state and renders:
- Section switches.
- Protocol and status selectors where possible.
- Rule rows for rename and drop patterns.
- Preview HTML containing the generated pipeline JSON and its validation outcome.
- Row management endpoints for adding or deleting lines.

Key behaviors:
- The maximum number of rule rows per section is capped to avoid building thousands of rules on programmatic submissions.
- Known values come from the validator’s own enums (e.g., protocols, statuses, sort keys); unknown values remain as text and surface as validation errors during preview/save.
- Every visible option set supports tri-state logic where appropriate: skip, use explicit default, or set custom value.
- The raw mode switch lets administrators paste arbitrary pipeline JSON even if the widget cannot represent it.
- Presets re-render the whole widget with predefined builder state.

```mermaid
sequenceDiagram
    participant Admin as "Administrator"
    participant Browser as "Admin Panel"
    participant Handlers as "Pipeline Handler"
    participant Editor as "BuilderState"
    participant Pipeline as "CompiledPipeline"

    Admin->>Browser: Edit pipeline form
    Browser->>Handlers: POST #ped-rows
    Handlers->>Editor: Update add/remove rules
    Handlers-->>Browser: Re-render rule row fragment

    Admin->>Browser: Open preview
    Browser->>Handlers: POST #ped-preview
    Handlers->>Editor: Build state from form
    Editor->>Pipeline: Compile JSON via from_json
    Pipeline-->>Editor: Structured PipelineIssue[]
    Editors-->>Browser: Preview HTML with JSON + status
```

**Diagram sources**
- [handlers/pipeline.rs:20-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L20-L35)
- [handlers/pipeline.rs:40-116](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L40-L116)
- [handlers/pipeline.rs:120-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L120-L200)
- [pipeline_editor.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L1-L60)
- [pipeline.rs:730-750](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L730-L750)

**Section sources**
- [handlers/pipeline.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L1-L200)
- [pipeline_editor.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L1-L120)
- [USERGUIDE.md:1180-1200](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1180-L1200)

## Pipeline Configuration Reference

### Representative configurations

Because this document avoids pasting code, representative configurations are described below. Each describes a minimal but complete JSON object with `version: 1` plus only the relevant sections.

| Goal | Recommended sections | Expected behavior |
|---|---|---|
| Filter by country | `filter.loc` | Keep only proxies whose stored trace country matches the list. This is a confirmed-facts allowlist: a missing country is dropped. |
| Exclude domains | `drop` with regex targeting `name`, `host`, or `param:KEY` | Matching proxies are discarded entirely, never stored. Multiple rules are OR-ed. |
| Exclude broad categories | `filter.exclude_protocols` or `filter.exclude_asns` | Protocols or ASNs are filtered at serving time. Unlike `drop`, these rows remain stored but disappear from subscriptions. |
| Deduplicate schemes by identity | `version: 1`; no special dedup key needed | Deduplication is fingerprint-based, independent of display name or scheme variation. |
| Limit counts | `limit.count` | Keep only the first N items after dedup and sort. For a multi-source profile, the limit applies to the final merged list. |
| Rename nodes | `rename` with ordered rules | Rewrites occur in definition order over name, host, port, or a named parameter. |
| Reorder entries | `sort.by` | Choose `source`, `name`, `country`, `latency`, or `speed`; `sort.desc` reverses nondefault directions. |

Notes about common semantics:
- Country lists (`filter.loc`, `filter.colo`) use stored trace facts. Missing facts are rejected by allowlists but retained by exclude lists.
- Egress filters (`filter.egress_countries`, `filter.egress_asns`) are derived from the egress IP and also follow confirmed-facts semantics.
- ASN filtering and exclusion operate against stored resolved AS numbers; the pipeline may resolve a missing stored ASN when an ASN-related rule is present.
- `drop` prevents storage; `filter.exclude_asns` hides rows but keeps them in the database.
- `health.exclude_statuses` usually starts with `quarantine` and `removed`; changing it affects which statuses reach the subscription.

**Section sources**
- [pipeline.rs:88-105](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L88-L105)
- [pipeline.rs:159-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L159-L200)
- [pipeline.rs:300-375](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L300-L375)
- [pipeline.rs:375-460](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L375-L460)
- [pipeline.rs:875-944](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L875-L944)
- [USERGUIDE.md:1114-1190](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1114-L1190)

### Rule precedence and interaction examples

#### Filtering by country while allowing specific protocols
Put both `filter.protocols` and `filter.loc` in the same `filter` object. They run in different steps within that pipeline. Example intent: keep `vless` and `trojan` proxies located in a country list. If a row lacks a country trace, it fails the country allowlist regardless of the protocol match.

#### Excluding entire domains or providers
Use `drop` with a regex. If you want to drop a domain family from storage, target `host`. If feed names contain provider markers, target `name`. Add separate rules for different exclusion patterns.

#### Deduplicating by identity instead of by scheme name
Do not need a custom dedup setting. The v1 pipeline deduplicates by normalized fingerprint, which includes scheme, host, port, and security parameters but deliberately excludes the display name. Two entries from different sources that normalize to the same identity are merged; the first occurrence wins.

#### Renaming nodes before sorting by name
Place `rename` rules before relying on `sort.by: name`. Because rename runs before the global sort, renamed names participate in alphabetical or reverse-alphabetical ordering.

#### Limiting results by speed
Use `sort.by: speed` together with `limit.count`. With `desc: false`, fastest entries appear first; with `desc: true`, slowest appear first. Unmeasured rows always go last under either direction.

#### Sorting by source and reversing
Use `sort.by: source` to prefer original feed order. Use `sort.desc: true` to invert that order.

**Section sources**
- [pipeline.rs:982-1008](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L982-L1008)
- [pipeline.rs:1289-1357](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1289-L1357)

## Dependency Analysis

```mermaid
graph LR
  Models["Domain models<br/>Scheme, ProxyStatus"] --> Pipeline["CompiledPipeline"]
  GeoResolver["Geo resolver"] --> Pipeline
  Pipeline --> AdminEditor["Pipeline editor"]
  Handlers["Pipeline handlers"] --> AdminEditor
  AdminEditor --> Pipeline
  Profiles["Profile pipelines"] --> Pipeline
  Sources["Source pipelines"] --> Pipeline
```

**Diagram sources**
- [models.rs:12-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L12-L40)
- [pipeline.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L25)
- [pipeline_editor.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L1-L40)
- [handlers/pipeline.rs:1-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L1-L20)

Coupling highlights:
- `CompiledPipeline` depends on normalized `ProxyEntry` fields, `Scheme`, `ProxyStatus`, regex compilation, and geo resolution.
- The admin editor imports typed builder structures and reuses the same validation contract as the pipeline engine to keep forms and stored JSON consistent.
- Handlers are thin HTTP glue around `BuilderState`, `WidgetFragment`, and pipeline preview logic.

Cohesion notes:
- All pipeline serialization and validation live in `pipeline.rs`.
- All form-to-JSON construction and widget state live in `pipeline_editor.rs`.
- Admin HTTP routes stay small and focused on request/response routing.

**Section sources**
- [pipeline.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L60)
- [pipeline_editor.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L1-L40)
- [handlers/pipeline.rs:1-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L1-L20)

## Performance Considerations

### Large rule lists
The pipeline editor caps rule rows per section at 256 to avoid building large numbers of compiled rules or regexes. Administrators should split broad exclusions into logical groups rather than creating massive homogeneous lists.

### Expensive regular expressions
Rename and drop rules compile regular expressions at validation time. Bad patterns or extremely complex expressions cause validation failures or slow down rule application. Prefer targeted patterns over wide ones, especially against hostnames and long display names.

### ASN and geo lookups
ASN filtering or exclusion, egress-country filtering, and geo enrichment may require DNS resolution or database access. The implementation bounds lookup concurrency and applies a wall-clock timeout per geo pass so a slow resolver does not block the subscription path indefinitely. Hosts beyond a hard unique-host cap preserve existing facts instead of triggering additional lookups.

### Sorting and deduplication
Deduplication uses a hash set keyed by fingerprint, making duplicate detection efficient. Sorting operates over the already-deduplicated list. Large outputs still incur O(n log n) work when any non-source sort is selected.

### Limit usage
`limit.count` truncates the final list after dedup and sort, preventing very large subscription payloads when a small curated set is sufficient.

**Section sources**
- [pipeline.rs:39-62](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L39-L62)
- [pipeline.rs:204-252](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L204-L252)
- [pipeline.rs:1305-1357](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1305-L1357)
- [pipeline.rs:1360-1375](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1360-L1375)
- [pipeline_editor.rs:20-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L20-L35)

## Troubleshooting Guide

### Viewing pipeline preview rows
In the admin panel, open the pipeline editor for a source or profile. When rules change, the preview region shows:
- The generated pipeline JSON.
- Whether the JSON validated successfully against `CompiledPipeline::from_json`.
- Any structural, enum, regex, or numeric issues returned as structured problems.

If the preview becomes empty, the preview handler logs the failure and returns an empty region instead of a full page.

### Validating dry runs
Dry runs focus on fetching and parsing a source URL. Look at:
- Number of entries found.
- Parse warnings or errors.
- How many entries passed ingestion filtering.
- Whether the source fetch succeeded or failed under backoff.

For pipeline-specific validation, rely on the pipeline preview. Both surfaces report problems, but they answer different questions: dry run = “did I fetch and parse correctly?”; pipeline preview = “do my pipeline rules compile?”

### Identifying failed rules
Structured pipeline issues include a localization key and positional arguments suitable for human-readable diagnostics. Common categories include:
- Invalid pipeline structure.
- Wrong schema version.
- Bad regular expression.
- Unknown rule target.
- Unknown flags.
- Numeric range errors for thresholds or limits.
- Unknown enum values for sorting or statuses.

When debugging rename rows:
- Confirm whether `target` is omitted/name, `host`, `port`, or `param:KEY`.
- Check pattern flags such as case-insensitivity.
- Remember that `param:` keys are matched against the first matching parameter key, case-insensitively.
- Verify that rewritten hosts, ports, or parameters are guarded on serving and logged as skips rather than corrupting entries.

### Diagnosing missing countries or empty results
Country and egress filters are confirmatory: a missing fact is rejected by allowlists. If applying `filter.loc` produces zero results, consider:
- Whether the trace data includes the expected country.
- Whether the host is resolving to the correct geography.
- Whether a previous drop or speed gate removed the node.
- Whether health filtering excludes every remaining row.

### Handling empty or null inputs
- Null or empty pipeline JSON → default pass-through pipeline.
- Empty `rename`/`drop` lists → skip those steps.
- Empty candidates → steps iterate safely without panic.
- Empty profile/country lists → no geographic selection unless configured otherwise.

**Section sources**
- [handlers/pipeline.rs:20-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L20-L35)
- [pipeline.rs:730-750](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L730-L750)
- [pipeline.rs:204-252](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L204-L252)
- [pipeline.rs:944-1008](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L944-L1008)
- [USERGUIDE.md:1180-1200](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1180-L1200)

## Conclusion
Fumox’s pipeline separates data ownership from presentation. Sources determine what feeds enter the system; profiles determine how those feeds are composed, filtered, and presented. Because the pipeline is versioned, strictly validated, and edited through both a typed admin builder and raw JSON fallback, administrators can compose safe defaults and per-profile overrides without losing control over unusual configurations.

For most users, the practical mental model is:
1. Keep shared filtering and discard rules close to the source when they describe what that feed contains.
2. Put client-specific choices, including countries, node names, ordering, and final counts, at the profile.
3. Validate through the pipeline preview and source dry run before publishing.
4. Watch geo, performance-sensitive filters, and large result sets carefully to avoid excessive lookups, heavy regexes, or unexpectedly empty outputs.