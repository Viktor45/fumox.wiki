# Processing Pipelines

<cite>
**Referenced Files in This Document**
- [pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs)
- [pipeline_editor.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs)
- [handlers/pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs)
- [_preview.html](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/pipeline/_preview.html)
- [_widget.html](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/pipeline/_widget.html)
- [ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs)
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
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
Fumox processing pipelines transform proxies ingested from sources into the subscription feeds exported for clients. A pipeline is a configurable, ordered sequence of filtering, transformation, enrichment, deduplication, sorting, and output-size steps. Pipelines are stored as strict JSON configuration and are applied both during source ingestion (for discard rules and ingest-time filtering) and during profile-based export (for the full serving pipeline). The admin panel provides a builder interface that compiles typed form state back into the same JSON schema validated by the runtime.

A typical production pipeline might:
- Drop insecure or unwanted nodes early to reduce downstream work.
- Enrich proxy names with country, ASN, datacenter, and trace information.
- Filter out unproven or unstable statuses such as quarantine and removed.
- Deduplicate across multiple sources by normalized identity.
- Sort by protocol, country, latency, throughput, or feed order.
- Limit the final list per source and globally before encoding into a client format.

**Section sources**
- [pipeline.rs:1-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L70)

## Project Structure
The pipeline system lives at the intersection of Rust runtime logic and server-side UI generation:

| Layer | Responsibility | Key File |
|---|---|---|
| Pipeline model and execution | Types, validation, compilation, step dispatch, sorting, and caching | `crates/fumox-server/src/pipeline.rs` |
| Admin builder state | Server-side mirror of widget fields, preset state machines, and JSON emission | `crates/fumox-server/src/admin/pipeline_editor.rs` |
| Admin HTTP endpoints | Preview, row operations, preset, and mode switching | `crates/fumox-server/src/admin/handlers/pipeline.rs` |
| Admin templates | Widget, tabs, presets, live preview rendering | `crates/fumox-server/templates/pipeline/_widget.html`, `crates/fumox-server/templates/pipeline/_preview.html` |
| Ingest lifecycle policy | Determines whether discarded proxies linger after a feed refresh | `crates/fumox-core/src/ingest.rs` |
| Proxy domain model | Protocol schemes, lifecycle statuses, parameter handling | `crates/fumox-core/src/models.rs` |
| Reconciliation | Batches new entries, links sources, applies policy, and coordinates drop rule behavior | `crates/fumox-core/src/repo/proxies.rs` |

```mermaid
flowchart TD
    Source["Source Feed"] --> Parser["Format Parsers<br/>Clash, Sing-box, URIs, VMess, etc."]
    Parser --> Ingestion["Ingestion<br/>Upsert + GeoStamp"]
    Ingestion --> Policy["IngestPolicy<br/>linger vs strict"]
    Policy --> Persist["Proxy Store<br/>fingerprint, status, geo, speed"]
    Persist --> Serving["Pipeline Apply<br/>Per-source steps"]
    Serving --> Merge["Profile Merge<br/>source + profile config"]
    Merge --> Finalize["Dedup + Sort + Limit"]
    Finalize --> Subscription["Subscription Encoding<br/>protocol formats"]
```

**Diagram sources**
- [pipeline.rs:987-1350](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L987-L1350)
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)
- [proxies.rs:1-300](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L300)
- [models.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L120)

**Section sources**
- [pipeline.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L120)
- [pipeline_editor.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L1-L80)
- [handlers/pipeline.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L1-L40)

## Core Components
The pipeline is represented by two related configurations:

1. **Raw pipeline configuration**: The persisted JSON schema (`PipelineConfig`) with sections for filter, rename, drop, geo, health, speed, dedup, sort, and limit. Unknown keys fail validation. Version 1 is enforced, but the schema retains backward-compatibility markers so old exports can still be imported.
2. **Compiled pipeline**: The in-memory, validated representation holding precompiled regular expressions, sorted enum types, and the exact filters and ordering rules to apply at request time.

Key top-level concepts:

