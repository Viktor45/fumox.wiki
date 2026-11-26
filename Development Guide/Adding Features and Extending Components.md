# Adding Features and Extending Components

<cite>
**Referenced Files in This Document **
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs)
- [uri.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs)
- [clash.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs)
- [singbox.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs)
- [formats_mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs)
- [ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs)
- [pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs)
- [admin_mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs)
- [sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs)
- [profiles.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs)
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs)
- [params.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/params.rs)
- [lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [en.toml](https://github.com/viktor45/fumox/blob/main/locales/en.toml)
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
This document explains how to extend Fumox across its primary extension points:

- **New input protocol:** add support so a URI/YAML/JSON source is parsed into `Scheme` and `ProxyEntry`, pass validation at ingestion, and round-trip safely.
- **New output format:** implement a serializer alongside Clash and sing-box.
- **Pipeline enhancements:** register rules, understand evaluation order, and attach pipelines per source and per profile.
- **Admin route:** write an authenticated handler under `fumox-server/src/admin/handlers`, call a repository method for Sources or Profiles, return Flash/internationalized responses, render an Askama template, and prepare migrations if the model changes.
- **Testing strategy:** mock external fetchers, insert fixtures, and assert database state.
- **Performance considerations:** reuse caches and limit per-request allocations in subscription generation.

The implementation notes link directly to concrete source files so you can trace every behavioral decision from user action to database and back through templates.

## Project Structure
At a high level, Fumox splits responsibilities along subsystem boundaries:

- `fumox-core` contains domain models (`ProxyEntry`, `Scheme`, `Source`, `Profile`), persistence models, parsing, protocol parameters, output formats, Geo/IP helpers, and SQLite repositories.
- `fumox-server` serves public subscription endpoints and the admin panel; it connects Axum routes, Askama templates, the scheduler, background jobs, the pipeline editor, and i18n Flash messages.
- `fumox-probe` performs health probing outside the HTTP server.
- Static UI assets and templates live under `fumox-server/static` and `fumox-server/templates`.
- Internationalization catalogs live under `locales/`.

```mermaid
graph TB
  subgraph "fumox-server"
    Admin["Admin Router"]
    Public["Public Subscription Routes"]
    Pipeline["pipeline.rs"]
    Caches["Caches & Scheduler"]
  end

  subgraph "fumox-core"
    Models["models.rs<br/>ProxyEntry, Scheme, Source, Profile"]
    Parsers["parsers/*<br/>URI, vmess, ss, clash, singbox"]
    Formats["formats/*<br/>Clash, sing-box encoders"]
    Params["params.rs"]
    Repo["repo/*<br/>Sources, Profiles, Proxies"]
  end

  Admin --> Repo
  Public --> Pipeline
  Pipeline --> Formats
  Pipeline --> Repo
  Parsers --> Repo
  Formats --> Params
  Models --- Params
  Models --- Repo
```

**Diagram sources**
- [main.rs:1-100](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L100)
- [models.rs:1-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L50)
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [pipeline.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L40)

**Section sources**
- [main.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L120)
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)

## Core Components
Several data structures recur across extensions:

| Concept | Representative File | Role |
|---|---|---|
| `Scheme` | `crates/fumox-core/src/models.rs` | Canonical protocol identity used by parsers, fingerprinting, pipelines, and output serializers. |
| `Param` | `crates/fumox-core/src/models.rs` | Ordered parameter pair carrying original bytes for byte-faithful URI round-tripping. |
| `ProxyEntry` | `crates/fumox-core/src/models.rs` | Deduplicated proxy record consumed by pipelines and serializers. |
| `Source` / `Profile` | `crates/fumox-core/src/models.rs` | Administrative configuration objects persisted to SQLite and composed through pipelines. |
| `PipelineConfig` | `crates/fumox-server/src/pipeline.rs` | Strictly validated transformation steps between ingested entries and served output. |
| Repository layer | `crates/fumox-core/src/repo/*` | Database accessors and persistence mapping behind schema-agnostic domain types. |

**Section sources**
- [models.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L200)

## Architecture Overview
Ingestion and serving follow a layered flow:

1. An external source or manual import produces text.
2. The URI/parser dispatcher recognizes each line's scheme.
3. Lines become normalized `ProxyEntry` values.
4. Source-level ingest pipelines drop, rename, enrich, filter, deduplicate, sort, and cap results.
5. Profiles compose multiple sources, apply their own pipeline overrides, and serialize to an output format.
6. Admin routes authenticate operators and mutate Sources, Profiles, and proxy state through repositories.

```mermaid
flowchart TD
  Feed["External Source or Import"]
  Parser["Parsers<br/>URI/vmess/ss/etc."]
  Entry["Normalized ProxyEntry"]
  SourcePipeline["Source Pipeline<br/>drop/rename/enrich/filter/dedup/sort/cap"]
  Composed["Profile Composition"]
  Serializer["Format Encoder<br/>URI list/Base64/Clash/SingBox/+new"]
  Output["Subscription Response"]

  Feed --> Parser
  Parser --> Entry
  Entry --> SourcePipeline
  SourcePipeline --> Composed
  Composed --> Serializer
  Serializer --> Output
```

**Diagram sources**
- [parsers/mod.rs:120-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L120-L150)
- [pipeline.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L30)
- [formats/mod.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L30)

## Detailed Component Analysis

### Extending a New Input Protocol
A new protocol must be introduced at four levels so it survives ingestion, storage, export, and testing.

#### Step 1: Introduce the scheme identifier
Add the variant in `Scheme`. Keep one canonical name and declare wire aliases (for example, a shorter spelling accepted by feeds). Also populate `all()`, `aliases()`, `as_str()`, and anything consumers already enumerate, such as probeability filters.

**Why this matters first:**
- `FromStr` and `Deserialize` accept names derived from the same alias table.
- Validation and routing branches depend on the enum value.
- Every new variant should cause compile-time failures where exhaustive behavior is required, rather than runtime panics.

**Where to check behavior:**
- Protocol enumeration and string conversion are defined around the beginning of `models.rs`.
- The `is_probeable()` helper controls which protocols participate in later health checks.

#### Step 2: Register the URI scheme parser path
For URI-family schemes:

1. Add the spec in `parsers::uri` so `spec_of_scheme` and `spec_for` recognize the scheme.
2. Ensure the URI family receives the scheme through `parse_line`'s dispatch in `parsers::mod.rs`. If the scheme has special transport semantics like `naive+<transport>`, emulate the early arm before falling through to the generic registry.
3. Add the scheme to `proxy` serialization and test round-trips wherever the existing tests iterate over `Scheme::all()`.

For non-URI payload formats such as a custom base64 envelope, add a dedicated parser branch in `parsers::mod.rs`, produce a `ProxyEntry` with the intended `Scheme`, credential, host, port, and parameter set, and then let the shared validation path continue.

**Validation contract:**
`parse_line` must never panic. It returns `Parsed`, `Discarded`, or `Unrecognized`, logging skipped entries with scheme, failure kind, truncated host, and truncated raw line.

#### Step 3: Populate `ProxyEntry` correctly
Ensure that every producer of `ProxyEntry`:

- Sets `scheme`, `name`, `host`, `port`, and `credential`.
- Adds recognized parameters through `Param { key, value, known }`.
- Preserves unknown parameters exactly; they survive into `proxies.unknown_params` and round-trip in URI output.
- Does not serialize secrets (`credential`, `raw_line`) outside internal debugging paths.

The `canonical` field holds expanded structured blocks to avoid repeatedly decoding stored YAML during repeated serializations. Never mutate it after parsing.

#### Step 4: Confirm validation at ingestion
Existing ingestion paths validate `ProxyEntry` fields when converting from form/model data into stored rows. If your protocol introduces new URL shapes, TLS flags, ports, query parameters, or IP families, make sure:

- The repository insertion rejects malformed ports or unexpected lengths.
- Parameter caps are enforced by the URI/query parser before large feed-controlled strings are allocated.
- Insecure-parameter normalization and alias handling agree with outputs.

Key constants and bounds:
- `MAX_ENTRIES` limits generated entries per payload.
- `MAX_LINE_BYTES` limits a single raw subscription line.
- `MAX_QUERY_PARAMS` and `MAX_PARAM_BYTES` limit the query expansion.

These caps prevent attackers from turning a single malformed feed line or parameter list into process-wide memory exhaustion.

**Verification checklist:**
- Parsing succeeds for a valid URI with the new scheme.
- Missing-required credentials are rejected according to the scheme spec's `credential_required` flag.
- Unknown parameters remain unparsed but persisted.
- Re-parsing the serialized URI reproduces the same semantic entry.

#### Relevant diagram

```mermaid
sequenceDiagram
  participant Feed as "Subscription Line"
  participant Dispatcher as "parsers/mod.rs parse_line"
  participant UriParser as "parsers/uri.rs"
  participant Model as "ProxyEntry"
  participant Validator as "Repository ingestion"

  Feed->>Dispatcher: scheme+rest
  alt URI family
    Dispatcher->>UriParser: spec_for(scheme) + parse_with_spec(...)
    UriParser-->>Dispatcher: ProxyEntry
  else Special payloads
    Dispatcher->>Dispatcher: Custom branch
  end
  Dispatcher-->>Model: Parsed / Unrecognized
  Model->>Validator: Insert with validation
  Validator-->>Feed: Stored row or skip count
```

**Diagram sources**
- [parsers/mod.rs:120-165](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L120-L165)
- [uri.rs:220-260](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L220-L260)
- [models.rs:320-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L320-L420)

**Section sources**
- [models.rs:1-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L50)
- [models.rs:270-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L270-L420)
- [parsers/mod.rs:20-165](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L20-L165)
- [uri.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L1-L40)
- [uri.rs:200-270](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L200-L270)
- [uri.rs:400-450](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L400-L450)
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)

