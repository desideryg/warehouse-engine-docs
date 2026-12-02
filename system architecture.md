# Warehouse Engine — System Architecture

| Field   | Value                                      |
| ------- | ------------------------------------------ |
| Status  | Draft v0.2                                 |
| Owner   | TBD                                        |
| Created | 2026-11-30                                 |
| Updated | 2026-11-30                                 |
| Related | [warehouse prd.md](warehouse%20prd.md) (PRD v0.8) |

This document describes how Warehouse Engine is built: its building blocks, how tenant isolation and inventory integrity are enforced, and how the system is deployed and operated. Requirement IDs (e.g. `INV-16`) refer to the PRD.

---

## 1. Architecture Drivers

The PRD requirements that shape the architecture most:

| Driver | Source | Architectural consequence |
| --- | --- | --- |
| Strict tenant isolation | TEN-01, NFR "Tenant isolation" | Tenant scoping enforced in the database (Row-Level Security) as well as the application; isolation test suite. |
| Inventory integrity, no negative stock | INV-01, INV-03, INV-16, NFR "Data integrity" | Append-only movement ledger plus balances updated in the same transaction; database constraints; row locking. |
| 3PL stock ownership | TEN-06, IAM-03 | `stock_owner_id` on every stock record, order and movement; owner scoping in authorisation. |
| API-first | API-01 | The web app uses the same public API as external systems. No private back-door endpoints. |
| Retry-safe floor operations on unreliable networks | DEV-03, NFR "Connectivity" | Client-generated operation IDs; idempotent commands; lightweight floor screens. |
| Plans, quotas and metering | PLN-01 to PLN-04, API-11 | Entitlement service checked on every command; usage metered from domain events. |
| Generic integration: any system connects as a Connected App | API-02 to API-15, D38 | One app registry, installation and consent model, and one credential/token mechanism. No system-specific integration code in the core. |
| Generic carrier handover from P1 | INT-09, D39 | Carrier-facing endpoints and webhooks are part of the public API; specific carrier connectors are adapters added later. |
| Country- and industry-neutral core | CPK-01 to CPK-04, PCK-01 to PCK-04, D40 | Country and industry rules live in pack modules behind extension points (SPIs). |
| Phased delivery (P1 → P3) by a small team | PRD §11 | Modular monolith; add infrastructure only when load needs it. |
| Provider-neutral hosting, region undecided | PRD §8, Open Q 2 | Containers + PostgreSQL + S3-compatible storage + Redis only; no proprietary cloud services in the core. |
| Performance targets | NFR "Performance" | Scan → confirm < 500 ms p95; stock enquiry < 1 s p95; large reports asynchronous. |
| Recovery targets | NFR "Backup" | RPO ≤ 15 min (continuous WAL archiving / point-in-time recovery), RTO ≤ 4 h. |

---

## 2. Key Architecture Decisions

| ID | Decision | Alternatives considered | Rationale |
| --- | --- | --- | --- |
| AD-01 | **Modular monolith** | Microservices; hybrid | Fastest to build and operate for one team. Strict module boundaries keep later extraction possible. |
| AD-02 | **Java 21 + Spring Boot** (current stable major), Maven, JPA/Hibernate, Flyway, Spring Modulith | NestJS, .NET, Go | Strong for transactional, rule-heavy domains. Matches the team's existing backends. |
| AD-03 | **Next.js (React, TypeScript)** for the web app | React SPA, Angular | Matches the team's existing dashboard stack. Serves office screens, floor screens and the later owner portal. |
| AD-04 | **PostgreSQL, shared schema, `tenant_id` on every tenant table, Row-Level Security** | Schema per tenant; database per tenant | Scales to thousands of tenants, including the Free tier. RLS gives a database-level safety net. Dedicated databases for Enterprise in P3. |
| AD-05 | **Provider-neutral infrastructure**: OCI containers, managed PostgreSQL, S3-compatible object storage, Redis | Commit to one cloud now | Cloud provider and region are not decided yet. Each component has an equivalent on AWS, Azure, GCP and local data centres. |
| AD-06 | **Managed container service** for deployment | Kubernetes; VMs + Docker Compose | Low operational load, horizontal scaling, rolling deploys. |
| AD-07 | **Postgres transactional outbox + Postgres-backed job runner** for async work | RabbitMQ; Kafka | No extra infrastructure in P1. Behind an abstraction, so a broker can be added when load requires it. |
| AD-08 | **Keycloak** for authentication (OIDC, MFA, SSO brokering) | Built-in Spring Security; Cognito/Auth0 | Open source and self-hosted, with no per-user fees. SSO for Enterprise (IAM-06) comes almost for free. |
| AD-09 | **Authorisation in the application**, not in Keycloak | Keycloak roles and groups | Role scopes (tenant, branch, warehouse, stock owner) are business data that change often and must be queryable. |
| AD-10 | **Backend-for-frontend (BFF)** in Next.js holds user sessions; browser never sees tokens | Tokens in browser storage | Safer token handling (httpOnly cookies). The BFF calls the same public API. |
| AD-11 | **Site Agent**: a small optional service installed at a warehouse for raw label printing (ZPL) and, in P2, desktop ERP sync (Sage, Tally) | Browser-only printing | Browsers cannot send raw jobs to network label printers or reach desktop ERPs. |
| AD-12 | **Connected Apps use OAuth2 client credentials.** Each app installation is a registered client in an authorisation server embedded in the Core API (Spring Authorization Server). Apps exchange client ID + secret for short-lived access tokens bound to the installation's tenant and scopes. | Static API keys; Keycloak clients per installation | Standard protocol for any system. Short-lived tokens. Installations, scopes and consent stay in the application database, next to tenant data. Keycloak stays focused on human users. |
| AD-13 | **Country and industry packs are compiled-in modules** implementing extension interfaces (SPIs), enabled per tenant through configuration and reference data | Country/industry `if` statements in the core; runtime-uploaded plugins | Keeps the core neutral and testable. New countries and industries are added as new modules without touching core modules. No untrusted code is loaded at runtime. |

