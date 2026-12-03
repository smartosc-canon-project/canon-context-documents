# Spec 03: Planned & In-Progress Features Technical Specification

## 1. Scope & Traceability

This specification defines the technical design, migration strategy, backward compatibility guarantees, and open product/engineering questions for all `in-progress` and `planned` features in `features.yaml`:

| Feature ID | Title | Status | Target Repo(s) | Linked Requirement(s) |
| :--- | :--- | :--- | :--- | :--- |
| `1.4` | Admin Catalog Management API | `planned` | `demo-inventory` | `REQ-017` (`new`) |
| `4.3` | Transactional Email Provider Integration | `planned` | `demo-worker` | `REQ-018` (`new`) |
| `5.2` | Persistent Relational Database Storage | `in-progress` | `demo-api`, `demo-inventory` | `REQ-013` (`accepted`) |

**Out-of-Scope / Superseded Requirements**:
- `REQ-020` (`rejected`, `feature: null`): Multi-currency (VND/USD/EUR) pricing and settlement is explicitly out of scope; ShopLite remains strictly VND-only (`BR-001`).
- `REQ-019` (`merged` into `REQ-002`, Feature `1.2`): Low-stock threshold (`<= 5` units) is already implemented (`BR-003`).

---

## 2. Feature `1.4` (`planned`): Admin Catalog Management API (`demo-inventory`, `REQ-017`)

### 2.1 Current Baseline
`demo-inventory` loads 6 hardcoded apparel/accessory SKUs from `seedProducts` into an in-memory `Map` at startup; `active` is immutable and no HTTP mutation routes exist (`demo-inventory/src/catalog.ts:12-19`, `demo-inventory/src/inventory.ts:32-101`).

### 2.2 Proposed HTTP Endpoints
All admin routes are mounted under `/api/admin/products`, reuse `ProductView` responses (with dynamically computed `lowStock`, `BR-003`) and the `{ code, skus }` error envelope (`demo-inventory/src/app.ts:4-9,64-71`), and require an administrative credential (see **OQ-4**).

| Method & Path | Purpose | Request Body | Success Response |
| :--- | :--- | :--- | :--- |
| `POST /api/admin/products` | Create a new SKU | `{ sku, name, price, stock, active? }` (`active` defaults to `true`) | `201 Created` (`ProductView`) |
| `PATCH /api/admin/products/:sku` | Update product metadata (`name`, `price` in VND, `active`) | `{ name?, price?, active? }` (at least one field required) | `200 OK` (`ProductView`) |
| `POST /api/admin/products/:sku/restock` | Atomically adjust `Available Stock` by signed integer `delta` (e.g., `+50` restock or `-2` shrinkage) | `{ delta: integer }` | `200 OK` (`ProductView`) |

### 2.3 Validation, Invariants & Error Codes
- **Currency & Bounds (`BR-001`)**: `price` must be a positive integer in VND (`price > 0`); `stock` on creation must be an integer `>= 0`; `restock` must not reduce `stock` below `0`.
- **Active Filtering & Checkout Snapshots (`BR-002`, Feature `2.3`, `REQ-006`)**: Setting `active: false` immediately hides the SKU from default `GET /api/products` and blocks new checkouts/reservations (`409 INACTIVE_PRODUCT`), while existing `Order` records in `demo-api` remain unaffected because `OrderLine` snapshots `Name` and `UnitPrice` at checkout (`demo-api/Services/OrderService.cs:49-65`).
- **Concurrency with Reservations**: `restock` uses relative `delta` adjustments (`stock = stock + delta`) rather than absolute stock overwrites so concurrent `POST /api/stock/reserve` and `POST /api/stock/release` operations are never clobbered.
- **Additional `StockErrorCode` Values**: `DUPLICATE_SKU` (`409` on `POST /api/admin/products`), `INVALID_STOCK_ADJUSTMENT` (`409` when `stock + delta < 0`), `UNAUTHORIZED` (`401` on missing/invalid admin auth).

