# ShopLite Core Workflows & Requirements Workshop

- **Date**: 2026-10-22
- **Meeting Type**: Stakeholder Requirements Workshop
- **Facilitator**: Minh Nguyen (Operations Lead)
- **Attendees**:
  - **Linh Tran** — Product Owner
  - **Minh Nguyen** — Operations Lead
  - **Ha Pham** — Customer Support Lead
  - **Duc Le** — Tech Lead
  - **Trang Vo** — Merchandising Manager

---

## 1. Agenda & Follow-Ups Since Kickoff

1. Review Product Owner email updates (`REQ-004`, `REQ-005`, `REQ-019`)
2. Walk through post-checkout lifecycle workflows (`REQ-008`–`REQ-012`)
3. Align on persistence constraints (`REQ-013`, `BR-014`)
4. Capture early policy open questions (`REQ-014`, `REQ-015`)
5. Confirm workshop decisions and action items

Minh Nguyen opened the workshop by reviewing Linh Tran's 2026-10-20 email, which formalized **`REQ-004`** (`2.1`, `"shoplite.cart"` persistence and 10-SKU / 20-unit limits) and **`REQ-005`** (`2.2`, `SAVE10`, `VIP20`, and `30,000` **VND** shipping waived at `500,000` **VND**). The email also included a note requesting a `"low stock"` warning below 6 units (logged as **`REQ-019`** for duplicate triage against `REQ-002`).

Today's session focused on the remaining core workflows (`REQ-008`–`REQ-013`) and surfacing early edge-case questions (`REQ-014`, `REQ-015`).

---

## 2. Core Workflows Deep Dive (`REQ-008`–`REQ-013`)

### 2.1 Order History, Filtering & Short Order ID (`REQ-008`, Feature `3.2`, `BR-013`)
- **Customer Lookup**: Ha Pham explained that shoppers frequently check order status without creating full accounts. `GET /api/orders` will support case-insensitive filtering by `email` and/or `status`, returning results **newest first**.
- **Short Order ID (`short_id`)**: Full `Guid` identifiers are hard to read over support calls, so both `storefront-web` order cards and `notify-worker` email subjects will display the 8-character prefix (`short_id`).
- **UI Persistence**: `demo-web` will persist `"shoplite.email"` in `localStorage` so returning customers see their order list automatically on reload.

### 2.2 30-Minute Payment Window (`REQ-009`, Feature `3.3`, `BR-008`)
- Newly placed orders start in `Pending` (`OrderStatus`), holding stock in `demo-inventory`.
- Customers pay directly from their order list in `demo-web` via `POST /api/orders/{id}/pay`.
- Payment must occur within `PendingTimeToLive` (**30 minutes** of `CreatedAt`); late attempts must fail with `ORDER_EXPIRED` (`409`). Successful payment sets `PaidAt` and transitions status to `Paid`.

### 2.3 Cancellation, Stock Release & 24-Hour Refund SLA (`REQ-010`, Feature `3.4`, `BR-010`, `BR-011`)
- **Pending Cancellation (`BR-010`)**: Shoppers can cancel `Pending` orders at any time via `POST /api/orders/{id}/cancel`, setting `RefundDue = 0` and immediately releasing the **Stock Reservation** in `demo-inventory`.
- **Paid Cancellation Window (`BR-011`)**: Shoppers can cancel a `Paid` order within `PaidCancellationWindow` (**24 hours** of `PaidAt`). `orders-api` releases reserved stock and sets `RefundDue = order.Total`, displaying `Refund due` clearly in `storefront-web`. Attempts past 24 hours fail with `CANCELLATION_WINDOW_PASSED`.
- **Immutability**: Once `Cancelled` or `Expired`, an order cannot transition to any other status.

### 2.4 Automatic Unpaid Order Expiration (`REQ-011`, Feature `3.5`, `BR-009`)
- Minh Nguyen emphasized that operations must not manually clear stale holds.
- `demo-worker` (`notify-worker`) will poll `GET /api/orders?status=Pending` every `15` seconds (`POLL_SECONDS`), identify orders where `Now - CreatedAt >= PENDING_TTL_MINUTES` (30 minutes), and invoke `POST /api/orders/{id}/expire`.
- Expiration triggers `POST /api/stock/release` in `demo-inventory` and transitions the order to `Expired`.
- **Cycle Ordering**: Expiration runs *before* notification polling in each worker cycle so newly expired orders receive their notification in the same pass. If an order was paid or cancelled concurrently (HTTP `409`), the worker skips it cleanly.

### 2.5 Notification Outbox & Delivery Tracking (`REQ-012`, Features `4.1`, `4.2`, `BR-012`)
Ha Pham walked through the required customer email copy and **Notification Tracking** rules:

| Order Status | Email Triggered? | Subject Format | Key Body Requirements |
| :--- | :--- | :--- | :--- |
| `Pending` | No (skipped) | — | No email sent at order creation |
| `Paid` | Yes | `"Order {short_id} confirmed"` | Confirms payment and **VND** order total |
| `Cancelled` | Yes | `"Order {short_id} cancelled"` | When `refundDue > 0`, states **VND** `refundDue` amount and **`"5 working days"`** refund SLA |
| `Expired` | Yes | `"Order {short_id} expired"` | Explains the 30-minute **Payment Window** elapsed and reserved stock was released |

