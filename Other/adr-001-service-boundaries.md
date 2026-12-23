# ADR-001: Four-Service Decomposition for ShopLite

- **Status**: Accepted (baseline implemented in Q4 2026; persistence migration `5.2` `in-progress`)
- **Date**: 2026-10-15 (documented in Canon Hub 2026-12-03)
- **Scope**: `demo-inventory` (`inventory-service`), `demo-api` (`orders-api`), `demo-web` (`storefront-web`), `demo-worker` (`notify-worker`)
- **Related Features & Requirements**: Features `1.1`–`5.2`; `REQ-001`–`REQ-018`; Business Rules `BR-001`–`BR-014`

## 1. Context

ShopLite is a VND-denominated apparel and accessories e-commerce system (`BR-001`) supporting catalog browsing with low-stock signaling (`1.1`, `1.2`), persistent shopping carts (`2.1`), promotional pricing and free-shipping rules (`2.2`), authoritative checkout snapshots (`2.3`), atomic stock reservation (`1.3`), payment and cancellation windows (`3.1`–`3.4`), automated unpaid expiration (`3.5`), and customer status notifications (`4.1`, `4.2`).

During initial architecture design at kickoff (`2026-10-15`), the team needed to separate four distinct operational responsibilities with different runtime profiles and domain invariants:

1. **Catalog & Stock Concurrency**: Maintaining authoritative product definitions (`sku`, `name`, `price`, `stock`, `active`) and enforcing all-or-nothing, idempotent `orderId`-keyed reservations (`BR-002`, `BR-003`, `REQ-003`).
2. **Order Lifecycle & Financial Rules**: Owning `Order` aggregates, `SAVE10`/`VIP20` discounts, shipping thresholds, 30-minute `Payment Window`, 24-hour `Paid Cancellation Window`, `RefundDue` calculation, and `NotifiedStatus` tracking (`BR-004`–`BR-013`).
3. **Browser Storefront Experience**: Rendering active products, persisting `Cart` state in `localStorage`, and guiding customers through checkout, payment, and order history (`REQ-004`, `REQ-007`, `REQ-008`).
4. **Time-Driven Background Jobs**: Expiring overdue `Pending` orders after 30 minutes and emitting customer notifications without blocking interactive HTTP requests (`REQ-011`, `REQ-012`).

In addition, the team intentionally began with zero-infrastructure in-process persistence (`ConcurrentDictionary` in `demo-api`, JavaScript `Map` in `demo-inventory`, `localStorage` in `demo-web`, and `outbox.jsonl` in `demo-worker`; `BR-014`) to validate end-to-end flows rapidly before committing to relational database schemas (`5.2`, `REQ-013`) and an external email provider (`4.3`, `REQ-018`).

## 2. Decision

We decompose ShopLite into **four independent applications** communicating strictly over **HTTP/JSON REST** interfaces (plus browser `localStorage` and a local JSONL outbox file in the current baseline), with no shared database and no message broker:

