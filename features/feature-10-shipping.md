# Feature: Shipping

**Feature ID:** 10
**Branch pattern:** `feature/10-shipping`
**Status:** Ready
**Created:** 2026-09-29
**Updated:** 2026-12-01 (design final — split from the draft "Truck Routes and Shipping"; delivery is now [Feature 11](feature-11-delivery-routes.md))
**Input:** Managers assign a truck and driver to each route for a day; the driver loads the route's picked orders from the staging lane in reverse stop order, prints the manifest, and dispatches the truck, which marks the orders Shipped
**Depends on:** [Feature 4 — Customer Management](feature-4-customer-management.md), [Feature 9 — Directed Picking](feature-9-directed-picking.md)
**Related:** [ADR-0007](../docs/adr/0007-order-status-state-machines.md), [ADR-0011](../docs/adr/0011-route-stops-store-to-route-model.md)

---

## User Stories

### US-10.1: Assign a truck and driver
**As a** manager  
**I want to** assign a truck and a driver to each route for a day  
**So that** every route has a vehicle and a driver

**Priority:** P1  
**Independent test:** An assignment shows on the route for that date  
**Acceptance scenarios:** see ### US-10.1 under Acceptance Criteria

### US-10.2: Load the truck in the right order
**As a** delivery driver  
**I want to** see my route's picked orders in **load order** (last stop first)  
**So that** the first store's order is at the back door when I arrive

**Priority:** P1  
**Independent test:** The load list is in reverse stop sequence and shows each order's staging lane and bin  
**Acceptance scenarios:** see ### US-10.2 under Acceptance Criteria

### US-10.3: Check each order onto the truck
**As a** delivery driver  
**I want to** mark each order loaded  
**So that** nothing is left in the staging lane

**Priority:** P1  
**Independent test:** Marking an order loaded records who and when  
**Acceptance scenarios:** see ### US-10.3 under Acceptance Criteria

### US-10.4: Print the manifest and dispatch
**As a** delivery driver  
**I want to** print the route manifest and dispatch the truck  
**So that** the loaded orders are recorded as Shipped and I have a stop list

**Priority:** P1  
**Independent test:** Dispatch sets every loaded order to Shipped and the assignment to Dispatched  
**Acceptance scenarios:** see ### US-10.4 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: Only a Manager MUST be able to assign, change, or remove a truck and driver for a route and date.
- **FR-002**: A route MUST have at most one assignment per date; a truck and a driver MUST each be on at most one route per date.
- **FR-003**: The driver on an assignment MUST be an active user with role `driver`.
- **FR-004**: The load list for an assignment MUST contain the `Picked` orders whose `routeId` matches the assignment's route, sorted by the store's stop sequence **descending** (last stop loaded first) ([ADR-0011](../docs/adr/0011-route-stops-store-to-route-model.md)).
- **FR-005**: Marking an order loaded MUST record `loadedBy` and `loadedAt`; it can be undone until dispatch.
- **FR-006**: Dispatch MUST set every loaded order to `Shipped` (with `shippedAt`) and the assignment to `Dispatched` (with `dispatchedAt`), in one transaction.
- **FR-007**: Dispatch MUST be refused while any `Picked` order on the route is neither loaded nor marked **Hold** (with a reason).
- **FR-008**: The manifest MUST list stops in delivery order with store, address, order #, bin, line count, and a signature line.
- **FR-009**: A driver MUST only see and act on today's assignment for themselves; Managers can act on any assignment.

---

## Assumptions

- Trucks are seeded; `GET /api/trucks` only lists them.
- "Today" is the warehouse's local date (America/Chicago), computed on the server.
- Stop sequence comes from `route_stops` ([Feature 4](feature-4-customer-management.md) creates it; [Feature 11](feature-11-delivery-routes.md) lets the office reorder it).
- An order marked **Hold** stays `Picked` and is offered on the route's next assignment.
- Staging lane = `Lane {route code}` (Feature 9).

