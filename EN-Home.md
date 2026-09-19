# JSON API Forge Wiki

**English** · [Türkçe](TR-Home) · [Languages / Diller](Home)

> **Scope:** JSON API Forge 0.5.1 · **Source review:** 17 September 2026 · **Language:** English

**Define APIs in JSON, extend them with Python when needed, and manage them with the desktop Editor.**

This English Wiki provides setup, operation and technical references for the **server (`main`)**, **Python SDK (`python-library`)**, **desktop Editor (`Editor`)** and **25 example applications (`exampleApps`)**.

| What you want to do | Reading path |
|---|---|
| Learn what the project does | [Products](EN-Getting-Started) → [Architecture](EN-Architecture) → [First API](EN-First-API) |
| Install the server | [Installation](EN-Server-Installation) → [JSON structure](EN-Projects-and-JSON) → [CLI](EN-CLI-Reference) |
| Connect from a Python application | [SDK installation](EN-SDK-Installation) → [Sync/async](EN-SDK-Sync-and-Async) → [Retries](EN-SDK-Retries-and-Errors) |
| Use the Editor | [Installation](EN-Editor-Installation) → [Workspace](EN-Editor-Workspace) → [Graphs](EN-Editor-Graphs) |
| Manage a team | [Remote Editor and team](EN-Editor-Remote-and-Team) → [Control-plane SDK](EN-SDK-Control-Plane) |
| Deploy to production | [Authentication](EN-Authentication) → [Data permissions](EN-Authorization-Tenants-and-Ownership) → [Deployment](EN-Production-Deployment) |
| Find a field's default | [Complete reference index](EN-Reference-Index) |
| Upgrade a version | [Compatibility](EN-Versions-and-Compatibility) → [Wiki maintenance map](EN-Wiki-Maintenance) |

## Server

[Databases/migrations](EN-Databases-and-Migrations) · [CRUD and pagination](EN-CRUD-and-Queries) · [SQL RPC/idempotency](EN-SQL-RPC-and-Idempotency) · [Python hooks](EN-Python-Hooks-and-Custom-Endpoints) · [Data sources](EN-Data-Sources) · [MongoDB](EN-MongoDB) · [Feature packs](EN-Feature-Packs)

[Cache](EN-Cache-and-Performance) · [Rate limits](EN-Rate-Limits-and-Protection) · [Realtime](EN-Realtime-and-Webhooks) · [Media](EN-Media-and-Files) · [Observability](EN-Observability) · [Hot reload](EN-Hot-Reload) · [cPanel](EN-cPanel-and-Passenger)

## SDK and Editor

[Clusters/bulk](EN-SDK-Clusters-and-Bulk) · [YoungLion/DDM](EN-SDK-YoungLion-and-DDM) · [Plugin API](EN-Editor-Plugins) · [Qt Creator and builds](EN-Editor-Build-and-Packaging) · [25 examples](EN-Example-Applications)

## Version contract

This documentation targets **v0.5.1**, based on the four branch commits reviewed on 17 September 2026. Technical pages link to their source files at pinned commits. Planned features are not treated as implemented, and differences between actual code and older READMEs are stated explicitly. Track later changes using the [maintenance map](EN-Wiki-Maintenance).

JSON API Forge is a **source-available** project under its own custom license. Read the [license guide](EN-License-and-Contributing) for use, private modifications, official distribution, contributions and branding rules.

**[Browse all English pages](EN-Contents)** · [Troubleshooting](EN-Troubleshooting) · [FAQ](EN-Limits-and-FAQ) · [Glossary](EN-Glossary) · [Source repository](https://github.com/YoungLionOrganization/JSON-API-Forge)


## Sources and verification

This page describes the behavior at the pinned commits below. Recheck these contracts when upgrading.

- [`main/README.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/README.md)
- [`python-library/README.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9507fa902838f66400a603cea22b271a79d4eb9c/README.md)
- [`Editor/README.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/a4b3bff9120442533da957621684f34a65fcf15a/README.md)
- [`exampleApps/README.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/9c41f781449127c3c1ca39d41f90381c08a58abf/README.md)

---

[English home](EN-Home) · [All English pages](EN-Contents) · [Version maintenance](EN-Wiki-Maintenance)
