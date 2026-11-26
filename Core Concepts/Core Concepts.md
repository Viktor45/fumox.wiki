# Core Concepts

<cite>
**Referenced Files in This Document**
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [config.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs)
- [lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs)
- [pipeline.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs)
- [fetcher.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs)
- [geo.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs)
- [main.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs)
- [clash.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs)
- [singbox.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs)
- [formats/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs)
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
This document explains the foundational ideas that underlie Fumox: what a proxy is, how it is represented, where it comes from, how its reliability is measured, how it is transformed into operator-visible subscriptions, and how all the pieces cooperate at runtime. The emphasis is on conceptual clarity. Practical behavior is tied to concrete Fumox structures such as `ProxyEntry`, `Source`, `Profile`, `Scheme`, `OutputFormat`, `PipelineConfig`, `FetchFailure`, and configuration sections such as `[ingest]`, `[probe]`, and `[meow]`.

## Project Structure
Fumox is composed around three main responsibilities:
- Core domain models, configuration, parsing, enrichment, repository access, and output encoding are implemented in `fumox-core`.
- The subscription server handles ingestion scheduling, fetches, database persistence, health state updates, admin UI endpoints, and `/src`/`/sub` delivery.
- The probe daemon performs health verification, communicating with SQLite for lifecycle state and with meow-rs for tunnel-level testing.

```mermaid
graph TB
    Client["Subscription client"] --> Server["fumox-server"]
    Operator["Admin or automated operator"] --> Server
    Source["External source URL"] --> Server
    GeoDB["MaxMind geo databases"] --> Server
    Probe["fumox-probe"] --> DB["SQLite"]
    Meow["meow-rs"] --> Probe
    Server --> DB
    Server --> Probe
```

[No sources needed since this diagram shows conceptual deployment roles without mapping specific lines]

**Section sources**
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [config.rs:1-40](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L1-L40)
- [main.rs:1-22](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L22)

## Core Components
At the conceptual level, Fumox turns heterogeneous upstream feeds into dependable, formatted proxies through four core abstractions:

| Concept | Purpose | Canonical structure / model | Typical configuration area |
|---|---|---|---|
| Transport proxy | A normalized node identified by protocol, host, port, credential, and parameters | `ProxyEntry` with `Scheme` | Pipeline filters and output encoders |
| Source | Where an aggregated feed lives, how to fetch it, what input format it may use, which protocols are allowed, and per-source transformation rules | `Source` | `[fetch]`, `[ingest]`, and the per-source `pipeline` |
| Profile | How to serialize and serve the final list | `Profile` with `OutputFormat` | Per-subscription configuration served by `/sub` |
| Health state | The current confidence level of a proxy | `ProxyStatus` enum plus probe/meow metrics | `[probe]`, `[meow]`, `[retention]` |

**Important distinction:**
- **Sources versus profiles:** A source defines *ingestion*: where the server downloads an aggregated list and how it is parsed. A profile defines *output*: which sources are combined, which transformations apply, and whether the result is returned as a Clash/Mihomo YAML document, a sing-box JSON document, a plain URI list, or base64-encoded text.
- **Transport formats versus subscription formats:** Transport formats describe the individual proxy wire (for example `vless`, `vmess`, `trojan`, `shadowsocks`, `hysteria2`, `tuic`, `socks5`, `naive`, `snell`, `anytls`). Subscription formats describe the whole document produced for clients.

**Section sources**
- [models.rs:13-115](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L13-L115)
- [models.rs:520-980](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L520-L980)
- [formats/mod.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L25)

## Architecture Overview
Fumox operates along two parallel tracks:
1. Ingestion and normalization: downloading sources, parsing entries, deduplicating, filtering, enriching, storing, and exposing them.
2. Health verification: running reachability checks and tunnel tests, maintaining lifecycle states, and updating recent results.

```mermaid
flowchart TD
    Start([Operator configures sources and profiles]) --> Fetch["Server fetches enabled sources"]
    Fetch --> Parse["Parse transport proxies<br/>into normalized entries"]
    Parse --> Pipeline["Processing pipeline:<br/>filter → drop → rename → geo-enrich<br/>→ health-filter → merge/dedup → sort → encode"]
    Pipeline --> Persist["Persist in SQLite"]
    Persist --> Serve["Serve /src and /sub"]
    Probe["Probe cycle"] --> T1["T1: TCP/TLS reachability"]
    T1 --> T2{"Meow-rs available?"}
    T2 -->|Yes| T2Run["T2: tunnel test through meow-rs"]
    T2 -->|No| Skip["Back off or skip batch lane"]
    T2Run --> UpdateState["Update ProxyStatus and metrics"]
    Skip --> UpdateState
    UpdateState --> Probe
```

