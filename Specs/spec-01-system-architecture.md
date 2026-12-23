# Spec 01: ShopLite System Architecture

## 1. Purpose & Scope

This specification defines the cross-application architecture of **ShopLite**, a four-application VND e-commerce system (`BR-001`) comprising `demo-inventory` (`inventory-service`), `demo-api` (`orders-api`), `demo-web` (`storefront-web`), and `demo-worker` (`notify-worker`), together with their local storage, persistence, network, and operational boundaries. It documents the currently implemented system (Features `1.1`–`1.3`, `2.1`–`2.3`, `3.1`–`3.5`, `4.1`–`4.2`, `5.1`) and notes where persistence is actively evolving under Feature `5.2` (`REQ-013`).

## 2. Application Inventory & Topology

| Repo Name (Canonical ID) | Logical Service / Package | Tech Stack | Default Port / Runtime | Primary Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| `demo-inventory` | `inventory-service` | TypeScript 5.6 / Node.js ESM / Express 4 | `:4002` (`PORT`) | Product catalog in VND, dynamic `lowStock` signaling, atomic & idempotent `Stock Reservation` and release (`demo-inventory/src/server.ts:5-10`, `demo-inventory/src/inventory.ts:32-105`). |
| `demo-api` | `orders-api` (`OrdersApi`) | C# / ASP.NET Core 8 (`net8.0`) | `:5080` | `Order` validation, authoritative catalog snapshot, VND pricing (`SAVE10`, `VIP20`, shipping), `OrderStatus` lifecycle, `RefundDue`, and `NotifiedStatus` tracking (`demo-api/Controllers/OrdersController.cs:15-44`, `demo-api/Services/OrderService.cs:12-182`). |
| `demo-web` | `storefront-web` | TypeScript 5.6 / Vite 5 / Vanilla DOM | Static SPA | Customer storefront: product browsing, `localStorage` `Cart` with mirrored limits, checkout, order history lookup, Pay, and Cancel (`demo-web/index.html:8-33`, `demo-web/src/main.ts:29-162`). |
| `demo-worker` | `notify-worker` (`notify_worker`) | Python 3.11+ (stdlib only) | CLI poller (`15s` / `--once`) | Background unpaid order expiration (`30m` TTL) and customer status email rendering to `outbox.jsonl` (`demo-worker/notify_worker/__main__.py:14-35`, `demo-worker/notify_worker/jobs.py:18-52`). |

### Component Architecture Diagram

```mermaid
flowchart LR
    Customer["Customer Browser"] --> Web["demo-web (storefront-web)"]

    subgraph Browser["Browser Storage"]
        LS["browser-local-storage (shoplite.cart, shoplite.email)"]
    end

    subgraph Services["Backend HTTP Services"]
        Inv["demo-inventory (inventory-service :4002)"]
        API["demo-api (orders-api :5080)"]
    end

    subgraph VolatileStores["In-Memory Stores (BR-014)"]
        InvMem["in-memory-inventory-store (Map: Product, Reservation)"]
        OrderMem["in-memory-order-store (ConcurrentDictionary: Order)"]
    end

    subgraph Background["Background Worker & Outbox"]
        Worker["demo-worker (notify-worker CLI)"]
        Outbox["local-jsonl-outbox (outbox.jsonl)"]
    end

    Web <-->|"Web Storage API"| LS
    Web -->|"HTTP/JSON: GET /api/products"| Inv
    Web -->|"HTTP/JSON: orders, pay, cancel"| API
    API -->|"HTTP/JSON (5s): product snapshot, reserve, release"| Inv
    Worker -->|"HTTP/JSON polling (10s, up to 3 attempts): expire, notifications"| API
    Worker -->|"UTF-8 File Append"| Outbox
    Inv <--> InvMem
    API <--> OrderMem
```

## 3. Core Cross-App Runtime Flows

### 3.1 Checkout & Payment Flow (Features `1.3`, `2.2`, `2.3`, `3.1`, `3.3`)

On checkout, `demo-web` submits `customerEmail`, `lines`, and optional `discountCode` to `demo-api`. `demo-api` never trusts client prices (`REQ-006`): it queries `demo-inventory` per SKU to verify active status (`BR-002`) and snapshot `Name` and `UnitPrice`, computes authoritative discounts and shipping (`BR-005`–`BR-007`), and invokes atomic stock reservation (`REQ-003`) before persisting the `Pending` `Order`.

