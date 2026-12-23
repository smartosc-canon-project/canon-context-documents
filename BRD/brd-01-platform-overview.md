# BRD-01: ShopLite Platform Overview & Governance

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `BRD-01` |
| **System** | ShopLite (4-application e-commerce platform) |
| **Currency** | VND (Vietnamese Dong) only (`BR-001`) |
| **Applications in Scope** | `demo-inventory`, `demo-api`, `demo-web`, `demo-worker` |
| **Requirements Covered** | `REQ-001` through `REQ-020` |
| **Features Covered** | `1.1` through `5.2` |

---

## 1. Executive Summary & Business Goals

**ShopLite** is a four-application e-commerce system operating strictly in **VND** (Vietnamese Dong) for an online apparel and accessories storefront (`demo-inventory/src/catalog.ts:4-19`, `demo-api/Services/PricingService.cs:5`, `demo-web/index.html:6-10`). Shoppers browse active products and live stock indicators in `demo-web` (`storefront-web`), build a persistent local shopping cart, and submit orders to `demo-api` (`orders-api`). At checkout, `demo-api` retrieves authoritative product names and unit prices from `demo-inventory` (`inventory-service`), applies promotional discount codes and shipping rules, and atomically reserves stock. Unpaid orders must be paid within a **30-minute Payment Window**; otherwise, `demo-worker` (`notify-worker`) expires them automatically, releases held stock, and emits customer status notifications (`demo-worker/README.md:3-20`, `demo-api/Services/OrderService.cs:12-16`).

### Primary Business Goals

1. **Accurate Merchandising & Urgency Signaling**: Present only active catalog items in VND (`BR-001`, `BR-002`) while highlighting low-stock items (`<= 5` units) and blocking purchases of sold-out products (`BR-003`).
2. **Oversell Prevention**: Guarantee all-or-nothing, idempotent multi-SKU Stock Reservation so ShopLite never oversells inventory or creates partially reserved orders (`REQ-003`, `demo-inventory/src/inventory.ts:53-88`).
3. **Predictable Pricing & Promotions**: Enforce authoritative server-side pricing, promotional discount caps (`SAVE10`, `VIP20`), and post-discount free shipping thresholds (`BR-005`, `BR-006`, `BR-007`), locking product names and unit prices onto each `Order Line` at checkout (`REQ-006`).
4. **Automated Inventory Recovery**: Reclaim stock from abandoned unpaid orders after 30 minutes without manual operations intervention (`REQ-011`, `BR-009`).
5. **Transparent Self-Service & Customer Communication**: Provide email-based order lookup with 8-character `Short Order ID` references (`BR-013`), clear 24-hour paid cancellation and refund tracking (`BR-010`, `BR-011`), and deduplicated status notifications (`BR-012`).
6. **Operational Resilience & Durability**: Maintain service health probes and fault-tolerant worker retries (`5.1`) while transitioning from volatile in-memory storage (`BR-014`) to persistent relational database storage (`5.2`, `REQ-013`).

---

## 2. Stakeholders & User Personas

### 2.1 Business Stakeholders

| Stakeholder | Role | Primary Interests & Linked Requirements |
| :--- | :--- | :--- |
| **Linh Tran** | Product Owner | Shopping cart persistence and order limits (`REQ-004`), promotional codes and shipping policy (`REQ-005`), post-checkout UX (`REQ-007`), self-service order payment (`REQ-009`), live transactional email delivery (`REQ-018`), low-stock urgency (`REQ-019`, merged into `REQ-002`). |
| **Trang Vo** | Merchandising Manager | Active-only VND catalog presentation (`REQ-001`), low-stock and out-of-stock indicators (`REQ-002`), runtime catalog CRUD/restock API (`REQ-017`), and international currency scope review (`REQ-020`, rejected). |
| **Minh Nguyen** | Operations Lead | Oversell prevention via atomic stock reservation (`REQ-003`), immutable checkout price/name snapshots (`REQ-006`), automated 30-minute expiration (`REQ-011`), and exact 30-minute pay-vs-expire race policy (`REQ-014`). |
| **Ha Pham** | Customer Support Lead | Email order history with 8-character `Short Order ID` (`REQ-008`), cancellation and 24-hour paid refund tracking (`REQ-010`), customer status notifications with 5-working-day refund SLA (`REQ-012`), cart shipping estimate UX (`REQ-015`), and partial cancellation feasibility (`REQ-016`). |
| **Duc Le** | Tech Lead | Durable database persistence so orders, stock, and reservations survive deployments and restarts (`REQ-013`). |

