# ADR-0007: Order status state machines

**Status:** Accepted  
**Date:** 2026-10-28 (updated 2026-12-01 for the split Features 5–11)  
**Deciders:** Warehouse project team

## Context

The requirements listed order statuses but not which changes are allowed, who can make them, or what "open" means for the delete rules in Features 3 and 4. Without one definition, each feature could drift — for example by letting a driver deliver an order that was never loaded. The final design splits the work into separate receiving, put-away, picking, shipping, and delivery features, so each status change now belongs to exactly one feature.

## Decision

Statuses only change through the action endpoints below. Any other change → `400`.

### Customer orders (Features 8–11)

```text
          cancel (customer own / office / manager)
   ┌───────────────────────────────► Cancelled
   │
  New ──start-picking──► Picking ──finish-picking──► Picked ──dispatch──► Shipped ──deliver──► Delivered
      (F9: picker via      (F9: every stop        (F10: truck leaves     (F11: driver, receiver
       Get Next Order)      confirmed)              with the order        name required)
         ▲                                          loaded)
         └──release (F9: manager)── Picking
```

| From | To | Action | Feature | Roles | Extra rule |
|------|----|--------|---------|-------|-----------|
| New | Picking | `POST /customer-orders/:id/start-picking` | 9 | picker, manager | Assigned by Get Next Order; bin required |
| Picking | New | `POST /customer-orders/:id/release` | 9 | manager | Confirmed picks stay recorded |
| New | Cancelled | `POST /customer-orders/:id/cancel` | 8 | customer (own), office, manager | — |
| Picking | Picked | `POST /customer-orders/:id/finish-picking` | 9 | picker (assigned), manager | Every stop confirmed |
| Picked | Shipped | `POST /route-assignments/:id/dispatch` | 10 | driver (own), manager | Order was marked loaded on that truck |
| Shipped | Delivered | `POST /customer-orders/:id/deliver` | 11 | driver (own route) | Receiver name required |

A failed delivery (Feature 11) is **not** a status: the order stays `Shipped` with a `deliveryFailReason`.

**Open customer order** = `New`, `Picking`, `Picked`, or `Shipped` (blocks deleting the customer or its items).

### Supplier orders (Features 5–6)

```text
Open ──send (F5)──► Sent ──receipt, lines short (F6)──► Partial ──receipt, all complete──► Received
  │                  │                                    │
  │                  └──receipt, all complete (F6)──► Received
  └──────────────────┴────────close (F5)──► Closed ◄──────┘
```

| From | To | Action | Feature | Roles | Extra rule |
|------|----|--------|---------|-------|-----------|
| Open | Sent | `POST /supplier-orders/:id/send` | 5 | office, manager | Has at least one line |
| Sent / Partial | Partial | `POST /supplier-orders/:id/receipts` | 6 | receiver, manager | Some lines still short |
| Sent / Partial | Received | `POST /supplier-orders/:id/receipts` | 6 | receiver, manager | Every line received ≥ ordered |
| Open / Sent / Partial | Closed | `POST /supplier-orders/:id/close` | 5 | office, manager | Releases remaining units from `qtyOnOrder` |

**Open supplier order** = `Open`, `Sent`, or `Partial` (blocks deleting the supplier or its items).

### Put-away tasks (Feature 7)

`Waiting ──start──► In Progress ──last stop confirmed──► Done`

### Route assignments (Features 10–11)

`Planned ──dispatch (F10)──► Dispatched ──every order delivered or failed (F11)──► Completed`

`Delivered`, `Cancelled`, `Received`, `Closed`, `Done`, and `Completed` are final.

## Consequences

### Positive
- One place defines "open," used by every delete rule.
- Each transition has one endpoint, one owning feature, and one test, so illegal jumps are impossible.
- Shipping (truck leaves) and delivery (store receives) are separate facts with separate audit fields.

### Negative / tradeoffs
- No undo after `Picked` except a manager adjustment.
- `Sent` adds a step for the office before receiving can start.
- New statuses need an ADR update and new endpoints.

## Alternatives considered

| Option | Why not |
|--------|---------|
| Free `status` field editable by staff | Allows Shipped without picking; breaks stock math |
| Driver marks each order Shipped one at a time (draft design) | Does not record when the truck actually left; orders could be "shipped" while still in the lane |
| `Failed Delivery` as its own status | Adds return/reship states that are out of scope; a reason field is enough for the office to follow up |

## Related artifacts

- Features: [Feature 3](../../features/feature-3-supplier-management.md), [Feature 4](../../features/feature-4-customer-management.md), [Feature 5](../../features/feature-5-supplier-ordering.md), [Feature 6](../../features/feature-6-receiving.md), [Feature 7](../../features/feature-7-directed-put-away.md), [Feature 8](../../features/feature-8-customer-ordering.md), [Feature 9](../../features/feature-9-directed-picking.md), [Feature 10](../../features/feature-10-shipping.md), [Feature 11](../../features/feature-11-delivery-routes.md)
- Reference: `features/reference/behavior.md` (updated when features ship)