---

## 3. System Context

```mermaid
flowchart LR
    subgraph Users
        OFF[Office users<br/>admins, managers, finance]
        FLR[Floor users<br/>handheld scanners / tablets]
        PADM[Platform staff]
        OWN[Stock Owner users<br/>P2 portal]
    end

    WE[(Warehouse Engine<br/>SaaS platform)]

    subgraph External systems
        APP[Connected Apps<br/>public and private:<br/>ERPs, our other products,<br/>partner platforms]
        TRN[Transport systems<br/>as Connected Apps via<br/>carrier interface P1]
        ACC[Accounting connectors P2<br/>QuickBooks, Odoo, Sage, Tally]
        PAY[Payments P2<br/>mobile money, cards]
        FIS[Fiscal P2<br/>via country pack:<br/>TRA EFD/VFD first]
        MSG[Email + SMS providers]
        CAR[Built-in carrier<br/>connectors P3]
    end

    OFF --> WE
    FLR --> WE
    PADM --> WE
    OWN --> WE
    APP <--> WE
    TRN <--> WE
    WE <--> ACC
    WE <--> PAY
    WE --> FIS
    WE --> MSG
    WE <--> CAR
```

---

## 4. Container View

```mermaid
flowchart TB
    BR[Browser / handheld browser]
    EXT[Connected Apps<br/>OAuth2 client credentials]
    SA[Site Agent<br/>at warehouse, optional]

    subgraph Edge
        LB[Load balancer + TLS + WAF]
        CDN[CDN for static assets]
    end

    subgraph Application
        WEB[Web app<br/>Next.js + BFF]
        API[Core API<br/>Spring Boot, role=api]
        WRK[Worker<br/>Spring Boot, role=worker]
        KC[Keycloak<br/>identity]
    end

    subgraph Data
        PG[(PostgreSQL<br/>primary + replica)]
        RD[(Redis<br/>rate limits, cache)]
        OBJ[(Object storage<br/>S3-compatible)]
    end

    PROV[Email / SMS / payment / fiscal / ERP providers]

    BR --> CDN
    BR --> LB
    EXT --> LB
    SA --> LB
    LB --> WEB
    LB --> API
    LB --> KC
    WEB -->|user token| API
    WEB -->|OIDC| KC
    API --> PG
    API --> RD
    API --> OBJ
    WRK --> PG
    WRK --> OBJ
    WRK --> PROV
    KC --> PG
```

| Container | Technology | Responsibility | Scaling |
| --- | --- | --- | --- |
| **Web app** | Next.js (App Router), TypeScript | Office UI, floor UI, platform admin UI, owner portal (P2). The BFF handles OIDC login, keeps tokens server-side and proxies calls to the Core API. | Stateless, horizontal. |
| **Core API** | Spring Boot, `role=api` | All REST endpoints (`/v1/...`): commands, queries, the app token endpoint (`/oauth2/token`), authentication of user tokens and app tokens, authorisation, tenant context, rate limiting. | Stateless, horizontal behind the LB. |
| **Worker** | Same image as Core API, `role=worker` | Outbox dispatch (webhooks, notifications), scheduled jobs (expiry status, cycle-count generation, metering, billing runs, inactivity cleanup), imports/exports, report generation, PDF/label rendering, connector sync. | Horizontal; scaled by job queue depth. |
| **Keycloak** | Keycloak (current stable) | Login (email or phone + password), MFA (TOTP; SMS OTP via extension), password policy, lockout, sessions, SSO brokering to enterprise IdPs (P3). | Two or more nodes, clustered. |
| **PostgreSQL** | PostgreSQL 16+ (managed) | System of record: all tenant and platform data, outbox, job queue, audit log. Separate database for Keycloak. | Vertical primary; read replica for reports (P2); partitioning for large tables. |
| **Redis** | Redis-compatible (managed) | API rate-limit buckets, short-lived caches (entitlements, permissions, master data), idempotency-key fast path. Never the system of record. | Single managed instance with replica. |
| **Object storage** | S3-compatible | Documents, photos, labels, PDFs, imports/exports, report files. Keys prefixed by tenant. Downloads via short-lived signed URLs. | Managed. |
| **Site Agent** | Small cross-platform service (Java or Go), outbound-only connection | Polls for print jobs and sends ZPL to local label printers. In P2, syncs with desktop ERPs (Sage, Tally). | One per warehouse that needs it. |

Core API and Worker are **one codebase and one image**, started with different roles, so domain logic is never duplicated.

---

## 5. Backend Module Structure

### 5.1 Modules

Each module maps to a PRD area, owns its tables, and exposes a small public interface. Boundaries are verified in CI with **Spring Modulith** (plus ArchUnit rules).

