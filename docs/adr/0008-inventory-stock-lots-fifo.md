# ADR-0008: Inventory as stock lots at locations with FIFO picking

**Status:** Accepted  
**Date:** 2026-10-28 (updated 2026-12-01: lots now belong to a `locations` row)  
**Deciders:** Warehouse project team

## Context

The warehouse must rotate stock (oldest first) and tell stockers and pickers exactly where to go (aisle A–T, North or South side). The requirements review asked how quantity on hand, quantity on order, quantity picked, cases received, and stock lots relate, especially for partial receipts and stock split across locations. The final design adds directed put-away, which needs a capacity per location, so a location becomes its own table.

## Decision

**Stock lots are the source of truth for physical stock.** Each lot belongs to one **location** (`locations` table, one row per aisle side, code like `C-N`). The item's totals are kept in step with the lots in the same transaction.

| Quantity | Definition | Changed by |
|----------|------------|-----------|
| `stock_lots.qty` | Units of one item at one location, from one put-away stop or adjustment | Put-away (+), pick (−), adjustment (±) |
| `items.qtyOnHand` | **Always** = sum of the item's `stock_lots.qty` | The same transaction as any lot change |
| `items.qtyOnOrder` | Units ordered from suppliers and not yet **put away** or released | Reorder (+), put-away confirm (−, not below 0), close order (−) |
| `supplier_order_lines.casesReceived` | Running total of good cases delivered | Receipt (Feature 6) |
| `put_away_tasks.cases − casesPlaced` | Cases on the dock waiting for a location | Receipt (+), put-away confirm (−) |
| `customer_order_lines.qtyPicked` | Sum of `pick_stops.qtyPicked` for the line | Confirmed pick |

**Rules:**

1. **Put-away (Feature 7):** each confirmed stop creates a new lot with `qty = cases × unitsPerCase`, the location, and `receivedDate = receipt date`. One receipt line may be split across several lots. Location choice follows [ADR-0009](0009-directed-put-away-rules.md).
2. **Building a pick list (FIFO allocation, Feature 9):** for each order line, take lots with `qty > 0` ordered by `receivedDate` (oldest first), allocating until the ordered quantity is covered or lots run out. Any remainder is shown as a shortage right away.
3. **Walking order:** after allocation, sort the stops by **aisle (A→T), then side (North, South), then receivedDate**. FIFO decides *which* lots; location decides the *order*. See [ADR-0010](0010-directed-picking-rules.md).
4. **Confirming a pick:** subtract `qtyPicked` from the lot and from `qtyOnHand`, set `qtyPicked` on the stop and line, then run `checkReorder` ([ADR-0006](0006-automatic-reorder-policy.md)).
5. **No reservations:** placing an order does not hold stock; competing orders are resolved at pick time (short pick → next lot).
6. **Adjustments (Feature 2):** decreases remove units from the oldest lots first; increases create a new lot at the location the manager gives.
7. Lots at 0 are kept for history and hidden from allocation.

## Consequences

### Positive
- Answers "where is it?", "which one is oldest?", and "how full is C-N?" with simple queries.
- `qtyOnHand` can be checked against the lots in tests (Feature 7 SC-004, Feature 9 SC-004).
- Split put-away and partial receipts are handled naturally.

### Negative / tradeoffs
- Every stock change touches at least two tables, so transactions are required ([ADR-0003](0003-mysql-relational-database.md)).
- Without reservations, a customer can order stock that another order picks first.
- A location is a whole aisle side; finer slots (bays, shelves) need a future change to `locations`.

## Alternatives considered

| Option | Why not |
|--------|---------|
| Only `items.qtyOnHand`, no lots | Cannot do FIFO or tell pickers a location |
| `aisle` + `side` columns on each lot (draft design) | No place to store capacity or an active flag, which directed put-away needs |
| Sort the pick list purely by date | Pickers walk back and forth across aisles |
| Reserve stock when the order is placed | More states and release rules than this release needs |

## Related artifacts

- Features: [Feature 2](../../features/feature-2-item-management.md), [Feature 7](../../features/feature-7-directed-put-away.md), [Feature 9](../../features/feature-9-directed-picking.md)
- ADRs: [ADR-0009](0009-directed-put-away-rules.md), [ADR-0010](0010-directed-picking-rules.md), [ADR-0012](0012-receiving-and-put-away-as-separate-steps.md)