```mermaid
sequenceDiagram
    participant Web as demo-web (storefront-web)
    participant API as demo-api (orders-api)
    participant Inv as demo-inventory (inventory-service)

    Web->>Inv: GET /api/products
    Inv-->>Web: 200 ProductView[] (active only, with lowStock)
    Web->>API: POST /api/orders (customerEmail, lines, discountCode)
    Note over API: Validate email, 1-10 lines, 1-20 qty, unique SKUs (BR-004)
    loop For each distinct SKU
        API->>Inv: GET /api/products/{sku}
        Inv-->>API: 200 ProductView (or 404 UNKNOWN_SKU)
    end
    Note over API: Reject inactive SKUs (BR-002); compute VND totals (BR-005..007)
    API->>Inv: POST /api/stock/reserve (orderId, items)
    Inv-->>API: 200 Reservation (atomic & idempotent)
    API-->>Web: 201 Created Order (Status = Pending, Location header)
    Note over Web: Persist shoplite.email, clear shoplite.cart, reload products & orders

    opt Customer pays within 30-minute Payment Window (BR-008)
        Web->>API: POST /api/orders/{id}/pay
        API-->>Web: 200 Order (Status = Paid, PaidAt set)
    end
```

### 3.2 Cancellation & Refund Flow (Feature `3.4`, `REQ-010`)

Customers may cancel a `Pending` order at any time (`RefundDue = 0`, `BR-010`) or a `Paid` order within the 24-hour `Paid Cancellation Window` (`PaidCancellationWindow`) after `PaidAt` (`RefundDue = Total`, `BR-011`). In both cases, `demo-api` releases the order's `Stock Reservation` in `demo-inventory` and records `ClosedAt` (`demo-api/Services/OrderService.cs:98-121`).

```mermaid
sequenceDiagram
    participant Web as demo-web (storefront-web)
    participant API as demo-api (orders-api)
    participant Inv as demo-inventory (inventory-service)

    Web->>API: POST /api/orders/{id}/cancel
    alt Status == Pending
        Note over API: Eligible anytime; RefundDue = 0 (BR-010)
        API->>Inv: POST /api/stock/release (orderId)
        Inv-->>API: 200 (orderId, released)
        API-->>Web: 200 Order (Status = Cancelled, RefundDue = 0)
    else Status == Paid and age(PaidAt) <= 24h
        Note over API: Eligible; RefundDue = order.Total (BR-011)
        API->>Inv: POST /api/stock/release (orderId)
        Inv-->>API: 200 (orderId, released)
        API-->>Web: 200 Order (Status = Cancelled, RefundDue = Total)
    else Status == Paid and age(PaidAt) > 24h
        API-->>Web: 409 (code: CANCELLATION_WINDOW_PASSED)
    else Status == Cancelled or Expired
        API-->>Web: 409 (code: ORDER_NOT_CANCELLABLE)
    end
```

### 3.3 Automated Expiration & Notification Flow (Features `3.5`, `4.1`, `4.2`)

Each polling cycle (`POLL_SECONDS`, default `15`), `demo-worker` runs expiration **before** notification dispatch so orders expired in the current cycle are notified in the same pass (`demo-worker/notify_worker/jobs.py:48-52`, `BR-009`).

```mermaid
sequenceDiagram
    participant Worker as demo-worker (notify-worker)
    participant API as demo-api (orders-api)
    participant Inv as demo-inventory (inventory-service)
    participant Outbox as outbox.jsonl

    Worker->>API: GET /api/orders?status=Pending
    API-->>Worker: 200 Order[]
    loop For each order where now - createdAt >= PENDING_TTL_MINUTES (30m)
        Worker->>API: POST /api/orders/{id}/expire
        alt Order still Pending and due
            API->>Inv: POST /api/stock/release (orderId)
            Inv-->>API: 200 (orderId, released)
            API-->>Worker: 200 Order (Status = Expired, ClosedAt set)
        else Concurrent Pay or Cancel race
            API-->>Worker: 409 (ORDER_NOT_EXPIRABLE or ORDER_NOT_DUE)
            Note over Worker: Skip safely without failing cycle
        end
    end

    Worker->>API: GET /api/orders/pending-notifications
    API-->>Worker: 200 Order[] (non-Pending where NotifiedStatus != Status)
    loop For each unnotified order
        Note over Worker: Render Paid / Cancelled / Expired VND email (BR-012)
        Worker->>Outbox: Append UTF-8 JSONL record (sentAt, orderId, status, to, subject, body)
        Worker->>API: POST /api/orders/{id}/notified
        API-->>Worker: 200 Order (NotifiedStatus = Status)
    end
```

## 4. Data Ownership Boundaries & Persistence

