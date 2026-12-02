# ADR-0009: Directed put-away with rule-based location suggestions

**Status:** Accepted  
**Date:** 2026-12-01  
**Deciders:** Warehouse project team

## Context

In the draft design the receiver typed any aisle and side for received stock. The design review asked for **directed put-away**: the system, not the stocker, should decide where stock goes. Without it, the same item ends up scattered across many aisles, locations get over-filled, and pickers walk further. We need rules simple enough to explain to a stocker and to test, without a full slotting engine.

## Decision

`putAwayService.suggest(taskId)` picks locations with three ordered rules, calculated when the stocker **starts** the task:

```text
free(loc) = loc.capacityCases − Σ ceil(lot.qty / lot.item.unitsPerCase) for lots at loc
candidates = active locations with free > 0

1. Same item:   candidates that already hold this item          (most free space first)
2. Home aisle:  item.homeAisle North, then South                 (if homeAisle is set)
3. Nearest:     remaining candidates by |aisle − homeAisle|      (homeAisle null → distance from A, the dock end;
                                                                 ties → North first)

fill the task's cases across candidates in that order until all cases are placed
```

- The stocker confirms each stop by typing or scanning the location code. A different location is allowed only with an override reason (**Location full**, **Location blocked**, **Damaged rack**, **Other**), which is saved.
- Capacity is re-checked under a row lock when a stop is confirmed; if the location filled up meanwhile, the API returns `409` with the next suggestion.
- Managers set `locations.capacityCases` and `items.homeAisle` (Feature 7, US-7.5).

## Consequences

### Positive
- Same item stays together, which keeps pick lists short and FIFO simple.
- No location is filled beyond capacity by the system.
- Every rule is a pure function of current data, so each rule gets its own unit test.
- Override reasons show managers where capacity numbers are wrong.

### Negative / tradeoffs
- Capacity is in **cases**, which ignores case size differences; managers must set realistic numbers.
- Home aisles are set by hand, not by sales velocity.
- A location is a whole aisle side; this does not choose a shelf level.

## Alternatives considered

| Option | Why not |
|--------|---------|
| Stocker chooses any location (draft) | Scatters stock; review asked for directed put-away |
| Fixed home location only | Fails as soon as the home location is full |
| Velocity-based slotting (fast movers near the dock) | Needs sales history and a re-slotting process; out of scope |
| Suggest at receipt time | Space changes between receiving and shelving; suggestion would be stale |

## Related artifacts

- Features: [Feature 7 — Directed Put-Away](../../features/feature-7-directed-put-away.md), [Feature 2](../../features/feature-2-item-management.md)
- ADRs: [ADR-0008](0008-inventory-stock-lots-fifo.md), [ADR-0012](0012-receiving-and-put-away-as-separate-steps.md)
