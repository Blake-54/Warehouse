# Feature: Directed Picking

**Feature ID:** 9
**Branch pattern:** `feature/9-directed-picking`
**Status:** Ready
**Created:** 2026-09-29
**Updated:** 2026-12-01 (design final — split from the draft "Customer Ordering and Picking"; picking is now system-directed)
**Input:** The system decides which order each picker fills next (earliest truck first), builds the pick path in walking order using the oldest stock first, and walks the picker through one location at a time
**Depends on:** [Feature 7 — Directed Put-Away](feature-7-directed-put-away.md), [Feature 8 — Customer Ordering](feature-8-customer-ordering.md)
**Related:** [ADR-0008](../docs/adr/0008-inventory-stock-lots-fifo.md), [ADR-0010](../docs/adr/0010-directed-picking-rules.md), [ADR-0006](../docs/adr/0006-automatic-reorder-policy.md)

---

## User Stories

### US-9.1: Get my next order
**As an** order picker  
**I want to** press one button and be given the next order to pick  
**So that** the orders for the earliest trucks are filled first and two pickers never pick the same order

**Priority:** P1  
**Independent test:** Get Next Order assigns the highest-priority New order to me and sets it to Picking  
**Acceptance scenarios:** see ### US-9.1 under Acceptance Criteria

### US-9.2: Follow a pick path
**As an** order picker  
**I want to** get the pick list in walking order (aisle A to T) with the oldest stock first  
**So that** I walk the warehouse once and stock rotates

**Priority:** P1  
**Independent test:** The pick list is sorted by aisle and side and allocates from the oldest lot first  
**Acceptance scenarios:** see ### US-9.2 under Acceptance Criteria

### US-9.3: Confirm each pick
**As an** order picker  
**I want to** be shown one stop at a time ("Go to B-N, pick 12") and confirm the location and quantity  
**So that** I pick from the right place and shortages are recorded

**Priority:** P1  
**Independent test:** Confirming a stop decreases on-hand from that lot and moves to the next stop  
**Acceptance scenarios:** see ### US-9.3 under Acceptance Criteria

### US-9.4: Handle an empty location
**As an** order picker  
**I want to** report a short pick and be sent to the next location that has the item  
**So that** the store still gets its order when stock is elsewhere

**Priority:** P2  
**Independent test:** A short pick with stock in another lot adds a new stop for the remaining units  
**Acceptance scenarios:** see ### US-9.4 under Acceptance Criteria

### US-9.5: Finish and stage the order
**As an** order picker  
**I want to** finish the order and be told which shipping lane to leave it in  
**So that** the driver finds it with the rest of the route

