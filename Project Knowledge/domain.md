# ShopLite Domain Overview

## Business Overview

**ShopLite** is a four-application e-commerce system operating in **VND** (Vietnamese Dong) for an apparel and accessories storefront (`demo-inventory/src/catalog.ts:4-19`, `demo-api/Services/PricingService.cs:5`, `demo-web/index.html:6-10`).

Customers browse active products and live stock levels in `demo-web` (`storefront-web`), assemble a local shopping cart, and submit orders to `demo-api` (`orders-api`). On checkout, `demo-api` snapshots authoritative catalog names and unit prices from `demo-inventory` (`inventory-service`), applies promotional discount codes and shipping rules, and atomically reserves stock. Unpaid orders must be paid within **30 minutes**; otherwise, `demo-worker` (`notify-worker`) expires them automatically, triggering stock release and customer status notifications (`demo-worker/README.md:3-20`, `demo-api/Services/OrderService.cs:12-16`).

## User Personas

| Persona | Primary Apps | Goals & Actions |
| :--- | :--- | :--- |
| **Customer (Shopper)** | `demo-web` | Browse active products, see low-stock / out-of-stock indicators, manage a persistent cart, apply discount codes (`SAVE10`, `VIP20`), place orders, pay within 30 minutes, view order history by email, and cancel eligible orders (`demo-web/src/main.ts:29-162`). |
| **Customer Support / Operations** | `demo-api`, `demo-worker` | Inspect orders by email/status (`demo-api/Data/OrderRepository.cs:15-27`), verify `refundDue` amounts for cancelled paid orders (`demo-api/Services/OrderService.cs:110`), and audit emitted customer notifications in `outbox.jsonl` (`demo-worker/notify_worker/outbox.py:5-14`). |
| **Platform / System Operator** | `demo-inventory`, `demo-api`, `demo-worker` | Monitor `/health` endpoints (`demo-api/Program.cs:43`, `demo-inventory/src/app.ts:27-29`), configure polling/TTL/URL environment variables (`demo-worker/notify_worker/config.py:19-23`), and run one-shot (`--once`) or continuous expiration/notification cycles (`demo-worker/notify_worker/__main__.py:14-35`). |

## Core Entities

- **`Product` / `ProductView`** (`demo-inventory`): Seeded catalog record `{ sku, name, price, stock, active }` (`demo-inventory/src/catalog.ts:1-19`) exposed with derived `lowStock = (stock <= 5)` (`demo-inventory/src/inventory.ts:3-4`, `demo-inventory/src/inventory.ts:28-30`, `demo-inventory/src/inventory.ts:103-105`).
- **`Reservation` & `ReservationItem`** (`demo-inventory`): Order-scoped stock hold `{ orderId, items: [{ sku, quantity }], createdAt }` keyed by `orderId` (`demo-inventory/src/inventory.ts:6-15`, `demo-inventory/src/inventory.ts:34`).
- **`Cart` & `CartLine`** (`demo-web`): Client-side `Map<string, { product, quantity }>` persisted in `localStorage` under `"shoplite.cart"` (`demo-web/src/cart.ts:9-26`).
- **`Order` & `OrderLine`** (`demo-api`): Aggregate root containing `Id` (`Guid`), `CustomerEmail`, snapshotted `Lines` (`Sku`, `Name`, `Quantity`, `UnitPrice`, computed `LineTotal`), `DiscountCode`, pricing totals (`Subtotal`, `Discount`, `ShippingFee`, `Total`, `RefundDue`), `Status`, `NotifiedStatus`, and timestamps (`CreatedAt`, `PaidAt`, `ClosedAt`) (`demo-api/Models/Order.cs:11-43`).
- **Outbox Notification Record** (`demo-worker`): Rendered customer email record `{ sentAt, orderId, status, to, subject, body }` appended to `OUTBOX_PATH` (`outbox.jsonl`) (`demo-worker/notify_worker/jobs.py:41`, `demo-worker/notify_worker/outbox.py:11-14`, `demo-worker/notify_worker/templates.py:25`).

## Lifecycle & Cross-App Flows

### Order Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending : POST /api/orders (reserve stock)
    Pending --> Paid : POST /pay (within 30m, sets PaidAt)
    Pending --> Cancelled : POST /cancel (release stock, RefundDue = 0)
    Pending --> Expired : POST /expire (age >= 30m, release stock)
    Paid --> Cancelled : POST /cancel (within 24h of PaidAt, release stock, RefundDue = Total)
    Cancelled --> [*]
    Expired --> [*]