1. **`demo-inventory` (`inventory-service`, TypeScript / Node.js ESM / Express on `:4002`)** owns the product catalog, `lowStock` computation (`stock <= 5`), and atomic, idempotent `Reservation` holds keyed by `orderId` (`demo-inventory/src/inventory.ts:3-105`, `demo-inventory/src/app.ts:27-62`).
2. **`demo-api` (`orders-api` / `OrdersApi`, C# / ASP.NET Core 8 on `:5080`)** owns `Order` aggregates, `OrderLine` snapshots, `PricingService`, order state transitions (`Pending`, `Paid`, `Cancelled`, `Expired`), `RefundDue`, and `NotifiedStatus` (`demo-api/Models/Order.cs:3-43`, `demo-api/Services/OrderService.cs:12-182`, `demo-api/Services/PricingService.cs:5-49`).
3. **`demo-web` (`storefront-web`, TypeScript / Vite / Vanilla DOM SPA)** serves the customer UI, persists `"shoplite.cart"` and `"shoplite.email"` in `localStorage`, reads active products directly from `inventory-service`, and submits order commands to `orders-api` (`demo-web/src/api.ts:1-77`, `demo-web/src/cart.ts:4-68`, `demo-web/src/main.ts:15-162`).
4. **`demo-worker` (`notify-worker`, Python 3.11+ stdlib CLI)** polls `orders-api` every 15 seconds (`POLL_SECONDS`)—or runs once via `--once`—to expire `Pending` orders aged `>= 30` minutes and append `Paid`/`Cancelled`/`Expired` notifications to `OUTBOX_PATH` (`outbox.jsonl`) before acknowledging `NotifiedStatus` (`demo-worker/notify_worker/config.py:7-23`, `demo-worker/notify_worker/jobs.py:12-52`).

### Service Ownership Boundaries

```mermaid
flowchart LR
    Web["demo-web (storefront-web) - TS/Vite SPA"]
    Inv["demo-inventory (inventory-service) - Node/Express :4002"]
    API["demo-api (orders-api) - ASP.NET Core 8 :5080"]
    Worker["demo-worker (notify-worker) - Python 3.11+ CLI"]

    LS["browser-local-storage (shoplite.cart, shoplite.email)"]
    InvMem["in-memory-inventory-store (Product and Reservation Maps)"]
    OrdMem["in-memory-order-store (Order ConcurrentDictionary)"]
    Outbox["local-jsonl-outbox (outbox.jsonl)"]

    Web -->|"GET /api/products (CORS)"| Inv
    Web -->|"GET/POST /api/orders, pay, cancel"| API
    Web <-->|"Read/Write"| LS

    API -->|"GET /api/products/sku, POST reserve/release (5s timeout)"| Inv
    API <-->|"Read/Write"| OrdMem
    Inv <-->|"Read/Write"| InvMem

    Worker -->|"Poll 15s: GET Pending, POST expire, GET/POST notifications"| API
    Worker -->|"Append UTF-8 JSONL"| Outbox
```

## 3. Service Boundary Matrix

Matching `system-map.yaml` and `conventions.md`:

| Repo (Canonical ID) | Logical Service | Tech Stack & Mode | Owned State & Entities | Inbound Interfaces | Outbound Integrations | Key Rules & Invariants |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `demo-inventory` | `inventory-service` | TypeScript / Node.js ESM / Express (`:4002`) | `Product`, `ProductView` (`lowStock`), `Reservation`, `ReservationItem` in JS `Map` (`demo-inventory/src/catalog.ts:12-19`, `demo-inventory/src/inventory.ts:33-38`) | `GET /health`, `GET /api/products`, `GET /api/products/{sku}`, `POST /api/stock/reserve`, `POST /api/stock/release` (`demo-inventory/src/app.ts:27-62`) | None (leaf service) | `BR-001`, `BR-002`, `BR-003`, `BR-014`; all-or-nothing and idempotent `orderId` reserve |
| `demo-api` | `orders-api` (`OrdersApi`) | C# / ASP.NET Core 8 (`:5080`) | `Order`, `OrderLine`, `OrderStatus`, `NotifiedStatus`, `RefundDue` in `ConcurrentDictionary` (`demo-api/Data/OrderRepository.cs:6-13`) | `GET /health`, `GET /api/orders`, `POST /api/orders`, `POST /api/orders/{id}/pay`, `POST /api/orders/{id}/cancel`, `POST /api/orders/{id}/expire`, `GET /api/orders/pending-notifications`, `POST /api/orders/{id}/notified` (`demo-api/Controllers/OrdersController.cs:15-44`) | HTTP/JSON to `demo-inventory` (`http://localhost:4002`, 5s timeout) via `InventoryClient` (`demo-api/Services/InventoryClient.cs:10-56`) | `BR-001`, `BR-004`–`BR-014`; authoritative checkout snapshot (`2.3`); terminal immutability |
| `demo-web` | `storefront-web` | TypeScript / Vite / Vanilla DOM (Static SPA) | `Cart`, `CartLine` (`shoplite.cart`) and `shoplite.email` in `localStorage` (`demo-web/src/cart.ts:14-26`, `demo-web/src/main.ts:15`) | Browser UI events | HTTP/JSON to `demo-inventory` (`VITE_INVENTORY_API`) and `demo-api` (`VITE_ORDERS_API`) (`demo-web/src/api.ts:1-77`) | `BR-001`, `BR-003`, `BR-004`, `BR-007` (pre-discount estimate), `BR-008`, `BR-013` |
| `demo-worker` | `notify-worker` (`notify_worker`) | Python 3.11+ stdlib CLI (`15s` polling / `--once`) | Stateless between cycles; renders email payloads (`demo-worker/notify_worker/templates.py:1-25`) | CLI invocation (`--once` or daemon loop, `demo-worker/notify_worker/__main__.py:14-35`) | HTTP/JSON polling to `demo-api` (`ORDERS_API_URL`, 10s timeout, 3 retries); File I/O append to `OUTBOX_PATH` (`demo-worker/notify_worker/outbox.py:5-14`) | `BR-001`, `BR-009`, `BR-012`, `BR-013`; expiration runs before notifications in each cycle |

## 4. Cross-Service Contract & Failure Boundaries

### Shared Wire & Formatting Conventions

Across service boundaries, `conventions.md` enforces uniform contracts despite polyglot runtimes:
- **JSON Payloads & Enums**: All HTTP payloads and JSONL records use `camelCase` fields (`customerEmail`, `unitPrice`, `shippingFee`, `refundDue`, `orderId`, `createdAt`, `sentAt`), while `OrderStatus` serializes strictly as `PascalCase` (`"Pending"`, `"Paid"`, `"Cancelled"`, `"Expired"`) (`demo-api/Models/Order.cs:3-43`, `demo-web/src/api.ts:13-42`).
- **Error Envelopes**: `demo-api` returns `{ code, message }` (`400`/`404`/`409`) with `UPPER_SNAKE_CASE` codes such as `ORDER_NOT_FOUND`, `ORDER_EXPIRED`, `CANCELLATION_WINDOW_PASSED`, and `RESERVATION_FAILED` (`demo-api/Services/BusinessRuleException.cs:15-16`), whereas `demo-inventory` returns `{ code, skus }` (`400`/`404`/`409`/`500`) such as `UNKNOWN_SKU`, `INACTIVE_PRODUCT`, and `INSUFFICIENT_STOCK` (`demo-inventory/src/app.ts:4-9`, `demo-inventory/src/app.ts:64-71`).
- **Currency & Short IDs**: Every service operates exclusively in VND (`BR-001`), formatted via `vi-VN` in `demo-web` (`demo-web/src/format.ts:1-3`) and `format_vnd` in `demo-worker` (`demo-worker/notify_worker/templates.py:1-2`), with user-facing IDs truncated to the 8-character `short_id` prefix (`BR-013`).

### Failure Modes & Compensation

- **Checkout Reservation Failures**: During `POST /api/orders`, `demo-api` validates `Order Line Limits` (`BR-004`), snapshots active SKUs via `GET /api/products/{sku}`, and calls `POST /api/stock/reserve` with a 5-second timeout (`demo-api/Program.cs:16-20`, `demo-api/Services/OrderService.cs:49-65`). Any unknown, inactive, or under-stocked SKU aborts the entire reservation atomically (`demo-inventory/src/inventory.ts:53-88`) and surfaces `RESERVATION_FAILED` without creating an `Order`.
- **Termination Stock Release**: Transitioning an order to `Cancelled` or `Expired` triggers `POST /api/stock/release` keyed by `orderId` (`demo-api/Services/OrderService.cs:116`, `demo-api/Services/OrderService.cs:136`).
- **Worker Resilience**: `notify-worker` isolates cycle errors, retries 5xx/network failures up to 3 times with linear backoff (`demo-worker/notify_worker/client.py:20-61`), and skips HTTP `409` races during expiration (`demo-worker/notify_worker/jobs.py:48-52`).

## 5. Evolution Path Within Existing Boundaries

The four-service boundary is designed to absorb the planned Q4 2026 – Q1 2027 milestones without altering service ownership or breaking inter-service REST contracts:

1. **Durable Persistence (`5.2`, `REQ-013`, `in-progress`)**:
   - `demo-api` replaces the `ConcurrentDictionary` inside `OrderRepository` (`demo-api/Data/OrderRepository.cs:6-13`) with relational tables while keeping `OrdersController` endpoints and `Order` JSON contracts unchanged.
   - `demo-inventory` replaces the in-memory JavaScript `Map` stores (`demo-inventory/src/inventory.ts:33-38`) with transactional database storage keyed by `sku` and `orderId`, preserving atomic, idempotent `POST /api/stock/reserve` and `POST /api/stock/release` behavior.
2. **Admin Catalog Management (`1.4`, `REQ-017`, `planned`)**:
   - Once `5.2` provides durability, `demo-inventory` exposes catalog CRUD, price updates, restock, and `active` flag endpoints internally (`demo-inventory/src/catalog.ts:12-19`). Because `orders-api` already snapshots `Name` and `UnitPrice` onto `OrderLine` at checkout (`2.3`, `REQ-006`), admin edits in `demo-inventory` never mutate historical orders.
3. **Transactional Email Delivery (`4.3`, `REQ-018`, `planned`)**:
   - `demo-worker` replaces the local `outbox.jsonl` append sink (`demo-worker/notify_worker/outbox.py:5-14`) with an SMTP or transactional email API adapter while retaining `GET /api/orders/pending-notifications` and `POST /api/orders/{id}/notified` (`4.2`).

## 6. Alternatives Considered

### Alternative A: Single Monolith (Consolidating `demo-inventory`, `demo-api`, and `demo-worker`)

- **Option**: Build one ASP.NET Core 8 (or TypeScript/Express) monolith hosting catalog, inventory reservations, order lifecycle, background expiration timers, and notification dispatch in a single process.
- **Why Rejected**:
  - Couples read-heavy catalog browsing (`storefront-web` polling/refreshing products) with transactional order and pricing logic.
  - Prevents independent language/runtime choices and clear contract boundaries (`InventoryClient` -> `demo-inventory` REST boundary).
  - Embeds background jobs inside the web API process lifecycle rather than isolating them in a dedicated CLI worker (`--once` friendly for cron/containers).

### Alternative B: Merging `demo-inventory` into `demo-api`

- **Option**: Keep `demo-web` and `demo-worker` separate, but fold `Product` and `Reservation` management into `orders-api` as internal C# services.
- **Why Rejected**:
  - Blurs the boundary between **Catalog & Stock** (which needs independent admin CRUD in `1.4` / `REQ-017` and high-frequency storefront reads) and **Order Lifecycle & Pricing**.
  - Removes the explicit checkout snapshot boundary (`2.3`, `REQ-006`): having `orders-api` query `GET /api/products/{sku}` over HTTP enforces strict decoupling between live catalog edits and immutable `OrderLine` snapshots (`demo-api/Services/OrderService.cs:49-65`).

### Alternative C: Event-Driven Message Broker (RabbitMQ / Kafka) Instead of HTTP Polling for `demo-worker`

- **Option**: Have `orders-api` publish domain events (`OrderPaid`, `OrderCancelled`, `OrderExpired`) and delayed expiration messages to a message broker consumed by `notify-worker`.
- **Why Rejected (for Baseline)**:
  - Violates the zero-dependency operational footprint of the current Python 3.11+ stdlib worker (`demo-worker/README.md:3-20`, `conventions.md:18`).
  - Adds broker infrastructure, dead-letter management, and dual-write transactional outbox complexity while `demo-api` still used in-memory storage (`BR-014`).
  - Polling `GET /api/orders?status=Pending` and `GET /api/orders/pending-notifications` combined with `Order.NotifiedStatus` (`demo-api/Services/OrderService.cs:144-155`) provides simple, inspectable, at-most-once notification guarantees (`4.2`) with zero broker infrastructure.

## 7. Consequences & Trade-offs

### Positive Consequences

- **Clear Domain Ownership**: Financial calculations (`PricingService`), order state machines (`OrderService`), stock atomicity (`inventory.ts`), and email rendering (`templates.py`) live in single-responsibility services with unambiguous `<repo>` boundaries.
- **Resilient Cross-Service Checkout**: `orders-api` treats `demo-inventory` as an external dependency with a 5-second timeout (`demo-api/Program.cs:16-20`), idempotent `orderId` reservations (`demo-inventory/src/inventory.ts:58-60`), and guaranteed release on `Cancelled`/`Expired` transitions (`demo-api/Services/OrderService.cs:116`, `demo-api/Services/OrderService.cs:136`).
- **Simple, Fault-Tolerant Worker Operations**: `notify-worker` uses only Python stdlib, supports deterministic `--once` runs, survives cycle failures, and retries 5xx/network errors 3 times with linear backoff (`demo-worker/notify_worker/client.py:20-61`).

### Negative Consequences & Architectural Trade-offs

1. **Cross-Service Payload Mapping (`lines` vs `items`)**:
   - `orders-api` and `storefront-web` name order line collections `lines` (`OrderLine[]`), whereas `inventory-service` expects `items` (`ReservationItem[]`) on `POST /api/stock/reserve` (`conventions.md:24`, `demo-api/Services/InventoryClient.cs:35`, `demo-inventory/src/inventory.ts:6-15`).
   - **Trade-off**: `InventoryClient` must translate field names across the boundary; schema changes on either side require coordinated updates to `InventoryClient`.
2. **In-Memory State Volatility (`BR-014`, Addressed by `5.2`)**:
   - Because `demo-api` uses `ConcurrentDictionary` (`demo-api/Data/OrderRepository.cs:6-13`) and `demo-inventory` uses JavaScript `Map`s (`demo-inventory/src/inventory.ts:33-38`), restarting either service independently desynchronizes `Order` records from `Reservation` records and resets stock to seed values.
   - **Mitigation**: Feature `5.2` (`REQ-013`, `in-progress`) migrates both services to durable relational storage, and feature `1.4` (`REQ-017`) is gated on `5.2`.
3. **Polling Latency vs Operational Simplicity (`15s` Cycle & `30m` Boundary)**:
   - Unpaid expiration (`3.5`) and status notifications (`4.1`) incur up to `POLL_SECONDS` (15 seconds) of latency after an order reaches 30 minutes or transitions state (`demo-worker/notify_worker/config.py:7-11`).
   - Concurrent `Pay` and `ExpireAsync` requests at the exact 30-minute mark are both permitted by current inequalities (`demo-api/Services/OrderService.cs:88-91`, `demo-api/Services/OrderService.cs:131-134`); `notify-worker` skips HTTP `409` races (`demo-worker/notify_worker/jobs.py:48-52`), while `REQ-014` remains open for explicit policy sign-off.
4. **Split Storefront Reads vs Authoritative Pricing (`BR-007`)**:
   - `demo-web` fetches products directly from `demo-inventory` (requiring wildcard CORS on `demo-inventory/src/app.ts:15-34`) and renders a pre-discount shipping estimate (`subtotal >= 500,000` VND, `demo-web/src/cart.ts:36-39`), while `demo-api` computes authoritative shipping on `Subtotal - Discount` (`demo-api/Services/PricingService.cs:26-29`). This split causes the UX confusion flagged in `REQ-015`.
5. **Whole-Order Reservation Coupling (`REQ-016`)**:
   - Reservations in `demo-inventory` are keyed strictly by `orderId` (`demo-inventory/src/inventory.ts:34`) with whole-order release. Supporting partial item-level cancellation (`REQ-016`) would require expanding the `demo-inventory` release API and cross-service refund recalculation.

## 8. Follow-up Actions

| Action | Target Repo(s) | Linked Feature / Req | Priority |
| :--- | :--- | :--- | :--- |
| Complete relational database migration for orders, stock, and `orderId` reservations | `demo-api`, `demo-inventory` | `5.2`, `REQ-013` | Immediate (`in-progress`) |
| Obtain PO/Ops sign-off on 30m `Pay` vs `Expire` boundary (`REQ-014`), cart discount shipping quote (`REQ-015`), and partial cancellation (`REQ-016`) | `demo-api`, `demo-web`, `demo-worker` | `3.3`, `2.2`, `3.4` | High (Q4 2026 – Q1 2027) |
| Implement Admin Catalog Management API with appropriate access controls after `5.2` lands | `demo-inventory` | `1.4`, `REQ-017` | Planned (Q1 2027) |
| Replace `outbox.jsonl` writer with SMTP / transactional email adapter while preserving `NotifiedStatus` ordering | `demo-worker` | `4.3`, `REQ-018` | Planned (Q1 2027) |
