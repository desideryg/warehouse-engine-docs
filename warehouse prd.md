# Warehouse Engine — Product Requirements Document

| Field   | Value                         |
| ------- | ----------------------------- |
| Status  | Draft v0.8                    |
| Owner   | TBD                           |
| Created | 2026-11-30                    |
| Updated | 2026-11-30                    |
| Scope   | Full vision, phased (P1–P3)   |
| Launch  | Tanzania, then East Africa    |

---

## 1. Overview

Warehouse Engine is a multi-tenant, cloud-hosted Warehouse Management System (WMS) sold as SaaS. Businesses sign up, register their company, branches and warehouses, invite staff, and run every warehouse operation on one platform: receiving, storage, inventory control, order fulfilment, returns, and billing.

The platform serves two kinds of tenant:

- **Own-stock operators.** Retailers, distributors, manufacturers and hospitals that store their own goods.
- **Third-party logistics providers (3PLs).** Warehouse operators that store goods owned by their customers and bill them for storage and handling.

The target market is East Africa. **Tanzania is the launch country**, followed by Kenya, Uganda, Rwanda and neighbouring countries. Target industries are FMCG and distribution, pharma and medical, agriculture and cold chain, and electronics and spare parts.

### 1.1 Problem

- Many East African warehouses run on spreadsheets, paper and ERP stock modules that do not model physical locations, lots, expiry or picking workflows. This causes stock losses, expired goods, slow fulfilment and poor traceability.
- Enterprise WMS products are expensive, slow to implement, priced in foreign currencies and not localised for regional payment methods, tax rules or connectivity conditions.
- 3PLs have no affordable tool to keep each customer's stock separate, give those customers visibility, and bill them accurately.

### 1.2 Vision

A configurable, self-service WMS that a small distributor can start using in a day and that a multi-branch 3PL or pharma distributor can scale on, priced and localised for the region.

---

## 2. Goals and Non-Goals

### 2.1 Goals

1. Cover the full warehouse lifecycle (inbound, storage, inventory control, outbound, returns) with accurate, location-level, real-time stock.
2. Strict tenant isolation: no tenant can see or affect another tenant's data.
3. Native 3PL support: stock ownership is in the data model from day one, and storage and handling billing follows in a later phase.
4. Industry-grade traceability: lots, expiry, serial numbers, recalls, temperature zones.
5. Self-service onboarding with platform approval, and flexible subscription pricing.
6. Localisation for East Africa: multi-currency, English and Swahili, regional tax and fiscal-invoice rules, mobile-money payments.
7. Open integration: public API, webhooks, ERP and accounting connectors, carriers, e-commerce.

### 2.2 Non-Goals

- **Full ERP or accounting.** The system values inventory but does not keep a general ledger. Financial postings are exported or synced to the client's ERP.
- **Sales, CRM and procurement negotiation.** Orders come in from the client's systems or are entered manually. The system does not manage quotes, pricing or supplier sourcing.
- **Transport management (TMS).** Route planning and fleet management are out of scope. A generic carrier interface lets any transport system receive shipments and report tracking (P1, INT-09). Built-in connectors to specific carriers come in P3.
- **Manufacturing execution.** Kitting and simple assembly are in scope. Production planning and bills of materials beyond kits are not.
- **Native mobile app in v1.** P1 is a responsive web app usable on handheld scanner browsers. A dedicated mobile app follows in P2.

---

## 3. Users and Personas

| Persona | Belongs to | Primary needs |
| --- | --- | --- |
| **Platform Super Admin** | Platform operator | Approve tenants, manage plans and pricing, monitor platform health, support. |
| **Platform Support Agent** | Platform operator | View tenant configuration (with consent and audit), troubleshoot, impersonate under audit. |
| **Tenant Owner / Admin** | Tenant | Register the company, branches and warehouses; manage users, roles and subscription; configure settings. |
| **Branch Manager** | Tenant | Oversee several warehouses in a branch, view consolidated stock and KPIs, approve transfers. |
| **Warehouse Manager** | Tenant | Configure the warehouse layout and rules, assign work, monitor throughput and accuracy. |
| **Supervisor / Team Lead** | Tenant | Release waves, assign tasks, resolve exceptions, approve adjustments. |
| **Receiver / Inbound Clerk** | Tenant | Receive against PO/ASN, capture lots, serials and expiry, inspect, put away. |
| **Picker / Packer / Dispatcher** | Tenant | Execute pick tasks, pack, label and dispatch shipments. |
| **Inventory Controller** | Tenant | Cycle counts, adjustments, holds, recalls, transfers. |
| **Finance / Billing User** | Tenant | Inventory valuation, 3PL customer invoicing, subscription payments. |
| **Auditor / Viewer** | Tenant | Read-only access to stock, history and audit trails. |
| **Stock Owner User** (P2) | 3PL's customer | View own stock, place orders and ASNs, download reports and invoices through the Owner Portal. |
| **Connected App** | Any external system: a tenant's ERP, our other products, partner platforms | Machine access through an installed Connected App with tenant-approved scopes: stock and tracking, inbound and outbound orders, carrier interface, master data (Section 6.19). |
| **App Publisher** | Partner or our own product team | Registers a public app, passes platform review, and publishes it to the Connected Apps catalogue. |

---

## 4. Tenancy and Organisational Model

### 4.1 Hierarchy

```
Platform
└── Tenant (client company; subscription holder; isolation boundary)
    ├── Branches (business or regional unit)
    │   └── Warehouses (physical site; own time zone, address, calendar)
    │       ├── Zones (e.g. Receiving, Bulk, Pick-face, Cold 2–8°C, Quarantine, Dispatch)
    │       │   └── Aisles → Racks/Bays → Levels → Bins  (storage locations)
    │       └── Docks / Doors, Staging areas, Yard (P3)
    ├── Stock Owners (the tenant itself by default; a 3PL adds its customers)
    ├── Users, Roles, Permissions
    └── Master data: Products, Units of Measure, Suppliers, Customers, Carriers
```

### 4.2 Rules

| ID | Requirement | Phase |
| --- | --- | --- |
| TEN-01 | Every business record belongs to exactly one tenant. Every query, API call, report, export, background job and file is scoped to that tenant. | P1 |
| TEN-02 | A tenant has one or more branches. A branch has one or more warehouses. A warehouse belongs to exactly one branch. | P1 |
| TEN-03 | Warehouses can be moved between branches without losing history. | P2 |
| TEN-04 | Each warehouse has its own address, GPS coordinates, time zone, working calendar (shifts and holidays), default currency and settings that can override tenant defaults. | P1 |
| TEN-05 | Configuration is inherited Tenant → Branch → Warehouse, with overrides at each level, e.g. allocation strategy, lot and expiry rules, approval thresholds. | P1 |
| TEN-06 | **Stock owner model.** Every stock record, order and movement carries a `stock_owner`. When a tenant is created, a default stock owner representing the tenant is created with it. 3PL tenants can add further owners (their customers). | P1 |
| TEN-07 | A product can be owner-specific, which is the usual case for 3PL, or shared across owners. The same SKU code can exist under different owners. | P1 |
| TEN-08 | Stock of different owners can share a location only if the warehouse allows mixed-owner locations. The default is not to allow it. | P1 |
| TEN-09 | Tenant data can be exported in full (self-service) and permanently deleted on contract end, after a retention grace period. | P2 |

### 4.3 Access Scoping

| ID | Requirement | Phase |
| --- | --- | --- |
| IAM-01 | Role-based access control with system roles (Section 3) and tenant-defined custom roles built from granular permissions, e.g. `inbound.receive`, `inventory.adjust.approve`. | P1 |
| IAM-02 | A role assignment is scoped to **tenant**, **branch(es)** or **warehouse(s)**. A user sees only data inside their scope. | P1 |
| IAM-03 | A user can be restricted to specific stock owners. This is mandatory for Stock Owner Users and optional for 3PL staff dedicated to one customer. | P1 (model), P2 (portal) |
| IAM-04 | One person (email or phone) can belong to several tenants and switch between them. Each tenant membership has its own roles. | P2 |
| IAM-05 | Login by email or phone plus password, with optional or enforced MFA (TOTP authenticator app, SMS OTP fallback). Tenant admins can enforce MFA per role. | P1 |
| IAM-06 | SSO via OIDC/SAML for enterprise-plan tenants. | P3 |
| IAM-07 | Password policy, lockout after failed attempts, session timeout, and device/session management with remote logout. | P1 |
| IAM-08 | Platform staff access tenant data only through an audited support-access flow. The tenant can grant or revoke support access, and every action taken is logged. | P1 |
| IAM-09 | Sensitive actions (stock adjustment, write-off, price or cost change, inventory release from quarantine) can require approval or dual control, with thresholds set per tenant. | P1 |

