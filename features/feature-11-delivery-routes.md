# Feature: Delivery and Routes

**Feature ID:** 11
**Branch pattern:** `feature/11-delivery-routes`
**Status:** Ready
**Created:** 2026-09-29
**Updated:** 2026-12-01 (design final — split from the draft "Truck Routes and Shipping"; adds route stops, delivery days, and proof of delivery)
**Input:** Office workers keep the truck routes and which stores are on each route, in stop order and on which days; drivers follow their route stop by stop and record each delivery with the name of the person who received it
**Depends on:** [Feature 4 — Customer Management](feature-4-customer-management.md), [Feature 10 — Shipping](feature-10-shipping.md)
**Related:** [ADR-0007](../docs/adr/0007-order-status-state-machines.md), [ADR-0011](../docs/adr/0011-route-stops-store-to-route-model.md)

---

## User Stories

### US-11.1: Manage truck routes
**As an** office worker  
**I want to** add, edit, and delete truck routes with a code, departure time, and delivery days  
**So that** deliveries are organized and picking knows which trucks leave first

**Priority:** P1  
**Independent test:** Create a route with delivery days Mon/Wed/Fri and see it in the list  
**Acceptance scenarios:** see ### US-11.1 under Acceptance Criteria

### US-11.2: Put stores on a route in stop order
**As an** office worker  
**I want to** see and change which stores are on each route and the order the truck visits them  
**So that** the driver's stop list and the truck load order are correct

**Priority:** P1  
**Independent test:** Moving a store up the route changes its stop number and the load list order  
**Acceptance scenarios:** see ### US-11.2 under Acceptance Criteria

### US-11.3: Follow my route
**As a** delivery driver  
**I want to** see today's shipped orders in stop order with each store's address  
**So that** I know where to go next

**Priority:** P1  
**Independent test:** The driver sees only their route's shipped orders, sorted by stop number  
**Acceptance scenarios:** see ### US-11.3 under Acceptance Criteria

### US-11.4: Record a delivery
**As a** delivery driver  
**I want to** mark an order delivered with the name of the store employee who received it  
**So that** we have proof of delivery

**Priority:** P1  
**Independent test:** A Shipped order becomes Delivered with receiver name and time  
**Acceptance scenarios:** see ### US-11.4 under Acceptance Criteria

### US-11.5: Report a failed delivery
**As a** delivery driver  
**I want to** record why an order could not be delivered  
**So that** the office can call the store and reschedule

**Priority:** P2  
**Independent test:** A failed delivery keeps the order Shipped and shows the reason to the office  
**Acceptance scenarios:** see ### US-11.5 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: Only Office Workers and Managers MUST be able to add, edit, or delete routes.
- **FR-002**: Each route MUST have a unique name, a unique short **code** (used for the staging lane, e.g. `R1`), a **departure time**, and one or more **delivery days** (Mon–Sat).
- **FR-003**: Each store MUST be on **at most one** route at a time; a route's stores MUST have a unique, gap-free **stop sequence** starting at 1 ([ADR-0011](../docs/adr/0011-route-stops-store-to-route-model.md)).
- **FR-004**: Office Workers MUST be able to add a store to a route (added as the last stop), remove it, move it up/down, or move it to another route; the sequence MUST be renumbered automatically.
- **FR-005**: A route with stores or with upcoming assignments MUST NOT be deleted.
- **FR-006**: A driver MUST see only the `Shipped` orders on their **dispatched** assignment for today, sorted by stop sequence ascending.
- **FR-007**: Marking an order **Delivered** MUST require the receiver's name and record `deliveredAt` and the driver; only `Shipped` orders MAY be delivered.
- **FR-008**: A failed delivery MUST record one reason (**Store closed**, **Refused**, **No access**, **Other** with note); the order stays `Shipped` and appears on the office's **Delivery Exceptions** list.
- **FR-009**: When every order on an assignment is Delivered or has a failed-delivery reason, the assignment MUST become `Completed`.

---

## Assumptions

- The `truck_routes` and `route_stops` tables are created in [Feature 4](feature-4-customer-management.md) so a store can be put on a route from the customer dialog; this feature adds full route maintenance and stop ordering.
- Delivery days are informational in this release: they are shown to stores and the office, and the Route Assignments screen (Feature 10) highlights routes that run on the chosen date. Orders are not blocked on non-delivery days.
- Returned goods from a refused delivery are handled outside the system in this release.
- "Today" is the warehouse's local date (America/Chicago).

