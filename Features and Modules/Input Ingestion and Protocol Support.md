# Input Ingestion and Protocol Support

<cite>
**Referenced Files in This Document**
- [ingest.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs)
- [fetcher.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs)
- [sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs)
- [parsers/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs)
- [parsers/uri.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs)
- [parsers/ss.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs)
- [parsers/vmess.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs)
- [parsers/clash.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs)
- [parsers/singbox.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs)
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [repo/proxies.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs)
- [repo/sources.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs)
- [repo/fetch_log.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs)
- [error.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/error.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Supported Formats and Protocols](#supported-formats-and-protocols)
7. [Per-Source Headers, Access Tokens, and Security](#per-source-headers-access-tokens-and-security)
8. [Retry and Backoff Behavior](#retry-and-backoff-behavior)
9. [Validation and Persistence](#validation-and-persistence)
10. [Error Diagnosis Guide](#error-diagnosis-guide)
11. [Conclusion](#conclusion)

## Introduction

Fumox aggregates proxy entries from external subscription sources, normalizes them into a unified record shape, validates them, and persists them so that clients can consume clean output. An ingestion run is end-to-end: it fetches one configured source over HTTP(S), decodes it into text, detects the input format, parses every item into `ProxyEntry` records, applies filters such as the protocol allowlist and pipeline drop rules, reconciles those records with existing database rows, and writes both results and diagnostics to persistent storage.

The most important design principle is **log-and-skip**: an unparseable line, a recognized-but-dropped line, or a rejected payload never panics Fumox. Each failure is classified, counted, and visible through fetch logs and source diagnostics so operators can locate the offending feed without losing healthy proxies.

## Project Structure

The ingestion pipeline spans two crates:

| Area | Responsibility | Key files |
|---|---|---|
| Server-side ingest orchestration | Decides whether to fetch, calls the HTTP client, classifies errors, then triggers persistence and journaling | `crates/fumox-server/src/ingest.rs` |
| HTTP transport | SSRF-safe host vetting, redirect handling, retry/backoff, body size limit, per-source header injection | `crates/fumox-server/src/fetcher.rs` |
| Format parsing | Converts each supported wire format into normalized `ProxyEntry` records | `crates/fumox-core/src/parsers/*` |
| Domain model | Defines the schema-independent `Scheme`, `ProxyEntry`, `Param`, status set, and error taxonomy | `crates/fumox-core/src/models.rs` |
| Persistence layer | Source metadata access, proxy upsert/reconciliation, fetch-log writing | `crates/fumox-core/src/repo/{sources,proxies,fetch_log}.rs` |
| Admin panel configuration | Source creation/edit UI, field validation, URL/header/token masking, refresh button | `crates/fumox-server/src/admin/handlers/sources.rs` |

```mermaid
flowchart TB
    Operator["Operator creates or refreshes a source"] --> Ingest["Server ingest orchestrator<br/>ingest_source()"]
    Ingest --> Freshness{"Fresh since last<br/>successful fetch?"}
    Freshness -->|Yes| Cached["Return cached<br/>freshness result"]
    Freshness -->|No| Fetcher["Fetcher::fetch()<br/>SSRF + retries + caps"]
    Fetcher --> Decode["Decode to string by Encoding"]
    Decode --> Detect["Auto-detect input format"]
    Detect --> Parse["Parse → ProxyEntry list"]
    Parse --> Filter["Protocol allowlist<br/>pipeline drop rules"]
    Filter --> Reconcile["Repository reconcile<br/>upsert + links"]
    Reconcile --> Journal["Write fetch_log<br/>+ source timestamp"]
    Journal --> Outcome["IngestOutcome returned<br/>to scheduler/admin"]
```

**Diagram sources**
- [ingest.rs:77-112](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L77-L112)
- [fetcher.rs:316-408](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L316-L408)
- [parsers/mod.rs:121-168](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L121-L168)
- [repo/proxies.rs:254-306](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L254-L306)
- [repo/fetch_log.rs:25-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L25-L60)

**Section sources**
- [ingest.rs:1-17](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L1-L17)
- [fetcher.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L35)

## Core Components

### `ProxyEntry`: Normalized Record Shape

Every parser, regardless of its source format, must produce a `ProxyEntry`. This is the canonical intermediate representation; neither Clash YAML nor sing-box JSON is persisted directly. Instead, their fields are mapped onto the same vocabulary: scheme, display name, host, port, credential, and a parameter map.

```mermaid
classDiagram
    class ProxyEntry {
        +scheme: Scheme
        +name: String
        +host: String
        +port: u16
        +credential: String
        +params: Vec<Param>
        +raw_path: String
        +raw_line: Option<String>
        +canonical: Option<String>
        +fingerprint() String
        +known_params_json() json
        +unknown_params_json() json
    }

    class Param {
        +key: String
        +value: String
        +known: bool
        +bare: bool
    }

    class Scheme {
        +Vless
        +Vmess
        +Trojan
        +Ss
        +Hysteria2
        +Tuic
        +Mieru
        +Socks5
        +Naive
        +Snell
        +AnyTls
        +is_probeable() bool
    }

    ProxyEntry --> Scheme : "identifies"
    ProxyEntry --> Param : "contains"
```

**Diagram sources**
- [models.rs:11-77](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L11-L77)
- [parsers/mod.rs:24-55](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L24-L55)

Key characteristics:

| Field | Meaning | Examples |
|---|---|---|
| `scheme` | Canonical protocol identity | `vless`, `vmess`, `trojan`, `ss`, `hysteria2`, `tuic`, `mieru`, `socks5`, `naive`, `snell`, `anytls` |
| `name` | Display label | Fragment text of URI lines, Clash `name`, sing-box outbound `tag` |
| `host` | Target address (normalized for IPs and IPv6 literals) | `127.0.0.1`, `[2001:db8::1]`, `proxy.example.com` |
| `port` | TCP port | Usually 443 or 8443; shadowsocks defaults depend on cipher |
| `credential` | Authentication material | Password, UUID, `method:password`, or empty for unauthenticated `socks5` |
| `params` | Typed and unknown key/value pairs | `sni`, `fp`, `insecure`, or unrecognized upstream parameters kept unchanged |
| `raw_line` | Original subscription line used only by URI-format entries | Useful diagnostic data; secret-bearing values are intentionally preserved here |

**Section sources**
- [models.rs:11-77](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L11-L77)

### Ingest Orchestrator

`ingest_source` performs one complete source refresh. It has three main phases:

1. **Freshness check**: if `force` is false and `last_fetched_at` plus `cache_ttl_seconds` is still fresh, the function returns immediately without network work.
2. **Fetch and journal**: the fetch half tries once (possibly with internal retries). Network failures, server errors, oversized responses, and malformed payloads each become a journal row and a specific `IngestOutcome`.
3. **Reconcile and journal**: after successful parsing, entries are merged with existing rows, dead links are removed, timestamps are updated, and a successful journal row is written only after reconciliation succeeds.

There are four outcomes:

| Outcome | Meaning | When it appears |
|---|---|---|
| `Ok` | Source fetched and reconciled successfully | Healthy parse + stored result |
| `FetchFailed` | Network, SSRF block, unsupported scheme, redirect limit, timeout, oversized URL, or response too large | Failure already journaled under `FetchFailure` |
| `ParseFailed` | HTTP success but decoded content did not match any supported format | Soft failure, no panic |
| `StorageFailed` | Parsing succeeded but the repository refused to store the payload | Database constraint or migration mismatch |

**Section sources**
- [ingest.rs:77-173](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L77-L173)

### Fetcher

`Fetcher::fetch` is responsible for all network operations. It is deliberately security-first:

- Only `http` and `https` are accepted.
- The host is resolved and vetted against an SSRF policy before connecting.
- Redirects are followed manually so every hop is re-validated.
- The vetted IP address is pinned into the HTTP client, closing the DNS rebinding window between checking and connecting.
- Environment proxy settings (`no_proxy`) are disabled so they cannot bypass vetting.
- Per-source headers are sent only while the connection remains on the configured origin.
- A hard wall-clock budget covers the initial attempt, every retry, and every backoff delay.

| Setting / Constant | Purpose |
|---|---|
| `MAX_URL_LEN = 2048` | Rejects extremely long URLs including redirected chains |
| `MAX_REDIRECTS = 5` | Stops redirect loops |
| `MAX_RETRIES = 16` | Hard ceiling over configured retries |
| `MAX_RETRY_BACKOFF = 60s` | Hard ceiling on exponential backoff |
| `MAX_FETCH_BUDGET = 180s` | Total wall-clock budget per fetch |

Successful response bodies are streamed and truncated at the configured `max_response_bytes`; this also protects against decompression bombs.

**Section sources**
- [fetcher.rs:1-35](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L1-L35)
- [fetcher.rs:245-408](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L245-L408)

## Architecture Overview

At runtime, ingestion is driven either by the scheduler or the admin panel:

```mermaid
sequenceDiagram
    participant Scheduler as "Scheduler / Admin"
    participant Ingest as "ingest_source"
    participant Fetcher as "Fetcher::fetch"
    participant Parser as "parsers.detect + parsers.parse_line"
    participant Repo as "reconcile_source"
    participant DB as "SQLite"
    participant Log as "fetch_log"

    Scheduler->>Ingest: "refresh(source, force)"
    Ingest->>Ingest: "source_is_fresh()"
    alt Fresh
        Ingest-->>Scheduler: "Ok (cached)"
    else Stale
        Ingest->>Fetcher: "fetch(url, headers, ip_family)"
        Fetcher-->>Ingest: "FetchedPayload or FetchFailure"
        alt Network/server error
            Ingest->>Log: "journal_failure(error_class, duration_ms)"
            Ingest-->>Scheduler: "FetchFailed"
        else Parse failure
            Ingest->>Log: "journal_parse_failure(payload, message)"
            Ingest-->>Scheduler: "ParseFailed"
        else Success
            Ingest->>Parser: "detect + normalize"
            Parser-->>Ingest: "[ProxyEntry]"
            Ingest->>Repo: "reconcile_source(id, entries, policy)"
            Repo->>DB: "UPSERT + link sweep"
            Repo-->>Ingest: "stats"
            Ingest->>Log: "journal_success(proxies_found)"
            Ingest-->>Scheduler: "Ok(stats)"
        end
    end
```

**Diagram sources**
- [ingest.rs:77-219](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/ingest.rs#L77-L219)
- [fetcher.rs:316-589](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L316-L589)
- [parsers/mod.rs:121-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L121-L200)
- [repo/proxies.rs:254-306](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L254-L306)
- [repo/fetch_log.rs:25-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L25-L60)

## Detailed Component Analysis

### Auto-Detection

The parser layer distinguishes three broad categories:

1. **URI-list subscription**: one proxy per line, beginning with a recognized scheme.
2. **Clash/Mihomo YAML**: structured document under the top-level `proxies:` key.
3. **Sing-box / Xray JSON**: root object or array containing an `outbounds` array.
4. **Base64-encoded payload**: any bytes decoded into either Clash YAML or sing-box JSON.

A base64 blob is detected before generic URI-line parsing: after decoding, the text is attempted as structured JSON first, then as YAML. If either succeeds, the corresponding structured parser handles it; otherwise, it falls back to line-by-line scanning.

```mermaid
flowchart TD
    Raw["Raw HTTP body"] --> TryBase64["Try base64 decode"]
    TryBase64 --> DecodeOk{"Decoded?"}
    DecodeOk -->|No| ReadMode["Read text using source Encoding"]
    DecodeOk -->|Yes| TryJSON["Try sing-box JSON"]
    TryJSON --> JsonOk{"JSON ok?"}
    JsonOk -->|Yes| SingBox["Parse sing-box JSON"]
    JsonOk -->|No| TryYAML["Try Clash YAML"]
    TryYAML --> YamlOk{"YAML ok?"}
    YamlOk -->|Yes| Clash["Parse Clash YAML"]
    YamlOk -->|No| UriLines["Scan line by line"]
    ReadMode --> DetectType{"Structured vs line-oriented?"}
    DetectType -->|Structured| ClashOrSingBox["Dispatch to Clash or sing-box parser"]
    DetectType -->|Line-oriented| UriLines
    UriLines --> LineResult["Each line → ProxyEntry or Unrecognized"]
```

**Diagram sources**
- [parsers/mod.rs:34-66](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L34-L66)
- [parsers/mod.rs:121-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L121-L200)
- [parsers/clash.rs:224-275](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L224-L275)
- [parsers/singbox.rs:128-169](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L128-L169)

**Section sources**
- [parsers/mod.rs:121-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L121-L200)

### Line-Oriented URI Schemes

For line-oriented formats, every non-comment line is scanned for `scheme://`. Supported schemes include:

| Scheme | Parsed by | Credential required? | Notes |
|---|---|---:|---|
| `vless` | Shared URI spec | Yes | Supports flow, reality, ALPN, congestion control, and packet encoding |
| `vmess` | Dedicated JSON-in-base64 parser | Yes | Base64 payload is a relaxed JSON mapping |
| `trojan` | Shared URI spec | Yes | Supports TLS knobs and transport options |
| `ss` | Dedicated Shadowsocks parser | Yes | Two legacy forms, semantic round-trip |
| `hysteria2` | Shared URI spec | Yes | Supports obfuscation password, bandwidth hints, and pinning |
| `tuic` | Shared URI spec | Yes | UDP-only; stays `unknown` in probe state |
| `mieru` | Shared URI spec | Yes | UDP-only; stays `unknown` in probe state |
| `socks5` | Shared URI spec | No | Unauthenticated socks5 exists in wild feeds |
| `snell` | Shared URI spec | Yes | Obfuscated TCP proxy with version and OBFS options |
| `anytls` | Shared URI spec | Yes | TLS-shaped protocol supporting common TLS parameters |
| `naive` | Synthetic prefix `naive+https://` or `naive+quic://` | Yes | Transport is part of scheme identity, not emitted as a query parameter |

Unrecognized schemes and lines without `://` are counted as `Unrecognized`, not fatal. A deliberately excluded `happ://` scheme produces `Discarded`.

**Section sources**
- [parsers/uri.rs:34-140](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L34-L140)
- [parsers/uri.rs:180-251](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L180-L251)
- [parsers/mod.rs:121-168](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L121-L168)

### Shadowsocks Parser

Shadowsocks supports two real-world families of lines:

1. **SIP002**: `ss://base64(method:password)@host:port[/path]?query#fragment`
2. **Legacy**: `ss://base64(method:password@host:port)`

The SIP002 userinfo can be:

- Standard base64 of `method:password`
- URL-safe base64 (lenient decoder)
- Plaintext percent-encoded form, accepted when it contains `:`

The legacy form encodes the entire `method:password@host:port` tuple.

Output serialization uses SIP002 standard base64 without padding. Note that this is a **semantic round-trip**, not byte-for-byte: the canonical credential (`cipher:password`) may differ from how the original producer encoded its base64 blob.

**Section sources**
- [parsers/ss.rs:1-124](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L1-L124)
- [parsers/ss.rs:187-259](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L187-L259)

### vmess Parser

`vmess` lines carry base64-encoded JSON where:

- `add` maps to host
- `port` maps to port (string or number)
- `id` maps to credential
- `ps` maps to display name
- Every other field becomes a typed parameter

Values are converted to strings, unknown JSON fields are passed through, base64 decoding tolerates missing padding, and base64 alphabets accept both standard and URL-safe variants. Serialization emits unpadded standard base64 with known fields in a stable order, giving a semantic round-trip contract.

Common invalidations:

- Empty base64 payload
- Not valid base64
- Not valid JSON
- Not a JSON object
- Empty host
- Host, credential, name, or parameters exceed safe lengths
- Parameter values contain newline characters

**Section sources**
- [parsers/vmess.rs:1-34](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L1-L34)
- [parsers/vmess.rs:56-158](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L56-L158)

### Clash/Mihomo YAML

Clash subscriptions expose a top-level structure with a `proxies:` sequence. Fumox ignores proxy groups, routing rules, and other unrelated keys by deserializing only the minimal shape required:

```text
proxies:
  - type: ss
    name: ...
    server: ...
    port: ...
```

Supported types: `ss`, `trojan`, `vmess`, `hysteria2`, `vless`, `socks5`, `snell`, `anytls`. Items of another type are skipped and counted as unsupported.

Important Clash-specific normalization:

- Shadowsocks without an explicit cipher is canonicalized to `DEFAULT_SS_CIPHER:password` so duplicate nodes across formats merge reliably.
- A single required field can join multiple colon-separated parts in positional credential construction (e.g., `cipher:password`).
- YAML anchors/aliases are explicitly rejected because repeated alias expansion causes quadratic memory growth.
- Entries have no original subscription line; serialized output falls back to canonical URIs.

**Section sources**
- [parsers/clash.rs:1-53](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L1-L53)
- [parsers/clash.rs:224-335](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L224-L335)

### Sing-box / Xray JSON

Sing-box native outbounds use `type`, `server`, and `server_port`. The Xray/v2ray-core “vnext” dialect uses `protocol` and nested endpoint structures. Both share the `outbounds` key.

The sing-box parser also accepts a bare array of config objects, matching the v2rayN share format. For every supported outbound:

- Control-plane kinds (`direct`, `block`, `dns`, `selector`, `urltest`, `freedom`, `blackhole`, `loopback`) are skipped.
- Recognized proxy protocols without a `ProxyEntry` representation are counted as unsupported.
- Per-user credentials are expanded into separate entries.
- Unknown identity-relevant fields pass through as parameters.
- Client-only knobs are dropped.
- All output goes through counts and summaries rather than per-element logging of sensitive endpoints.

**Section sources**
- [parsers/singbox.rs:1-58](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L1-L58)
- [parsers/singbox.rs:104-179](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L104-L179)

## Supported Formats and Protocols

### Input Formats

| Input format | Where selected | How it behaves |
|---|---|---|
| `auto` | Admin source editor | First try JSON, then YAML, then URI lines |
| `clash` | Admin source editor | Treat body as Clash/Mihomo YAML; reject aliases |
| `singbox` | Admin source editor | Treat body as sing-box/Xray JSON |
| `ss_lines` | Legacy value, generally equivalent to URI-list scanning | Lines starting with `ss://` or legacy SS text |
| `vmess_lines` | Legacy value | Lines starting with `vmess://` |
| `plain_lines` | Generic URI-line scanner | Each recognized URI scheme becomes one entry |

When a source declares `encoding`, Fumox attempts base64 decoding first. If the decoded bytes form valid JSON or YAML, the appropriate structured parser runs. Otherwise, the raw text is treated as a line-oriented list.

### Protocol Coverage Matrix

| Protocol | URI scheme | Clash YAML type | Sing-box type(s) | Probeable | Notes |
|---|---:|---:|---:|---:|---|
| vless | Yes | `vless` | Yes | Yes | Reality, flow, ALPN, H2/gRPC/wss options |
| vmess | Yes | `vmess` | Yes | Yes | JSON payload inside base64; semantic round-trip |
| trojan | Yes | `trojan` | Yes | Yes | Common TLS and WebSocket options |
| shadowsocks | `ss` | `ss` | Yes | Yes | SIP002 and legacy bases; cipher normalization |
| hysteria2 | Yes | `hysteria2` | Yes | Yes | UDP protocol, obfuscation and bandwidth fields |
| tuic | Yes | Not supported in MVP | No direct mapping documented here | No | UDP-only; permanently passes health filter as `unknown` |
| mieru | Yes | Not supported in MVP | No direct mapping documented here | No | UDP-only; permanently passes health filter as `unknown` |
| socks5 | Yes | `socks5` | Yes | Yes | Optional username/password |
| naive | Synthetic `naive+https://` / `naive+quic://` | Not supported in MVP | Not supported in MVP | Depends on underlying transport | Transport is synthesized from scheme identity |
| snell | Yes | `snell` | Not supported in MVP | Yes | TCP with OBFS/mode/version |
| anytls | Yes | `anytls` | Not supported in MVP | Yes | TLS-shaped protocol |

The `Scheme` enum and its alias table are the authoritative registry for protocol names used throughout the system, database, and UI.

**Section sources**
- [models.rs:11-77](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L11-L77)
- [parsers/uri.rs:34-251](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L34-L251)
- [parsers/clash.rs:72-176](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L72-L176)

### Concrete Source Format Examples

Below are representative examples showing how providers commonly express each supported protocol. You do not need to paste these into the repository; they illustrate the expected input shapes that Fumox recognizes during ingestion.

#### `vless://`

```
vless://UUID@proxy.example.com:443?security=tls&encryption=none&type=h2&host=cdn.example.com&path=/resource&sni=cdn.example.com&fp=random&alpn=http/1.1,https/1.1&flow=xrll&pbk=PUBLIC_KEY&sid=SID&spx=SUFFIX#My VLESS node
```

Key expectations:

- Host can be IPv4, IPv6 literal, or hostname.
- TLS-related parameters such as `sni`, `fp`, `alpn`, `insecure`, and `allowinsecure` are recognized.
- h2 and gRPC service names appear as `path` and `servicename`.
- Reality identity is carried by `pbk`, `sid`, and `spx`.
- `flow` controls optional VLESS extension behavior.

#### `vmess://`

```
vmess://base64(JSON)
```

Inside the base64 payload, the most common fields are:

```json
{
  "v": "2",
  "ps": "VMESS node",
  "add": "example.com",
  "port": "443",
  "id": "UUID",
  "aid": "0",
  "scy": "auto",
  "net": "ws",
  "type": "none",
  "host": "example.com",
  "path": "/ws/path",
  "tls": "tls",
  "sni": "example.com",
  "alpn": "http/1.1",
  "fp": "random",
  "skip-cert-verify": true
}
```

Key expectations:

- The payload must be a JSON object.
- `add`, `port`, `id`, and `ps` are consumed into structured fields.
- Other keys stay as parameters, even when nonstandard.
- Values may appear as numbers or strings; both are accepted.

#### `trojan://`

```
trojan://PASSWORD@proxy.example.com:443?sni=example.com&fp=random&alpn=http/1.1&insecure=false#My Trojan node
```

Key expectations:

- The path after `://` begins with the password, typically ending at `@`.
- Host-port is mandatory.
- TLS, fingerprint, ALPN, and insecure toggles are supported.
- Extra WebSocket and header-type parameters are preserved as unknown keys.

#### `ss://` (Shadowsocks)

```
ss://Y2hhY2hhMjAtaWV0Zi1wb2x5MTMwNTo1Zi1pOG9WcDhVTUo=proxy.example.com:842/?security=none&headerType=none&type=tcp#Shadowsocks Node
```

Key expectations:

- Two forms exist: SIP002 and legacy base64.
- The decoded credential is stored as `method:password`.
- Xray-like extra parameters survive as unknown parameters.
- Name comes from the fragment after `#`.

#### `hysteria2://`

```
hysteria2://PASSWORD@proxy.example.com:443?sni=example.com&alpn=h3,insecure=true&obfs=none#Hy2 Node
```

Key expectations:

- UDP-based protocol with TLS-like identity parameters.
- Supports obfuscation mode, password, ALPN, and bandwidth-related hints.
- Pinning may carry hash information depending on provider implementation.

#### `tuic://`

```
tuic://UUID:PASSWORD@proxy.example.com:443?congestion_control=bbr&sni=example.com&alpn=http/1.1
```

Key expectations:

- Requires authentication.
- Supports congestion control, ALPN, UDP relay mode, SNI, and SNI disablement.
- Always marked unprobeable because there is no T2 support; its lifecycle remains `unknown`.

#### `mieru://`

```
mieru://TOKEN@proxy.example.com:443?sni=example.com
```

Key expectations:

- Token-style credential.
- Supports SNI.
- Like TUIC, it is UDP-only and remains `unknown`.

#### `socks5://`

```
socks5://username:password@proxy.example.com:1080
```

Key expectations:

- Username and password are optional; unauthenticated SOCKS5 lines exist in real feeds.
- No additional query parameters are recognized by the shared spec.

#### `naive`

Naive is represented as `naive+https://` or `naive+quic://`. Its transport suffix determines the synthetic scheme identity; the actual transport name is not emitted as a query parameter.

Example concepts:

```
naive+https://USERNAME:PASSWORD@proxy.example.com:443?sni=example.com
naive+quic://USERNAME:PASSWORD@proxy.example.com:443
```

Key expectations:

- Transport is part of the scheme identity.
- The normalized internal parameter carries the transport only for processing, not for re-emission.

#### `snell://`

```
snell://PSK@proxy.example.com:23333?version=4&obfs=http&obfs-host=edge.cloudflare.com
```

Key expectations:

- PSK is the principal credential.
- Version, mode, OBFS method, OBFS host, reuse flag, and UDP support may appear.
- OBFS on IPv6 may be rejected downstream by the client engine.

#### `anytls://`

```
anytls://PASSWORD@proxy.example.com:443?sni=example.com&alpn=http/1.1&fp=random&insecure=false
```

Key expectations:

- Single password credential.
- Supports common TLS-like parameters.
- May advertise UDP capability.

**Section sources**
- [parsers/uri.rs:34-251](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L34-L251)
- [parsers/ss.rs:1-124](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L1-L124)
- [parsers/vmess.rs:56-158](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L56-L158)

## Per-Source Headers, Access Tokens, and Security

### Per-Source Request Headers

Each source stores an ordered map of request headers. During fetch, these headers are added to the outgoing request. They can include authorization tokens, custom user agents, forwarding identifiers, or site-specific subscription secrets.

The admin panel renders header values masked and preserves them safely by redaction markers: if you submit a form with a masked value, the editor restores the stored header instead of sending the placeholder.

Header validation:

- Keys and values must be present and usable for `key:value` rows.
- Duplicate keys are handled by the handler's form-processing logic.
- Header names/values can be edited as multi-line text.

Headers are only forwarded while the active connection hop belongs to the configured origin. If a redirect jumps to another origin, Fumox does not leak your subscription header to the new domain.

**Admin panel location:** create or edit a source, then configure per-source request headers in the source form.

**Section sources**
- [admin handlers/sources.rs:231-249](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L231-L249)
- [admin handlers/sources.rs:429-486](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L429-L486)
- [fetcher.rs:397-408](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L397-L408)

### Source-Level Access Token

Sources can require an access token for read-only profile consumption endpoints. The token is stored as a cryptographic hash, never in plaintext. In the admin card, the presence of a token is indicated as a protected flag rather than revealing the secret.

Editing semantics:

- An empty field clears the token.
- Leaving the placeholder intact keeps the stored hash.
- Supplying a new value replaces the stored hash.

This means operator-visible tokens and profile-consumption tokens are distinct: source metadata and the `/src` subscription endpoint guard are implemented separately.

**Admin panel location:** source form access-token field, shown alongside URL and header fields.

**Section sources**
- [admin handlers/sources.rs:114-126](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L114-L126)
- [admin handlers/sources.rs:283-315](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L283-L315)
- [repo/sources.rs:134-156](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L134-L156)

### SSRF Protection

Every destination URL is vetted before dialing:

- Only `http` and `https` are allowed.
- The URL must parse.
- The host must be present.
- Every resolved IP is checked against the SSRF policy.
- Loopback, link-local, private-range, and metadata addresses are blocked by default; private addresses can be allowed globally through deployment configuration.
- Each redirect target is parsed, vetted again, and its headers withheld from the new origin.

An SSRF rejection produces a client-class error with status 403 and a clear reason, rather than leaking internal diagnostic information into the response.

```mermaid
flowchart TD
    Url["Configured source URL"] --> Parse["Parse URL and check scheme"]
    Parse --> SchemeOK{"http or https?"}
    SchemeOK -->|No| BlockScheme["Reject: unsupported scheme"]
    SchemeOK -->|Yes| Resolve["Resolve host"]
    Resolve --> Vet["Vet resolved IPs<br/>policy + family"]
    Vet --> PolicyOK{"Allowed?"}
    PolicyOK -->|No| BlockPolicy["Reject: SSRF policy"]
    PolicyOK -->|Yes| PinClient["Pin client to vetted address"]
    PinClient --> Send["Send request"]
```

**Diagram sources**
- [fetcher.rs:470-589](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L470-L589)

**Section sources**
- [fetcher.rs:245-408](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L245-L408)
- [fetcher.rs:470-589](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L470-L589)

## Retry and Backoff Behavior

The fetch loop applies exponential backoff over recoverable failures. The important distinction is between:

| Failure class | Recoverable? | Why |
|---|---:|---|
| `Network` (temporary) | Yes | DNS failure, timeout, transient socket issue |
| `HttpServer` | Yes | Status codes `5xx`, `408`, and `429` indicate temporary server trouble |
| `HttpClient` (with reason) | Generally no | Misconfiguration, SSRF block, redirect abuse, URL-too-long |
| `ResponseTooLarge` | No | Same body will repeat the violation |
| `Network` (permanent) | No | Malformed URL, unsupported scheme, missing host |

### Retry Mechanics

```mermaid
flowchart TD
    Attempt0["Attempt 0"] --> Result{"Recoverable?"}
    Result -->|Yes| Backoff["Backoff(delay)<br/>delay = base × 2^attempt"]
    Backoff --> Budget{"Within budget?"}
    Result -->|No| FinalErr["Fail with attempts"]
    Budget -->|No| BudgetFail["Fail: fetch budget exhausted"]
    Budget -->|Yes| NextAttempt["Next attempt"]
    NextAttempt --> Result
```

**Diagram sources**
- [fetcher.rs:336-408](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L336-L408)

### Important Limits

| Limit | Default / Hard Value | Effect |
|---|---:|---|
| `MAX_RETRIES` | 16 | Maximum configured retries applied by the fetcher |
| `MAX_RETRY_BACKOFF` | 60 seconds | Hard cap on exponential backoff |
| `MAX_FETCH_BUDGET` | 180 seconds | Total wall-clock time covering all retries |
| `MAX_REDIRECTS` | 5 | Maximum redirect hops |
| `MAX_URL_LEN` | 2048 bytes | Reject overly long URLs |
| Response body cap | Configurable | Streams and truncates; prevents decompression bombs |

When a retry fails, the log includes a redacted URL, attempt count, calculated backoff in milliseconds, and the failure cause. Successful responses carry the total number of attempts made.

**Section sources**
- [fetcher.rs:316-408](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/fetcher.rs#L316-L408)

## Validation and Persistence

### Parser-Level Validation

The parser layer enforces several safety guarantees before producing a `ProxyEntry`:

| Validation | Scope | Behavior |
|---|---|---|
| Entry cap | Entire payload | `MAX_ENTRIES = 4096` |
| Line cap | Each line | Oversized lines are skipped |
| UTF-8 boundaries | Diagnostic truncation | Log fields are always valid UTF-8 slices |
| Field length caps | `host`, `name`, `credential`, parameters | Exceeding caps yields `OverCap` |
| Line breaks | Fields that would break wire formats | Classified as `InvalidField` |
| VMSS/BSS/CAP sizes | Parameters and structured payloads | Prevents malicious feeds from allocating excessive memory |
| Clash alias bomb | YAML anchors/aliases | Refused early |
| Sing-box users per endpoint | Xray endpoint arrays | Capped at 16 |
| Known vs unknown parameters | All formats | Unknown keys are preserved safely |

These checks are soft: malformed lines are logged and skipped. Only truly invalid top-level payloads can make the structured parsers fail their root call.

**Section sources**
- [parsers/mod.rs:24-66](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L24-L66)
- [parsers/mod.rs:121-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L121-L200)
- [parsers/vmess.rs:126-158](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L126-L158)
- [parsers/clash.rs:224-237](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L224-L237)
- [parsers/singbox.rs:82-87](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L82-L87)

### Reconciliation and Link Lifetime

After successful parsing and filtering, the repository reconciliation phase runs inside a single transaction. Its responsibilities are:

1. Verify geo-stamp alignment.
2. Look up existing fingerprints.
3. Upsert entries using fingerprint uniqueness.
4. Stamp the current source’s seen-at mark.
5. Optionally retire proxies no longer present (controlled by ingest policy).
6. Delete stale source-link stamps.

Upserts update mutable identity fields but deliberately preserve probe-owned lifecycle state: status, quarantine schedule, and fail count remain owned by the probe side. This allows a proxy whose feed dropped it temporarily to keep running until the probe decides otherwise.

```mermaid
flowchart TD
    Start["Start transaction"] --> Align["Check geo stamp alignment"]
    Align --> Lookup["Lookup existing fingerprints"]
    Lookup --> Upsert["Batch UPSERT by fingerprint"]
    Upsert --> StampLinks["Stamp proxy_source_links seen_at"]
    StampLinks --> AliveLinger{"keep_alive_linger?"}
    AliveLinger -->|Yes| SkipRetire["Skip retire sweep"]
    AliveLinger -->|No| Retire["Retire unlinked proxies"]
    SkipRetire --> SweepLinks["Delete stale links"]
    Retire --> SweepLinks
    SweepLinks --> Commit["Commit transaction"]
```

**Diagram sources**
- [repo/proxies.rs:254-306](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L254-L306)
- [repo/proxies.rs:340-461](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L340-L461)

### Foreign-Source Link Ownership

If two sources advertise the same server, Fumox merges them by fingerprint. To avoid flipping the display name or feed line back and forth, the first writer’s mutable identity wins unless the row has a link to another source. When a foreign link exists, name, parameter sets, raw line, and raw path are protected.

This is why duplicate-looking feeds do not constantly erase each other’s metadata.

**Section sources**
- [repo/proxies.rs:206-247](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L206-L247)
- [repo/proxies.rs:340-461](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L340-L461)

### Persisted Data Model

The persistence schema separates recognized and unknown parameters into two JSON columns. This supports schema evolution while preserving upstream quirks.

| Repository area | Responsibilities |
|---|---|
| Source repository | CRUD for `Source`, headers serialization, access-token hashing, protocol and tag lists |
| Proxy repository | Upsert by fingerprint, foreign-source linkage, lifecycle queries, geo facts |
| Fetch log repository | Write per-attempt diagnostics and page the global/local log |
| Models | Database-independent enums and domain values read by both server and probe |

**Section sources**
- [repo/sources.rs:1-156](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/sources.rs#L1-L156)
- [repo/proxies.rs:18-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/proxies.rs#L18-L200)
- [repo/fetch_log.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L60)
- [models.rs:11-186](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L11-L186)

## Error Diagnosis Guide

### Classifying Failures

Use the fetch log and source row status together.

| Observed symptom | Likely cause | What to inspect |
|---|---|---|
| `FetchFailed` with `error_class = http_client` | SSRF block, invalid URL, unsupported scheme, redirect too long, URL too long | Fetch log error text; admin URL field; IP family |
| `FetchFailed` with `error_class = http_server` | Upstream 5xx, 408, or 429 | HTTP status code and attempts |
| `FetchFailed` with `error_class = network` | DNS resolution failed | Whether the host resolves and the resolver timed out |
| `ParseFailed` | Body decoded but was not JSON/YAML/recognized lines | Decoder type, encoding setting, raw payload |
| High `unrecognized` line count | Invalid URI lines or unknown schemes | Source line content, individual parse warnings |
| `ResponseTooLarge` | Body exceeds configured response cap | Increase capacity or reduce upstream payload size |
| Proxies present in feed but absent in dashboard | Dropped by protocol allowlist or pipeline drop rule | Protocol filter; pipeline widgets |
| Existing row lost its linked name/raw line after refresh | Another source linked first and owns mutable identity | Foreign-source linkage and conflict |
| Geo country/ASN missing | Resolution failed or database unavailable | Geo backfill counters and attempt timestamps |

### Reading Fetch Logs

The fetch journal stores:

- Whether the attempt succeeded.
- HTTP status.
- Number of bytes received.
- Number of proxies found.
- Human-readable error text.
- Coarse error class.
- Duration in milliseconds.
- Number of HTTP attempts.

On the source card, the recent fetch log shows the latest twenty entries. On the global journal screen, rows are ordered newest first and paginated by `fetched_at` and primary-key tiebreakers.

**Section sources**
- [repo/fetch_log.rs:1-60](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/repo/fetch_log.rs#L1-L60)
- [admin handlers/sources.rs:80-98](https://github.com/viktor45/fumox/blob/main/crates/fumox-server/src/admin/handlers/sources.rs#L80-L98)

### Diagnosing Parser Problems

| Message pattern | Cause | Fix |
|---|---|---|
| `malformed-payload` | Base64, JSON, or YAML could not be decoded | Inspect the raw body; ensure `encoding` matches the provider |
| `missing-field` | Required element omitted in structured format | Check Clash/sing-box key names |
| `invalid-field` | Wrong value, line break in forbidden place, wrong type | Fix malformed URI, SSH credential format, or JSON scalar |
| `over-cap` | Too many entries, too much parameter text, or oversize field | Reduce subscription size or remove unnecessary fields |
| `vmess: invalid JSON` | Payload base64 decoded but is not JSON | Confirm the provider supplies a proper vmess payload |
| `ss: invalid base64 userinfo` | Shadowsocks blob is neither valid base64 nor recognizable plaintext | Check whether the provider uses the legacy or SIP002 form |
| `sing-box: no outbounds array` | Payload lacks a recognized outbound collection | Confirm `outbounds` spelling and nesting |

Common parser warning locations:

- Single-line parse skips are debug logs including the scheme, failure kind, best-effort host, truncated line, and exact error message.
- Structured parsers emit per-payload summary warnings listing entries produced versus unsupported/invalid/skipped items.

**Section sources**
- [parsers/mod.rs:60-120](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L60-L120)
- [parsers/mod.rs:121-200](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L121-L200)
- [parsers/vmess.rs:56-125](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L56-L125)
- [parsers/ss.rs:78-124](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L78-L124)
- [parsers/singbox.rs:128-179](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L128-L179)

## Conclusion

Fumox’s ingestion pipeline is designed around resilience and traceability. External sources are fetched through a hardened HTTP layer, automatically decoded, detected as structured YAML, JSON, or URI lines, parsed into normalized `ProxyEntry` records, validated against size and field rules, filtered, reconciled with existing database rows, and persisted with full diagnostic history.

For operators, the practical workflow is:

1. Configure the source URL and access token in the admin panel.
2. Add per-source request headers where required.
3. Set the preferred IP family.
4. Select `auto` or an explicit input format.
5. Apply a protocol allowlist if only certain proxies are desired.
6. Run the scheduled refresh or force-refresh from the source card.
7. Diagnose failures through the fetch log and the classified `error_class`.
8. Inspect protocol filtering and pipeline drop rules if entries are present upstream but absent in dashboards.

This separation between transport, detection, parsing, normalization, filtering, persistence, and logging makes each stage independently auditable while keeping the end-to-end experience manageable for administrators who manage many heterogeneous proxy feeds.