---

## 5. Platform and Tenant Lifecycle

### 5.1 Onboarding: self-service with approval

| ID | Requirement | Phase |
| --- | --- | --- |
| ONB-01 | Public sign-up: company name, country, contact person, email and phone (verified by OTP), business registration number, TIN/VAT number, tenant type (own-stock or 3PL), selected plan. | P1 |
| ONB-02 | **Mandatory document upload,** as defined by the tenant's **country pack** (Section 9). Tanzania: BRELA business registration (certificate of incorporation or business name registration) and TIN certificate. The **industry licence** defined by the tenant's industry pack is additionally mandatory for regulated tenants, e.g. TMDA / Pharmacy Council licence for pharma in Tanzania, and optional for others. | P1 |
| ONB-03 | A new tenant starts in **Pending Approval**. The tenant can log in and configure master data and layout (sandbox mode), but cannot post live transactions until approved. | P1 |
| ONB-04 | The Platform Admin reviews the application against an **approval checklist** and then approves, rejects with a reason, or requests more information. The tenant is notified by email and SMS. The checklist comes from the country and industry packs. Tanzania: (1) email and phone verified by OTP; (2) BRELA registration document reviewed and the company name matches; (3) TIN certificate reviewed and the TIN matches the application; (4) industry licence reviewed and still valid, for regulated tenants. Each check, the reviewer and the outcome are recorded in the audit log. | P1 |
| ONB-05 | Guided setup wizard: company profile → branches → warehouses → zones and locations (manual, bulk CSV import or generator, e.g. "Aisles A–F, 10 bays, 5 levels") → products (CSV import) → users → integrations. | P1 |
| ONB-06 | Optional free trial of paid plans (Starter, Growth) for approved tenants. Length is configurable per plan. When the trial ends without payment, the tenant drops to the Free tier if usage fits its quotas; otherwise it moves to Past Due. | P1 |
| ONB-07 | Demo data option for evaluation, removable in one click. | P2 |
| ONB-08 | **TIN verification is manual.** The Platform Admin checks the uploaded TIN certificate against the application. No automatic TRA validation is planned. To help the reviewer, the system checks TIN format and flags any TIN already used by another tenant. | P1 |
| ONB-09 | Licence expiry tracking for regulated tenants: reminders before expiry. On expiry, the platform flags the tenant for review; it does not suspend automatically. | P2 |

### 5.2 Tenant statuses

`Pending Approval` → `Active (Trial)` → `Active` → `Past Due` → `Suspended` → `Closed`

- **Past Due:** full access, with banners and notices. The grace period is configurable.
- **Suspended:** read-only. Users can view and export data but cannot post transactions. API writes are rejected.
- **Closed:** data is retained for N days (configurable), then permanently deleted. A deletion certificate is issued.

### 5.3 Plans, pricing and metering

Pricing is hybrid. Each **tiered plan** (e.g. Starter, Growth, Enterprise) combines the following:

| Component | Description |
| --- | --- |
| Base fee | Monthly or annual subscription fee for the plan. |
| Included quotas | Number of warehouses, active users and transactions included in the plan. |
| Per-warehouse add-on | Price per warehouse above the quota. |
| Per-user add-on | Price per active user above the quota. |
| Per-transaction usage | Overage price per billable transaction above the quota. |
| Feature flags | Modules unlocked by tier, e.g. 3PL billing, owner portal, wave picking, SSO, advanced analytics, API rate limits. |

**Plan tiers.** The quotas and feature split below are the initial proposal. Prices are **TBD** and will be set in a separate pricing document.

| Tier | Warehouses | Users | Transactions / month | Features |
| --- | --- | --- | --- | --- |
| **Free** | 1 | 2 | 100 | Core WMS (inbound, inventory, outbound, basic returns, core reports). No API or webhooks. Community/email support. No add-ons; the tenant must upgrade to exceed quotas. |
| **Starter** | 1 | 5 | 500 | Core WMS, **limited Connected Apps** (few installations, low rate limit, no webhooks), scheduled reports, email support. Add-ons available. |
| **Growth** | 3 | 20 | 3,000 | Starter plus **full API and webhooks**, ERP connector, batch/wave picking, replenishment, full returns (RMA), kitting. |
| **Enterprise** | Custom | Custom | Custom | Growth plus 3PL billing, Stock Owner Portal, SSO, advanced analytics/BI, dedicated support and SLA. |

- Feature availability by tier is limited by phase: a feature listed for a tier is available only once its phase ships.
- Free-tier tenants still go through the approval checklist (ONB-04).- When a Free tenant reaches a quota, the system blocks further transactions of that type until the next period or an upgrade, and gives clear in-app notice from 80% usage. Stock enquiry and reports are never blocked.

**Free-tier rules**

| ID | Requirement | Phase |
| --- | --- | --- |
| FRE-01 | **One Free tenant per tax ID** (TIN in Tanzania). Sign-up and approval reject a second Free-tier tenant for a tax ID that already has an active or suspended Free tenant. Further tenants for that tax ID must choose a paid plan. | P1 |
| FRE-02 | **Free tier is own-stock only.** A Free tenant has only its default stock owner and cannot add stock owners. Becoming a 3PL requires a paid plan. | P1 |
| FRE-03 | **Free period limit.** The Platform Admin sets the free period per plan, defaulting to 12 months from approval. Reminders go out 30, 14 and 3 days before it ends. At the end, the tenant upgrades or becomes read-only (Suspended status). | P1 |
| FRE-04 | **Inactivity cleanup.** A tenant is inactive when it has no user logins and no posted transactions. After 90 days inactive it gets a warning by email and SMS. 30 days later it is Suspended (read-only). 30 days after that it is Closed, and data is deleted after the standard retention period. Any login or upgrade during the warning period resets the clock. The schedule is configurable by the Platform Admin. | P1 |

| ID | Requirement | Phase |
| --- | --- | --- |
| PLN-01 | Platform Admin creates and edits plans, prices per currency, quotas and feature flags, and can create custom plans for individual tenants. | P1 |
| PLN-02 | The system meters warehouses, active users and billable transactions per tenant per billing period. Usage is visible to the tenant in real time. | P1 |
| PLN-03 | **Billable transaction** = one **shipped outbound order** or one **completed inbound receipt**. Each counts once, regardless of line count, and is counted when it reaches Shipped or Receipt Completed. Cancelled orders, internal moves, transfers between a tenant's own warehouses, adjustments and counts are not billable. Returns receipts are billable as inbound receipts. The counting rule is stored as platform configuration so it can change for future plans without code changes. | P1 |
| PLN-04 | Upgrades take effect immediately, pro-rated. Downgrades take effect at period end and are blocked if current usage exceeds the new plan's quotas. | P1 |
| PLN-05 | Subscription invoices are issued in the tenant's billing currency, with the applicable tax and fiscal-invoice compliance for the country (Section 9). | P1 (manual pay), P2 (fiscal) |
| PLN-06 | Payment through mobile money (M-Pesa, Airtel Money, Mixx by Yas/Tigo Pesa, MTN MoMo), card and bank transfer, with automatic reconciliation for online methods. | P2 |
| PLN-07 | Dunning: reminders before and after due date, then automatic transition to Past Due and Suspended. | P2 |

---

## 6. Functional Requirements by Module

Phase tags: **P1** = first release (MVP), **P2** = second release, **P3** = later.

### 6.1 Master Data

