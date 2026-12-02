# ADR-0010: Directed picking — system-assigned orders and one-stop-at-a-time pick paths

**Status:** Accepted  
**Date:** 2026-12-01  
**Deciders:** Warehouse project team

## Context

In the draft design a picker chose any order from the queue and saw the whole pick list at once. The design review asked for **directed picking**. Problems with picker-chosen work: two pickers could start the same order, easy orders were picked first while the earliest truck's orders waited, and pickers could pick from the wrong location without the system noticing.

## Decision

1. **The system assigns the work.** `POST /api/picking/next` gives the picker the highest-priority `New` order:

   ```text
   ORDER BY
     route.departureTime today ASC  (no route → last)
     order.createdAt ASC
   ```

   The row is locked (`SELECT … FOR UPDATE SKIP LOCKED`) so two pickers can never get the same order. A picker has at most one order in `Picking`.

2. **The system directs the path.** Stops are allocated FIFO and sorted in walking order (aisle A→T, North then South, then received date) per [ADR-0008](0008-inventory-stock-lots-fifo.md). The pick screen shows **one stop at a time** ("GO TO B-N, pick 12").

3. **The system verifies each stop.** The picker must enter the location code; a mismatch is refused. A short pick needs a reason; for **Location empty** or **Damaged**, the system adds a stop at the next oldest lot holding the item.

4. **The system tells the picker where to stage.** Finishing shows the route's staging lane (`Lane {route code}`) so Feature 10 can load by route.

## Consequences

### Positive
- Earliest trucks are filled first; orders are not "cherry-picked".
- No double-picking, proven by a concurrency test.
- Wrong-location picks are blocked, which protects inventory accuracy.
- Short picks recover automatically when stock is in another location.

### Negative / tradeoffs
- Pickers lose the freedom to choose; a manager must **release** an order if a picker leaves mid-order.
- One order per walk; batch/wave picking is out of scope.
- `SKIP LOCKED` requires MySQL 8 ([ADR-0003](0003-mysql-relational-database.md)).

## Alternatives considered

| Option | Why not |
|--------|---------|
| Picker chooses from the queue (draft) | Double-picking and wrong priority; review asked for directed picking |
| Oldest order first only | Ignores which truck leaves first |
| Wave picking by route (many orders per walk) | Needs cart/tote sorting at the end; more than this release needs |
| Show full list, no location check | Cannot catch wrong-location picks |

## Related artifacts

- Features: [Feature 9 — Directed Picking](../../features/feature-9-directed-picking.md), [Feature 10 — Shipping](../../features/feature-10-shipping.md), [Feature 4](../../features/feature-4-customer-management.md) (route departure time)
- ADRs: [ADR-0007](0007-order-status-state-machines.md), [ADR-0008](0008-inventory-stock-lots-fifo.md), [ADR-0011](0011-route-stops-store-to-route-model.md)
