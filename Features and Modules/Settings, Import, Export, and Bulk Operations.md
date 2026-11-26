# Settings, Import, Export, and Bulk Operations

<cite>
**Referenced Files in This Document**
- [config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [config_writer.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs)
- [settings.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/settings.rs)
- [settings.html](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/settings.html)
- [settings_edit.html](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/settings_edit.html)
- [import_export.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs)
- [app.js](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/static/app.js)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure Relevant to These Tools](#project-structure-relevant-to-these-tools)
3. [Settings Overview](#settings-overview)
4. [Environment Variable Precedence and Validation](#environment-variable-precedence-and-validation)
5. [Comment-Preserving Settings Editor](#comment-preserving-settings-editor)
6. [Persistence and Rollback Behavior](#persistence-and-rollback-behavior)
7. [Using the Settings Editor](#using-the-settings-editor)
8. [Configuration File Locations and Write Security](#configuration-file-locations-and-write-security)
9. [Export: Current Application State](#export-current-application-state)
10. [Import: Backups, Conflicts, and Safe Restore](#import-backups-conflicts-and-safe-restore)
11. [Version Compatibility and Import Limits](#version-compatibility-and-import-limits)
12. [Validation Errors and Common Pitfalls](#validation-errors-and-common-pitfalls)
13. [Security Warnings for Secrets, Tokens, and Sensitive Values](#security-warnings-for-secrets-tokens-and-sensitive-values)
14. [Step-by-Step Administration Procedures](#step-by-step-administration-procedures)
15. [Troubleshooting](#troubleshooting)
16. [Conclusion](#conclusion)

## Introduction
This document explains how Fumox manages runtime configuration and operational data through its admin panel:

- The **Settings overview** shows the effective configuration across all processes.
- The **Settings editor** edits `config/app.toml` in place while preserving comments, validation messages, key ordering, and blank lines.
- **Export** serializes sources and profiles into a versioned JSON file that can be re-imported elsewhere or used as a backup of deployment state.
- **Import** recreates source and profile definitions without overwriting existing database rows, merging composition references and reporting warnings where necessary.

These tools operate on two distinct layers:

| Layer | Purpose | Persistence |
|---|---|---|
| Settings editor | Changes the TOML configuration file used when the process loads configuration | `config/app.toml` plus environment variables |
| Import/export | Moves Fumox application state between databases | Sources, profiles, profile compositions, and selected metadata |

The settings editor does **not** restart Fumox processes automatically. Changes made through the editor are immediately visible to requests served by the running server, but startup-frozen options such as listener sockets require a restart to take effect.

**Section sources**
- [config.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L30)
- [settings.rs:1-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/settings.rs#L1-L24)
- [USERGUIDE.md:60-120](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L60-L120)

## Project Structure Relevant to These Tools
The documentation objective is implemented by four primary areas:

```mermaid
graph TB
    Client["Admin Panel User"] --> Server["fumox-server Admin Handlers"]
    Server --> Templates["Askama HTML Templates"]
    Server --> JS["Client-side app.js"]
    Server --> CoreConfig["fumox-core Configuration Loader"]
    Server --> ConfigWriter["TOML Editable Writer"]
    Server --> Database["SQLite Sources & Profiles"]
    Database --> ExportFile["JSON Export File"]
    ImportData["Import Payload"] --> Database
```

**Diagram sources**
- [settings.rs:1-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/settings.rs#L1-L24)
- [config.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L30)
- [config_writer.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L1-L30)
- [import_export.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L1-L40)

The following files are the main implementation anchors:

| File | Responsibility |
|---|---|
| `config.rs` | Loads TOML, maps environment variables, applies defaults, and validates cross-field rules |
| `config_writer.rs` | Parses, edits, validates, and atomically saves the TOML file while preserving comments |
| `settings.rs` | Renders the settings overview and edit page, reads `AdminState`, and routes updates |
| `import_export.rs` | Serializes export files and imports new sources/profiles with conflict handling |
| `settings.html` | Read-only settings overview shown at `/admin/settings` |
| `settings_edit.html` | Comment-preserving editable form posted to `/admin/settings/update` |
| `app.js` | Handles UI interactions including toast messages, dialogs, pipeline widgets, and import payload loading |

**Section sources**
- [settings.rs:1-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/settings.rs#L1-L24)
- [import_export.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L1-L40)
- [config_writer.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L1-L30)
- [settings.html:1-14](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/settings.html#L1-L14)
- [settings_edit.html:1-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/settings_edit.html#L1-L24)

## Settings Overview
The settings overview presents the **effective configuration**: values resolved after applying built-in defaults, the TOML file, and environment variables. It is organized by subsystem rather than by raw TOML section.

Key presentation features include:

- Grouping by server, probe, ingest, fetch, database, geo, network, admin panel, log levels, meow-rs integration, and retention settings.
- A banner showing whether the configuration file exists and whether it is writable.
- Human-readable units for timeouts, byte limits, rate limits, and probe queue timing.
- A link to the settings editor when editing is available.
- A “Create from defaults” action when no `config/app.toml` has been created yet.

```mermaid
sequenceDiagram
    participant Operator as "Operator"
    participant Browser as "Admin Panel UI"
    participant Handler as "Settings Overview Handler"
    participant State as "AdminState"
    participant View as "Settings Template"

    Operator->>Browser: GET /admin/settings
    Browser->>Handler: Request settings overview
    Handler->>State: Read server, database, fetch, ingest,<br/>geo, network, admin, probe, meow, retention, log
    State-->>Handler: Effective configurations
    Handler->>View: Render overview with read-only values
    View-->>Browser: HTML overview
    Browser-->>Operator: Display effective settings, file path, writability status
```

**Diagram sources**
- [settings.rs:26-112](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/settings.rs#L26-L112)
- [settings.html:10-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/settings.html#L10-L40)

Important behaviors:

| Situation | What the overview shows |
|---|---|
| No `config/app.toml` exists | Banner stating there is no file and highlighting the expected editing path |
| Config directory is mounted read-only | Banner stating the config cannot be edited |
| Config exists and is writable | Editing path and permission status; links to edit or create defaults |

**Section sources**
- [settings.rs:26-112](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/settings.rs#L26-L112)
- [settings.html:10-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/settings.html#L10-L40)

## Environment Variable Precedence and Validation
Fumox uses a layered configuration model:

1. Built-in defaults provide every configuration section so the service runs out of the box.
2. The TOML configuration file overrides selected defaults.
3. Environment variables override both defaults and TOML values.
4. Unknown keys are rejected to detect typos early.
5. Some configuration decisions are only final at application start and cannot be changed safely at runtime.

### Resolution Order
Environment variables always take precedence over TOML values. For example:

| Setting type | How to set it | Effect |
|---|---|---|
| File-based | Edit `config/app.toml` | Most persistent option, preserved across restarts |
| Environment-based | Set `FUMOX_*` variables | Overrides TOML and defaults until the next process start or variable change |
| CLI-configured file location | Use `--config` or `FUMOX_CONFIG` | Resolves which TOML file is loaded |

### Environment Variables and Section Separators
Environment variables use the `FUMOX_` prefix and double underscores as section separators. For instance:

- `FUMOX_ADMIN__TOKEN=secret` maps to `[admin].token`.
- `FUMOX_SERVER__TRUST_PROXY_IPS='["10.0.0.0/8"]'` maps to an array-valued `[server]` setting.

Array values must be passed as valid JSON strings, not comma-separated lists, because each deserializer expects its declared type.

### Non-Configuration Environment Variables
Not every `FUMOX_*` variable is configuration. Deployment-level variables such as `FUMOX_CONFIG`, `FUMOX_CONFIG_ACCESS`, `FUMOX_PUBLIC_PORT`, `FUMOX_ADMIN_PORT`, `FUMOX_ADMIN_BIND`, and `FUMOX_BUILD_CACHE` are handled specially and are ignored as ordinary configuration keys. All other unknown names are rejected.

### Config Path Resolution Priority
The TOML file location is resolved as follows:

1. Explicit `--config` flag.
2. `FUMOX_CONFIG` environment variable.
3. Default path `config/app.toml` relative to the current working directory.

An explicitly requested file must exist; missing explicit paths fail loudly. If no file is found and no explicit path was set, the service runs on defaults plus environment overrides.

```mermaid
flowchart TD
    Start(["Start"]) --> CheckFlag{"Explicit --config? (strongest)"}
    CheckFlag -->|Yes| FlagPath["Validate file exists<br/>Load from --config"]
    CheckFlag -->|No| CheckEnv{"FUMOX_CONFIG set?"}
    CheckEnv -->|Yes| EnvPath["Validate file exists<br/>Load from FUMOX_CONFIG"]
    CheckEnv -->|No| DefaultPath["Use default config/app.toml<br/>or run on defaults if absent"]
    Merge["Merge defaults → TOML → Environment variables"]
    FlagPath --> Merge
    EnvPath --> Merge
    DefaultPath --> Validate["Cross-field validation"]
    Validate --> Loaded(["Loaded effective configuration"])
```

**Diagram sources**
- [config.rs:150-198](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L150-L198)
- [config.rs:305-440](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L305-L440)

**Section sources**
- [config.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L30)
- [config.rs:66-110](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L66-L110)
- [config.rs:150-198](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L150-L198)
- [config.rs:305-440](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L305-L440)

## Comment-Preserving Settings Editor
The settings editor is intentionally different from a normal form-to-struct round-trip. Instead of dumping a generated TOML structure, it:

1. Reads the current file text.
2. Parses it with a mutable TOML document representation.
3. Modifies individual leaf values.
4. Preserves comments, blank lines, original key order, and decoration information.
5. Validates the resulting complete document against the same loader the binaries use.
6. Writes it back atomically when possible.

This design means operator notes around `FUMOX_ADMIN__TOKEN` or `[meow]` sections do not disappear simply because the operator changed another setting.

```mermaid
flowchart TD
    Load["Load app.toml text"] --> Parse["Parse into mutable TOML document"]
    Parse --> Modify["Apply user changes<br/>to dotted keys"]
    Modify --> Preserve["Preserve decorations and comments"]
    Preserve --> ValidateDoc["Revalidate entire document through config loader"]
    ValidateDoc --> Valid{"Document valid?"}
    Valid -->|No| Error["Return error instead of writing"]
    Valid -->|Yes| AtomicSave["Write temporary file and rename<br/>preserving permissions and owner"]
    AtomicSave --> Updated["Next request sees updated effective values"]
```

**Diagram sources**
- [config_writer.rs:220-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L220-L350)
- [settings_edit.html:57-90](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/settings_edit.html#L57-L90)

### Field-Level Validation Messages
When a field fails validation:

- The edit form re-renders with that field’s error message beneath its input.
- If multiple tabs contain errors, JavaScript opens the pane holding the first invalid control.
- Tabs carrying errors show a warning indicator.
- The UI maps fields to stable dotted identifiers, so changing tab labels cannot silently misroute validation.

### Disabled Fields and Environment Locks
Some settings are disabled in the editor because their values are effectively frozen at process start. The editor detects and marks these fields, explaining why the value may still differ from the effective runtime value shown elsewhere.

**Section sources**
- [config_writer.rs:220-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L220-L350)
- [settings_edit.html:57-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/settings_edit.html#L57-L120)
- [app.js:320-370](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/static/app.js#L320-L370)

## Persistence and Rollback Behavior
The settings editor does not perform partial persistence. Every save performs several checks before replacing the live file:

1. **Serialization check** – The document must parse back into a valid Fumox configuration.
2. **Conflict fingerprint check** – The file must still match the bytes originally loaded and rendered.
3. **Temporary file creation** – Permission mode and ownership are prepared carefully.
4. **Atomic rename** – The preferred commit method swaps the temporary file over the original.
5. **Direct write fallback** – If renaming is unsupported or ownership cannot be mirrored, the system falls back to an in-place update.
6. **Directory synchronization** – An attempt is made to fsync the parent directory.
7. **Temporary cleanup** – Temporary files are removed when safe.

```mermaid
flowchart TD
    Start(["Save settings"]) --> Serialize["Serialize document"]
    Serialize --> CheckValid{"Config loads successfully?"}
    CheckValid -->|No| InvalidDoc["Return invalid document error"]
    CheckValid -->|Yes| CheckFingerprint{"Fingerprint unchanged?"}
    CheckFingerprint -->|No| Conflict["Refuse stale write"]
    CheckFingerprint -->|Yes| CreateTmp["Create temp file with correct mode"]
    CreateTmp --> Rename{"Rename supported and owner mirrorable?"}
    Rename -->|Yes| CommitRename["Rename tmp over config"]
    Rename -->|No| Fallback["Direct in-place write"]
    CommitRename --> Sync["Sync parent directory when possible"]
    Fallback --> Sync
    Sync --> CleanTmp["Clean temp file(s)"]
    CleanTmp --> Success(["Effective settings persisted"])
```

**Diagram sources**
- [config_writer.rs:300-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L300-L420)
- [config_writer.rs:720-996](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L720-L996)

### Concurrency Safeguards
The editor holds an exclusive lock while reading and saving. On Unix-like systems, this is an advisory lock in a sibling file. On non-Unix platforms, a process-wide mutex guards editor writes. Additionally, the file fingerprint prevents a stale form from overwriting changes made externally.

### Recovery on Failure
If atomic rename fails but direct write also fails, the temporary file containing the uncommitted content remains on disk and its path is logged. Operators should not delete it manually except as instructed in logs.

**Section sources**
- [config_writer.rs:220-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L220-L420)
- [config_writer.rs:600-760](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L600-L760)
- [config_writer.rs:900-996](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L900-L996)

## Using the Settings Editor
Use the settings editor to update long-lived deployment settings. Do not treat it as a one-time runtime toggle unless you understand that some settings are only applied at startup.

### Steps
1. Open the admin panel and sign in.
2. Navigate to **Settings**.
3. Review the effective configuration on the overview.
4. Click the editor button to open `/admin/settings/edit`.
5. Change values in the appropriate tab:
   - **Server** – public listener, rate limits, trusted proxies, export row limits, database path and connection settings.
   - **Probe** – health-check behavior, quarantine retries, heartbeat interval, concurrency, and retention-related timing.
   - **Shared** – common configuration affecting multiple subsystems such as fetch, ingest, geo, network, admin, logging, and retention.
6. Confirm dangerous forms when prompted.
7. Submit the form.
8. Review toast messages and per-field error slots.
9. Refresh the overview to see persisted values.

### When a Save Is Refused
A refusal means **none** of the submitted changes were applied. Common causes are:

- External modification of `config/app.toml` since the page opened.
- A resulting TOML structure that cannot be loaded by the configuration parser.
- An I/O failure or read-only configuration directory.
- A structural conflict between a table and a scalar value.

### Recommended Workflow
- Read-only deployments show a red banner on both the overview and the editor.
- In production, prefer environment overrides for secret values and file-only storage for stable, documented configuration.
- After modifying settings, restart affected services when needed, especially for network listeners or authentication binding changes.
- Keep a backup of `config/app.toml` before large bulk edits.

**Section sources**
- [settings_edit.html:140-174](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/settings_edit.html#L140-L174)
- [app.js:400-536](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/static/app.js#L400-L536)

## Configuration File Locations and Write Security
The most important path is the TOML configuration file referenced by the editor:

| Indicator | Meaning |
|---|---|
| `ResolvedConfigPath::Loaded(path)` | A real file was loaded |
| `ResolvedConfigPath::Missing` | Running on defaults and environment variables |
| `editing_path()` | The path used by the overview and editor |

### File Permissions
On Unix-like systems, the editor preserves the original file’s permission mode when creating the temporary file. This protects settings such as `0600` configs containing sensitive tokens from being replaced by world-readable files after the first save.

It also attempts to mirror owner and group ownership. If ownership cannot be mirrored, it falls back to writing through the original inode so the operator’s chosen ownership is preserved at the cost of strict atomicity.

### Read-Only Deployments
When the configuration directory is mounted read-only or `FUMOX_CONFIG_ACCESS=ro`, the editor cannot acquire useful write capability. The overview displays the same read-only banner the editor does, preventing confusion about whether the panel is editable.

**Section sources**
- [config.rs:120-170](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L120-L170)
- [settings.rs:57-112](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/settings.rs#L57-L112)
- [config_writer.rs:700-820](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L700-L820)

## Export: Current Application State
Export serializes Fumox’s operational configuration state for two purposes:

- Backup of sources and profiles.
- Migration or duplication of configuration across deployments.

The exported file contains:

- Version identifier.
- Export timestamp.
- Source definitions with selected metadata.
- Profile definitions with selected metadata.
- Per-profile source composition.

```mermaid
sequenceDiagram
    participant Operator as "Operator"
    participant Browser as "Admin Panel"
    participant Handler as "Export Handler"
    participant DB as "Sources & Profiles Repository"
    participant Component as "Exporter Serializer"

    Operator->>Browser: Request export
    Browser->>Handler: GET /admin/export
    Handler->>DB: List sources and profiles
    DB-->>Handler: Stored rows
    Handler->>DB: Resolve per-profile source composition
    DB-->>Handler: Composition mapping
    Handler->>Component: Build versioned export
    Component-->>Handler: JSON body
    Handler-->>Browser: Download fumox-config-YYYYMMDD.json
```

**Diagram sources**
- [import_export.rs:280-370](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L280-L370)

### What the Export Includes
| Item | Included | Notes |
|---|---:|---|
| Original source ID | Yes | Stored as `ref` for profile remapping |
| Slug | Conditional | Omitted when empty to reduce noise |
| Access token | Yes | Stored as hash, not plaintext secret |
| Name | Yes | |
| URL | Yes | |
| Enabled state | Yes | |
| Encoding | Conditional | |
| Input format | Conditional | |
| Protocols | Conditional | |
| Cache TTL | Yes | |
| Tags | Conditional | |
| Pipeline | Conditional | Serialized as JSON value |
| Headers | Conditional | May include secrets stored in source request headers |
| Preferred IP family | Conditional | Inherit default when absent |
| Profile countries | Yes | Country allowlist |
| Include unknown country | Yes | Historical compatibility flag |
| Profile pipeline | Conditional | |
| Profile enabled state | Yes | |
| Profile source refs | Yes | Referential composition mapped during import |

### Secret Handling in Exports
The export includes source request headers **as stored**, including secrets. Therefore:

- Treat exported JSON files as secret material.
- Restrict access like any credential dump.
- Do not publish them publicly.
- Delete them after migration or backup operations.

The access tokens themselves are hashes, so they do not leak working credentials across deployments, although the same working token continues to work when imported into a matching deployment.

**Section sources**
- [import_export.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L1-L120)
- [import_export.rs:240-370](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L240-L370)

## Import: Backups, Conflicts, and Safe Restore
Import is designed primarily as a **“create new”** operation, not a destructive restore. Existing rows are never overwritten.

### Import Guarantees
| Guarantee | Description |
|---|---|
| Fresh IDs | Imported sources and profiles receive fresh identifiers |
| No overwrite | Existing rows keep their identity, timestamps, and runtime state |
| Profile remapping | Source references from the export are matched against imported sources |
| Duplicate protection | Repeated references within one profile are deduplicated |
| Transactional write | The write phase runs in one transaction and rolls back on failure |
| Warnings, not hard errors | Slug collisions and excluded composition references produce warnings |

### Conflict Rules

| Situation | Result |
|---|---|
| Existing slug collision with database | Slug is dropped, object remains |
| Duplicate slug inside the file | First occurrence wins; duplicates are skipped |
| Reference repeated in one profile | Kept once |
| Two source rows sharing one reference | Hard error; the reference cannot disambiguate which row a composition intends |
| Reference absent from file | Excluded from profile composition with a warning |

```mermaid
flowchart TD
    Upload["Upload JSON payload"] --> SchemaCheck["Validate schema and version"]
    SchemaCheck --> HardErrors{"Any hard errors?"}
    HardErrors -->|Yes| Abort["Abort import<br/>Return 422 with full list"]
    HardErrors -->|No| CreateNew["Create new rows with fresh IDs"]
    CreateNew --> SlugCheck["Resolve slugs and drop colliding ones"]
    SlugCheck --> References["Map profile source references"]
    References --> MissingRefs{"Absent references present?"}
    MissingRefs -->|Yes| Exclude["Exclude from composition"]
    MissingRefs -->|No| Deduplicate["Deduplicate repeated references"]
    Deduplicate --> Commit["Commit in single transaction"]
    Exclude --> Commit
    Commit --> Summary{"Transaction succeeded?"}
    Summary -->|No| Rollback["Database returns to exact pre-import state"]
    Summary -->|Yes| Success["Import summary with warnings"]
```

**Diagram sources**
- [import_export.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L1-L40)
- [import_export.rs:201-370](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L201-L370)

### Import Validation Model
Validation mirrors source and profile forms. Important characteristics:

- Any hard error yields a unified validation response.
- Nothing is written when validation fails.
- DNS resolution failures are not treated as hard validation errors; URLs are vetted again at fetch time.
- Large imports can exceed row or byte limits.

**Section sources**
- [import_export.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L1-L40)
- [import_export.rs:201-500](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L201-L500)

## Version Compatibility and Import Limits
### Schema Version
The export carries a schema version. Only the currently supported schema is accepted by the importer.

### Row and Byte Caps
Exports from larger deployments may exceed import caps. There are two relevant limits:

| Limit type | Meaning |
|---|---|
| Rows per table | Maximum number of sources or profiles accepted in one import |
| Body bytes | Maximum size of the serialized export document |

When an export exceeds the import-capable size, the exported file itself carries metadata identifying which limit was exceeded, allowing operators to see this before attempting an import.

### Best Practices
- Test import procedures on staging before restoring into production.
- Review warnings for excluded profile composition references.
- Remove sensitive exports after use.
- Retain only the minimal number of backup files required by your retention policy.

**Section sources**
- [import_export.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L1-L40)
- [import_export.rs:300-400](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L300-L400)

## Validation Errors and Common Pitfalls
### TOML Validation
Common TOML-related errors include:

| Error category | Likely cause | Corrective action |
|---|---|---|
| Parse error | Malformed TOML syntax, wrong indentation, stray brackets | Jump to the reported line and column |
| Invalid document | Generated or hand-edited output is not loadable | Verify the same loader rejects it before saving |
| Invalid dotted key | Incorrect key format | Use proper dotted syntax such as `section.key` |
| Section conflict | Attempting to write a scalar under a table or vice versa | Ensure tables and scalars match the intended structure |
| Conflict | Config file changed since load | Reload the editor page before submitting again |

### Cross-Field Validation
Some configuration errors are not simple field-format issues. Examples include:

- Meow backoff bounds violating minimum-maximum relationships.
- Network speed or trace URLs using unknown placeholders or unsupported schemes.
- Admin token configured as the placeholder while the admin panel listens on a non-loopback address.

### Numeric Bound Validation
Numeric settings in the editor carry range hints, and the configuration loader independently validates those ranges at startup. If a saved value is outside the allowed range, the service may refuse to start, requiring recovery through either environment overrides or a corrected config file.

**Section sources**
- [config.rs:305-440](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L305-L440)
- [config_writer.rs:840-996](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L840-L996)
- [settings_edit.html:140-174](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/settings_edit.html#L140-L174)

## Security Warnings for Secrets, Tokens, and Sensitive Values
### Secrets in Settings Files
`config/app.toml` can contain:

- Admin panel login tokens.
- Source access tokens.
- Profile access tokens.
- Trusted proxy configuration.
- Custom headers that may include secrets.
- Other sensitive deployment configuration.

Recommended protections:

- Restrict filesystem access to the operator account running Fumox.
- Use read-only mount points where appropriate.
- Avoid shared or world-readable directories.
- Use environment variables for transient secrets when safer rotation is required.
- Encrypt backups according to organizational policy.

### Secrets in Imports and Exports
- Source request headers are exported as stored, including secrets.
- Access tokens are stored as hashes and therefore do not expose working plaintext secrets across deployments.
- An exported file must be treated as a confidential artifact.

### Dangerous Forms
The admin interface supports confirmation prompts for destructive forms and highlights first invalid controls after failed submissions. Still, do not rely on UI-only safety:

- Review the effective value before saving.
- Backup important state before bulk operations.
- Prefer staged environments for testing configuration changes.
- Restart affected services only after verifying the target deployment.

**Section sources**
- [config_writer.rs:600-760](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L600-L760)
- [config_writer.rs:720-820](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L720-L820)
- [import_export.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L1-L40)
- [app.js:370-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/static/app.js#L370-L420)

## Step-by-Step Administration Procedures

### Procedure: Inspect Effective Settings
1. Open the admin panel.
2. Go to **Settings**.
3. Read the banners describing file presence and writability.
4. Review subsystem panels to confirm the effective values.
5. Compare with known intended values.
6. If values differ from expectations, check environment variables and TOML file location.

### Procedure: Create a Defaults-Based Configuration File
1. Open the settings overview.
2. If the overview shows that no file exists, click **Create from defaults**.
3. Confirm when prompted.
4. Verify that the overview now shows the effective editing path.
5. Review the newly created file before making further changes.

**Section sources**
- [settings.html:10-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/templates/settings.html#L10-L30)
- [settings.rs:1-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/settings.rs#L1-L24)

### Procedure: Update Settings Through the Editor
1. Navigate to **Settings** → **Edit settings**.
2. Confirm which file the editor targets.
3. Locate the setting under the correct tab.
4. Enter a value within the advertised numeric range when applicable.
5. Review hint text and range labels.
6. Submit the form.
7. Clear or dismiss toast messages.
8. Fix per-field errors if present.
9. Reload the page if told the file changed under you.

### Procedure: Export Current State
1. Navigate to the admin panel import/export area.
2. Request export.
3. Save the downloaded `fumox-config-YYYYMMDD.json`.
4. Store it according to your secret-handling policy.
5. Review the included warnings if any appear.

**Section sources**
- [import_export.rs:340-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L340-L420)

### Procedure: Import a Previous Backup
1. Prepare the JSON export from the previous deployment or backup.
2. Open the admin panel import screen.
3. Select or paste the JSON payload.
4. Review import limits displayed near the upload control.
5. Submit the import.
6. Review errors, warnings, and the import summary.
7. Do not assume profile composition will be complete; verify referenced sources exist in the target database.
8. Perform a test fetch or subscription preview where applicable.

### Procedure: Safely Replace a Broken Configuration
If Fumox refuses to start after settings changes:

1. Restore a known-good copy of `config/app.toml`.
2. Or set targeted environment overrides to bypass specific broken keys.
3. Restart the failing service.
4. Once the service starts, revisit the settings editor.
5. Remove unsafe values incrementally.
6. Keep a rollback plan available.

### Procedure: Handle Leftover Temporary Config Files
Logs may warn about leftover temporary config files, especially because they hold the same secrets as the active config. General guidance:

- Investigate the logged path.
- Identify whether the owning process is still alive.
- Remove the file only when safe.
- Follow explicit log instructions when directed to remove it by hand.

**Section sources**
- [config_writer.rs:600-720](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L600-L720)
- [app.js:370-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/static/app.js#L370-L420)

## Troubleshooting
### Editor Shows “Config Not Writable”
Possible causes:

- The configuration directory is mounted read-only.
- The filesystem is mounted read-only.
- File permissions do not allow writes.
- The operating user lacks sufficient privileges.

Actions:

- Check the configuration directory bind mounts.
- Adjust filesystem permissions.
- Confirm the user running Fumox owns the configuration directory.
- Consider using environment variables for values that need dynamic updates.

### Editor Reports That the File Changed
This happens when someone edits the TOML file directly or another writer modifies it between page load and submit.

Actions:

- Reload the editor.
- Reapply intended changes.
- Do not submit a stale form.

### Import Aborts With Hard Validation Errors
Import aborts when schema, type, or constraint problems are detected.

Actions:

- Inspect the first validation failure.
- Validate the JSON structure before retrying.
- Ensure the export schema version matches what the importer supports.
- Resolve duplicate-source-reference conflicts if present.

### Import Completes But Some Profiles Lose Sources
References from the export map onto freshly imported sources. If a referenced source was not imported, it is excluded with a warning.

Actions:

- Review import warnings.
- Verify all referenced sources are present.
- Manually reconnect missing profile compositions.

### Service Fails to Start After Saving Settings
Likely caused by values accepted visually but rejected by the configuration loader.

Actions:

- Check startup configuration logs.
- Validate the saved TOML using the same loader logic.
- Temporarily isolate the failing key using environment variables.
- Correct the TOML and restart.

**Section sources**
- [config_writer.rs:260-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config_writer.rs#L260-L420)
- [config.rs:305-440](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L305-L440)
- [import_export.rs:201-420](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/import_export.rs#L201-L420)

## Conclusion
Fumox’s settings editor and import/export tools provide controlled, human-friendly administration over configuration and deployment state. The settings editor preserves TOML formatting and comments, validates results, and uses conservative persistence strategies to avoid losing concurrent edits or secrets. The import process favors safety over automation: existing rows are not overwritten, conflicts become warnings, and transactional failure restores the database to its prior state.

For reliable operations:

- Treat settings files and exports as confidential artifacts.
- Understand that environment variables override TOML.
- Use the settings editor for comment-rich, documented configuration.
- Use import/export for portable source and profile state.
- Test imports and risky settings changes before production.
- Plan rollbacks explicitly.