### 2.2 Operational User Personas

| Persona | Primary Apps | Core Goals & Permitted Actions |
| :--- | :--- | :--- |
| **Customer (Shopper)** | `demo-web` | Browse active products, view low-stock/out-of-stock badges, manage a persistent `Cart` (`"shoplite.cart"`), enter discount codes (`SAVE10`, `VIP20`), place orders, pay `Pending` orders within 30 minutes, view order history by email, and cancel eligible orders (`demo-web/src/main.ts:29-162`). |
| **Customer Support / Operations** | `demo-api`, `demo-worker` | Query orders by email and/or status (`demo-api/Data/OrderRepository.cs:15-27`), verify `refundDue` amounts on cancelled paid orders (`demo-api/Services/OrderService.cs:110`), and audit customer notifications recorded in `outbox.jsonl` (`demo-worker/notify_worker/outbox.py:5-14`). |
| **Platform / System Operator** | `demo-inventory`, `demo-api`, `demo-worker` | Monitor `/health` readiness endpoints (`demo-api/Program.cs:43`, `demo-inventory/src/app.ts:27-29`), configure worker environment variables (`ORDERS_API_URL`, `POLL_SECONDS`, `PENDING_TTL_MINUTES`, `OUTBOX_PATH`, `HTTP_RETRIES`) (`demo-worker/notify_worker/config.py:19-23`), and execute `--once` or continuous polling cycles (`demo-worker/notify_worker/__main__.py:14-35`). |

---

## 3. Platform Scope Across the 4 Applications

ShopLite separates domain responsibilities across four independently deployable repositories communicating over `HTTP/JSON` (REST), browser `localStorage`, and local UTF-8 JSONL file I/O:

| Repo Name | Logical Service | Stack & Default Mode | Owned Domain Scope |
| :--- | :--- | :--- | :--- |
| `demo-inventory` | `inventory-service` | TypeScript / Node.js ESM / Express (`:4002`) | Seeded VND product catalog, active/inactive filtering (`?includeInactive=true`), derived `lowStock` flag (`stock <= 5`), atomic and idempotent `Stock Reservation` (`POST /api/stock/reserve`) and release (`POST /api/stock/release`), `/health` probe (`demo-inventory/src/app.ts:27-62`). |
| `demo-api` | `orders-api` (`OrdersApi`) | C# / ASP.NET Core 8 (`:5080`) | Order validation (`Order Line Limits`), authoritative catalog snapshot via `InventoryClient`, VND pricing/discounts/shipping (`PricingService`), order lifecycle state machine (`Pending`, `Paid`, `Cancelled`, `Expired`), `Refund Due` calculation, `Notification Tracking` (`NotifiedStatus`), `/health` probe (`demo-api/Controllers/OrdersController.cs:15-44`, `demo-api/Program.cs:43`). |
| `demo-web` | `storefront-web` | TypeScript / Vite / Vanilla DOM (Static SPA) | Product catalog grid with stock badges, `localStorage`-backed `Cart` (`"shoplite.cart"`) and email (`"shoplite.email"`), pre-discount shipping estimate, checkout submission, email-filtered order history, and Pay/Cancel actions (`demo-web/src/main.ts:15-162`, `demo-web/src/cart.ts:4-68`). |
| `demo-worker` | `notify-worker` (`notify_worker`) | Python 3.11+ stdlib CLI (15s poll / `--once`) | Background polling of `orders-api` to expire overdue `Pending` orders (`>= 30` minutes), render VND status emails (`Paid`, `Cancelled`, `Expired`), append records to `Notification Outbox` (`outbox.jsonl`), and acknowledge delivery (`demo-worker/notify_worker/jobs.py:18-52`). |

### Current Delivery Status by Feature Group