**Priority:** P1  
**Independent test:** Finishing sets status Picked and shows the route's staging lane  
**Acceptance scenarios:** see ### US-9.5 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: **Get Next Order** MUST assign the picker the `New` order with the highest priority ([ADR-0010](../docs/adr/0010-directed-picking-rules.md)): earliest route departure time today first, then oldest order; orders with no route come last.
- **FR-002**: A picker MUST have at most one order in `Picking` at a time; Get Next Order returns that order if one is open.
- **FR-003**: Two pickers MUST NOT be assigned the same order (assignment uses a row lock).
- **FR-004**: Starting an order MUST require a tote/bin number and MUST build the pick list by allocating each line from stock lots **oldest received date first** (FIFO).
- **FR-005**: The pick list MUST be in walking order: aisle A → T, North side before South side within an aisle, then oldest received date.
- **FR-006**: The pick screen MUST show one stop at a time; confirming a stop MUST require the location code and the quantity picked (0 to the stop's quantity).
- **FR-007**: Confirming a stop MUST, in one transaction, decrease the lot and `qtyOnHand` by the quantity picked, update the order line's `qtyPicked`, and run the reorder check ([Feature 5](feature-5-supplier-ordering.md)).
- **FR-008**: When a stop is picked short with a reason **Location empty** or **Damaged**, the system MUST add a new stop from the next oldest lot that has the item, if any; otherwise the line stays short.
- **FR-009**: The order MUST only become `Picked` when every stop is confirmed; the shortage on each line MUST equal ordered − picked.
- **FR-010**: On finish, the screen MUST show the **staging lane** for the order's route (`Lane {route code}`, or `Lane HOLD` for no route).
- **FR-011**: Managers MUST be able to release a `Picking` order back to `New` (for example, a picker went home); picks already confirmed stay recorded.
- **FR-012**: Only Pickers and Managers MUST be able to pick.

---

## Assumptions

- Route departure times come from `truck_routes.departureTime` ([Feature 4](feature-4-customer-management.md)), so priority works before the full route features exist.
- Pick quantities are in units (the store orders units).
- A lot that reaches 0 is kept for history and hidden from future allocations ([ADR-0008](../docs/adr/0008-inventory-stock-lots-fifo.md)).
- Allocation does not reserve stock across orders; if another picker empties a lot first, the stop is picked short and FR-008 finds the next lot.
- A picker can see the whole pick list (read only) but confirms one stop at a time.

## Edge Cases

- No `New` orders → `200` with `{ "order": null }`; the screen shows **"No orders waiting. Check back soon."**
- An order line for 12 when only 8 units exist in all lots → 8 are allocated; the line shows **4 short** before picking starts.
- An item with no stock → one stop with **No stock**, quantity 0, which is confirmed automatically.
- Quantity picked more than the stop asks → `400` with `{ "message": "Picked quantity cannot be more than the quantity to pick." }`.
- Wrong location code → `400` with `{ "message": "Wrong location. Go to B-N." }`.
- Short pick without a reason → `400` with `{ "message": "Choose a reason for the short pick." }`.
- Finishing with unconfirmed stops → `400` with `{ "message": "Confirm every stop before finishing." }`.
- Starting without a bin number → `400` with `{ "message": "Bin number is required." }`.
- Order cancelled by the store at the same moment Get Next Order runs → the lock makes one win; a cancelled order is never assigned.

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: **0** orders assigned to two pickers in a concurrency test with 5 simultaneous Get Next Order calls.
- **SC-003**: Pick lists are always in aisle, side, oldest-received order (API tests with 3+ lots).
- **SC-004**: After any confirmed stop, `qtyOnHand` = sum of the item's stock lots.
- **SC-005**: Pick accuracy (wrong-location confirmations blocked) — **100%** of confirmed stops match the stop's location.
- **SC-006**: A picker can fill a 20-line order in **≤ 15 minutes** in a walkthrough.

---

## Data Ownership & Isolation

| Rule | Requirement |
|------|-------------|
| **Read scope** | Pickers and Managers read the pick queue and pick lists. |
| **Write scope** | A picker confirms stops only on orders assigned to them; another picker's order → `404`. Managers can act on any order. |
| **Audit** | `pickedBy` and `pickedAt` on each stop; `assignedTo`, `startedAt`, `finishedAt` on the order. |
| **Wrong role** | `403` (for example a customer calling `next`). |
| **Consistency** | Each confirmed stop (lot, item, order line, reorder check) is one transaction. |
| **Implementation** | `app/services/pickingService.js` exports `nextOrder(user)`, `buildPickList(orderId, t)`, `confirmStop(...)`; uses `inventoryService` and `reorderService`. |

---

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|--------|----------|------|-------|---------|
| `GET` | `/api/picking/queue` | Yes | picker, manager | `New` orders in priority order, plus `Picking` orders and who has them |
| `POST` | `/api/picking/next` | Yes | picker, manager | Assign my next order (or return my open one) |
| `POST` | `/api/customer-orders/:id/start-picking` | Yes | picker, manager | Set bin, build pick list, status → `Picking` |
| `GET` | `/api/customer-orders/:id/pick-list` | Yes | picker (assigned), manager | Stops in walking order and the current stop |
| `POST` | `/api/pick-stops/:id/confirm` | Yes | picker (assigned), manager | Confirm location and quantity for one stop |
| `POST` | `/api/customer-orders/:id/finish-picking` | Yes | picker (assigned), manager | Status → `Picked`; returns staging lane |
| `POST` | `/api/customer-orders/:id/release` | Yes | manager | `Picking` → `New` |

**Next order response** (`200`):
```json
{ "order": { "id": 42, "storeName": "Quick Stop #12", "routeName": "Route 1", "departureTime": "07:30", "lineCount": 14, "status": "New" } }
```

**Pick list response** (`200`):
```json
{
  "orderId": 42,
  "binNumber": "T-07",
  "currentStopId": 902,
  "stops": [
    { "id": 901, "seq": 1, "locationCode": "B-N", "description": "Cola 12 oz can", "unitUpc": "012345678905", "receivedDate": "2026-10-01", "qtyToPick": 12, "qtyPicked": 12, "status": "Done" },
    { "id": 902, "seq": 2, "locationCode": "C-N", "description": "Cola 12 oz can", "unitUpc": "012345678905", "receivedDate": "2026-10-15", "qtyToPick": 12, "qtyPicked": null, "status": "Open" }
  ]
}
```

**Confirm stop request body:**
```json
{ "locationCode": "C-N", "qtyPicked": 10, "shortReason": "Location empty" }
```

**Confirm stop response** (`200`): the updated stop, any new stop added by FR-008, and the next `currentStopId`.

**Finish response** (`200`):
```json
{ "id": 42, "status": "Picked", "stagingLane": "Lane R1", "shortLines": 1 }
```

---

## Screen Requirements

UI images: [docs/ui/feature-9/](../docs/ui/feature-9/) (Pick Queue, Pick Stop, Pick List)

### [View: Pick Queue] — route name `pick-queue`, path `/picking` (picker, manager)
*   Big primary button: **Get Next Order** (`oc-cta`) → bin dialog → `pick-stop`
*   If I already have an order: **Continue Order #{id}** instead
*   Read-only table **Waiting** in priority order: **Order #**, **Store**, **Route**, **Departs**, **Lines**
*   Table **In Progress**: **Order #**, **Picker**, **Started**; manager row action **Release**
*   Pickers cannot choose an order from the table (directed picking).

### [Dialog: Bin Number]
*   Field **Tote / Bin Number** (required); actions **Start**, **Cancel**

### [View: Pick Stop] — route name `pick-stop`, path `/picking/:orderId` (picker, manager)
*   Designed for a tablet, one stop at a time
*   Header: **Order #{id} — {storeName}** · **Bin {binNumber}** · progress **"Stop {n} of {total}"**
*   Big location banner: **GO TO B-N**
*   Item card: description, unit UPC, received date, **Pick {qty}**
*   Fields: **Location** (type or scan), **Qty picked** (defaults to the stop's quantity)
*   If qty < stop qty: **Short reason** select (**Location empty**, **Damaged**, **Other**)
*   Actions: **Confirm** (`oc-cta`), **View full list** (opens `pick-list` read only)
*   After the last stop: **Finish Picking** → result card **"Stage in Lane R1"** with short lines listed

### [View: Pick List] — route name `pick-list`, path `/picking/:orderId/list` (read only)
*   Table in walking order: **Seq**, **Location**, **Item**, **UPC**, **Received**, **To Pick**, **Picked**, **Short**, status (green check / **No stock** chip)

---

## Key Entities

- **Customer Order**: assigned to one picker while `Picking` (Feature 8).
- **Pick Stop**: one location visit — an order line, a stock lot, quantity to pick, quantity picked, short reason.
- **Stock Lot**: units at a location with a received date (Feature 7).
- **Staging Lane**: the floor area for a route's picked orders (one per route).

---

## Data Model Requirements

### `pick_stops` table (replaces draft `pick_list_lines`)
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `orderLineId` | INTEGER FK | Required |
| `stockLotId` | INTEGER FK | Nullable (null = **No stock**) |
| `locationId` | INTEGER FK | Copied from the lot |
| `seq` | INTEGER | Walking order within the order |
| `receivedDate` | DATEONLY | Copied from the lot |
| `qtyToPick` | INTEGER | ≥ 0 |
| `qtyPicked` | INTEGER | Null until confirmed; ≤ `qtyToPick` |
| `shortReason` | ENUM | Nullable: Location empty, Damaged, Other |
| `status` | ENUM | Open, Done |
| `pickedBy` / `pickedAt` | INTEGER FK / DATE | Set on confirm |

### Changes to `customer_orders` (Feature 8)
| Field | Type | Rules |
|---|---|---|
| `binNumber` | STRING(10) | Required when status becomes Picking |
| `assignedTo` | INTEGER FK | The picker; nullable |
| `startedAt` / `finishedAt` | DATE | Nullable |

### Associations
*   `CustomerOrderLine hasMany PickStop`; `PickStop belongsTo StockLot` and `Location`; `CustomerOrder belongsTo User` (as `picker`)

---

## Acceptance Criteria (Gherkin)

### US-9.1 — Get my next order

#### Scenario: Earliest truck is picked first
*   **Given** a `New` order for `Route 2` (departs 09:00) placed yesterday
*   **And** a `New` order for `Route 1` (departs 07:30) placed today
*   **When** I press **Get Next Order**
*   **Then** I am assigned the `Route 1` order

#### Scenario: Two pickers never get the same order
*   **Given** one `New` order is waiting
*   **When** two pickers press **Get Next Order** at the same time
*   **Then** one picker gets the order
*   **And** the other sees "No orders waiting. Check back soon."

#### Scenario: Picker with an open order gets it back
*   **Given** I have order 42 in `Picking`
*   **When** I press **Get Next Order**
*   **Then** I am returned to order 42

### US-9.2 — Follow a pick path

#### Scenario: Pick list is in walking order
*   **Given** an order has items in `C-S`, `B-N`, and `C-N`
*   **When** the pick list is built
*   **Then** the stops are in the order `B-N`, `C-N`, `C-S`

#### Scenario: Oldest stock is picked first
*   **Given** an item has a lot received `2026-10-01` in `D-N` and a lot received `2026-10-15` in `B-N`
*   **And** an order asks for fewer units than the older lot holds
*   **When** the pick list is built
*   **Then** the stop takes the units from the `2026-10-01` lot in `D-N`

#### Scenario: Bin number is required
*   **Given** I was assigned a `New` order
*   **When** I start picking without a bin number
*   **Then** the API returns `400` with `{ "message": "Bin number is required." }`

### US-9.3 — Confirm each pick

#### Scenario: Picker confirms a stop
*   **Given** the current stop is `B-N`, pick 12
*   **When** I confirm location `B-N` and 12 picked
*   **Then** the lot and quantity on hand decrease by 12
*   **And** the next stop is shown

#### Scenario: Wrong location is refused
*   **Given** the current stop is `B-N`
*   **When** I confirm location `B-S`
*   **Then** the API returns `400` with `{ "message": "Wrong location. Go to B-N." }`

#### Scenario: A pick can trigger a supplier reorder
*   **Given** an item has a minimum of 50 and 55 on hand with none on order
*   **When** I confirm picking 12 of it
*   **Then** a supplier order line is created for that item (Feature 5)

### US-9.4 — Handle an empty location

#### Scenario: Short pick sends me to the next lot
*   **Given** the stop is `B-N`, pick 12, and another lot of the item has 30 units in `E-S`
*   **When** I confirm 4 picked with reason **Location empty**
*   **Then** a new stop for 8 units in `E-S` is added to my path

#### Scenario: Short pick with no other stock
*   **Given** no other lot has the item
*   **When** I confirm 4 of 12 picked with reason **Location empty**
*   **Then** the order line shows 8 short

### US-9.5 — Finish and stage the order

#### Scenario: Finish shows the staging lane
*   **Given** every stop for an order on `Route 1` is confirmed
*   **When** I click **Finish Picking**
*   **Then** the order status is `Picked`
*   **And** I see "Stage in Lane R1"

#### Scenario: Cannot finish with unconfirmed stops
*   **Given** one stop has not been confirmed
*   **When** I finish picking
*   **Then** the API returns `400` with `{ "message": "Confirm every stop before finishing." }`

---

## Definition of Done

*   [ ] Backend and frontend implemented per this spec (**FR-001 – FR-012** satisfied)
*   [ ] **Success Criteria (SC-001 – SC-006)** met
*   [ ] `pickingService.nextOrder` uses `SELECT … FOR UPDATE SKIP LOCKED` (or equivalent) with a concurrency test
*   [ ] Each confirmed stop updates lot, item, and order line in one transaction and calls `checkReorder`
*   [ ] All Gherkin scenarios have tests, and `npm test` passes
*   [ ] `features/reference/api.md`, `data-model.md`, and `behavior.md` updated
*   [ ] Merged to `dev` through a pull request

---

## Out of Scope

*   Batch or wave picking (several orders in one walk)
*   Handheld scanner hardware integration (codes are typed or tapped)
*   Picker performance reports
*   Loading the truck — see [Feature 10 — Shipping](feature-10-shipping.md)