### 2.4 Backward Compatibility
Existing public/service endpoints (`GET /api/products`, `GET /api/products/:sku`, `POST /api/stock/reserve`, `POST /api/stock/release`, `GET /health`) remain unchanged. `demo-web` and `demo-api` require no contract changes.

---

## 3. Feature `4.3` (`planned`): Transactional Email Provider Integration (`demo-worker`, `REQ-018`)

### 3.1 Current Baseline
`demo-worker` appends rendered `Paid`, `Cancelled`, and `Expired` notifications to a local UTF-8 JSONL file (`OUTBOX_PATH`, default `outbox.jsonl`) via duck-typed `outbox` injection in `send_notifications` (`demo-worker/notify_worker/outbox.py:5-14`, `demo-worker/notify_worker/jobs.py:35-45`, `demo-worker/README.md:20`).

### 3.2 Proposed Transport Architecture
Preserve the duck-typed protocol in `notify_worker/jobs.py` by introducing a `NotificationSender` interface (`send(record: dict) -> None`) with three selectable implementations:

1. **`jsonl` (Default for local dev/tests)**: Retains the existing `outbox.jsonl` file appender (`demo-worker/notify_worker/outbox.py:5-14`).
2. **`smtp` (Zero-dependency production option)**: Uses Python stdlib `smtplib` + `email.message.EmailMessage` with STARTTLS/SSL authentication, preserving `demo-worker`'s zero external dependency constraint.
3. **`http_api` (Transactional provider adapter)**: Uses stdlib `urllib.request` to POST rendered `{ to, from, subject, text }` payloads to a configured transactional email API (e.g., Postmark/SendGrid/SES HTTP endpoint), passing an idempotency header `Idempotency-Key: {orderId}:{status}` where supported.

### 3.3 Proposed Environment Configuration

| Env Variable | Default | Purpose |
| :--- | :--- | :--- |
| `EMAIL_TRANSPORT` | `jsonl` | Selects transport: `jsonl`, `smtp`, or `http_api`. |
| `EMAIL_FROM` | `no-reply@shoplite.local` | Sender address for `smtp` and `http_api` transports. |
| `SMTP_HOST`, `SMTP_PORT` | `""`, `587` | SMTP server host and port (`EMAIL_TRANSPORT=smtp`). |
| `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_STARTTLS` | `""`, `""`, `true` | SMTP credentials and TLS mode. |
| `EMAIL_API_URL`, `EMAIL_API_KEY` | `""`, `""` | Provider endpoint and bearer/API key (`EMAIL_TRANSPORT=http_api`). |
| `OUTBOX_PATH` | `outbox.jsonl` | Retained for `jsonl` mode and optional shadow audit logging. |

### 3.4 Delivery Semantics, Templates & Backward Compatibility
- **Send-Before-Ack Ordering**: `send_notifications` invokes `sender.send(...)` **before** calling `POST /api/orders/{id}/notified`. If provider delivery fails (network error, SMTP 4xx/5xx, HTTP 5xx), the worker retries with linear backoff (`HTTP_RETRIES`, Feature `5.1`) and leaves `NotifiedStatus` unchanged so the next `POLL_SECONDS` cycle retries delivery.
- **Template Preservation (`BR-012`, `BR-001`)**: Existing VND templates (`Paid` confirmation, `Cancelled` with `refundDue > 0` and `"5 working days"` SLA, `Expired` 30-minute notice; `Pending` skipped) remain unchanged (`demo-worker/notify_worker/templates.py:1-25`).
- **Backward Compatibility**: Defaulting `EMAIL_TRANSPORT=jsonl` keeps local development and `demo-worker/tests/test_jobs.py` working without external credentials.

---

## 4. Feature `5.2` (`in-progress`): Persistent Relational Database Storage (`demo-api`, `demo-inventory`, `REQ-013`)