- **Implemented (`done`)**: Features `1.1`, `1.2`, `1.3` (Catalog & Inventory), `2.1`, `2.2`, `2.3` (Shopping Cart & Pricing), `3.1`, `3.2`, `3.3`, `3.4`, `3.5` (Order Lifecycle), `4.1`, `4.2` (Customer Notifications), and `5.1` (Health Probes & Fault-Tolerant Worker Retries).
- **In Progress (`in-progress`)**: Feature `5.2` (Persistent Relational Database Storage across `demo-api` and `demo-inventory`).
- **Planned (`planned`)**: Feature `1.4` (Admin Catalog Management API in `demo-inventory`) and Feature `4.3` (Transactional Email Provider Integration in `demo-worker`).

---

## 4. Requirements Traceability Matrix (`REQ-001`–`REQ-020`)

Every captured stakeholder requirement in `requirements.yaml` is mapped below to its governance status, target feature ID, and participating repositories.

| Req ID | Requirement Summary | Asked By | Status | Feature ID | Target Repos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `REQ-001` | Show only active products in VND; hide discontinued items from shoppers | Trang Vo | `accepted` | `1.1` | `demo-inventory`, `demo-web` |
| `REQ-002` | Show low-stock badge at `<= 5` units; disable Add to Cart at `0` | Trang Vo | `accepted` | `1.2` | `demo-inventory`, `demo-web` |
| `REQ-003` | Reserve all order items atomically to prevent overselling or partial holds | Minh Nguyen | `accepted` | `1.3` | `demo-inventory`, `demo-api` |
| `REQ-004` | Persist cart across refreshes; cap orders at 10 SKUs and 20 units/SKU | Linh Tran | `accepted` | `2.1` | `demo-web`, `demo-api` |
| `REQ-005` | Support `SAVE10` and `VIP20` promo codes and 30,000 VND / 500,000 VND shipping rule | Linh Tran | `accepted` | `2.2` | `demo-api`, `demo-web` |
| `REQ-006` | Snapshot authoritative product name and unit price at checkout | Minh Nguyen | `accepted` | `2.3` | `demo-api`, `demo-inventory` |
| `REQ-007` | Remember email, clear cart, show 30m payment notice, refresh stock after checkout | Linh Tran | `accepted` | `3.1` | `demo-web`, `demo-api`, `demo-inventory` |
| `REQ-008` | List customer orders by email (newest first) with 8-character `Short Order ID` | Ha Pham | `accepted` | `3.2` | `demo-web`, `demo-api` |
| `REQ-009` | Pay `Pending` orders from order list within 30-minute `Payment Window` | Linh Tran | `accepted` | `3.3` | `demo-web`, `demo-api` |
| `REQ-010` | Cancel `Pending` anytime or `Paid` within 24h with full refund & immediate stock release | Ha Pham | `accepted` | `3.4` | `demo-web`, `demo-api`, `demo-inventory` |
| `REQ-011` | Auto-expire unpaid orders after 30 minutes and restore stock without manual ops | Minh Nguyen | `accepted` | `3.5` | `demo-worker`, `demo-api`, `demo-inventory` |
| `REQ-012` | Send deduplicated `Paid`, `Cancelled` (with 5-working-day refund SLA), and `Expired` notices | Ha Pham | `accepted` | `4.1`, `4.2` | `demo-worker`, `demo-api` |
| `REQ-013` | Persist orders and stock levels across service deployments and restarts | Duc Le | `accepted` | `5.2` | `demo-api`, `demo-inventory` |
| `REQ-014` | Clarify exact 30-minute pay-vs-expire race precedence and potential grace buffer | Minh Nguyen | `needs-clarification` | `3.3` | `demo-api`, `demo-worker` |
| `REQ-015` | Clarify whether cart should calculate discounts/shipping live before checkout | Ha Pham | `needs-clarification` | `2.2` | `demo-api`, `demo-web` |
| `REQ-016` | Clarify whether customers can cancel a single line item from a paid multi-item order | Ha Pham | `needs-clarification` | `3.4` | `demo-web`, `demo-api`, `demo-inventory` |
| `REQ-017` | Provide admin endpoints to add SKUs, edit prices, restock, and toggle active status | Trang Vo | `new` | `1.4` | `demo-inventory` |
| `REQ-018` | Deliver status notifications to real customer inboxes via SMTP or email API | Linh Tran | `new` | `4.3` | `demo-worker` |
| `REQ-019` | Show low-stock warning when fewer than 6 units remain (duplicate of `REQ-002`) | Linh Tran | `merged` | `1.2` | `demo-inventory`, `demo-web` |
| `REQ-020` | Allow international shoppers to switch prices and settlement between VND, USD, EUR | Trang Vo | `rejected` | `N/A` | `N/A` |