| Module | Responsibility | PRD |
| --- | --- | --- |
| `platform` | Tenants, lifecycle, approval checklist, plans, entitlements, subscriptions, usage metering, Free-tier rules | §5, FRE |
| `identity` | Users, tenant memberships, roles, permissions, scope assignments, support-access grants | §4.3 |
| `apps` | Connected App registry (public/private), app versions and requested scopes, platform review, installations and consent, owner-scoped installations, client credentials, token issuance, webhook subscriptions | §6.19 |
| `organisation` | Branches, warehouses, settings inheritance (tenant → branch → warehouse), stock owners | §4.2 |
| `masterdata` | Products, UoM, barcodes, tracking profiles, attributes, suppliers, customers, carriers, kits | §6.1 |
| `layout` | Zones, locations, location types and capacities, docks, putaway and allocation rule configuration | §6.2 |
| `inventory` | Movement ledger, stock balances, statuses, holds, recalls, transfers, adjustments, counts, expiry, traceability | §6.4 |
| `valuation` | Cost layers, weighted average (P1), FIFO and landed cost (P2), valuation reports | §6.5 |
| `inbound` | POs, ASNs, receipts, inspection, LPNs, putaway | §6.3 |
| `outbound` | Orders, allocation, waves, picking, packing, shipping, loads | §6.6 |
| `returns` | Customer returns (P1 basic), RMA and RTV (P2) | §6.7 |
| `tasks` | Unified task queue, assignment, interleaving (P3), productivity | §6.11 |
| `vas` | Kitting, replenishment, cross-dock (P2/P3) | §6.8–6.9 |
| `billing3pl` | Rate cards, charge events, storage snapshots, billing runs, owner invoices (P2) | §6.13 |
| `reporting` | Report queries, KPI aggregates, exports, scheduled reports | §6.15 |
| `notifications` | Templates (en/sw), channels (email, SMS, in-app), preferences | §6.16 |
| `integration` | Webhook delivery, connector framework (payments, fiscal, ERP, carriers), generic carrier interface, Site Agent protocol, file import/export | §6.17, INT-09 |
| `packs` (one module per pack) | Country packs (`pack-country-tz`, later `-ke`, `-ug`, `-rw`) and industry packs (`pack-industry-fmcg`, `-pharma`, `-coldchain`, `-electronics`) implementing the extension points in §5.4 | §7.1, §9 |
| `audit` | Append-only audit log, search and export | §6.18 |
| `shared` | Tenant context, money/quantity/UoM types, IDs, error model, outbox, idempotency | — |

### 5.2 Module rules

1. A module accesses **only its own tables**. Other modules' data is read through their public Java API or a read model, never by direct SQL or JPA joins across modules.
2. Cross-module side effects go through **domain events** (e.g. `outbound` publishes `ShipmentDispatched`; `platform` meters it, `billing3pl` charges it, `integration` sends the webhook).
3. The `inventory` module is the **only writer of stock**. Other modules request stock changes through its command API (`receive`, `move`, `allocate`, `pick`, `ship`, `adjust`, `changeStatus`, `transferOwnership`).
4. Each module has its own Flyway migration folder, applied in a fixed order through one Flyway history.
5. Package layout per module: `api` (public interface and events) · `domain` (entities, rules) · `application` (use cases) · `infrastructure` (persistence, adapters) · `web` (REST controllers).

### 5.3 Request flow (command)

```
HTTP request
 → authentication (user JWT from BFF, or app access token)
 → tenant context resolved and validated
 → rate limit (per app installation / tenant / plan)
 → idempotency check (Idempotency-Key or operation ID)
 → authorisation (permission + branch/warehouse/owner scope)
 → entitlement check (plan feature + quota)
 → use case in one DB transaction:
      SET LOCAL app.tenant_id = :tenant
      domain logic → inventory commands → state changes
      domain events → outbox rows (same transaction)
      audit records (same transaction)
 → commit → response
Worker (async): outbox → webhooks, notifications, metering, billing, connector sync
```

### 5.4 Extension points: country and industry packs

The core modules contain **no country- or industry-specific conditions** (PRD §7.1, §9). They call extension interfaces (SPIs), and pack modules implement them. Spring discovers pack implementations at startup. A **pack resolver** picks the right implementation per request: by the warehouse's country for country packs, and by the tenant's enabled packs for industry packs.

| Extension point | Called by | Country pack supplies | Industry pack supplies |
| --- | --- | --- | --- |
| `TaxRules` | `billing3pl`, `platform` (invoices) | VAT rates, exemptions, rounding | — |
| `FiscalProvider` | `integration` | Fiscal connector (TZ: TRA EFD/VFD) | — |
| `IdentifierValidator` | `platform`, `masterdata` | Tax and business ID types and formats (TZ: TIN, BRELA) | — |
| `OnboardingChecklist` | `platform` (ONB-02/04) | Required documents and checks | Licence types for regulated industries (e.g. TMDA) |
| `AddressModel` | `organisation`, `masterdata` | Regions, districts, address fields | — |
| `CalendarProvider` | `organisation`, jobs | Public holidays, time zone defaults | — |
| `LocaleBundle` | web, `notifications` | Languages, number/date/currency formats | Industry terminology (optional) |
| `TrackingDefaults` | `masterdata` | — | Default tracking profiles, required attributes |
| `LayoutDefaults` | `layout` | — | Location types, storage/temperature classes |
| `ReceivingRules` | `inbound` | — | Inspection, temperature capture, mandatory QC hold |
| `ReleaseRules` | `inventory` | — | Hold/release rules, e-signature requirements |
| `ReportPack` | `reporting` | Statutory reports (if any) | Industry KPIs and reports |

