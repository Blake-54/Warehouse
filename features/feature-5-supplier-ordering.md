# Feature: Supplier Ordering (Automatic Reorder)

**Feature ID:** 5
**Branch pattern:** `feature/5-supplier-ordering`
**Status:** Ready
**Created:** 2026-09-29
**Updated:** 2026-12-01 (design final — split from the draft "Supplier Ordering and Receiving"; receiving is now [Feature 6](feature-6-receiving.md) and put-away is [Feature 7](feature-7-directed-put-away.md))
**Input:** The system orders more stock from the right supplier automatically when an item runs low, and the office sends the printed order (with our company account number) to the supplier
**Depends on:** [Feature 2 — Item Management](feature-2-item-management.md), [Feature 3 — Supplier Management](feature-3-supplier-management.md)
**Related:** [ADR-0006](../docs/adr/0006-automatic-reorder-policy.md), [ADR-0007](../docs/adr/0007-order-status-state-machines.md)

---

## User Stories

### US-5.1: Order automatically when stock is low
**As an** office worker  
**I want to** have the system create a supplier order automatically when an item drops below its minimum  
**So that** we do not run out of stock and nobody has to watch every item by hand

**Priority:** P1  
**Independent test:** Dropping below the minimum creates a supplier order line for that item's supplier  
**Acceptance scenarios:** see ### US-5.1 under Acceptance Criteria

### US-5.2: Review today's automatic orders
**As an** office worker  
**I want to** see which orders the system created and why  
**So that** I can check them before sending them to suppliers

**Priority:** P1  
**Independent test:** The Supplier Orders list shows automatic orders with the reason for each line  
**Acceptance scenarios:** see ### US-5.2 under Acceptance Criteria

### US-5.3: Send an order to the supplier
**As an** office worker  
**I want to** print a supplier order that shows our company account number at that supplier  
**So that** the supplier can match the order to our account when I fax or phone it in

**Priority:** P1  
**Independent test:** The printed order shows the supplier's account number for our company and the order is marked Sent  
**Acceptance scenarios:** see ### US-5.3 under Acceptance Criteria

### US-5.4: Close a short order
**As an** office worker  
**I want to** close a supplier order that will not be filled completely  
**So that** quantity on order is accurate and the item can be reordered

**Priority:** P2  
**Independent test:** Closing a Partial order releases the missing quantity from quantity on order  
**Acceptance scenarios:** see ### US-5.4 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: When an item's **inventory position** (quantity on hand + quantity on order) falls below its minimum, the system MUST create a supplier order line automatically.
- **FR-002**: An automatic order line MUST bring the inventory position up to the item's maximum, rounded **up** to whole cases.
- **FR-003**: The system MUST NOT create another automatic order line when the inventory position is already at or above the minimum.
- **FR-004**: Automatic lines for the same supplier on the same day MUST be grouped on one `Open` order for that supplier.
- **FR-005**: Each automatic line MUST store the reason it was created (`qtyOnHand`, `qtyOnOrder`, `minQty`, `maxQty` at the time of the check).
- **FR-006**: Every supplier order MUST copy the supplier's **company account number** (our account number at that supplier, [Feature 3](feature-3-supplier-management.md) FR-007) when it is created, and the printed order MUST show it.
- **FR-007**: An office worker MUST be able to mark an `Open` order **Sent**; the system records who sent it and when.
- **FR-008**: Supplier order status MUST follow [ADR-0007](../docs/adr/0007-order-status-state-machines.md): `Open → Sent → Partial → Received`, `Sent → Received`, and `Open/Sent/Partial → Closed`.
- **FR-009**: Closing an order MUST release the units not yet received from `qtyOnOrder` and then run the reorder check for those items.
- **FR-010**: Only Office Workers and Managers MUST be able to send or close an order; receivers can view orders.

---

## Assumptions