```

### Cross-App Checkout, Expiration & Notification Flow

```mermaid
sequenceDiagram
    participant Web as demo-web (storefront-web)
    participant API as demo-api (orders-api)
    participant Inv as demo-inventory (inventory-service)
    participant Worker as demo-worker (notify-worker)

    Web->>Inv: GET /api/products
    Inv-->>Web: Active ProductView[] (with lowStock)

    Web->>API: POST /api/orders (email, lines, discountCode)
    API->>Inv: GET /api/products/{sku} (snapshot name & unitPrice)
    API->>Inv: POST /api/stock/reserve (orderId, items)
    Inv-->>API: 200 Reservation (atomic & idempotent)
    API-->>Web: 201 Created Order (Status = Pending)

    alt Customer pays within 30 minutes
        Web->>API: POST /api/orders/{id}/pay
        API-->>Web: Order (Status = Paid, PaidAt set)
    else Unpaid after 30 minutes
        Worker->>API: GET /api/orders?status=Pending
        Worker->>API: POST /api/orders/{id}/expire
        API->>Inv: POST /api/stock/release (orderId)
        API-->>Worker: Order (Status = Expired)
    end

    Worker->>API: GET /api/orders/pending-notifications
    API-->>Worker: Unnotified non-Pending orders
    Note over Worker: Render VND email & append to outbox.jsonl
    Worker->>API: POST /api/orders/{id}/notified
