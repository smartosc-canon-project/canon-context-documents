# ShopLite Scope Alignment & Requirements Review

- **Date**: 2026-11-02
- **Meeting Type**: Scope Alignment & Requirements Review
- **Facilitator**: Linh Tran (Product Owner)
- **Attendees**:
  - **Linh Tran** — Product Owner
  - **Minh Nguyen** — Operations Lead
  - **Ha Pham** — Customer Support Lead
  - **Duc Le** — Tech Lead
  - **Trang Vo** — Merchandising Manager

---

## 1. Agenda & Meeting Purpose

1. Formalize acceptance of core checkout and lifecycle requirements (`REQ-006`–`REQ-010`)
2. Triage duplicate (`REQ-019`) and out-of-scope (`REQ-020`) requests
3. Debate `needs-clarification` edge cases (`REQ-014`, `REQ-015`, `REQ-016`)
4. Capture post-MVP roadmap items (`REQ-017`, `REQ-018`)
5. Assign follow-up owners before the UX walkthrough and operations sync

The team met on **2026-11-02** (`Requirements review`) to formally accept the core checkout and order lifecycle requirements (`REQ-006`–`REQ-010`), triage duplicate (`REQ-019`) and out-of-scope (`REQ-020`) asks, debate open `needs-clarification` policy questions (`REQ-014`, `REQ-015`, `REQ-016`), and log future roadmap requests (`REQ-017`, `REQ-018`).

---

## 2. Formal Acceptance of Core Requirements (`REQ-006`–`REQ-010`)

Following walkthroughs of the API contracts and storefront flows, stakeholders moved five requirements to `status: accepted`:

| ID | Asked By | Feature | Business Rule(s) | Accepted Scope |
| :--- | :--- | :--- | :--- | :--- |
| `REQ-006` | Minh Nguyen | `2.3` Authoritative Catalog Snapshot on Checkout | `BR-002` | `demo-api` fetches each **SKU** from `demo-inventory` at checkout and freezes `Name` and `UnitPrice` on `OrderLine`. |
| `REQ-007` | Linh Tran | `3.1` End-to-End Order Placement & Checkout | `BR-004`, `BR-008` | Storefront saves `"shoplite.email"`, clears `"shoplite.cart"`, shows the 30-minute **Payment Window** notice, and reloads products and orders. |
| `REQ-008` | Ha Pham | `3.2` Customer Order History & Filtering | `BR-013` | `OrderRepository` filters case-insensitively by `email` (newest first); UI and emails display the 8-char **Short Order ID** (`short_id`). |
| `REQ-009` | Linh Tran | `3.3` Order Payment Within 30-Minute Window | `BR-008` | Shoppers pay `Pending` orders from the order list via `POST /api/orders/{id}/pay`; expired orders fail with `ORDER_EXPIRED`. |
| `REQ-010` | Ha Pham | `3.4` Order Cancellation, Stock Release & Refund Tracking | `BR-010`, `BR-011` | `Pending` cancels anytime (`RefundDue = 0`); `Paid` cancels within `24` hours of `PaidAt` (`RefundDue = Total`), releasing stock via `POST /api/stock/release`. |

---

## 3. Triage: Duplicate Merge (`REQ-019`) & Out-of-Scope Rejection (`REQ-020`)

### 3.1 Merging `REQ-019` into `REQ-002` (`status: merged`)
- **Background**: Linh Tran's 2026-10-20 email asked for a `"low stock"` warning on product cards whenever `"fewer than 6 units remain"` (`REQ-019`).
- **Resolution**: Trang Vo and Duc Le confirmed `"fewer than 6 units"` (`<= 5`) is functionally identical to **`REQ-002`** (`LOW_STOCK_THRESHOLD = 5`, `BR-003`, feature `1.2`, `"Only {stock} left"`).
- **Decision**: Mark `REQ-019` as `merged` into canonical `REQ-002` to keep `requirements.yaml` free of duplicate rules.

### 3.2 Rejecting `REQ-020` Multi-Currency USD/EUR (`status: rejected`)
- **Background**: Trang Vo raised the possibility of letting international shoppers switch storefront prices and checkout settlement between **VND**, **USD**, and **EUR** using live exchange rates (`REQ-020`, `feature: null`).
- **Discussion**:
  - Duc Le noted that all four apps—including `demo-inventory` catalog prices, `PricingService` discount caps (`100,000` / `300,000` **VND**), `FreeShippingThreshold` (`500,000` **VND**), `vi-VN` formatting, and `notify-worker` templates—are built around integer **VND** (`BR-001`).
  - Supporting live FX rates would require multi-currency pricing snapshots, FX lock windows during the 30-minute **Payment Window**, and multi-currency refund accounting.
- **Decision**: Formally mark **`REQ-020`** as `rejected` (`feature: null`) as out of scope for **ShopLite** (`BR-001`). Trang Vo agreed to revisit multi-currency only as a separate future initiative if international expansion is funded.

---

