# Feature: Customer Ordering

**Feature ID:** 8
**Branch pattern:** `feature/8-customer-ordering`
**Status:** Ready
**Created:** 2026-09-29
**Updated:** 2026-12-01 (design final — split from the draft "Customer Ordering and Picking"; picking is now [Feature 9](feature-9-directed-picking.md))
**Input:** Stores place their orders in the app instead of the paper order book, see what is out of stock, and track each order until it is delivered
**Depends on:** [Feature 2 — Item Management](feature-2-item-management.md), [Feature 4 — Customer Management](feature-4-customer-management.md)
**Related:** [ADR-0002](../docs/adr/0002-role-based-security.md), [ADR-0007](../docs/adr/0007-order-status-state-machines.md)

---

## User Stories

### US-8.1: Place an order
**As a** customer (store)  
**I want to** place my order in the app  
**So that** I no longer use the paper order book

**Priority:** P1  
**Independent test:** Submitting an order creates it with status New for my store  
**Acceptance scenarios:** see ### US-8.1 under Acceptance Criteria

### US-8.2: See when an item is out of stock
**As a** customer  
**I want to** see an out of stock message for items the warehouse cannot supply  
**So that** I do not order something that cannot ship

**Priority:** P1  
**Independent test:** Adding an out-of-stock item is blocked with a message  
**Acceptance scenarios:** see ### US-8.2 under Acceptance Criteria

### US-8.3: Track my orders
**As a** customer  
**I want to** see the status of my orders and any shortages  
**So that** I know what is coming on the truck

**Priority:** P1  
**Independent test:** My Orders lists only my store's orders with their status and short quantities  
**Acceptance scenarios:** see ### US-8.3 under Acceptance Criteria

### US-8.4: Cancel an order before picking
**As a** customer  
**I want to** cancel an order that has not started picking  
**So that** I can fix a mistake

**Priority:** P2  
**Independent test:** A New order can be cancelled; a Picking order cannot  
**Acceptance scenarios:** see ### US-8.4 under Acceptance Criteria

### US-8.5: See all store orders
**As an** office worker  
**I want to** see every store's orders by status and route  
**So that** I can answer store phone calls

**Priority:** P2  
**Independent test:** Office sees orders from every store, filtered by route  
**Acceptance scenarios:** see ### US-8.5 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: A customer MUST only create and view orders for their own store.
- **FR-002**: An item that is out of stock MUST NOT be added to an order and MUST show the message "Out of stock".
- **FR-003**: A new order MUST start with status `New`; status changes MUST follow [ADR-0007](../docs/adr/0007-order-status-state-machines.md): `New → Picking → Picked → Shipped → Delivered`, and `New → Cancelled`.
- **FR-004**: Quantities MUST be whole units greater than 0, and each item MAY appear only once per order.
- **FR-005**: Each order MUST copy the store's route at the time it is placed (from `route_stops`, [Feature 4](feature-4-customer-management.md)) so picking and shipping can group orders by route.
- **FR-006**: Order Detail MUST show ordered, picked, and short quantities for each line once picking is finished.
- **FR-007**: Only `New` orders MAY be cancelled, by the customer who owns them, an Office Worker, or a Manager.
- **FR-008**: Office Workers and Managers MUST be able to list all orders filtered by status, route, and date.

---

## Assumptions

- **Out of stock** means `qtyOnHand = 0`. Customers see only an in-stock or out-of-stock flag, never exact quantities or costs.
- Placing an order does **not** reserve stock. If stock runs out between ordering and picking, the line is picked short (Feature 9).
- The cart is kept only in the browser until **Submit Order**.
- A submitted order cannot be edited; the customer cancels it (while `New`) and places a new one.
- A store with no route can still order; its orders show route **Unassigned** and are not loaded on any truck until the office puts the store on a route ([Feature 11](feature-11-delivery-routes.md)).

## Edge Cases

- Order with no lines → `400` with `{ "message": "Order must have at least one item." }`.
- Quantity 0, negative, or not a whole number → `400` with `{ "message": "Quantity must be a whole number greater than 0." }`.
- The same item twice → `400` with `{ "message": "Each item can appear only once." }`.
- An item goes out of stock while it is in the cart → submit returns `400` with `{ "message": "Out of stock: Cola 12 oz can." }`; the UI removes that line and shows **Out of stock**.
- `customerId` sent in the body → ignored; the order belongs to `req.user.customerId`.
- Customer asks for another store's order by id → `404`.
- Cancelling a `Picking`, `Picked`, `Shipped`, or `Delivered` order → `400` with `{ "message": "Only New orders can be cancelled." }`.

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: **0** cross-store order reads or writes in automated tests.
- **SC-003**: A customer can place a 20-line order in **≤ 5 minutes**.
- **SC-004**: **100%** of new orders carry the store's route (or null when unassigned).

