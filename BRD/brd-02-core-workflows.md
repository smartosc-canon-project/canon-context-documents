# BRD-02: ShopLite Core Workflows & Business Rules

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `BRD-02` |
| **System** | ShopLite (`demo-inventory`, `demo-api`, `demo-web`, `demo-worker`) |
| **Business Rules Covered** | `BR-001` through `BR-014` |
| **Journeys Covered** | Features `1.1`, `1.2`, `1.3`, `2.1`, `2.2`, `2.3`, `3.1`, `3.2`, `3.3`, `3.4`, `3.5`, `4.1`, `4.2` |

---

## 1. End-to-End Cross-App Workflow Overview

ShopLite executes customer commerce across four cooperating applications. The diagram below summarizes the end-to-end flow from catalog browsing through checkout, stock reservation, payment or expiration/cancellation, stock release, and status notification.

```mermaid
flowchart TD
    A["Customer browses catalog (demo-web -> demo-inventory)"] --> B["Add active in-stock SKUs to Cart (localStorage)"]
    B --> C["Submit checkout (demo-web -> demo-api POST /api/orders)"]
    C --> D["Snapshot Name & UnitPrice (demo-api -> demo-inventory)"]
    D --> E["Calculate VND totals, discounts & shipping (PricingService)"]
    E --> F["Atomic & idempotent Stock Reservation (POST /api/stock/reserve)"]
    F --> G["Order Created: Status = Pending (30-min Payment Window)"]
    G --> H{"Customer action within 30m?"}
    H -- "Pay (POST /pay)" --> I["Status = Paid (PaidAt recorded)"]
    H -- "Cancel (POST /cancel)" --> J["Status = Cancelled (RefundDue = 0, release stock)"]
    H -- "No payment >= 30m" --> K["demo-worker expires order (POST /expire, release stock)"]
    I --> L{"Cancel within 24h of PaidAt?"}
    L -- "Yes (POST /cancel)" --> M["Status = Cancelled (RefundDue = Total, release stock)"]
    L -- "No / > 24h" --> N["Fulfilled / Cancellation rejected (CANCELLATION_WINDOW_PASSED)"]
    I --> O["demo-worker emits Paid email to outbox.jsonl & marks notified"]
    J --> P["demo-worker emits Cancelled email to outbox.jsonl & marks notified"]
    K --> Q["demo-worker emits Expired email to outbox.jsonl & marks notified"]
    M --> R["demo-worker emits Cancelled + 5-working-day refund email & marks notified"]
```

---

## 2. Business Rules Reference (`BR-001`–`BR-014`)

