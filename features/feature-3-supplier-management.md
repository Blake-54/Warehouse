# Feature: Supplier Management

**Feature ID:** 3
**Branch pattern:** `feature/3-supplier-management`
**Status:** Draft
**Created:** 2026-09-29
**Updated:** 2026-12-01 (design final — adds our company account number at each supplier)
**Input:** Office workers keep supplier contact information and our company's account number at each supplier so orders go to the right place and the supplier can match them to our account
**Depends on:** [Feature 1 — User Login and Roles](feature-1-user-login.md)

---

## User Stories

### US-3.1: Add and edit suppliers
**As a** office worker  
**I want to** add, edit, and delete suppliers  
**So that** I know who we buy from

**Priority:** P1  
**Independent test:** Create a supplier and see it in the list  
**Acceptance scenarios:** see ### US-3.1 under Acceptance Criteria

### US-3.2: Protect suppliers with open orders
**As a** office worker  
**I want to** be stopped from deleting a supplier that has open orders  
**So that** order history stays correct

**Priority:** P2  
**Independent test:** Deleting a supplier with an open order is refused  
**Acceptance scenarios:** see ### US-3.2 under Acceptance Criteria

### US-3.3: Keep our account number at each supplier
**As an** office worker  
**I want to** record the account number each supplier has given our company  
**So that** every order we send shows it and the supplier bills the right account

**Priority:** P1  
**Independent test:** Saving a supplier with an account number shows it in the list and on its supplier orders  
**Acceptance scenarios:** see ### US-3.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: Each supplier MUST have a name.
- **FR-002**: A supplier MUST store an address and fax number.
- **FR-003**: Supplier names MUST be unique (case-insensitive).
- **FR-004**: A supplier with open orders MUST NOT be deleted.
- **FR-005**: Only Office Workers and Managers MUST be able to change suppliers.
- **FR-006**: A supplier that still has items assigned MUST NOT be deleted.
- **FR-007**: Each supplier MUST store our **company account number** at that supplier (the customer number the supplier assigned to our warehouse), 1–30 letters, digits, or dashes.
- **FR-008**: The company account number MUST be shown in the supplier list and copied onto every supplier order when it is created ([Feature 5](feature-5-supplier-ordering.md) FR-006); changing it later MUST NOT change orders already created.

---

## Assumptions

- An **open** supplier order is one with status `Open` or `Partial` ([ADR-0007](../docs/adr/0007-order-status-state-machines.md)).
- Supplier orders are faxed or phoned in by the office from the printed order (Feature 5). The system does not send faxes.
- Address is a single text field (street, city, state, ZIP). A structured address is out of scope.
- The company account number is assigned by the supplier, so it is **not** unique across suppliers (two suppliers may happen to use the same number). It is required for new suppliers; suppliers created before this field existed show **Missing** until edited.

## Edge Cases

- Name empty or whitespace only → `400` with `{ "message": "Supplier name is required." }`.
- Name matches an existing supplier ignoring case and spaces (for example ` big fizz ` vs `Big Fizz`) → `400` with `{ "message": "Supplier name already in use." }`.
- Fax or address empty → `400` with `{ "message": "Address and fax are required." }`.
- Company account number empty → `400` with `{ "message": "Company account number is required." }`.
- Company account number longer than 30 characters or with characters other than letters, digits, and dashes → `400` with `{ "message": "Account number may use only letters, digits, and dashes (30 max)." }`.
- Account number changed while the supplier has an `Open` order → the open order keeps the old number; the office reprints after editing if needed.
- Deleting a supplier with an `Open` or `Partial` order → `409` with `{ "message": "Supplier has open orders." }`.
- Deleting a supplier that still has items → `409` with `{ "message": "Supplier has items assigned." }`.
- Deleting a supplier whose orders are all `Received` and that has no items → allowed. Historical orders keep the supplier's name in `supplierName` on the order (Feature 5).

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: **0** suppliers with open orders or assigned items can be deleted (checked by API tests).
- **SC-003**: An office worker can add a supplier in **≤ 1 minute** from the supplier list.
- **SC-004**: **100%** of suppliers created after this release have a company account number.

---

## Data Ownership & Isolation

Suppliers are shared warehouse data; access is controlled by **role**.

| Rule | Requirement |
|------|-------------|
| **Read scope** | Office, Receiver, and Manager can list suppliers (Receiver needs names on supplier orders). |
| **Write scope** | Only Office and Manager can add, edit, or delete. |
| **Wrong role** | `403`. |
| **Not found** | `404` with `{ "message": "Supplier with id=<id> not found." }`. |
| **Implementation** | `requireRole("office", "manager")` on write routes; the delete checks run in the controller through a shared `hasOpenSupplierOrders(supplierId)` helper that Feature 5 also uses. |

---

## API Requirements

| Method | Endpoint | Auth | Roles | Purpose |
|--------|----------|------|-------|---------|
| `GET` | `/api/suppliers` | Yes | office, receiver, manager | List suppliers sorted by name |
| `GET` | `/api/suppliers/:id` | Yes | office, receiver, manager | One supplier |
| `POST` | `/api/suppliers` | Yes | office, manager | Add a supplier |
| `PUT` | `/api/suppliers/:id` | Yes | office, manager | Edit a supplier |
| `DELETE` | `/api/suppliers/:id` | Yes | office, manager | Delete a supplier with no open orders and no items |

**Create / edit request body:**
```json
{
  "name": "Big Fizz Bottling",
  "address": "100 Industrial Rd, Tulsa, OK 74107",
  "phone": "918-555-0100",
  "fax": "918-555-0101",
  "accountNumber": "WH-88231"
}
```