```

## Key Invariants

1. **All-or-nothing stock reservation**: Either every SKU in an order is valid, active, and has sufficient unreserved stock—decrementing all requested quantities together—or no product stock changes (`demo-inventory/src/inventory.ts:53-88`).
2. **Idempotent reservation retries**: Calling `POST /api/stock/reserve` again with an already-reserved `orderId` returns the existing `Reservation` without double-deducting stock (`demo-inventory/src/inventory.ts:58-60`).
3. **Authoritative checkout snapshot**: `demo-api` never trusts client prices; it fetches `Name` and `UnitPrice` directly from `demo-inventory` at order creation and stores them on `OrderLine` (`demo-api/Services/OrderService.cs:49-65`).
4. **Stock always returns on non-fulfilled termination**: Transitioning an order to `Cancelled` (from `Pending` or `Paid`) or `Expired` (from `Pending`) releases its reservation in `demo-inventory` (`demo-api/Services/OrderService.cs:116`, `demo-api/Services/OrderService.cs:136`).
5. **Terminal states are immutable**: `Cancelled` and `Expired` orders cannot transition to any other status (`demo-api/Services/OrderService.cs:84-87`, `demo-api/Services/OrderService.cs:112-113`, `demo-api/Services/OrderService.cs:127-130`).
6. **At-least-once notification per status (with deduplication)**: `notify-worker` appends to `outbox.jsonl` before calling `POST /api/orders/{id}/notified`, and `Order.NotifiedStatus` prevents duplicate emails once acknowledged across polling cycles (`demo-api/Services/OrderService.cs:144-155`, `demo-worker/notify_worker/jobs.py:35-45`).

## Cross-Cutting Business Rules

- **BR-001 (Currency)**: All catalog prices, discounts, shipping fees, order totals, refunds, and email amounts are denominated in **VND** (`demo-inventory/src/catalog.ts:4-5`, `demo-api/Services/PricingService.cs:5`, `demo-web/src/format.ts:1-3`, `demo-worker/notify_worker/templates.py:1-2`).
- **BR-002 (Active catalog filtering)**: Inactive (`active: false`) discontinued SKUs are hidden from `GET /api/products` unless `?includeInactive=true` and rejected during order creation and stock reservation (`demo-inventory/src/app.ts:31-34`, `demo-inventory/src/catalog.ts:8-9`, `demo-api/Services/OrderService.cs:49-65`).
- **BR-003 (Low-stock threshold)**: Products with unreserved `stock <= 5` (`LOW_STOCK_THRESHOLD`) are flagged `lowStock: true`; the storefront displays `"Out of stock"` (Add disabled) at `0`, `"Only {stock} left"` when `lowStock`, and `"In stock"` otherwise (`demo-inventory/src/inventory.ts:3-4`, `demo-inventory/src/inventory.ts:103-105`, `demo-web/src/main.ts:32-36`).
- **BR-004 (Order & cart line limits)**: Orders must have 1–10 distinct SKUs (`MaxLinesPerOrder` / `MAX_LINES`), 1–20 units per SKU (`MaxQuantityPerLine` / `MAX_QUANTITY_PER_LINE`), valid customer email, and no duplicate SKUs; the cart enforces these limits client-side alongside available stock (`demo-api/Services/OrderService.cs:157-182`, `demo-web/src/cart.ts:4-5`, `demo-web/src/cart.ts:42-51`).
- **BR-005 (Discount code `SAVE10`)**: Normalized uppercase; applies 10% off `Subtotal`, capped at `100,000` VND with no minimum order value (`demo-api/Services/OrderService.cs:45`, `demo-api/Services/PricingService.cs:16`).
- **BR-006 (Discount code `VIP20`)**: Normalized uppercase; applies 20% off `Subtotal`, capped at `300,000` VND, only when `Subtotal >= 1,000,000` VND (otherwise `DISCOUNT_NOT_APPLICABLE`) (`demo-api/Services/PricingService.cs:18`).
- **BR-007 (Free shipping threshold)**: Standard shipping is `30,000` VND (`StandardShippingFee`) and waived to `0` VND when `Subtotal - Discount >= 500,000` VND (`FreeShippingThreshold`). The storefront displays a pre-discount shipping estimate (`subtotal >= 500,000`), while `orders-api` is authoritative after discounts (`demo-api/Services/PricingService.cs:8-9`, `demo-api/Services/PricingService.cs:26-29`, `demo-web/src/cart.ts:6-7`, `demo-web/src/cart.ts:36-39`, `demo-web/src/main.ts:58`).
- **BR-008 (30-minute payment window)**: A `Pending` order may be paid within `PendingTimeToLive` (30 minutes of `CreatedAt`); payment attempts after 30 minutes fail (`ORDER_EXPIRED`) (`demo-api/Services/OrderService.cs:12-13`, `demo-api/Services/OrderService.cs:88-91`, `demo-web/src/main.ts:140-149`).
- **BR-009 (Automatic unpaid expiration)**: `Pending` orders with age `Now - CreatedAt >= 30 minutes` (`PENDING_TTL_MINUTES`) are expired by `demo-worker` before notifications run so expiration emails send in the same cycle; HTTP `409` races are skipped safely (`demo-api/Services/OrderService.cs:124-141`, `demo-worker/notify_worker/config.py:9-11`, `demo-worker/notify_worker/jobs.py:18-32`, `demo-worker/notify_worker/jobs.py:48-52`). Note boundary detail: at exact `30m`, `Pay` (`> 30m`) and `ExpireAsync` (`< 30m`) are both permitted (`demo-api/Services/OrderService.cs:88-91`, `demo-api/Services/OrderService.cs:131-134`).
- **BR-010 (Pending cancellation)**: `Pending` orders can be cancelled at any time with `RefundDue = 0` and reserved stock released (`demo-api/Services/OrderService.cs:98-121`, `demo-api/Models/Order.cs:33`).
- **BR-011 (Paid cancellation & full refund)**: `Paid` orders can be cancelled within `PaidCancellationWindow` (24 hours of `PaidAt`), releasing reserved stock and setting `RefundDue = order.Total`; attempts after 24 hours fail (`CANCELLATION_WINDOW_PASSED`) (`demo-api/Services/OrderService.cs:15-16`, `demo-api/Services/OrderService.cs:105-120`).
- **BR-012 (Customer notification templates & refund SLA)**: `demo-worker` emits emails for `Paid` (`"Order {short_id} confirmed"`), `Cancelled` (`"Order {short_id} cancelled"`, adding refund amount and `"5 working days"` SLA when `refundDue > 0`), and `Expired` (`"Order {short_id} expired"`), skipping `Pending` (`demo-worker/notify_worker/templates.py:11-23`).
- **BR-013 (Order lookup ordering & short ID)**: Orders returned by `GET /api/orders` are filtered case-insensitively by `email` and/or `status` and sorted newest first; customer UI and emails reference the 8-character prefix (`short_id`) of the order `Guid` (`demo-api/Data/OrderRepository.cs:15-27`, `demo-web/src/main.ts:72`, `demo-worker/notify_worker/templates.py:7`, `demo-worker/notify_worker/templates.py:12,15,20`).
- **BR-014 (Volatile in-memory persistence)**: Both `demo-api` and `demo-inventory` currently hold all state in process memory with no database, meaning restarts reset stock to seeded values and discard orders/reservations (`demo-api/Data/OrderRepository.cs:6-13`, `demo-api/README.md:12`, `demo-inventory/src/inventory.ts:33-38`).