## Edge Cases

- Route name or code empty → `400` with `{ "message": "Route name and code are required." }`; duplicate → `400` with `{ "message": "Route name or code already in use." }`.
- No delivery days selected → `400` with `{ "message": "Choose at least one delivery day." }`.
- Departure time not `HH:MM` → `400` with `{ "message": "Departure time must be HH:MM." }`.
- Delete a route with stores → `409` with `{ "message": "Route has stores assigned." }`; with future assignments → `409` with `{ "message": "Route has upcoming assignments." }`.
- Add a store already on another route → `409` with `{ "message": "Quick Stop #12 is already on Route 2. Move it instead." }`.
- Move the first stop up or the last stop down → button disabled; API returns `400` with `{ "message": "Stop is already first." }` / `"Stop is already last."`.
- Removing stop 2 of 5 → stops 3–5 become 2–4.
- A store is moved to another route while it has `New` orders → those orders' `routeId` is updated; `Picking`/`Picked`/`Shipped` orders keep their original route.
- Deliver without receiver name → `400` with `{ "message": "Receiver name is required." }`.
- Deliver an order that is not `Shipped` → `400` with `{ "message": "Only Shipped orders can be delivered." }`.
- Driver delivers an order not on their route today → `404`.

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: **100%** of stores on a route have a unique stop number with no gaps after any add, remove, or move (checked in tests).
- **SC-003**: **0** stores on two routes at once (unique index + tests).
- **SC-004**: **100%** of delivered orders record receiver name, driver, and time.
- **SC-005**: An office worker can reorder a 10-stop route in **≤ 2 minutes**.
- **SC-006**: **0** orders from other routes are visible to a driver in automated tests.

---

## Data Ownership & Isolation

| Rule | Requirement |
|------|-------------|
| **Routes and stops** | Shared data; Office and Manager write; Picker, Driver, and Manager read routes; `403` otherwise. |
| **Customer view** | A customer sees only their own store's route name and delivery days (on My Orders). |
| **Driver scope** | `GET /api/my-route` uses `req.user.id` and today's dispatched assignment. |
| **Driver writes** | Deliver / fail apply only to `Shipped` orders on the caller's assignment; otherwise `404`. |
| **Audit** | `deliveredBy`, `deliveredAt`, `receivedByName`, `deliveryFailReason` from `req.user`, the server clock, and the body. |
| **Implementation** | `app/services/routeService.js` (`addStop`, `moveStop`, `removeStop`, `renumber`) runs each change in one transaction; `getDriverRouteOrderOrNull(req, orderId)` in `app/authorization/`. |

---

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|--------|----------|------|-------|---------|
| `GET` | `/api/truck-routes` | Yes | office, manager, picker, driver | Routes with code, departure time, delivery days, store count |
| `POST` | `/api/truck-routes` | Yes | office, manager | Add a route |
| `PUT` | `/api/truck-routes/:id` | Yes | office, manager | Edit a route |
| `DELETE` | `/api/truck-routes/:id` | Yes | office, manager | Delete a route with no stores and no upcoming assignments |
| `GET` | `/api/truck-routes/:id/stops` | Yes | office, manager, driver | Stores on the route in stop order |
| `POST` | `/api/truck-routes/:id/stops` | Yes | office, manager | Add a store as the last stop |
| `PUT` | `/api/route-stops/:id/move` | Yes | office, manager | Move up/down or to another route |
| `DELETE` | `/api/route-stops/:id` | Yes | office, manager | Remove a store from its route |
| `GET` | `/api/my-route` | Yes | driver | Today's dispatched assignment and its orders in stop order |
| `POST` | `/api/customer-orders/:id/deliver` | Yes | driver | Mark `Shipped` → `Delivered` |
| `POST` | `/api/customer-orders/:id/delivery-failed` | Yes | driver | Record a failed delivery |
| `GET` | `/api/delivery-exceptions?date=` | Yes | office, manager | Failed deliveries |

**Route request body:**
```json
{ "name": "Route 1", "code": "R1", "departureTime": "07:30", "deliveryDays": ["Mon", "Wed", "Fri"] }
```