---

## Data Ownership & Isolation

Customer orders are **owned by a store**. This is the main multi-user boundary in the system.

| Rule | Requirement |
|------|-------------|
| **Read scope (customer)** | `GET /api/customer-orders` returns only rows where `customerId = req.user.customerId`. |
| **Read scope (staff)** | Office, Picker, and Manager read all orders. Drivers read orders through Features 10 and 11 only. |
| **Create scope** | `customerId` is set from `req.user.customerId`; `routeId` is copied from the store's route stop. |
| **Cross-store access** | Another store's order by id → `404` (never `403`). |
| **Write scope** | A customer can cancel only their own `New` orders. |
| **Wrong role** | `403`. |
| **Catalog** | Customers use `GET /api/catalog`, which returns no costs or quantities. |
| **Implementation** | `getAccessibleOrderOrNull(req, orderId)` in `app/authorization/`. |

---

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|--------|----------|------|-------|---------|
| `GET` | `/api/catalog?search=` | Yes | customer | Items with description, unit UPC, price, `inStock` |
| `GET` | `/api/customer-orders?status=&routeId=&date=` | Yes | customer (own), office, picker, manager | List orders, newest first |
| `GET` | `/api/customer-orders/:id` | Yes | customer (own), office, picker, manager | One order with lines, picked quantities, and shortages |
| `POST` | `/api/customer-orders` | Yes | customer | Place an order (status `New`) |
| `POST` | `/api/customer-orders/:id/cancel` | Yes | customer (own), office, manager | Cancel a `New` order |

**Catalog item** (`200`, array):
```json
[{ "id": 11, "description": "Cola 12 oz can", "unitUpc": "012345678905", "price": "1.25", "inStock": true }]
```

**Place order request body:**
```json
{ "lines": [ { "itemId": 11, "qty": 24 }, { "itemId": 15, "qty": 12 } ] }
```

**Order response** (`200` / `201`):
```json
{
  "id": 42,
  "customerId": 12,
  "storeName": "Quick Stop #12",
  "routeId": 1,
  "routeName": "Route 1",
  "orderDate": "2026-10-28",
  "status": "New",
  "lines": [
    { "id": 301, "itemId": 11, "description": "Cola 12 oz can", "qty": 24, "qtyPicked": null, "shortage": null }
  ]
}
```