### Supporting a New Output Format
Fumox supports plain subscription lists and two structured formats. To add another:

#### Step 1: Define the format enum value
Extend `OutputFormat` in `models.rs` if there is one (the reference shows several format variants). Otherwise, treat the name as the machine label used by profiles and templates. Make sure:

- It matches labels rendered by handlers and internationalization catalogs.
- The profile list screen offers it as an option.
- Template helpers expose localized labels and tooltips.

#### Step 2: Implement the serializer
Follow the existing encoder pattern:

- Maintain a function indicating whether a scheme is supported by the format.
- Map each supported `ProxyEntry` to the format's representation.
- Skip unsupported schemes instead of emitting invalid configurations.
- Use shared helpers for insecure flags, credential splitting, TLS decisions, transport mapping, ALPN, and other overlapping fields.

Existing examples:
- `crates/fumox-core/src/formats/clash.rs` maps to Clash/Mihomo YAML.
- `crates/fumox-core/src/formats/singbox.rs` maps to sing-box JSON.

Both writers read protocol parameters consistently, even when those parameters arrived from different inputs (URI, Clash YAML, sing-box share links).

#### Step 3: Connect encoding and reporting
Add the new format to:

- `formats::skip_count` so subscribers see how many entries were dropped.
- Any profile preview logic.
- Export/import logic.
- Localization entries under `locales/en.toml`.