- **Filter rules**: Allowlist/exclude lists for protocols, ASNs, Cloudflare trace code/distance/country/WARP state, egress country and ASN, plus a safety switch rejecting insecure TLS parameter values.
- **Rename rules**: Regex transformations over proxy name, host, port, or a named query parameter.
- **Drop rules**: Binary exclusion rules that remove an entry entirely rather than hiding it; includes regex selectors and an ASN-list selector designed to prevent storage rather than just filtering output.
- **Geo enrichment**: Optional template-driven rewrite of the display name using stored and on-demand location facts.
- **Health filtering**: Excludes statuses such as quarantine and removed by default.
- **Speed gate**: Requires measured throughput and a bounded measurement age when configured.
- **Deduplication**: Unconditional fingerprint-based uniqueness after all per-source merging.
- **Sorting and limiting**: Stable, plannable ordering followed by an optional cap.

```mermaid
classDiagram
    class PipelineConfig {
        +u8 version
        +Option~FilterConfig~ filter
        +Option~Vec~RenameRule~~ rename
        +Option~Vec~DropRule~~ drop
        +Option~GeoStepConfig~ geo
        +Option~HealthConfig~ health
        +Option~SpeedStepConfig~ speed
        +Option~DedupConfig~ dedup
        +Option~SortConfig~ sort
        +Option~LimitConfig~ limit
    }

    class CompiledPipeline {
        -filter_protocols
        -exclude_protocols
        -filter_asns
        -exclude_asns
        -filter_colo
        -exclude_colo
        -filter_loc
        -exclude_loc
        -filter_warp
        -filter_egress_countries
        -filter_egress_asns
        -forbid_insecure
        -rename
        -drop
        -geo_enabled
        -geo_template
        -exclude_statuses
        -speed_min_mbps
        -speed_max_age_secs
        -sort_by
        -sort_desc
        -limit_count
        +from_json(value) Result<Self, Vec<PipelineIssue>>
        +from_json_cached(value) Result<Arc<Self>, Vec<PipelineIssue>>
        +apply(candidates, geo) Vec<Candidate>
        +finalize(candidates) void
        +has_drop_rules() bool
    }

    class FilterConfig {
        +Vec~String~ protocols
        +Vec~String~ exclude_protocols
        +Vec~String~ asns
        +Vec~String~ exclude_asns
        +Vec~String~ colo
        +Vec~String~ exclude_colo
        +Vec~String~ loc
        +Vec~String~ exclude_loc
        +Vec~String~ warp
        +Vec~String~ egress_countries
        +Vec~String~ egress_asns
        +bool forbid_insecure
    }

    class RenameRule {
        +String match_pattern
        +String replace
        +String flags
        +Option~String~ target
    }

    class DropRule {
        +String match_pattern
        +String flags
        +Option~String~ target
        +Option~Vec~String~~ asns
    }

    class SortBy {
        <<enum>>
        Source
        Name
        Country
        Latency
        Speed
    }

    class BuilderState {
        +bool filter_set
        +bool filter_defaults
        +Vec~String~ protocols
        +Vec~String~ exclude_protocols
        +String asns
        +String exclude_asns
        +String colo
        +String exclude_colo
        +String loc
        +String exclude_loc
        +Vec~String~ warp
        +String egress_countries
        +String egress_asns
        +bool forbid_insecure
        +Vec~RenameRow~ rename
        +Vec~DropRow~ drop
        +bool geo_enabled
        +String geo_template
        +Vec~String~ exclude_statuses
        +String speed_min_mbps
        +String speed_max_age_secs
        +String sort_by
        +bool sort_desc
        +String limit_count
        +emit() Option<Emitted>
        +from_form(form) Self
    }

    PipelineConfig <.. BuilderState : "generated by"
    CompiledPipeline <-- PipelineConfig : "validated from"
    RenameRule --> CompiledPipeline : "compiled into"
    DropRule --> CompiledPipeline : "compiled into"
    FilterConfig --> CompiledPipeline : "compiled into"
```

**Diagram sources**
- [pipeline.rs:41-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L41-L200)
- [pipeline.rs:350-550](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L350-L550)
- [pipeline_editor.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L1-L150)
- [models.rs:12-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L12-L60)

**Section sources**
- [pipeline.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L200)
- [pipeline_editor.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L1-L200)
- [models.rs:12-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L12-L60)

## Architecture Overview
Pipelines have three integration points:

