# ShopLite Project Kickoff Meeting

- **Date**: 2026-10-15
- **Meeting Type**: Project Kickoff & Initial Scope Definition
- **Facilitator**: Linh Tran (Product Owner)
- **Attendees**:
  - **Linh Tran** — Product Owner
  - **Minh Nguyen** — Operations Lead
  - **Ha Pham** — Customer Support Lead
  - **Duc Le** — Tech Lead
  - **Trang Vo** — Merchandising Manager

---

## 1. Agenda

1. ShopLite business goals and target customer experience
2. Initial four-application system scope and technology alignment
3. Baseline functional requirements (`REQ-001`–`REQ-007`) and core business rules (`BR-001`–`BR-008`)
4. Key architectural & product decisions
5. Immediate next steps and action items

---

## 2. ShopLite Business Goals

Linh Tran opened the kickoff by framing the vision for **ShopLite**: an apparel and accessories e-commerce platform operating exclusively in **VND** (`BR-001`). The initial release focuses on a clean, dependable purchase flow—from storefront product discovery and local cart assembly to atomic **Stock Reservation**, timed payment, self-service cancellation, and customer status emails.

Trang Vo highlighted three merchandising priorities for launch:
- Customers must only see active products (`active: true`) with clear **VND** pricing; discontinued items (**Inactive Product**) must remain hidden (`BR-002`).
- Low inventory should create healthy urgency via a visible **Low Stock** indicator (`<= 5` units), while sold-out items must block **Cart** additions cleanly (`BR-003`).
- Catalog updates should never silently alter historical orders after checkout.

Minh Nguyen emphasized operational reliability: checkout must reserve all order items atomically so operations never has to untangle half-reserved orders when one **SKU** sells out mid-checkout.

---

## 3. Initial Scope Across the Four Applications

Duc Le walked the team through the four **ShopLite** repositories (`system-map.yaml`, `conventions.md`) and how responsibilities divide across services:

| Repo ID | Logical Service Name | Tech Stack & Runtime | Primary Scope for Release 1 |
| :--- | :--- | :--- | :--- |
| `demo-inventory` | `inventory-service` | TypeScript / Node.js ESM / Express (`:4001`) | Seeded **Product** catalog in **VND**, **Low Stock** calculation (`lowStock`), atomic & idempotent **Stock Reservation** and release |
| `demo-api` | `orders-api` | C# / ASP.NET Core 8 (`:5080`) | **Order** aggregate, **Order Line Limits**, **Discount Code** & **Shipping Fee** pricing, order lifecycle states (`Pending`, `Paid`, `Cancelled`, `Expired`), **Notification Tracking** |
| `demo-web` | `storefront-web` | TypeScript / Vite / Vanilla DOM (Static SPA) | Product grid, `localStorage`-backed **Cart**, checkout submission, email-based order lookup, Pay & Cancel actions |
| `demo-worker` | `notify-worker` | Python 3.11+ stdlib CLI (`15s` poll) | Automated unpaid order expiration past the 30-minute **Payment Window** and **Notification Outbox** (`outbox.jsonl`) rendering |

### User Personas Aligned
- **Customer (Shopper)** (`demo-web`): Browse active products, manage a persistent cart, apply promo codes, place orders, pay within 30 minutes, view order history by email, and cancel eligible orders.
- **Customer Support / Operations** (`demo-api`, `demo-worker`): Inspect orders by email/status, verify `refundDue` amounts, and audit customer notifications in `outbox.jsonl`.
- **Platform / System Operator** (`demo-inventory`, `demo-api`, `demo-worker`): Monitor `/health` endpoints and configure polling/TTL/URL environment variables.

---

## 4. Initial Requirements (`REQ-001`–`REQ-007`)

The group reviewed the first seven requirements (`REQ-001`–`REQ-003` formally captured today; `REQ-004`–`REQ-007` outlined for written Product Owner follow-up and formal sign-off):

| ID | Raised By | Target Feature | Business Rule(s) | Requirement Summary & Discussion Notes |
| :--- | :--- | :--- | :--- | :--- |
| `REQ-001` | Trang Vo | `1.1` Product Catalog Browsing | `BR-001`, `BR-002` | Show only active apparel and accessory products in **VND** (`vi-VN`); hide **Inactive Product** (`active: false`) items by default on `GET /api/products`, reserving `?includeInactive=true` for internal checks. |
| `REQ-002` | Trang Vo | `1.2` Low-Stock & Out-of-Stock Signaling | `BR-003` | Display `"Only {stock} left"` when **Available Stock** is `<= 5` (`LOW_STOCK_THRESHOLD`) and disable Add to Cart (`"Out of stock"`) when stock reaches `0`. |
| `REQ-003` | Minh Nguyen | `1.3` Atomic & Idempotent Stock Reservation | `BR-002` | Reserve all **SKU** quantities together in `demo-inventory` (`POST /api/stock/reserve`) keyed by `orderId` so partial reservations never happen and retries stay idempotent. |
| `REQ-004` | Linh Tran | `2.1` Persistent Shopping Cart & Guardrails | `BR-004` | Persist the **Cart** in browser `localStorage` (`"shoplite.cart"`) across refreshes and enforce **Order Line Limits** of 1–10 distinct SKUs (`MAX_LINES`) and 1–20 units per **SKU** (`MAX_QUANTITY_PER_LINE`). |
| `REQ-005` | Linh Tran | `2.2` Pricing, Discount Codes & Free Shipping | `BR-005`, `BR-006`, `BR-007` | Support **Discount Code** `SAVE10` (10% off, max `100,000` **VND**) and `VIP20` (20% off, max `300,000` **VND**, requires `Subtotal >= 1,000,000` **VND**); charge `30,000` **VND** shipping waived at `500,000` **VND** post-discount. |
| `REQ-006` | Minh Nguyen | `2.3` Authoritative Catalog Snapshot on Checkout | `BR-002` | `orders-api` must fetch product `Name` and `UnitPrice` directly from `inventory-service` at checkout and freeze them onto each **Order Line**. |
| `REQ-007` | Linh Tran | `3.1` End-to-End Order Placement & Checkout | `BR-004`, `BR-008` | After checkout succeeds, save `"shoplite.email"`, empty the cart, inform the shopper of the 30-minute **Payment Window**, and immediately refresh stock and orders. |

