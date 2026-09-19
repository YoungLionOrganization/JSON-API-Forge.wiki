# Getting started: purpose and products

**English** · [Türkçe](Baslangic-ve-Urunler) · [Languages / Diller](Home)

> **Scope:** JSON API Forge 0.5.1 · **Source review:** 17 September 2026 · **Language:** English

JSON API Forge is a server system built on FastAPI that expresses recurring backend tasks in numbered JSON documents. Resources, CRUD policies, database connections, SQL operations, authentication, caching and event channels are explicit configuration. Python hooks extend business logic that cannot be expressed clearly in JSON.

The goal is to make backend behavior visible, reduce repeated infrastructure code and support deployment on your own infrastructure. The application still owns its data model, authorization boundaries, business rules and deployment decisions.

## Which component should I use?

| Component | Git branch | Responsibility | Runs a backend by itself? |
|---|---|---|---|
| Server/runtime | `main` | FastAPI application, CLI, schemas, databases and HTTP surfaces | Yes, after creating an application |
| Python SDK | `python-library` | Sync/async requests, cluster routing and management clients | No |
| Desktop Editor | `Editor` | C++20/Qt 6 JSON, visual form and graph editing | No; the runtime runs separately |
| Example applications | `exampleApps` | 25 independent configuration projects | With the `main` runtime |

Branch names are case-sensitive: use **`Editor`**. These are separate product branches with their own files and CI workflows. They are not temporary feature branches awaiting a wholesale merge into `main`.

## Suggested learning path

1. [Install the server](EN-Server-Installation) and [build your first API](EN-First-API).
2. Learn [JSON merge rules](EN-Projects-and-JSON), [CRUD](EN-CRUD-and-Queries) and the [authorization model](EN-Authorization-Tenants-and-Ownership).
3. Connect with the [Python SDK](EN-SDK-Installation) or [Editor](EN-Editor-Installation).
4. Use [RPC and idempotency](EN-SQL-RPC-and-Idempotency) for multi-statement SQL work and [hooks](EN-Python-Hooks-and-Custom-Endpoints) for custom logic.
5. Before going live, follow [production deployment](EN-Production-Deployment), [observability](EN-Observability) and [known limits](EN-Limits-and-FAQ).

## Three different versions

`0.5.1` is the framework/SDK/Editor version. The `version` in `app.json` belongs to your application. The `v1` in `/api/my-service/v1` identifies your HTTP contract. Increasing one does not automatically change the others.

## Source access and official distribution

The project is **source-available**. Public source visibility does not grant unrestricted redistribution rights. Official distribution is centralized; see [license and contribution rules](EN-License-and-Contributing). This Wiki explains usage and does not replace the license.


## Sources and verification

This page describes the behavior at the pinned commits below. Recheck these contracts when upgrading.

- [`main/README.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/README.md)
- [`main/BRANCHES.md`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/BRANCHES.md)
- [`main/LICENSE`](https://github.com/YoungLionOrganization/JSON-API-Forge/blob/356106c6610ce817fb9dfb03e391c85dd1726b24/LICENSE)

---

[English home](EN-Home) · [All English pages](EN-Contents) · [Version maintenance](EN-Wiki-Maintenance)
