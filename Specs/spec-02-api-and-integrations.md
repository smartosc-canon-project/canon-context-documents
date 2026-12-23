# Spec 02: API Contracts & Inter-App Integrations

## 1. Global Wire Conventions

All HTTP APIs and file-based records in **ShopLite** follow these canonical conventions (`conventions.md`):

- **Field Casing**: All JSON request/response payloads and JSONL outbox records use `camelCase` (`customerEmail`, `unitPrice`, `shippingFee`, `refundDue`, `orderId`, `createdAt`, `sentAt`) (`demo-api/Models/Order.cs:20-43`, `demo-web/src/api.ts:15-42`, `demo-worker/notify_worker/outbox.py:11-14`).
- **Enum Serialization**: `OrderStatus` is serialized as `PascalCase` strings via `JsonStringEnumConverter`: `"Pending"`, `"Paid"`, `"Cancelled"`, `"Expired"` (`demo-api/Models/Order.cs:3-9`, `demo-web/src/api.ts:13`).
- **Currency (`BR-001`)**: All monetary amounts (`price`, `unitPrice`, `lineTotal`, `subtotal`, `discount`, `shippingFee`, `total`, `refundDue`) are denominated in **VND** (`demo-inventory/src/catalog.ts:4-5`, `demo-api/Services/PricingService.cs:5`).
- **Short Order ID (`BR-013`)**: User-facing order references display the first 8 characters of `Order.id` (`id.slice(0, 8)` / `id[:8]`) (`demo-web/src/main.ts:72`, `demo-worker/notify_worker/templates.py:7-9`).
- **Content-Type**: Requests with bodies use `Content-Type: application/json`; responses return `application/json`.

## 2. `demo-inventory` (`inventory-service`) HTTP API

Base URL default: `http://localhost:4002` (`demo-inventory/src/server.ts:5-10`).

### 2.1 Endpoints Summary

| Method & Path | Query / Body | Success Response | Linked Features & Rules |
| :--- | :--- | :--- | :--- |
| `GET /health` | None | `200 { "status": "ok" }` | Feature `5.1` (`demo-inventory/src/app.ts:27-29`) |
| `GET /api/products` | Optional `?includeInactive=true` | `200 ProductView[]` | Features `1.1`, `1.2`; `BR-002`, `BR-003`; `REQ-001`, `REQ-002` (`demo-inventory/src/app.ts:31-34`) |
| `GET /api/products/:sku` | Path param `sku` | `200 ProductView` | Features `1.1`, `2.3`; `REQ-006` (`demo-inventory/src/app.ts:36-43`) |
| `POST /api/stock/reserve` | `{ orderId, items }` | `200 Reservation` | Feature `1.3`; `BR-002`; `REQ-003` (`demo-inventory/src/app.ts:45-53`) |
| `POST /api/stock/release` | `{ orderId }` | `200 { orderId, released }` | Features `1.3`, `3.4`, `3.5`; `REQ-010`, `REQ-011` (`demo-inventory/src/app.ts:55-62`) |

### 2.2 Payload Schemas

**`ProductView`** (`demo-inventory/src/catalog.ts:1-10`, `demo-inventory/src/inventory.ts:28-30,103-105`):
```json
{
  "sku": "TSHIRT-BLK-M",
  "name": "Classic Black T-Shirt (M)",
  "price": 250000,
  "stock": 4,
  "active": true,
  "lowStock": true
}
```
- `lowStock` is derived dynamically as `stock <= 5` (`LOW_STOCK_THRESHOLD`, `BR-003`).
- `GET /api/products` returns only `active: true` items unless `?includeInactive=true` is passed (`BR-002`).

**`POST /api/stock/reserve` Request & Response** (`demo-inventory/src/inventory.ts:6-15,58-88`):
```json
// Request
{
  "orderId": "d3b07384-d113-4ec6-a8d0-000000000001",
  "items": [
    { "sku": "TSHIRT-BLK-M", "quantity": 2 }
  ]
}

// Response (200 OK)
{
  "orderId": "d3b07384-d113-4ec6-a8d0-000000000001",
  "items": [
    { "sku": "TSHIRT-BLK-M", "quantity": 2 }
  ],
  "createdAt": "2026-11-10T09:15:00.000Z"
}
```
- **Atomicity**: Duplicate SKUs within `items` are aggregated before checking `stock >= qty`; if any SKU is unknown, inactive, or under-stocked, no stock is decremented (`demo-inventory/src/inventory.ts:62-88`).
- **Idempotency**: If `orderId` already has an active `Reservation`, the existing record is returned immediately **before** validating `items`, preventing double deduction on retries (`demo-inventory/src/inventory.ts:58-60`).