| ID | Requirement | Phase |
| --- | --- | --- |
| MD-01 | **Products/SKUs:** code, name (multilingual), description, category hierarchy, stock owner, status, images, dimensions and weight per UoM, storage requirements (temperature range, hazard class, stackability), handling flags (fragile, high-value). | P1 |
| MD-02 | **Tracking profile per product:** none / lot / lot and expiry / serial / lot and serial. Expiry options: shelf life, minimum remaining shelf life to receive, minimum remaining shelf life to ship (overridable per customer). | P1 |
| MD-03 | **Units of measure:** a base unit plus a packaging hierarchy (each → inner → case → pallet) with conversion factors and per-level barcodes. | P1 |
| MD-04 | **Catch weight:** products sold by count but tracked by actual weight, e.g. meat or bags of produce. | P2 |
| MD-05 | **Barcodes:** several barcodes per product and UoM, including GS1 support (GTIN-8/12/13/14, GS1-128 with application identifiers for lot, expiry, serial and weight, SSCC for pallets). Data Matrix and QR. | P1 |
| MD-06 | **Custom attributes:** tenant-defined fields on product, lot, location and order, e.g. grade, moisture %, country of origin, colour/size. | P1 |
| MD-07 | **Suppliers, Customers (ship-to), Carriers:** addresses, contacts, and per-party rules such as customer minimum shelf life or supplier receiving tolerance. | P1 |
| MD-08 | **Kits / bundles:** a parent SKU defined by its component SKUs and quantities. | P2 |
| MD-09 | Bulk import and export (CSV/XLSX) for all master data, with validation reports and a dry-run mode. | P1 |
| MD-10 | Master data changes are versioned, recording who changed what, when, and the old and new values. | P1 |

### 6.2 Warehouse Configuration

| ID | Requirement | Phase |
| --- | --- | --- |
| WH-01 | **Location types:** receiving dock, staging, bulk/reserve, pick-face, shelf, floor, cage (high-value), quarantine/QC, damaged, returns, cold room/freezer, hazmat, dispatch, virtual (in-transit, adjustment). | P1 |
| WH-02 | **Location attributes:** code (auto-generated from a pattern), barcode label, zone, type, capacity (weight, volume, pallet positions, units), temperature class, allowed product categories, mixed-SKU, mixed-lot and mixed-owner flags, pick sequence, status (active, blocked, under count). | P1 |
| WH-03 | Bulk location generation and printing of location labels (PDF; ZPL for Zebra printers). | P1 |
| WH-04 | **Putaway rules engine:** ordered rules by product, category, owner, temperature class and velocity class (ABC) to suggest a target zone or location. Includes a fixed home location for pick-faces. | P1 (basic), P2 (advanced) |
| WH-05 | **Allocation and picking strategies:** FIFO, FEFO, LIFO, specific lot, minimum remaining shelf life, and location preference (pick-face first, fewest locations). Configurable per warehouse, owner, product or customer. | P1 |
| WH-06 | Visual warehouse map: a grid or 2D layout that shows occupancy and utilisation. | P3 |
| WH-07 | Docks and doors: inbound and outbound doors with their capabilities. | P1 (basic), P3 (scheduling) |

### 6.3 Inbound: Receiving and Putaway

| ID | Requirement | Phase |
| --- | --- | --- |
| INB-01 | **Purchase orders / expected receipts:** created manually, imported or received via API, per stock owner and supplier. Expected lines with SKU, quantity and UoM, optionally with expected lot and expiry. | P1 |
| INB-02 | **ASN (Advance Shipping Notice):** created by the supplier or owner (via API, import or the Owner Portal in P2), including expected pallets/SSCC and lots. | P1 |
| INB-03 | **Receiving:** against a PO or ASN, or blind receiving (no document) with permission. Scan the product barcode or GS1-128 to auto-capture lot, expiry and serials. Capture quantity per UoM, condition and photos. | P1 |
| INB-04 | Over- and under-receipt tolerances per supplier or product; a receipt beyond tolerance requires supervisor approval. | P1 |
| INB-05 | Expiry validation: reject or flag goods below the minimum remaining shelf life to receive. | P1 |
| INB-06 | Licence plate (LPN/pallet ID) generation and printing when goods are received. Supports nested LPNs (cases on a pallet). | P1 |
| INB-07 | **Quality inspection:** inspection rules (always, first receipt from a supplier, sampling). Outcomes are accept, reject or partial, with reason codes. Stock under inspection is not available for allocation. | P1 |
| INB-08 | **Putaway:** the system suggests a location (WH-04), the user scans the target location to confirm, and an override with a reason is allowed. Directed putaway tasks go to the task queue. | P1 |
| INB-09 | Temperature capture at receipt for cold-chain products, with an alert and automatic hold if the reading is out of range. | P1 |
| INB-10 | Receipt discrepancy report (short, over, damaged, wrong item), sent to the owner or supplier. | P1 |
| INB-11 | Dock appointment booking for inbound deliveries. | P3 |

### 6.4 Inventory Control

| ID | Requirement | Phase |
| --- | --- | --- |
| INV-01 | **Stock is held at the granularity:** owner × warehouse × location × product × lot × expiry × serial × LPN × status. | P1 |
| INV-02 | **Stock statuses:** Available, Allocated, Picked/Staged, In Transit, QC Hold, Quarantine, Damaged, Expired, Recalled/Blocked, Returned-Pending. Only Available stock can be allocated. | P1 |
| INV-03 | Every stock change is an immutable **inventory movement** with type, quantity, from/to location and status, reference document, user, device and timestamp. On-hand balances are derived from movements and must always reconcile with them. | P1 |
| INV-04 | Real-time stock enquiry by product, location, lot, owner, warehouse, branch and tenant (consolidated). | P1 |
| INV-05 | **Internal moves:** location-to-location and LPN moves via scan-to-confirm. | P1 |
| INV-06 | **Inter-warehouse transfers** (same tenant, same owner): transfer order → pick and ship at origin → In-Transit stock → receive at destination. In-transit stock is visible to both sides. | P1 |
| INV-07 | **Adjustments:** positive and negative adjustments with mandatory reason codes (damage, theft, found, data correction). An approval workflow applies above a configurable value or quantity threshold. | P1 |
| INV-08 | **Cycle counting:** count plans by ABC class, zone, location, product or random sample, with a frequency schedule. Blind counts (system quantity hidden), recount on variance beyond tolerance, and supervisor approval before posting. | P1 |
| INV-09 | **Full physical stock-take** with location freeze and variance reconciliation. | P1 |
| INV-10 | **Holds:** place or release holds by lot, product, location, owner or supplier, with a reason. Held stock is excluded from allocation. | P1 |
| INV-11 | **Recall management:** identify all affected lots, show current stock, which customers received the lots, shipment dates and quantities, and generate a recall report. | P1 (trace), P2 (workflow) |
| INV-12 | **Expiry management:** a near-expiry dashboard with configurable horizons (30/60/90 days), automatic status change to Expired, and expiry write-off workflow. | P1 |
| INV-13 | **Full traceability:** for any lot or serial, show the chain supplier receipt → locations → movements → shipment → customer, forward and backward. | P1 |
| INV-14 | ABC/velocity classification computed periodically from movement history. | P2 |
| INV-15 | Min/max and reorder-point alerts per product per warehouse. These are notifications only; the system does not create purchase orders. | P1 |
| INV-16 | **No negative stock.** No posting can take any balance below zero, at any granularity (location, lot, serial, LPN, owner). This rule cannot be configured off. A pick or move that would go negative is rejected and raises an exception for investigation, e.g. a count or adjustment. | P1 |
| INV-17 | **Ownership transfer** (3PL): move stock from one stock owner to another without physical movement, e.g. goods sold while in storage. It requires both owners to be configured for transfers, supervisor approval, and a reference document. It posts paired movements (out of owner A, into owner B) and keeps lot, serial and expiry history intact. It records valuation at transfer value, and creates billing events for both owners when 3PL billing is enabled. | P2 |

### 6.5 Inventory Valuation

