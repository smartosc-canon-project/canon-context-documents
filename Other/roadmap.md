# ShopLite Delivery Roadmap (Q4 2026 – Q2 2027)

## 1. Roadmap Overview

This roadmap tracks the quarterly delivery of **ShopLite** across its four repositories (`demo-inventory`, `demo-api`, `demo-web`, and `demo-worker`) from the Q4 2026 baseline through Q2 2027 hardening. Feature IDs (`1.1`–`5.2`), requirement IDs (`REQ-001`–`REQ-020`), and business rules (`BR-001`–`BR-014`) align with the Canon Hub registries in `features.yaml`, `requirements.yaml`, and `domain.md`.

### Current Delivery Snapshot (as of 2026-12-03)

| Status | Count | Feature IDs | Primary Focus |
| :--- | :--- | :--- | :--- |
| `done` | 14 | `1.1`, `1.2`, `1.3`, `2.1`, `2.2`, `2.3`, `3.1`, `3.2`, `3.3`, `3.4`, `3.5`, `4.1`, `4.2`, `5.1` | Core VND storefront, checkout, payment/cancellation lifecycle, automated expiration, JSONL outbox notifications, health probes |
| `in-progress` | 1 | `5.2` | Durable relational database persistence for `orders-api` and `inventory-service` (`BR-014`) |
| `planned` | 2 | `1.4`, `4.3` | Admin catalog management API in `demo-inventory`; transactional email provider in `demo-worker` |

## 2. Milestone Progression & Feature Dependencies

```mermaid
flowchart LR
    M1A["M1a: Catalog, Cart and Pricing (Q4 2026 - Done)"] --> M1B["M1b: Order Lifecycle and Outbox (Q4 2026 - Done)"]
    M1B --> M2["M2: Persistent Storage and Policy Sign-Off (Q4 2026-Q1 2027 - In Progress)"]
    M2 --> M3A["M3: Admin Catalog API 1.4 (Q1 2027 - Planned)"]
    M2 --> M3B["M3: Transactional Email 4.3 (Q1 2027 - Planned)"]
    M3A --> M4["M4: Post-MVP Policy Enhancements (Q2 2027 - Prospective)"]
    M3B --> M4

    F11["1.1 Catalog Browsing"] --> F12["1.2 Low-Stock Badges"]
    F11 --> F21["2.1 Persistent Cart"]
    F11 --> F23["2.3 Checkout Snapshot"]
    F13["1.3 Stock Reservation"] --> F31["3.1 Order Placement"]
    F21 --> F31
    F22["2.2 Pricing and Discounts"] --> F31
    F23 --> F31
    F31 --> F32["3.2 Order History"]
    F31 --> F33["3.3 30m Payment"]
    F31 --> F34["3.4 Cancel and Refund"]
    F31 --> F35["3.5 Auto Expiration"]
    F33 --> F41["4.1 Templates and Outbox"]
    F34 --> F41
    F35 --> F41
    F41 --> F42["4.2 NotifiedStatus Tracking"]
    F51["5.1 Health and Retries"] --> F35
    F52["5.2 Relational Persistence (In Progress)"] --> F14["1.4 Admin Catalog API (Planned)"]
    F42 --> F43["4.3 Email Provider (Planned)"]
```

## 3. Quarterly Milestones

### Q4 2026 — Milestone M1: Storefront, Checkout & Lifecycle Baseline (Done)

Delivered across October–November 2026 to establish the end-to-end VND e-commerce flow with volatile in-memory storage (`BR-014`) and local JSONL notification output (`demo-worker/notify_worker/outbox.py:5-14`).

#### M1a: Catalog, Cart & Pricing Foundation (Oct–Nov 2026)

