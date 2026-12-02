# Feature: Receiving

**Feature ID:** 6
**Branch pattern:** `feature/6-receiving`
**Status:** Ready
**Created:** 2026-09-29
**Updated:** 2026-12-01 (design final — split from the draft "Supplier Ordering and Receiving")
**Input:** Receivers check each supplier delivery at the dock against the supplier order, record shortages, overages, and damage, and hand the good cases to put-away
**Depends on:** [Feature 5 — Supplier Ordering](feature-5-supplier-ordering.md)
**Related:** [ADR-0007](../docs/adr/0007-order-status-state-machines.md), [ADR-0012](../docs/adr/0012-receiving-and-put-away-as-separate-steps.md)

---

## User Stories

### US-6.1: Find the order for a delivery
**As a** receiver  
**I want to** find the supplier order for the truck at the dock by supplier name, order number, or our account number  
**So that** I check the delivery against the right order

**Priority:** P1  
**Independent test:** Searching the Receiving list by supplier shows its Sent and Partial orders only  
**Acceptance scenarios:** see ### US-6.1 under Acceptance Criteria

### US-6.2: Check a delivery against the order
**As a** receiver  
**I want to** count the cases that arrived for each line and compare them with what was ordered  
**So that** shortages and extras are caught before the driver leaves

**Priority:** P1  
**Independent test:** Receiving fewer cases than ordered shows a shortage and sets the order to Partial  
**Acceptance scenarios:** see ### US-6.2 under Acceptance Criteria

### US-6.3: Record damaged cases
**As a** receiver  
**I want to** record cases that arrived damaged and refuse them  
**So that** damaged stock is not put away or counted

**Priority:** P2  
**Independent test:** Damaged cases are saved on the receipt but create no put-away task  
**Acceptance scenarios:** see ### US-6.3 under Acceptance Criteria

### US-6.4: Hand off to put-away
**As a** receiver  
**I want to** have every good case on the receipt turned into put-away work  
**So that** nothing received is left sitting on the dock

**Priority:** P1  
**Independent test:** Saving a receipt creates put-away tasks for all good cases  
**Acceptance scenarios:** see ### US-6.4 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: Only supplier orders with status `Sent` or `Partial` MUST be receivable.
- **FR-002**: The Receiving list MUST be searchable by supplier name, order number, and company account number.
- **FR-003**: For each line, receiving MUST show cases ordered, cases already received, cases received now, and the difference (**"{n} cases short"** or **"{n} cases over"**).
- **FR-004**: The receiver MUST be able to enter **good cases** and **damaged cases** for each line; damaged cases MUST NOT add to `casesReceived` and MUST NOT create put-away tasks.
- **FR-005**: Saving a receipt MUST add the good cases to each line's `casesReceived` and set the order status to `Partial` (some lines short) or `Received` (every line complete), per [ADR-0007](../docs/adr/0007-order-status-state-machines.md).
- **FR-006**: Saving a receipt MUST create one **put-away task** per line with good cases > 0, holding those cases at the **receiving dock** ([Feature 7](feature-7-directed-put-away.md)).
- **FR-007**: Receiving MUST NOT change `qtyOnHand` or `qtyOnOrder`; those change when the cases are put away ([ADR-0012](../docs/adr/0012-receiving-and-put-away-as-separate-steps.md)).
- **FR-008**: Each receipt MUST record the receiver, the date and time, and an optional delivery note (driver name or bill of lading number).
- **FR-009**: Only Receivers and Managers MUST be able to record receipts.

---

## Assumptions

- One truck delivers one supplier order. A delivery that covers two orders is received as two receipts.
- Units received = good cases × the item's `unitsPerCase`.
- An overage is accepted and put away; the office settles it with the supplier outside the system.
- Damaged cases go back on the supplier's truck; the system only records how many.
- Items that are not on the order at all are refused at the dock and are not entered.

## Edge Cases