| ID | Requirement | Phase |
| --- | --- | --- |
| VAL-01 | Costing method chosen per tenant (or per owner for 3PL): **Weighted Average** (P1) or **FIFO** (P2). | P1/P2 |
| VAL-02 | Unit cost is captured on receipt from the PO or entered manually. Landed-cost add-ons (freight, duty, clearing) are allocated across receipt lines. | P1 (unit cost), P2 (landed cost) |
| VAL-03 | Every movement carries its cost. Valuation reports show stock value by warehouse, owner, category and lot, both current and as of a past date. | P1 |
| VAL-04 | Adjustments and write-offs show their financial impact. Cost changes and revaluations require permission and are audited. | P1 |
| VAL-05 | Multi-currency: cost is recorded in the transaction currency and converted to the tenant's reporting currency using stored exchange rates (manual entry or rate feed). | P2 |
| VAL-06 | Accounting export: journal summaries (receipts, issues, adjustments, write-offs) to the ERP via a connector or CSV, with configurable account mapping. | P2 |
| VAL-07 | For 3PL tenants, valuation of customer-owned stock is informational only. It uses the owner-declared value and is never mixed with the tenant's own stock. | P1 |

### 6.6 Outbound: Orders, Picking, Packing, Shipping

| ID | Requirement | Phase |
| --- | --- | --- |
| OUT-01 | **Outbound orders:** sales or delivery orders created manually, imported, via API, from e-commerce (P3) or from the Owner Portal (P2). Fields: owner, ship-to, requested date, priority, carrier, service level, lines (SKU, quantity, UoM, optional specific lot), special instructions. | P1 |
| OUT-02 | Order validation and statuses: Draft → Released → Allocated → Picking → Picked → Packed → Shipped → Delivered (P3) / Cancelled / On Hold. | P1 |
| OUT-03 | **Allocation:** automatic or manual, following the strategy in WH-05 and respecting customer shelf-life rules and holds. Partial allocation and backorders are configurable. | P1 |
| OUT-04 | **Picking methods:** discrete (one order at a time) in P1; batch (several orders in one pass) and zone picking in P2; **wave planning** (grouping by carrier, route, cut-off time or zone) in P2; cluster/cart picking in P3. | P1–P3 |
| OUT-05 | Pick lists are optimised by location pick sequence. Picking is scan-to-confirm (location → product → lot/serial → quantity). Short-picks raise exceptions and trigger re-allocation or a backorder. | P1 |
| OUT-06 | Paper pick lists with barcodes, for sites without scanners. | P1 |
| OUT-07 | **Packing:** pack station screen showing scan-verified contents, carton selection, weight capture, packing list, carton or SSCC labels, and multiple cartons per order. | P1 |
| OUT-08 | **Shipping and dispatch:** group shipments into a load or vehicle; capture vehicle, driver, seal number and dispatch time; print delivery note and waybill. | P1 |
| OUT-09 | Proof of delivery: upload a signed delivery note or photo, with an e-POD link for the recipient. | P2 |
| OUT-10 | Carrier handover through the generic carrier interface (INT-09): carrier and tracking number on every shipment, manual or app-reported tracking and POD (P1). Rate shopping and carrier labels through built-in connectors (P3). | P1 (interface), P3 (connectors) |
| OUT-11 | Order cancellation at any stage before dispatch, with automatic de-allocation and putaway tasks to return picked goods to stock. | P1 |
| OUT-12 | Order priority and cut-off times, with an SLA monitor for orders at risk of missing dispatch. | P2 |

### 6.7 Returns

| ID | Requirement | Phase |
| --- | --- | --- |
| RET-01 | **Customer returns:** receive against an original shipment (lot and quantity looked up from it) or as a blind return with permission, with mandatory reason codes. Formal pre-authorisation (RMA) workflow follows in P2. | P1 (basic), P2 (RMA) |
| RET-02 | Inspect returns and choose a disposition per line: **restock**, **quarantine** or **scrap** in P1; **refurbish** and **return to supplier** in P2. Restocked goods go through normal putaway. | P1 (basic), P2 (full) |
| RET-03 | Lot and serial validation against the original shipment. | P2 |
| RET-04 | **Return to supplier (RTV):** outbound flow for goods sent back to suppliers. | P2 |
| RET-05 | Returns analytics: return rate by product, customer and reason. | P3 |

### 6.8 Replenishment

| ID | Requirement | Phase |
| --- | --- | --- |
| REP-01 | Min/max replenishment from reserve to pick-face locations, generating replenishment tasks. | P2 |
| REP-02 | Demand-driven replenishment: when a wave is released, top up the pick-faces it needs. | P2 |
| REP-03 | Replenishment tasks take priority over picks that are blocked by an empty pick-face. | P2 |

### 6.9 Value-Added Services

| ID | Requirement | Phase |
| --- | --- | --- |
| VAS-01 | **Cross-docking:** inbound goods allocated directly to outbound orders, moving from receiving to dispatch staging without putaway. | P3 |
| VAS-02 | **Kitting/assembly:** work orders that consume components and produce kit SKUs, plus de-kitting. | P2 |
| VAS-03 | Labelling, relabelling and repacking services recorded as billable activities (3PL). | P2 |

### 6.10 Yard and Dock Management

| ID | Requirement | Phase |
| --- | --- | --- |
| YRD-01 | Dock appointment scheduling for inbound and outbound, with time slots per door. | P3 |
| YRD-02 | Gate in/out: vehicle registration, driver ID, linked documents, timestamps. | P3 |
| YRD-03 | Yard view of vehicles waiting, at door and departed, plus dwell-time reporting. | P3 |

### 6.11 Tasks and Labour

| ID | Requirement | Phase |
| --- | --- | --- |
| TSK-01 | Unified **task queue** for putaway, pick, move, replenish, count and load, with priority, assignment (to a user, team or zone) and status. | P1 |
| TSK-02 | Task interleaving: combine a putaway with a nearby pick to reduce empty travel. | P3 |
| TSK-03 | Labour productivity: tasks and lines per hour per user and per activity, plus idle time. | P2 |
| TSK-04 | Engineered labour standards and incentive reporting. | P3 |

### 6.12 Device and Floor Execution

| ID | Requirement | Phase |
| --- | --- | --- |
| DEV-01 | **P1 is web only.** Floor screens (receive, putaway, pick, pack, count, move) are responsive and touch-friendly, and run in the browser of Android handheld scanners and tablets. | P1 |
| DEV-02 | Support for keyboard-wedge barcode scanners (USB/Bluetooth) and camera scanning in the browser as a fallback. | P1 |
| DEV-03 | Floor screens are lightweight and tolerate brief connection drops: they retry the last submitted action and give clear feedback, with no duplicate postings (idempotent actions). | P1 |
| DEV-04 | Label and document printing to network label printers (ZPL) and standard printers (PDF). | P1 |
| DEV-05 | **Native mobile app** (Android first) for floor operations. | P2 |
| DEV-06 | Offline mode in the mobile app with queued sync and conflict handling. | P3 |
| DEV-07 | RFID reading for receiving and stock counts. | P3 |
| DEV-08 | IoT temperature sensor integration for cold rooms. | P3 |

### 6.13 3PL Billing

| ID | Requirement | Phase |
| --- | --- | --- |
| BIL-01 | **Rate cards per stock owner:** storage (per pallet, bin, m³ or m² per day, week or month), handling in and out (per pallet, case, unit, line or order), value-added services, minimum monthly charge, and one-off fees. | P2 |
| BIL-02 | Automatic charge capture from system events (receipts, shipments, VAS tasks) plus daily storage snapshots. | P2 |
| BIL-03 | Manual charges, with approval. | P2 |
| BIL-04 | Billing runs per period per owner: draft → review → approve → issue. Invoices include supporting usage detail. | P2 |
| BIL-05 | Invoices comply with the tenant country's tax and fiscal-invoicing rules (Section 9). Invoices can be paid via mobile money or card links. | P2 |
| BIL-06 | Export of billing to the tenant's accounting system. | P2 |

### 6.14 Stock Owner Portal (P2)

