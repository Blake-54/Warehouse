# Quality attributes — Warehouse Management System

Non-functional requirements (NFRs) for the **Warehouse** system: one distribution warehouse (aisles A–T, North/South sides) that buys from suppliers, stocks shelves, fills orders for about 300 convenience stores, and delivers them on truck routes.

**Design final:** 2026-12-01. Every target below is written for **this** warehouse's work: receiving at the dock, directed put-away, directed picking, loading trucks, and delivering to stores.

**Status key:** **Accepted** = in force, tests enforce it · **Accepted (minimal)** = thin bar in force · **Deferred** = target agreed, not yet tested · **Out of scope** = do not build.  
Feature-only targets live in each feature's **Success Criteria (SC-00N)**; this page links to them.

---

## 1. Warehouse operations (the business bars)

| Attribute | Target | Approach | How we verify | Status | Links |
|-----------|--------|----------|---------------|--------|-------|
| **Inventory accuracy** | After **100%** of put-aways, picks, adjustments, and order closes, `items.qtyOnHand` = Σ `stock_lots.qty` for the item; `qtyOnOrder` never < **0** | Stock lots are the source of truth; `inventoryService` is the only writer; one transaction per stock change | Jest totals check after every stock scenario; forced-failure test leaves **0** partial writes | Accepted | [ADR-0008](../adr/0008-inventory-stock-lots-fifo.md), F7 SC-004, F9 SC-004 |
| **Location accuracy** | **0** stock lots without a valid active location; **0** system suggestions that put a location over capacity | `locations` table with `capacityCases`; capacity re-checked under row lock on confirm | Unit tests per put-away rule; concurrency test | Accepted | [ADR-0009](../adr/0009-directed-put-away-rules.md), F7 SC-002/003 |
| **Pick accuracy** | **100%** of confirmed picks match the stop's location code; every short pick has a reason | Location code required on every stop; mismatches refused | API tests for wrong-location and missing-reason cases | Accepted | [ADR-0010](../adr/0010-directed-picking-rules.md), F9 SC-005 |
| **Stock rotation (FIFO)** | **100%** of pick allocations take the oldest received lot first | Allocation by `receivedDate`, then walking-order sort | API tests with 3+ lots per item | Accepted | [ADR-0008](../adr/0008-inventory-stock-lots-fifo.md), F9 SC-003 |
| **Replenishment (auto-order)** | Automatic order line created in the **same transaction** as the stock drop; **0** duplicate lines when position ≥ min | Min/max on inventory position (`onHand + onOrder`) | Jest scenarios in F5 | Accepted | [ADR-0006](../adr/0006-automatic-reorder-policy.md), F5 SC-002/004 |
| **Supplier order completeness** | **100%** of printed supplier orders show our company account # (or a visible "missing" warning) | Account # copied onto the order at creation | Jest + Vitest on Print Order | Accepted | [Feature 3](../../features/feature-3-supplier-management.md), F5 SC-003 |
| **Dock-to-stock time** | **95%** of put-away tasks `Done` within **4 hours** of the receipt | Separate put-away queue sorted oldest first; age shown in orange after 4 h | Report from `put_away_tasks` timestamps during user testing | Deferred | [ADR-0012](../adr/0012-receiving-and-put-away-as-separate-steps.md), F7 SC-005 |
| **Truck departure readiness** | **100%** of picked orders for a route are loaded or held before dispatch; **0** orders left in a staging lane after its truck leaves | Dispatch blocked until every picked order is loaded or held | API test for dispatch with unloaded orders | Accepted | [Feature 10](../../features/feature-10-shipping.md), F10 SC-004 |
| **Load sequence** | **100%** of load lists in reverse stop order; manifests in stop order | `route_stops.stopSequence` (unique, gap-free) | API tests in F10/F11 | Accepted | [ADR-0011](../adr/0011-route-stops-store-to-route-model.md) |
| **Proof of delivery** | **100%** of delivered orders record receiver name, driver, and time | Deliver endpoint requires `receivedByName` | Jest asserts fields | Accepted | [Feature 11](../../features/feature-11-delivery-routes.md), F11 SC-004 |
| **Work assignment fairness** | **0** orders assigned to two pickers; earliest-departing route picked first | `SELECT … FOR UPDATE SKIP LOCKED`, priority by `departureTime` | Concurrency test with 5 simultaneous requests | Accepted | [ADR-0010](../adr/0010-directed-picking-rules.md), F9 SC-002 |