**Supplier response** (`200` / `201`):
```json
{ "id": 3, "name": "Big Fizz Bottling", "address": "100 Industrial Rd, Tulsa, OK 74107", "phone": "918-555-0100", "fax": "918-555-0101", "accountNumber": "WH-88231" }
```

**Errors:**

| Case | Status | Message |
|------|--------|---------|
| Missing name | `400` | `Supplier name is required.` |
| Duplicate name | `400` | `Supplier name already in use.` |
| Missing address or fax | `400` | `Address and fax are required.` |
| Missing account number | `400` | `Company account number is required.` |
| Bad account number | `400` | `Account number may use only letters, digits, and dashes (30 max).` |
| Open orders | `409` | `Supplier has open orders.` |
| Items assigned | `409` | `Supplier has items assigned.` |

---

## Screen Requirements

UI images: [docs/ui/feature-3/](../docs/ui/feature-3/) (Supplier List, Supplier Dialog)

### [View: Suppliers] — route name `suppliers`, path `/suppliers`
*   Heading: **Suppliers**
*   Primary action: **+ New Supplier** (`oc-cta`)
*   `<v-data-table>` columns: **Name**, **Our Account #** (orange **Missing** chip when empty), **Phone**, **Fax**, **Address**, actions
*   Row actions: **Edit supplier**, **Delete supplier** (icon buttons with `aria-label`)
*   Empty state: **"No suppliers yet. Add your first supplier."**
*   Loading and error states as in Feature 2

### [Dialog: Supplier] — add and edit
*   Title: **New Supplier** or **Edit Supplier**
*   Fields: **Name**, **Our Account #** (hint: "The customer number this supplier gave our warehouse"), **Address**, **Phone**, **Fax**
*   Actions: **Save** (`oc-cta`), **Cancel**

### [Dialog: Delete Supplier]
*   Text: **"Delete {name}?"**
*   Actions: **Delete**, **Cancel**. A `409` message is shown in the dialog.

---

## Key Entities

- **Supplier**: a manufacturer the warehouse buys from, with our company account number at that supplier.
- **Item**: products a supplier provides (Feature 2).
- **Supplier Order**: orders placed with this supplier (Feature 5).

---

## Data Model Requirements

### `suppliers` table
| Field | Type | Rules |
|---|---|---|
| `id` | INTEGER PK | Auto-increment |
| `name` | STRING(100) | Required, unique (case-insensitive) |
| `address` | STRING(200) | Required |
| `phone` | STRING(20) | Optional |
| `fax` | STRING(20) | Required |
| `accountNumber` | STRING(30) | Our company account number at this supplier; required for new rows (nullable for old data); not unique |
| `createdAt` / `updatedAt` | DATE | Sequelize timestamps |

### Associations
*   `Supplier hasMany Item` (Feature 2)
*   `Supplier hasMany SupplierOrder` (Feature 5)

---

## Acceptance Criteria (Gherkin)

### US-3.1 — Add and edit suppliers

#### Scenario: Office worker adds a supplier
*   **Given** I am signed in as an office worker
*   **When** I add a supplier with a name, address, and fax number
*   **Then** the API returns `201`
*   **And** the supplier appears in the supplier list

#### Scenario: Duplicate supplier name is rejected
*   **Given** a supplier named `Big Fizz Bottling` exists
*   **When** I add a supplier named `big fizz bottling`
*   **Then** the API returns `400` with `{ "message": "Supplier name already in use." }`

#### Scenario: Office worker edits a supplier
*   **Given** a supplier exists with fax `918-555-0101`
*   **When** I change the fax to `918-555-0199` and save
*   **Then** the API returns `200`
*   **And** the supplier list shows the new fax number

### US-3.2 — Protect suppliers with open orders

#### Scenario: Supplier with open orders cannot be deleted
*   **Given** a supplier has an open supplier order
*   **When** I try to delete the supplier
*   **Then** the API returns `409` with `{ "message": "Supplier has open orders." }`

#### Scenario: Supplier with no orders or items can be deleted
*   **Given** a supplier has no items and no open orders
*   **When** I delete the supplier
*   **Then** the API returns `200`
*   **And** the supplier is no longer in the list

### US-3.3 — Keep our account number at each supplier

#### Scenario: Office worker saves our account number
*   **Given** I am adding supplier `Big Fizz Bottling`
*   **When** I enter account number `WH-88231` and save
*   **Then** the supplier list shows **Our Account #** `WH-88231`

#### Scenario: Account number is required
*   **Given** I am adding a supplier
*   **When** I leave **Our Account #** empty
*   **Then** the API returns `400` with `{ "message": "Company account number is required." }`

#### Scenario: Orders keep the account number they were created with
*   **Given** a supplier order was created when the account number was `WH-88231`
*   **When** I change the supplier's account number to `WH-90000`
*   **Then** that order still shows `WH-88231`

---

## Definition of Done

*   [ ] Backend and frontend implemented per this spec (**FR-001 – FR-008** satisfied)
*   [ ] **Success Criteria (SC-001 – SC-004)** met
*   [ ] All Gherkin scenarios have tests, and `npm test` passes
*   [ ] `features/reference/api.md` and `data-model.md` updated
*   [ ] Merged to `dev` through a pull request

---

## Out of Scope

*   Sending orders to suppliers by fax, email, or EDI from the system
*   Supplier price lists and contracts
*   Multiple contacts per supplier
*   Supplier performance reports (late or short deliveries)