1. **Source-specific ingestion**: A source may carry its own pipeline. Before persistence, the ingestion path uses compiled drop rules to prevent selected rows from being stored. When drop rules are present, the ingest policy becomes stricter: proxies removed by later rules may not be treated as harmless upstream churn.
2. **Profile-specific output generation**: Profile-level pipeline configuration overrides matching sections of the source pipeline. Merged configurations determine how candidates loaded from the database become the subscription response.
3. **Serving-layer pipeline execution**: Each `/src` request applies the merged pipeline over cached candidates, then deduplicates across sources, sorts, limits, and finally produces subscriptions through the serving encoder.

```mermaid
sequenceDiagram
    participant Client as "Admin User"
    participant Widget as "Pipeline Editor Widget"
    participant Builder as "BuilderState"
    participant Validator as "CompiledPipeline.from_json"
    participant Runtime as "CompiledPipeline"
    participant DB as "Proxy Store"

    Client->>Widget: Edit filter / rename / drop / geo / health / sort
    Widget->>Builder: parse urlencoded field set
    Builder->>Builder: emit() typed PipelineConfig
    Builder-->>Client: Generated JSON + issues
    Client->>Validator: Validate submitted document
    Validator-->>Client: Valid or localized PipelineIssue errors

    Note over Runtime,DB: Serving path
    Runtime->>DB: Load candidates per source
    Runtime->>Runtime: speed → trace/protocol/ASN filter
    Runtime->>Runtime: forbid insecure (before and after rename)
    Runtime->>Runtime: drop → rename → geo-enrich → health filter
    Runtime->>Runtime: finalize = dedup + sort + limit
    Runtime-->>Client: Candidates ready for subscription encoding
```

**Diagram sources**
- [handlers/pipeline.rs:1-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L1-L140)
- [pipeline_editor.rs:200-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L200-L420)
- [pipeline.rs:601-986](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L601-L986)
- [pipeline.rs:987-1350](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L987-L1350)

## Detailed Component Analysis

### Pipeline Execution Order
The documented step order is:

1. Parse (handled by source input parsers before pipeline execution).
2. Filter: protocol, ASN, trace, egress-country, egress-ASN, and insecure-TLS gates.
3. Drop: discard matches that should never be stored.
4. Rename: regex-based rewrite of name, host, port, or parameter.
5. Geo-enrich: optional name template rewrite and country tag.
6. Health-filter: exclude unhealthy or retired statuses.
7. Merge and deduplicate: fingerprint-based dedup across sources.
8. Sort: configurable key and direction.
9. Encode: handled by the subscription output layer, not inside the pipeline itself.

The per-source execution function orders them explicitly:

1. Speed gate.
2. Trace filters.
3. Protocol filters.
4. ASN filter.
5. Forbid insecure (before rename).
6. Drop.
7. Rename.
8. Forbid insecure again (after rename).
9. Geo enrichment.
10. Health filter.

After all sources run per-source steps, `finalize` performs deduplication, sorting, and optional limit truncation.

```mermaid
flowchart TD
    Start(["Pipeline Entry"]) --> Speed["Speed Gate<br/>measured & recent"]
    Speed --> Filters["Protocol / ASN / Trace / Egress Gate"]
    Filters --> InsecureBefore["Reject Insecure TLS Parameters"]
    InsecureBefore --> Drop["Discard Rules"]
    Drop --> Rename["Regex Rename"]
    Rename --> InsecureAfter["Reject Insecure TLS Parameters Again"]
    InsecureAfter --> Geo["Geo Template Rewrite"]
    Geo --> Health["Exclude Quarantine / Removed"]
    Health --> MergeAll["Merge Across Sources"]
    MergeAll --> Dedup["Fingerprint Dedup"]
    Dedup --> Sort["Configure Sort Key"]
    Sort --> Limit{"Limit Applied?"}
    Limit -->|Yes| Truncate["Truncate to N Entries"]
    Limit -->|No| Output["Ready for Subscription Encoding"]
    Truncate --> Output
```

**Diagram sources**
- [pipeline.rs:1-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L70)
- [pipeline.rs:987-1010](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L987-L1010)
- [pipeline.rs:1288-1350](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1288-L1350)

**Section sources**
- [pipeline.rs:1-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L70)
- [pipeline.rs:987-1350](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L987-L1350)