| ID | Requirement | Phase |
| --- | --- | --- |
| POR-01 | Separate login for Stock Owner Users invited by the 3PL tenant. Users see only their owner's data. | P2 |
| POR-02 | View stock (by warehouse, lot, expiry), movements, inbound and outbound order status, and documents. | P2 |
| POR-03 | Create ASNs and outbound orders, subject to rules set by the 3PL, e.g. cut-off times. | P2 |
| POR-04 | View and download invoices and usage reports; pay online. | P2 |
| POR-05 | The portal can carry the 3PL's logo and colours (white-labelling). | P3 |

### 6.15 Reporting and Analytics

| ID | Requirement | Phase |
| --- | --- | --- |
| RPT-01 | **Operational reports:** stock on hand, stock by location, lot/expiry, movement history, receipts, shipments, open orders, adjustments, count variances, holds. | P1 |
| RPT-02 | **KPI dashboard per warehouse, branch and tenant:** inventory accuracy, order fill rate, on-time dispatch, dock-to-stock time, order cycle time, pick accuracy, space utilisation, near-expiry value. | P1 (core), P2 (full) |
| RPT-03 | Filters, saved views, scheduled reports by email, and export to CSV, XLSX and PDF. | P1 |
| RPT-04 | As-of-date stock and valuation reports. | P1 |
| RPT-05 | Custom report builder, and a BI connector or read replica for enterprise tenants. | P3 |
| RPT-06 | Platform-level analytics for the platform operator: tenants, usage, revenue, churn. | P2 |

### 6.16 Notifications

| ID | Requirement | Phase |
| --- | --- | --- |
| NOT-01 | In-app, email and SMS notifications. WhatsApp is optional in P3. | P1 |
| NOT-02 | Events users can subscribe to include receipt discrepancy, approval required, low stock, near expiry, temperature excursion, order at risk, subscription and payment events. | P1 |
| NOT-03 | Notification preferences per user and per role. Tenant-branded email templates. | P2 |

### 6.17 Integrations

| ID | Requirement | Phase |
| --- | --- | --- |
| INT-01 | **Public REST API.** The platform is API-first, and every function is available through the API. Details are in Section 6.19. | P1 |
| INT-02 | **Webhooks** for business events (order status changes, receipt completed, shipment dispatched, stock below minimum, etc.), with signing, retries, a delivery log and manual replay. | P1 |
| INT-03 | Idempotency keys on all write endpoints. Rate limits per plan and per app installation. Sandbox environment for testing apps. | P1 |
| INT-04 | Bulk file integration: scheduled CSV/XLSX import and export via upload or SFTP. | P2 |
| INT-05 | **Accounting/ERP connectors** for the Tanzanian market: **QuickBooks Online, Odoo, Sage and Tally**. Confirmed build order is QuickBooks Online and Odoo first (cloud APIs), then Sage and Tally. Most Sage and Tally installations are desktop or on-premise, so they need a small local sync agent or file-based exchange. Synced data: products, suppliers, customers, POs, sales orders, receipts, shipments and inventory journals. Later candidates: Xero, Microsoft Dynamics Business Central. | P2 |
| INT-06 | **Payments:** mobile money aggregators and direct APIs (M-Pesa Daraja, Airtel Money, Mixx by Yas, MTN MoMo), card gateways, for subscriptions and 3PL invoices. | P2 |
| INT-07 | **Fiscal invoicing connectors** per country (Section 9). | P2 |
| INT-08 | **E-commerce:** order import and stock sync with Shopify, WooCommerce and regional marketplaces. | P3 |
| INT-09 | **Generic carrier interface (P1).** Carriers are master data (MD-07). Every shipment records its carrier, service level and tracking number. Any transport system installed as a Connected App with carrier scopes can: (1) receive dispatched shipments assigned to it via webhook or polling (pickup warehouse, recipient, packages, weights, SSCC/LPN, declared value, special handling); (2) return a consignment/tracking number and, optionally, a label; (3) post status updates (picked up, in transit, delivered, failed) and proof of delivery. A delivered status completes the shipment and attaches the POD; a failed delivery creates an expected return (RET-01). Without an app, warehouse users enter tracking numbers, status and POD manually. | P1 |
| INT-10 | **Built-in carrier connectors** for specific regional and international couriers (rates, labels, tracking), implemented on the same interface. | P3 |

### 6.18 Audit and Compliance

| ID | Requirement | Phase |
| --- | --- | --- |
| AUD-01 | Immutable audit log of every create, update, delete, approval, login, permission change, export and support-access event. Each entry records user, IP, device, timestamp, and before/after values. | P1 |
| AUD-02 | Audit log is searchable and exportable by tenant admins and auditors. | P1 |
| AUD-03 | Electronic signatures (re-authentication plus a reason) for critical actions in regulated industries, e.g. quarantine release in pharma. Configurable per tenant. | P2 |

### 6.19 Platform API and Connected Apps

Any external system connects through **one generic mechanism**: it is registered as a **Connected App**, a tenant installs it and approves what it may access, and the installation gets its own credentials. This applies equally to our other products, partner platforms and a tenant's own ERP or scripts. The platform contains no system-specific integration code. Each system keeps its own user accounts; there is no shared login.

**Kinds of app:**

| App type | Registered by | Visible to | Typical use |
| --- | --- | --- | --- |
| **Public app** | Platform Admin, after review | All tenants, through the in-app **Connected Apps catalogue** | Our other products, partner platforms, transport systems, marketplaces. |
| **Private app** | Tenant admin | Only that tenant | The tenant's own ERP, BI tool, scripts or in-house systems. |

**Installation:** a tenant installs an app and approves its requested scopes. The tenant can narrow access to specific branches, warehouses and stock owners. Every API call made by the app is limited to that installation's approved scopes.

| ID | Requirement | Phase |
| --- | --- | --- |
| API-01 | **API-first.** Every function available in the UI is available through the versioned public REST API, including configuration and administration, subject to the caller's scopes. The web app uses the same API. | P1 |
| API-02 | **App registry.** Each app record holds: name, description, publisher, logo, type (public/private), requested permission scopes (read/write per module, e.g. `stock:read`, `outbound:write`, `carrier:shipments`), webhook endpoint(s) and event subscriptions, support contact and status (draft, in review, published, suspended). | P1 |
| API-03 | **Public app review.** Public apps are published only after Platform Admin review of the publisher, the requested scopes and the webhook endpoints. The Platform Admin can suspend a public app for all tenants at once. | P1 |
| API-04 | **Private apps.** Tenant admins register private apps for their own systems, with the same scopes and webhooks as public apps. Private apps do not need platform review. | P1 |
| API-05 | **Installation and consent.** A tenant admin installs an app, sees its requested scopes in plain language, can narrow them to branches, warehouses and stock owners, and approves. Each installation gets its own credentials (client ID + secret, secret shown once and stored hashed), with optional IP allowlist, expiry and rotation. | P1 |
| API-06 | **Scope changes need re-consent.** If an app version requests new scopes, existing installations continue on the old scopes until a tenant admin approves the new ones. | P1 |
| API-07 | **Uninstall and revoke.** Uninstalling or suspending an installation invalidates its credentials and webhook subscriptions immediately. | P1 |
| API-08 | **Owner-scoped installations** (3PL): a 3PL tenant can install an app for a single stock owner, so the owner's own system can send ASNs and orders and read only that owner's stock and documents. | P2 |
| API-09 | **Hard boundaries.** An installation can never exceed its tenant's data or its approved scopes. Requests outside them are rejected and logged. | P1 |
| API-10 | **Services available to apps:** (a) stock and tracking (stock enquiry, lot/serial traceability, movement history); (b) inbound (ASNs, receipt status) and outbound (orders, status, documents); (c) carrier interface (INT-09); (d) master data and configuration (API-first). | P1 |
| API-11 | **App access by plan:** Free has no installed apps. Starter has a limited number of installations with a low rate limit and no webhooks. Growth and Enterprise have more installations, webhooks and higher rate limits. Limits are set per plan by the Platform Admin (PLN-01). | P1 |
| API-12 | **Conventions:** JSON over HTTPS; versioned paths (`/v1`); cursor pagination; filtering and sorting; idempotency keys on writes; a correlation ID on every request and response; consistent error format; ISO-8601 UTC timestamps. | P1 |
| API-13 | **Developer experience:** OpenAPI specification, developer documentation portal, a sandbox environment where publishers and tenants can register and test apps, and example requests. Client SDKs are P3. | P1 (SDKs P3) |
| API-14 | **Observability:** every API call is logged with app and installation, endpoint, status and latency. Tenant admins see each installed app's activity, usage and errors. Rate-limit headers are returned on every response. | P1 |
| API-15 | **Webhooks** (INT-02) are subscribed per installation, so each app receives only events within its approved scopes. | P1 |