## Edge Cases

- Second assignment for the same route and date → `400` with `{ "message": "Route already assigned for that date." }`.
- Same truck or driver on two routes the same date → `400` with `{ "message": "Truck already assigned on that date." }` or `{ "message": "Driver already assigned on that date." }`.
- `driverId` that is not a driver → `400` with `{ "message": "Selected user is not a driver." }`.
- Assignment date in the past → `400` with `{ "message": "Assignment date cannot be in the past." }`.
- Changing or removing a `Dispatched` assignment → `400` with `{ "message": "Truck has already been dispatched." }`.
- Driver with no assignment today → `200` with `{ "assignment": null, "orders": [] }`; the screen shows **"You have no route assigned today."**
- Driver acts on an order not on their route today → `404`.
- Dispatch with unloaded orders → `400` with `{ "message": "Load or hold every picked order before dispatch.", "remaining": [42, 51] }`.
- An order is finished picking after its truck was dispatched → it stays `Picked` and appears on the next assignment for that route.
- Route with no picked orders → dispatch allowed (empty manifest) only after confirm **"No orders to load. Dispatch anyway?"**

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: **0** orders from other routes are visible to a driver in automated tests.
- **SC-003**: **100%** of load lists are in descending stop sequence.
- **SC-004**: **0** picked orders left in a lane without being loaded or held at dispatch.
- **SC-005**: A manager can assign trucks and drivers for 5 routes in **≤ 3 minutes**.
- **SC-006**: **100%** of shipped orders record who loaded them and when the truck left.

---

## Data Ownership & Isolation

| Rule | Requirement |
|------|-------------|
| **Assignments** | Manager reads and writes all; a driver reads only their own for today via `GET /api/my-load`. |
| **Driver scope** | `getDriverAssignmentOrNull(req)` uses `req.user.id` and today's date; a driver can never pass another driver's id. |
| **Order scope** | Load/hold apply only when the order's `routeId` matches the caller's assignment; otherwise `404`. |
| **Audit** | `loadedBy`, `loadedAt`, `shippedAt`, `dispatchedBy`, `dispatchedAt` from `req.user` and the server clock. |
| **Wrong role** | `403`. |
| **Implementation** | `app/services/shippingService.js` (`loadList`, `markLoaded`, `hold`, `dispatch`). |

---

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|--------|----------|------|-------|---------|
| `GET` | `/api/trucks` | Yes | manager | List trucks (seeded) |
| `GET` | `/api/drivers` | Yes | manager | Active users with role `driver` |
| `GET` | `/api/route-assignments?date=YYYY-MM-DD` | Yes | manager | Assignments for a date with picked-order counts |
| `POST` | `/api/route-assignments` | Yes | manager | Assign a truck and driver to a route for a date |
| `PUT` | `/api/route-assignments/:id` | Yes | manager | Change truck or driver (not after dispatch) |
| `DELETE` | `/api/route-assignments/:id` | Yes | manager | Remove an assignment (not after dispatch) |
| `GET` | `/api/my-load` | Yes | driver | Today's assignment and load list |
| `GET` | `/api/route-assignments/:id/load-list` | Yes | manager | Load list for any assignment |
| `POST` | `/api/customer-orders/:id/load` | Yes | driver, manager | Mark loaded |
| `DELETE` | `/api/customer-orders/:id/load` | Yes | driver, manager | Undo loaded (before dispatch) |
| `POST` | `/api/customer-orders/:id/hold` | Yes | driver, manager | Hold for next truck, with reason |
| `GET` | `/api/route-assignments/:id/manifest` | Yes | driver (own), manager | Manifest data |
| `POST` | `/api/route-assignments/:id/dispatch` | Yes | driver (own), manager | Ship loaded orders, assignment → `Dispatched` |

**Assignment request body:**
```json
{ "routeId": 1, "truckId": 3, "driverId": 9, "routeDate": "2026-10-29" }
```

