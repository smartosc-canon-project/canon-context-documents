# ShopLite Engineering Architecture & Operations Sync

- **Date**: 2026-11-18
- **Meeting Type**: Architecture & Operations Sync
- **Facilitator**: Duc Le (Tech Lead)
- **Attendees**:
  - **Duc Le** — Tech Lead
  - **Minh Nguyen** — Operations Lead
  - **Linh Tran** — Product Owner
  - **Ha Pham** — Customer Support Lead

---

## 1. Agenda & Sync Objectives

1. Review cross-service HTTP/JSON, `localStorage`, and JSONL boundaries (`system-map.yaml`)
2. Lock down cross-language API, enum, and error envelope conventions (`conventions.md`)
3. Analyze timestamp precision and the 30-minute `Pay` vs. `/expire` boundary (`REQ-014`)
4. Confirm retry, idempotency, and `/health` readiness guarantees (`1.3`, `3.5`, `4.2`, `5.1`)
5. Align on database migration phases for `5.2` (`REQ-013`, `BR-014`)

Following the 2026-11-10 storefront UX walkthrough (which finalized `REQ-011` and `REQ-012` and confirmed `REQ-020`'s rejection), engineering and operations met to lock down inter-app integration boundaries, cross-language API conventions, timestamp boundary behavior (`REQ-014`), retry/idempotency guarantees (`5.1`), and persistent database migration planning (`5.2`, `REQ-013`).

---

## 2. Inter-App Boundaries & Integration Map

Duc Le reviewed all eight runtime boundaries documented in `system-map.yaml`:

| Source -> Target | Protocol & Config | Operations & Contracts | Operational Constraints |
| :--- | :--- | :--- | :--- |
| `demo-web` -> `demo-inventory` | HTTP/JSON (`VITE_INVENTORY_API`, `:4001`) | `GET /api/products` for active **Product** cards and `lowStock` flags | Wildcard CORS enabled |
| `demo-web` -> `demo-api` | HTTP/JSON (`VITE_ORDERS_API`, `:5080`) | `GET /api/orders?email=`, `POST /api/orders`, `POST /api/orders/{id}/pay`, `POST /api/orders/{id}/cancel` | Static SPA client |
| `demo-api` -> `demo-inventory` | HTTP/JSON (`http://localhost:4001`) | `GET /api/products/{sku}` (checkout snapshot), `POST /api/stock/reserve`, `POST /api/stock/release` | `5s` request timeout |
| `demo-worker` -> `demo-api` | HTTP/JSON polling (`ORDERS_API_URL`, `:5080`) | `GET /api/orders?status=Pending`, `POST /api/orders/{id}/expire`, `GET /api/orders/pending-notifications`, `POST /api/orders/{id}/notified` | `10s` timeout, `15s` poll (`POLL_SECONDS`), `3` retries (`HTTP_RETRIES`) |
| `demo-web` -> Browser Storage | Web Storage API (`localStorage`) | `"shoplite.cart"` (**Cart**) and `"shoplite.email"` | Client-only persistence |
| `demo-worker` -> Local File | UTF-8 JSONL (`OUTBOX_PATH`) | Appends `{ sentAt, orderId, status, to, subject, body }` to `outbox.jsonl` | Stand-in for `4.3` email provider |
| `demo-api` / `demo-inventory` | In-process memory | `ConcurrentDictionary` (`OrderRepository`) and JS `Map`s (`catalog` / `reservations`) | Volatile until `5.2` lands (`BR-014`) |

---

## 3. API, Payload & Error Envelope Conventions (`conventions.md`)

To prevent serialization mismatches across C#, TypeScript, and Python, the team confirmed the following strict rules:

- **JSON Field Casing**: All HTTP JSON payloads and `outbox.jsonl` records use **`camelCase`** (`customerEmail`, `unitPrice`, `shippingFee`, `refundDue`, `orderId`, `createdAt`, `paidAt`, `closedAt`, `sentAt`).
- **`OrderStatus` Enum Literals**: Always serialize **`OrderStatus`** as **`PascalCase`** strings: `"Pending"`, `"Paid"`, `"Cancelled"`, `"Expired"`.
- **Line Collection Naming (`lines` vs. `items`)**: `demo-api` and `demo-web` name order line arrays **`lines`** (`OrderLine`), whereas `InventoryClient` maps them to **`items`** (`ReservationItem`) when calling `demo-inventory` (`POST /api/stock/reserve`).
- **Error Envelopes**:
  - `demo-api` returns `{ code, message }` with HTTP `400`, `404`, or `409` and `UPPER_SNAKE_CASE` codes (`ORDER_NOT_FOUND`, `ORDER_EXPIRED`, `CANCELLATION_WINDOW_PASSED`, `RESERVATION_FAILED`, `DISCOUNT_NOT_APPLICABLE`).
  - `demo-inventory` returns `{ code, skus }` with HTTP `400`, `404`, `409`, or `500` (`INVALID_REQUEST`, `UNKNOWN_SKU`, `INACTIVE_PRODUCT`, `INSUFFICIENT_STOCK`, `INTERNAL_ERROR`).
- **Display Standards**: **VND** formatting uses `vi-VN` / `format_vnd`; user-facing order references use the 8-character **Short Order ID** (`short_id`).
- **Language-Specific Conventions**:
  - `demo-api` (C#): `PascalCase` classes, properties, and methods.
  - `demo-inventory` & `demo-web` (TypeScript): `camelCase` functions/variables, `PascalCase` types, `UPPER_SNAKE_CASE` constants, `.js` relative ESM import specifiers in `demo-inventory`.
  - `demo-worker` (Python): `snake_case` modules, functions, and dataclass fields; `UPPER_SNAKE_CASE` environment variables (`ORDERS_API_URL`, `POLL_SECONDS`, `PENDING_TTL_MINUTES`, `OUTBOX_PATH`, `HTTP_RETRIES`).

---

## 4. Timestamp Truncation & 30-Minute Boundary Behavior (`REQ-014`)

Minh Nguyen formally logged **`REQ-014`** (`needs-clarification`, feature `3.3`) to capture a timing subtlety between `demo-api` and `demo-worker`:

- In `demo-api`, `Pay` rejects orders when `age > 30m` (`BR-008`), while `ExpireAsync` rejects expiration when `age < 30m` (`BR-009`).
- In `demo-worker`, `jobs.py` parses `createdAt` ISO-8601 timestamps from `GET /api/orders?status=Pending` and evaluates `Now - CreatedAt >= 30 minutes` (`PENDING_TTL_MINUTES`).
- **Truncation & Clock Skew Risk**: If timestamps are truncated to whole seconds or if `Pay` and `/expire` hit `demo-api` right at the exact `30m` boundary, both operations are technically valid until the first one commits—at which point the second fails with HTTP `409`.
- **Engineering Recommendation**: Preserve full UTC ISO-8601 precision in `demo-api` responses (no second-level truncation before comparison) and have `Linh Tran` decide whether `notify-worker` should wait a short grace buffer (e.g., 30–60s) or enforce strict inequality.

---

## 5. Retry & Idempotency Strategy (`1.3`, `3.5`, `4.2`, `5.1`)

| Mechanism | Component(s) | Guarantee & Failure Handling |
| :--- | :--- | :--- |
| Stock reservation idempotency (`1.3`) | `demo-inventory`, `demo-api` | `POST /api/stock/reserve` keys holds by `orderId`; retry returns existing `Reservation` (`200`) without double-deducting **Available Stock**. |
| Worker HTTP retries (`5.1`) | `demo-worker` | Retries `5xx` and network errors up to `HTTP_RETRIES` (`3`) with linear backoff; survives cycle exceptions in continuous mode and supports `--once`. |
| Expiration race tolerance (`3.5`) | `demo-worker`, `demo-api` | `notify-worker` gracefully skips HTTP `409` responses when expiring orders already paid or cancelled concurrently. |
| Notification deduplication (`4.2`) | `demo-api`, `demo-worker` | `Order.NotifiedStatus` ensures each non-`Pending` status is written to `outbox.jsonl` at most once. |
| Readiness checks (`5.1`) | `demo-api`, `demo-inventory` | Both services expose `/health` for container/process orchestration probes. |

---

## 6. Database Migration Planning (`5.2`, `REQ-013`, `BR-014`)

Duc Le formally raised **`REQ-013`** (`status: accepted`, feature **`5.2`**) to replace volatile in-memory persistence (`BR-014`). Currently, restarting `demo-api` (`ConcurrentDictionary`) or `demo-inventory` (in-memory `Map`s) wipes all orders and reservations and resets stock to seed values.

- **Phase 1 (`demo-api`)**: Introduce relational tables for `Orders` and `OrderLines`, preserving `Guid` primary keys, `OrderLine` checkout snapshots, `NotifiedStatus`, and transactional status transitions.
- **Phase 2 (`demo-inventory`)**: Persist `Products` and `Reservations` (`orderId`-keyed) inside database transactions so all-or-nothing reservation and release remain atomic across concurrent checkouts.
- **Verification Target**: Zero data or stock-hold loss across service restarts or rolling deployments.

### Migration Risks & Rollout Notes
- **Cross-Service Consistency**: Because `demo-api` and `demo-inventory` remain separate services over HTTP/JSON, `OrderService` must continue treating `POST /api/stock/reserve` as idempotent by `orderId` and releasing stock cleanly on `Cancel` and `Expire`.
- **Seed Initialization**: Database migrations must seed initial catalog items idempotently on first boot without overwriting live stock counts after restarts.
- **No Change to Wire Contracts**: Moving from in-memory stores to relational persistence (`5.2`) must preserve all `camelCase` JSON fields, `PascalCase` `OrderStatus` values, and `{ code, message }` / `{ code, skus }` error envelopes.

---

## 7. Decisions & Action Items

| Item | Owner | Target / Status | Linked IDs |
| :--- | :--- | :--- | :--- |
| Standardize `camelCase` wire payloads, `PascalCase` `OrderStatus`, and `lines`->`items` mapping | Duc Le | Locked | `1.3`, `3.1`, `conventions.md` |
| Preserve full UTC ISO-8601 timestamp precision; escalate `REQ-014` grace period ruling | Minh Nguyen | 2026-11-28 | `REQ-014`, `BR-008`, `BR-009` |
| Implement relational database persistence layer for `demo-api` and `demo-inventory` | Duc Le | 2026-12-05 | `REQ-013`, `5.2`, `BR-014` |
| Add contract tests verifying error envelopes (`{ code, message }`, `{ code, skus }`) and worker retries | Duc Le | 2026-11-25 | `1.3`, `3.1`, `5.1` |