**Diagram sources**
- [pipeline.rs:1-20](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L20)
- [fetcher.rs:1-25](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L25)
- [main.rs:1-22](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L22)
- [config.rs:130-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L130-L180)

## Detailed Component Analysis

### Proxies and Transport Formats
A proxy in Fumox is not just a URL string; it is a normalized tuple containing a scheme, display name, address, credential, ordered parameters, optional raw path, and original line metadata. The scheme is intentionally separate from subscription formats: it represents the transport layer the client must understand when forwarding traffic.

The recognized transport schemes include:
- `vless`, `vmess`, `trojan`, `ss`, `hysteria2`, `tuic`, `mieru`, `socks5`, `naive`, `snell`, `anytls`.

Some important behavioral facts about these schemes are defined directly in the shared model:
- Aliases are accepted and serialized canonically so URIs, YAML, JSON, and stored values agree.
- `tuic` and `mieru` are UDP-only schemes without T2 support in Fumox’s current pipeline; their health state remains `unknown` while still passing health filters.
- Unknown or invalid schemes are rejected during parsing instead of being passed silently forward.

| Scheme | Transport meaning | Notes for Fumox |
|---|---|---|
| `vless` | Modern VLESS transport, optionally wrapped in TLS/REALITY | Support varies between subscription output formats |
| `vmess` | Legacy-but-widespread VMess protocol | Shares cipher, alter-ID, and TLS parameter normalization |
| `trojan` | Trojan transport over TLS | TLS-by-definition semantics are modeled explicitly |
| `ss` | Shadowsocks (`method:password` credential) | Default cipher fallback is applied when methods are missing |
| `hysteria2` | UDP-oriented modern protocol | Usually probeable but may require different downstream handling |
| `tuic` | UDP-only protocol | Not probeable with the current T1/T2 pipeline |
| `mieru` | UDP-only proxy | Not probeable with the current T1/T2 pipeline |
| `socks5` | SOCKS5 proxy | Supported everywhere; no authentication requirement can mean empty credentials |
| `naive` | NaïveProxy over HTTP(S)/QUIC | Supported as a transport scheme; not represented by both structured subscription formats |
| `snell` | Obfuscated TCP proxy | Supported natively in some newer tooling |
| `anytls` | TLS-shaped padding transport | Has explicit native support |