## 4. Debating `needs-clarification` Items (`REQ-014`, `REQ-015`, `REQ-016`)

The group reviewed three ambiguous requirements that remain in `status: needs-clarification` pending product policy rulings:

1. **`REQ-014` — 30-Minute Pay vs. Expire Race (`3.3`, `BR-008`, `BR-009`)**:
   - *Current behavior*: `demo-api` rejects `Pay` when `age > 30m` and rejects `Expire` when `age < 30m`, meaning at exact `30m` whichever request arrives first wins (and the runner-up gets HTTP `409`).
   - *Debate*: Minh Nguyen asked if `demo-worker` should wait an explicit grace buffer (e.g., 30 seconds past `PENDING_TTL_MINUTES`) so last-second customer clicks succeed, or if `orders-api` should switch to strict `< 30m` on `Pay`. No consensus yet; engineering will analyze timestamp handling at the 2026-11-18 sync.

2. **`REQ-015` — Cart Discount Preview vs. Shipping Threshold (`2.2`, `BR-007`)**:
   - *Current behavior*: `demo-web` labels cart shipping `"Shipping (before discount)"` using pre-discount `subtotal >= 500,000` **VND**, whereas `demo-api` `PricingService` checks `Subtotal - Discount >= 500,000` **VND**.
   - *Debate*: Ha Pham warned that customers applying `SAVE10` or `VIP20` near `500,000` **VND** may complain if `30,000` **VND** shipping reappears at checkout. Linh Tran wants to compare adding a quote endpoint in `demo-api` against improving cart warning copy after UX testing.

3. **`REQ-016` — Partial-Order Item Cancellation (`3.4`, `BR-006`, `BR-007`, `BR-011`)**:
   - *Current behavior*: `POST /api/orders/{id}/cancel` and `POST /api/stock/release` operate strictly on an entire `Order` keyed by `orderId`.
   - *Debate*: Ha Pham asked whether customers can cancel a single item from a `Paid` multi-item order for a partial refund. Duc Le highlighted major policy complications: what happens if removing an item drops `Subtotal` below `VIP20`'s `1,000,000` **VND** minimum (`BR-006`) or drops post-discount total below `500,000` **VND** (`BR-007`)? Parked in `needs-clarification` for post-demo PO ruling.

---

## 5. Future Requests Captured (`REQ-017`, `REQ-018`)

Two non-blocking stakeholder requests were logged as `new` and linked to `planned` features:
- **`REQ-017` -> `1.4` (Admin Catalog Management API)**: Trang Vo needs CRUD and restock endpoints in `demo-inventory` to add SKUs, adjust **VND** prices, restock sold-out items, and toggle `active` without editing seed code or restarting `inventory-service`.
- **`REQ-018` -> `4.3` (Transactional Email Provider Integration)**: Linh Tran requested replacing `outbox.jsonl` in `demo-worker` with an SMTP or transactional email API adapter before customer-facing production launch.

---

## 6. Key Scope Decisions Summary

| Decision ID | Scope Decision | Rationale | Linked IDs |
| :--- | :--- | :--- | :--- |
| `DEC-005` | Accept `REQ-006`–`REQ-010` for current sprint delivery | Core checkout snapshot, order history, 30m payment, and 24h cancellation rules are fully specified | `2.3`, `3.1`–`3.4` |
| `DEC-006` | Merge `REQ-019` into `REQ-002` | Both specify low-stock flagging at `<= 5` units (`LOW_STOCK_THRESHOLD`) | `REQ-002`, `REQ-019`, `1.2`, `BR-003` |
| `DEC-007` | Reject `REQ-020` (USD/EUR multi-currency) | **ShopLite** is strictly **VND**-only across pricing, caps, thresholds, and emails | `REQ-020`, `BR-001` |
| `DEC-008` | Hold `REQ-014`, `REQ-015`, `REQ-016` in `needs-clarification` | Require PO policy decisions on boundary race, live cart quote, and partial refunds | `REQ-014`–`REQ-016` |

---

## 7. Action Items

| Action Item | Owner | Target Date | Linked IDs |
| :--- | :--- | :--- | :--- |
| Record `REQ-006`–`REQ-010` as `accepted`, `REQ-019` as `merged`, and `REQ-020` as `rejected` | Linh Tran | Done (2026-11-02) | `REQ-006`–`REQ-010`, `REQ-019`, `REQ-020` |
| Review exact 30m timestamp precision and worker retry/409 behavior at engineering sync | Duc Le & Minh Nguyen | 2026-11-18 | `REQ-014`, `3.3`, `3.5` |
| Gather shopper/UX feedback on cart shipping copy (`REQ-015`) and partial cancellation (`REQ-016`) | Ha Pham | 2026-11-25 | `REQ-015`, `REQ-016` |
| Keep `1.4` (`REQ-017`) and `4.3` (`REQ-018`) in `planned` backlog for post-MVP sprint | Linh Tran | Ongoing | `1.4`, `4.3`, `REQ-017`, `REQ-018` |