### Rule Categories

#### Deduplication
Deduplication is unconditional and based on each proxy’s fingerprint. It runs after per-source candidate lists have been merged and before global sorting. The first occurrence wins, so earlier-sourced entries keep their contributed display name where metadata differs.

- Purpose: Avoid duplicate subscription lines when multiple sources advertise the same underlying proxy.
- Cost: Linear scan with a `HashSet` keyed by fingerprint.
- Edge case: No configurable strategy exists in the v1 schema; backward-compatible `dedup` sections are accepted but ignored because v1 deduplication has no options.

```mermaid
flowchart TD
    Merge["Merged Candidates"] --> Seen["HashSet<fingerprint>"]
    Seen --> Keep{"Seen Before?"}
    Keep -->|Yes| Remove["Remove Duplicate"]
    Keep -->|No| Record["Record Fingerprint"]
    Record --> Next["Next Candidate"]
    Remove --> Next
    Next --> Output["Sorted Unique List"]
```

**Diagram sources**
- [pipeline.rs:1288-1310](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1288-L1310)
- [models.rs:12-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L12-L60)

**Section sources**
- [pipeline.rs:488-507](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L488-L507)
- [pipeline.rs:1288-1310](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1288-L1310)

#### Geo-Based Routing
Geo functionality appears in two layers:

- **Static geo stamps**: Stored during ingestion (`country`, `city`, ASN), used by some filters.
- **Trace and egress facts**: Probe-provided Cloudflare trace fields and egress IP-based geo data.

Filter-level geo controls include:
- Trace allowlist/exclude for Cloudflare datacenter code, trace country, WARP state.
- Egress-country and egress-ASN allowlists.
- ASN allowlist/exclude list.

These are *confirmed-facts-only* allowlists: a missing fact means failure for an allowlist. Exclude lists retain unresolved entries.

```mermaid
flowchart TD
    Input["Candidate Row"] --> CheckTrace{"Trace/Country/Egress Required?"}
    CheckTrace -->|No| Pass1["Pass Through"]
    CheckTrace -->|Yes| LookUp["Use Stored/Resolved Facts"]
    LookUp --> Allowed{"Value In Allowlist?"}
    Allowed -->|Yes| Pass2["Keep"]
    Allowed -->|No| Drop1["Drop From Output"]
```

**Diagram sources**
- [pipeline.rs:1047-1118](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1047-L1118)
- [proxies.rs:35-105](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L35-L105)
- [proxies.rs:105-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L105-L200)

**Section sources**
- [pipeline.rs:1047-1118](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1047-L1118)
- [pipeline.rs:1118-1169](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1118-L1169)
- [proxies.rs:35-105](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L35-L105)

#### Protocol Filtering
Protocol filtering supports both include and exclude sets. When both are present, the effective behavior is their intersection. Protocols come from the central `Scheme` enumeration, which is also the authoritative serialization format for wire names.

Supported schemes include `vless`, `vmess`, `trojan`, `ss`, `hysteria2`, `tuic`, `mieru`, `socks5`, `naive`, `snell`, and `anytls`. Some schemes, such as `tuic` and `mieru`, remain permanently unprobeable under current semantics.

**Section sources**
- [pipeline.rs:1024-1046](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1024-L1046)
- [models.rs:12-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L12-L60)
- [models.rs:80-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L80-L120)

#### Label Assignment
Label assignment happens through the geo step when enabled. The configured template rewrites the proxy’s display name using available facts: country, egress country, city, ASN, egress ASN, location, speed, and datacenter details. Built-in defaults describe the standard output shape, and administrators can override it.

The editor also exposes rename rules for more targeted label changes, supporting regex over name, host, port, or parameter. Renamed values are guarded: invalid literal hosts or ports are rejected at compile time; capture-group replacements can still cause runtime validation, which is warned against.

```mermaid
flowchart TD
    Entry["Original Name"] --> GeoEnabled{"Geo Step Enabled?"}
    GeoEnabled -->|No| KeepName["Keep Stored Name"]
    GeoEnabled -->|Yes| Template["Render Geo Template"]
    Template --> Name["Rewritten Display Name"]
    Name --> SortName["Used by name/country sort and output"]

    SubGraph["Alternative Renaming"]
    Entry --> RenameMatch["Regex Match"]
    RenameMatch --> Target{"Target Field"}
    Target --> NameField["Name"]
    Target --> HostField["Host"]
    Target --> PortField["Port"]
    Target --> ParamField["Parameter Key"]
```

