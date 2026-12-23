# Canon Hub Documentation & Engineering Conventions

## 1. Documentation Language & Tone

- **Language**: Write all Canon Hub context files (`domain.md`, `conventions.md`, YAML registries, and requirement notes) in **English**.
- **Tone**: Concise, factual, present-tense, and evidence-backed. Distinguish clearly between implemented behavior (with code citations) and planned/in-progress work.
- **Customer Voice in Requirements**: Record `requirements.yaml` statements in natural stakeholder/customer language rather than internal implementation jargon, while linking them to technical features and notes.

## 2. Repository & Service Naming Conventions

Each ShopLite component has a canonical **repository folder name** (used in `repos` arrays, `state.yaml`, and citation prefixes) and a **logical app/package name** used in logs, READMEs, and environment configuration:

| Repo Name (Canonical ID) | Logical Service / Package Name | Primary Tech Stack | Default Port / Mode |
| :--- | :--- | :--- | :--- |
| `demo-inventory` | `inventory-service` | TypeScript / Node.js ESM / Express | `:4002` |
| `demo-api` | `orders-api` (`OrdersApi`) | C# / ASP.NET Core 8 | `:5080` |
| `demo-web` | `storefront-web` | TypeScript / Vite / Vanilla DOM | Static SPA |
| `demo-worker` | `notify-worker` (`notify_worker`) | Python 3.11+ (stdlib only) | Polling CLI (`15s`) |

## 3. Code, Payload & API Naming Conventions

- **JSON Wire Payloads**: Use `camelCase` field names across all HTTP APIs and JSONL outbox records (`customerEmail`, `unitPrice`, `shippingFee`, `refundDue`, `orderId`, `createdAt`, `sentAt`) (`demo-api/Models/Order.cs:20-43`, `demo-web/src/api.ts:15-42`, `demo-worker/notify_worker/outbox.py:11-14`).
- **Order Status Enum Literals**: Always serialize `OrderStatus` as `PascalCase` strings: `"Pending"`, `"Paid"`, `"Cancelled"`, `"Expired"` (`demo-api/Models/Order.cs:3-9`, `demo-web/src/api.ts:13`, `demo-worker/notify_worker/templates.py:11-20`).
- **Line Collection Terminology**: `orders-api` and `storefront-web` name order line arrays `lines`; `InventoryClient` maps them to `items` when calling `inventory-service` (`demo-api/Services/InventoryClient.cs:35`, `demo-inventory/src/inventory.ts:10-15`).
- **Language-Idiomatic Identifiers**:
  - C# (`demo-api`): `PascalCase` classes, properties, and methods.
  - TypeScript (`demo-inventory`, `demo-web`): `camelCase` functions/variables, `PascalCase` interfaces/classes, `UPPER_SNAKE_CASE` constants; `demo-inventory` (Node.js ESM) uses `.js` relative import specifiers (`demo-inventory/src/app.ts:1-3`), whereas `demo-web` (Vite bundler) uses extensionless relative imports (`demo-web/src/main.ts:1-4`).
  - Python (`demo-worker`): `snake_case` modules, functions, and dataclass fields; `UPPER_SNAKE_CASE` env vars (`ORDERS_API_URL`, `POLL_SECONDS`, `PENDING_TTL_MINUTES`, `OUTBOX_PATH`, `HTTP_RETRIES`).
