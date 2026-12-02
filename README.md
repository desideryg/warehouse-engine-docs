# Warehouse Engine Docs

Product and architecture documents for **Warehouse Engine**, a multi-tenant warehouse management system (WMS) offered as SaaS.

Businesses sign up, register their branches and warehouses, and run all warehouse operations in one place:
- receiving
- put-away
- inventory control
- picking, packing and dispatch
- returns
- billing

The system also supports third-party logistics (3PL) operators that hold stock for several stock owners. Every function is available through a public API, so other systems can use warehouse services as Connected Apps.

The first launch is in Tanzania. Country rules (tax, fiscal devices, ID types, languages) and industry rules (such as FMCG and pharma) live in plug-in packs, so the core stays generic.

## Documents

| Document | Version | What it covers |
| --- | --- | --- |
| [Product Requirements (PRD)](warehouse%20prd.md) | Draft v0.8 | Scope, tenancy model, onboarding and plans, functional modules, Connected Apps, country and industry packs, non-functional requirements, roadmap, Decisions Log and open questions. |
| [System Architecture](system%20architecture.md) | Draft v0.2 | Architecture decisions, the system's components, module structure, multi-tenancy and data isolation, inventory core, events and jobs, API and identity design, integrations, deployment, security, observability and delivery phases. |

## Key decisions at a glance

- **Hierarchy:** Platform → Tenant → Branch → Warehouse → Zone → Location. Every stock record carries a stock owner.
- **Plans:** Free, Starter, Growth and Enterprise, limited by warehouses, users and monthly transactions.
- **Stack:**
  - modular monolith (Java 21, Spring Boot)
  - Next.js web app
  - PostgreSQL with row-level security
  - Keycloak
  - provider-neutral managed containers
- **Integration:** a Connected Apps model. Tenants install apps and approve their access; apps get scoped OAuth2 credentials. A generic carrier interface ships in Phase 1.

The PRD's Decisions Log (§15) is the source of truth for every agreed decision. Open questions are in §16.

## Status

Both documents are drafts under active discussion. Changes to `main` go through pull requests.