**Diagram sources**
- [pipeline.rs:147-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L147-L200)
- [pipeline.rs:1169-1197](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1169-L1197)
- [pipeline.rs:1216-1287](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1216-L1287)
- [pipeline_editor.rs:80-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L80-L150)

**Section sources**
- [pipeline.rs:147-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L147-L200)
- [pipeline.rs:529-570](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L529-L570)
- [pipeline.rs:1169-1197](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1169-L1197)
- [pipeline.rs:1216-1287](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1216-L1287)
- [pipeline_editor.rs:80-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L80-L150)

#### Sorting and Output Limits
Sorting accepts five strategies:

- `source`: original source position, with optional reversal.
- `name`: case-insensitive alphabetical ordering.
- `country`: geographic ordering with unknown countries last.
- `latency`: ascending by default for fastest-first behavior; descending reverses direction while keeping unmeasured rows last.
- `speed`: throughput-based, always fastest-first unless reversed; unmeasured rows last.

An output limit truncates the final list after deduplication and sorting, ensuring the retained subset preserves the chosen ranking.

**Section sources**
- [pipeline.rs:529-570](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L529-L570)
- [pipeline.rs:1288-1350](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1288-L1350)

#### Health Filtering
By default, quarantine and removed proxies are excluded from subscription output. Administrators may customize this set; unknown status strings are reported as field errors. The health check is reapplied defensively in the serving pipeline even if upstream systems already manage probe states.

**Section sources**
- [pipeline.rs:430-480](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L430-L480)
- [pipeline.rs:1284-1287](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1284-L1287)

### Source-Specific Processing
Each source may define its own pipeline. During reconciliation, entries are upserted by fingerprint and link metadata refreshed, while lifecycle state remains owned by the probing subsystem. If a source defines drop rules, those rules affect what is persisted.

When drop rules exist, the ingestion policy becomes stricter: a source-refresh event does not keep lingering links behind when upstream removes them. Without drop rules, the alive-linger policy protects probe-owned statuses from ending prematurely due to feed churn alone.

```mermaid
flowchart TD
    NewFeed["New Fetch"] --> HasDrop{"Source Has Drop Rules?"}
    HasDrop -->|No| Linger["Alive-Linger Policy"]
    HasDrop -->|Yes| Strict["Strict Policy<br/>rules reach existing rows"]
    Linger --> Upsert["Upsert Matching Rows"]
    Strict --> Upsert
    Upsert --> Link["Update Proxy-Source Links"]
    Link --> PolicyCheck{"Policy Protects Status?"}
    PolicyCheck -->|Yes| Keep["Keep Status"]
    PolicyCheck -->|No| MaybeRetire["Retire When Safe"]
```

**Diagram sources**
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)
- [proxies.rs:1-300](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L300)

**Section sources**
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)
- [proxies.rs:1-300](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L300)
- [pipeline.rs:1197-1216](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1197-L1216)

### Profile-Specific Output Generation
Profiles overlay another pipeline configuration onto sources. Sections marked as *set* replace corresponding source sections; sections marked as *defaults* reset a source section to built-in defaults; unset sections inherit source behavior. The editor makes this tri-state explicit in forms and emits only non-default fields, keeping persisted documents compact.

This matters because the profile determines the final user-facing output, such as region-aware naming, extra sorting, or stricter health/status exposure, without rewriting the source-level ingestion rules.

**Section sources**
- [pipeline_editor.rs:120-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L120-L180)
- [pipeline_editor.rs:315-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L315-L420)

### Admin Panel Visual Pipeline Editor
The visual editor provides:

- **Mode switching** between builder mode and raw JSON editing.
- **Presets**:
  - Workers: excludes unproven and problematic statuses.
  - Country: enables geo-based naming with country-first labels.
  - Clean: disables geo renaming and strips surrounding whitespace.
  - Blank: minimal starting state.
- **Tabs** grouped in pipeline order:
  - Input: protocol, ASN, trace, egress filters, and insecure TLS setting.
  - Rules: regex rename rules and drop rules.
  - Output: health exclusion, geo template, sorting, and result limit.