| Rule ID | Rule Name | Enforcing Repos | Linked Features | Primary Citations |
| :--- | :--- | :--- | :--- | :--- |
| `BR-001` | VND-only currency | All 4 repos | `1.1`, `2.2`, `4.1` | `demo-inventory/src/catalog.ts:4-5`, `demo-api/Services/PricingService.cs:5`, `demo-web/src/format.ts:1-3`, `demo-worker/notify_worker/templates.py:1-2` |
| `BR-002` | Active catalog filtering | `demo-inventory`, `demo-api` | `1.1`, `1.3`, `2.3` | `demo-inventory/src/app.ts:31-34`, `demo-inventory/src/catalog.ts:8-9`, `demo-api/Services/OrderService.cs:49-65` |
| `BR-003` | Low-stock threshold (`<= 5`) | `demo-inventory`, `demo-web` | `1.2` | `demo-inventory/src/inventory.ts:3-4`, `demo-inventory/src/inventory.ts:103-105`, `demo-web/src/main.ts:32-36` |
| `BR-004` | Order & cart line limits (1–10 SKUs, 1–20 qty) | `demo-api`, `demo-web` | `2.1`, `3.1` | `demo-api/Services/OrderService.cs:157-182`, `demo-web/src/cart.ts:4-5`, `demo-web/src/cart.ts:42-51` |
| `BR-005` | Discount code `SAVE10` (10%, max 100,000 VND) | `demo-api` | `2.2` | `demo-api/Services/OrderService.cs:45`, `demo-api/Services/PricingService.cs:16` |
| `BR-006` | Discount code `VIP20` (20%, max 300,000 VND, min 1,000,000 VND) | `demo-api` | `2.2` | `demo-api/Services/PricingService.cs:18` |
| `BR-007` | Free shipping (`>= 500,000` VND post-discount; else `30,000` VND) | `demo-api`, `demo-web` | `2.2` | `demo-api/Services/PricingService.cs:8-9`, `demo-api/Services/PricingService.cs:26-29`, `demo-web/src/cart.ts:6-7` |
| `BR-008` | 30-minute `Payment Window` | `demo-api`, `demo-web` | `3.3` | `demo-api/Services/OrderService.cs:12-13`, `demo-api/Services/OrderService.cs:88-91`, `demo-web/src/main.ts:140-149` |
| `BR-009` | Automated unpaid expiration (`>= 30m`) | `demo-worker`, `demo-api` | `3.5` | `demo-api/Services/OrderService.cs:124-141`, `demo-worker/notify_worker/jobs.py:18-31`, `demo-worker/notify_worker/jobs.py:48-52` |
| `BR-010` | `Pending` cancellation (`RefundDue = 0`) | `demo-api`, `demo-inventory` | `3.4` | `demo-api/Services/OrderService.cs:98-121`, `demo-api/Models/Order.cs:33` |
| `BR-011` | `Paid` cancellation within 24h (`RefundDue = Total`) | `demo-api`, `demo-inventory` | `3.4` | `demo-api/Services/OrderService.cs:15-16`, `demo-api/Services/OrderService.cs:105-120` |
| `BR-012` | Customer notification templates & 5-working-day refund SLA | `demo-worker` | `4.1` | `demo-worker/notify_worker/templates.py:11-23` |
| `BR-013` | Order lookup ordering (newest first) & 8-char `Short Order ID` | `demo-api`, `demo-web`, `demo-worker` | `3.2`, `4.1` | `demo-api/Data/OrderRepository.cs:15-27`, `demo-web/src/main.ts:72`, `demo-worker/notify_worker/templates.py:7-9` |
| `BR-014` | Volatile in-memory persistence (pre-`5.2`) | `demo-api`, `demo-inventory` | `5.2` | `demo-api/Data/OrderRepository.cs:6-13`, `demo-inventory/src/inventory.ts:33-38` |

---

## 3. Journey 1: Catalog Browsing & Low-Stock / Out-of-Stock Signaling (`1.1`, `1.2`)

**Linked Requirements**: `REQ-001`, `REQ-002`, `REQ-019` (merged into `REQ-002`) | **Applicable Rules**: `BR-001`, `BR-002`, `BR-003`, `BR-014`

### Business Requirements

1. `demo-inventory` serves seeded apparel and accessory `Product` records (`sku`, `name`, `price` in VND, `stock`, `active`) via `GET /api/products` and per-SKU via `GET /api/products/{sku}` (`demo-inventory/src/catalog.ts:12-19`, `demo-inventory/src/app.ts:31-43`).
2. By default, `GET /api/products` excludes `Inactive Product` records (`active: false`); internal callers may pass `?includeInactive=true` to inspect discontinued SKUs (`BR-002`, `demo-inventory/src/app.ts:31-34`).
3. `demo-inventory` computes `lowStock = (stock <= 5)` (`LOW_STOCK_THRESHOLD`) dynamically on each `ProductView` (`BR-003`, `demo-inventory/src/inventory.ts:3-4`, `demo-inventory/src/inventory.ts:28-30`, `demo-inventory/src/inventory.ts:103-105`).
4. `demo-web` fetches `GET /api/products` directly from `VITE_INVENTORY_API` (`demo-web/src/api.ts:1`, `demo-web/src/api.ts:67`), formats prices in VND (`vi-VN`, `demo-web/src/format.ts:1-3`), and displays stock status badges (`demo-web/src/main.ts:29-40`):
   - `stock === 0`: `"Out of stock"` badge with the Add to Cart button disabled.
   - `lowStock === true` (`1 <= stock <= 5`): `"Only {stock} left"` badge.
   - `stock > 5`: `"In stock"` badge.

### Acceptance Criteria