- The reorder check (`checkReorder`) runs whenever an item's inventory position goes **down**: after a recorded pick ([Feature 9](feature-9-directed-picking.md)), a manager adjustment ([Feature 2](feature-2-item-management.md)), or an order close (this feature). There is no nightly batch job.
- Items with no `minQty`/`maxQty` are never auto-ordered.
- New lines are only added to an order while it is `Open` (not yet sent). After the office sends an order, the next automatic line for that supplier starts a new `Open` order.
- The office faxes or phones the order using the **Print Order** view. The system does not send it electronically.
- Units on order stay in `qtyOnOrder` until they are **put away** ([Feature 7](feature-7-directed-put-away.md)), so received-but-not-shelved stock is never reordered twice.
- Inventory quantities are defined once in [ADR-0008](../docs/adr/0008-inventory-stock-lots-fifo.md).

## Edge Cases

- Reorder rounding: min 50, max 200, 30 on hand, nothing on order, 24 per case → need 170 units → **8 cases** (192 units); `qtyOnOrder` increases by 192.
- Item drops below minimum while its supplier has an `Open` order created today → the line is added to that order; if the item is already on it, the line's cases are recalculated (never two lines for one item).
- Item drops below minimum while its supplier's only order is `Sent` → a new `Open` order is created.
- Supplier has no company account number (old data) → the order is still created, and Print Order shows **"Account # missing — add it in Suppliers"** in orange.
- An item's supplier changes while it is on an open order → the open order stays with the original supplier.
- Sending an order with no lines → `400` with `{ "message": "Order has no lines." }`.
- Closing a `Received` or `Closed` order → `400` with `{ "message": "Only Open, Sent, or Partial orders can be closed." }`.
- `maxQty` ≤ `minQty` cannot happen (blocked by Feature 2 FR rules).

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: **0** duplicate automatic order lines are created when the inventory position is already at or above the minimum.
- **SC-003**: **100%** of printed supplier orders show the supplier's company account number, or the "Account # missing" warning.
- **SC-004**: An automatic order line is created in the **same transaction** as the stock decrease that caused it (no delay).
- **SC-005**: An office worker can review and send all of a day's automatic orders (up to 10 suppliers) in **≤ 10 minutes**.

---

## Data Ownership & Isolation

Supplier orders are shared warehouse data; access is controlled by **role**.

| Rule | Requirement |
|------|-------------|
| **Read scope** | Office, Receiver, and Manager can view supplier orders. |
| **Write scope** | Office and Manager send and close orders. Automatic orders and lines are created by the system, not by an endpoint. |
| **Audit** | Automatic orders store `automatic = true` and `createdBy = null`; `sentBy`/`sentAt` and `closedBy`/`closedAt` come from `req.user` and the server clock. |
| **Wrong role** | `403`. |
| **Not found** | `404` with `{ "message": "Supplier order with id=<id> not found." }`. |
| **Consistency** | The reorder check runs inside the caller's database transaction; if the stock change fails, no order line is saved. |
| **Implementation** | `app/services/reorderService.js` exports `checkReorder(itemId, transaction)`. Controllers never insert supplier order lines directly. |

---

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|--------|----------|------|-------|---------|
| `GET` | `/api/supplier-orders?status=` | Yes | office, receiver, manager | List orders, newest first; filter by status |
| `GET` | `/api/supplier-orders/:id` | Yes | office, receiver, manager | One order with supplier, account number, lines, and reorder reasons |
| `POST` | `/api/supplier-orders/:id/send` | Yes | office, manager | Mark an `Open` order `Sent` |
| `POST` | `/api/supplier-orders/:id/close` | Yes | office, manager | Close an `Open`, `Sent`, or `Partial` order |

**Supplier order response** (`200`):
```json
{
  "id": 31,
  "supplierId": 3,
  "supplierName": "Big Fizz Bottling",
  "supplierAccountNumber": "WH-88231",
  "orderDate": "2026-10-28",
  "status": "Sent",
  "automatic": true,
  "sentAt": "2026-10-28T15:10:00.000Z",
  "lines": [
    {
      "id": 77,
      "itemId": 11,
      "description": "Cola 12 oz can",
      "caseUpc": "10012345678902",
      "unitsPerCase": 24,
      "casesOrdered": 8,
      "casesReceived": 0,
      "reason": { "qtyOnHand": 30, "qtyOnOrder": 0, "minQty": 50, "maxQty": 200 }
    }
  ]
}
```