- **Live preview**: posts form state to `pipeline_preview`, renders the generated JSON and the same validation result the save path will see.
- **Dry-run validation**: the preview endpoint returns either valid JSON or a document accompanied by localized `PipelineIssue` entries.

```mermaid
sequenceDiagram
    participant Operator as "Operator"
    participant HTMX as "Browser Form"
    participant PreviewHandler as "pipeline_preview"
    participant Editor as "BuilderState.preview_body"
    participant Schema as "CompiledPipeline.from_json"

    Operator->>HTMX: Change filter/rule/output field
    HTMX->>PreviewHandler: POST form data
    PreviewHandler->>Editor: Build BuilderState from form
    Editor->>Schema: Compile JSON via validator
    Schema-->>Editor: Valid or issues
    Editor-->>HTMX: Rendered preview fragment
    HTMX-->>Operator: JSON + pass or error list
```

**Diagram sources**
- [handlers/pipeline.rs:23-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L23-L80)
- [pipeline_editor.rs:315-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L315-L420)
- [_preview.html:1-23](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/pipeline/_preview.html#L1-L23)
- [_widget.html:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/pipeline/_widget.html#L1-L120)

**Section sources**
- [handlers/pipeline.rs:1-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L1-L140)
- [pipeline_editor.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L1-L80)
- [pipeline_editor.rs:180-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L180-L420)
- [_preview.html:1-23](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/pipeline/_preview.html#L1-L23)
- [_widget.html:1-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/pipeline/_widget.html#L1-L160)

### Practical Pipeline Examples
Below are concrete recipes expressed as intended configuration outcomes rather than raw code snippets:

1. **Remove low-quality nodes**
   - Enable the speed step with a minimum throughput threshold and a maximum measurement age.
   - Enable geo enrichment so names reflect real location context.
   - Keep default health exclusions for quarantine and removed proxies.

2. **Group proxies by country or protocol**
   - Configure the geo template to place country first, e.g. `"{country} · {name}"`, producing one visible group per country.
   - Optionally configure sort by country to ensure stable grouping.
   - For protocol-only separation, configure `sort_by: name` or rely on name renames, or use protocol filters to produce separate profiles.

3. **Sort by latency**
   - Set sort key to `latency`.
   - Leave descending disabled to obtain fastest-first ordering, with unmeasured entries last.

4. **Produce region-aware subscription feeds**
   - Enable geo renaming so clients receive readable country and location context.
   - Use profile-specific sort by country or name.
   - Use trace or egress-country filters to restrict which regions appear in the output.
   - Apply a limit per profile to bound export size.

5. **Remove unwanted ASNs before storage**
   - Use a `drop` rule with `target: "asn"` instead of `filter.exclude_asns`, which only hides rows.
   - Supply bare or `AS`-prefixed AS numbers in the drop rule list.

**Section sources**
- [pipeline.rs:529-570](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L529-L570)
- [pipeline.rs:722-820](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L722-L820)
- [pipeline_editor.rs:180-275](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L180-L275)

## Dependency Analysis
The pipeline module depends on several core services:

- **Geo resolver**: Used for ASN completion and geolocation lookups during the serving pass.
- **Proxy models**: Provides recognized scheme values, lifecycle status strings, and parameters including secure/insecure indicators.
- **Ingest policy**: Drives retention decisions tied to source-level drop rules.
- **Repository layer**: Coordinates batching, linking, geo stamps, and reconciliation around persistent proxy state.

```mermaid
graph LR
    PipelineModule["Server Pipeline Module"] --> GeoResolver["Geo Resolver"]
    PipelineModule --> Models["Proxy & Scheme Models"]
    PipelineModule --> Repository["Proxy Repository"]
    Repository --> IngestPolicy["Ingest Lifecycle Policy"]
    PipelineModule --> Formats["Format Encoders"]
```

**Diagram sources**
- [pipeline.rs:100-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L100-L140)
- [pipeline.rs:1047-1118](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1047-L1118)
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)
- [models.rs:12-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L12-L60)

**Section sources**
- [pipeline.rs:601-720](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L601-L720)
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)
- [proxies.rs:1-300](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L1-L300)

## Performance Considerations

### Rule Complexity
- **Filter steps** are mostly fast array-set checks over vectors or hash-like structures.
- **Rename and drop rules** compile regexes once at validation time; runtime cost grows with the number of rules per batch.
- The builder caps dynamic rule rows at 256 to prevent form submissions from building very large rule sets.
- Literal host/port replacement in rename rules is validated at compile time to avoid silently producing broken URI components at scale.

### Caching Behavior
- `CompiledPipeline::from_json_cached` caches compiled pipeline objects by a 64-bit hash of the document.
- Collisions would reuse another configuration, so cache invalidation deliberately clears the entire table after reaching 1,024 entries.
- Validation failures are not cached, so bad configurations keep failing fast rather than being served as stale results.
- Profiles and sources can generate distinct compiled pipelines for different `(source, profile)` combinations.

### Memory Usage Under High Throughput
- Per-source application works on a vector of candidates and uses bounded parallelism for geo lookups.
- Geolocation resolution uses buffered concurrency controlled by a shared constant and a timeout budget; timeouts skip enrichment rather than waiting indefinitely.
- Deduplication uses a hash set keyed by fingerprint.
- Sorting uses stable comparisons and cached string keys for name sorting.
- Reconciliation batches writes to SQLite in chunks to avoid long write locks under large feeds.
- ASN lookup completion is lazy: geo lookups are triggered only when ASN-related filters or drop rules require it.

**Section sources**
- [pipeline_editor.rs:15-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/pipeline_editor.rs#L15-L25)
- [pipeline.rs:722-820](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L722-L820)
- [pipeline.rs:820-947](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L820-L947)
- [pipeline.rs:1216-1287](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1216-L1287)
- [proxies.rs:250-300](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L250-L300)

## Troubleshooting Guide

### Common Pipeline Errors
| Symptom | Likely Cause | Resolution |
|---|---|---|
| Saved configuration reports version mismatch | Config version is not `1` | Update version to `1`. |
| Preview shows invalid JSON | Unknown field or malformed schema element | Fix the JSON using the same schema shown in the validator. |
| Invalid host or port in rename rule | Literal replacement breaks URI structure | Adjust the replacement string or use capture groups only when the transformed value is valid. |
| Unknown status in health filter | Misspelled proxy status | Use exactly the canonical status string accepted by the backend. |
| Unknown ASN in drop rule | Missing or malformed AS number | Use bare digits or `AS...` spelling. |
| Empty geo template placeholder warning | Template uses unsupported placeholder | Replace with supported placeholders for country, ASN, speed, trace, etc. |
| Preview shows “empty” configuration | Builder emitted only the default version | Nothing is stored; built-in defaults apply. |
| Drop rule has unexpected behavior | Using `filter.exclude_asns` instead of a `drop` rule | Use `filter.exclude_asns` to hide stored rows, or `target: "asn"` in a drop rule to prevent storage. |

### Debugging Strategy
1. Open the admin pipeline editor for the affected source or profile.
2. Switch to builder mode and adjust rules incrementally.
3. Observe the live preview area. A green badge indicates success; errors render below the JSON block.
4. Compare the generated document with the expected shape before saving.
5. When saving, treat the preview outcome as the dry-run confirmation because the save path uses the same validator.
6. After applying, inspect the source fetch log and proxy listing to confirm expected drops, renamed labels, and output ordering.

**Section sources**
- [_preview.html:1-23](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/pipeline/_preview.html#L1-L23)
- [pipeline.rs:722-820](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L722-L820)
- [handlers/pipeline.rs:23-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/pipeline.rs#L23-L80)

## Conclusion
Fumox pipelines provide a strict, typed, and composable mechanism for turning heterogeneous proxy feeds into clean, repeatable subscriptions. The typical operator workflow is:

1. Define source-level ingestion rules that control what persists, especially drop rules for unwanted ASNs or unsafe inputs.
2. Define profile-level output rules for naming, routing, filtering, sorting, and export bounds.
3. Build pipelines through the admin visual editor and validate changes through the live preview.
4. Validate high-throughput assumptions by considering regex density, geo lookups, and per-request candidate volume.
5. Rely on deterministic ordering and fingerprint deduplication to make multi-source subscriptions reproducible and stable.