**Errors:** see Edge Cases. All use `{ "message": "…" }` with `400`, `403`, or `404` per the [Feature 1 contract](feature-1-user-login.md#api-requirements).

---

## Screen Requirements

UI images: [docs/ui/feature-8/](../docs/ui/feature-8/) (My Orders, New Order, Order Detail, Customer Orders)

### [View: My Orders] — route name `my-orders`, path `/my-orders` (customer)
*   Heading: **My Orders — {storeName}**
*   Primary action: **+ New Order** (`oc-cta`) → `order-new`
*   Table: **Order #**, **Date**, **Items**, **Status** chip; click a row → `order-detail`
*   Empty state: **"No orders yet. Place your first order."**

### [View: New Order] — route name `order-new`, path `/my-orders/new` (customer)
*   Two columns on desktop, stacked on mobile:
    *   **Catalog** (left): search box **Search items**; table **Description**, **UPC**, **Price**, **Qty** input, **Add** button. Out-of-stock rows show a red **Out of stock** chip and **Add** is disabled.
    *   **Order** (right): cart lines with **Qty** (editable) and **Remove**; line count and estimated total
*   Actions: **Submit Order** (`oc-cta`, disabled when the cart is empty), **Cancel**
*   After submit: navigate to `order-detail` with snackbar **"Order #{id} placed."**

### [View: Order Detail] — route name `order-detail`, path `/orders/:id` (customer own, office, picker, manager)
*   Header: **Order #{id}**, store name, route, date, status chip
*   Lines table: **Item**, **Ordered**, **Picked**, **Short** (orange when > 0)
*   Action: **Cancel Order** (only when `New`, for the owner, office, or manager) → confirm dialog **"Cancel order #{id}?"**

### [View: Customer Orders] — route name `customer-orders`, path `/customer-orders` (office, manager)
*   Heading: **Customer Orders**; status filter chips; **Route** select; **Date** picker
*   Table: **Order #**, **Store**, **Route**, **Date**, **Status**; click a row → `order-detail`

---

## Key Entities

- **Customer Order**: an order from one store, tagged with the store's route.
- **Customer Order Line**: an item and quantity on an order, with the quantity picked.
- **Customer**: the store (Feature 4).
- **Item**: what can be ordered (Feature 2).

---

## Data Model Requirements

### `customer_orders` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `customerId` | INTEGER FK | Required; set from the signed-in customer |
| `routeId` | INTEGER FK | Nullable; copied from the store's route stop |
| `orderDate` | DATEONLY | Required; set by the server |
| `status` | ENUM | New, Picking, Picked, Shipped, Delivered, Cancelled; default New |
| `cancelledBy` | INTEGER FK | Nullable |
| `createdAt` / `updatedAt` | DATE | Sequelize timestamps |

Picking, shipping, and delivery columns are added by Features 9, 10, and 11.

### `customer_order_lines` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `orderId` | INTEGER FK | Required; cascade delete |
| `itemId` | INTEGER FK | Required; unique per order |
| `qty` | INTEGER | Required, greater than 0 |
| `qtyPicked` | INTEGER | Null until picked (Feature 9) |

### Associations
*   `Customer hasMany CustomerOrder`; `CustomerOrder belongsTo TruckRoute`; `CustomerOrder hasMany CustomerOrderLine`; `CustomerOrderLine belongsTo Item`

---

## Acceptance Criteria (Gherkin)

### US-8.1 — Place an order

#### Scenario: Customer places an order
*   **Given** I am signed in as the customer for `Quick Stop #12` on `Route 1`
*   **When** I add an in-stock item and submit the order
*   **Then** the API returns `201` with status `New`
*   **And** the order belongs to my store and `Route 1`

#### Scenario: Customer cannot place an order for another store
*   **Given** I am signed in as customer A
*   **When** I send `POST /api/customer-orders` with `"customerId"` set to customer B
*   **Then** the API returns `201`
*   **And** the order belongs to customer A

### US-8.2 — See when an item is out of stock

#### Scenario: Item is out of stock
*   **Given** an item has 0 on hand and more is on order from the supplier
*   **When** I try to add the item to my order
*   **Then** I see the message "Out of stock"
*   **And** the item is not added to my order

### US-8.3 — Track my orders

#### Scenario: Customer sees shortages
*   **Given** my order line for 12 units was picked with 10
*   **When** I open the order
*   **Then** the line shows 2 short

#### Scenario: Customer cannot read another store's order
*   **Given** order 77 belongs to another store
*   **When** I send `GET /api/customer-orders/77`
*   **Then** the API returns `404`

### US-8.4 — Cancel an order before picking

#### Scenario: Customer cancels a new order
*   **Given** I own an order with status `New`
*   **When** I click **Cancel Order** and confirm
*   **Then** the order status is `Cancelled`

#### Scenario: Order being picked cannot be cancelled
*   **Given** an order has status `Picking`
*   **When** I try to cancel it
*   **Then** the API returns `400` with `{ "message": "Only New orders can be cancelled." }`

### US-8.5 — See all store orders

#### Scenario: Office filters orders by route
*   **Given** orders exist for stores on `Route 1` and `Route 2`
*   **When** I filter Customer Orders by `Route 1`
*   **Then** I see only orders for stores on `Route 1`

---

## Definition of Done

*   [ ] Backend and frontend implemented per this spec (**FR-001 – FR-008** satisfied)
*   [ ] **Success Criteria (SC-001 – SC-004)** met
*   [ ] Customer scoping uses `getAccessibleOrderOrNull`, with cross-store tests returning `404`
*   [ ] All Gherkin scenarios have tests, and `npm test` passes
*   [ ] `features/reference/api.md`, `data-model.md`, and `behavior.md` updated
*   [ ] Merged to `dev` through a pull request

---

## Out of Scope

*   Filling the order — see [Feature 9 — Directed Picking](feature-9-directed-picking.md)
*   Editing an order after it is submitted
*   Stock reservations or back orders
*   Substituting a different item for a short line
*   Recurring "same as last week" orders
*   Invoices and payment