| ID | Scenario | Given / When / Then |
| :--- | :--- | :--- |
| `AC-1.1` | Active catalog filtering (`BR-002`) | **Given** `demo-inventory` contains both active and inactive (`active: false`) SKUs, **When** `demo-web` calls `GET /api/products`, **Then** only active products are returned with VND prices; calling `GET /api/products?includeInactive=true` includes discontinued items. |
| `AC-1.2` | Low-stock badge (`BR-003`) | **Given** an active product has `Available Stock` between `1` and `5`, **When** the catalog renders in `demo-web`, **Then** `lowStock` is `true`, the card displays `"Only {stock} left"`, and Add to Cart remains enabled. |
| `AC-1.3` | Out-of-stock blocking (`BR-003`) | **Given** an active product has `Available Stock` of `0`, **When** the catalog renders in `demo-web`, **Then** the card displays `"Out of stock"` and the Add to Cart button is disabled. |
| `AC-1.4` | Normal stock & VND formatting (`BR-001`) | **Given** an active product has `Available Stock` > `5`, **When** the catalog renders in `demo-web`, **Then** the card displays `"In stock"` and formats the unit price using `vi-VN` VND formatting. |

---

## 4. Journey 2: Shopping Cart Guardrails, Discount Codes & Shipping Calculation (`2.1`, `2.2`)

**Linked Requirements**: `REQ-004`, `REQ-005`, `REQ-015` (needs-clarification) | **Applicable Rules**: `BR-001`, `BR-004`, `BR-005`, `BR-006`, `BR-007`

### Business Requirements

1. **Persistent Client-Side Cart (`2.1`)**: `demo-web` stores the `Cart` (`Map<string, { product, quantity }>`) in browser `localStorage` under `"shoplite.cart"` so cart contents survive page reloads (`demo-web/src/cart.ts:9-26`, `demo-web/src/cart.ts:66-68`).
2. **Order Line Limits (`BR-004`)**: Both `demo-web` and `demo-api` enforce **1–10 distinct SKUs** (`MAX_LINES` / `MaxLinesPerOrder`), **1–20 units per SKU** (`MAX_QUANTITY_PER_LINE` / `MaxQuantityPerLine`), and no duplicate SKUs; `demo-web` also prevents adding quantities exceeding live `Available Stock` (`demo-web/src/cart.ts:4-5`, `demo-web/src/cart.ts:42-51`, `demo-api/Services/OrderService.cs:157-182`).
3. **Promotional Discount Codes (`BR-005`, `BR-006`)**: `demo-api` normalizes optional `discountCode` input to uppercase (`demo-api/Services/OrderService.cs:45`) and evaluates:
   - **`SAVE10`**: 10% off `Subtotal`, capped at `100,000` VND, no minimum order value (`demo-api/Services/PricingService.cs:16`).
   - **`VIP20`**: 20% off `Subtotal`, capped at `300,000` VND, valid only when `Subtotal >= 1,000,000` VND; otherwise rejected with `DISCOUNT_NOT_APPLICABLE` (`demo-api/Services/PricingService.cs:18`).
4. **Shipping Fee & Free Shipping Threshold (`BR-007`)**:
   - Authoritative (`demo-api`): `StandardShippingFee` is `30,000` VND and waived to `0` VND when `Subtotal - Discount >= 500,000` VND (`FreeShippingThreshold`) (`demo-api/Services/PricingService.cs:8-9`, `demo-api/Services/PricingService.cs:26-29`).
   - Storefront Estimate (`demo-web`): Displays `"Shipping (before discount)"` using `subtotal >= 500,000` VND (`demo-web/src/cart.ts:6-7`, `demo-web/src/cart.ts:36-39`, `demo-web/src/main.ts:58`). Alignment with post-discount shipping is tracked under open clarification `REQ-015`.

### Acceptance Criteria