**`POST /api/stock/release` Request & Response** (`demo-inventory/src/app.ts:55-62`, `demo-inventory/src/inventory.ts:91-100`):
```json
// Request
{ "orderId": "d3b07384-d113-4ec6-a8d0-000000000001" }

// Response (200 OK)
{ "orderId": "d3b07384-d113-4ec6-a8d0-000000000001", "released": true }
```
- Returns `"released": false` (still `200 OK`) if no active reservation exists for `orderId`.

### 2.3 `demo-inventory` Error Envelope

All error responses from `demo-inventory` use the `{ code, skus }` envelope (`demo-inventory/src/app.ts:4-9,64-71`, `demo-inventory/src/inventory.ts:17-26`):

```json
{
  "code": "INSUFFICIENT_STOCK",
  "skus": ["TSHIRT-BLK-M"]
}
```

| HTTP Status | `code` | Trigger |
| :--- | :--- | :--- |
| `400` | `INVALID_REQUEST` | Missing/non-string `orderId`, non-array or empty `items`, or non-positive/non-integer `quantity` (`skus: []`). |
| `404` | `UNKNOWN_SKU` | Requested SKU does not exist in catalog (`GET /api/products/:sku` or `reserve`). |
| `409` | `INACTIVE_PRODUCT` | One or more requested SKUs have `active: false` (`BR-002`). |
| `409` | `INSUFFICIENT_STOCK` | One or more SKUs lack sufficient `Available Stock` for aggregated requested quantity. |
| `500` | `INTERNAL_ERROR` | Unhandled server exception (`skus: []`). |

## 3. `demo-api` (`orders-api`) HTTP API

Base URL default: `http://localhost:5080` (`demo-api/Controllers/OrdersController.cs:15-44`).

### 3.1 Endpoints Summary

| Method & Path | Caller(s) | Success Response | Linked Features & Rules |
| :--- | :--- | :--- | :--- |
| `GET /health` | Operators | `200 { "status": "ok" }` | Feature `5.1` (`demo-api/Program.cs:43`) |
| `GET /api/orders?email=&status=` | `demo-web`, `demo-worker` | `200 Order[]` (newest first) | Feature `3.2`, `3.5`; `BR-013`; `REQ-008` (`demo-api/Controllers/OrdersController.cs:15-17`, `demo-api/Data/OrderRepository.cs:15-27`) |
| `GET /api/orders/{id:guid}` | Support / Clients | `200 Order` | Feature `3.2` (`demo-api/Controllers/OrdersController.cs:19-20`) |
| `POST /api/orders` | `demo-web` | `201 Created` (`Location` header + `Order`) | Features `2.2`, `2.3`, `3.1`; `BR-004`–`BR-007`; `REQ-004`–`REQ-007` (`demo-api/Controllers/OrdersController.cs:22-27`) |
| `POST /api/orders/{id:guid}/pay` | `demo-web` | `200 Order` (`Status: "Paid"`) | Feature `3.3`; `BR-008`; `REQ-009` (`demo-api/Controllers/OrdersController.cs:29-30`) |
| `POST /api/orders/{id:guid}/cancel` | `demo-web` | `200 Order` (`Status: "Cancelled"`) | Feature `3.4`; `BR-010`, `BR-011`; `REQ-010` (`demo-api/Controllers/OrdersController.cs:32-33`) |
| `POST /api/orders/{id:guid}/expire` | `demo-worker` | `200 Order` (`Status: "Expired"`) | Feature `3.5`; `BR-009`; `REQ-011` (`demo-api/Controllers/OrdersController.cs:35-38`) |
| `GET /api/orders/pending-notifications` | `demo-worker` | `200 Order[]` | Features `4.1`, `4.2`; `BR-012`; `REQ-012` (`demo-api/Controllers/OrdersController.cs:40-41`) |
| `POST /api/orders/{id:guid}/notified` | `demo-worker` | `200 Order` (`notifiedStatus == status`) | Feature `4.2`; `REQ-012` (`demo-api/Controllers/OrdersController.cs:43-44`) |

### 3.2 Payload Schemas

**`POST /api/orders` Request (`CreateOrderRequest`)** (`demo-api/Models/Requests.cs:3-5`, `demo-web/src/api.ts:38-42`):
```json
{
  "customerEmail": "shopper@example.com",
  "lines": [
    { "sku": "TSHIRT-BLK-M", "quantity": 2 }
  ],
  "discountCode": "SAVE10"
}
```
- `discountCode` is optional (`null` or empty string permitted); when supplied, it is normalized uppercase (`demo-api/Services/OrderService.cs:45`).
- Validation limits (`BR-004`): valid email format, `1..10` distinct lines (`MaxLinesPerOrder`), `1..20` units per line (`MaxQuantityPerLine`), no duplicate SKUs (`demo-api/Services/OrderService.cs:157-182`).