| Component | Owned State | Persistence Mechanism | Authority & Consistency Rules |
| :--- | :--- | :--- | :--- |
| `demo-inventory` | `Product` (`sku`, `name`, `price`, `stock`, `active`), `Reservation` (`orderId`, `items`, `createdAt`) | `in-memory-inventory-store`: JS `Map<string, Product>` & `Map<string, Reservation>` (`demo-inventory/src/inventory.ts:33-38`) | Sole authority for catalog prices, active status, and `Available Stock`. All-or-nothing reservation and idempotent retries keyed by `orderId` (`demo-inventory/src/inventory.ts:53-88`). |
| `demo-api` | `Order`, snapshotted `OrderLine`, pricing breakdown, `Status`, `RefundDue`, `NotifiedStatus`, timestamps | `in-memory-order-store`: singleton `ConcurrentDictionary<Guid, Order>` (`demo-api/Data/OrderRepository.cs:6-13`) | Sole authority for order totals (`BR-005`–`BR-007`), lifecycle transitions (`BR-008`–`BR-011`), and notification deduplication (`demo-api/Services/OrderService.cs:144-155`). |
| `demo-web` | `Cart` (`Map<string, CartLine>`), last customer email | `browser-local-storage`: `"shoplite.cart"`, `"shoplite.email"` (`demo-web/src/cart.ts:14`, `demo-web/src/main.ts:15`) | Advisory UX state only. Mirrors `BR-004` line limits and pre-discount shipping estimate (`BR-007`); never authoritative for pricing or stock. |
| `demo-worker` | Emitted email audit log | `local-jsonl-outbox`: UTF-8 JSONL file at `OUTBOX_PATH` (`outbox.jsonl`) (`demo-worker/notify_worker/outbox.py:5-14`) | Stateless across cycles; appends to outbox before calling `/notified` (at-least-once delivery with `NotifiedStatus` deduplication, `BR-012`). |

> **Volatile Storage Limitation (`BR-014`)**: Both `demo-api` and `demo-inventory` hold state exclusively in process memory (`demo-api/README.md:12`, `demo-inventory/src/inventory.ts:33-38`). Restarting either service resets stock to the 6 seeded SKUs and discards all orders and reservations. Durable relational storage is in progress under Feature `5.2` (`REQ-013`, see `spec-03-planned-features-spec.md`).

## 5. Authentication, Authorization & CORS Posture

- **Authentication / Authorization**: No authentication or role-based access control is currently enforced on `demo-api` or `demo-inventory`. Customer order lookup relies on filtering by unauthenticated `email` query parameter (`demo-api/Controllers/OrdersController.cs:15-17`), and internal worker endpoints (`/expire`, `/pending-notifications`, `/notified`) are exposed on the same HTTP listener as storefront endpoints (`demo-api/Controllers/OrdersController.cs:35-44`).
- **CORS (`demo-inventory`)**: Inline Express middleware (zero external `cors` dependency) sets wildcard `Access-Control-Allow-Origin: *`, permits methods `GET,POST,OPTIONS` and header `Content-Type`, and handles preflight `OPTIONS` requests (`demo-inventory/src/app.ts:15-25`).
- **CORS (`demo-api`)**: ASP.NET Core CORS policy is configured with `AllowAnyOrigin` to permit direct browser calls from `storefront-web` (`demo-api/Program.cs:22-23`, `demo-api/README.md:22-26`).
- **XSS Mitigation (`demo-web`)**: Because `demo-web` renders UI via template-literal `innerHTML`, all untrusted text (product names, error messages, order fields) is escaped through `escapeHtml` before insertion (`demo-web/src/format.ts:7-9`, `demo-web/src/main.ts:34,50,68`).

## 6. Network Timeouts, Retries & Fault Tolerance

| Caller -> Callee | Client Implementation | Timeout | Retry Policy | Error Handling |
| :--- | :--- | :--- | :--- | :--- |
| `demo-api` -> `demo-inventory` | Typed `HttpClient` (`InventoryClient`, `demo-api/Program.cs:16-20`, `demo-api/Services/InventoryClient.cs:10-56`) | `5s` | None in `InventoryClient`; `demo-inventory` `POST /api/stock/reserve` is idempotent per `orderId` (`demo-inventory/src/inventory.ts:58-60`) | Passes through upstream `409` reservation `code` (e.g., `INSUFFICIENT_STOCK`) with `RESERVATION_FAILED` fallback (`409`); maps missing/inactive SKU on checkout snapshot to `UNKNOWN_SKU`/`INACTIVE_PRODUCT` (`400`). |
| `demo-web` -> `demo-inventory` / `demo-api` | Browser `fetch` wrapper `request<T>` (`demo-web/src/api.ts:55-65`) | Browser default | None | Maps non-2xx responses to `ApiError(message, code, status)` and renders `{message} ({code})` or connectivity hint in `#message` (`demo-web/src/main.ts:19-27`). |
| `demo-worker` -> `demo-api` | Python stdlib `urllib.request` in `OrdersClient` (`demo-worker/notify_worker/client.py:17-61`) | `10s` | `HTTP_RETRIES` (default `3` total attempts: 1 initial + 2 retries) with linear backoff (`backoff_seconds * attempt`) on 5xx, timeouts, and network errors; fail-fast on 4xx | `expire_pending_orders` treats `409` as a benign race and skips the order (`demo-worker/notify_worker/jobs.py:27-31`); main loop logs and survives cycle errors without exiting (`demo-worker/notify_worker/__main__.py:26-35`). |

