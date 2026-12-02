# ADR-0012: Receiving and put-away as separate steps

**Status:** Accepted  
**Date:** 2026-12-01  
**Deciders:** Warehouse project team

## Context

The draft recorded a delivery and its shelf locations in one screen and one transaction. The design review asked for receiving and put-away to be **separate features**. In a real warehouse they are different jobs at different times: the receiver checks the truck quickly so it can leave the dock, and stockers shelve the cases later. If the two are separate, we must decide when inventory quantities change, or stock sitting on the dock will be either invisible or double-counted.

## Decision

- **Receiving (Feature 6)** records good and damaged cases, updates `casesReceived` and the supplier order status, and creates one **put-away task** per line. It does **not** change `qtyOnHand` or `qtyOnOrder`.
- **Put-away (Feature 7)** confirms each stop. Each confirmation creates a stock lot, **adds** the units to `qtyOnHand`, and **removes** them from `qtyOnOrder` in one transaction.
- Received-but-not-shelved cases are therefore still in `qtyOnOrder`, so the reorder position (`qtyOnHand + qtyOnOrder`) stays correct and no duplicate automatic order is created ([ADR-0006](0006-automatic-reorder-policy.md)).
- Customers cannot order dock stock: `qtyOnHand` (and the "in stock" flag) only counts shelved stock, which is the stock pickers can actually reach.

## Consequences

### Positive
- The receiver can check in a truck in minutes without walking the aisles.
- Inventory on hand always equals what is physically on a shelf (`qtyOnHand` = Σ lots).
- Dock-to-stock time becomes measurable (task age) — an NFR target.

### Negative / tradeoffs
- Stock on the dock is not pickable until shelved; slow put-away can cause short picks.
- One more table (`put_away_tasks`) and one more screen.

## Alternatives considered

| Option | Why not |
|--------|---------|
| One combined receive + put-away step (draft) | Truck waits at the dock; review asked for separate features |
| Add to `qtyOnHand` at receipt with a "DOCK" location | Pickers would be sent to the dock; `qtyOnHand` no longer means shelved stock |
| Decrease `qtyOnOrder` at receipt and add a `qtyReceiving` column | Third quantity to keep in sync; same result as keeping it in `qtyOnOrder` |

## Related artifacts

- Features: [Feature 6 — Receiving](../../features/feature-6-receiving.md), [Feature 7 — Directed Put-Away](../../features/feature-7-directed-put-away.md), [Feature 5](../../features/feature-5-supplier-ordering.md)
- ADRs: [ADR-0006](0006-automatic-reorder-policy.md), [ADR-0008](0008-inventory-stock-lots-fifo.md), [ADR-0009](0009-directed-put-away-rules.md)