### 4.1 Current Baseline
`demo-api` stores `Order` aggregates in an in-memory `ConcurrentDictionary<Guid, Order>` (`demo-api/Data/OrderRepository.cs:6-13`, `demo-api/README.md:12`), and `demo-inventory` stores `Product` and `Reservation` records in in-memory JS `Map`s (`demo-inventory/src/inventory.ts:33-38`), causing full state loss on restart (`BR-014`).

### 4.2 Database Ownership & Proposed Schemas
Each service owns its own relational database (or isolated schema) to preserve strict service boundaries—no cross-service SQL joins are permitted.

**`demo-inventory` Schema**:
```sql
CREATE TABLE products (
    sku         VARCHAR(64) PRIMARY KEY,
    name        TEXT        NOT NULL,
    price_vnd   BIGINT      NOT NULL CHECK (price_vnd > 0),
    stock       INTEGER     NOT NULL CHECK (stock >= 0),
    active      BOOLEAN     NOT NULL DEFAULT TRUE,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE reservations (
    order_id    UUID        PRIMARY KEY,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE reservation_items (
    order_id    UUID        NOT NULL REFERENCES reservations(order_id) ON DELETE CASCADE,
    sku         VARCHAR(64) NOT NULL REFERENCES products(sku),
    quantity    INTEGER     NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (order_id, sku)
);
```

**`demo-api` Schema**:
```sql
CREATE TABLE orders (
    id              UUID        PRIMARY KEY,
    customer_email  TEXT        NOT NULL,
    discount_code   VARCHAR(32) NULL,
    subtotal        BIGINT      NOT NULL CHECK (subtotal >= 0),
    discount        BIGINT      NOT NULL CHECK (discount >= 0),
    shipping_fee    BIGINT      NOT NULL CHECK (shipping_fee >= 0),
    total           BIGINT      NOT NULL CHECK (total >= 0),
    refund_due      BIGINT      NOT NULL DEFAULT 0 CHECK (refund_due >= 0),
    status          VARCHAR(16) NOT NULL CHECK (status IN ('Pending', 'Paid', 'Cancelled', 'Expired')),
    notified_status VARCHAR(16) NULL     CHECK (notified_status IN ('Pending', 'Paid', 'Cancelled', 'Expired')),
    created_at      TIMESTAMPTZ NOT NULL,
    paid_at         TIMESTAMPTZ NULL,
    closed_at       TIMESTAMPTZ NULL,
    row_version     INTEGER     NOT NULL DEFAULT 1
);

CREATE INDEX idx_orders_email_created ON orders (LOWER(customer_email), created_at DESC);
CREATE INDEX idx_orders_status_created ON orders (status, created_at DESC);
CREATE INDEX idx_orders_pending_notif ON orders (created_at)
    WHERE status <> 'Pending' AND (notified_status IS NULL OR notified_status <> status);

CREATE TABLE order_lines (
    order_id    UUID        NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    sku         VARCHAR(64) NOT NULL,
    name        TEXT        NOT NULL,
    quantity    INTEGER     NOT NULL CHECK (quantity BETWEEN 1 AND 20),
    unit_price  BIGINT      NOT NULL CHECK (unit_price > 0),
    PRIMARY KEY (order_id, sku)
);
```

### 4.3 Transaction, Concurrency & Migration Strategy
- **Atomic Reservation (`demo-inventory`, Feature `1.3`)**: Wrap `reserve` in a single database transaction: (1) check `reservations` for `order_id` and return existing rows if present (preserving idempotency-before-validation), (2) lock target `products` rows with `SELECT ... FOR UPDATE` ordered by `sku ASC` to prevent deadlocks, (3) validate `active` and `stock >= aggregated_qty`, (4) decrement `products.stock` and insert `reservations` + `reservation_items`.
- **Atomic Release (`demo-inventory`)**: In one transaction, lock/delete `reservations` by `order_id` (returning `released: false` if absent) and increment `products.stock` for each `reservation_items` row.
- **State Transition Safety (`demo-api`)**: Use optimistic concurrency (`WHERE id = @id AND status = @expectedStatus AND row_version = @version`) so concurrent `/pay`, `/cancel`, and `/expire` calls cannot double-transition an order.
- **Migration & Seeding**:
  - Introduce repository interfaces (`IOrderRepository` in `demo-api`, `InventoryStore` in `demo-inventory`) so in-memory implementations remain available for unit tests.
  - Run versioned SQL migrations on startup/deploy; seed the 6 initial apparel/accessory SKUs idempotently (`INSERT ... ON CONFLICT (sku) DO NOTHING`) only when seeding an empty catalog.
  - Extend `GET /health` (Feature `5.1`) to verify database connectivity (`SELECT 1`) before reporting `200 { "status": "ok" }`.