### 6.20 Future Integrations (Unscheduled)

These capabilities were discussed but are **not scheduled**. Each will be planned when a connected app needs it. The Connected Apps model (Section 6.19) and the generic carrier interface (INT-09) are designed so these can be added without rework.

**Warehouse Directory and Instant Booking.** Design notes to revisit:
- 3PL tenants opt in to publish selected warehouses: location, storage types, services, capacity, indicative rates.
- Each listing sets its own capacity unit (pallets, m², m³ or bins).
- Public apps with a platform-granted **directory scope** search listings. That scope can read only published listings and the booking endpoint, never tenant operational data.
- **Instant booking** within available capacity, with no overbooking. A confirmed booking reserves capacity, creates a stock owner for the customer in the 3PL tenant, and creates an owner-scoped installation of the booking app (API-08).
- Booking lifecycle: Confirmed → Active → Extended / Ended / Cancelled. Booking charges feed 3PL billing.

Points to settle when planned: which plans can list, who pays for bookings and how, verification of booking customers, and any platform commission.

---

## 7. Industry-Specific Requirements

| Industry | Key requirements | Covered by |
| --- | --- | --- |
| **FMCG / Distribution** | High volumes; case, pallet and each packaging; FEFO; GS1 barcodes; batch and wave picking; customer minimum shelf life; promotions packs and kits. | MD-03, MD-05, WH-05, OUT-04, MD-08 |
| **Pharma / Medical** | Mandatory lot and expiry; FEFO; quarantine on receipt with QA release; recall traceability; controlled-substance cage locations with restricted access; temperature-controlled zones; full audit trail and e-signatures; alignment with Good Distribution Practice and national regulators, e.g. TMDA (TZ), PPB (KE), NDA (UG), Rwanda FDA. Formal computerised-system validation documentation is **not** provided for pilots. A validation pack can be added later if a client requires it. | MD-02, INB-07, INV-10/11/13, WH-01, IAM-09, AUD-01/03 |
| **Agri / Cold Chain** | Bulk and weight-based units; catch weight; grading and moisture attributes; temperature zones with putaway compatibility checks; temperature logging at receipt and in storage; excursion alerts and automatic hold. | MD-04, MD-06, WH-02, INB-09, DEV-08 |
| **Electronics / Spare Parts** | Serial capture at receipt and pick; serial history; high-value cage locations; small-bin storage; kitting; returns with serial validation. | MD-02, INV-13, WH-01, VAS-02, RET-03 |

### 7.1 Industry packs

The core WMS contains **no industry-specific logic**. Industry behaviour comes from **industry packs** that a tenant enables. A tenant can enable several packs at once, e.g. a distributor with both FMCG and pharma lines.

| ID | Requirement | Phase |
| --- | --- | --- |
| PCK-01 | An industry pack bundles: default tracking profiles (MD-02), location types and storage classes (WH-01), required product and lot attributes (MD-06), receiving and inspection rules (INB-07, INB-09), mandatory holds and release rules, approval and e-signature rules (IAM-09, AUD-03), licence types for onboarding (ONB-02), reports and KPIs. | P1 |
| PCK-02 | Packs only add configuration and rules through defined extension points; they never change core stock logic or isolation rules. | P1 |
| PCK-03 | Tenant admins can enable or disable packs, and pack defaults can be overridden at tenant, branch and warehouse level (TEN-05). | P1 |
| PCK-04 | First packs: **FMCG/Distribution**, **Pharma/Medical**, **Agri/Cold Chain** and **Electronics/Spare Parts**, matching the table above. | P1 (FMCG, Pharma), P2 (Agri/Cold Chain, Electronics) |

---

## 8. Non-Functional Requirements

| Area | Requirement |
| --- | --- |
| **Tenant isolation** | Tenant scoping is enforced at the data-access layer, not only in the UI, and covered by automated tests. Cross-tenant access is treated as a P0 security defect. Files and object storage are isolated per tenant. Enterprise tenants can optionally get a dedicated database (P3). |
| **Security** | TLS 1.2+ in transit; encryption at rest; secrets in a vault; OWASP ASVS Level 2 as the target; annual penetration test; least-privilege service accounts; app credentials hashed. |
| **Data protection** | Personal data handled under applicable East African data protection laws (e.g. Tanzania PDPA 2022, Kenya DPA 2019, Uganda DPPA 2019, Rwanda DPP Law 2021). |
| **Hosting / data residency** | In-country hosting is **not required at launch**. All tenants are hosted in a single cloud region chosen for latency to East Africa. The region is **not yet decided**. It will be chosen in the architecture phase by measuring latency from Dar es Salaam and Nairobi and comparing cost. Candidates are South Africa, Middle East and Europe regions. Legal must confirm before launch that cross-border transfer conditions under the Tanzania PDPA are met, e.g. registration with the data protection commission and contractual safeguards. Region choice stays configurable so in-country or per-tenant hosting can be added later (see Section 15). |
| **Availability** | 99.5% monthly uptime in P1, 99.9% target from P2. Planned maintenance outside the tenant's business hours. |
| **Performance** | Floor-screen actions (scan → confirm) respond in < 500 ms at p95. Stock enquiry < 1 s at p95. Allocation of a 100-line order < 2 s. Reports up to 100k rows in < 10 s, with larger ones generated asynchronously. |
| **Scalability** | Support at least 1,000 tenants, 5,000 warehouses, 50,000 users and 10M movements/month in the first architecture without redesign. Scale horizontally. |
| **Data integrity** | Stock balances are always consistent with movements. Postings are transactional. Concurrent scans of the same stock cannot double-allocate or create negative stock. Negative stock is never permitted (INV-16). |
| **Backup and recovery** | RPO ≤ 15 minutes, RTO ≤ 4 hours. Daily backups kept for 35 days. Restore drills every quarter. |
| **Observability** | Centralised logs, metrics and tracing with the tenant ID on every request. Per-tenant usage and error dashboards for support. |
| **Connectivity** | UI tolerates slow and intermittent networks (2G/3G-grade): small page payloads, retry-safe actions, clear offline/error states. |
| **Usability** | Floor screens are usable with one hand and a scanner, with large touch targets, audible and haptic scan feedback, and minimal typing. |
| **Accessibility** | WCAG 2.1 AA for office screens. |
| **Browsers / devices** | Latest two versions of Chrome, Edge, Firefox and Safari. Android 9+ handheld browsers. Minimum screen width of 360 px for floor screens. |
| **Time and locale** | All timestamps stored in UTC and displayed in the warehouse's time zone (EAT UTC+3; CAT UTC+2 for Rwanda and Burundi). Dates, numbers and currency formats follow the locale. |

---

## 9. Localisation: Country Packs

The core platform is **country-neutral**. Everything specific to a country lives in a **country pack**, selected by the tenant's registration country and used by each warehouse in that country. **Tanzania is the first country pack.** Kenya, Uganda, Rwanda and others are added as new packs without changing the core.

| ID | Requirement | Phase |
| --- | --- | --- |
| CPK-01 | A country pack defines: default currency and languages; tax rates and rules; fiscal-invoicing connector; tax and business identifier types with validation (e.g. TIN, BRELA number); onboarding documents and approval checklist (ONB-02, ONB-04); address format and administrative regions; phone number format; public holidays; regulator and licence types; data-protection settings, e.g. retention defaults. | P1 |
| CPK-02 | Country packs plug into defined extension points (tax calculation, fiscalisation, identifier validation, onboarding checklist, address model). The core never contains country-specific conditions. | P1 |
| CPK-03 | A tenant with warehouses in several countries uses each warehouse's country pack for that warehouse's documents and taxes. | P2 |
| CPK-04 | **Tanzania pack** (launch): TZS, English and Swahili, Tanzanian VAT rules, TRA EFD/VFD connector (P2), TIN and BRELA identifiers, TMDA / Pharmacy Council licence types, Tanzanian regions and districts, EAT time zone, public holidays. | P1 (TRA connector P2) |