> **Note on Platform Feature `5.1`**: Health Probes & Fault-Tolerant Worker Retries (`5.1`, status `done`, repos: `demo-api`, `demo-inventory`, `demo-worker`) is an operational foundation supporting platform availability and `REQ-011`/`REQ-012` reliability, rather than a standalone stakeholder business feature request.

### Open Clarifications Requiring Sign-Off

- **`REQ-014` (Exact 30-Minute Boundary)**: `demo-api` rejects `Pay` when `age > 30m` and rejects `Expire` when `age < 30m`, allowing either at exact `30m` depending on arrival order (`demo-api/Services/OrderService.cs:88-91`, `demo-api/Services/OrderService.cs:131-134`). Product Owner sign-off is needed on strict inequality vs. a worker grace buffer.
- **`REQ-015` (Pre-Checkout Discount & Shipping Estimate)**: `demo-web` labels cart shipping as `"Shipping (before discount)"` (`demo-web/src/main.ts:58`), whereas `demo-api` computes free shipping on `Subtotal - Discount` (`demo-api/Services/PricingService.cs:26-29`). A decision is needed on introducing a live quote endpoint vs. retaining warning copy.
- **`REQ-016` (Partial Cancellation of Paid Orders)**: Current cancellation and `Stock Reservation` release are whole-order only, keyed by `orderId` (`demo-inventory/src/inventory.ts:34`). Policy confirmation is required on how partial cancellations would affect `VIP20` minimum subtotals and free-shipping eligibility.

---

## 5. Non-Functional Requirements (NFRs)

### 5.1 Latency, Timeouts & Polling Cadence

- **Synchronous Checkout Calls**: `demo-api` enforces a **5-second HTTP timeout** when calling `demo-inventory` (`http://localhost:4002` default) for product snapshots, stock reservations, and releases (`demo-api/Program.cs:16-20`, `demo-api/Services/InventoryClient.cs:10-56`).
- **Background Worker Polling**: `demo-worker` polls `demo-api` (`ORDERS_API_URL`, default `http://localhost:5080`) every **15 seconds** (`POLL_SECONDS`) with a **10-second HTTP timeout** per request (`demo-worker/notify_worker/config.py:7-8`, `demo-worker/notify_worker/client.py:17-61`).
- **Same-Cycle Expiration & Notification Ordering**: Each worker cycle runs unpaid order expiration before notification dispatch so newly expired orders emit emails within the same polling cycle (`demo-worker/notify_worker/jobs.py:48-52`).

### 5.2 Atomicity, Consistency & Idempotency

- **All-or-Nothing Stock Reservation**: `POST /api/stock/reserve` validates all requested SKUs (existence, `active` status, aggregated duplicate quantities, and `Available Stock`) before mutating any inventory count; if any SKU fails, zero stock is modified (`demo-inventory/src/inventory.ts:53-88`).
- **Idempotent Reservation Retries**: Re-submitting `POST /api/stock/reserve` with an existing `orderId` returns the existing `Reservation` without double-deducting stock (`demo-inventory/src/inventory.ts:58-60`).
- **Immutable Terminal States**: Once an order reaches `Cancelled` or `Expired`, no further status transitions are permitted (`demo-api/Services/OrderService.cs:84-87`, `demo-api/Services/OrderService.cs:112-113`, `demo-api/Services/OrderService.cs:127-130`).
- **At-Most-Once Notification Delivery per Status**: `Order.NotifiedStatus` prevents duplicate customer emails across polling cycles (`demo-api/Models/Order.cs:37-38`, `demo-api/Services/OrderService.cs:144-155`, `demo-worker/notify_worker/jobs.py:35-45`).

### 5.3 Fault Tolerance & Observability (Feature `5.1`)