Rules:
1. Packs depend on core module APIs. Core modules never depend on packs; this is verified by architecture tests.
2. Packs may add **reference data** (seeded by Flyway in the pack's own migration folder) and **configuration defaults**. They never change stock logic, the ledger or isolation rules (PCK-02).
3. Each extension point has a **neutral default** implementation, so a tenant with no matching pack still works.
4. Adding a country (e.g. Kenya) means adding `pack-country-ke` and its reference data. No core code changes.

---

## 6. Multi-Tenancy Design

### 6.1 Tenant context

- **User requests.** The access token identifies the user. The active tenant is sent in an `X-Tenant-Id` header, set by the BFF when the user picks a tenant. The API verifies that the user has an active membership in that tenant.
- **App requests.** The access token is bound to one app installation, which belongs to exactly one tenant, plus one stock owner for owner-scoped installations. Any `X-Tenant-Id` header is ignored.
- **Jobs and events.** Every outbox row and job carries `tenant_id`. The worker sets the tenant context before running each item.
- **Platform admin.** Platform operations run under a separate platform context. Access to tenant data requires an active support-access grant (IAM-08) and is audited.

### 6.2 Database enforcement: two layers

1. **Application layer.** Repositories always filter by the tenant context, and Hibernate filters are enabled per session.
2. **Database layer (RLS).** Every tenant table has `tenant_id uuid NOT NULL` and a policy:

```sql
ALTER TABLE inventory.stock_balance ENABLE ROW LEVEL SECURITY;
ALTER TABLE inventory.stock_balance FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON inventory.stock_balance
  USING (tenant_id = current_setting('app.tenant_id', true)::uuid)
  WITH CHECK (tenant_id = current_setting('app.tenant_id', true)::uuid);
```

- The application connects as a role that **does not own the tables and has no `BYPASSRLS`**.
- `SET LOCAL app.tenant_id` is issued at the start of every transaction. All data access runs inside a transaction, read-only where possible.
- **Fail closed.** If the setting is missing, `current_setting(..., true)` returns NULL, so no rows match and inserts fail.
- Platform-wide jobs (metering roll-ups, platform analytics) use a separate, narrowly granted role and are audited.

### 6.3 Scope enforcement within a tenant

- Branch, warehouse and stock-owner scopes (IAM-02, IAM-03) are enforced in the application. The authorisation service resolves the caller's **allowed warehouse IDs and owner IDs** once per request, and every query and command applies them.
- Owner-scoped app installations and Stock Owner Users always carry exactly one `stock_owner_id`, applied as a mandatory filter.
- App installations carry the tenant-approved scopes plus any branch, warehouse or owner restrictions. These are checked the same way as user role scopes.

### 6.4 Other isolation points

| Area | Rule |
| --- | --- |
| Indexes | Every index on a tenant table starts with `tenant_id`. |
| Unique constraints | Include `tenant_id`, e.g. `(tenant_id, stock_owner_id, sku_code)`. |
| Object storage | Keys `tenants/{tenantId}/...`; access only through signed URLs issued after authorisation. |
| Cache | Keys prefixed `t:{tenantId}:`. |
| Logs, traces, metrics | `tenant_id` and `correlation_id` on every entry. |
| Noisy neighbours | Per-tenant API rate limits, per-tenant worker concurrency caps, statement timeouts, async exports for large reports. |
| Tests | An **isolation test suite** calls every endpoint with a second tenant's credentials and IDs, and must get 404/403. It runs in CI; a failure blocks release. |

### 6.5 Dedicated database option (P3)

All repositories obtain connections through a **tenant-routing data source** from day one. It returns the shared database for all tenants until P3, when an Enterprise tenant can be mapped to its own database with the same schema and migrations.

---

## 7. Inventory Core Design

This is the most critical part of the system (INV-01, INV-03, INV-16, VAL-03).

### 7.1 Ledger and balances

| Table | Purpose |
| --- | --- |
| `inventory_movement` | **Append-only ledger.** One row per change: type, quantity (base UoM), from/to location, from/to status, stock owner, product, lot, serial, LPN, unit cost, reference document, operation ID, user, device, timestamp. Never updated or deleted. |
| `stock_balance` | Current quantity per **(tenant, owner, warehouse, location, product, lot, serial, LPN, status)**, with `on_hand_qty`, `allocated_qty` and a version. Updated in the **same transaction** as the movement rows. |
| `lot`, `serial`, `lpn` | Tracking entities. Serial unique per `(tenant, owner, product, serial_no)`. |
| `cost_layer` | Weighted average per (tenant, owner, warehouse, product) in P1; FIFO layers in P2. |

**Database constraints back up the business rules:**

```sql
CHECK (on_hand_qty >= 0)                    -- INV-16: no negative stock, ever
CHECK (allocated_qty >= 0 AND allocated_qty <= on_hand_qty)
```

### 7.2 Concurrency

- Stock commands lock the affected `stock_balance` rows with `SELECT ... FOR UPDATE`, always in a **deterministic key order** to avoid deadlocks, then validate, write movements and update balances.
- Allocation takes candidate balances in strategy order (FEFO/FIFO/LIFO, WH-05) with `FOR UPDATE SKIP LOCKED`. Concurrent allocations therefore don't block each other, and none can double-allocate.
- If a constraint check fails (e.g. a race would push stock negative), the transaction rolls back and returns a business error, never a partial write.

### 7.3 Idempotency (DEV-03, INT-03)

- Floor screens generate an **operation ID** (UUID) per scan action. API clients send an `Idempotency-Key` header.
- Both are stored in `idempotency_record (tenant_id, key, request_hash, response, created_at)` with a unique constraint, written in the same transaction as the command.
- A retry with the same key returns the stored response without re-executing. The same key with a different body returns `409`.

### 7.4 Integrity checks

- **Nightly reconciliation job** per tenant: recompute balances from the ledger and compare. Any mismatch raises a P1 alert.
- Status changes (QC hold, quarantine, expired, recalled) are movements, so history and as-of-date reports (RPT-04) come from the ledger.
- **As-of-date stock** = current balance minus movements after the date. Monthly **balance snapshots** keep this fast.

### 7.5 Growth

- `inventory_movement` and `audit_log` are **range-partitioned by month** from the start. Old partitions can later move to cheaper storage.
- Read-heavy enquiries use covering indexes on `stock_balance`. Movement history queries always include a date range.

---

## 8. Documents, Workflows and Events

### 8.1 Document state machines

Receipts, outbound orders, transfers, returns, counts, waves and billing runs each have an explicit **state machine** (PRD OUT-02 and others). Transitions are methods on the aggregate that check the current state and permissions. Each transition:
- writes the new state,
- publishes a domain event (e.g. `OrderAllocated`, `ReceiptCompleted`),
- writes an audit record.

### 8.2 Events and outbox

```mermaid
flowchart LR
    UC[Use case<br/>in DB transaction] -->|same commit| OB[(event_publication<br/>outbox table)]
    OB --> W[Worker dispatcher]
    W --> L1[In-process listeners<br/>metering, billing, tasks,<br/>notifications, reporting]
    W --> WH[Webhook deliveries]
    W --> CN[Connector sync<br/>ERP, fiscal, payments]
```

- **Spring Modulith's event publication registry** is the transactional outbox: events are stored in the same commit as the business change and delivered **at least once**.
- Listeners are **idempotent**, keyed by event ID.
- **Webhooks** (INT-02): a `webhook_delivery` row per subscriber and event, signed with an HMAC-SHA256 header that includes a timestamp. Retries use exponential backoff (up to 24 h), then the delivery is marked failed. Deliveries can be replayed manually, and the log is visible to tenants.
- The event bus sits behind an interface, so an external broker (e.g. RabbitMQ) can replace the in-database dispatcher later without changing modules.

### 8.3 Background jobs

A Postgres-backed job runner (**JobRunr or db-scheduler**, to be chosen in a spike) runs:

| Job | Schedule |
| --- | --- |
| Expiry status updates, near-expiry alerts | Daily per warehouse time zone |
| Cycle-count task generation | Per count plan |
| Usage metering roll-up, quota warnings (80%) | Hourly |
| Free-tier period and inactivity checks (FRE-03, FRE-04) | Daily |
| Ledger/balance reconciliation | Nightly |
| Monthly balance snapshots | Monthly |
| Scheduled reports, large exports, imports | On demand / scheduled |
| 3PL storage snapshots and billing runs (P2) | Daily / per billing period |
| Connector sync (ERP, fiscal retries) (P2) | Continuous / scheduled |

Jobs carry `tenant_id`, have per-tenant concurrency limits, and are safe to retry.

---

## 9. API Design

| Topic | Design |
| --- | --- |
| Style | REST, JSON over HTTPS, resource-oriented, `/v1/...`. Commands that are not plain CRUD are action endpoints, e.g. `POST /v1/outbound-orders/{id}/allocate`. |
| Contract | OpenAPI generated from code (springdoc). The published spec is checked in CI for **breaking changes** against the last release. |
| Versioning | Additive changes within `v1`. Breaking changes require `v2`, with at least 12 months of deprecation notice. |
| Authentication | User calls: OIDC access token (JWT from Keycloak), passed by the BFF. App calls: OAuth2 access token from `/oauth2/token` (client credentials grant), sent as `Authorization: Bearer`. |
| App credentials | One client per app installation. Client secrets are generated by the platform, shown once and stored hashed. Optional IP allowlist, expiry and rotation (two active secrets during rotation). Access tokens last about 15 minutes and carry installation ID, tenant ID, approved scopes and restrictions (API-05). Uninstalling revokes the client, and tokens are rejected on their next use (API-07). |
| Rate limits | Token buckets per app installation and per tenant, sized by plan (API-11). Stored in Redis (Bucket4j). `RateLimit-*` headers on every response; `429` when exceeded. |
| Idempotency | `Idempotency-Key` header on all `POST`/`PATCH` writes (§7.3). |
| Pagination | Cursor-based (`?cursor=…&limit=…`), maximum page size enforced. |
| Errors | RFC 9457 `application/problem+json`, with stable error codes, e.g. `INSUFFICIENT_STOCK`, `QUOTA_EXCEEDED`, `LOT_ON_HOLD`. |
| Correlation | `X-Correlation-Id` accepted or generated, returned, and propagated to logs and traces. |
| Time | ISO-8601 UTC in the API. Warehouse time zone is returned where relevant. |
| Sandbox | A separate sandbox environment (own database) where publishers and tenants register, install and test apps with test data (API-13). |

The web app's BFF calls exactly these endpoints (API-01). Any capability the UI needs is added to the public API first.

---

## 10. Identity and Access

### 10.1 Authentication (Keycloak)

- **Realms:** `tenants` (all tenant users, including stock owner users from P2) and `platform` (platform staff, mandatory MFA).
- **Login:** email or phone + password; TOTP MFA; SMS OTP as a fallback via a Keycloak authenticator extension connected to the SMS provider (IAM-05, LOC-06). Password policy, brute-force lockout and session management are configured in Keycloak (IAM-07).
- **Tokens:** short-lived access tokens (about 5 min). Refresh tokens are held only by the BFF in a server-side session, referenced by an httpOnly, Secure, SameSite cookie.
- **Enterprise SSO (P3):** Keycloak identity brokering to the tenant's OIDC/SAML provider, mapped to the tenant by email domain.
- Keycloak knows **who** the user is. It does not know which tenants, roles or scopes the user has.

### 10.2 Authorisation (application)

```
User ──< Membership (tenant, status) ──< RoleAssignment (role, scope_type, scope_ids, owner_ids)
Role ──< Permission (e.g. inventory.adjust.approve)
ConnectedApp (public | private) ──< AppInstallation (tenant, approved scopes, warehouse_ids, owner_ids) ── OAuth2 client
```

- Permissions are evaluated per request and cached in Redis per (user, tenant) with short expiry. Any role change invalidates the cache entry.
- **Approval/dual-control rules** (IAM-09) are part of the domain: the use case checks thresholds and creates a pending approval instead of executing.
- **Support access** (IAM-08): a time-boxed grant row created by the tenant. Platform staff requests carry an impersonation flag, and every action is audited with both identities.

---

## 11. Web Application

| Topic | Design |
| --- | --- |
| Framework | Next.js App Router, TypeScript, shared component library. |
| Experiences | **Office** (desktop dashboards, configuration, reports) and **Floor** (scan-first screens for receive, putaway, pick, pack, count, move). P2 adds the **Owner Portal**. All are served from the same app, with separate route groups and layouts. |
| API client | Generated from the OpenAPI spec. Server state via TanStack Query. |
| i18n | English and Swahili at launch (LOC-01) through message catalogues. Locale-aware dates, numbers and currency. Translations are complete before release. |
| Floor screens | Minimal JavaScript per screen. Large touch targets. Keyboard-wedge scanner input captured by a focused input handler. Camera scanning fallback via a browser barcode library. Audio and vibration feedback. Works at 360 px width. |
| Retry-safe actions | Each scan action gets an operation ID. On network failure the screen retries automatically with the same ID and shows a clear pending/failed state, so actions are never posted twice (DEV-03). |
| Performance | Floor routes have a strict bundle budget, static assets on a CDN, and API calls kept to one per scan step. |
| Accessibility | WCAG 2.1 AA for office screens. |

**Printing**

- **PDF** documents (pick lists, delivery notes, labels as PDF) are generated server-side by the worker, stored in object storage and opened or printed from the browser.
- **ZPL** labels for network label printers go through the **Site Agent**: the API queues a print job for a registered printer; the agent at the warehouse polls over HTTPS (outbound only, no inbound firewall rules), sends the ZPL to the printer, and confirms. Without an agent, labels fall back to PDF.

---

## 12. Integrations Architecture

All external integrations use one **connector framework** in the `integration` module (ports and adapters):

| Port | Adapters | Phase |
| --- | --- | --- |
| `NotificationChannel` | Email provider (SMTP/API), SMS aggregator, in-app | P1 |
| `PaymentProvider` | Mobile money (M-Pesa, Airtel Money, Mixx by Yas, MTN MoMo) via aggregator or direct APIs; card gateway | P2 |
| `FiscalProvider` | Supplied by country packs: TRA EFD/VFD first; KRA eTIMS, URA EFRIS, RRA EBM as markets open | P2 |
| `AccountingConnector` | QuickBooks Online, Odoo (cloud APIs); Sage, Tally (through the Site Agent) | P2 |
| `CarrierConnector` | Built-in connectors to specific carriers (rates, labels, tracking), on the same model as the generic carrier interface below | P3 |
| `CommerceConnector` | Shopify, WooCommerce, marketplaces | P3 |

Rules for every connector:
- Calls run in the **worker**, never inside a user's request transaction. They are driven by outbox events or jobs.
- Each call has **timeouts, retries with backoff, circuit breakers** (Resilience4j) and a per-tenant connector log.
- Credentials are stored encrypted per tenant and never returned by the API.
- **Graceful degradation.** If a provider is down, work is queued and retried. For example, invoices wait for fiscalisation, and the warehouse keeps operating.

### 12.1 Connected Apps flow

```mermaid
sequenceDiagram
    participant Pub as App publisher
    participant PA as Platform Admin
    participant TA as Tenant admin
    participant WE as Warehouse Engine
    participant App as Connected App

    Pub->>WE: Register public app (scopes, webhooks)
    PA->>WE: Review and publish
    TA->>WE: Install app, approve and narrow scopes
    WE-->>TA: Client ID + secret (shown once)
    TA->>App: Configure credentials
    App->>WE: POST /oauth2/token (client credentials)
    WE-->>App: Access token (installation, tenant, scopes)
    App->>WE: GET/POST /v1/... with Bearer token
    WE-->>App: Webhooks for subscribed events (HMAC-signed)
```

Private apps follow the same flow, except that the tenant admin registers the app and no platform review is needed.

### 12.2 Generic carrier interface (P1)

Carrier handover is part of the public API, so **any transport system installed as a Connected App** with the `carrier:shipments` scope can take shipments, with no carrier-specific code:

| Step | Mechanism |
| --- | --- |
| 1. Shipment assigned to a carrier | The carrier is master data. The shipment stores carrier, service level and package details. |
| 2. Handover to the carrier app | `shipment.ready_for_carrier` webhook to the installed carrier app, or polling `GET /v1/carrier/shipments?status=ready`. |
| 3. Consignment accepted | The app calls `POST /v1/carrier/shipments/{id}/consignment` with tracking number and optional label (PDF/ZPL, stored in object storage and printed at packing). |
| 4. Tracking updates | `POST /v1/carrier/shipments/{id}/events` with status (picked up, in transit, delivered, failed), timestamp, location and POD files. |
| 5. Completion | `delivered` marks the shipment and order Delivered and attaches the POD. `failed` creates an expected return (RET-01). |
| No app | Warehouse users record tracking number, status and POD manually through the same endpoints from the UI. |

Built-in carrier connectors (P3) are `CarrierConnector` adapters that drive the same shipment state through the same internal commands.

---

## 13. Reporting and Analytics

| Phase | Approach |
| --- | --- |
| P1 | Operational reports query the primary database with read-only transactions, tenant/scope filters and statement timeouts. Large results (above ~100k rows) run as **async export jobs**, with the file delivered via object storage and a notification. KPI tiles read from **aggregate tables** refreshed by jobs. |
| P2 | Reports and exports move to a **read replica**. Full KPI set. Platform analytics. |
| P3 | Custom report builder and BI connector, via a governed read-only reporting schema or a separate analytics store, e.g. a columnar database fed from the outbox. |

---

## 14. Deployment Architecture

### 14.1 Environments

| Environment | Purpose |
| --- | --- |
| `dev` | Shared development, deployed on every merge to main. |
| `staging` | Production-like; release candidates, end-to-end and load tests. |
| `sandbox` | Customer-facing API sandbox (API-09), with its own database and periodic data reset. |
| `prod` | Production. |

### 14.2 Production topology

```mermaid
flowchart TB
    U[Users and systems] --> DNS[DNS] --> WAF[WAF + Load balancer<br/>TLS termination]
    WAF --> WEBx[Web app containers x2+]
    WAF --> APIx[Core API containers x2+]
    WAF --> KCx[Keycloak containers x2]
    WRKx[Worker containers x1+]
    APIx --> PGp[(PostgreSQL primary<br/>HA standby, PITR)]
    WRKx --> PGp
    PGp --> PGr[(Read replica, P2)]
    APIx --> RDS[(Redis)]
    APIx --> S3[(Object storage)]
    WRKx --> S3
    KCx --> PGk[(Keycloak DB)]
    SEC[Secrets manager] -.-> APIx & WRKx & WEBx & KCx
    OBS[Observability stack] -.-> APIx & WRKx & WEBx & KCx
```

- At least **two availability zones**. The managed PostgreSQL has a synchronous standby for HA and **continuous WAL archiving for point-in-time recovery** (RPO ≤ 15 min).
- **Rolling deploys** of stateless containers. Database migrations follow **expand/contract** so old and new versions can run side by side (zero downtime).

### 14.3 Provider-neutral mapping

| Component | AWS | Azure | GCP | Self-hosted / local DC |
| --- | --- | --- | --- | --- |
| Containers | ECS Fargate | Container Apps | Cloud Run | Docker Swarm / Nomad / Kubernetes |
| PostgreSQL | RDS / Aurora PostgreSQL | Azure Database for PostgreSQL | Cloud SQL / AlloyDB | Patroni cluster |
| Redis | ElastiCache | Azure Cache for Redis | Memorystore | Redis / Valkey |
| Object storage | S3 | Blob Storage (S3 gateway or SDK adapter) | Cloud Storage (S3 interop) | MinIO |
| Secrets | Secrets Manager | Key Vault | Secret Manager | HashiCorp Vault |
| LB / WAF | ALB + WAF | Front Door / App Gateway | Cloud Load Balancing + Armor | Nginx/Traefik + ModSecurity |

Cloud provider and region are chosen in a spike that measures latency from Dar es Salaam and Nairobi, compares cost, and gets legal confirmation of the Tanzania PDPA cross-border conditions (PRD Open Question 2).

---

## 15. Security Architecture

| Area | Controls |
| --- | --- |
| Transport | TLS 1.2+ everywhere, HSTS, TLS to the database and Redis. |
| Data at rest | Storage-level encryption (database, object storage, backups). Connector credentials and webhook secrets additionally encrypted with an application key from the secrets manager. |
| Tenant isolation | §6: RLS, application filters, isolation test suite. |
| Database roles | `app_rw` (no table ownership, no BYPASSRLS); `app_migrator` (migrations only, CI/CD); `platform_jobs` (narrow grants, audited); `audit_writer` (insert-only on the audit log). |
| Audit log | Append-only: the app role has `INSERT`/`SELECT` only. Monthly partitions. Optional export to write-once storage (P2). |
| Connected Apps | Public apps reviewed before publishing. Per-installation OAuth2 clients with hashed secrets, short-lived tokens, tenant-approved scopes, and immediate revocation on uninstall (API-03 to API-07). |
| Web | BFF pattern (no tokens in the browser), CSP, CSRF protection on BFF routes, secure cookies. |
| Application | OWASP ASVS Level 2 target. Input validation at the API boundary. Dependency and container image scanning, and SAST, in CI. Annual penetration test. |
| Secrets | In the secrets manager; never in images or repositories. Rotated regularly. |
| Personal data | Minimised. Masked in logs. Per-tenant export and deletion (TEN-09). |

---

## 16. Observability and Operations

- **OpenTelemetry** instrumentation in the API, worker and web app, feeding a provider-neutral stack (e.g. Prometheus/Grafana, Loki, Tempo) or the cloud equivalent.
- **Structured JSON logs** with `tenant_id`, `user_id`/`api_key_id`, `correlation_id`. Personal data is masked.
- **Metrics:** request rate, errors and latency per endpoint; scan-action p95; job queue depth and age; outbox lag; webhook failure rate; database pool usage; reconciliation mismatches.
- **SLOs and alerts:** availability 99.5% (P1) / 99.9% (P2); scan → confirm p95 < 500 ms; stock enquiry p95 < 1 s; outbox lag < 1 min.
- **Per-tenant dashboards** for support: usage, errors, slow queries, app installation activity.
- **Runbooks** for restore, failover, tenant data export and deletion, key rotation, and incident response.

---

## 17. Data Management

| Topic | Approach |
| --- | --- |
| Migrations | Flyway, per-module folders, one history. Append-only migrations (no editing applied ones). Expand/contract for zero-downtime changes. Hibernate `ddl-auto=validate`. |
| Identifiers | UUIDv7 primary keys (time-ordered, index-friendly). Human-readable document numbers per tenant and warehouse, e.g. `RCV-DAR1-000123`. |
| Money and quantity | Decimal types only, never floating point. Currency code on every amount. Quantities stored in base UoM with the original UoM recorded. |
| Time | UTC in the database (`timestamptz`); warehouse time zone applied for display and for business-day logic. |
| Backups | Automated daily snapshots kept for 35 days, plus PITR. Quarterly restore drills (NFR). |
| Retention | Ledger and audit kept for the life of the tenant plus the legal retention period. Closed tenants deleted after the grace period by a deletion job that removes database rows, object-storage prefixes and caches, and produces a deletion certificate. |
| Tenant export | Full export job (CSV/JSON + documents) packaged in object storage (TEN-09). |

---

## 18. Testing Strategy

| Level | Scope | Tooling |
| --- | --- | --- |
| Unit | Domain rules: allocation strategies, state machines, UoM conversions, costing | JUnit |
| Module | Use cases against a real PostgreSQL, including RLS | Spring Boot tests + Testcontainers |
| Architecture | Module boundaries; no cross-module table access | Spring Modulith verification, ArchUnit |
| Tenant isolation | Every endpoint with cross-tenant IDs and credentials | Dedicated CI suite (release-blocking) |
| Concurrency | Parallel allocation, picking and adjustment on the same stock; negative stock must be impossible | Multi-threaded integration tests |
| API contract | OpenAPI breaking-change check; webhook payload schemas | CI diff tool |
| End-to-end | Key flows in English and Swahili: receive → putaway → allocate → pick → pack → ship; returns; counts | Playwright |
| Performance | NFR targets with realistic tenant counts and data volumes | Load tests in staging before each phase release |

---

## 19. CI/CD

1. Trunk-based development with short-lived branches and pull requests.
2. PR pipeline: build → unit and module tests → Modulith/ArchUnit checks → isolation suite → OpenAPI breaking-change check → SAST and dependency scan → container image build and scan.
3. Merge to main deploys automatically to `dev`. Release candidates are promoted to `staging` (E2E and load tests), then to `prod` with manual approval.
4. Database migrations run as a separate step before the rolling deploy of the application.
5. **Feature flags** are part of plan entitlements (PLN-01) and phase gating, stored in the platform database, not in code branches.

---

## 20. Architecture by Phase

| Component | P1 | P2 | P3 |
| --- | --- | --- | --- |
| Modular monolith (API + worker), Next.js web + BFF, Keycloak | ✔ | | |
| PostgreSQL (HA, PITR), RLS, Redis, object storage | ✔ | Read replica | Dedicated DB option |
| Outbox + Postgres job runner | ✔ | | Broker if load requires |
| Public API, Connected Apps (registry, installations, OAuth2), webhooks, sandbox | ✔ | Owner-scoped installations | SDKs |
| Generic carrier interface (manual + app-based) | ✔ | | Built-in carrier connectors |
| Country packs | Tanzania | Multi-country tenants | More countries as markets open |
| Industry packs | FMCG, Pharma | Agri/Cold Chain, Electronics | |
| Site Agent | ZPL printing | Desktop ERP sync | RFID / IoT bridge |
| Connectors | Email, SMS | Payments, TRA fiscal (Tanzania pack), QuickBooks Online, Odoo, Sage, Tally | Carriers, e-commerce |
| Native Android app | | ✔ (same public API) | Offline sync |
| Reporting | Primary DB + aggregates | Replica, full KPIs | BI connector / analytics store |
| SSO for Enterprise | | | ✔ (Keycloak brokering) |

---

## 21. Risks and Open Technical Questions

| # | Item | Notes / next step |
| --- | --- | --- |
| 1 | **Cloud provider and region** not chosen | Spike: latency from Dar es Salaam and Nairobi, cost, PDPA confirmation. Architecture is provider-neutral, so this does not block development. |
| 2 | **RLS performance and pitfalls** | Benchmark early with production-like data. Ensure every query runs in a transaction with `SET LOCAL`. Watch the effect of policies on query plans. |
| 3 | **Job runner choice** | JobRunr vs db-scheduler: compare features, licensing and dashboard in a spike. |
| 4 | **SMS OTP in Keycloak** | Needs an authenticator extension and an SMS provider. Choose a Tanzanian SMS aggregator. |
| 5 | **Site Agent** | Language, packaging (Windows/Linux service), auto-update and secure registration need a design spike before P1 printing work. |
| 6 | **Large tenants on shared DB** | Monitor per-tenant load. Partitioning and the tenant-routing data source keep the dedicated-DB path open. |
| 7 | **Floor UX on low-end Android browsers** | Field-test early with real scanners on 3G-grade networks. This also informs the P2 native app. |

---

## 22. Glossary

| Term | Meaning |
| --- | --- |
| **BFF** | Backend-for-frontend: server part of the web app that handles login sessions and calls the API on the user's behalf. |
| **Connected App** | Any external system registered on the platform (public or tenant-private) that a tenant installs and authorises to use the API. |
| **Country / industry pack** | A module that supplies country-specific (tax, fiscal, identifiers, addresses) or industry-specific (tracking, storage, release rules) behaviour through extension points. |
| **Modular monolith** | One deployable application divided into strictly separated modules. |
| **Outbox** | Table where events are stored in the same transaction as the business change, then delivered asynchronously. |
| **PITR** | Point-in-time recovery: restoring the database to any moment within the retention window. |
| **RLS** | PostgreSQL Row-Level Security: database-enforced row filtering per tenant. |
| **Site Agent** | Optional small service at a warehouse for label printing and desktop ERP sync. |
| **SKIP LOCKED** | PostgreSQL locking option that lets concurrent transactions skip rows already locked by others. |