- **Backward Compatibility**: Zero HTTP wire changes for `demo-web` or `demo-worker`. All timestamps remain UTC (`TIMESTAMPTZ`) serialized in ISO-8601 format.

---

## 5. Open Questions & Design Trade-offs

| ID | Linked Req / Feature | Open Question | Options & Trade-offs |
| :--- | :--- | :--- | :--- |
| **OQ-1** | `REQ-014` (`needs-clarification`, Features `3.3`, `3.5`) | At exact elapsed age `30m`, both `Pay` (`> 30m`) and `ExpireAsync` (`< 30m`) are currently permitted (`demo-api/Services/OrderService.cs:88-91,131-134`). Which action should win, and should we add a grace period? | **Option A**: Make boundaries strictly disjoint (`Pay` `< 30m`, `Expire` `>= 30m`). **Option B**: Keep `Pay` `<= 30m` and add a 60s worker grace buffer (`PENDING_TTL_MINUTES=31`) so shoppers clicking Pay at 29:59 are never beaten by polling. Needs PO sign-off. |
| **OQ-2** | `REQ-015` (`needs-clarification`, Feature `2.2`) | Shoppers entering `SAVE10`/`VIP20` in `demo-web` are surprised when free shipping (`500,000` VND post-discount, `BR-007`) disappears at checkout. Should the cart preview post-discount shipping live? | **Option A**: Add a stateless `POST /api/orders/quote` endpoint on `demo-api` (single source of truth, extra network hop). **Option B**: Mirror `SAVE10`/`VIP20` math in `demo-web` (zero latency, risk of rule drift). **Option C**: Keep `"Shipping (before discount)"` copy with an explicit tooltip. |
| **OQ-3** | `REQ-016` (`needs-clarification`, Feature `3.4`) | Should customers be able to cancel a single item from a multi-item `Paid` order for a partial refund? | `Reservation` (`orderId`) and `Order.Status` are currently whole-order only. Partial cancellation requires deciding whether dropping below `1,000,000` VND claws back `VIP20` (`BR-006`) or dropping below `500,000` VND deducts `30,000` VND shipping (`BR-007`), plus adding line-level release to `demo-inventory`. |
| **OQ-4** | `REQ-017` (Feature `1.4`) | What authentication mechanism should protect `/api/admin/products`? | **Option A**: Static `X-Admin-Api-Key` header (fast for internal ops). **Option B**: OIDC/JWT bearer token with `catalog:write` scope (production-ready, requires IdP setup). |
| **OQ-5** | `REQ-018` (Feature `4.3`) | Which transactional email transport should be targeted first for production, and should `outbox.jsonl` remain enabled as a shadow audit log? | `smtp` keeps `demo-worker` 100% stdlib with zero vendor lock-in; `http_api` offers structured delivery webhooks and idempotency keys. Dual-writing to `outbox.jsonl` aids support audits (`REQ-012`) but requires log rotation. |
| **OQ-6** | `REQ-013` (Feature `5.2`) | Which relational DB engine should be standardized across environments, and how should partial checkout failures be reconciled? | PostgreSQL is recommended for prod (`SELECT ... FOR UPDATE`, partial indexes); SQLite/in-memory can back local dev/CI. If `demo-api` crashes after `POST /api/stock/reserve` succeeds but before `orders` commits, a reconciliation job or TTL sweep on orphaned `reservations` in `demo-inventory` is needed to avoid leaked stock. |