The East African requirements below are delivered through country packs:

| ID | Requirement | Phase |
| --- | --- | --- |
| LOC-01 | **Languages:** English and Swahili in P1, both fully translated at launch (Tanzania). Each user chooses their language; the tenant sets the default. French in P2 for Rwanda, Burundi and DRC. Kinyarwanda later if demand justifies it. All UI strings are externalised, and tenant data such as product names can be multilingual. | P1/P2 |
| LOC-02 | **Currencies:** TZS (launch default), KES, UGX, RWF, BIF, USD (more configurable). Tenant base currency plus per-warehouse and per-document currencies. Exchange rate table. | P1 (single currency per tenant), P2 (multi) |
| LOC-03 | **Taxes:** configurable VAT/tax rates per country and per item category, including exemptions and zero-rating. Applies to 3PL invoices and subscription invoices. | P1 |
| LOC-04 | **Fiscal invoicing connectors:** TRA EFD/VFD (Tanzania) is built first, then KRA eTIMS (Kenya), URA EFRIS (Uganda) and RRA EBM (Rwanda) as each market opens. Invoices issued by the platform (subscriptions) and by 3PL tenants (service invoices) are fiscalised where the law requires it. In P1, the platform operator issues fiscal receipts for subscription invoices through its own existing TRA-compliant process, outside the system. | P2 (TRA first) |
| LOC-05 | **Identifiers:** TIN/VAT, business registration and licence numbers captured per tenant, owner, supplier and customer, with validation per country. | P1 |
| LOC-06 | **Phone-first users:** phone number as a login option, SMS OTP, local phone number formats. | P1 |
| LOC-07 | **Addresses:** flexible address model (region, district, ward/street, landmark, GPS pin), because postal addresses are often incomplete. | P1 |

---

## 10. Key Entities (Conceptual Data Model)

```
Tenant ─┬─ Branch ── Warehouse ─┬─ Zone ── Location
        │                       ├─ Dock/Door
        │                       └─ Settings (overrides)
        ├─ StockOwner ── RateCard (P2)
        ├─ User ── RoleAssignment (scope: tenant | branch | warehouse; owners)
        ├─ Product ── UoM, Barcode, TrackingProfile, Attributes
        ├─ Supplier, Customer, Carrier
        ├─ Subscription ── Plan, UsageRecord, PlatformInvoice
        ├─ AppInstallation (scopes, warehouses, owners) ── InstallationCredential, WebhookSubscription
        ├─ EnabledIndustryPack
        └─ Shipment ── carrier, tracking no., tracking events, POD (generic carrier interface)

Platform-level: ConnectedApp (public | private) ── AppVersion, RequestedScopes
                CountryPack, IndustryPack (definitions and reference data)

Inventory:
  StockBalance (owner, warehouse, location, product, lot, expiry, serial, LPN, status, qty, cost)
  InventoryMovement (immutable; type, qty, from/to, status change, cost, reference doc, user, ts)
  Lot, Serial, LPN
  Hold, Recall, CountPlan, CountTask, Adjustment

Documents:
  PurchaseOrder / ASN → Receipt → InspectionResult → PutawayTask
  OutboundOrder → Allocation → Wave (P2) → PickTask → PackCarton → Shipment → Load
  TransferOrder, ReturnAuthorisation (P2), KitWorkOrder (P2)

Billing (P2): ChargeEvent, StorageSnapshot, BillingRun, OwnerInvoice
Platform: AuditLog, Notification, Task
```

---

## 11. Phased Roadmap

### Phase 1: MVP (core WMS, multi-tenant, web)

- Launch market: Tanzania (TZS, English and Swahili).
- Plans: Free, Starter, Growth, Enterprise, with Free-tier limits (one per tax ID, own stock only, free period, inactivity cleanup).
- Country pack: Tanzania. Industry packs: FMCG/Distribution, Pharma/Medical.
- Platform: sign-up, approval workflow, tenant lifecycle, plans and quotas, usage metering (shipped orders and completed receipts), manual subscription invoicing.
- Tenancy: tenant → branch → warehouse hierarchy, stock owners in the data model, scoped RBAC, MFA, support access, audit log.
- Master data: products, UoM and packaging, barcodes (GS1), tracking profiles (lot, expiry, serial), custom attributes, suppliers, customers, carriers, bulk import.
- Warehouse configuration: zones, locations, generator, labels, basic putaway rules, allocation strategies (FIFO, FEFO, LIFO).
- Inbound: PO and ASN, receiving (including blind), tolerances, expiry validation, LPNs, QC inspection, directed putaway, temperature capture.
- Inventory: statuses, movements ledger, enquiry, moves, inter-warehouse transfers, adjustments with approval, cycle counts, stock-take, holds, expiry management, traceability, recall trace, reorder alerts.
- Valuation: weighted average costing, valuation reports including as-of-date.
- Outbound: orders, allocation, discrete picking, packing, shipping and dispatch, cancellations.
- Returns (basic): receive customer returns against a shipment or blind, reason codes, inspect, restock / quarantine / scrap.
- Tasks: unified task queue.
- Floor execution: responsive web screens, keyboard-wedge and camera scanning, ZPL and PDF printing.
- Reports: core operational reports and KPI dashboard, exports, scheduled emails.
- Integrations: API-first public REST API; Connected Apps (public app registry with platform review, private apps, tenant installation and consent, per-installation credentials); webhooks (Growth+); generic carrier interface with manual tracking and POD; idempotency; sandbox; developer docs.
- Localisation: English and Swahili, single currency per tenant, tax rates, local identifiers, phone login.

### Phase 2: 3PL and scale

- 3PL billing (rate cards, charge capture, billing runs, invoices) and the Stock Owner Portal.
- Online payments (mobile money, card), dunning, fiscal invoicing (TRA EFD/VFD first; KRA, URA, RRA as markets open).
- Ownership transfer between stock owners; licence expiry tracking.
- Owner-scoped app installations for 3PL customers' systems.
- Industry packs: Agri/Cold Chain, Electronics/Spare Parts. Multi-country tenants (CPK-03).
- Native Android mobile app for floor operations.
- Batch, zone and wave picking; replenishment; full returns (RMA, serial validation, refurbish, RTV); kitting; catch weight; ABC classification.
- FIFO costing, landed cost, multi-currency, accounting/ERP connectors (QuickBooks Online and Odoo first, then Sage and Tally), file integrations.
- Recall workflow, e-signatures, proof of delivery, SLA monitoring, labour productivity, French language, multi-tenant users, tenant data export.

### Phase 3: Advanced operations

- Yard and dock management, cross-docking, task interleaving, cluster picking, labour standards.
- Offline mobile, RFID, IoT temperature sensors.
- Built-in carrier connectors on the generic carrier interface (INT-10), e-commerce integrations, WhatsApp notifications, API client SDKs.

### Unscheduled

- Warehouse Directory with instant booking (Section 6.20), to be planned when a connected system needs it.
- Visual warehouse map, custom report builder and BI connector, white-labelled portal, SSO, dedicated-database option.

---

## 12. Success Metrics

| Metric | Target (12 months after P1 launch) |
| --- | --- |
| Approved, active tenants | TBD (commercial target) |
| Time from sign-up approval to first live receipt | ≤ 3 days median |
| Inventory accuracy (count variance) at tenant sites | ≥ 98% after 3 months of use |
| Order pick accuracy | ≥ 99.5% |
| On-time dispatch rate | ≥ 95% |
| Monthly tenant churn | ≤ 2% |
| Platform uptime | ≥ 99.5% (P1), ≥ 99.9% (P2) |
| Cross-tenant data incidents | 0 |
| Support tickets per active warehouse per month | Decreasing trend; baseline TBD |

---

## 13. Assumptions

