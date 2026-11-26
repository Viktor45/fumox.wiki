# Welcome to the Fumox wiki!

Fumox aggregates proxy subscription feeds, normalizes and deduplicates the entries, health-checks them through a configurable pipeline, and serves clean, formatted subscription lists to clients such as Clash, sing-box, and v2rayN.

This wiki documents the project's architecture, configuration, deployment options, development workflow, and operation. Start with [Getting Started](https://github.com/viktor45/fumox/wiki/Getting%20Started) if you are new, or use the index below to jump to a topic.

## Contents

- [Getting Started](https://github.com/viktor45/fumox/wiki/Getting%20Started) — install Fumox and build your first subscription
- [Configuration Reference](https://github.com/viktor45/fumox/wiki/Configuration-Reference) — every config key and environment override
- [Troubleshooting](https://github.com/viktor45/fumox/wiki/Troubleshooting) — diagnose common failures by symptom
- [Appendices](https://github.com/viktor45/fumox/wiki/Appendices) — upgrades, releases, and operator checklists

## Architecture Overview

- [Architecture Overview](https://github.com/viktor45/fumox/wiki/Architecture-Overview) — how the three crates fit together
- [Technology Stack and Design Decisions](https://github.com/viktor45/fumox/wiki/Technology-Stack-and-Design-Decisions) — Rust, Axum, SQLx, Askama, SQLite
- [Runtime Services and Process Boundaries](https://github.com/viktor45/fumox/wiki/Runtime-Services-and-Process-Boundaries) — server, probe, and shared state
- [Component Interactions and Integration Points](https://github.com/viktor45/fumox/wiki/Component-Interactions-and-Integration-Points) — how components communicate
- [Core Data Flows](https://github.com/viktor45/fumox/wiki/Core-Data-Flows) — data movement through the system
- [Deployment Topologies](https://github.com/viktor45/fumox/wiki/Deployment-Topologies) — supported deployment shapes
- [Crate Workspace and Shared Domain](https://github.com/viktor45/fumox/wiki/Crate-Workspace-and-Shared-Domain) — workspace layout and shared code

## Core Concepts

- [Core Concepts](https://github.com/viktor45/fumox/wiki/Core-Concepts) — vocabulary and building blocks
- [Sources and Profiles](https://github.com/viktor45/fumox/wiki/Sources-and-Profiles) — inputs and their output subscriptions
- [Proxies and Protocols](https://github.com/viktor45/fumox/wiki/Proxies-and-Protocols) — supported proxy schemes
- [Source Ingestion and Scheduling](https://github.com/viktor45/fumox/wiki/Source-Ingestion-and-Scheduling) — fetching and refresh cycles
- [Processing Pipelines](https://github.com/viktor45/fumox/wiki/Processing-Pipelines) — filtering, renaming, and deduplication
- [Health States and Verification](https://github.com/viktor45/fumox/wiki/Health-States-and-Verification) — T1/T2 checks and lifecycle
- [Geo Enrichment](https://github.com/viktor45/fumox/wiki/Geo-Enrichment) — MaxMind GeoLite2 lookups

## Database and Data Model

- [Database and Data Model](https://github.com/viktor45/fumox/wiki/Database-and-Data-Model) — storage design overview
- [Domain Entity Reference](https://github.com/viktor45/fumox/wiki/Domain-Entity-Reference) — core entities and their repositories
- [Database Schema Overview](https://github.com/viktor45/fumox/wiki/Database-Schema-Overview) — tables, indices, and relationships
- [Migration History and Evolution](https://github.com/viktor45/fumox/wiki/Migration-History-and-Evolution) — schema changes over time
- [Data Lifecycle and Retention Policies](https://github.com/viktor45/fumox/wiki/Data-Lifecycle-and-Retention-Policies) — cleanup and retention rules

## API Reference

- [API Reference](https://github.com/viktor45/fumox/wiki/API-Reference) — HTTP interface overview
- [Request Conventions, Rate Limiting, Errors, and Status Codes](https://github.com/viktor45/fumox/wiki/Request-Conventions,-Rate-Limiting,-Errors,-and-Status-Codes) — shared HTTP rules
- [Subscription and Export Endpoints](https://github.com/viktor45/fumox/wiki/Subscription-and-Export-Endpoints) — public subscription and export routes
- [Administrative Panel API](https://github.com/viktor45/fumox/wiki/Administrative-Panel-API) — authenticated admin operations

## Deployment

- [Deployment](https://github.com/viktor45/fumox/wiki/Deployment) — deployment overview and prerequisites
- [Docker Compose](https://github.com/viktor45/fumox/wiki/Docker-Compose) — three-service stack with meow-rs
- [Kubernetes](https://github.com/viktor45/fumox/wiki/Kubernetes) — container manifests and orchestration
- [Single Binary Runtime](https://github.com/viktor45/fumox/wiki/Single-Binary-Runtime) — running standalone binaries
- [Reverse Proxy](https://github.com/viktor45/fumox/wiki/Reverse-Proxy) — TLS and public exposure
- [Systemd and Podman Quadlet](https://github.com/viktor45/fumox/wiki/Systemd-and-Podman-Quadlet) — native service units
- [Smoke Tests and Startup Validation](https://github.com/viktor45/fumox/wiki/Smoke-Tests-and-Startup-Validation) — verifying an installation

## Development Guide

- [Development Guide](https://github.com/viktor45/fumox/wiki/Development-Guide) — contributing and building from source
- [Workspace Structure and Build Targets](https://github.com/viktor45/fumox/wiki/Workspace-Structure-and-Build-Targets) — crates and build commands
- [Local Development Environment](https://github.com/viktor45/fumox/wiki/Local-Development-Environment) — local setup
- [Coding Standards and Tooling](https://github.com/viktor45/fumox/wiki/Coding-Standards-and-Tooling) — formatting, linting, and CI gates
- [Testing Strategy](https://github.com/viktor45/fumox/wiki/Testing-Strategy) — unit, integration, and smoke tests
- [Debugging and Diagnostics](https://github.com/viktor45/fumox/wiki/Debugging-and-Diagnostics) — logs, probes, and SQLite inspection
- [Adding Features and Extending Components](https://github.com/viktor45/fumox/wiki/Adding-Features-and-Extending-Components) — extension points
- [Release and Contribution Workflow](https://github.com/viktor45/fumox/wiki/Release-and-Contribution-Workflow) — releases and pull requests

## Features and Modules

- [Features and Modules](https://github.com/viktor45/fumox/wiki/Features-and-Modules) — feature map
- [Input Ingestion and Protocol Support](https://github.com/viktor45/fumox/wiki/Input-Ingestion-and-Protocol-Support) — sources, parsers, and protocols
- [Output Formats and Subscription Endpoints](https://github.com/viktor45/fumox/wiki/Output-Formats-and-Subscription-Endpoints) — URI lists, base64, Clash, sing-box
- [Processing Pipelines](https://github.com/viktor45/fumox/wiki/Processing-Pipelines) — proxy transformation rules
- [Sources and Profiles Management](https://github.com/viktor45/fumox/wiki/Sources-and-Profiles-Management) — admin CRUD operations
- [Two-Stage Health Checking System](https://github.com/viktor45/fumox/wiki/Two-Stage-Health-Checking-System) — probe daemon and lifecycle
- [Geo Enrichment and MaxMind Integration](https://github.com/viktor45/fumox/wiki/Geo-Enrichment-and-MaxMind-Integration) — MMDB database handling
- [Public Export Endpoints](https://github.com/viktor45/fumox/wiki/Public-Export-Endpoints) — token-based exports
- [Settings, Import, Export, and Bulk Operations](https://github.com/viktor45/fumox/wiki/Settings,-Import,-Export,-and-Bulk-Operations) — bulk admin workflows
- [Admin Panel and Authentication](https://github.com/viktor45/fumox/wiki/Admin-Panel-and-Authentication) — login, CSRF, and rate limiting
- [Background Fetching and Scheduling](https://github.com/viktor45/fumox/wiki/Background-Fetching-and-Scheduling) — refresh jobs and fetchers

---

*This document is automatically generated.*
