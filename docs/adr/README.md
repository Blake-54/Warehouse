# Architecture Decision Records (ADRs)

Durable **why** decisions for cross-cutting concerns that outlive any single feature spec.

| Artifact | Question |
|----------|----------|
| [Constitution](../../.cursor/rules/constitution.mdc) | What are the non-negotiable laws? |
| [Cursor rules](../../.cursor/rules/) | How must we implement (patterns)? |
| **ADRs** (`docs/adr/`) | Why did we choose this approach? |
| [Feature specs](../../features/) | What must the product do? |
| [Quality attributes](../nfr/README.md) | What app-wide NFR / ility bars apply? |
| [Reference](../../features/reference/) | What exists on `dev` now? |

ADRs do **not** replace feature specs or Cursor rules.

**Student guide:** [writing-adrs.md](./writing-adrs.md) — when to write an ADR, naming, section principles, and checklist.

---

## When to write an ADR

| Situation | Write an ADR? |
|-----------|---------------|
| New product behavior for one feature | No — use `features/feature-N-*.md` |
| Ongoing coding pattern for the team | No — use `.cursor/rules/*.mdc` |
| Significant stack or architecture choice | **Yes** |
| Security or data-isolation model | **Yes** |

---

## File naming

```
docs/adr/
  README.md
  NNNN-short-kebab-title.md
```

- **Number:** four digits, sequential (`0001`, `0002`, …). Never reuse a retired number.
- **Status:** `Proposed` | `Accepted` | `Deprecated` | `Superseded by ADR-NNNN`

---

## Template

```markdown
# ADR-NNNN: Short title

**Status:** Proposed | Accepted | Deprecated | Superseded by [ADR-XXXX](XXXX-title.md)
**Date:** YYYY-MM-DD
**Deciders:** team / role names

## Context

What problem or constraint forced a decision?

## Decision

What we chose, in one or two sentences.

## Consequences

### Positive
- …

### Negative / tradeoffs
- …

## Alternatives considered

| Option | Why not |
|--------|---------|
| … | … |

## Related artifacts

- Feature specs: …
- Cursor rules: …
```

---

## Index

| ADR | Title | Status |
|-----|-------|--------|
| [ADR-0001](0001-client-server-web-architecture.md) | Client–server web architecture for the warehouse system | Accepted |
| [ADR-0002](0002-role-based-security.md) | Role-based access with store and route ownership scopes | Accepted |
| [ADR-0003](0003-mysql-relational-database.md) | MySQL relational database with Sequelize | Accepted |
| [ADR-0004](0004-vue-vuetify-spa.md) | Vue 3 + Vuetify single-page app for every role | Accepted |
| [ADR-0005](0005-node-express-rest-api.md) | Node.js + Express REST API with one error contract | Accepted |
| [ADR-0006](0006-automatic-reorder-policy.md) | Automatic reordering with a min/max inventory-position policy | Accepted |
| [ADR-0007](0007-order-status-state-machines.md) | Order status state machines | Accepted |
| [ADR-0008](0008-inventory-stock-lots-fifo.md) | Inventory as stock lots at locations with FIFO picking | Accepted |
| [ADR-0009](0009-directed-put-away-rules.md) | Directed put-away with rule-based location suggestions | Accepted |
| [ADR-0010](0010-directed-picking-rules.md) | Directed picking — system-assigned orders and one-stop-at-a-time pick paths | Accepted |
| [ADR-0011](0011-route-stops-store-to-route-model.md) | Route stops as the store-to-route data model | Accepted |
| [ADR-0012](0012-receiving-and-put-away-as-separate-steps.md) | Receiving and put-away as separate steps | Accepted |

### Which ADRs each feature relies on

| Feature | ADRs |
|---------|------|
| 1 User Login and Roles | 0001, 0002, 0005 |
| 2 Item Management | 0003, 0006, 0008 |
| 3 Supplier Management | 0007 |
| 4 Customer Management | 0011 |
| 5 Supplier Ordering (auto-order) | 0006, 0007 |
| 6 Receiving | 0007, 0012 |
| 7 Directed Put-Away | 0008, 0009, 0012 |
| 8 Customer Ordering | 0002, 0007 |
| 9 Directed Picking | 0006, 0008, 0010 |
| 10 Shipping | 0007, 0011 |
| 11 Delivery and Routes | 0002, 0007, 0011 |
