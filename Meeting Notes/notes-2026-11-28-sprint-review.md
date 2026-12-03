# ShopLite Sprint Review & Stakeholder Demo

- **Date**: 2026-11-28
- **Meeting Type**: Sprint Review, Demo & Next-Sprint Planning
- **Facilitator**: Linh Tran (Product Owner)
- **Attendees**:
  - **Linh Tran** — Product Owner
  - **Minh Nguyen** — Operations Lead
  - **Ha Pham** — Customer Support Lead
  - **Duc Le** — Tech Lead
  - **Trang Vo** — Merchandising Manager

---

## 1. Agenda

1. Live end-to-end sprint demo of completed (`done`) features (`1.1`–`1.3`, `2.1`–`2.3`, `3.1`–`3.5`, `4.1`–`4.2`, `5.1`)
2. Status update on `in-progress` feature `5.2` and `planned` features (`1.4`, `4.3`)
3. Review of 2026-11-25 stakeholder demo feedback (`REQ-015`–`REQ-018`) and open `REQ-014`
4. Next-sprint priorities, decisions, and action items

---

## 2. Sprint Demo Summary: Completed (`done`) Features

Duc Le ran a live end-to-end demo across `demo-inventory`, `demo-api`, `demo-web`, and `demo-worker`, confirming all 14 core features (`1.1`–`1.3`, `2.1`–`2.3`, `3.1`–`3.5`, `4.1`–`4.2`, `5.1`) are **`done`** and aligned with `BR-001`–`BR-014`:

| Group | Feature ID & Title (`done`) | Demonstrated Capability & Traceability |
| :--- | :--- | :--- |
| Catalog & Inventory | `1.1` Product Catalog Browsing | Active **VND** products in `storefront-web`; inactive SKUs excluded unless `?includeInactive=true` (`REQ-001`, `BR-001`, `BR-002`) |
| Catalog & Inventory | `1.2` Low-Stock & Out-of-Stock Signaling | `lowStock` at `<= 5` (`"Only {stock} left"`); `"Out of stock"` disables Add button (`REQ-002`, `BR-003`) |
| Catalog & Inventory | `1.3` Atomic & Idempotent Stock Reservation | All-or-nothing `POST /api/stock/reserve` by `orderId` and stock restoration on release (`REQ-003`) |
| Shopping Cart & Pricing | `2.1` Persistent Shopping Cart & Guardrails | `"shoplite.cart"` in `localStorage` enforcing max `10` SKUs and `20` units/SKU (`REQ-004`, `BR-004`) |
| Shopping Cart & Pricing | `2.2` Pricing, Discount Codes & Free Shipping | `SAVE10`, `VIP20`, and `30,000` **VND** shipping waived when `Subtotal - Discount >= 500,000` **VND** (`REQ-005`, `BR-005`–`BR-007`) |
| Shopping Cart & Pricing | `2.3` Authoritative Catalog Snapshot on Checkout | Checkout fetches `Name` & `UnitPrice` from `demo-inventory` and freezes them on `OrderLine` (`REQ-006`) |
| Order Lifecycle | `3.1` End-to-End Order Placement & Checkout | Reserves stock, creates `Pending` order, saves `"shoplite.email"`, clears cart, refreshes UI (`REQ-007`) |
| Order Lifecycle | `3.2` Customer Order History & Filtering | Case-insensitive `email`/`status` query sorted newest first; displays 8-char `short_id` (`REQ-008`, `BR-013`) |
| Order Lifecycle | `3.3` Order Payment Within 30-Minute Window | `POST /api/orders/{id}/pay` sets `PaidAt`; enforces `ORDER_EXPIRED` past `30m` (`REQ-009`, `BR-008`) |
| Order Lifecycle | `3.4` Order Cancellation, Stock Release & Refund Tracking | `Pending` (`RefundDue = 0`) and `24h` `Paid` (`RefundDue = Total`) cancellation + stock release (`REQ-010`, `BR-010`, `BR-011`) |
| Order Lifecycle | `3.5` Automated Unpaid Order Expiration | `notify-worker` expires `Pending` orders at `>= 30m` every `15s`, skips `409` races (`REQ-011`, `BR-009`) |
| Customer Notifications | `4.1` Customer Status Email Templates & JSONL Outbox | **VND** emails in `outbox.jsonl` for `Paid`, `Cancelled` (`"5 working days"` SLA), `Expired` (`REQ-012`, `BR-012`) |
| Customer Notifications | `4.2` Notification Delivery Tracking & Idempotency | `Order.NotifiedStatus` prevents duplicate emails across polling cycles (`REQ-012`) |
| Platform & Operations | `5.1` Health Probes & Fault-Tolerant Worker Retries | `/health` probes on both HTTP services; `--once` mode and `3` linear retries on 5xx/network errors (`REQ-011`) |

### Demo Walkthrough Observations
- **Storefront & Pricing**: Trang Vo verified `"Only {stock} left"` badges on low-stock items (`<= 5`) and confirmed `VIP20` (`20%` off up to `300,000` **VND**, minimum `1,000,000` **VND**) and `SAVE10` (`10%` off up to `100,000` **VND**) behave per `BR-005` and `BR-006`.
- **Expiration & Outbox**: Minh Nguyen ran `demo-worker` against an expired `Pending` order, confirming `POST /api/orders/{id}/expire` released reserved stock in `demo-inventory` and appended `"Order {short_id} expired"` to `outbox.jsonl` without duplicating on subsequent polls.
- **Refund Visibility**: Ha Pham verified cancelled `Paid` orders show `Refund due` in `storefront-web` and emit `"5 working days"` SLA messaging in `outbox.jsonl` (`BR-011`, `BR-012`).
- **Resilience & Health Checks**: Duc Le triggered `/health` on both `inventory-service` (`:4001`) and `orders-api` (`:5080`) and confirmed `notify-worker` `--once` mode and linear retry handling (`5.1`).