**Route stops response** (`200`):
```json
{
  "route": { "id": 1, "name": "Route 1", "code": "R1", "departureTime": "07:30", "deliveryDays": ["Mon", "Wed", "Fri"] },
  "stops": [
    { "id": 5, "stopSequence": 1, "customerId": 12, "storeName": "Quick Stop #12", "address": "455 N Main St, Edmond, OK 73034" },
    { "id": 8, "stopSequence": 2, "customerId": 17, "storeName": "Main St Grocery", "address": "120 E 2nd St, Edmond, OK 73034" }
  ]
}
```

**Add stop request body:** `{ "customerId": 21 }`  
**Move stop request body:** `{ "direction": "up" }` or `{ "toRouteId": 2 }`

**My route response** (`200`):
```json
{
  "assignment": { "id": 55, "routeName": "Route 1", "truckLabel": "Truck 3", "routeDate": "2026-10-29", "status": "Dispatched" },
  "stops": [
    { "stopSequence": 1, "orderId": 42, "storeName": "Quick Stop #12", "address": "455 N Main St, Edmond, OK 73034", "lineCount": 14, "status": "Shipped" }
  ]
}
```

**Deliver request body:** `{ "receivedByName": "Pat Jones" }`  
**Delivery failed request body:** `{ "reason": "Store closed", "note": null }`

---

## Screen Requirements

UI images: [docs/ui/feature-11/](../docs/ui/feature-11/) (Truck Routes, Route Stores, My Route, Delivery Exceptions)

### [View: Truck Routes] — route name `truck-routes`, path `/truck-routes` (office, manager)
*   Heading: **Truck Routes**; primary action **+ New Route** (`oc-cta`)
*   Table: **Route**, **Code**, **Departs**, **Delivery Days**, **Stores** (count); actions **Stores**, **Edit route**, **Delete route**
*   Empty state: **"No routes yet. Add your first route."**
*   Dialog **New Route / Edit Route**: **Route Name**, **Code**, **Departure Time**, **Delivery Days** (Mon–Sat chips); **Save**, **Cancel**

### [View: Route Stores] — route name `route-stores`, path `/truck-routes/:id/stores` (office, manager)
*   Header: **{routeName} ({code}) — departs {time} — {days}**
*   Ordered list: **Stop #**, **Store**, **Address**, actions **Move up**, **Move down**, **Move to route…**, **Remove**
*   **+ Add Store** → dialog with a search of stores that are **not on any route** ("Unassigned stores")
*   Side panel **Unassigned stores ({n})** so none are forgotten
*   Snackbar on each change: **"Stops renumbered."**

### [View: My Route] — route name `my-route`, path `/my-route` (driver)
*   Header: **{routeName} — {truckLabel} — {date}**; progress **"{n} of {total} delivered"**
*   One card per stop in stop order: **Stop #**, **Store**, **Address** (tap to open maps), **Order #**, **Lines**, status chip
*   **Delivered** (`oc-cta`) → dialog **Received by** (required) → **Confirm**
*   **Could not deliver** → reason select + note
*   Before dispatch: **"Your truck has not been dispatched yet."**; no assignment: **"You have no route assigned today."**
*   Single column, large buttons for phone use

### [View: Delivery Exceptions] — route name `delivery-exceptions`, path `/delivery-exceptions` (office, manager)
*   **Date** picker; table **Order #**, **Store**, **Route**, **Driver**, **Reason**, **Note**, **Time**

---

## Key Entities

- **Truck Route**: a delivery route with code, departure time, and delivery days.
- **Route Stop**: a store on a route and its place in the stop sequence (the store-to-route data).
- **Customer (Store)**: the stop's store (Feature 4).
- **Route Assignment**: today's truck and driver (Feature 10).
- **Customer Order**: delivered or failed (Feature 8).

---

## Data Model Requirements

### `truck_routes` table (created in Feature 4; columns completed here)
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `name` | STRING(50) | Required, unique |
| `code` | STRING(5) | Required, unique (staging lane `Lane {code}`) |
| `departureTime` | TIME | Required |
| `deliveryDays` | SET / STRING(30) | One or more of Mon, Tue, Wed, Thu, Fri, Sat |

### `route_stops` table (created in Feature 4)
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `routeId` | INTEGER FK | Required |
| `customerId` | INTEGER FK | Required, **unique** (a store is on one route) |
| `stopSequence` | INTEGER | Required, ≥ 1; unique per route |
| Unique indexes | | (`customerId`), (`routeId`, `stopSequence`) |