| Feature | Title | Target Repos | Linked Requirements | Business Rules | Dependencies |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1.1` | Product Catalog Browsing (`done`) | `demo-inventory`, `demo-web` | `REQ-001` (`accepted`) | `BR-001`, `BR-002` | None; reads seeded catalog (`demo-inventory/src/catalog.ts:12-19`, `demo-web/src/main.ts:29-40`) |
| `1.2` | Low-Stock & Out-of-Stock Signaling (`done`) | `demo-inventory`, `demo-web` | `REQ-002` (`accepted`), `REQ-019` (`merged`) | `BR-003` | `1.1`; computes `lowStock` at `LOW_STOCK_THRESHOLD = 5` (`demo-inventory/src/inventory.ts:3-4`) |
| `1.3` | Atomic & Idempotent Stock Reservation (`done`) | `demo-inventory`, `demo-api` | `REQ-003` (`accepted`) | `BR-002` | `1.1`; `orderId`-keyed reserve/release (`demo-inventory/src/inventory.ts:53-100`, `demo-api/Services/InventoryClient.cs:30-55`) |
| `2.1` | Persistent Shopping Cart & Guardrails (`done`) | `demo-web` | `REQ-004` (`accepted`) | `BR-004` | `1.1`; `localStorage` key `"shoplite.cart"`, max 10 SKUs / 20 units (`demo-web/src/cart.ts:4-26`) |
| `2.2` | Pricing, Discount Codes & Free Shipping (`done`) | `demo-api`, `demo-web` | `REQ-005` (`accepted`), `REQ-015` (`needs-clarification`) | `BR-001`, `BR-005`, `BR-006`, `BR-007` | Authoritative `PricingService` (`demo-api/Services/PricingService.cs:5-49`); cart estimate (`demo-web/src/cart.ts:36-39`) |
| `2.3` | Authoritative Catalog Snapshot on Checkout (`done`) | `demo-api`, `demo-inventory` | `REQ-006` (`accepted`) | `BR-002` | `1.1`; freezes `Name` and `UnitPrice` on `OrderLine` (`demo-api/Services/OrderService.cs:49-65`) |

#### M1b: Order Lifecycle, Automated Expiration & Outbox Notifications (Nov 2026)

| Feature | Title | Target Repos | Linked Requirements | Business Rules | Dependencies |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `3.1` | End-to-End Order Placement & Checkout (`done`) | `demo-web`, `demo-api`, `demo-inventory` | `REQ-007` (`accepted`) | `BR-004`, `BR-008` | `1.3`, `2.1`, `2.2`, `2.3` (`demo-api/Services/OrderService.cs:39-75`, `demo-web/src/main.ts:133-154`) |
| `3.2` | Customer Order History & Filtering (`done`) | `demo-web`, `demo-api` | `REQ-008` (`accepted`) | `BR-013` | `3.1`; newest-first email/status query and 8-char `short_id` (`demo-api/Data/OrderRepository.cs:15-27`, `demo-web/src/main.ts:72`) |
| `3.3` | Order Payment Within 30-Minute Window (`done`) | `demo-web`, `demo-api` | `REQ-009` (`accepted`), `REQ-014` (`needs-clarification`) | `BR-008`, `BR-009` | `3.1`; transitions `Pending` to `Paid` within 30m (`demo-api/Services/OrderService.cs:81-96`) |
| `3.4` | Order Cancellation, Stock Release & Refund Tracking (`done`) | `demo-web`, `demo-api`, `demo-inventory` | `REQ-010` (`accepted`), `REQ-016` (`needs-clarification`) | `BR-010`, `BR-011` | `1.3`, `3.1`, `3.3`; `PaidCancellationWindow` 24h full refund (`demo-api/Services/OrderService.cs:98-121`) |
| `3.5` | Automated Unpaid Order Expiration (`done`) | `demo-worker`, `demo-api`, `demo-inventory` | `REQ-011` (`accepted`) | `BR-009` | `1.3`, `3.1`, `5.1`; 15s poll expires `Pending` >= 30m (`demo-worker/notify_worker/jobs.py:18-31`) |
| `4.1` | Customer Status Email Templates & JSONL Outbox (`done`) | `demo-worker`, `demo-api` | `REQ-012` (`accepted`) | `BR-001`, `BR-012`, `BR-013` | `3.3`, `3.4`, `3.5`; appends VND emails to `outbox.jsonl` (`demo-worker/notify_worker/templates.py:1-25`) |
| `4.2` | Notification Delivery Tracking & Idempotency (`done`) | `demo-worker`, `demo-api` | `REQ-012` (`accepted`) | `BR-012` | `4.1`; `Order.NotifiedStatus` prevents duplicates (`demo-api/Services/OrderService.cs:144-155`, `demo-worker/notify_worker/jobs.py:35-45`) |
| `5.1` | Health Probes & Fault-Tolerant Worker Retries (`done`) | `demo-api`, `demo-inventory`, `demo-worker` | Operational baseline | — | Exposes `/health` (`demo-api/Program.cs:43`, `demo-inventory/src/app.ts:27-29`); `--once` and 3-attempt linear backoff (`demo-worker/notify_worker/client.py:20-61`) |

### Q4 2026 – Q1 2027 — Milestone M2: Durable Persistence & Policy Resolution (In Progress)

Active work initiated after the 2026-11-18 operations sync to eliminate restart data loss (`BR-014`) and resolve open stakeholder questions (`REQ-014`, `REQ-015`, `REQ-016`) before expanding operational surfaces.

| Work Item | Title | Target Repos | Linked Requirements | Business Rules | Dependencies & Exit Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `5.2` | Persistent Relational Database Storage (`in-progress`) | `demo-api`, `demo-inventory` | `REQ-013` (`accepted`) | `BR-014` | Replace `OrderRepository` `ConcurrentDictionary` (`demo-api/Data/OrderRepository.cs:6-13`) and `inventory-service` `Map` stores (`demo-inventory/src/inventory.ts:33-38`) with relational schemas, transactional stock reservations, and idempotent `orderId` unique keys. |
| Policy Sign-Off | Resolve `needs-clarification` Items | `demo-api`, `demo-web`, `demo-worker` | `REQ-014`, `REQ-015`, `REQ-016` | `BR-006`, `BR-007`, `BR-008`, `BR-009`, `BR-011` | Product Owner and Operations decisions documented in `requirements.yaml` and `domain.md` prior to Q2 2027 scope lock. |

**M2 Exit Criteria**:
- Restarting `demo-api` and `demo-inventory` preserves all `Order` records, `OrderLine` snapshots, `NotifiedStatus`, `Product` stock levels, and active `Reservation` holds (`REQ-013`).
- `POST /api/stock/reserve` remains atomic and idempotent by `orderId` under concurrent database transactions (`demo-inventory/src/inventory.ts:53-88`).
- Formal sign-off recorded for `REQ-014`, `REQ-015`, and `REQ-016`.

### Q1 2027 — Milestone M3: Merchandising Self-Service & Live Email Delivery (Planned)

Scheduled for Q1 2027 (Feb–Mar 2027) once `5.2` provides durable storage so catalog mutations and real customer email deliveries are safe for production operations.

| Feature | Title | Target Repos | Linked Requirements | Business Rules | Dependencies & Scope |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `1.4` | Admin Catalog Management API (`planned`) | `demo-inventory` | `REQ-017` (`new`) | `BR-001`, `BR-002` | **Hard dependency on `5.2`** (otherwise admin price/stock/active edits vanish on restart per `BR-014`). Adds CRUD and restock endpoints in `demo-inventory` (`demo-inventory/src/catalog.ts:12-19`, `demo-inventory/src/inventory.ts:32-101`). |
| `4.3` | Transactional Email Provider Integration (`planned`) | `demo-worker` | `REQ-018` (`new`) | `BR-001`, `BR-012`, `BR-013` | **Depends on `4.1` and `4.2`**. Replaces the `outbox.jsonl` writer (`demo-worker/notify_worker/outbox.py:5-14`, `demo-worker/README.md:20`) with an SMTP or transactional email API adapter while preserving `Order.NotifiedStatus` idempotency. |

**M3 Exit Criteria & Cross-Repo Sequencing**:
- `1.4` verifies that price changes and discontinued flags (`active: false`) in `demo-inventory` neither alter historical `OrderLine` snapshots (`2.3`, `REQ-006`) nor allow new reservations on inactive SKUs (`BR-002`).
- `4.3` preserves existing `--once`, `POLL_SECONDS`, and 3-retry linear backoff semantics (`5.1`) while delivering `Paid`, `Cancelled` (with 5-working-day refund SLA when `refundDue > 0`), and `Expired` notices (`BR-012`).

### Q2 2027 — Milestone M4: Post-MVP Policy Enhancements & Hardening (Prospective)

Q2 2027 (Apr–Jun 2027) is reserved for implementing whichever policy changes emerge from resolving `REQ-014`, `REQ-015`, and `REQ-016`, plus operational hardening around durable multi-instance deployment.

| Candidate Scope | Target Repos | Triggering Requirement | Notes |
| :--- | :--- | :--- | :--- |
| Payment/Expiration Boundary Alignment | `demo-api`, `demo-worker` | `REQ-014` | Implement strict inequality or configurable worker grace buffer beyond `PENDING_TTL_MINUTES = 30` (`demo-worker/notify_worker/config.py:9-11`). |
| Live Cart Discount & Shipping Quote | `demo-api`, `demo-web` | `REQ-015` | Either expose a read-only pricing quote endpoint from `PricingService` (`demo-api/Services/PricingService.cs:5-49`) or enhance storefront warning copy. |
| Partial Line-Level Cancellation | `demo-api`, `demo-inventory`, `demo-web` | `REQ-016` | Contingent on PO sign-off; requires splitting `orderId`-keyed `Reservation` (`demo-inventory/src/inventory.ts:6-15`) and recalculating `VIP20` / shipping thresholds (`BR-006`, `BR-007`). |

## 4. Requirement Traceability Summary (`REQ-001`–`REQ-020`)

| Requirement | Status | Feature | Stakeholder & Date | Target Milestone |
| :--- | :--- | :--- | :--- | :--- |
| `REQ-001` | `accepted` | `1.1` | Trang Vo (2026-10-15) | M1a (`done`) |
| `REQ-002` | `accepted` | `1.2` | Trang Vo (2026-10-15) | M1a (`done`) |
| `REQ-003` | `accepted` | `1.3` | Minh Nguyen (2026-10-15) | M1a (`done`) |
| `REQ-004` | `accepted` | `2.1` | Linh Tran (2026-10-20) | M1a (`done`) |
| `REQ-005` | `accepted` | `2.2` | Linh Tran (2026-10-20) | M1a (`done`) |
| `REQ-006` | `accepted` | `2.3` | Minh Nguyen (2026-11-02) | M1a (`done`) |
| `REQ-007` | `accepted` | `3.1` | Linh Tran (2026-11-02) | M1b (`done`) |
| `REQ-008` | `accepted` | `3.2` | Ha Pham (2026-11-02) | M1b (`done`) |
| `REQ-009` | `accepted` | `3.3` | Linh Tran (2026-11-02) | M1b (`done`) |
| `REQ-010` | `accepted` | `3.4` | Ha Pham (2026-11-02) | M1b (`done`) |
| `REQ-011` | `accepted` | `3.5` | Minh Nguyen (2026-11-10) | M1b (`done`) |
| `REQ-012` | `accepted` | `4.1`, `4.2` | Ha Pham (2026-11-10) | M1b (`done`) |
| `REQ-013` | `accepted` | `5.2` | Duc Le (2026-11-18) | M2 (`in-progress`) |
| `REQ-014` | `needs-clarification` | `3.3` | Minh Nguyen (2026-11-18) | M2 sign-off / M4 |
| `REQ-015` | `needs-clarification` | `2.2` | Ha Pham (2026-11-25) | M2 sign-off / M4 |
| `REQ-016` | `needs-clarification` | `3.4` | Ha Pham (2026-11-25) | M2 sign-off / M4 |
| `REQ-017` | `new` | `1.4` | Trang Vo (2026-11-25) | M3 (`planned`) |
| `REQ-018` | `new` | `4.3` | Linh Tran (2026-11-25) | M3 (`planned`) |
| `REQ-019` | `merged` | `1.2` | Linh Tran (2026-10-20) | Merged into `REQ-002` (M1a) |
| `REQ-020` | `rejected` | `null` | Trang Vo (2026-11-10) | Out of scope (`BR-001` VND-only) |

## 5. Risks, Dependencies & Open Questions

### Active Open Questions (`needs-clarification`)

| Req ID | Feature | Raised By & Date | Question Summary | Impact & Recommended Resolution Path |
| :--- | :--- | :--- | :--- | :--- |
| `REQ-014` | `3.3` (touches `3.5`) | Minh Nguyen (2026-11-18) | At exact 30m (`CreatedAt + 30m`), both `Pay` (`> 30m` rejected) and `ExpireAsync` (`< 30m` rejected) are permitted (`demo-api/Services/OrderService.cs:88-91`, `demo-api/Services/OrderService.cs:131-134`); which wins, and should `demo-worker` wait a grace period? | **Risk**: Customer clicks Pay at 30m00s while `notify-worker` polls and wins the `409` race. **Action**: PO/Ops sign-off in M2 on strict `>= 30m` expiration vs a short worker grace buffer. |
| `REQ-015` | `2.2` | Ha Pham (2026-11-25) | Customers entering `SAVE10` or `VIP20` see cart shipping labeled `"Shipping (before discount)"` (`demo-web/src/main.ts:58`) and lose free shipping when `Subtotal - Discount < 500,000` VND (`BR-007`). Should cart compute discounts live? | **Risk**: Support inquiries over unexpected `30,000` VND shipping charges at checkout. **Action**: Decide in M2 between adding a quote endpoint backed by `PricingService` or keeping client-side warning copy. |
| `REQ-016` | `3.4` | Ha Pham (2026-11-25) | Can customers cancel a single line from a `Paid` multi-item order for a partial refund instead of whole-order cancellation? | **Risk**: High complexity because `Reservation` (`demo-inventory/src/inventory.ts:6-15`) and `RefundDue` (`demo-api/Services/OrderService.cs:110`) are whole-order, and partial removal can invalidate `VIP20` (`>= 1,000,000` VND) or free shipping (`>= 500,000` VND). **Action**: Confirm policy rules before scoping into Q2 2027. |

### Technical & Delivery Risks

1. **Volatile State During M1–M2 Transition (`BR-014`)**: Until `5.2` completes, restarting `demo-api` or `demo-inventory` wipes active `Order` and `Reservation` records and resets stock to seeded values (`demo-api/README.md:12`, `demo-inventory/src/inventory.ts:33-38`). **Mitigation**: Block `1.4` release until `5.2` passes restart-durability verification; run `5.2` schema migrations before enabling admin mutations.
2. **Cross-Service Atomicity Under Persistent Storage (`1.3` + `5.2`)**: Moving `orders-api` and `inventory-service` to independent databases preserves service autonomy but requires keeping `POST /api/stock/reserve` idempotent by `orderId` (`demo-inventory/src/inventory.ts:58-60`) and preserving `POST /api/stock/release` compensation when order persistence fails.
3. **Notification Delivery Cutover (`4.3`)**: Switching `demo-worker` from `outbox.jsonl` (`OUTBOX_PATH`) to an external SMTP/API provider (`REQ-018`) introduces network latency and partial-failure modes between email send and `POST /api/orders/{id}/notified` (`demo-api/Controllers/OrdersController.cs:40-44`). **Mitigation**: Retain `Order.NotifiedStatus` acknowledgement ordering (send first, then mark notified) and keep retry handling (`demo-worker/notify_worker/client.py:20-61`).
4. **Unauthenticated Admin Surface (`1.4`)**: Adding catalog write endpoints (`REQ-017`) to `demo-inventory`—which currently enables wildcard CORS for storefront reads (`demo-inventory/src/app.ts:15-34`)—requires restricting admin routes or adding operator authentication prior to Q1 2027 deployment.