## 7. Timestamp, Timezone & Boundary Handling

- **UTC Standard**: All timestamps across services are generated and exchanged in UTC ISO-8601 format:
  - `demo-api` injects `TimeProvider` for deterministic UTC timestamps (`CreatedAt`, `PaidAt`, `ClosedAt`) (`demo-api/Services/OrderService.cs:12-16`).
  - `demo-inventory` stores `Reservation.createdAt` as an ISO-8601 UTC string (`demo-inventory/src/inventory.ts:79-87`).
  - `demo-worker` records `sentAt` as a UTC ISO-8601 timestamp in `outbox.jsonl` (`demo-worker/notify_worker/outbox.py:11-14`).
- **.NET Fractional Second Truncation in Python**: ASP.NET Core (`System.Text.Json`) serializes `DateTimeOffset` with up to 7 fractional second digits (e.g., `2026-11-10T12:00:00.1234567Z`), which exceeds Python's 6-digit microsecond precision. `demo-worker`'s `parse_timestamp` normalizes trailing `'Z'` to UTC, truncates 7-digit fractional seconds to 6 digits before calling `datetime.fromisoformat`, and converts aware timestamps via `.astimezone(timezone.utc)` (or attaches UTC if naive) (`demo-worker/notify_worker/jobs.py:11-16`).
- **Exact 30-Minute Boundary Edge Case (`BR-008`, `BR-009`, `REQ-014`)**: `OrderService.Pay` rejects payment only when `Now - CreatedAt > 30m` (`demo-api/Services/OrderService.cs:88-91`), whereas `OrderService.ExpireAsync` rejects expiration only when `Now - CreatedAt < 30m` (`demo-api/Services/OrderService.cs:131-134`). Consequently, at exact elapsed age `30m`, both payment and expiration are permitted and the first request to mutate the order wins; formal resolution is tracked in `REQ-014` (see `spec-03-planned-features-spec.md`).

## 8. Operational Health Checks & Configuration (Feature `5.1`)

- **Readiness Probes**:
  - `demo-inventory`: `GET /health` returns `200 OK` with `{ "status": "ok" }` (`demo-inventory/src/app.ts:27-29`).
  - `demo-api`: `GET /health` returns `200 OK` with `{ "status": "ok" }` (`demo-api/Program.cs:43`).
  - `demo-worker`: No HTTP server; supports single-pass execution via `python -m notify_worker --once` for cron/smoke checks or continuous polling via `python -m notify_worker` (`demo-worker/notify_worker/__main__.py:14-35`).
- **Environment & Configuration Matrix**:

| App | Variable / Setting | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `demo-inventory` | `PORT` | `4002` | HTTP listen port (`demo-inventory/src/server.ts:5-10`). |
| `demo-api` | `appsettings.json` Inventory URL | `http://localhost:4002/` | Base URL for `InventoryClient` (`demo-api/appsettings.json:9-11`, `demo-api/Program.cs:16-20`). |
| `demo-web` | `VITE_INVENTORY_API` | `http://localhost:4002` | Base URL for catalog calls (`demo-web/src/api.ts:1`, `demo-web/.env.example:1`). |
| `demo-web` | `VITE_ORDERS_API` | `http://localhost:5080` | Base URL for order calls (`demo-web/src/api.ts:2`, `demo-web/.env.example:2`). |
| `demo-worker` | `ORDERS_API_URL` | `http://localhost:5080` | Target `orders-api` base URL (`demo-worker/notify_worker/config.py:7`). |
| `demo-worker` | `POLL_SECONDS` | `15` | Delay between continuous polling cycles (`demo-worker/notify_worker/config.py:8`). |
| `demo-worker` | `PENDING_TTL_MINUTES` | `30` | Client-side TTL check; setting lower than `orders-api`'s 30m window yields `ORDER_NOT_DUE` (`demo-worker/notify_worker/config.py:9-11`). |
| `demo-worker` | `OUTBOX_PATH` | `outbox.jsonl` | Destination JSONL path for rendered emails (`demo-worker/notify_worker/config.py:12`). |
| `demo-worker` | `HTTP_RETRIES` | `3` | Retry count for 5xx/network/timeout errors (`demo-worker/notify_worker/config.py:19-23`). |