**My load response** (`200`):
```json
{
  "assignment": { "id": 55, "routeName": "Route 1", "truckLabel": "Truck 3", "routeDate": "2026-10-29", "status": "Planned", "stagingLane": "Lane R1" },
  "orders": [
    { "id": 51, "stopSequence": 3, "storeName": "Corner Mart", "binNumber": "T-11", "lineCount": 9, "status": "Picked", "loadedAt": null },
    { "id": 42, "stopSequence": 1, "storeName": "Quick Stop #12", "binNumber": "T-07", "lineCount": 14, "status": "Picked", "loadedAt": "2026-10-29T12:05:00.000Z" }
  ]
}
```

**Dispatch response** (`200`):
```json
{ "assignmentId": 55, "status": "Dispatched", "dispatchedAt": "2026-10-29T12:30:00.000Z", "shippedOrderIds": [51, 42], "heldOrderIds": [] }
```

---

## Screen Requirements

UI images: [docs/ui/feature-10/](../docs/ui/feature-10/) (Route Assignments, Load Truck, Manifest)

### [View: Route Assignments] — route name `route-assignments`, path `/shipping/assignments` (manager)
*   Heading: **Route Assignments**
*   **Date** picker (defaults to tomorrow)
*   One row per route: **Route**, **Departs**, **Picked Orders**, **Truck** select, **Driver** select, **Status** chip (Planned / Dispatched), row action **Save** (or **Clear**)
*   Trucks and drivers already used that date are disabled in other rows.
*   Success snackbar: **"Assignment saved."**; API errors in a `<v-alert type="error">`.

### [View: Load Truck] — route name `load-truck`, path `/shipping/load` (driver; manager via `/shipping/load/:assignmentId`)
*   Header: **{routeName} — {truckLabel} — {date}** · **Pick up from Lane R1**
*   List in load order with a note **"Load in this order — last stop first"**; each card: **Load #**, **Stop #**, **Store**, **Order #**, **Bin**, **Lines**, and **Loaded** toggle / **Hold** link
*   Footer: **"{n} of {total} loaded"**, **Print Manifest**, **Dispatch Truck** (`oc-cta`; enabled when every order is loaded or held)
*   Dispatch confirm: **"Dispatch {truckLabel}? {n} orders will be marked Shipped."**
*   No assignment: **"You have no route assigned today."**

### [View: Manifest] — route name `manifest`, path `/shipping/manifest/:assignmentId`
*   Print-friendly: route, truck, driver, date; table in **delivery order**: **Stop**, **Store**, **Address**, **Order #**, **Bin**, **Lines**, **Received by (signature)**
*   Action: **Print**

---

## Key Entities

- **Truck**: a delivery vehicle (seeded).
- **Route Assignment**: the truck and driver for a route on a date; status Planned or Dispatched.
- **Customer Order**: loaded and shipped (Feature 8).
- **Route Stop**: the store's place in the route's stop sequence (Features 4 and 11).

---

## Data Model Requirements

### `trucks` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `label` | STRING(30) | Required, unique |

### `route_assignments` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `routeId` | INTEGER FK | Required |
| `truckId` | INTEGER FK | Required |
| `driverId` | INTEGER FK | Required; user role must be `driver` |
| `routeDate` | DATEONLY | Required |
| `status` | ENUM | Planned, Dispatched; default Planned |
| `dispatchedBy` / `dispatchedAt` | INTEGER FK / DATE | Nullable |
| Unique indexes | | (`routeId`, `routeDate`), (`truckId`, `routeDate`), (`driverId`, `routeDate`) |

### Changes to `customer_orders`
| Field | Type | Rules |
|---|---|---|
| `assignmentId` | INTEGER FK | Set when loaded |
| `loadedBy` / `loadedAt` | INTEGER FK / DATE | Nullable |
| `holdReason` | STRING(100) | Nullable |
| `shippedAt` | DATE | Set on dispatch |