**`Order` Response Schema** (`demo-api/Models/Order.cs:11-43`, `demo-web/src/api.ts:15-36`):
```json
{
  "id": "d3b07384-d113-4ec6-a8d0-000000000001",
  "customerEmail": "shopper@example.com",
  "lines": [
    {
      "sku": "TSHIRT-BLK-M",
      "name": "Classic Black T-Shirt (M)",
      "quantity": 2,
      "unitPrice": 250000,
      "lineTotal": 500000
    }
  ],
  "discountCode": "SAVE10",
  "subtotal": 500000,
  "discount": 50000,
  "shippingFee": 30000,
  "total": 480000,
  "refundDue": 0,
  "status": "Pending",
  "notifiedStatus": null,
  "createdAt": "2026-11-10T09:15:00.1234567Z",
  "paidAt": null,
  "closedAt": null
}
```
- **Pricing Calculation (`BR-005`, `BR-006`, `BR-007`)**:
  - `subtotal = sum(line.unitPrice * line.quantity)`.
  - `SAVE10`: `min(10% * subtotal, 100_000)` VND, no minimum (`demo-api/Services/PricingService.cs:16`).
  - `VIP20`: `min(20% * subtotal, 300_000)` VND when `subtotal >= 1_000_000` VND, else `400 DISCOUNT_NOT_APPLICABLE` (`demo-api/Services/PricingService.cs:18`).
  - `shippingFee`: `0` when `subtotal - discount >= 500_000` VND (`FreeShippingThreshold`), else `30_000` VND (`StandardShippingFee`) (`demo-api/Services/PricingService.cs:8-9,26-29`).
  - `total = subtotal - discount + shippingFee`.

### 3.3 `demo-api` Error Envelope

All business and validation failures in `demo-api` are converted by `BusinessRuleException` middleware into `{ code, message }` (`demo-api/Services/BusinessRuleException.cs:15-16`):

```json
{
  "code": "ORDER_EXPIRED",
  "message": "Order payment window of 30 minutes has passed."
}
```

| HTTP Status | `code` | Endpoint(s) & Condition |
| :--- | :--- | :--- |
| `400` | `INVALID_EMAIL` | Malformed or missing `customerEmail` on `POST /api/orders`. |
| `400` | `EMPTY_ORDER` | `lines` is null or empty (`BR-004`). |
| `400` | `TOO_MANY_LINES` | `lines.length > 10` (`MaxLinesPerOrder`, `BR-004`). |
| `400` | `INVALID_QUANTITY` | Line `quantity < 1` or `> 20` (`MaxQuantityPerLine`, `BR-004`). |
| `400` | `DUPLICATE_SKU` | Same SKU appears more than once in `lines` (`BR-004`). |
| `400` | `INVALID_DISCOUNT_CODE` | Unrecognized `discountCode` (not `SAVE10` or `VIP20`). |
| `400` | `DISCOUNT_NOT_APPLICABLE` | `VIP20` applied when `subtotal < 1,000,000` VND (`BR-006`). |
| `400` | `UNKNOWN_SKU` | SKU not found (or blank) during checkout snapshot against `demo-inventory` (`Feature 2.3`). |
| `404` | `ORDER_NOT_FOUND` | Unknown `id` on `GET`, `/pay`, `/cancel`, `/expire`, or `/notified`. |
| `400` | `INACTIVE_PRODUCT` | SKU has `active: false` in `demo-inventory` during checkout snapshot (`BR-002`). |
| `409` | `INSUFFICIENT_STOCK` / `INACTIVE_PRODUCT` / `RESERVATION_FAILED` | `demo-inventory` rejected `POST /api/stock/reserve` (passes through upstream `409` `code`, or falls back to `RESERVATION_FAILED`). |
| `409` | `ORDER_NOT_PAYABLE` | `/pay` called on non-`Pending` order. |
| `409` | `ORDER_EXPIRED` | `/pay` called after 30-minute `Payment Window` (`BR-008`). |
| `409` | `ORDER_NOT_CANCELLABLE` | `/cancel` called on `Cancelled` or `Expired` order. |
| `409` | `CANCELLATION_WINDOW_PASSED` | `/cancel` called on `Paid` order more than 24h after `PaidAt` (`BR-011`). |
| `409` | `ORDER_NOT_EXPIRABLE` | `/expire` called on non-`Pending` order. |
| `409` | `ORDER_NOT_DUE` | `/expire` called when `Now - CreatedAt < 30m` (`BR-009`). |

## 4. Inter-App Integration Details

### 4.1 `demo-api` <-> `demo-inventory` Field & Call Mapping

