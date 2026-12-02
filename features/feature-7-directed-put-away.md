# Feature: Directed Put-Away

**Feature ID:** 7
**Branch pattern:** `feature/7-directed-put-away`
**Status:** Ready
**Created:** 2026-12-01
**Updated:** 2026-12-01 (design final — new feature; put-away was part of draft Feature 5)
**Input:** After a delivery is received, the system tells the stocker exactly where to shelve each item (directed put-away) instead of the stocker choosing a spot, so stock is kept together, near its home aisle, and never over a location's capacity
**Depends on:** [Feature 2 — Item Management](feature-2-item-management.md), [Feature 6 — Receiving](feature-6-receiving.md)
**Related:** [ADR-0008](../docs/adr/0008-inventory-stock-lots-fifo.md), [ADR-0009](../docs/adr/0009-directed-put-away-rules.md), [ADR-0012](../docs/adr/0012-receiving-and-put-away-as-separate-steps.md)

---

## User Stories

### US-7.1: See put-away work waiting at the dock
**As a** receiver (stocker)  
**I want to** see the list of received items waiting to be shelved, oldest first  
**So that** nothing sits on the dock

**Priority:** P1  
**Independent test:** A saved receipt's tasks appear in the Put-Away Queue with status Waiting  
**Acceptance scenarios:** see ### US-7.1 under Acceptance Criteria

### US-7.2: Be told where to put items
**As a** receiver (stocker)  
**I want to** have the system suggest the location for each item  
**So that** I don't waste time looking for space and the same item stays together

**Priority:** P1  
**Independent test:** Starting a task shows a suggested location that follows the put-away rules  
**Acceptance scenarios:** see ### US-7.2 under Acceptance Criteria

### US-7.3: Confirm the put-away
**As a** receiver (stocker)  
**I want to** confirm the location and cases I actually shelved  
**So that** inventory shows exactly where stock is

**Priority:** P1  
**Independent test:** Confirming creates a stock lot at that location and increases quantity on hand  
**Acceptance scenarios:** see ### US-7.3 under Acceptance Criteria

### US-7.4: Override a suggested location
**As a** receiver (stocker)  
**I want to** choose a different location when the suggested one is blocked or full, with a reason  
**So that** I can keep working and the manager can see why

**Priority:** P2  
**Independent test:** An override saves the chosen location and the reason  
**Acceptance scenarios:** see ### US-7.4 under Acceptance Criteria

### US-7.5: Maintain locations
**As a** manager  
**I want to** set each location's capacity in cases and each item's home aisle  
**So that** the put-away suggestions are realistic

**Priority:** P2  
**Independent test:** Changing a location's capacity changes the next suggestion  
**Acceptance scenarios:** see ### US-7.5 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: The warehouse MUST have one **location** per aisle (A–T) and side (North, South), coded `{aisle}-{N|S}` (for example `C-N`), each with a capacity in cases and an active flag.
- **FR-002**: The system MUST suggest put-away locations using these rules **in order** ([ADR-0009](../docs/adr/0009-directed-put-away-rules.md)):
    1. an active location that already holds the same item and has free space;
    2. the item's **home aisle** (North side, then South side) if it has free space;
    3. the active location with free space nearest to the home aisle (by aisle letter distance; ties → North first); items with no home aisle start from aisle A (the dock end).
- **FR-003**: Free space MUST equal capacity − cases already stored there (sum of each lot's units ÷ its item's units per case, rounded up).
- **FR-004**: When one location cannot hold all the cases, the suggestion MUST split the task into stops across the next locations by the same rules.
- **FR-005**: Confirming a stop MUST require the location code and the cases placed; the code MUST match the suggested location unless an override reason is given.
- **FR-006**: Confirming a stop MUST, in one transaction: create a stock lot (item, location, units, received date = receipt date), increase `qtyOnHand`, and decrease `qtyOnOrder` by the same units (never below 0).
- **FR-007**: A task MUST become `Done` only when all its cases are placed; cases placed on a task MUST NOT exceed the cases on it.
- **FR-008**: An override MUST record the chosen location and one reason: **Location full**, **Location blocked**, **Damaged rack**, or **Other** (with a note).
- **FR-009**: Only Receivers and Managers MUST be able to do put-away; only Managers MUST be able to change location capacity and item home aisles.

---

## Assumptions