| ID | Scenario | Given / When / Then |
| :--- | :--- | :--- |
| `AC-2.1` | Cart persistence (`2.1`) | **Given** a shopper adds 2 SKUs to their `Cart` in `demo-web`, **When** they reload the browser page, **Then** both `CartLine` items and quantities are restored from `localStorage` (`"shoplite.cart"`). |
| `AC-2.2` | Cart & order line guardrails (`BR-004`) | **Given** a shopper attempts to add an 11th distinct SKU, a 21st unit of one SKU, or more units than `Available Stock`, **When** the add action is triggered, **Then** `demo-web` blocks the addition and `demo-api` rejects any violating payload with HTTP `400`. |
| `AC-2.3` | `SAVE10` cap (`BR-005`) | **Given** an order has `Subtotal` of `1,500,000` VND and `discountCode` `"save10"`, **When** `demo-api` prices the order, **Then** the code normalizes to `"SAVE10"` and `Discount` is capped at `100,000` VND (not `150,000` VND). |
| `AC-2.4` | `VIP20` minimum & cap (`BR-006`) | **Given** an order has `Subtotal` of `900,000` VND with `"VIP20"`, **When** submitted to `demo-api`, **Then** it fails with `DISCOUNT_NOT_APPLICABLE`. **Given** `Subtotal` of `2,000,000` VND with `"VIP20"`, **Then** `Discount` is capped at `300,000` VND. |
| `AC-2.5` | Post-discount free shipping (`BR-007`) | **Given** `Subtotal` is `520,000` VND and `SAVE10` applies a `52,000` VND discount (`Subtotal - Discount = 468,000` VND), **When** `demo-api` calculates totals, **Then** `ShippingFee` is `30,000` VND; if `Subtotal - Discount >= 500,000` VND, `ShippingFee` is `0` VND. |

---

## 5. Journey 3: End-to-End Checkout, Authoritative Catalog Snapshot & Atomic Stock Reservation (`2.3`, `1.3`, `3.1`)

**Linked Requirements**: `REQ-003`, `REQ-006`, `REQ-007` | **Applicable Rules**: `BR-001`, `BR-002`, `BR-004`, `BR-005`, `BR-006`, `BR-007`

### Business Requirements

1. **Input Validation (`3.1`)**: `POST /api/orders` validates a non-empty valid `customerEmail`, 1–10 lines, 1–20 units per line, and no duplicate SKUs (`demo-api/Controllers/OrdersController.cs:22-27`, `demo-api/Services/OrderService.cs:157-182`).
2. **Authoritative Catalog Snapshot (`2.3`)**: `demo-api` never trusts client-supplied names or prices. For each SKU, `OrderService` calls `GET /api/products/{sku}` on `demo-inventory`, rejects unknown (`UNKNOWN_SKU`) or inactive (`INACTIVE_PRODUCT`) products, and freezes `Name` and `UnitPrice` onto each immutable `OrderLine` (`demo-api/Services/OrderService.cs:49-65`, `demo-api/Services/InventoryClient.cs:19-28`).
3. **Atomic & Idempotent Stock Reservation (`1.3`)**: `demo-api` maps `lines` to `items` and calls `POST /api/stock/reserve` with `{ orderId, items }` (`demo-api/Services/InventoryClient.cs:30-45`). `demo-inventory` validates all SKUs (aggregating duplicate SKUs if present) and either decrements all quantities together or leaves all stock unchanged, returning `409` (`INSUFFICIENT_STOCK` / `INACTIVE_PRODUCT`) or `404` (`UNKNOWN_SKU`), which `demo-api` surfaces as HTTP `409` passing through the upstream `code` (or falling back to `RESERVATION_FAILED`) (`demo-inventory/src/inventory.ts:53-88`, `demo-api/Services/OrderService.cs:71-74`, `demo-api/Services/BusinessRuleException.cs:15-16`). Retrying with the same `orderId` returns the existing `Reservation` without double-deduction (`demo-inventory/src/inventory.ts:58-60`).
4. **Post-Checkout Storefront Actions (`3.1`)**: Upon HTTP `201 Created` (`Status = "Pending"`), `demo-web` saves `customerEmail` to `localStorage` (`"shoplite.email"`), clears `"shoplite.cart"`, notifies the shopper of the 30-minute payment deadline, and reloads both the catalog (reflecting decremented stock) and the customer's order list (`demo-web/src/main.ts:133-154`).

### Acceptance Criteria