- **Field Mapping (`lines` -> `items`)**: `orders-api` and `storefront-web` name order line arrays `lines`; `InventoryClient` translates `order.Lines` to `{ orderId, items: [{ sku, quantity }] }` when calling `POST /api/stock/reserve` (`demo-api/Services/InventoryClient.cs:30-49`, `demo-inventory/src/inventory.ts:10-15`).
- **Checkout Snapshot Sequence**: Before reserving stock, `OrderService` calls `GET /api/products/{sku}` for each requested line to validate existence and `active == true`, copying `Name` and `Price` (`UnitPrice`) onto `OrderLine` (`demo-api/Services/OrderService.cs:49-65`, `demo-api/Services/InventoryClient.cs:19-28`).
- **Release on Termination**: Both `CancelAsync` (`Pending` or `Paid`) and `ExpireAsync` (`Pending`) call `POST /api/stock/release` with `{ orderId }` (`demo-api/Services/OrderService.cs:116,136`, `demo-api/Services/InventoryClient.cs:51-55`).

### 4.2 `demo-worker` <-> `demo-api` Polling & Conflict Tolerance

- **Cycle Ordering**: `demo-worker` executes `expire_pending_orders` before `send_notifications` in every cycle so newly expired orders are immediately returned by `GET /api/orders/pending-notifications` (`demo-worker/notify_worker/jobs.py:48-52`).
- **409 Conflict Tolerance**: When `POST /api/orders/{id}/expire` returns HTTP `409` (such as `ORDER_NOT_EXPIRABLE` if a customer paid or cancelled concurrently, or `ORDER_NOT_DUE` if `PENDING_TTL_MINUTES < 30`), `expire_pending_orders` logs/skips the order without aborting the cycle (`demo-worker/notify_worker/jobs.py:27-31`, `demo-worker/notify_worker/config.py:9-11`).
- **Notification Acknowledgement**: `send_notifications` renders templates for `Paid`, `Cancelled`, and `Expired` (skipping `Pending`, which yields `None`), appends rendered messages to the outbox, and always calls `POST /api/orders/{id}/notified` so `NotifiedStatus` advances to `Status` (`demo-worker/notify_worker/jobs.py:35-45`, `demo-api/Services/OrderService.cs:144-155`).

### 4.3 `demo-web` Browser `localStorage` Contracts

| Key | Value Format | Lifecycle & Guardrails |
| :--- | :--- | :--- |
| `"shoplite.cart"` | JSON array of `{ product: Product, quantity: number }` hydrated into `Map<string, CartLine>` (`demo-web/src/cart.ts:9-26,66-68`) | Enforces `MAX_LINES = 10`, `MAX_QUANTITY_PER_LINE = 20`, and `quantity <= product.stock` (`BR-004`). Cleared on successful checkout (`demo-web/src/main.ts:146`). Displays pre-discount shipping estimate (`0` if `subtotal >= 500_000`, else `30_000`) labeled `"Shipping (before discount)"` (`BR-007`, `demo-web/src/cart.ts:6-7,36-39`, `demo-web/src/main.ts:58`). |
| `"shoplite.email"` | Raw customer email string (`demo-web/src/main.ts:15`) | Saved on successful checkout and restored on page load to auto-populate `#email` and fetch customer order history via `GET /api/orders?email=` (`demo-web/src/main.ts:145,160-162`, `REQ-007`, `REQ-008`). |

### 4.4 `demo-worker` JSONL Outbox Record Schema (`outbox.jsonl`)

Each line appended to `OUTBOX_PATH` (default `outbox.jsonl`, UTF-8) is a self-contained JSON object (`demo-worker/notify_worker/outbox.py:5-14`, `demo-worker/notify_worker/templates.py:1-25`):

```json
{
  "sentAt": "2026-11-10T09:46:02.123456+00:00",
  "orderId": "d3b07384-d113-4ec6-a8d0-000000000001",
  "status": "Cancelled",
  "to": "shopper@example.com",
  "subject": "Order d3b07384 cancelled",
  "body": "Your order d3b07384 has been cancelled. A refund of 480.000 VND will be processed within 5 working days."
}
```

| `status` | Subject Template (`short_id = id[:8]`) | Body Content (`BR-012`, `BR-001`) |
| :--- | :--- | :--- |
| `"Paid"` | `"Order {short_id} confirmed"` | Confirms payment received with `total` formatted via `format_vnd` (dot thousands separators, e.g., `180.000 VND`) (`demo-worker/notify_worker/templates.py:1-2,11-13`). |
| `"Cancelled"` | `"Order {short_id} cancelled"` | Confirms cancellation; when `refundDue > 0`, includes formatted `refundDue` amount and `"5 working days"` refund SLA (`demo-worker/notify_worker/templates.py:14-18`). |
| `"Expired"` | `"Order {short_id} expired"` | Explains 30-minute unpaid expiration and stock release, inviting the customer to reorder (`demo-worker/notify_worker/templates.py:19-21`). |
| `"Pending"` | *(none)* | Skipped (`render()` returns `None`; no outbox line written) (`demo-worker/notify_worker/templates.py:22-23`). |
