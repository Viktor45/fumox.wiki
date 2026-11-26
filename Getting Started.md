# Getting Started

<cite>
**Referenced Files in This Document**
- [README.md](https://github.com/viktor45/fumox/blob/main/README.md)
- [USERGUIDE.md](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md)
- [docker-compose.yml](https://github.com/viktor45/fumox/blob/main/docker-compose.yml)
- [config/app.toml](https://github.com/viktor45/fumox/blob/main/config/app.toml)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [What Fumox Does](#what-fumox-does)
3. [Prerequisites](#prerequisites)
4. [Deployment with Docker Compose](#deployment-with-docker-compose)
5. [Initial Configuration](#initial-configuration)
6. [Adding Your First Source and Profile](#adding-your-first-source-and-profile)
7. [Verifying Your Subscription](#verifying-your-subscription)
8. [Basic Flow: Sources → Fumox → Subscriptions](#basic-flow-sources--fumox--subscriptions)
9. [Key Concepts](#key-concepts)
10. [Common First-Run Issues](#common-first-run-issues)
11. [Next Steps](#next-steps)

## Introduction
This guide helps you install Fumox, add your first subscription source, create a profile, and confirm that your proxy client can read the resulting feed. It uses the same terminology as the codebase: **sources**, **profiles**, **probes**, **T1/T2 checks**, and **subscription endpoints**.

Fumox is most useful when you manage multiple proxy subscriptions from different providers or feeds and want one stable, cleaned-up URL per use case.

## What Fumox Does
Fumox aggregates raw proxy lists from many sources, normalizes and deduplicates the entries, health-checks them, filters and renames them through a configurable pipeline, and serves formatted subscription outputs to clients such as Clash, sing-box, v2rayN, or any tool that accepts URI lists.

At a high level:
- **Sources** are URLs returning proxy links. Fumox periodically fetches, decodes, and parses them.
- **Profiles** select which sources belong together and how the output should be encoded.
- **Probes** are background workers that test proxies. They perform T1 (TCP/TLS reachability) checks and, when available, T2 (real tunnel request through meow-rs) checks.
- **Subscription endpoints** serve the result for each profile so your client can poll it.

```mermaid
flowchart LR
    SRC["Subscription sources<br/>URLs returning proxy lists"] --> SRV["fumox-server<br/>fetch → parse → pipeline → encode"]
    SRV <--> DB[("SQLite")]
    PROBE["fumox-probe<br/>health-check daemon"] --> DB
    PROBE --> MEOW["meow-rs<br/>proxy kernel for T2 checks"]
    CLIENT["Your proxy client"] --> SRV
    ADMIN["Admin panel"] --> SRV
```

**Diagram sources**
- [USERGUIDE.md:120-170](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L120-L170)

**Section sources**
- [README.md:1-22](https://github.com/viktor45/fumox/blob/main/README.md#L1-L22)
- [USERGUIDE.md:28-118](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L28-L118)

## Prerequisites
You only need one of:

- **Docker and the Docker Compose plugin.** This is the recommended path because it starts the server, probe, and meow-rs kernel together.
- **Rust toolchain ≥ 1.98 with edition 2024.** Use this if you want to build and run the Rust binaries directly.

There is no SQLite development library required by the Rust build; sqlx compiles the bundled SQLite amalgamation, and there is no separate frontend build step.

**Section sources**
- [USERGUIDE.md:606-641](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L606-L641)

## Deployment with Docker Compose
The shipped `docker-compose.yml` runs three services:

| Service | Role | Main port | Notes |
|---|---|---:|---|
| `server` | Fumox subscription server and admin panel | `8080` public, `8081` loopback-only admin | Serves `/sub`, `/src`, `/healthz`, and the admin UI |
| `probe` | Health-check daemon | No listener | Runs T1 and T2 checks against proxies and meow-rs |
| `meow` | mihomo-compatible proxy kernel used for real T2 tunnel checks | `9090` internally only | The controller listens on `0.0.0.0:9090`; it is not published to the host |

Quick start:

1. Copy the environment template and set a strong admin token:
   ```bash
   cp .env.example .env
   # Edit .env and replace FUMOX_ADMIN__TOKEN with a random value
   ```
2. Start the stack:
   ```bash
   docker compose up -d
   ```

What the compose file configures automatically:
- `FUMOX_CONFIG` points the service at `/app/config/app.toml`.
- `FUMOX_GEO__DB_DIR=/shared/geo`, so GeoLite2 databases go into the named volume instead of the bind-mounted `./config` directory.
- Public subscriptions are accessible at `http://<host>:8080/sub/{id}`.
- The admin panel binds to `127.0.0.1:8081`.

**Section sources**
- [docker-compose.yml:1-96](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L96)
- [docker-compose.yml:158-200](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L158-L200)
- [docker-compose.yml:201-272](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L201-L272)
- [USERGUIDE.md:201-250](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L201-L250)

### Build From Local Source (Optional)
If you prefer local builds:

```bash
git clone https://github.com/Viktor45/fumox.git
cd fumox
cp .env.example .env
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

This replaces the pinned images with locally compiled versions of the server and the meow wrapper.

**Section sources**
- [docker-compose.yml:1-9](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L1-L9)
- [USERGUIDE.md:201-225](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L201-L225)

## Initial Configuration
The main configuration file is `config/app.toml`. Every key has a default, so you do not need to copy the whole file unless you want to customize behavior. The environment overrides TOML values through `FUMOX_SECTION__KEY`.

Two keys deserve attention on first run:

| Section and Key | Purpose | Default or Note |
|---|---|---|
| `[admin].token` | Secret used to log into the admin panel | Must be set; empty string or placeholder disables the panel |
| `[database]busy_timeout_ms` | Required when both server and probe write the shared database | Defaults to 30 seconds so the second process waits instead of failing immediately |
| `FUMOX_GEO__DB_DIR` | Directory containing `.mmdb` GeoLite2 files | Compose overrides this to `/shared/geo` |
| `FUMOX_MEOW__API_TOKEN` | Secret for the meow-rs kernel controller | Required; both `probe` and `meow` get the same token |

For a production deployment behind a reverse proxy, also configure:

| Setting | Why it matters |
|---|---|
| `[server].trust_proxy_ips` and `[admin].trust_proxy_ips` | Prevents every request sharing the proxy IP and collapsing rate limits |
| `[server].allowed_hosts` and `[admin].allowed_hosts` | Pins `/export/alive/…`, `/export/ready/…`, and rendered admin links to your hostname |
| `[server].trust_proxy_header` and `[admin].trust_proxy_header` | Tells the server which forwarded header family contains the original client address |
| `FUMOX_ADMIN__SECURE_COOKIES=false` | Enable plain HTTP login over `http://127.0.0.1:8081`; Compose defaults this to `true` for HTTPS fronts |

Example variables you will typically put in `.env`:

| Variable | Meaning |
|---|---|
| `FUMOX_ADMIN__TOKEN` | Admin panel login secret |
| `FUMOX_PUBLIC_PORT` | Host port for public subscriptions (default `8080`) |
| `FUMOX_ADMIN_PORT` | Host port for the admin panel (default `8081`) |
| `FUMOX_MEOW__TEST_URL` | Delay-test URL for T2 checks when the default is blocked |
| `FUMOX_ADMIN__ALLOW_PRIVATE_URLS` | Allow private-loopback source URLs in trusted local testing |
| `FUMOX_ADMIN__SECURE_COOKIES` | Whether the admin session cookie uses `Secure` |

**Section sources**
- [config/app.toml:1-40](https://github.com/viktor45/fumox/blob/main/config/app.toml#L1-L40)
- [config/app.toml:176-208](https://github.com/viktor45/fumox/blob/main/config/app.toml#L176-L208)
- [config/app.toml:408-432](https://github.com/viktor45/fumox/blob/main/config/app.toml#L408-L432)
- [README.md:40-76](https://github.com/viktor45/fumox/blob/main/README.md#L40-L76)
- [USERGUIDE.md:226-250](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L226-L250)

## Adding Your First Source and Profile
After the stack is running:

1. Open the admin panel at `http://127.0.0.1:8081/admin` and sign in with your `FUMOX_ADMIN__TOKEN`.
2. Add a source under **Sources → New**:
   - Paste a subscription URL that returns proxy links.
   - Assign it a human-readable name.
   - Leave encoding as `auto` (Fumox auto-detects base64).
   - Keep input format as auto-detect (URI list, Clash YAML, or sing-box JSON).
   - Save the form. Fumox fetches the source immediately and shows how many proxies were found.
3. Create a profile under **Profiles → New**:
   - Name the profile.
   - Select the source(s) to include.
   - Choose an output format:
     - `uri_list`: one proxy link per line.
     - `base64`: the same list base64-encoded.
     - `clash`: Clash/Mihomo YAML.
     - `singbox`: sing-box JSON.
   - Save.

A profile creates its own endpoint under `/sub/{id}`. That endpoint is what your client polls.

**Section sources**
- [USERGUIDE.md:507-574](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L507-L574)

## Verifying Your Subscription
Once the profile has fetched at least one source, try opening its subscription URL in a browser or a tool like `curl`:

```bash
curl "http://localhost:8080/sub/{profile-id}"
```

Replace `{profile-id}` with the numeric ID or slug shown in the admin panel.

Typical signs of success:
- The response contains normalized proxy links rather than raw errors.
- Dead nodes are filtered out after probes run.
- Duplicate proxies are merged, and names reflect the profile's renaming and geo rules.

If nothing appears yet:
- Wait a moment for the scheduler to fetch enabled sources.
- Check the admin panel’s **Sources** list for the latest fetch result.
- Confirm the source URL actually returns proxy data.
- Verify that outbound network access works inside the containers.
- For T2 (`ready` status), ensure `meow` is healthy and the `FUMOX_MEOW__API_TOKEN` values match between `probe` and `meow`.

**Section sources**
- [USERGUIDE.md:226-250](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L226-L250)

## Basic Flow: Sources → Fumox → Subscriptions

```mermaid
sequenceDiagram
    participant Client as "Proxy client"
    participant Server as "fumox-server"
    participant DB as "SQLite"
    participant Probe as "fumox-probe"
    participant Meow as "meow-rs"

    Client->>Server: "GET /sub/{id}"
    Server->>Server: "Resolve profile and sources"
    Server->>Server: "Apply pipeline"
    Server->>DB: "Read proxy records"
    Server-->>Client: "Encoded subscription"

    Note over Probe,DB: "Background scheduling keeps data fresh"

    Probe->>DB: "Read proxies needing checks"
    Probe->>Probe: "T1: TCP/TLS reachability"
    Probe->>Meow: "T2: real tunnel request"
    Meow-->>Probe: "Result"
    Probe->>DB: "Update status"
```

**Diagram sources**
- [USERGUIDE.md:120-170](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L120-L170)
- [docker-compose.yml:51-104](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L51-L104)
- [docker-compose.yml:158-200](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L158-L200)
- [docker-compose.yml:226-243](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L226-L243)

## Key Concepts
| Term | Meaning |
|---|---|
| **Source** | A subscription URL plus fetch settings such as TTL, headers, encoding, and pipeline overrides. |
| **Proxy** | One normalized record stored in the database. Its identity is a fingerprint, not its display name. |
| **Profile** | A named selector of sources, processing rules, and output format. Each profile exposes `/sub/{id}`. |
| **Slug** | Optional human-friendly identifier for a source or profile, allowing `/sub/my-list` alongside auto-generated IDs. |
| **Pipeline** | JSON rules applied to proxies: filtering, regex renaming, geo tagging, deduplication, sorting, and health filtering. |
| **Status** | A proxy’s health state: `unknown`, `alive`, `ready`, `quarantine`, or `removed`. |
| **Probe** | The background worker that tests proxies and updates their lifecycle status. |
| **T1 check** | Direct TCP/TLS reachability test. Produces `alive`. |
| **T2 check** | Real tunnel request through meow-rs. Produces `ready` when credentials work and traffic flows. |
| **Subscription endpoint** | The HTTP URL your client polls, normally `GET /sub/{id}`. |

```mermaid
flowchart TD
    Unknown["Unknown<br/>Never checked or unsupported scheme"] --> Alive["Alive<br/>T1 TCP/TLS succeeded"]
    Alive --> Ready["Ready<br/>T2 real tunnel succeeded"]
    Ready --> Alive["Failed T2<br/>Tunnel failed, back to alive"]
    Alive --> Quarantine["Quarantine<br/>Repeated failures"]
    Quarantine --> Alive["Second chance<br/>Rechecked after delay"]
    Unknown --> Removed["Removed<br/>Deleted from output"]
```

**Diagram sources**
- [USERGUIDE.md:148-170](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L148-L170)

**Section sources**
- [USERGUIDE.md:120-170](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L120-L170)

## Common First-Run Issues

### Admin Login Not Available
Symptoms:
- Navigating to `http://127.0.0.1:8081/admin` returns a 404.
- The image refused to start with a non-loopback bind and an empty placeholder token.

Causes and fixes:
- You did not set `FUMOX_ADMIN__TOKEN` in `.env`. Compose includes an error message asking you to set it.
- You left the token empty or unchanged from the placeholder. An empty value or placeholder disables the admin panel entirely.
- If using plain HTTP locally, set `FUMOX_ADMIN__SECURE_COOKIES=false` in `.env`; Compose defaults this to `true` for HTTPS fronts.

Relevant compose behavior:
- `FUMOX_ADMIN__TOKEN` uses a shell expansion error when unset.
- The admin listener is loopback-only by default.

**Section sources**
- [docker-compose.yml:70-85](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L70-L85)
- [config/app.toml:408-432](https://github.com/viktor45/fumox/blob/main/config/app.toml#L408-L432)
- [USERGUIDE.md:226-250](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L226-L250)

### Missing MaxMind Geo Databases
Symptoms:
- Proxy names lack country, city, or ASN information.
- Logs warn that geo enrichment is disabled.

How Fumox handles it:
- By default, Fumox downloads missing, broken, or stale GeoLite2 databases into the configured database directory.
- In Docker Compose, the download directory is `FUMOX_GEO__DB_DIR=/shared/geo`. Because environment variables outrank `config/app.toml`, dropping `.mmdb` files into host `./config` does not work in the shipped stack.
- Without a database, geo enrichment disables itself but the server keeps running.

Fixes:
- Let Fumox download the files by keeping `[geo].enabled = true`, `[geo].auto_download = true`, and writing into the `fumox-geo` volume.
- Supply your own MaxMind license files by copying them into the `fumox-geo` volume:
  ```bash
  docker compose cp GeoLite2-City.mmdb server:/shared/geo/
  ```
- Alternatively, remove the compose override and set `[geo].db_dir` explicitly in `config/app.toml`.

Database details:
- `GeoLite2-City.mmdb` provides country/city facts.
- `GeoLite2-ASN.mmdb` provides AS numbers and organizations.
- `GeoLite2-Country.mmdb` is not read by the server.

**Section sources**
- [README.md:23-47](https://github.com/viktor45/fumox/blob/main/README.md#L23-L47)
- [config/app.toml:201-279](https://github.com/viktor45/fumox/blob/main/config/app.toml#L201-L279)

### Network Connectivity Problems

**Sources cannot be fetched:**
- Check whether your source URL requires IPv4 or IPv6. The global setting `[fetch].ip_family` controls the default; per-source settings override it.
- Confirm that the container has outbound internet access.
- If your source is internal or on loopback, enable `FUMOX_ADMIN__ALLOW_PRIVATE_URLS=false` cautiously, ideally only in isolated test environments.

**Proxies never become ready:**
- A proxy can pass T1 but fail T2 when credentials are wrong or the tunnel itself cannot reach anything.
- If the default T2 delay test is blocked in your region, set `FUMOX_MEOW__TEST_URL` to another reachable HTTPS endpoint.

**T2 relies on meow-rs:**
- Without a healthy `meow` service, only T1 checks work and proxies can reach `alive` but not `ready`.
- Ensure `FUMOX_MEOW__API_TOKEN` is identical for `probe`, `meow`, and the meow-related environment handling in compose.

**Section sources**
- [config/app.toml:89-138](https://github.com/viktor45/fumox/blob/main/config/app.toml#L89-L138)
- [docker-compose.yml:178-189](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L178-L189)
- [docker-compose.yml:226-243](https://github.com/viktor45/fumox/blob/main/docker-compose.yml#L226-L243)
- [USERGUIDE.md:226-250](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L226-L250)

### Database Busy Errors With Two Processes
Symptoms:
- Startup logs mention `SQLITE_BUSY` when the server and probe share the same database.

Cause:
- The server and probe both write to SQLite. Without a busy timeout, the second writer fails immediately.

Fix:
- Use the provided default `busy_timeout_ms = 30000`. Do not delete the key unless you know you are running a single-process setup.

**Section sources**
- [config/app.toml:140-175](https://github.com/viktor45/fumox/blob/main/config/app.toml#L140-L175)

## Next Steps
Once your first subscription works, consider:

- Creating additional profiles for different destinations, formats, or countries.
- Refining the pipeline: protocol filters, regex renaming, geo-tagged names, and deduplication.
- Reviewing the full configuration in `config/app.toml`.
- Placing a TLS-terminating reverse proxy in front of the server if you expose it publicly.
- Backing up the `fumox-data` volume regularly.
- Reading the rest of the [User Guide](https://github.com/Viktor45/fumox/blob/main/USERGUIDE.md) for deeper coverage of pipelines, health checks, geo enrichment, and production hardening.

**Section sources**
- [README.md:101-122](https://github.com/viktor45/fumox/blob/main/README.md#L101-L122)
- [USERGUIDE.md:1-25](https://github.com/viktor45/fumox/blob/main/USERGUIDE.md#L1-L25)