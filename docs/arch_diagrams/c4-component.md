# C4 Level 3 — Components of the API

Inside the API container: every request passes the authorization middleware, goes to the router/controller for its feature, and any change to stock or status goes through a **service**. Services are the only code that writes quantities or statuses, so the inventory and state-machine rules live in one place each.

![C4 Component diagram](./c4-component.png)

Source: [c4-component.drawio](./c4-component.drawio)

```mermaid
C4Component
title Component Diagram — Warehouse API

Container(spa, "Web App", "Vue 3 + Vuetify", "Role-based screens")
ContainerDb(db, "Database", "MySQL 8")

Container_Boundary(api, "API (Node.js / Express)") {
  Component(auth, "Authorization", "Middleware", "authenticate, requireRole, store and route scope")
  Component(ctrl, "Routers + Controllers", "Express", "One per feature: F1 Auth … F11 Routes & Delivery")
  Component(reorder, "reorderService", "Service", "Min/max auto-order (ADR-0006)")
  Component(recv, "receivingService", "Service", "Receipts, damage, put-away tasks")
  Component(putaway, "putAwayService", "Service", "Directed location rules (ADR-0009)")
  Component(inv, "inventoryService", "Service", "Stock lots, qtyOnHand, FIFO (ADR-0008)")
  Component(pick, "pickingService", "Service", "Next order, pick path (ADR-0010)")
  Component(ship, "shippingService", "Service", "Load list, dispatch")
  Component(route, "routeService", "Service", "Route stops, renumber (ADR-0011)")
  Component(models, "Sequelize Models", "ORM", "All tables")
}

Rel(spa, auth, "JSON/HTTPS")
Rel(auth, ctrl, "Every request")
Rel(ctrl, recv, "F6")
Rel(ctrl, putaway, "F7")
Rel(ctrl, pick, "F9")
Rel(ctrl, ship, "F10")
Rel(ctrl, route, "F11")
Rel(ctrl, reorder, "F2 adjust, F5 close")
Rel(recv, putaway, "Create tasks")
Rel(putaway, inv, "Add lot")
Rel(pick, inv, "Pick")
Rel(inv, reorder, "Stock drop")
Rel(ship, route, "Stop order")
Rel(models, db, "SQL (transactions)")
```

## Components

| Component | Responsibility | Used by | Decision |
|-----------|----------------|---------|----------|
| **Authorization** | Session check, role guard, store scope (`customerId`), driver route scope | Every route | [ADR-0002](../adr/0002-role-based-security.md) |
| **Routers + Controllers** | Validate input, call services, shape responses | Features 1–11 | [ADR-0005](../adr/0005-node-express-rest-api.md) |
| **reorderService** | `checkReorder(itemId, t)` — min/max on inventory position; groups lines per supplier per day; copies our account # | F2, F5, F9 | [ADR-0006](../adr/0006-automatic-reorder-policy.md) |
| **receivingService** | `recordReceipt` — good/damaged cases, order status, creates put-away tasks | F6 | [ADR-0012](../adr/0012-receiving-and-put-away-as-separate-steps.md) |
| **putAwayService** | `suggest`, `confirm` — same item → home aisle → nearest space; capacity check | F7 | [ADR-0009](../adr/0009-directed-put-away-rules.md) |
| **inventoryService** | Only writer of `stock_lots`, `qtyOnHand`, `qtyOnOrder`; FIFO allocation | F2, F7, F9 | [ADR-0008](../adr/0008-inventory-stock-lots-fifo.md) |
| **pickingService** | `nextOrder` (earliest truck, row lock), pick path, short-pick recovery, staging lane | F9 | [ADR-0010](../adr/0010-directed-picking-rules.md) |
| **shippingService** | Load list in reverse stop order, load/hold, dispatch | F10 | [ADR-0007](../adr/0007-order-status-state-machines.md) |
| **routeService** | Add/move/remove route stops and renumber | F4, F11 | [ADR-0011](../adr/0011-route-stops-store-to-route-model.md) |
| **Sequelize Models** | Table definitions and associations | All services | [ADR-0003](../adr/0003-mysql-relational-database.md) |
| **Error Handler & Logger** | One `{ message }` error contract; winston/morgan logs | All routes | [ADR-0005](../adr/0005-node-express-rest-api.md) |

## Notes

- Every service method takes a Sequelize transaction, so a put-away, pick, receipt, or dispatch is all-or-nothing ([quality attributes](../nfr/quality-attributes.md) — inventory accuracy).
- Code layout: `backend/app/authorization/`, `backend/app/routes/`, `backend/app/controllers/`, `backend/app/services/`, `backend/app/models/`.

**Related:** [c4-container.md](./c4-container.md) · [ADR-0005](../adr/0005-node-express-rest-api.md)