| ID | Scenario | Given / When / Then |
| :--- | :--- | :--- |
| `AC-3.1` | Authoritative price snapshot (`2.3`) | **Given** a SKU priced at `250,000` VND in `demo-inventory`, **When** an order is placed and the catalog price later changes, **Then** the stored `OrderLine.UnitPrice` remains `250,000` VND and `LineTotal` equals `250,000 * Quantity`. |
| `AC-3.2` | All-or-nothing reservation (`1.3`) | **Given** an order requests 2 units of SKU-A (stock 10) and 5 units of SKU-B (stock 2), **When** `POST /api/stock/reserve` executes, **Then** `demo-inventory` rejects the reservation with `INSUFFICIENT_STOCK` and SKU-A remains at stock `10`. |
| `AC-3.3` | Idempotent reserve retry (`1.3`) | **Given** a reservation already exists for `orderId = X`, **When** `POST /api/stock/reserve` is called again with `orderId = X`, **Then** `demo-inventory` returns HTTP `200` with the existing `Reservation` and does not deduct stock a second time. |
| `AC-3.4` | Inactive SKU rejection (`BR-002`) | **Given** a checkout payload includes an `Inactive Product` SKU, **When** `POST /api/orders` executes, **Then** `demo-api` rejects the order before creating it and no stock is reserved. |
| `AC-3.5` | Post-checkout UI refresh (`3.1`) | **Given** checkout succeeds with HTTP `201`, **When** `demo-web` handles the response, **Then** `"shoplite.email"` is saved, `"shoplite.cart"` is cleared, the 30-minute payment prompt is displayed, and catalog stock counts refresh immediately. |

---

## 6. Journey 4: Order Payment Within 30-Minute Window (`3.3`) & Automated Unpaid Expiration (`3.5`)

**Linked Requirements**: `REQ-009`, `REQ-011`, `REQ-014` (needs-clarification) | **Applicable Rules**: `BR-008`, `BR-009`

### Business Requirements

1. **Order Payment (`3.3`, `BR-008`)**: A shopper may pay a `Pending` order via the Pay button in `demo-web` (`POST /api/orders/{id}/pay`) within `PendingTimeToLive` (30 minutes of `CreatedAt`). On success, `demo-api` transitions `Status` to `"Paid"` and sets `PaidAt` (`demo-api/Controllers/OrdersController.cs:29-30`, `demo-api/Services/OrderService.cs:81-96`, `demo-web/src/main.ts:117-123`). Payment attempts after 30 minutes fail with `ORDER_EXPIRED` (`demo-api/Services/OrderService.cs:88-91`).
2. **Automated Unpaid Expiration (`3.5`, `BR-009`)**: Every polling cycle (`POLL_SECONDS`, default 15s), `demo-worker` fetches `GET /api/orders?status=Pending`, identifies orders where `Now - CreatedAt >= 30 minutes` (`PENDING_TTL_MINUTES`), and calls `POST /api/orders/{id}/expire` (`demo-worker/notify_worker/jobs.py:18-31`, `demo-worker/notify_worker/config.py:9-11`).
3. **Stock Release & Race Safety**: `demo-api` validates `Status == Pending` and age `>= 30m`, transitions `Status` to `"Expired"`, sets `ClosedAt`, and calls `POST /api/stock/release` in `demo-inventory` (`demo-api/Services/OrderService.cs:124-141`). If `demo-worker` receives HTTP `409` (order already paid, cancelled, or not yet expired), it skips the order safely (`demo-worker/notify_worker/jobs.py:18-31`).
4. **Boundary Note (`REQ-014`)**: At exact `30m`, `Pay` rejects only `age > 30m` and `ExpireAsync` rejects only `age < 30m`, so either action can succeed depending on arrival order (`demo-api/Services/OrderService.cs:88-91`, `demo-api/Services/OrderService.cs:131-134`).

### Acceptance Criteria