1. Clients have internet connectivity at warehouse sites, possibly unreliable. Full offline operation is not required until P3.
2. Most clients have an ERP, accounting package or spreadsheet that remains the system of record for sales, purchasing and finance. The WMS is the system of record for physical stock.
3. Android handheld scanners with a browser, or USB/Bluetooth scanners with PCs, are available or affordable for P1 users.
4. Each tenant has one costing method and one base currency in P1.
5. Stock transfers between different stock owners (change of ownership) are not supported in P1. They arrive in P2 (INV-17).

## 14. Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Scope is very large | Delayed P1 | Strict phase gates; P1 limited to the core flows above. |
| Tenant data leakage | Severe: legal and trust | Tenant scoping enforced in the data layer, automated isolation tests, security review before launch. |
| Fiscal integrations differ per country and change often | Delays to P2 billing | Pluggable fiscal-connector design; start with TRA (Tanzania); use certified integrators where available. |
| Single-region hosting later conflicts with a country or client's residency rules | Lost deals or migration work | Keep the hosting region configurable per deployment; confirm Tanzania PDPA cross-border conditions before launch. |
| Web-only floor operations feel slow compared with native apps | Low adoption on the floor | Lightweight scan-first screens, performance budget, early field tests; native app in P2. |
| Pharma regulatory expectations | Lost pharma deals | Early review with a pharma pilot client; audit trail and e-signatures from P1/P2. |
| Hybrid pricing is complex to explain | Sales friction | Simple published tiers; per-unit add-ons shown clearly; usage meter visible in-app. |

## 15. Decisions Log

| # | Decision | Date |
| --- | --- | --- |
| D1 | Support 3PL in the data model from P1 (stock owner on every record); 3PL billing in P2. | 2026-11-30 |
| D2 | Hierarchy is Tenant → Branch → Warehouse; a branch holds many warehouses. | 2026-11-30 |
| D3 | PRD covers the full vision with a phased roadmap (P1–P3). | 2026-11-30 |
| D4 | P1 is web only; native Android app in P2; offline in P3. | 2026-11-30 |
| D5 | Target market East Africa; multi-currency and per-country tax rules designed in from the start. | 2026-11-30 |
| D6 | Hybrid pricing: tiered plans with included quotas, plus per-warehouse, per-user and per-transaction charges. | 2026-11-30 |
| D7 | Onboarding is self-service sign-up followed by platform approval. | 2026-11-30 |
| D8 | All four industries in scope (FMCG, pharma, agri/cold chain, electronics), enabled through tracking profiles and settings. | 2026-11-30 |
| D9 | System tracks quantities and valuation; general ledger stays in the client's ERP. | 2026-11-30 |
| D10 | Stock Owner Portal in P2. | 2026-11-30 |
| D11 | **Tanzania is the launch country**: TZS default, English and Swahili at launch, TRA EFD/VFD is the first fiscal connector. | 2026-11-30 |
| D12 | **Billable transaction** = one shipped outbound order or one completed inbound receipt (PLN-03). | 2026-11-30 |
| D13 | **In-country hosting not required at launch**; single regional cloud region; revisit per country or enterprise client. | 2026-11-30 |
| D14 | **Basic returns move to P1** (receive, inspect, restock / quarantine / scrap); RMA, refurbish and RTV stay in P2. | 2026-11-30 |
| D15 | **Tenant approval checklist:** OTP-verified email and phone, BRELA registration and TIN certificate (mandatory), industry licence for regulated tenants (ONB-02, ONB-04). | 2026-11-30 |
| D16 | **Ownership transfer** between stock owners in P2 (INV-17). | 2026-11-30 |
| D17 | **Negative stock is always blocked** and cannot be configured (INV-16). | 2026-11-30 |
| D18 | **No formal validation pack for pharma pilots**; audit trail and e-signatures suffice for now. | 2026-11-30 |
| D19 | **Native Android app stays in P2.** | 2026-11-30 |
| D20 | **ERP connectors:** QuickBooks Online, Odoo, Sage and Tally, all in P2 (INT-05). | 2026-11-30 |
| D21 | **Four plan tiers:** Free, Starter, Growth, Enterprise, with the quotas in Section 5.3. | 2026-11-30 |
| D22 | **Prices are kept out of the PRD** and set in a separate pricing document. | 2026-11-30 |
| D23 | **ERP build order confirmed:** QuickBooks Online and Odoo first, then Sage and Tally. | 2026-11-30 |
| D24 | **TIN verification stays manual**; no automatic TRA validation (ONB-08). | 2026-11-30 |
| D25 | **Free-tier limits:** one Free tenant per TIN, own stock only, configurable free period (default 12 months), inactivity cleanup on a 90/30/30-day schedule (FRE-01 to FRE-04). | 2026-11-30 |
| D26 | **Platform is API-first:** every UI function is available through the API (API-01). | 2026-11-30 |
| D27 | Withdrawn (see D37). | 2026-11-30 |
| D28 | ~~Connected systems access tenant data through per-tenant API keys.~~ Superseded by D38. | 2026-11-30 |
| D29–D32 | Warehouse Directory design (platform-granted directory scope, opt-in listing with instant booking, capacity unit per listing, listing on any paid plan). Moved to unscheduled design notes in Section 6.20 by D37. | 2026-11-30 |
| D33 | Withdrawn (see D37). | 2026-11-30 |
| D34 | **API by plan:** Free has none; Starter has limited app installations and no webhooks; Growth and Enterprise have full API and webhooks (API-11). | 2026-11-30 |
| D35 | **Separate user accounts** across our products and the warehouse platform; integration is system-to-system only. | 2026-11-30 |
| D36 | **Core API** (stock, orders, webhooks) in P1. | 2026-11-30 |
| D37 | **No specific connected-system integration is scheduled.** The PRD keeps only generic capabilities. The Warehouse Directory stays unscheduled (Section 6.20). | 2026-11-30 |
| D38 | **Generic Connected Apps model:** every external system connects as a registered app (public apps reviewed by the platform, or tenant-private apps). Tenants install apps and approve scopes, and each installation gets its own credentials. There is no system-specific integration code (Section 6.19). | 2026-11-30 |
| D39 | **Generic carrier interface in P1:** carrier and tracking on every shipment, manual tracking/POD entry, and app-based carrier handover. Built-in carrier connectors in P3 (INT-09, INT-10). | 2026-11-30 |
| D40 | **Country and industry rules are pluggable packs**; the core stays country- and industry-neutral. Tanzania is the first country pack (Sections 7.1 and 9). | 2026-11-30 |

## 16. Open Questions

1. **Pilot clients:** none lined up yet. Recommendation: secure at least one P1 pilot per key industry (FMCG distributor, pharma distributor, cold-chain/agri operator, and one 3PL) and record their must-have flows before P1 scope is frozen.
2. **Cloud region:** to be decided in the architecture phase with latency and cost tests. Legal must confirm the Tanzania PDPA cross-border transfer conditions for the chosen region.
3. **Pricing document:** TZS prices for each tier and add-on unit prices. Should the quotas in Section 5.3 be adjusted once prices are set?
## 17. Glossary

| Term | Meaning |
| --- | --- |
| **3PL** | Third-party logistics provider: stores and handles goods for other companies. |
| **ASN** | Advance Shipping Notice: notification of an incoming delivery and its contents. |
| **FEFO / FIFO / LIFO** | First-Expired-First-Out / First-In-First-Out / Last-In-First-Out allocation or costing rules. |
| **GS1 / GTIN / SSCC** | Global barcode standards: product identifier (GTIN) and logistic-unit/pallet identifier (SSCC). |
| **LPN** | Licence Plate Number: unique ID of a pallet, case or container. |
| **Lot / Batch** | A group of units produced together that share an expiry date and traceability. |
| **Pick-face** | A location where items are picked from, replenished from reserve stock. |
| **Putaway** | Moving received goods into storage locations. |
| **RMA / RTV** | Return Merchandise Authorisation / Return To Vendor. |
| **Stock Owner** | The party that legally owns the stored goods: the tenant itself, or a 3PL tenant's customer. |
| **Tenant** | A client company subscribed to the platform; the data-isolation boundary. |
| **Wave** | A group of orders released together for picking. |