- More cases arrive than were ordered (overage) → accepted; the screen shows **"2 cases over"**; put-away task covers all good cases.
- A second delivery for a `Partial` order → `casesReceived` adds up; the status becomes `Received` when every line is complete.
- Good cases 0 and damaged cases 0 on every line → `400` with `{ "message": "Enter at least one case received." }`.
- Negative or non-whole case counts → `400` with `{ "message": "Cases must be whole numbers 0 or more." }`.
- Receiving against an `Open` (not sent), `Received`, or `Closed` order → `400` with `{ "message": "Order is not open for receiving." }`.
- Two receivers save receipts for the same order at the same time → the second save re-reads the line totals inside its transaction; both receipts are kept and totals stay correct.
- A line whose item was deleted cannot happen (items with open orders cannot be deleted, Feature 2).

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: **100%** of good cases on a saved receipt have a matching put-away task (checked in tests).
- **SC-003**: **0** changes to `qtyOnHand` or `qtyOnOrder` from receiving alone (checked in tests).
- **SC-004**: A receiver can check in a 10-line delivery in **≤ 5 minutes** on a tablet.

---

## Data Ownership & Isolation

| Rule | Requirement |
|------|-------------|
| **Read scope** | Receiver, Office, and Manager can view receipts. |
| **Write scope** | Receiver and Manager record receipts. |
| **Audit** | `receivedBy = req.user.id`; `receivedAt` from the server clock. |
| **Wrong role** | `403`. |
| **Not found** | `404` with `{ "message": "Supplier order with id=<id> not found." }`. |
| **Consistency** | The receipt, its lines, the order line totals, the order status, and the put-away tasks are saved in **one transaction**. |
| **Implementation** | `app/services/receivingService.js` exports `recordReceipt(orderId, lines, user, t)` and calls `putAwayService.createTasks(...)` from Feature 7. |

---

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|--------|----------|------|-------|---------|
| `GET` | `/api/receiving?search=` | Yes | receiver, office, manager | `Sent` and `Partial` supplier orders matching the search |
| `GET` | `/api/supplier-orders/:id` | Yes | receiver, office, manager | Order with lines (from Feature 5) |
| `POST` | `/api/supplier-orders/:id/receipts` | Yes | receiver, manager | Record a delivery |
| `GET` | `/api/supplier-orders/:id/receipts` | Yes | receiver, office, manager | Receipt history for an order |

**Receipt request body:**
```json
{
  "deliveryNote": "BOL 55102 — driver T. Nguyen",
  "lines": [
    { "lineId": 77, "goodCases": 8, "damagedCases": 1 },
    { "lineId": 78, "goodCases": 6, "damagedCases": 0 }
  ]
}
```

**Receipt response** (`201`):
```json
{
  "receipt": { "id": 19, "orderId": 31, "receivedBy": 4, "receivedAt": "2026-10-30T13:20:00.000Z", "deliveryNote": "BOL 55102 — driver T. Nguyen" },
  "order": { "id": 31, "status": "Partial", "lines": [ { "id": 77, "casesOrdered": 10, "casesReceived": 8, "casesShort": 2, "casesOver": 0 } ] },
  "putAwayTasks": [ { "id": 210, "itemId": 11, "cases": 8, "status": "Waiting" } ]
}
```

**Errors:**

| Case | Status | Message |
|------|--------|---------|
| Order not `Sent`/`Partial` | `400` | `Order is not open for receiving.` |
| Nothing entered | `400` | `Enter at least one case received.` |
| Bad case count | `400` | `Cases must be whole numbers 0 or more.` |

---

## Screen Requirements

UI images: [docs/ui/feature-6/](../docs/ui/feature-6/) (Receiving list, Receive Order)

### [View: Receiving] — route name `receiving`, path `/receiving` (receiver, manager)
*   Heading: **Receiving — Dock**
*   Search box: **Supplier, order #, or account #**
*   Table: **Order #**, **Supplier**, **Account #**, **Sent**, **Lines**, **Status**; row action **Receive** → `supplier-order-receive`
*   Empty state: **"No orders are waiting to be received."**

### [View: Receive Order] — route name `supplier-order-receive`, path `/supplier-orders/:id/receive`
*   Header: **Receive Order #{id} — {supplierName}**, **Account #{supplierAccountNumber}**, status chip
*   Field: **Delivery note** (optional)
*   Table, one row per line: **Item**, **Case UPC**, **Cases Ordered**, **Already Received**, **Good Cases** (number input), **Damaged** (number input), **Difference** (**"{n} cases short"** in orange or **"{n} cases over"** in blue)
*   Footer actions: **Save Receipt** (`oc-cta`), **Cancel**
*   After saving: snackbar **"Receipt saved. {n} put-away tasks created."** and a button **Go to Put-Away** → `put-away-queue` ([Feature 7](feature-7-directed-put-away.md))
*   Validation errors shown in a `<v-alert type="error">` with the API message.