## 2. Security and data isolation

| Attribute | Target | Approach | How we verify | Status | Links |
|-----------|--------|----------|---------------|--------|-------|
| **Authentication** | **100%** of `/api` routes except login and health require a session; passwords stored only as bcrypt hashes | `authenticate` middleware; JWT session | Jest 401 tests | Accepted | [ADR-0002](../adr/0002-role-based-security.md), [Feature 1](../../features/feature-1-user-login.md) |
| **Role authorization** | **100%** of write routes have a role guard; wrong role → **403** (e.g. picker receiving, office assigning drivers) | `requireRole(...)` per route | "Wrong role" scenario in every feature | Accepted | [ADR-0002](../adr/0002-role-based-security.md) |
| **Store isolation** | **0** cross-store order reads/writes; another store's order → **404** | `customerId` from `req.user` only | F8 SC-002 tests | Accepted | [Feature 8](../../features/feature-8-customer-ordering.md) |
| **Route isolation** | **0** orders from other routes visible to a driver; another route's order → **404** | Driver scope from today's assignment for `req.user.id` | F10 SC-002, F11 SC-006 tests | Accepted | [ADR-0011](../adr/0011-route-stops-store-to-route-model.md) |
| **Price/cost privacy** | Customers never receive cost, quantity on hand, or supplier data | `/api/catalog` returns description, UPC, price, `inStock` only | Jest response-shape test | Accepted | [Feature 8](../../features/feature-8-customer-ordering.md) |
| **Auditability** | **100%** of adjustments, receipts, put-away stops (incl. overrides), picks, loads, dispatches, and deliveries record **who** and **when** | Audit fields set from `req.user` and the server clock, never the body | Jest asserts audit fields | Accepted | Features 2, 6, 7, 9, 10, 11 |

## 3. Performance and capacity (sized for one warehouse)

| Attribute | Target | Approach | How we verify | Status | Links |
|-----------|--------|----------|---------------|--------|-------|
| **API response** | p95 < **300 ms** for list, put-away suggestion, and pick endpoints with **2,000** items, **40** locations, **10,000** stock lots, **300** stores | Indexes on UPCs, `stock_lots(itemId, receivedDate)`, `stock_lots(locationId)`, `customer_orders(status, routeId)`, `route_stops(routeId, stopSequence)` | Seeded load test (k6) | Deferred | [ADR-0003](../adr/0003-mysql-relational-database.md) |
| **Pick list build** | < **1 s** for a 50-line order | One allocation query per item | Timed API test | Deferred | F9 |
| **Get Next Order** | < **500 ms** with 10 pickers pressing at once | Row lock with `SKIP LOCKED` | Concurrency test timing | Deferred | [ADR-0010](../adr/0010-directed-picking-rules.md) |
| **Peak load** | **≤ 60** concurrent users: ~10 office/managers, 6 receivers/stockers, 12 pickers, 12 drivers, ~20 stores ordering in the morning | Single API process, one MySQL database | Load test at 60 virtual users | Deferred | [ADR-0001](../adr/0001-client-server-web-architecture.md) |
| **Multi-warehouse scale** | 1 warehouse only | — | — | Out of scope | — |

## 4. Availability and reliability

| Attribute | Target | Approach | How we verify | Status | Links |
|-----------|--------|----------|---------------|--------|-------|
| **Availability** | **≥ 99%** during warehouse hours (Mon–Sat, 5 am–8 pm Central — pickers start before the first truck at 07:30) | Single server; process manager restarts the API | Uptime log during user testing | Deferred | [ADR-0001](../adr/0001-client-server-web-architecture.md) |
| **Backup / recovery** | Nightly database backup; restore in **≤ 2 hours**; lose at most **1 day** of data (RPO 24 h) | Nightly `mysqldump`, kept 14 days | Restore drill once before go-live | Deferred | [ADR-0003](../adr/0003-mysql-relational-database.md) |
| **Error contract** | **100%** of failed requests return 4xx/5xx with `{ message }` that a floor worker can act on (e.g. "Wrong location. Go to B-N.") | One central Express error handler; messages written in the specs | Jest | Accepted (minimal) | [ADR-0005](../adr/0005-node-express-rest-api.md) |
| **Offline use** | Floor and driver screens need a connection | Online only; Wi-Fi in the building, cellular for drivers | — | Out of scope | [ADR-0001](../adr/0001-client-server-web-architecture.md) |