**Send / Close response** (`200`): the order with `status: "Sent"` or `status: "Closed"`.

**Errors:**

| Case | Status | Message |
|------|--------|---------|
| Send an order that is not `Open` | `400` | `Only Open orders can be sent.` |
| Send an order with no lines | `400` | `Order has no lines.` |
| Close a Received/Closed order | `400` | `Only Open, Sent, or Partial orders can be closed.` |

**Automatic ordering (no endpoint):** `checkReorder(itemId, t)` runs inside the same transaction as any decrease to the inventory position ([ADR-0006](../docs/adr/0006-automatic-reorder-policy.md)):

```text
position = qtyOnHand + qtyOnOrder
if minQty and maxQty are set and position < minQty:
    cases = ceil((maxQty - position) / unitsPerCase)
    order = today's Open automatic order for the item's supplier, or create one
            (copy supplierName and supplierAccountNumber)
    add or update the item's line; save reason
    qtyOnOrder += cases * unitsPerCase
```

---

## Screen Requirements

UI images: [docs/ui/feature-5/](../docs/ui/feature-5/) (Supplier Orders, Print Order)

### [View: Supplier Orders] — route name `supplier-orders`, path `/supplier-orders`
*   Heading: **Supplier Orders**
*   Status filter chips: **Open**, **Sent**, **Partial**, **Received**, **Closed**, **All** (default: Open + Sent + Partial)
*   `<v-data-table>` columns: **Order #**, **Supplier**, **Account #**, **Order Date**, **Lines**, **Status** (colored chip), **Auto** (icon when automatic), actions
*   Expanding a row shows its lines with **Item**, **Cases**, and **Why** ("30 on hand + 0 on order < min 50")
*   Row actions:
    *   **Print order** → `supplier-order-print`
    *   **Mark sent** (office, manager; only `Open`)
    *   **Receive** (receiver, manager; only `Sent`/`Partial`) → `supplier-order-receive` ([Feature 6](feature-6-receiving.md))
    *   **Close order** (office, manager; only `Open`/`Sent`/`Partial`) → confirm dialog
*   Empty state: **"No supplier orders. Orders are created automatically when items run low."**

### [View: Print Order] — route name `supplier-order-print`, path `/supplier-orders/:id/print`
*   Print-friendly page (no MenuBar when printed): warehouse name and address, **Supplier**, supplier address and fax, **Our Account #** (large, top right), **Order #**, **Date**
*   Table: **Item**, **Case UPC**, **Cases**
*   Actions: **Print** (calls `window.print()`), **Mark Sent**

### [Dialog: Close Order]
*   Text: **"Close order #{id}? Cases not yet received will be removed from quantity on order."**
*   Actions: **Close Order**, **Cancel**

---

## Key Entities

- **Supplier Order**: an order placed with one supplier; carries our company account number at that supplier.
- **Supplier Order Line**: an item and number of cases on a supplier order, with the reorder reason.
- **Item**: has the min/max reorder levels and units per case (Feature 2).
- **Supplier**: who the order goes to (Feature 3).

---

## Data Model Requirements

### `supplier_orders` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `supplierId` | INTEGER FK | Required, references `suppliers.id` |
| `supplierName` | STRING(100) | Copied from the supplier when the order is created (keeps history) |
| `supplierAccountNumber` | STRING(30) | Copied from `suppliers.accountNumber` when the order is created; nullable for old suppliers |
| `orderDate` | DATEONLY | Required |
| `status` | ENUM | Open, Sent, Partial, Received, Closed; default Open |
| `automatic` | BOOLEAN | True when created by the system |
| `sentBy` / `sentAt` | INTEGER FK / DATE | Nullable |
| `closedBy` / `closedAt` | INTEGER FK / DATE | Nullable |
| `createdAt` / `updatedAt` | DATE | Sequelize timestamps |

### `supplier_order_lines` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `orderId` | INTEGER FK | Required; references `supplier_orders.id`; cascade delete |
| `itemId` | INTEGER FK | Required; unique per order |
| `casesOrdered` | INTEGER | Required, > 0 |
| `casesReceived` | INTEGER | Default 0; running total (Feature 6) |
| `reasonOnHand` / `reasonOnOrder` / `reasonMin` / `reasonMax` | INTEGER | Snapshot of the values that triggered the line |