---

## Key Entities

- **Receipt**: one delivery recorded against a supplier order (who, when, delivery note).
- **Receipt Line**: good and damaged cases for one order line in one delivery.
- **Supplier Order / Line**: what was ordered (Feature 5).
- **Put-Away Task**: good cases waiting at the dock to be shelved (Feature 7).

---

## Data Model Requirements

### `receipts` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `orderId` | INTEGER FK | Required; references `supplier_orders.id` |
| `receivedBy` | INTEGER FK | Required; `req.user.id` |
| `receivedAt` | DATE | Server clock |
| `deliveryNote` | STRING(200) | Optional |

### `receipt_lines` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `receiptId` | INTEGER FK | Required; cascade delete |
| `orderLineId` | INTEGER FK | Required; references `supplier_order_lines.id` |
| `goodCases` | INTEGER | ≥ 0 |
| `damagedCases` | INTEGER | ≥ 0 |

### Changes to `supplier_order_lines` (Feature 5)
*   `casesReceived` is increased by `goodCases` on each receipt.

### Associations
*   `SupplierOrder hasMany Receipt`; `Receipt hasMany ReceiptLine`; `ReceiptLine belongsTo SupplierOrderLine`; `ReceiptLine hasOne PutAwayTask` (Feature 7)

---

## Acceptance Criteria (Gherkin)

### US-6.1 — Find the order for a delivery

#### Scenario: Receiver searches by account number
*   **Given** a `Sent` order for `Big Fizz Bottling` with account number `WH-88231`
*   **When** I search Receiving for `WH-88231`
*   **Then** I see that order

#### Scenario: Unsent orders are not on the dock list
*   **Given** an `Open` order that has not been sent
*   **When** I open Receiving
*   **Then** the order is not listed

### US-6.2 — Check a delivery against the order

#### Scenario: Delivery matches the order
*   **Given** a `Sent` supplier order with one line for 10 cases
*   **When** I receive 10 good cases
*   **Then** the order status is `Received`

#### Scenario: Delivery is short
*   **Given** a `Sent` supplier order with one line for 10 cases
*   **When** I receive 8 good cases
*   **Then** the screen shows "2 cases short"
*   **And** the order status is `Partial`

#### Scenario: Receiving does not change stock yet
*   **Given** an item has 30 on hand and 192 on order
*   **When** I receive 8 good cases of it
*   **Then** the item still has 30 on hand and 192 on order

#### Scenario: Picker cannot record a receipt
*   **Given** I am signed in as a picker
*   **When** I send `POST /api/supplier-orders/31/receipts`
*   **Then** the API returns `403`

### US-6.3 — Record damaged cases

#### Scenario: Damaged cases are refused
*   **Given** a `Sent` order line for 10 cases
*   **When** I receive 9 good cases and 1 damaged case
*   **Then** the line shows 9 cases received
*   **And** the put-away task is for 9 cases

### US-6.4 — Hand off to put-away

#### Scenario: Saving a receipt creates put-away tasks
*   **Given** I receive good cases on 2 lines of an order
*   **When** I save the receipt
*   **Then** 2 put-away tasks with status `Waiting` are created

---

## Definition of Done

*   [ ] Backend and frontend implemented per this spec (**FR-001 – FR-009** satisfied)
*   [ ] **Success Criteria (SC-001 – SC-004)** met
*   [ ] Receipt + order totals + put-away tasks saved in one transaction (a forced-failure test proves nothing partial is saved)
*   [ ] All Gherkin scenarios have tests, and `npm test` passes
*   [ ] `features/reference/api.md`, `data-model.md`, and `behavior.md` updated
*   [ ] Merged to `dev` through a pull request

---

## Out of Scope

*   Choosing shelf locations — see [Feature 7 — Directed Put-Away](feature-7-directed-put-away.md)
*   Barcode scanning of case UPCs (typed or tapped in this release)
*   Returns to suppliers and vendor credit memos
*   Dock door scheduling and appointment booking
*   Receiving items that are not on any supplier order