- **Idempotency (`4.2`)**: `Order.NotifiedStatus` (initially `null`) tracks the last communicated status. `notify-worker` fetches `GET /api/orders/pending-notifications`, appends `{ sentAt, orderId, status, to, subject, body }` to `OUTBOX_PATH` (`outbox.jsonl`), and calls `POST /api/orders/{id}/notified` so no duplicate emails are emitted.

### 2.6 Persistence Needs (`REQ-013`, Feature `5.2`, `BR-014`)
- Duc Le confirmed that the initial build uses in-memory storage (`ConcurrentDictionary` in `demo-api` `OrderRepository` and JavaScript `Map`s in `demo-inventory`).
- Minh Nguyen and Trang Vo agreed this is acceptable only for local demos and prototyping (`BR-014`): any production deployment requires durable relational database storage (`5.2`, `REQ-013`) so active orders, stock levels, and reservations survive restarts instead of resetting to seeded data.
- Ha Pham added that Customer Support needs `Order` records, `RefundDue` amounts, and `NotifiedStatus` flags to survive service restarts so support never loses audit trails for 24-hour paid cancellations.

### 2.7 Workshop Order Lifecycle Summary (`OrderStatus` Transitions)

| From Status | Trigger / Endpoint | Guard Condition | Resulting Status & Side Effects |
| :--- | :--- | :--- | :--- |
| `(new)` | `POST /api/orders` (`3.1`) | Valid email, 1–10 lines, 1–20 qty, active SKUs, stock reserved | `Pending`; stock held in `demo-inventory` |
| `Pending` | `POST /api/orders/{id}/pay` (`3.3`) | Within 30-minute **Payment Window** (`BR-008`) | `Paid`; sets `PaidAt`, queues `Paid` email |
| `Pending` | `POST /api/orders/{id}/cancel` (`3.4`) | None (`BR-010`) | `Cancelled`; `RefundDue = 0`, releases stock, queues `Cancelled` email |
| `Pending` | `POST /api/orders/{id}/expire` (`3.5`) | Age `>= 30m` (`BR-009`) | `Expired`; releases stock, queues `Expired` email |
| `Paid` | `POST /api/orders/{id}/cancel` (`3.4`) | Within 24h **Paid Cancellation Window** (`BR-011`) | `Cancelled`; `RefundDue = Total`, releases stock, queues `Cancelled` email |

---

## 3. Early Open Questions (`REQ-014`, `REQ-015`)

| ID | Raised By | Area | Open Question & Trade-Off |
| :--- | :--- | :--- | :--- |
| `REQ-014` | Minh Nguyen | `3.3` / `3.5` Payment vs. Expiration | At the exact 30-minute mark, if a shopper clicks **Pay** while `notify-worker` calls `/expire`, which one should win? Should `notify-worker` include a short grace buffer before expiring? |
| `REQ-015` | Ha Pham | `2.2` Cart Estimate vs. Checkout Total | `PricingService` applies `FreeShippingThreshold` (`500,000` **VND**) after discounts (`Subtotal - Discount >= 500,000`), while `demo-web` estimates shipping before discounts. Should the cart compute discounts live before checkout? |

### Additional Stakeholder Notes
- **Support Escalations**: Ha Pham asked whether support agents will have a way to verify **Refund Due** calculations and audit emails sent to customers. Duc Le confirmed `GET /api/orders?email=&status=` (`3.2`) exposes `refundDue`, and `outbox.jsonl` (`4.1`) records every rendered message (`sentAt`, `orderId`, `status`, `to`, `subject`, `body`).
- **Stock Release Guarantees**: Trang Vo requested confirmation that every non-fulfilled termination (`Cancelled` from `Pending`/`Paid` and `Expired` from `Pending`) returns held stock to **Available Stock**. Duc Le confirmed `orders-api` calls `POST /api/stock/release` in both `Cancel` and `Expire` transitions.
- **Worker Resilience**: Minh Nguyen noted that transient `orders-api` blips should not crash the polling loop; Duc Le agreed `notify-worker` should retry `5xx`/network errors and support a `--once` CLI mode (`5.1`).

---

## 4. Decisions & Action Items

| Item | Owner | Due / Status | Linked IDs |
| :--- | :--- | :--- | :--- |
| Lock `OrderStatus` lifecycle (`Pending`, `Paid`, `Cancelled`, `Expired`) and 24h `PaidCancellationWindow` | Linh Tran & Ha Pham | Agreed | `REQ-009`, `REQ-010`, `BR-008`–`BR-011` |
| Run expiration before notifications in `notify-worker` and deduplicate via `NotifiedStatus` | Duc Le | Agreed | `REQ-011`, `REQ-012`, `3.5`, `4.2` |
| Schedule formal Scope Alignment Review to accept `REQ-006`–`REQ-010` and triage `REQ-019` | Linh Tran | 2026-11-02 | `REQ-006`–`REQ-010`, `REQ-019` |
| Prepare database persistence migration plan (`ConcurrentDictionary` / `Map` -> relational DB) | Duc Le | 2026-11-18 | `REQ-013`, `5.2`, `BR-014` |
| Investigate 30-minute boundary race and live cart discount quote options | Duc Le & Ha Pham | 2026-11-02 | `REQ-014`, `REQ-015` |