---

## 3. In-Progress & Planned Features

### 3.1 `in-progress`: Feature `5.2` — Persistent Relational Database Storage (`REQ-013`, `BR-014`)
- Duc Le reported that repository abstractions and database schema design are actively underway for `demo-api` (replacing `ConcurrentDictionary` in `OrderRepository`) and `demo-inventory` (replacing in-memory `Map`s).
- Remaining work includes transactional reservation/release queries and automated restart-survival integration tests.
- Minh Nguyen emphasized that `5.2` is the final blocker before staging deployments can keep order and stock data across restarts (`BR-014`).

### 3.2 `planned`: Upcoming Features `1.4` and `4.3`
- **`1.4` Admin Catalog Management API (`demo-inventory`)**: Add CRUD and restock endpoints so operators can add SKUs, update **VND** prices, restock inventory, and toggle `active` without code edits or restarts (`REQ-017`).
- **`4.3` Transactional Email Provider Integration (`demo-worker`)**: Replace local `outbox.jsonl` append logic with an SMTP or transactional email API adapter (`REQ-018`).

### 3.3 Feature & Requirement Status Snapshot

| Status Bucket | Feature IDs | Linked Requirements | Notes |
| :--- | :--- | :--- | :--- |
| `done` | `1.1`–`1.3`, `2.1`–`2.3`, `3.1`–`3.5`, `4.1`–`4.2`, `5.1` | `REQ-001`–`REQ-012` (`REQ-019` merged) | Verified in end-to-end sprint demo |
| `in-progress` | `5.2` | `REQ-013` | Relational DB migration underway |
| `planned` | `1.4`, `4.3` | `REQ-017`, `REQ-018` (`new`) | Scheduled for next sprint kickoff |
| Open Policy / Rejected | `2.2`, `3.3`, `3.4` / `null` | `REQ-014`–`REQ-016` (`needs-clarification`), `REQ-020` (`rejected`) | Policy rulings targeted for `2026-12-02` |

---

## 4. Stakeholder Demo Feedback (`2026-11-25`–`2026-11-28`)

The team reviewed feedback collected from the 2026-11-25 stakeholder demo and Linh Tran's follow-up email:

| ID | Raised By | Status | Feedback Summary & Next Steps |
| :--- | :--- | :--- | :--- |
| `REQ-015` | Ha Pham | `needs-clarification` | Customers entering `SAVE10`/`VIP20` in the cart are surprised when free shipping disappears at checkout because `Subtotal - Discount` falls below `500,000` **VND** (`BR-007`). Must decide: add a quote endpoint in `demo-api` or keep `"Shipping (before discount)"` copy in `demo-web`. |
| `REQ-016` | Ha Pham | `needs-clarification` | Support asked whether customers can cancel a single item from a `Paid` multi-item order for a partial refund (`3.4`). Requires rules for `VIP20` `1,000,000` **VND** minimum and shipping threshold recalculation before changing `orderId`-scoped releases. |
| `REQ-014` | Minh Nguyen | `needs-clarification` | Still awaiting PO ruling on exact 30-minute `Pay` vs. `/expire` tie-breaker or worker grace buffer (`BR-008`, `BR-009`). |
| `REQ-017` | Trang Vo | `new` (`1.4`) | Merchandising needs self-service SKU creation, price edits, restocking, and `active` toggling without restarts (`1.4`). |
| `REQ-018` | Linh Tran | `new` (`4.3`) | Real customer inbox delivery via SMTP or transactional email API (`4.3`) is required prior to external customer launch. |

---

## 5. Next-Sprint Priorities, Decisions & Action Items

The group agreed on three priorities for the next sprint:
1. **Complete `5.2` (`REQ-013`)**: Ship durable relational database persistence in `demo-api` and `demo-inventory` so no state is lost on restart (`BR-014`).
2. **Close `needs-clarification` Policies (`REQ-014`, `REQ-015`, `REQ-016`)**: Publish final PO decisions so engineering can either update behavior or close out questions.
3. **Initiate `1.4` (`REQ-017`) & `4.3` (`REQ-018`)**: Finalize technical specs for Admin Catalog Management API and Transactional Email Provider Integration.

| Decision / Action Item | Owner | Due Date | Linked IDs |
| :--- | :--- | :--- | :--- |
| Accept all 14 MVP features (`1.1`–`1.3`, `2.1`–`2.3`, `3.1`–`3.5`, `4.1`–`4.2`, `5.1`) as `done` | Linh Tran | Done (2026-11-28) | `REQ-001`–`REQ-012` |
| Complete relational DB migration & restart-durability tests for `orders-api` and `inventory-service` | Duc Le | 2026-12-05 | `REQ-013`, `5.2`, `BR-014` |
| Issue final Product Owner rulings on `REQ-014`, `REQ-015`, and `REQ-016` | Linh Tran | 2026-12-02 | `REQ-014`–`REQ-016` |
| Define endpoint specs for Admin Catalog Management (`1.4`) and SMTP/API adapter criteria (`4.3`) | Trang Vo & Minh Nguyen | 2026-12-04 | `REQ-017`, `REQ-018`, `1.4`, `4.3` |
| Audit `outbox.jsonl` sample records against `BR-012` copy (`"5 working days"` refund SLA) | Ha Pham | 2026-12-03 | `REQ-012`, `4.1`, `BR-012` |