### Discussion Highlights
- **Authoritative Checkout Pricing**: Duc Le confirmed `demo-web` will only submit `{ customerEmail, lines, discountCode }`; `demo-api` will ignore any client-supplied prices and query `GET /api/products/{sku}` (`2.3`).
- **Cart Guardrails**: Ha Pham asked why 10 SKUs / 20 units per SKU were chosen; Linh Tran explained it protects **Available Stock** from accidental or automated bulk-cart lockups while covering typical apparel baskets.
- **Shipping & Discount Interaction**: Minh Nguyen noted that `PricingService` will be the single source of truth for `SAVE10`, `VIP20`, and `FreeShippingThreshold` (`500,000` **VND** after discount, `BR-007`), while the storefront displays a pre-discount shipping estimate until checkout.
- **Initial Seeded Persistence**: Duc Le flagged that the initial prototype sprint will keep state in process memory (`ConcurrentDictionary` in `orders-api`, `Map`s in `inventory-service`) to validate workflows quickly, with relational persistence to be scheduled once core flows stabilize.
- **Next Workshop**: Ha Pham requested a dedicated requirements workshop on 2026-10-22 to define order history lookup, cancellations, 24-hour refunds, and customer email notifications (`REQ-008`–`REQ-013`).

---

## 5. Risks & Dependencies Identified

| Risk / Dependency | Impact | Mitigation Agreed at Kickoff | Owner |
| :--- | :--- | :--- | :--- |
| Concurrent checkouts competing for last units of a **SKU** | Overselling or partial reservations | Enforce atomic all-or-nothing `POST /api/stock/reserve` keyed by `orderId` (`REQ-003`, `1.3`) | Duc Le |
| Catalog price or `active` edits mid-session | Conflicting order totals or checkout of **Inactive Product** | Re-validate `active` status and snapshot `Name` + `UnitPrice` in `orders-api` (`REQ-006`, `2.3`) | Duc Le |
| Pre-discount cart estimate vs. post-discount **Shipping Fee** | Shopper confusion at checkout | Label cart estimate explicitly as pre-discount and verify UX during demo (`BR-007`) | Linh Tran |
| No external email provider provisioned yet | Blocks end-to-end notification testing | Log rendered emails to `outbox.jsonl` in `demo-worker` first (`4.1`) and defer SMTP/API (`4.3`) | Linh Tran |

---

## 6. Key Decisions

| Decision ID | Decision | Rationale | Owner |
| :--- | :--- | :--- | :--- |
| `DEC-001` | Standardize all **ShopLite** monetary values on **VND** (`BR-001`). | Keeps catalog pricing, discount caps, shipping thresholds, and templates uniform across all 4 apps. | Linh Tran |
| `DEC-002` | Implement `orderId`-keyed atomic **Stock Reservation** in `demo-inventory` (`1.3`). | Prevents overselling and makes checkout reservation retries safe. | Duc Le |
| `DEC-003` | Store shopper cart in `localStorage` (`"shoplite.cart"`) with mirrored **Order Line Limits** (`2.1`). | Delivers instant cart persistence without adding pre-checkout session state to `orders-api`. | Duc Le |
| `DEC-004` | Use a local JSONL **Notification Outbox** (`outbox.jsonl`) in `demo-worker` (`4.1`) for initial release. | Enables deterministic verification of email rendering before integrating an external SMTP/API provider (`4.3`). | Linh Tran |

---

## 7. Action Items

| Action Item | Owner | Due Date | Related IDs |
| :--- | :--- | :--- | :--- |
| Send formal email confirming cart persistence, limits, promo codes, and shipping rules | Linh Tran | 2026-10-20 | `REQ-004`, `REQ-005` |
| Define initial seeded **VND** apparel/accessories catalog including low-stock (`<= 5`) and inactive SKUs | Trang Vo | 2026-10-21 | `REQ-001`, `REQ-002`, `1.1`, `1.2` |
| Draft `Order` aggregate model and `InventoryClient` HTTP contract (`reserve` / `release`) | Duc Le | 2026-10-22 | `REQ-003`, `REQ-006`, `1.3`, `2.3` |
| Document Customer Support requirements for order history, cancellation windows, and email SLAs | Ha Pham | 2026-10-22 | `REQ-008`, `REQ-010`, `REQ-012` |
| Convene core workflows workshop covering payment, expiration, notifications, and persistence | Minh Nguyen | 2026-10-22 | `REQ-008`–`REQ-015` |