| ID | Scenario | Given / When / Then |
| :--- | :--- | :--- |
| `AC-4.1` | Timely payment (`BR-008`) | **Given** a `Pending` order created 10 minutes ago, **When** the shopper clicks Pay (`POST /api/orders/{id}/pay`), **Then** `Status` becomes `"Paid"`, `PaidAt` is recorded, and reserved stock remains held. |
| `AC-4.2` | Late payment rejection (`BR-008`) | **Given** a `Pending` order created 31 minutes ago, **When** `POST /api/orders/{id}/pay` is called, **Then** `demo-api` returns HTTP `409` with error code `ORDER_EXPIRED` and leaves the order unpaid. |
| `AC-4.3` | Automated expiration & stock release (`BR-009`) | **Given** a `Pending` order aged `>= 30` minutes, **When** `demo-worker` runs a cycle, **Then** it calls `POST /api/orders/{id}/expire`, `demo-api` marks the order `"Expired"` and releases its `Stock Reservation` in `demo-inventory`, and an expiration email is emitted in the same cycle. |
| `AC-4.4` | Concurrent pay/expire race (`3.5`) | **Given** a `Pending` order is paid by the customer just before `demo-worker` sends `POST /api/orders/{id}/expire`, **When** `demo-api` returns HTTP `409`, **Then** `demo-worker` skips the conflict without failing the cycle and proceeds to remaining orders. |

---

## 7. Journey 5: Order Cancellation, Stock Release & 24-Hour Paid Refund Tracking (`3.4`)

**Linked Requirements**: `REQ-010`, `REQ-016` (needs-clarification) | **Applicable Rules**: `BR-010`, `BR-011`

### Business Requirements

1. **Cancelling `Pending` Orders (`BR-010`)**: A `Pending` order may be cancelled at any time via `POST /api/orders/{id}/cancel`. `demo-api` sets `Status = "Cancelled"`, `RefundDue = 0`, records `ClosedAt`, and releases the `Stock Reservation` in `demo-inventory` (`demo-api/Services/OrderService.cs:98-121`, `demo-api/Models/Order.cs:33`).
2. **Cancelling `Paid` Orders (`BR-011`)**: A `Paid` order may be cancelled within `PaidCancellationWindow` (24 hours of `PaidAt`). `demo-api` sets `Status = "Cancelled"`, sets `RefundDue = order.Total`, records `ClosedAt`, and calls `POST /api/stock/release` (`demo-api/Services/OrderService.cs:15-16`, `demo-api/Services/OrderService.cs:105-120`). Attempts after 24 hours fail with `CANCELLATION_WINDOW_PASSED`.
3. **Terminal Immutability & UI Visibility**: `Cancelled` and `Expired` orders cannot transition to any other status (`demo-api/Services/OrderService.cs:112-113`). `demo-web` renders `"Refund due"` in VND on cancelled orders when `refundDue > 0` (`demo-web/src/main.ts:75-77`, `demo-web/src/main.ts:120-123`).
4. **Scope Caveat (`REQ-016`)**: Cancellation is whole-order only; partial line-item cancellation is not currently supported.

### Acceptance Criteria

| ID | Scenario | Given / When / Then |
| :--- | :--- | :--- |
| `AC-5.1` | Cancel `Pending` order (`BR-010`) | **Given** a `Pending` order with reserved stock, **When** `POST /api/orders/{id}/cancel` is called, **Then** `Status` becomes `"Cancelled"`, `RefundDue` is `0`, and `demo-inventory` increments `Available Stock` back by the reserved quantities. |
| `AC-5.2` | Cancel `Paid` order within 24h (`BR-011`) | **Given** a `Paid` order with `Total = 650,000` VND paid 6 hours ago, **When** `POST /api/orders/{id}/cancel` is called, **Then** `Status` becomes `"Cancelled"`, `RefundDue` equals `650,000` VND, reserved stock is released, and `demo-web` displays `"Refund due"` formatted in VND. |
| `AC-5.3` | Cancel `Paid` order after 24h (`BR-011`) | **Given** a `Paid` order paid 25 hours ago, **When** `POST /api/orders/{id}/cancel` is called, **Then** `demo-api` rejects the request with HTTP `409` and code `CANCELLATION_WINDOW_PASSED`, leaving `Status` as `"Paid"`. |
| `AC-5.4` | Terminal state immutability (`BR-010`, `BR-011`) | **Given** an order in `"Cancelled"` or `"Expired"` status, **When** any `pay`, `cancel`, or `expire` endpoint is invoked, **Then** `demo-api` rejects the transition with HTTP `409`. |

---