- A location is an aisle side (40 locations). Bays and shelf levels are out of scope; capacity is set per aisle side.
- Suggestions are calculated when the stocker **starts** a task, not when the receipt is saved, so they use current space.
- Two stockers may get the same suggestion at the same time; capacity is checked again on confirm, and if the location is now full the API returns the next suggestion.
- The received date on the new lot is the receipt date, so FIFO picking ([Feature 9](feature-9-directed-picking.md)) uses when the stock arrived, not when it was shelved.
- Stock on the dock (task not `Done`) is still counted in `qtyOnOrder`, so it is never reordered twice ([ADR-0012](../docs/adr/0012-receiving-and-put-away-as-separate-steps.md)).

## Edge Cases

- No active location has any free space → suggestion is **"No space — see manager"**; the task stays `Waiting`; the manager can raise a capacity or override to any location.
- Cases confirmed are fewer than the stop's cases → the rest stays on the task and a new suggestion is made for the remaining cases.
- Cases confirmed more than the task's remaining cases → `400` with `{ "message": "Cases placed cannot be more than cases waiting." }`.
- Location code typed does not match and no override reason → `400` with `{ "message": "Scanned location does not match. Choose an override reason." }`.
- Location code that does not exist or is inactive → `400` with `{ "message": "Location must be an active aisle A–T and side N or S." }`.
- Suggested location became full between start and confirm → `409` with `{ "message": "Location is now full.", "nextSuggestion": { "code": "D-N", "freeCases": 20 } }`.
- Manager lowers capacity below what is already stored → allowed; the location shows **Over capacity** and gets no new suggestions until space is freed.
- Deactivating a location that still has stock → `409` with `{ "message": "Location still has stock." }`.

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: **100%** of suggestions follow the FR-002 rule order (API tests with seeded locations cover each rule).
- **SC-003**: **0** suggestions put a location over capacity.
- **SC-004**: After every confirmation, `qtyOnHand` = sum of the item's stock lots (checked in tests).
- **SC-005**: Dock-to-stock time (receipt saved → task `Done`) is **≤ 4 hours** for 95% of tasks (shown on the queue as task age).
- **SC-006**: Overrides are **≤ 10%** of confirmed stops in user testing (a higher rate means capacities need fixing).

---

## Data Ownership & Isolation

| Rule | Requirement |
|------|-------------|
| **Read scope** | Receiver, Office, and Manager see the Put-Away Queue; everyone on staff can read locations. |
| **Write scope** | Receiver and Manager start and confirm tasks; Manager edits locations and home aisles. |
| **Audit** | Each confirmed stop stores `placedBy = req.user.id`, `placedAt`, suggested location, actual location, and override reason. |
| **Wrong role** | `403`. |
| **Not found** | `404` with `{ "message": "Put-away task with id=<id> not found." }`. |
| **Consistency** | Each confirmation (stop, stock lot, item quantities, task status) is one transaction with a row lock on the location to re-check capacity. |
| **Implementation** | `app/services/putAwayService.js` exports `createTasks`, `suggest(taskId, t)`, and `confirm(taskId, stop, user, t)`; it calls `inventoryService.addLot`. |

---

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|--------|----------|------|-------|---------|
| `GET` | `/api/put-away-tasks?status=` | Yes | receiver, office, manager | Queue, oldest first (default `Waiting` + `In Progress`) |
| `POST` | `/api/put-away-tasks/:id/start` | Yes | receiver, manager | Assign to me, status → `In Progress`, return suggested stops |
| `GET` | `/api/put-away-tasks/:id` | Yes | receiver, office, manager | Task with remaining cases and current suggestion |
| `POST` | `/api/put-away-tasks/:id/confirm` | Yes | receiver, manager | Confirm cases placed at a location |
| `GET` | `/api/locations` | Yes | staff | Locations with capacity, cases stored, free space |
| `PUT` | `/api/locations/:id` | Yes | manager | Change capacity or active flag |
| `PUT` | `/api/items/:id/home-aisle` | Yes | manager | Set an item's home aisle (A–T or null) |

**Start response** (`200`):
```json
{
  "id": 210,
  "itemId": 11,
  "description": "Cola 12 oz can",
  "caseUpc": "10012345678902",
  "casesWaiting": 8,
  "status": "In Progress",
  "suggestedStops": [
    { "locationCode": "C-N", "cases": 5, "rule": "Same item" },
    { "locationCode": "C-S", "cases": 3, "rule": "Home aisle" }
  ]
}
```

