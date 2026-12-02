# ADR-0011: Route stops as the store-to-route data model

**Status:** Accepted  
**Date:** 2026-12-01  
**Deciders:** Warehouse project team

## Context

The draft stored a nullable `routeId` on each customer. The design review noted the specs were **missing the data for what stores are on what routes**. A bare `routeId` cannot answer the questions shipping and delivery depend on:

- In what order does the truck visit the stores? (driver stop list)
- In what order should orders be loaded? (last stop goes on first)
- Which days does the route run, and when does the truck leave? (picking priority)

## Decision

Model the relationship as its own table, **`route_stops`**, created in Feature 4 and maintained in Feature 11:

| Column | Rule |
|--------|------|
| `routeId` | FK to `truck_routes` |
| `customerId` | FK to `customers`, **unique** — a store is on at most one route |
| `stopSequence` | 1..n, **unique per route**, no gaps |

`truck_routes` gains `code` (staging lane), `departureTime`, and `deliveryDays`.

- `routeService` owns every change (add as last stop, move up/down, move to another route, remove) and **renumbers** inside one transaction.
- Customer orders copy `routeId` when placed (Feature 8) so later moves don't reroute orders already in picking or on a truck; `New` orders follow the store to its new route.
- **Load order** (Feature 10) = `stopSequence DESC`; **delivery order** (Feature 11) = `stopSequence ASC`.
- **Picking priority** (Feature 9) uses `departureTime`.

## Consequences

### Positive
- One query answers "which stores are on Route 1, in order?"
- Unique indexes make "store on two routes" and "two stores at stop 3" impossible at the database level.
- Load list, manifest, and driver stop list all come from the same sequence.

### Negative / tradeoffs
- Renumbering touches several rows per change; it must run in a transaction.
- One stop order for every delivery day; different orders on different days are out of scope.

## Alternatives considered

| Option | Why not |
|--------|---------|
| `customers.routeId` only (draft) | No stop order; review flagged missing store-to-route data |
| `customers.routeId` + `customers.stopSequence` | Uniqueness per route is harder to enforce; mixes route planning into the customer record |
| Many-to-many (store on several routes by day) | More complex than the business needs today |
| Route optimization service | External dependency and cost; office knows the stop order |

## Related artifacts

- Features: [Feature 4](../../features/feature-4-customer-management.md), [Feature 8](../../features/feature-8-customer-ordering.md), [Feature 9](../../features/feature-9-directed-picking.md), [Feature 10](../../features/feature-10-shipping.md), [Feature 11](../../features/feature-11-delivery-routes.md)
- ADRs: [ADR-0002](0002-role-based-security.md) (driver route scope), [ADR-0010](0010-directed-picking-rules.md)