- **Browser Storage Namespace**: Prefix `localStorage` keys with `shoplite.` (`"shoplite.cart"`, `"shoplite.email"`) (`demo-web/src/cart.ts:14`, `demo-web/src/main.ts:15`).
- **Error Envelopes**:
  - `demo-api` returns `{ code, message }` with `400`, `404`, or `409` status codes and `UPPER_SNAKE_CASE` machine codes for `BusinessRuleException` (e.g., `ORDER_NOT_FOUND`, `ORDER_EXPIRED`, `CANCELLATION_WINDOW_PASSED`, upstream `demo-inventory` `409` passthrough codes like `INSUFFICIENT_STOCK`/`INACTIVE_PRODUCT`, or fallback `RESERVATION_FAILED`) (`demo-api/Services/BusinessRuleException.cs:15-16`, `demo-api/Services/OrderService.cs:71-74`); ASP.NET Core model binding failures return `400 ProblemDetails` and non-GUID route IDs return `404`.
  - `demo-inventory` returns `{ code, skus }` with `400`, `404`, `409`, or `500` (`INVALID_REQUEST`, `UNKNOWN_SKU`, `INACTIVE_PRODUCT`, `INSUFFICIENT_STOCK`, `INTERNAL_ERROR`) (`demo-inventory/src/app.ts:4-9`, `demo-inventory/src/app.ts:64-71`).
- **Currency & Short ID Formatting**:
  - Format VND amounts with Vietnamese locale / dot thousands separators (`vi-VN` in `demo-web/src/format.ts:1-3`, `format_vnd` in `demo-worker/notify_worker/templates.py:1-2`).
  - Display user-facing order identifiers using the 8-character prefix (`short_id`) of the order `Guid` (`demo-web/src/main.ts:72`, `demo-worker/notify_worker/templates.py:7-9`).

## 4. Identifier Numbering Schemes

### Business Rule IDs (`BR-NNN`)
- Format: `BR-` followed by a zero-padded 3-digit sequence (`BR-001`, `BR-002`, ..., `BR-014`).
- Defined in `domain.md` under **Cross-Cutting Business Rules**.
- Never reuse retired rule numbers; mark deprecated rules explicitly if superseded.

### Requirement IDs (`REQ-NNN`)
- Format: `REQ-` followed by a zero-padded 3-digit sequence (`REQ-001`, `REQ-002`, ..., `REQ-020`).
- Stored in `requirements.yaml` with fields: `id`, `statement`, `asked_by`, `asked_on` (`YYYY-MM-DD`), `source`, `status`, `feature` (referencing `features.yaml` `id`, or `null` if unlinked/rejected), and `notes`.
- Allowed `status` values:
  - `new`: Newly captured request awaiting scoping/triage (typically linked to a `planned` feature or unlinked).
  - `needs-clarification`: Ambiguous policy, boundary case, or open product question blocking implementation or sign-off.
  - `accepted`: Confirmed requirement mapped to an implemented (`done`) or active (`in-progress`) feature.
  - `merged`: Duplicate or subsumed by another `REQ-NNN` (always reference the canonical `REQ-NNN` in `notes`).
  - `rejected`: Explicitly declined as out of scope (record rationale in `notes` and set `feature: null`).

### Feature IDs & Slugs
- **ID**: `<group-number>.<sequence>` as a quoted YAML string (e.g., `"1.1"`, `"3.4"`, `"5.2"`) so YAML parsers preserve `"1.10"` and do not coerce IDs to floats.
- **Slug**: Lowercase `kebab-case` unique identifier (e.g., `order-cancellation-and-refunds`).
- **Status**: One of `planned`, `in-progress`, `done`, or `deprecated`.

## 5. Citation Format

- **Standard form**: `<repo>/<relative-path>:<line>` or `<repo>/<relative-path>:<start>-<end>` using forward slashes (`/`), e.g.:
  - `demo-api/Services/PricingService.cs:16`
  - `demo-inventory/src/inventory.ts:58-88`
  - `demo-web/src/cart.ts:4-17`
  - `demo-worker/notify_worker/jobs.py:18-31`
- Always include the `<repo>/` prefix in cross-repo context files (`system-map.yaml`, `glossary.yaml`, `features.yaml`, `domain.md`, `conventions.md`) so every citation resolves unambiguously across the 4-app workspace.
- In per-repo fact sheets (`_facts/<repo>.md`), paths may be relative to that repository root.
- Record the exact Git `HEAD` commit SHA and UTC ISO-8601 `scanned_at` timestamp in `state.yaml` whenever context files are refreshed.