## 5. Usability on the warehouse floor

| Attribute | Target | Approach | How we verify | Status | Links |
|-----------|--------|----------|---------------|--------|-------|
| **Task speed** | Store places a 20-line order ≤ **5 min**; receiver checks in a 10-line truck ≤ **5 min**; picker fills a 20-line order ≤ **15 min**; manager assigns 5 routes ≤ **3 min**; office reorders a 10-stop route ≤ **2 min** | Role-based Home cards; one action per screen on floor devices | Timed walkthroughs with the UI mockups | Deferred | F3–F11 Success Criteria, [docs/ui](../ui/README.md) |
| **Floor devices** | Put-away, picking, load truck, and My Route usable on a **10-inch tablet** and a **360 px** phone; touch targets ≥ **48 px**; location shown in ≥ **32 px** type ("GO TO B-N") | Single-column Vuetify layouts; large `oc-cta` buttons | Manual check at 360 px and 1280 px | Deferred | [ADR-0004](../adr/0004-vue-vuetify-spa.md) |
| **Label consistency** | **100%** of button and heading labels match each feature's Screen Requirements | Specs are the source of truth | Vitest label checks | Deferred | [ui-style-system.mdc](../../.cursor/rules/ui-style-system.mdc) |
| **Accessibility** | Keyboard reachable office screens; **0** icon-only buttons without `aria-label`; WCAG 2.2 AA contrast for status chips (short = orange, over = blue, done = green) | Vuetify semantic components | Manual audit | Deferred | [ui-style-system.mdc](../../.cursor/rules/ui-style-system.mdc) |
| **Barcode scanners** | Location and UPC fields accept keyboard-wedge scanner input | Plain text inputs with Enter to submit | Manual test with a USB scanner | Deferred | F7, F9 Out of Scope (hardware integration) |

## 6. Maintainability and operations

| Attribute | Target | Approach | How we verify | Status | Links |
|-----------|--------|----------|---------------|--------|-------|
| **Business rules in one place** | Stock, reorder, put-away, picking, and route-stop rules each live in **one** service (`inventoryService`, `reorderService`, `putAwayService`, `pickingService`, `routeService`); **0** quantity updates in controllers | Service layer per [C4 component diagram](../arch_diagrams/c4-component.md) | Code review checklist | Accepted | [ADR-0005](../adr/0005-node-express-rest-api.md) |
| **Traceability** | **100%** of Gherkin scenarios mapped to tests before merge; `npm test` green | Feature specs + Cursor rules | Merge checklist | Accepted | [framework.md](../../features/framework.md) |
| **Observability** | **100%** of unhandled errors logged; HTTP access log; logs kept **≥ 14 days** | winston + morgan with daily rotation | Logs present in local runs | Accepted (minimal) | `backend/app/config/logger.js` |
| **Time zone** | All "today" logic (routes, assignments, task age) uses **America/Chicago** on the server | Server-side date helper | Jest with a fixed clock | Accepted | F10, F11 |
| **Browsers** | Current Chrome, Edge, and Safari (desktop, iPad, Android tablet) | Responsive Vuetify | Manual check | Deferred | [ADR-0004](../adr/0004-vue-vuetify-spa.md) |
| **Internationalization** | **1** locale (en-US) | No i18n framework | — | Out of scope | — |

---

## Changing a bar

1. Edit **Target**, **Approach**, **Status**, **Links**. Prefer a number in **Target**.
2. **Approach** change → write or update an [ADR](../adr/README.md) and link it.
3. A bar that only one feature needs → put it in that feature's **Success Criteria** and link it here.
4. **Deferred** → **Accepted** only when a test enforces it.
