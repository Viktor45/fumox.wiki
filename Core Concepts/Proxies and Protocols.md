# Proxies and Protocols

<cite>
**Referenced Files in This Document**
- [lib.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs)
- [models.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs)
- [parsers/mod.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs)
- [parsers/uri.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs)
- [parsers/vmess.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs)
- [parsers/ss.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs)
- [parsers/clash.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs)
- [parsers/singbox.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs)
- [tls.rs](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/tls.rs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Security Considerations](#security-considerations)
9. [Troubleshooting Guide](#troubleshooting-guide)
10. [Conclusion](#conclusion)

## Introduction
This document explains how proxy protocols are represented inside Fumox, how subscription inputs are parsed into a unified intermediate model, and how they can be serialized back into several output formats.

There are two distinct concepts:

| Concept | Meaning |
|---|---|
| Proxy transport protocol | A specific transport and authentication convention such as VLESS, VMess, Trojan, Shadowsocks, Hysteria2, TUIC, Mieru, SOCKS5, Naïve, Snell, or AnyTLS. |
| Subscription input/output format | The container carrying proxies: URI lists, Clash/Mihomo YAML, sing-box JSON, base64 payloads, or text fragments. |

The central data shape is the **proxy entry**. It abstracts away which file carried the proxy; every parser converts its source into the same set of fields before storage and downstream processing.

## Project Structure
Proxy-related logic lives in the shared `fumox-core` crate:

```mermaid
graph TB
  CoreLib["fumox-core/lib.rs<br/>exports Scheme, ProxyEntry"]
  Models["models.rs<br/>Scheme, ProxyEntry, Status, Param"]
  ParsersMod["parsers/mod.rs<br/>parse_line, LineOutcome"]
  UriParsers["parsers/uri.rs<br/>vless/trojan/hy2/tuic/mieru/socks5/snell/anytls parsing"]
  VmessParser["parsers/vmess.rs<br/>vmess:// base64+JSON"]
  SsParser["parsers/ss.rs<br/>ss:// SIP002 / legacy"]
  ClashParser["parsers/clash.rs<br/>Clash/Mihomo YAML"]
  SingBoxParser["parsers/singbox.rs<br/>sing-box/Xray JSON"]
  TlsProvider["tls.rs<br/>rustls ring provider install"]

  CoreLib --> Models
  CoreLib --> ParsersMod
  ParsersMod --> UriParsers
  ParsersMod --> VmessParser
  ParsersMod --> SsParser
  ParsersMod --> ClashParser
  ParsersMod --> SingBoxParser
  CoreLib --> TlsProvider
```

**Diagram sources**
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [models.rs:13-97](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L13-L97)
- [parsers/mod.rs:1-84](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L1-L84)
- [parsers/uri.rs:17-187](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L17-L187)
- [parsers/vmess.rs:1-29](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L1-L29)
- [parsers/ss.rs:1-38](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L1-L38)
- [parsers/clash.rs:1-48](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L1-L48)
- [parsers/singbox.rs:1-51](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L1-L51)
- [tls.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/tls.rs#L1-L30)

**Section sources**
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [parsers/mod.rs:1-84](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L1-L84)

## Core Components

### Protocol Enumerations
Fumox models transport protocols with the `Scheme` enumeration. Each variant represents one protocol family recognized throughout the pipeline.

| Scheme variant | Wire name | Notes | Probeable |
|---|---|---|---|
| `Vless` | `vless` | Common transport-family proxy | Yes |
| `Vmess` | `vmess` | Uses base64 JSON payload | Yes |
| `Trojan` | `trojan` | Password-based transport | Yes |
| `Ss` | `ss` | Shadowsocks; stores `method:password` | Yes |
| `Hysteria2` | `hysteria2` | UDP tunnel; also accepts `hy2` alias | Yes |
| `Tuic` | `tuic` | UDP-only client; no T2 probe support | No |
| `Mieru` | `mieru` | UDP-only client; no T2 probe support | No |
| `Socks5` | `socks5` | SOCKS over TCP/UDP | Yes |
| `Naive` | `naive` | Covers `naive+https` and `naive+quic` via a synthetic transport parameter | Yes |
| `Snell` | `snell` | Supports multiple versions; older servers may carry their own version string | Yes |
| `AnyTls` | `anytls` | TLS-shaped obfuscated proxy | Yes |

`Scheme::is_probeable()` explicitly excludes TUIC and Mieru because they are UDP-only in Fumox’s probe path; rows for those protocols stay permanently classified as `unknown` for health filtering even though they still pass health filters where applicable.

**Section sources**
- [models.rs:13-97](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L13-L97)
- [models.rs:101-116](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L101-L116)
- [parsers/mod.rs:16-46](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L16-L46)

### Status Model
Proxy health is modeled separately from the protocol definition:

| Status | Meaning |
|---|---|
| `unknown` | Not checked yet, or reset by admin. |
| `alive` | Layer-3/Layer-4 reachable (T1), without a recent successful layer-7 tunnel check. |
| `ready` | Alive plus a recently successful T2 tunnel check. |
| `quarantine` | Repeated failures; scheduled for recovery after failure limits and jitter. |
| `removed` | Terminal state; revival depends on ingest settings or admin action. |

The important distinction is: **status is lifecycle metadata**, not part of the protocol identity used to build a network connection.

**Section sources**
- [models.rs:123-219](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L123-L219)

### Parameter Model
A `Param` keeps an ordered key/value pair. This is essential because some URI schemes must round-trip precisely while preserving unknown fields.

| Field | Purpose |
|---|---|
| `key` | Original parameter key, including spelling. |
| `value` | Value stored exactly as received by URI parsers. Structured-format parsers may store decoded strings but follow the same contract. |
| `known` | Whether the parser marked the key as defined for this scheme. |
| `bare` | Whether it was written without an `=` separator (`?flag`). Only the URI query parser sets this for byte-faithful serialization. |

Unknown parameters survive parsing and re-serialization. This preserves compatibility with producer tools that add custom fields.

**Section sources**
- [models.rs:280-344](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L280-L344)
- [parsers/uri.rs:641-709](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L641-L709)

### Central Representation: ProxyEntry
The `ProxyEntry` is the canonical in-memory proxy record.

| Field | Content | Examples |
|---|---|---|
| `scheme` | One of the supported transport families. | `Scheme::Vless`, `Scheme::Hysteria2` |
| `name` | Display identifier; excluded from fingerprinting. | URI fragment, vmess `ps`, Clash `name`, outbound `tag`. |
| `host` | Normalized server address without brackets or zone identifiers. | Hostname or raw IP literal. |
| `port` | Port number. | `443`, `8443`. |
| `credential` | Protocol credential. Never exposed in serialized forms. | UUID, password, `method:password`, username-password pair. |
| `params` | Ordered list of structured parameters. | `sni`, `fp`, `obfs`, `alpn`, `path`, `host`, `headertype`, etc. |
| `raw_path` | Path segment between authority and query. Preserved verbatim for round-trip fidelity. | `/`, empty, or `/some/path`. |
| `raw_line` | Exact original line or payload representation. Used for diagnostics; contains credentials so it is always a secret. | Full `vless://...` line or structured form. |
| `canonical` | Temporary cache for normalized parameters derived from structured formats. Never serialized. | Internal parse-time value. |

The credential field is deliberately excluded from serialization. Raw lines containing credentials should also be considered sensitive outside trusted logs.

**Section sources**
- [models.rs:393-520](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L393-L520)
- [parsers/mod.rs:64-84](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L64-L84)

### URI-Specific Entry Construction
For the generic URI-family schemes, the parser builds a `ProxyEntry` directly from decomposed parts:

| Source part | Entry field |
|---|---|
| Authority `user@host:port` | `credential = user`, `host`, `port` |
| Path segment | `raw_path` |
| Query string | `params`, marked known/unknown |
| Fragment | `name` |

SOCKS5 is an exception: it may accept entries without authentication when present in real feeds.

**Section sources**
- [parsers/uri.rs:403-474](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L403-L474)
- [parsers/uri.rs:789-807](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L789-L807)

## Architecture Overview

### Parsing Pipeline
Fumox uses a log-and-skip design: malformed or unsupported lines do not fail the whole subscription fetch unless required top-level schema validation fails.

```mermaid
flowchart TD
  Start(["Feed refresh"]) --> Fetch["Fetch subscription content"]
  Fetch --> FormatDetect{"Detected format?"}
  FormatDetect -->|URI list| UriParse["Parse each line"]
  FormatDetect -->|Clash YAML| ClashParse["Parse proxymapping"]
  FormatDetect -->|sing-box JSON| SingParse["Parse outbounds"]
  FormatDetect -->|Unknown/Other| SkipUnsupported["Reject payload or skip unsupported items"]

  UriParse --> Dispatch{"First scheme token"}
  Dispatch -->|ss| SsRoute["shadowsocks parser"]
  Dispatch -->|vmess| VmessRoute["base64 JSON parser"]
  Dispatch -->|naive+transport| NaiveRoute["naive synthetic transport handler"]
  Dispatch -->|other URI scheme| UriFamily["Shared URI-family parser"]
  SsRoute --> Entry["ProxyEntry"]
  VmessRoute --> Entry
  NaiveRoute --> Entry
  UriFamily --> Entry

  ClashParse --> Entry
  SingParse --> Entry

  Entry --> Store["Store row + index fields"]
  Store --> Probe["Probe/T2 lifecycle"]
  Probe --> Output["Export to configured formats"]
```

**Diagram sources**
- [parsers/mod.rs:60-107](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L60-L107)
- [parsers/clash.rs:173-225](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L173-L225)
- [parsers/singbox.rs:186-249](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L186-L249)

**Section sources**
- [parsers/mod.rs:60-107](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L60-L107)

### Transport vs Format Distinction
| Input format | What it carries | Conversion rule |
|---|---|---|
| URI lists | One transport per line | Direct extraction into `ProxyEntry`. |
| Clash/Mihomo YAML | Structured proxy objects under `proxies:` | Typed mapping produces the same `ProxyEntry`. |
| sing-box / Xray JSON | `outbounds` arrays, optionally wrapped in a configuration object | Dialect-aware builders normalize to `ProxyEntry`. |
| Base64 | Payload wrapper for `vmess://` and legacy `ss://` | Decoded once, then parsed semantically. |
| Text fragments | Free-form display names | Stored only as display metadata where appropriate; never confused with transport definitions. |

Subscription **output formats** are generated later from stored `ProxyEntry` records. Fumox supports:
- Clash/Mihomo YAML entries.
- sing-box JSON configuration.
- URI list strings.
- Base64-encoded transport payloads (e.g., VMess JSON).

The critical point is that output format selection does not change the underlying `ProxyEntry`; it only affects how the same fields are rendered into a target consumer.

**Section sources**
- [parsers/clash.rs:1-48](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L1-L48)
- [parsers/singbox.rs:1-51](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L1-L51)

## Detailed Component Analysis

### URI-Family Transport Schemes
The URI parser handles these families generically:

- VLESS
- Trojan
- Hysteria2
- TUIC
- Mieru
- SOCKS5
- Snell
- AnyTLS
- Naïve (via the synthetic `naive+https` / `naive+quic` prefix)

Key behaviors:

1. The first `://` determines the scheme.
2. Unknown schemes are skipped, not fatal.
3. `naive+<transport>` is handled specially so the transport becomes part of the scheme identity.
4. A synthetic `naive_transport` parameter holds the transport choice during parsing but is omitted from emitted URIs.
5. URI-family serializers emit the prefix declared by each scheme specification.
6. Known keys are determined per scheme; unknown keys remain pass-through.

```mermaid
classDiagram
  class UriSchemeSpec {
    +scheme : "Scheme"
    +prefix : "string"
    +known_keys : "string[]"
    +credential_required : "bool"
  }

  class ProxyEntry {
    +scheme : "Scheme"
    +name : "string"
    +host : "string"
    +port : "uint16"
    +credential : "string"
    +params : "Param[]"
    +raw_path : "string"
    +raw_line : "string"
    +canonical : "Param[]?|"
  }

  class Param {
    +key : "string"
    +value : "string"
    +known : "bool"
    +bare : "bool"
  }

  UriSchemeSpec --> ProxyEntry : "used to construct"
  Param --> ProxyEntry : "belongs to"
```

**Diagram sources**
- [parsers/uri.rs:17-24](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L17-L24)
- [parsers/uri.rs:26-185](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L26-L185)
- [models.rs:393-467](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L393-L467)
- [models.rs:319-344](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L319-L344)

#### VLESS
- Required: UUID credential.
- Important URI parameters include transport type, headers, path, host, mode, server-name indication, fingerprint, public-key-based reality values (`pbk`, `sid`, `spx`), flow, ALPN, service name, congestion control, packet encoding, and TLS verification toggles.
- Real feeds may mix upper- and lower-case parameter keys; lookup uses case-insensitive semantics.

Common pitfalls:
- Missing UUID marks the line invalid.
- Transport-specific parameters such as path and host must match the selected transport.
- Reality configuration requires both the public key and short ID if produced by the toolchain.

**Section sources**
- [parsers/uri.rs:26-68](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L26-L68)
- [parsers/uri.rs:403-474](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L403-L474)

#### VMess
VMess is structurally different: the transport token is followed by a base64-encoded JSON object, optionally with a redundant fragment.

Parsing steps:

1. Separate fragment from payload.
2. Decode lenient base64 (standard or URL-safe alphabet, padded or unpadded).
3. Parse JSON object.
4. Read `add`, `port`, `id`, `ps`, and other fields.
5. Normalize to `ProxyEntry`.
6. Emit normalized, unpadded base64 without the fragment.

Round-trip guarantee:
- Parsing then serializing then parsing again produces a **semantically equal** entry.
- Field order is normalized so the stored parameter sequence matches the serializer expectation.
- Encoded base64 bytes may differ due to padding differences, but the logical JSON remains equivalent.

```mermaid
sequenceDiagram
  participant Reader as "URI dispatch"
  participant Vmess as "vmess parser"
  participant B64 as "Base64 decoder"
  participant Json as "JSON deserializer"
  participant Entry as "ProxyEntry builder"

  Reader->>Vmess: "vmess://payload#fragment"
  Vmess->>Vmess: split fragment
  Vmess->>B64: decode lenient base64
  B64-->>Vmess: bytes
  Vmess->>Json: parse JSON object
  Json-->>Vmess: fields
  Vmess->>Entry: build with host/port/uuid/name
  Entry-->>Reader: ProxyEntry
```

**Diagram sources**
- [parsers/vmess.rs:30-152](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L30-L152)
- [parsers/uri.rs:755-788](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L755-L788)

Validation rules:
- Empty payload → malformed.
- Invalid base64 → malformed.
- Non-object JSON → malformed.
- Empty host, invalid field size, or line breaks in structural fields → invalid.
- Parameter count and size are bounded.

**Section sources**
- [parsers/vmess.rs:1-37](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L1-L37)
- [parsers/vmess.rs:38-152](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L38-L152)
- [parsers/vmess.rs:154-218](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L154-L218)

#### Shadowsocks
Shadowsocks supports two wire formats:

| Format | Syntax summary | Credential decoding |
|---|---|---|
| SIP002 | `ss://base64(method:password)@host:port[/path][?query][#name]` | Try base64 userinfo first; fall back to percent-decoded plaintext when it contains a colon. |
| Legacy | `ss://base64(method:password@host:port)[#name]` | Whole blob is decoded; internal `@` separates credential and address. |

Important detail: the stored credential is `method:password`, not the base64 blob. This makes deduplication and fingerprinting stable across different encodings of the same secret.

Behavior summary:

1. Detect whether the pre-query portion contains `@`.
2. If yes, treat it as SIP002.
3. Otherwise, decode the entire pre-query as legacy base64.
4. Reject malformed `method:password` segments.
5. Keep foreign query parameters such as `security=none` as unknown pass-through.
6. Normalize display name from the fragment.

```mermaid
flowchart TD
  Start(["ss:// input"]) --> SplitQuery["Split fragment/query"]
  SplitQuery --> AtCheck{"Contains '@' before query?"}
  AtCheck -->|Yes| Sip002["Parse SIP002 userinfo@host:port"]
  AtCheck -->|No| Legacy["Decode legacy base64 blob"]
  Sip002 --> Userinfo["Decode method:password"]
  Legacy --> Address["Split method:password@host:port"]
  Userinfo --> QueryParams["Parse optional query parameters"]
  Address --> QueryParams
  QueryParams --> Name["Extract display name from fragment"]
  Name --> Build["Build ProxyEntry"]
```

**Diagram sources**
- [parsers/ss.rs:39-83](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L39-L83)
- [parsers/ss.rs:85-116](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L85-L116)
- [parsers/ss.rs:118-164](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L118-L164)

Pitfalls:
- Missing `@` → invalid.
- Credential missing a colon separator → invalid.
- Non-UTF-8 blobs → invalid.
- Empty host → invalid.
- Legacy payloads without `@` → invalid.
- Line breaks in credential/host/name are rejected.

**Section sources**
- [parsers/ss.rs:1-38](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L1-L38)
- [parsers/ss.rs:39-164](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L39-L164)

#### Trojan
- Password-based transport.
- Shares many parameters with the URI-family specification table.
- Requires a credential when specified by its scheme spec.

Common issues:
- Missing password is invalid when required.
- TLS options such as server-name indication, ALPN, and certificate verification toggles must match downstream clients.

**Section sources**
- [parsers/uri.rs:46-68](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L46-L68)
- [parsers/uri.rs:789-807](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L789-L807)

#### Hysteria2
- UDP-based transport.
- Accepts aliases such as `hysteria2` and `hy2` at the scheme level.
- Includes obfuscation, bandwidth hints, ALPN, pinning, and TLS insecurity flags.
- Does not have native T2 probe support for TUIC/Mieru only; Hysteria2 remains probeable according to `Scheme::is_probeable()`.

**Section sources**
- [models.rs:39-64](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L39-L64)
- [parsers/uri.rs:70-86](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L70-L86)

#### TUIC
- URI-family scheme with connection parameters such as congestion control, server-name indication, ALPN, UDP relay mode, and SNI disablement.
- Marked non-probeable in Fumox’s health system because it is treated as UDP-only.

**Section sources**
- [models.rs:83-93](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L83-L93)
- [parsers/uri.rs:88-107](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L88-L107)

#### Mieru
- URI-family scheme with minimal transport parameters, notably SNI.
- Also marked non-probeable.

**Section sources**
- [models.rs:83-93](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L83-L93)
- [parsers/uri.rs:123-131](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L123-L131)

#### SOCKS5
- May exist without authentication in the wild, despite having `username` and `password` as credential fields in Clash-style formats.
- For general URI-family parsing, missing credential is acceptable when the scheme spec allows it.

**Section sources**
- [parsers/uri.rs:133-141](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L133-L141)
- [parsers/clash.rs:112-121](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L112-L121)

#### Snell
- Uses a single shared secret as the userinfo-like credential.
- Carries version, mode, obfuscation, reuse, UDP, and related options.
- Meow-rs rejects incompatible combinations; Fumox keeps the keys and lets the runtime engine enforce them.

**Section sources**
- [parsers/uri.rs:143-156](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L143-L156)

#### AnyTLS
- TLS-shaped protocol whose security behavior mirrors typical TLS-capable transports.
- Supports SNI, ALPN, fingerprinting, UDP, and TLS-insecurity flags.

**Section sources**
- [parsers/uri.rs:158-170](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L158-L170)

#### Naïve
- Recognized specially because `naive+https://` and `naive+quic://` are different scheme identities.
- During parsing, the transport suffix is captured into the synthetic `naive_transport` parameter.
- During serialization, the synthetic transport parameter reconstructs the correct URI prefix and is not emitted as a normal query key.

**Section sources**
- [parsers/mod.rs:80-107](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L80-L107)
- [parsers/uri.rs:172-187](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L172-L187)

### Clash / Mihomo YAML Parser
Clash subscriptions expose proxies under a `proxies` array. Fumox consumes only that array, ignoring groups and routing rules.

Supported types:
- `ss`
- `trojan`
- `vmess`
- `hysteria2`
- `vless`
- `socks5`
- `snell`
- `anytls`

Unsupported types are counted and skipped. Malformed items are counted as invalid; missing `proxies` is a payload error.

Key normalization points:

| Clash field group | Normalization |
|---|---|
| `server` / `port` | Extracted structurally; IPv6 brackets are stripped; newline-bearing hostnames are rejected. |
| Credential fields | Joined positionally with `:` per type. |
| SS `cipher` | A password-only item gets the default cipher `chacha20-ietf-poly1305`. |
| SOCKS5 | Missing username/password are allowed because each part is optional. |
| Other fields | Converted to `Param` values and preserved pass-through. |

Clash credential rules are intentionally precise:

| Type | Credential fields | Empty leading slot behavior |
|---|---|---|
| Shadowsocks | `cipher`, `password` | Absent leading slot is dropped; fallback fills default cipher. |
| Trojan, VMess, Hysteria2, AnyTLS | Single required field | Must be present. |
| SOCKS5 | `username`, `password` | Both optional; empty part retains positional slot. |
| Snell | `psk` | Single bare secret. |

```mermaid
flowchart TD
  Yaml["YAML root"] --> CheckProxies{"Has 'proxies' array?"}
  CheckProxies -->|No| Error["Payload error"]
  CheckProxies -->|Yes| Iterate["Iterate items"]
  Iterate --> Type{"Recognized type?"}
  Type -->|No| Unsupported["Count unsupported"]
  Type -->|Yes| Map["Map typed spec"]
  Map --> Cred["Join positional credential"]
  Cred --> Params["Collect non-structural params"]
  Params --> Bounds["Apply size/cap checks"]
  Bounds --> Entry["Create ProxyEntry"]
```

**Diagram sources**
- [parsers/clash.rs:173-225](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L173-L225)
- [parsers/clash.rs:230-285](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L230-L285)
- [parsers/clash.rs:288-387](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L288-L387)
- [parsers/clash.rs:389-449](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L389-L449)

Common pitfalls:
- An empty `server` is invalid, not a zero-sized proxy.
- A YAML scalar may contain a line break, but structural host and credential fields are rejected if it happens.
- A YAML block may serialize into multiline text; structured param blocks are sanitized at serialization time.
- A socks5 entry containing only `username` must store the positional empty password slot as `onlyuser:`.

**Section sources**
- [parsers/clash.rs:1-48](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L1-L48)
- [parsers/clash.rs:173-387](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L173-L387)
- [parsers/clash.rs:389-449](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L389-L449)

### Sing-Box / Xray JSON Parser
Fumox supports two dialects sharing an `outbounds` array:

1. sing-box native: `type`, `server`, `server_port`.
2. Xray / v2ray-core: `protocol`, `settings.vnext`, `streamSettings`.

It also accepts a bare array of outbound configurations. Control-plane outbounds such as selector, urltest, direct, blackhole, dns, freedom, loopback, and block are silently skipped.

Each endpoint may carry a users array; every user becomes a separate `ProxyEntry` because credentials differ. There is a per-endpoint user cap:

| Limit | Reason |
|---|---|
| Per-feed maximum entries | Prevents million-line feeds from loading millions of rows. |
| Per-endpoint user cap | Prevents one endpoint with many users from dominating memory. |

Supported outbound protocols mapped to `ProxyEntry`:

| Native `type` / Xray `protocol` | Target scheme |
|---|---|
| `vless` | VLESS |
| `vmess` | VMess |
| `trojan` | Trojan |
| `shadowsocks` | Shadowsocks |
| `hysteria2` | Hysteria2 |
| `socks` / `socks5` | SOCKS5 (only version `5`) |

Unsupported protocol types are counted but do not fail the payload.

TLS mapping highlights:

| Outbound property | Emitted parameter |
|---|---|
| TLS enabled | `security` for URI-family schemes, `tls` for vmess JSON, or a boolean `tls` toggle. |
| REALITY enabled or inferred | `security=reality`, `pbk`, `sid`. |
| `server_name` | `sni`. |
| `insecure` | `insecure=true`. |
| ALPN array | `alpn`. |
| uTLS fingerprint | `fp`. |

Transport mapping covers WebSocket paths and hosts, HTTPUpgrade fields, gRPC service names, and HTTP/H2 routes. Unknown mapped headers become structured keys such as `headers.<Name>`.

```mermaid
sequenceDiagram
  participant Root as "JSON root"
  participant Harvest as "harvest(outbounds)"
  participant Dispatch as "build_outbound"
  participant Builders as "native_* / xray_* builders"
  participant Result as "SingBoxParseResult"

  Root->>Harvest: "root object or array"
  Harvest->>Dispatch: "for each outbound"
  Dispatch->>Builders: "dispatch by dialect + kind"
  Builders-->>Dispatch: "entries + skips"
  Dispatch->>Result: "accept, reject, or skip"
  Result-->>Root: "entries, unsupported, invalid, skipped"
```

**Diagram sources**
- [parsers/singbox.rs:186-249](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L186-L249)
- [parsers/singbox.rs:254-297](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L254-L297)
- [parsers/singbox.rs:300-418](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L300-L418)
- [parsers/singbox.rs:420-557](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L420-L557)

Common pitfalls:
- A sing-box SOCKS outbound without `version=5` is unsupported.
- Endpoint elements without server/port are invalid or dropped.
- Users without credentials are dropped.
- Excess endpoint/user entries beyond caps are counted as invalid/skipped instead of silently lost without counters.
- Non-object outbound elements are counted as invalid.

**Section sources**
- [parsers/singbox.rs:1-51](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L1-L51)
- [parsers/singbox.rs:186-418](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L186-L418)
- [parsers/singbox.rs:420-557](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L420-L557)

### Parsing Behavior Summary
Every URI-family transport follows roughly the same grammar:

```mermaid
flowchart TD
  Line["scheme://rest"] --> Frag{"'#' present?"}
  Frag -->|Yes| BeforeQuery["Before fragment"]
  Frag -->|No| BeforeQuery
  BeforeQuery --> Query{"'?' present?"}
  Query -->|Yes| AuthorityPath["Authority + path"]
  Query -->|No| AuthorityPath
  AuthorityPath --> UserInfo{"'@' present?"}
  UserInfo -->|Yes| Credential["Credential before last '@'"]
  UserInfo -->|No| HostPort["Host:port"]
  AuthorityPath --> HostPort
  HostPort --> HostCheck{"Valid host/port?"}
  HostCheck -->|No| Fail["Fail: empty host / bad port / unbracketed IPv6"]
  HostCheck --> Params["Parse ordered parameters"]
  Params --> CapCheck{"Within caps?"}
  CapCheck -->|No| OverCap["Over-cap error"]
  CapCheck --> Valid["ProxyEntry ready"]
```

**Diagram sources**
- [parsers/uri.rs:208-257](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L208-L257)
- [parsers/uri.rs:287-350](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L287-L350)
- [parsers/uri.rs:641-709](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L641-L709)

### Validation and Limits
| Limit | Default | Purpose |
|---|---:|---|
| Maximum entries per feed | 4096 | Prevents feed-driven database growth. |
| Maximum parameters per query | 256 | Prevents massive parameter-list OOM. |
| Maximum key or value size | 8 KB | Prevents oversized DB rows. |
| Maximum line size | 64 KB | Caps `raw_line` and query expansion. |
| Maximum Xray users per endpoint | 16 | Bounds per-endpoint explosion. |

Additional semantic validations:

- Port `0` is rejected; it means “any listener,” not a dialable proxy port.
- Unbracketed IPv6 addresses are rejected.
- Line breaks are rejected in structural fields such as host and credential, but structured blocks may legitimately span multiple lines and are sanitized at serialization time.
- Boolean toggles recognize `1`, `true`, `yes`, and `on`; falsy values recognize `0`, `false`, `no`, and `off`.
- The special insecure-token spellings are normalized consistently.

**Section sources**
- [parsers/mod.rs:90-107](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L90-L107)
- [parsers/uri.rs:350-373](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L350-L373)
- [parsers/uri.rs:567-634](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L567-L634)
- [parsers/vmess.rs:124-152](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L124-L152)
- [parsers/clash.rs:331-360](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/clash.rs#L331-L360)

### Normalized Representations
There are three useful views of the same proxy:

| View | Characteristics | When it matters |
|---|---|---|
| Raw transport string | Original bytes or closest possible reproduction. | Debugging, log correlation. |
| Parsed `ProxyEntry` | Structured, protocol-independent, secure (credentials hidden by serializers). | Deduplication, filtering, profiling, storage. |
| Canonical output | Serialized into a consumer format (Clash YAML, sing-box JSON, URI list, or base64 payload). | Exporting to downstream proxies. |

Examples of meaning (not literal code):

| Example concept | Meaning |
|---|---|
| `vless://UUID@host:443?sni=example&security=tls` | VLESS over TLS with explicit SNI. |
| `ss://base64(method:pass)@host:8388#Name` | Shadowsocks with SIP002 userinfo. |
| `vmess://base64(JSON)` | VMess with full profile encoded in JSON. |
| Clash/YAML `type: hysteria2` | Hysteria2 defined declaratively. |
| sing-box `type: vless` outbound | VLESS outbound with nested TLS/transport. |

All of these converge onto a `ProxyEntry` with `scheme`, `host`, `port`, `credential`, `params`, and display metadata.

**Section sources**
- [models.rs:393-520](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L393-L520)
- [parsers/vmess.rs:154-218](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L154-L218)
- [parsers/ss.rs:208-259](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L208-L259)

## Dependency Analysis
The core dependency direction is from format-specific parsers into the shared domain model.

```mermaid
graph LR
  Uri["parsers/uri.rs"] --> Models["models.rs"]
  Vmess["parsers/vmess.rs"] --> Models
  Ss["parsers/ss.rs"] --> Models
  Clash["parsers/clash.rs"] --> Models
  SingBox["parsers/singbox.rs"] --> Models
  Parsers["parsers/mod.rs"] --> Uri
  Parsers --> Vmess
  Parsers --> Ss
  Parsers --> Clash
  Parsers --> SingBox
  Lib["lib.rs"] --> Models
```

**Diagram sources**
- [lib.rs:1-27](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/lib.rs#L1-L27)
- [parsers/mod.rs:1-29](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L1-L29)

Coupling characteristics:

- High cohesion: each parser focuses on one input format.
- Low coupling with domain model: only `Scheme`, `Param`, and `ProxyEntry` are imported.
- Shared utilities live in `parsers/uri.rs` and `parsers/mod.rs`, keeping repeated host, query, and validation logic centralized.
- No circular dependencies between format parsers; all route upward through the central `parse_line` dispatcher.

Potential risks:

- Adding a new URI-family scheme requires updates in three places: `Scheme` enum, registry/spec table, and parser dispatcher.
- Changes to credential-joining logic affect Clash and potentially writers consuming the stored credential.
- Insecure parameter detection spans multiple consumers, so the alias list is the single source of truth.

**Section sources**
- [parsers/mod.rs:1-29](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L1-L29)
- [parsers/uri.rs:187-207](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L187-L207)
- [models.rs:331-344](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L331-L344)

## Performance Considerations
Fumox applies several bounded-cost safeguards to prevent abusive feeds from affecting availability:

1. **Line-size cap**: Oversized lines are skipped early; they cannot turn one malformed line into massive database storage.
2. **Parameter count cap**: Query parameters exceeding 256 cause rejection.
3. **Parameter-value cap**: Keys and values exceeding 8 KB are rejected.
4. **Maximum entries**: A feed stops producing usable entries after 4096; the remainder is counted.
5. **Per-endpoint user cap**: Xray-style endpoints cannot exceed 16 users.
6. **Malformed line logging**: Diagnostics include best-effort host and truncated first bytes, without logging secrets or unbounded payload content.
7. **Structured payload summarization**: Clash and sing-box parsers avoid per-element logs inside hot loops.

These bounds protect against:

- Parameter-list OOMs.
- Database rows growing proportionally with attacker-controlled feed content.
- Feed amplification through anchor references or YAML aliases.
- Log flooding through malformed outbound enumeration.

[No sources needed since this section summarizes already cited implementation choices above]

## Security Considerations

### Certificate Verification and Insecure Flags
Fumox recognizes four equivalent spellings for disabling certificate verification:

| Key spelling |
|---|
| `insecure` |
| `allowinsecure` |
| `skip-cert-verify` |
| `allow_insecure` |

A truthy value among them means TLS verification is disabled in the generated or parsed representation. Consumers downstream of Fumox should inspect these flags rather than relying only on higher-level health checks.

Additionally:
- `1`, `true`, `yes`, and `on` are truthy.
- `0`, `false`, `no`, and `off` are falsy.
- Explicit off values must win over implicit TLS activation.
- REALITY inference should be explicit when desired; relying only on presence of public key can unintentionally enable REALITY-like semantics depending on context.

**Section sources**
- [models.rs:344-373](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L344-L373)
- [parsers/singbox.rs:530-557](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/singbox.rs#L530-L557)

### Hostname Matching and SNI
SNI is a transport-side negotiation hint in several protocols. It is stored as a parameter and should not be assumed identical to the connection hostname. Operators should ensure:

- The proxy target hostname validates in the client.
- SNI matches expected service configuration when relevant.
- Wildcards and mixed-case names are handled consistently by downstream clients.
- A malicious hostname passed through an upstream supplier cannot be trusted solely because a previous T2 probe succeeded.

```mermaid
flowchart TD
  ProxyName["Proxy name<br/>(display only)"] --> Ignore["Excluded from fingerprint"]
  Host["Normalized host"] --> Conn["Connection destination"]
  Sni["SNI parameter"] --> Negotiation["TLS handshake"]
  Pin["pinsha256 / FP / pbk/sid"] --> CertCheck["Server identity checks"]
  TrustToggle["Insecure toggle"] --> Policy["Verification policy"]
```

**Diagram sources**
- [models.rs:432-449](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L432-L449)
- [parsers/uri.rs:70-86](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L70-L86)
- [parsers/uri.rs:158-170](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L158-L170)

### TLS Cryptographic Provider Initialization
Fumox installs `ring` as the default rustls crypto provider to satisfy reqwest built with rustls but without the default provider feature. The initialization is idempotent: if another provider is already installed, Fumox keeps it rather than panicking.

```mermaid
flowchart TD
  Start["Process start"] --> Install["Install ring provider"]
  Install --> Installed{"Already installed?"}
  Installed -->|Yes| Keep["Keep existing provider"]
  Installed -->|No| UseRing["Use ring as default"]
  UseRing --> Clients["reqwest clients safe to create"]
  Keep --> Clients
```

**Diagram sources**
- [tls.rs:1-30](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/tls.rs#L1-L30)

### Geographic and Health Metadata Clarification
Geographic information and health indicators are metadata about proxies rather than protocol parameters. In the Fumox repository analyzed here:

- `Scheme` identifies the protocol.
- `ProxyStatus` tracks probe lifecycle state.
- Profile-level geo filters determine which countries appear in outputs.
- Proxy entries themselves carry protocol identity and transport options, while location results and probe history are represented elsewhere in the data plane.

Operators should not infer country or probeability from URI/query-only fields; use the resolved profiles, probes, and status columns exposed by Fumox’s data API or storage layer.

**Section sources**
- [models.rs:123-219](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L123-L219)
- [models.rs:579-641](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L579-L641)
- [models.rs:462-520](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L462-L520)

## Troubleshooting Guide

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Entire subscription becomes unrecognized | First scheme not supported or line has no `://` | Inspect `Unrecognized` skip counts and the truncated first line. |
| `vmess` is discarded as malformed | Base64 or JSON payload is invalid | Validate the JSON object and confirm standard or URL-safe base64. |
| Shadowsocks line fails during parsing | Missing `@`, invalid userinfo, or malformed legacy blob | Confirm SIP002 or legacy format and valid `method:password`. |
| Proxy disappears due to protocol allowlist | Source declared an unexpected scheme | Add the intended scheme to the feed’s protocol allowlist. |
| Port appears zero | Literal `0` supplied by producer | Replace with a dialable port. |
| IPv6 node rejected | Host lacks brackets | Wrap the address in `[...]`. |
| Too many parameters | Query exceeds 256 parameters | Remove junk parameters or consolidate configuration. |
| Entry skipped past limit | Feed exceeded 4096 entries | Reduce feed size or investigate duplicate production. |
| Some sing-box outbounds ignored | Protocol is control-plane or unsupported | Check `unsupported`/`invalid`/`skipped` counters. |
| Health stays `unknown` for TUIC or Mieru | UDP-only schemes are not probeable | Expect this behavior; verify connectivity manually if needed. |
| TLS works locally but remote clients fail | Upstream certificate mismatch or SNI mismatch | Compare server certificate subject/SAN with `sni`, hostname, and REALITY settings. |
| Secret appears in exported data | Accidentally exposing `raw_line` or credential-containing logs | Review serializers and logging scopes; `raw_line` and `credential` are internally secret. |

**Section sources**
- [parsers/mod.rs:90-107](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/mod.rs#L90-L107)
- [parsers/uri.rs:287-373](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/uri.rs#L287-L373)
- [parsers/vmess.rs:30-75](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/vmess.rs#L30-L75)
- [parsers/ss.rs:85-164](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/parsers/ss.rs#L85-L164)
- [models.rs:83-93](https://github.com/viktor45/fumox/blob/main/crates/fumox-core/src/models.rs#L83-L93)

## Conclusion
Fumox separates three layers:

1. **Protocol family identification**: `Scheme` captures the transport intent.
2. **Parsed domain model**: `ProxyEntry` normalizes heterogeneous subscription formats into one durable representation.
3. **Format-specific input/output**: URI, Clash, and sing-box parsers all converge onto the same model, while output serializers reconstruct target consumer syntax.

The most important operational principles are:

- Treat scheme, host, port, credential, and transport parameters as protocol identity.
- Treat display names and protocol parameters separately: names are cosmetic; parameters may materially affect security and connectivity.
- Treat status as probe lifecycle state: it tells you what was observed, not what the proxy claims in its source.
- Treat geolocation as profile- or result-layer metadata, not as a transport option.
- Inspect insecure-toggling keywords explicitly whenever exporting or deploying nodes to downstream clients.
- Use parse and export counters rather than silence when diagnosing malformed feeds.