#### Step 4: Test round-tripping and exclusion
Assert that:

- A supported scheme serializes without panic.
- Unsupported schemes are skipped and counted.
- Shared parameter logic produces equivalent output regardless of input source.
- Duplicate names are suffixed deterministically.

**Section sources**
- [clash.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs#L1-L80)
- [singbox.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs#L1-L60)
- [formats_mod.rs:1-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L70)
- [params.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/params.rs#L1-L80)

### Pipeline Enhancements: Registration, Evaluation Order, and Attachment
The processing pipeline is intentionally strict: unknown keys fail validation and regular expressions are compiled at save time, not per request.

#### Known evaluation order
The documented sequence is:

1. Parse (during ingestion).
2. Filter.
3. Drop.
4. Rename.
5. Geo-enrich.
6. Health-filter.
7. Merge and deduplicate.
8. Sort.
9. Limit.
10. Encode (serving step).

Drop rules run both at ingestion and again during serving so operators can observe the effect on the current dataset versus historical persistence. ASN exclusion in `filter.exclude_asns` hides rows from output while leaving them stored; a `drop` rule targeting ASNs prevents persistence altogether.

#### Where pipeline logic lives
- `crates/fumox-server/src/pipeline.rs` defines `PipelineConfig`, per-step schemas, validation helpers, regex compilation, and rendering.
- Admin forms use widgets to construct pipeline JSON and convert posted HTML into typed config.

#### Per-source and per-profile attachment
- Sources persist pipeline JSON alongside their source metadata.
- Profiles also carry pipeline JSON and override matching top-level sections from their associated source configurations.
- Administrators edit these pipelines through the dedicated pipeline-editor interfaces linked from the Sources and Profiles screens.

```mermaid
flowchart TD
  SourceData["Ingested ProxyEntry"]
  Filter["filter.protocols/ASNs/colo/loc/warp/insecure"]
  Drop["drop rules"]
  Rename["regex rename"]
  Geo["geo enrichment"]
  Health["health status exclusion"]
  Dedup["merge + deduplicate"]
  Sort["sort"]
  Limit["output-size cap"]
  Encode["format encoder"]

  SourceData --> Filter --> Drop --> Rename --> Geo --> Health --> Dedup --> Sort --> Limit --> Encode
```

**Diagram sources**
- [pipeline.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L40)
- [pipeline.rs:40-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L40-L150)

**Section sources**
- [pipeline.rs:1-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L150)

### Implementing an Admin Route
The admin router lives under `fumox-server/src/admin`. Each major entity has its own handlers module: `sources.rs`, `profiles.rs`, `settings.rs`, etc.

#### Request parsing pattern
Use Axum extractors and a `FormMap` wrapper to collect typed query/body values:

- Read authentication, language, theme, CSRF, and session state from headers/state.
- Decode form or query values.
- Validate using dedicated helpers such as `validate_name`, `validate_slug`, `validate_token`, and similar validators used across sources/profiles.
- Convert selected dropdowns from UI values into typed model enums.

See:
- `sources_list` parses enabled/error/tag/query filters.
- `SourceFormValues` holds submitted string fields.
- `ProfileFormValues` does the same for profiles.

#### Validation and errors
Do not blindly trust `String` input. Use:

- Existing validator helpers for names, slugs, tokens, TTLs, header maps, and protocol lists.
- Explicit errors returned as `FormError` values tied to field names.
- Client-readable Flash messages constructed through the admin's Flash store and translated via `Lang::t`.

#### Repository calls
Call repository methods from `fumox_core::repo::sources` or `fumox_core::repo::profiles` against `state.pool`. Do not touch SQL strings from users. Repository layers encapsulate schema details such as inserted columns, indexes, and migration versions.

When mutating data:

- Begin a transactional operation in the repository.
- Return clear domain errors.
- Avoid leaking secrets in logs or responses.

#### Responses
Administrative UI uses a consistent pattern:

- Render HTML through `render_html`, which combines i18n, theme, and Askama templates.
- Redirect after successful actions using `flash_redirect`.
- Return error responses via `server_error`, `row_error_response`, or `not_found`.
- For HTMX partials, preserve pagination and navigation fragments where applicable.

#### Template rendering
Askama templates live under `fumox-server/templates/<entity>/`. Add new templates under a directory aligned with the feature. Templates consume model-like structs and localized strings from `en.toml`.

If adding a new enum choice, update:

- The template helper mapping machine names to localized labels.
- The relevant `.toml` catalog under `locales/`.
- Any select options in the form.

#### Database migration
If the extension requires new tables, columns, indexes, or constraints, add a numbered SQL migration under `crates/fumox-core/migrations/`. Migration checksums are managed; do not edit already-applied files unless repairing checksums as shown in the existing example tool.

After changing a model:

- Add the migration.
- Update any repository query or struct mapping.
- Verify that startup migrations still succeed.
- Backfill old rows if default values cannot be expressed solely in SQLite defaults.

```mermaid
sequenceDiagram
  participant Browser as "Admin Browser"
  participant Router as "Axum Handler"
  participant Validator as "Field Validators"
  participant Repo as "Repository Method"
  participant DB as "SQLite"
  participant Template as "Askama Template"
  participant I18n as "Flash + Catalog"

  Browser->>Router: POST /admin/resources
  Router->>Router: Extract State, Query/Form/Cookies
  Router->>Validator: Validate slug/name/token/headers...
  alt Valid
    Router->>Repo: create_or_update(id, fields)
    Repo->>DB: INSERT/UPDATE/transaction
    DB-->>Repo: Success
    Repo-->>Router: Domain result
    Router->>Template: render success page
    Template-->>Browser: HTML response
  else Invalid
    Router->>I18n: flash_error(key, args)
    Router-->>Browser: Redirect to form with errors
  end
```

**Diagram sources**
- [admin_mod.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L1-L120)
- [sources.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L1-L120)
- [profiles.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L1-L120)
- [en.toml:1-120](https://github.com/viktor45/fumox/blob/main/locales/en.toml#L1-L120)

**Section sources**
- [admin_mod.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/mod.rs#L1-L120)
- [sources.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L1-L120)
- [profiles.rs:1-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L1-L180)
- [en.toml:1-120](https://github.com/viktor45/fumox/blob/main/locales/en.toml#L1-L120)

### Concrete Extension Examples

#### Example A: New URI-based Protocol
1. Add `Scheme::YourProtocol` in `models.rs`.
2. Extend `all()`, `aliases()`, `as_str()`, and protocol-specific capabilities such as probe eligibility.
3. Create or reuse the URI spec in `parsers::uri` and ensure `spec_of_scheme` and `spec_for` resolve it.
4. Verify `parsers::mod.rs::parse_line` routes the scheme either through the generic registry or a special arm.
5. Set `credential_required`, parameter keys, prefix, and known fields appropriately.
6. Confirm parameter caps, host/port parsing, and secret-safe serialization.
7. Add tests iterating over `Scheme::all()` to ensure no new enum variant bypasses serialization or dispatch.

**Section sources**
- [models.rs:1-50](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L1-L50)
- [parsers/mod.rs:120-150](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L120-L150)
- [uri.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L60-L120)
- [uri.rs:400-450](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L400-L450)

#### Example B: New Structured Output Format
1. Add the format label to the model or enum used by profiles.
2. Implement an encoder following `clash::entry_to_clash_named` and `singbox::entry_to_outbound_named`.
3. Provide an `is_supported` check based on the mapper.
4. Add the format to format-level helpers such as `skip_count`.
5. Add presentation options and localized labels in the profile form and templates.
6. Write unit tests asserting supported schemes map successfully and unsupported schemes are omitted and counted.

**Section sources**
- [formats/mod.rs:1-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L70)
- [clash.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs#L1-L80)
- [singbox.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs#L1-L60)
- [profiles.rs:120-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L120-L180)

#### Example C: New Admin Action for Profiles
1. Add an Axum route under `admin/handlers/profiles.rs` for a new profile mutation or inspection task.
2. Parse `State(AdminState)` for the pool, caches, i18n, and scheduler.
3. Authenticate using admin middleware and rate-limit state if needed.
4. Validate form fields through existing validator helpers.
5. Call `fumox_core::repo::profiles::<method>` for the desired operation.
6. Push a translated Flash message using `Lang` and the locale catalog.
7. Redirect using `flash_redirect` or render a small HTML fragment; handle database errors with `row_error_response` or `server_error`.
8. Add localization keys in `locales/en.toml`.

**Section sources**
- [profiles.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/profiles.rs#L1-L120)
- [en.toml:1-120](https://github.com/viktor45/fumox/blob/main/locales/en.toml#L1-L120)

### Testing Strategy

| Concern | Recommended Approach |
|---|---|
| External fetches | Use the shared test support and fetcher infrastructure so source URIs do not reach untrusted networks during automated runs. |
| Parser behavior | Assert `LineOutcome::Parsed` or `Unrecognized` for representative lines, including malformed queries, oversized parameters, missing credentials, and boundary cases near `MAX_LINE_BYTES`, `MAX_QUERY_PARAMS`, and `MAX_PARAM_BYTES`. |
| Pipeline rules | Serialize pipeline JSON, compile it, and assert the resulting list for a fixed fixture. Verify strictness on unknown keys and bad regexes. |
| Serialization | Round-trip entries through the chosen output format and compare semantic content while keeping sensitive fields excluded from assertion payloads. |
| Repository mutations | Insert fixture data, execute an admin action or ingestion routine, then query the exact rows affected. Check timestamps, IDs, masks, and nullability. |
| Database migration | Run migrations in an isolated test database, verify checksums, and validate that both fresh installs and upgrades restore expected columns and indexes. |

Good places to inspect existing testing patterns:

- `parser/test` modules where schemes are iterated and edge cases are covered.
- Admin and repository tests where fixtures represent realistic sources and profiles.
- Probe integration tests that exercise scheduler-driven refreshes without exposing real networks.

[No specific lines cited here because testing spans many files and is illustrated by file references above]

## Dependency Analysis
Fumox keeps core logic framework-agnostic:

- `fumox-core` depends only on stable Rust crates for databases, hashing, regex, serialization, and async coordination.
- `fumox-server` depends on Axum, Askama, tracing, and tokio.
- The pipeline and serializer modules depend on `models` and `params`, not on Axum.
- Repositories depend on the database abstraction, so callers manipulate domain objects instead of SQL.

```mermaid
graph LR
  Server["fumox-server"]
  Pipeline["pipeline.rs"]
  AdminHandlers["admin/handlers/*"]
  Core["fumox-core"]
  Models["models.rs"]
  Formats["formats/*"]
  ParsersMod["parsers/mod.rs"]
  Repo["repo/*"]
  Params["params.rs"]

  Server --> Pipeline
  Server --> AdminHandlers
  Pipeline --> Formats
  AdminHandlers --> Repo
  Formats --> Models
  Formats --> Params
  ParsersMod --> Models
  Repo --> Models
```

**Diagram sources**
- [main.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L120)
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [pipeline.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L40)
- [formats_mod.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L30)

**Section sources**
- [main.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/main.rs#L1-L120)
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)

## Performance Considerations
Key performance behaviors visible in the codebase include:

1. **Parse-time allocation caps.** A single malicious line or query can blow up heap space. Cap constants enforce limits on entries per payload, raw-line size, query-param count, and individual parameter size. Tests should cover values just below, at, and above these thresholds.
   - See `MAX_ENTRIES`, `MAX_LINE_BYTES`, `MAX_QUERY_PARAMS`, and `MAX_PARAM_BYTES`.

2. **Structured-block reuse.** Clash and sing-box parsers cache canonical parameters so that repeated serialization does not re-parse embedded YAML blocks from feed-controlled content.

3. **Deduplication complexity.** Name deduplication uses `HashSet` and a counter map to avoid quadratic behavior when many proxies share names. The code explicitly documents the O(k²) risk avoided for duplicate names, since names originate from untrusted feeds.

4. **Per-request limits.** Pipeline outputs can be capped by `limit` so that subscription generation does not serialize unlimited data.

5. **MaxMind and Geo caches.** Geo resolution lives behind resolver instances keyed by configured directories and settings. Subscription generation should not perform repeated disk IO or full downloads for every `/sub` response; reuse the cached resolvers attached to `AdminState`.

6. **Shared client reuse.** Background fetchers and admin dry-runs reuse the shared HTTP fetcher so SSRF policy, DNS timeouts, and connection pools stay consistent and minimal.

7. **Scheduler concurrency limits.** The scheduler wraps source refreshes behind `max_concurrency`, preventing thousands of concurrent network or parsing tasks.

[No section sources added because this section summarizes observable design properties without quoting specific implementation lines]

## Troubleshooting Guide

| Symptom | Likely Location | What to Check |
|---|---|---|
| A new URI scheme is silently ignored | `parsers::mod.rs::parse_line`, `parsers::uri::spec_for` | Confirm the enum value, aliases, spec registry, and `from_str` accept the spelling. |
| Required credentials are accepted unexpectedly | URI spec or bespoke parser | Inspect `credential_required` or the scheme-specific validation branch. |
| Parameters change after round-trip | `Param` storage vs canonical cache | Ensure parameters are ordered and preserved; do not mutate the transient `canonical` cache. |
| Output silently drops entries | `formats/clash.rs` or `formats/singbox.rs` | Verify `is_supported`; unsupported schemes are intentionally skipped and counted. |
| Admin form rejects a new option | Handler mapping or locale catalog | Update the template helper and `locales/en.toml`. |
| Database mutation fails after restart | Migration checksums or column names | Verify migration numbering and content match repository expectations. |
| Subscription rendering is slow | Large feeds, complex pipelines, frequent geo lookups | Apply pipeline limits, avoid excessive per-request allocations, and rely on cached Geo resolvers. |

**Section sources**
- [parsers/mod.rs:120-165](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L120-L165)
- [formats/mod.rs:30-70](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L30-L70)
- [pipeline.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L40)

## Conclusion
Extending Fumox means updating a small set of well-scanned extension points:

- Add a new protocol through `Scheme`, its URI spec or parser branch, and the ingestion model.
- Add a new output format through a mapper-backed serializer that refuses unsupported schemes.
- Configure pipeline rules in strict JSON edited through the admin, understanding parse → filter → drop → rename → geo-enrich → health-filter → merge/dedup → sort → limit → encode.
- Implement admin routes by combining request parsing, explicit validation, repository calls, Flash messages, Askama templates, and locale entries.
- Cover extensions with unit tests for parsing and serialization, fixture-driven repository assertions, and migration smoke tests.
- Respect the existing allocation limits, caching assumptions, and per-request safety guarantees established by the parsers, pipeline, and scheduler layers.