### Changes to `route_assignments` (Feature 10)
*   `status` ENUM adds `Completed`.

### Changes to `customer_orders`
| Field | Type | Rules |
|---|---|---|
| `deliveredBy` / `deliveredAt` | INTEGER FK / DATE | Nullable |
| `receivedByName` | STRING(60) | Required when Delivered |
| `deliveryFailReason` | ENUM | Nullable: Store closed, Refused, No access, Other |
| `deliveryFailNote` | STRING(200) | Nullable |

### Associations
*   `TruckRoute hasMany RouteStop`; `RouteStop belongsTo Customer`; `Customer hasOne RouteStop`

---

## Acceptance Criteria (Gherkin)

### US-11.1 — Manage truck routes

#### Scenario: Office worker adds a route
*   **Given** I am signed in as an office worker
*   **When** I add route `Route 1`, code `R1`, departing `07:30`, on Mon, Wed, Fri
*   **Then** the API returns `201`
*   **And** the route appears in the list with 0 stores

#### Scenario: Route with stores cannot be deleted
*   **Given** `Route 1` has stores
*   **When** I delete `Route 1`
*   **Then** the API returns `409` with `{ "message": "Route has stores assigned." }`

### US-11.2 — Put stores on a route in stop order

#### Scenario: New store is added as the last stop
*   **Given** `Route 1` has 3 stops
*   **When** I add `Corner Mart` to `Route 1`
*   **Then** `Corner Mart` is stop 4

#### Scenario: Moving a store up renumbers the stops
*   **Given** `Route 1` stops are `Quick Stop #12` (1), `Main St Grocery` (2)
*   **When** I move `Main St Grocery` up
*   **Then** `Main St Grocery` is stop 1 and `Quick Stop #12` is stop 2

#### Scenario: A store cannot be on two routes
*   **Given** `Quick Stop #12` is on `Route 2`
*   **When** I add `Quick Stop #12` to `Route 1`
*   **Then** the API returns `409` with `{ "message": "Quick Stop #12 is already on Route 2. Move it instead." }`

#### Scenario: Removing a stop closes the gap
*   **Given** `Route 1` has stops 1 through 5
*   **When** I remove stop 2
*   **Then** the remaining stops are numbered 1 through 4

### US-11.3 — Follow my route

#### Scenario: Driver sees stops in order
*   **Given** my truck for `Route 1` was dispatched with orders for stops 1, 2, and 3
*   **When** I open My Route
*   **Then** I see the stores in the order stop 1, stop 2, stop 3

### US-11.4 — Record a delivery

#### Scenario: Driver delivers an order
*   **Given** an order on my route has status `Shipped`
*   **When** I mark it delivered, received by `Pat Jones`
*   **Then** its status is `Delivered`
*   **And** it records `Pat Jones`, me, and the time

#### Scenario: Receiver name is required
*   **Given** an order on my route has status `Shipped`
*   **When** I mark it delivered with no receiver name
*   **Then** the API returns `400` with `{ "message": "Receiver name is required." }`

#### Scenario: Driver cannot deliver another route's order
*   **Given** a `Shipped` order belongs to a store on `Route 2`
*   **And** I am the driver for `Route 1` today
*   **When** I send `POST /api/customer-orders/:id/deliver` for that order
*   **Then** the API returns `404`

### US-11.5 — Report a failed delivery

#### Scenario: Store closed
*   **Given** an order on my route has status `Shipped`
*   **When** I record a failed delivery with reason **Store closed**
*   **Then** the order stays `Shipped`
*   **And** it appears on the office's Delivery Exceptions list

---

## Definition of Done

*   [ ] Backend and frontend implemented per this spec (**FR-001 – FR-009** satisfied)
*   [ ] **Success Criteria (SC-001 – SC-006)** met
*   [ ] Unique indexes on `route_stops` exist; renumbering runs in one transaction with tests for add, remove, move, and move-to-route
*   [ ] Seed data puts every seeded store on a route with stop numbers
*   [ ] All Gherkin scenarios have tests, and `npm test` passes
*   [ ] `features/reference/api.md`, `data-model.md`, and `behavior.md` updated
*   [ ] Merged to `dev` through a pull request

---

## Out of Scope

*   GPS tracking, turn-by-turn directions, and automatic route optimization
*   Signature capture or photo proof of delivery (typed receiver name only)
*   Returns and credits for refused deliveries
*   Different stop orders on different delivery days