**Section sources**
- [models.rs:13-115](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L13-L115)
- [clash.rs:1-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs#L1-L55)
- [singbox.rs:1-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs#L1-L55)

#### Subscription Output Formats
Output formats describe the whole document delivered by a profile endpoint:

| Output format | Document kind | Characteristics |
|---|---|---|
| `uri_list` | Plain list of subscription URIs | Every supported transport scheme can be emitted |
| `base64` | Base64-encoded text | Used to wrap other textual payloads |
| `clash` | Clash/Mihomo YAML proxies list | Structured field mapping follows mihomi proxy schema; supports more transport schemes than sing-box |
| `sing_box` | sing-box JSON outbounds array | Strict outbound type mapping; leaves out schemes with no sing-box counterpart |

Unrepresentable entries are not silently dropped. Structured formats count them, log them, and report the skipped number in the response so subscribers can tell whether fewer items mean “not configured” rather than “transport unsupported.”

```mermaid
classDiagram
    class ProxyEntry {
        +scheme: Scheme
        +name: String
        +host: String
        +port: u16
        +credential: String
        +params: Vec~Param~
        +raw_path: String
        +raw_line: String
        +fingerprint() String
    }

    class FormatKind {
        <<interface>>
        +skip(entry): bool
        +encode(entry): Option<Value>
    }

    class ClashOutput
    class SingBoxOutput
    class UriListOutput
    class Base64Output

    ProxyEntry --> FormatKind : "encoded by"
    ClashOutput ..|> FormatKind
    SingBoxOutput ..|> FormatKind
    UriListOutput ..|> FormatKind
    Base64Output ..|> FormatKind
```

**Diagram sources**
- [models.rs:260-430](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L260-L430)
- [formats/mod.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L120)
- [clash.rs:18-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs#L18-L55)
- [singbox.rs:18-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs#L18-L55)

**Section sources**
- [formats/mod.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L200)
- [clash.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/clash.rs#L1-L60)
- [singbox.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/singbox.rs#L1-L80)

### Sources versus Profiles
A **source** answers these questions:
- Where is the aggregated list?
- Is it plain text, base64, or auto-detected?
- Should it be interpreted as a URI list, Clash YAML, or sing-box JSON?
- Which transport schemes should be kept?
- What processing rules apply specifically to entries coming from this source?
- Are extra headers required to access it?
- Does fetching prefer IPv4, IPv6, or dual-stack resolution?
- When was it last refreshed, and did the last refresh fail?

A **profile** answers these questions:
- Which sources contribute to this subscription?
- What output format does `/sub` return?
- Which pipeline overrides should apply on top of per-source rules?
- Which country codes may appear in the resulting list?
- Should entries with no determined country be included when country filtering is active?
- Is the profile enabled?

Conceptually:
- Sources are inputs.
- Profiles are outputs.
- Processing pipelines sit between them, transforming normalized entries before they are persisted or encoded.

```mermaid
flowchart LR
    ExternalFeed["External subscription/feed"] --> Source["Source"]
    Source --> Parsed["Parsed ProxyEntry"]
    Parsed --> SourcePipeline["Per-source pipeline"]
    SourcePipeline --> Enriched["Enriched entry"]
    Enriched --> Profile["Profile"]
    Profile --> Final["Final encoded subscription"]
```

**Diagram sources**
- [models.rs:520-980](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L520-L980)
- [pipeline.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L60)

**Section sources**
- [models.rs:520-980](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L520-L980)
- [repo/sources.rs:1-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L140)
- [pipeline.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L120)

### Health States and Verification Pipelines
A proxy’s health state is not merely “reachable” or “unreachable.” It reflects staged evidence collected over time.

| State | Meaning | Primary decision trigger |
|---|---|---|
| `unknown` | Not yet checked, reset manually, or never proven viable | Fresh ingest, manual reset, or absence of successful T2 verification |
| `alive` | T1 succeeded but there is no fresh verified tunnel | Successful TCP/TLS handshake without a confirmed T2 |
| `ready` | Alive plus the latest T2 tunnel check succeeded | Confirmed end-to-end tunnel capability |
| `quarantine` | Repeated failures scheduled for delayed revival | Fail ladder after repeated unsuccessful checks |
| `removed` | Terminal; removed from service | Probe lifecycles, retention, or admin action |

There are two distinct verification stages:

```mermaid
sequenceDiagram
    participant Scheduler as "Scheduler"
    participant Probe as "fumox-probe"
    participant DB as "SQLite"
    participant Dial as "TCP/TLS dialer"
    participant Meow as "meow-rs"

    Scheduler->>Probe: Start probe cycle
    Probe->>DB: Load queue and quarantine dues
    Probe->>Dial: T1 connect / TLS handshake
    Dial-->>Probe: Success or failure
    alt Success
        Probe->>DB: Update alive-ready candidates
    else Failure
        Probe->>DB: Charge failure count
    end
    Probe->>DB: Select T2 candidates
    Probe->>Meow: Run tunnel delay/throughput test
    Meow-->>Probe: Result, errors, traces
    Probe->>DB: Write T2 results and update status
    Note over Probe,DB: Quarantine and backoff are managed across restarts
```

**Diagram sources**
- [main.rs:1-22](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L22)
- [config.rs:430-503](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L430-L503)
- [models.rs:145-188](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L145-L188)

Key concepts:
- **T1** verifies connectivity using TCP and TLS.
- **T2** uses meow-rs to verify the proxy tunnel itself, including delay, bandwidth tracing, and optional network measurements.
- Some transports (`tuic`, `mieru`) cannot be probed through the current pipeline and remain `unknown`.
- The probe is designed to be restart-safe: schedules, failure counts, quarantine dates, and queue state persist in SQLite.

**Section sources**
- [models.rs:145-188](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L145-L188)
- [main.rs:1-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L180)

### Processing Pipelines
A pipeline is a typed processing configuration that transforms raw, normalized proxy entries. Its order matters deliberately. The documented step sequence is:

1. Parse.
2. Filter.
3. Drop.
4. Rename.
5. Geo-enrich.
6. Health filter.
7. Merge and deduplicate.
8. Sort.
9. Encode.

Filtering rules let operators keep or exclude subsets based on:
- Protocol allowlists.
- AS numbers and egress ASNs.
- Cloudflare datacenter codes, egress countries, warp state, and geographic locations.
- Insecure TLS behavior via a deny-insecure default.

Drop rules are stricter: a matching proxy is discarded early and is never stored, whereas an exclusion filter hides it only from output while preserving it for inspection.

Rename steps rewrite names, hosts, ports, or first-matching parameters using regular expressions.

Geo-enrichment is the bridge between transport configuration and human-readable or policy-driven output. It converts a host into resolved IP facts, then applies a template incorporating country, city, ASN, organization, speed, and trace-derived fields.

```mermaid
flowchart TD
    Entry["Normalized ProxyEntry"] --> Filter["Protocol/AS/ASN/trace filters"]
    Filter --> Drop["Discard matches before storage"]
    Drop --> Rename["Regex-based name/host/port/param rewriting"]
    Rename --> Geo["Resolve host → IP → MaxMind facts"]
    Geo --> Health["Exclude unhealthy states per profile"]
    Health --> Merge["Merge and deduplicate by fingerprint"]
    Merge --> Sort["Sort per configured rule"]
    Sort --> Encode["Write to target subscription format"]
```

**Diagram sources**
- [pipeline.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L120)
- [geo.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L120)

**Section sources**
- [pipeline.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L200)

### Source Ingestion Scheduling and Fetching
Ingestion is not a simple pull; it is a governed operation:
- Sources are fetched according to their enabled state and cache TTL.
- The fetcher enforces SSRF protection, URL length limits, redirect limits, size caps, retries with exponential backoff, and wall-clock budgets.
- Errors are classified into a controlled vocabulary rather than leaking implementation details.
- An ingest policy determines whether removals caused by upstream churn retire proxies or preserve them based on probe verdicts.

```mermaid
flowchart TD
    Schedule["Scheduled refresh"] --> Vet["SSRF URL validation"]
    Vet --> Fetch["HTTP GET with retries"]
    Fetch --> SizeCheck{"Response within size cap?"}
    SizeCheck -->|No| FailLarge["Classify as oversized server error"]
    SizeCheck -->|Yes| Classify["Classify by HTTP/network outcome"]
    Classify --> Result["Store log and source last_error"]
    Result --> IngestPolicy{"Ingest policy"}
    IngestPolicy --> KeepAlive["Keep live tiers"]
    IngestPolicy --> Retire["Retire vanished proxies if rules allow"]
```

**Diagram sources**
- [fetcher.rs:1-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L160)
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)

**Section sources**
- [fetcher.rs:1-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L160)
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)

### Geo Enrichment
Geo enrichment adds geolocation and provider context without changing the underlying transport configuration. The enrichment pipeline resolves a host name to an IP using SSRF-aware DNS, looks up the IP in one or more MaxMind databases, and produces structured facts:
- Country code and English name.
- City name.
- ASN and AS organization.
- Optional trace information, including egress country and ASN derived from probe-measured traces.

These facts can:
- Render into richer display names through a configurable template.
- Be used by pipeline filters to retain or hide proxies by location, ASN, or trace characteristics.
- Support profile country allowlists.

```mermaid
flowchart TD
    Host["Host name from ProxyEntry"] --> Resolve["DNS lookup through SSRF resolver"]
    Resolve --> IP["Vetted IP address"]
    IP --> Lookup["MaxMind geo lookup"]
    Lookup --> Facts["Country, city, ASN, org"]
    Facts --> Template["Apply geo template"]
    Template --> EntryName["Updated ProxyEntry name"]
```

**Diagram sources**
- [geo.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L120)

**Section sources**
- [geo.rs:1-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/geo.rs#L1-L200)

## Dependency Analysis
The components are arranged so that high-level services reuse stable core abstractions:

```mermaid
graph LR
    Config["AppConfig / SectionConfigs"] --> Core["fumox-core"]
    Models["ProxyEntry / Source / Profile / Scheme"] --> Core
    Parser["Parsers and format handlers"] --> Server["fumox-server"]
    Pipeline["PipelineConfig / CompiledPipeline"] --> Server
    Fetcher["Fetcher / FetchFailure"] --> Server
    Repo["Repository mappings"] --> Server
    Geo["Geo resolver"] --> Server
    ProbeDaemon["Probe main loop"] --> ProbeCore["Probe modules"]
    Server --> Database["SQLite"]
    ProbeCore --> Database
    ProbeCore --> Meow["meow-rs REST API"]
```

**Diagram sources**
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [config.rs:40-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L40-L120)
- [fetcher.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L60)
- [pipeline.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/pipeline.rs#L1-L60)
- [main.rs:1-80](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L1-L80)

Key dependency relationships:
- `fumox-server` depends on `fumox-core` models, configuration, parsing, geolocation, repository layers, and pipeline logic.
- `fumox-probe` depends on `fumox-core` domain types, repository tables, and configuration; it controls meow-rs externally through its process interface.
- Output encoders depend on shared parameter readers so URI fingerprints, Clash YAML, and sing-box JSON remain consistent.
- Configuration validation centralizes safety checks such as DNS timeouts, backoff bounds, rate limits, SSRF constraints, and queue drain capacity.

**Section sources**
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [config.rs:120-220](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/config.rs#L120-L220)
- [formats/mod.rs:1-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L1-L120)

## Performance Considerations
Several architectural choices make Fumox suitable for large aggregated lists:
- Deduplication is keyed by a stable fingerprint, not display names, so duplicates with different labels are merged.
- Name collisions are detected in O(n) amortized work using hash sets and maps, avoiding quadratic suffix generation for duplicate names.
- Geo lookups share an in-process reader for `.mmdb` files and cap concurrency during bulk host resolutions.
- Fetchers have fixed retry caps, maximum backoff, per-request budgets, connection/concurrency limits, and response-size ceilings.
- Probe scheduling limits how many proxies are checked per cycle, balancing freshness against sustained workload.

Operational tuning typically involves:
- `[fetch].max_concurrency`, `[fetch].max_retries`, and timeout settings when sources are slow or unreliable.
- `[ingest.refresh_check_limit]`, `[probe.sample_size]`, and `[probe.cycle_interval_secs]` when health state backlogs grow.
- `[geo.cache_ttl_secs]` and database size when many distinct hostnames appear in feeds.
- Output-format selection when downstream tools need only a subset of supported transports.

[No sources needed since this section provides general operational guidance derived from referenced components]

## Troubleshooting Guide
Common problem areas and their conceptual diagnostics:

| Symptom | Likely conceptual cause | Diagnostic direction |
|---|---|---|
| Source returns nothing | Protocol allowlist too strict, wrong input format, malformed payload, or dropped by pipeline | Check `sources.encoding`, `input_format`, `protocols`, and pipeline `drop`/`filter` rules |
| Subscriptions are shorter than expected | Output format cannot represent some transport schemes | Inspect skipped counts for Clash/sing-box outputs and compare with `Scheme` set |
| Proxies stay `unknown` | No T1 success or no successful T2; scheme such as `tuic`/`mieru` has no T2 support | Inspect probe schedule, `[probe]` settings, and scheme probeability |
| Proxies repeatedly flip to quarantine | Repeated T2 failures exceeding configured failure limit | Review `[probe.fail_limit]`, meow-rs availability, and tunnel endpoints |
| Source fetch fails periodically | Temporary server error or transient network issue | Inspect `last_error`, `error_class`, retry classification, and fetch logs |
| Names repeat in output | Multiple sources or transformations produce identical display names | Check rename rules and note that duplicate names receive sequential suffixes |
| Geo names are incomplete or absent | Missing `.mmdb` file, unresolved hostname, or blocked IP | Check geo configuration and enrichment flow rather than treating it as fatal |

**Section sources**
- [fetcher.rs:60-160](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L60-L160)
- [formats/mod.rs:30-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/formats/mod.rs#L30-L60)
- [main.rs:80-180](https://github.com/viktor45/fumox/blob/main/crates/fumox-probe/src/main.rs#L80-L180)
- [ingest.rs:1-71](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/ingest.rs#L1-L71)

## Conclusion
Fumox’s core ideas separate concerns cleanly:
- **Transport protocols** are normalized into `ProxyEntry` records described by `Scheme`.
- **Sources** define where those records originate and how to interpret each feed.
- **Profiles** define how those records are combined, filtered, enriched, and serialized into subscription formats.
- **Health states** track staged evidence through T1 and T2 verification rather than a single binary success/failure.
- **Pipelines** provide typed, validated transformations that protect storage integrity while letting operators customize visibility and presentation.
- **Geolocation** enriches proxies with meaningful identity information useful for display, filtering, and diagnosis.

Understanding this division makes it easier to diagnose why a proxy appears (or disappears), why it has a particular status, why an output contains fewer entries than expected, and which configuration area needs adjustment: source, profile, pipeline, probe, or format.