- **Readiness Endpoints**: Both `demo-inventory` (`GET /health`, `demo-inventory/src/app.ts:27-29`) and `demo-api` (`GET /health`, `demo-api/Program.cs:43`) expose lightweight health checks.
- **Retry & Backoff Policy**: `demo-worker` retries HTTP `5xx` and network errors up to **3 times** (`HTTP_RETRIES`) with linear backoff (`demo-worker/notify_worker/client.py:20-61`), survives per-cycle errors in continuous mode, and supports deterministic `--once` execution (`demo-worker/notify_worker/__main__.py:14-35`).
- **Concurrency Race Handling**: When expiring `Pending` orders, `demo-worker` gracefully skips HTTP `409` responses (e.g., if a customer paid or cancelled concurrently) without aborting the cycle (`demo-worker/notify_worker/jobs.py:18-31`).

### 5.4 Persistence & Durability Roadmap (Feature `5.2`, `BR-014`)

- **Current State (`BR-014`)**: `demo-api` stores `Order` aggregates in an in-memory `ConcurrentDictionary` (`demo-api/Data/OrderRepository.cs:6-13`, `demo-api/README.md:12`), and `demo-inventory` stores `Product` and `Reservation` records in in-memory JavaScript `Map` instances (`demo-inventory/src/inventory.ts:33-38`). Service restarts discard all orders and reservations and reset stock to seeded values.
- **Target State (`5.2`, `REQ-013`)**: Currently `in-progress` to migrate `demo-api` and `demo-inventory` to durable relational database storage while preserving existing REST contracts and atomic reservation semantics.

### 5.5 Currency Precision & Wire Contract Consistency (`BR-001`)

- **Strict VND Precision**: All monetary values (unit prices, subtotals, discounts, shipping fees, totals, `refundDue`, and notification amounts) are denominated exclusively in **VND** and formatted using Vietnamese locale dot thousands separators (`vi-VN` in `demo-web/src/format.ts:1-3`, `format_vnd` in `demo-worker/notify_worker/templates.py:1-2`).
- **Standardized Payloads & Errors**: All HTTP JSON payloads and outbox records use `camelCase` keys and `PascalCase` `OrderStatus` strings (`"Pending"`, `"Paid"`, `"Cancelled"`, `"Expired"`). `demo-api` returns `{ code, message }` (`400`/`404`/`409`) (`demo-api/Services/BusinessRuleException.cs:15-16`), and `demo-inventory` returns `{ code, skus }` (`400`/`404`/`409`/`500`) (`demo-inventory/src/app.ts:4-9`, `demo-inventory/src/app.ts:64-71`).

---

## 6. Out-of-Scope Items & Current Limitations

### Explicitly Out of Scope

- **Multi-Currency Pricing & Live FX Settlement (`REQ-020` — Rejected)**: Switching storefront prices or settling orders in USD or EUR using live exchange rates is explicitly rejected. All catalog prices, discount caps (`100,000` / `300,000` VND), minimum thresholds (`500,000` / `1,000,000` VND), and customer notifications are strictly VND-only (`BR-001`).

### Current Platform Limitations (Tracked on Roadmap or Open Clarification)

1. **Volatile In-Memory State (`BR-014`)**: Restarts wipe orders/reservations and reset seeded stock until Feature `5.2` (`REQ-013`) completes.
2. **Local JSONL Outbox Stand-In**: Customer emails are appended to `OUTBOX_PATH` (`outbox.jsonl`) rather than sent to real inboxes until Feature `4.3` (`REQ-018`) integrates an SMTP or transactional email provider (`demo-worker/README.md:20`, `demo-worker/notify_worker/outbox.py:5-14`).
3. **Static Seeded Catalog**: Adding SKUs, updating VND prices, restocking, or toggling `active` status currently requires code changes and restarting `demo-inventory` until Feature `1.4` (`REQ-017`) is delivered (`demo-inventory/src/catalog.ts:12-19`).
4. **Whole-Order Cancellation Only**: Individual line-item cancellation and partial refunds are not supported (`REQ-016` pending clarification).
5. **Pre-Discount Cart Shipping Estimate**: `demo-web` estimates shipping on pre-discount subtotal rather than live post-discount totals (`REQ-015` pending clarification).