### Associations
*   `Supplier hasMany SupplierOrder`; `SupplierOrder hasMany SupplierOrderLine`; `SupplierOrderLine belongsTo Item`

---

## Acceptance Criteria (Gherkin)

### US-5.1 — Order automatically when stock is low

#### Scenario: Low stock triggers an automatic order
*   **Given** an item has a minimum of 50, a maximum of 200, 10 units per case, and 60 on hand with none on order
*   **When** the quantity on hand drops to 30
*   **Then** the system creates a supplier order line for 17 cases (170 units)
*   **And** the item's quantity on order increases by 170

#### Scenario: Automatic order rounds up to whole cases
*   **Given** an item has a minimum of 50, a maximum of 200, 24 units per case, and 30 on hand with none on order
*   **When** the system checks stock levels
*   **Then** the supplier order line is for 8 cases
*   **And** the item's quantity on order increases by 192

#### Scenario: No duplicate automatic order
*   **Given** an item is below its minimum on hand and already has 170 on order
*   **When** the system checks stock levels
*   **Then** no new supplier order line is created

#### Scenario: Lines for one supplier are grouped
*   **Given** two items from `Big Fizz Bottling` drop below their minimum on the same day
*   **When** the system checks stock levels
*   **Then** both lines are on the same `Open` order for `Big Fizz Bottling`

### US-5.2 — Review today's automatic orders

#### Scenario: Office worker sees why a line was ordered
*   **Given** an automatic line was created when the item had 30 on hand, 0 on order, and a minimum of 50
*   **When** I expand the order in Supplier Orders
*   **Then** I see "30 on hand + 0 on order < min 50"

### US-5.3 — Send an order to the supplier

#### Scenario: Printed order shows our account number
*   **Given** supplier `Big Fizz Bottling` has our account number `WH-88231`
*   **When** I open Print Order for its order
*   **Then** I see **Our Account #** `WH-88231`

#### Scenario: Office worker marks an order sent
*   **Given** an `Open` order with 2 lines
*   **When** I mark it sent
*   **Then** its status is `Sent`
*   **And** the order records me and the time it was sent

#### Scenario: New low-stock item after sending starts a new order
*   **Given** the only order for `Big Fizz Bottling` is `Sent`
*   **When** another `Big Fizz Bottling` item drops below its minimum
*   **Then** a new `Open` order is created for `Big Fizz Bottling`

### US-5.4 — Close a short order

#### Scenario: Office worker closes a partial order
*   **Given** a `Partial` order line has 10 cases ordered and 8 received, with 24 units per case
*   **When** I close the order
*   **Then** the order status is `Closed`
*   **And** the item's quantity on order decreases by 48

#### Scenario: Receiver cannot close an order
*   **Given** I am signed in as a receiver
*   **When** I send `POST /api/supplier-orders/31/close`
*   **Then** the API returns `403`

---

## Definition of Done

*   [ ] Backend and frontend implemented per this spec (**FR-001 – FR-010** satisfied)
*   [ ] **Success Criteria (SC-001 – SC-005)** met
*   [ ] `reorderService.checkReorder` is called by Features 2, 7, and 9 inside their transactions, with no direct supplier-order inserts in controllers
*   [ ] Print Order shows the company account number from the order snapshot, not the live supplier record
*   [ ] All Gherkin scenarios have tests, and `npm test` passes
*   [ ] `features/reference/api.md`, `data-model.md`, and `behavior.md` updated (status rules and reorder formula)
*   [ ] Merged to `dev` through a pull request

---

## Out of Scope

*   Manually created supplier orders (all orders are automatic in this release)
*   Sending orders to suppliers electronically (fax server, EDI, or email)
*   Supplier lead times and safety stock calculations (min/max are set by the manager in Feature 2)
*   Supplier invoices, costs, and payment matching
*   Receiving the delivery — see [Feature 6 — Receiving](feature-6-receiving.md)