**Confirm request body:**
```json
{ "locationCode": "C-N", "cases": 5, "overrideReason": null, "overrideNote": null }
```

**Confirm response** (`200`): the task (with `casesWaiting` and next `suggestedStops`) and the new stock lot:
```json
{ "task": { "id": 210, "casesWaiting": 3, "status": "In Progress" }, "stockLot": { "id": 140, "itemId": 11, "locationCode": "C-N", "qty": 120, "receivedDate": "2026-10-30" } }
```

**Errors:** see Edge Cases. All use `{ "message": "…" }`.

---

## Screen Requirements

UI images: [docs/ui/feature-7/](../docs/ui/feature-7/) (Put-Away Queue, Put-Away Task, Locations)

### [View: Put-Away Queue] — route name `put-away-queue`, path `/put-away` (receiver, manager)
*   Heading: **Put-Away**
*   Table, oldest first: **Received**, **Age** (orange when > 4 h), **Item**, **Cases**, **Supplier Order #**, **Status**, **Stocker**
*   Row action: **Start** (Waiting) or **Continue** (In Progress, mine) → `put-away-task`
*   Empty state: **"Dock is clear. Nothing waiting to be put away."**

### [View: Put-Away Task] — route name `put-away-task`, path `/put-away/:id` (receiver, manager)
*   Designed for a tablet: one large card per stop
*   Header: **{item}** · Case UPC · **{casesWaiting} cases waiting**
*   Big location banner: **GO TO C-N** with the rule in small text (**Same item**, **Home aisle**, or **Nearest space**) and free space (**"20 cases free"**)
*   Fields: **Location** (type or scan the code) and **Cases placed** (defaults to the stop's cases)
*   **Override** link → reason select (**Location full**, **Location blocked**, **Damaged rack**, **Other**) and a note
*   Actions: **Confirm** (`oc-cta`), **Back to queue**
*   After the last stop: snackbar **"Put-away complete."** and return to the queue

### [View: Locations] — route name `locations`, path `/locations` (manager)
*   Grid of 20 aisles × 2 sides; each cell shows code, **stored / capacity** cases, and a fill bar (red when over capacity, grey when inactive)
*   Clicking a cell opens **Edit Location** (fields **Capacity (cases)**, **Active**)

---

## Key Entities

- **Location**: an aisle side in the warehouse with a capacity in cases.
- **Put-Away Task**: good cases from one receipt line waiting to be shelved.
- **Put-Away Stop**: one confirmed placement (location + cases) for a task, with the suggested location and any override.
- **Stock Lot**: units of an item at one location with a received date ([ADR-0008](../docs/adr/0008-inventory-stock-lots-fifo.md)).
- **Item**: gains a home aisle (Feature 2).

---

## Data Model Requirements

### `locations` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `code` | STRING(5) | Unique, e.g. `C-N` |
| `aisle` | CHAR(1) | A through T |
| `side` | ENUM | North, South |
| `capacityCases` | INTEGER | Required, ≥ 0; seed default 60 |
| `active` | BOOLEAN | Default true |

### `put_away_tasks` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `receiptLineId` | INTEGER FK | Required, unique |
| `itemId` | INTEGER FK | Required |
| `cases` | INTEGER | > 0 (good cases received) |
| `casesPlaced` | INTEGER | Default 0; ≤ `cases` |
| `status` | ENUM | Waiting, In Progress, Done |
| `assignedTo` | INTEGER FK | Nullable; set on start |
| `createdAt` / `updatedAt` | DATE | Timestamps |

### `put_away_stops` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `taskId` | INTEGER FK | Required |
| `suggestedLocationId` | INTEGER FK | Nullable |
| `locationId` | INTEGER FK | Required (actual) |
| `cases` | INTEGER | > 0 |
| `overrideReason` | ENUM | Nullable: Location full, Location blocked, Damaged rack, Other |
| `overrideNote` | STRING(200) | Nullable |
| `stockLotId` | INTEGER FK | Required |
| `placedBy` / `placedAt` | INTEGER FK / DATE | Required |

### Changes to other tables
*   `stock_lots`: replace `aisle` + `side` with `locationId` (FK to `locations`); add `putAwayStopId` (nullable; null for manager adjustments).
*   `items`: add `homeAisle` CHAR(1), nullable.

### Associations
*   `ReceiptLine hasOne PutAwayTask`; `PutAwayTask hasMany PutAwayStop`; `PutAwayStop belongsTo Location` (actual and suggested) and `StockLot`
*   `Location hasMany StockLot`; `Item hasMany StockLot`

---

## Acceptance Criteria (Gherkin)

### US-7.1 — See put-away work waiting at the dock

#### Scenario: Received items appear in the queue
*   **Given** a receipt was saved with 8 good cases of `Cola 12 oz can`
*   **When** I open Put-Away
*   **Then** I see a `Waiting` task for 8 cases of `Cola 12 oz can`

### US-7.2 — Be told where to put items

#### Scenario: Same item location is suggested first
*   **Given** `Cola 12 oz can` already has stock in `C-N` with 20 cases free
*   **And** its home aisle is `F`
*   **When** I start a task for 8 cases
*   **Then** the suggestion is `C-N` for 8 cases with rule "Same item"

#### Scenario: Home aisle is suggested when the item is not stored anywhere
*   **Given** `Lemon-Lime 20 oz` has no stock and home aisle `B`
*   **And** `B-N` has 10 cases free
*   **When** I start a task for 6 cases
*   **Then** the suggestion is `B-N` for 6 cases with rule "Home aisle"

#### Scenario: Task is split when one location is too small
*   **Given** the best location has 5 cases free and the next has 20 cases free
*   **When** I start a task for 8 cases
*   **Then** the suggested stops are 5 cases and 3 cases in those two locations

#### Scenario: Nearest space when home aisle is full
*   **Given** an item has home aisle `D` and both `D-N` and `D-S` are full
*   **And** `E-N` and `B-N` both have space
*   **When** I start a task for that item
*   **Then** the suggestion is `E-N`

### US-7.3 — Confirm the put-away

#### Scenario: Confirming moves stock from on order to on hand
*   **Given** an item has 30 on hand and 192 on order
*   **And** a task for 8 cases of 24 units
*   **When** I confirm 8 cases at the suggested location
*   **Then** the item has 222 on hand and 0 on order
*   **And** a stock lot of 192 units is saved at that location with the receipt date
*   **And** the task status is `Done`

#### Scenario: Wrong location without a reason is refused
*   **Given** the suggestion is `C-N`
*   **When** I confirm at `D-S` with no override reason
*   **Then** the API returns `400` with `{ "message": "Scanned location does not match. Choose an override reason." }`

### US-7.4 — Override a suggested location

#### Scenario: Stocker overrides a blocked location
*   **Given** the suggestion is `C-N`
*   **When** I confirm at `D-S` with reason **Location blocked**
*   **Then** the stop is saved at `D-S`
*   **And** the stop records suggested `C-N` and reason **Location blocked**

### US-7.5 — Maintain locations

#### Scenario: Manager changes capacity
*   **Given** I am signed in as a manager
*   **When** I set `C-N` capacity to 40 cases
*   **Then** the next suggestion uses 40 cases as the capacity of `C-N`

#### Scenario: Receiver cannot change capacity
*   **Given** I am signed in as a receiver
*   **When** I send `PUT /api/locations/3`
*   **Then** the API returns `403`

---

## Definition of Done

*   [ ] Backend and frontend implemented per this spec (**FR-001 – FR-009** satisfied)
*   [ ] **Success Criteria (SC-001 – SC-006)** met
*   [ ] Seed script creates the 40 locations (A–T × North/South) with capacity 60
*   [ ] `putAwayService.suggest` has unit tests for each rule in [ADR-0009](../docs/adr/0009-directed-put-away-rules.md)
*   [ ] Confirm runs in one transaction with a location row lock (concurrency test)
*   [ ] All Gherkin scenarios have tests, and `npm test` passes
*   [ ] `features/reference/api.md`, `data-model.md`, and `behavior.md` updated
*   [ ] Merged to `dev` through a pull request

---

## Out of Scope

*   Bays, shelf levels, and pallet positions inside an aisle side
*   Moving stock between locations after put-away (replenishment moves)
*   Cycle counting by location
*   Handheld barcode scanners (location codes are typed or tapped)
*   Slotting optimization by item velocity (home aisle is set by hand)