## 8. Journey 6: Customer Order History & Status-Driven Notifications (`3.2`, `4.1`, `4.2`)

**Linked Requirements**: `REQ-008`, `REQ-012`, `REQ-018` (planned `4.3`) | **Applicable Rules**: `BR-001`, `BR-012`, `BR-013`

### Business Requirements

1. **Order History Lookup (`3.2`, `BR-013`)**: `GET /api/orders` supports optional case-insensitive `email` and `status` query filters and returns orders sorted newest first (`demo-api/Controllers/OrdersController.cs:15-20`, `demo-api/Data/OrderRepository.cs:15-27`). On load, `demo-web` restores `"shoplite.email"` from `localStorage`, fetches matching orders, and renders each order's 8-character `Short Order ID` (`id.slice(0, 8)`), status, line summary, VND pricing breakdown, and `refundDue` (`demo-web/src/main.ts:61-81`, `demo-web/src/main.ts:156-162`).
2. **Notification Delivery Tracking (`4.2`)**: `demo-api` tracks `Order.NotifiedStatus` (initially `null`). `GET /api/orders/pending-notifications` returns only non-`Pending` orders where `NotifiedStatus != Status`, and `POST /api/orders/{id}/notified` records acknowledgement to guarantee at-most-once notification per status (`demo-api/Models/Order.cs:37-38`, `demo-api/Services/OrderService.cs:144-155`, `demo-api/Controllers/OrdersController.cs:40-44`).
3. **Notification Templates & JSONL Outbox (`4.1`, `BR-012`)**: After running expiration, `demo-worker` fetches `pending-notifications`, renders VND-formatted emails using `short_id` (`id[:8]`), appends `{ sentAt, orderId, status, to, subject, body }` to `OUTBOX_PATH` (`outbox.jsonl`), and calls `POST /api/orders/{id}/notified` (`demo-worker/notify_worker/jobs.py:35-45`, `demo-worker/notify_worker/outbox.py:5-14`):
   - **`Paid`**: Subject `"Order {short_id} confirmed"` with VND total (`demo-worker/notify_worker/templates.py:11-13`).
   - **`Cancelled`**: Subject `"Order {short_id} cancelled"`; when `refundDue > 0`, body includes the VND refund amount and `"5 working days"` SLA (`demo-worker/notify_worker/templates.py:14-18`).
   - **`Expired`**: Subject `"Order {short_id} expired"` explaining the 30-minute payment window expiry and stock release (`demo-worker/notify_worker/templates.py:19-21`).
   - **`Pending`**: Skipped (no notification emitted).

### Acceptance Criteria

| ID | Scenario | Given / When / Then |
| :--- | :--- | :--- |
| `AC-6.1` | Case-insensitive order history (`BR-013`) | **Given** a customer placed two orders under `"Alice@Example.com"`, **When** `demo-web` queries `GET /api/orders?email=alice@example.com`, **Then** both orders return newest first and display their 8-character `Short Order ID`. |
| `AC-6.2` | Paid confirmation email (`BR-012`) | **Given** an order transitions to `"Paid"` with `NotifiedStatus == null`, **When** `demo-worker` runs a notification cycle, **Then** one record with subject `"Order {short_id} confirmed"` and VND total is appended to `outbox.jsonl` and `NotifiedStatus` is updated to `"Paid"`. |
| `AC-6.3` | Cancelled paid refund SLA email (`BR-012`) | **Given** a `Paid` order is cancelled with `refundDue > 0`, **When** `demo-worker` processes `pending-notifications`, **Then** the emitted email has subject `"Order {short_id} cancelled"` and states the VND refund amount and `"5 working days"` SLA. |
| `AC-6.4` | Expired order email (`BR-012`) | **Given** an unpaid order is expired by `demo-worker`, **When** the notification phase executes in the same cycle, **Then** an email with subject `"Order {short_id} expired"` is appended to `outbox.jsonl`. |
| `AC-6.5` | Notification deduplication (`4.2`) | **Given** an order already has `NotifiedStatus == Status`, **When** subsequent `demo-worker` polling cycles run, **Then** the order is excluded from `GET /api/orders/pending-notifications` and no duplicate record is written to `outbox.jsonl`. |