### Associations
*   `TruckRoute hasMany RouteAssignment`; `RouteAssignment belongsTo TruckRoute`, `Truck`, `User` (as `driver`); `RouteAssignment hasMany CustomerOrder`

---

## Acceptance Criteria (Gherkin)

### US-10.1 — Assign a truck and driver

#### Scenario: Manager assigns a truck and driver
*   **Given** I am signed in as a manager
*   **When** I assign `Truck 3` and driver `Sam Lee` to `Route 1` for tomorrow
*   **Then** the assignment is saved with status `Planned`

#### Scenario: Driver cannot be on two routes the same day
*   **Given** driver `Sam Lee` is assigned to `Route 1` on `2026-10-29`
*   **When** I assign `Sam Lee` to `Route 2` on `2026-10-29`
*   **Then** the API returns `400` with `{ "message": "Driver already assigned on that date." }`

#### Scenario: Office worker cannot assign drivers
*   **Given** I am signed in as an office worker
*   **When** I send `POST /api/route-assignments`
*   **Then** the API returns `403`

### US-10.2 — Load the truck in the right order

#### Scenario: Load list is last stop first
*   **Given** `Route 1` stops are `Quick Stop #12` (1), `Main St Grocery` (2), `Corner Mart` (3), each with a `Picked` order
*   **When** I open Load Truck
*   **Then** the orders are listed `Corner Mart`, `Main St Grocery`, `Quick Stop #12`

#### Scenario: Driver sees only their route
*   **Given** I am the driver for `Route 1` today
*   **When** I open Load Truck
*   **Then** I see no orders for stores on `Route 2`

### US-10.3 — Check each order onto the truck

#### Scenario: Driver marks an order loaded
*   **Given** a `Picked` order on my route
*   **When** I mark it loaded
*   **Then** the order records me and the time it was loaded

#### Scenario: Driver cannot load another route's order
*   **Given** a `Picked` order for a store on `Route 2`
*   **And** I am the driver for `Route 1` today
*   **When** I send `POST /api/customer-orders/:id/load` for that order
*   **Then** the API returns `404`

### US-10.4 — Print the manifest and dispatch

#### Scenario: Dispatch ships loaded orders
*   **Given** both picked orders on my route are loaded
*   **When** I dispatch the truck
*   **Then** both orders have status `Shipped`
*   **And** the assignment status is `Dispatched`

#### Scenario: Cannot dispatch with an order left in the lane
*   **Given** one picked order on my route is not loaded or held
*   **When** I dispatch the truck
*   **Then** the API returns `400` with `{ "message": "Load or hold every picked order before dispatch." }`

#### Scenario: Held order goes on the next truck
*   **Given** I hold order 51 with reason "Bin damaged"
*   **When** I dispatch the truck
*   **Then** order 51 stays `Picked`
*   **And** it appears on the next `Route 1` assignment

---

## Definition of Done

*   [ ] Backend and frontend implemented per this spec (**FR-001 – FR-009** satisfied)
*   [ ] **Success Criteria (SC-001 – SC-006)** met
*   [ ] Unique indexes on `route_assignments` exist, and the API returns friendly `400` messages instead of raw database errors
*   [ ] Dispatch runs in one transaction (forced-failure test)
*   [ ] Seed data includes at least 3 trucks and 2 drivers
*   [ ] All Gherkin scenarios have tests, and `npm test` passes
*   [ ] `features/reference/api.md`, `data-model.md`, and `behavior.md` updated
*   [ ] Merged to `dev` through a pull request

---

## Out of Scope

*   Delivering to stores and proof of delivery — see [Feature 11 — Delivery and Routes](feature-11-delivery-routes.md)
*   Adding and editing trucks (seeded only)
*   Truck capacity, weight, and cube checks
*   Driver hours and truck maintenance records
