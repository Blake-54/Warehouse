# Architecture diagrams (C4)

C4 views of the **Warehouse Management System**, from the outside in. Each diagram has three files:

| File type | Purpose |
|-----------|---------|
| `*.drawio` | Editable source. Open it at [app.diagrams.net](https://app.diagrams.net) (**File → Open from → Device**) or with the draw.io VS Code/Cursor extension. |
| `*.png` | Image of the diagram, shown in the `.md` page. |
| `*.md` | Explanation, with a Mermaid copy of the same diagram so it also renders in Cursor or GitHub. |

| Diagram | C4 level | Shows | Image |
|---------|----------|-------|-------|
| [c4-context.md](./c4-context.md) | 1 — Context | Users, the system, and the supplier | ![Context](./c4-context.png) |
| [c4-container.md](./c4-container.md) | 2 — Container | Web app, API, database | ![Container](./c4-container.png) |
| [c4-component.md](./c4-component.md) | 3 — Component | Middleware, controllers, and services inside the API | ![Component](./c4-component.png) |
| [c4-deployment.md](./c4-deployment.md) | Deployment | User devices and the web server | ![Deployment](./c4-deployment.png) |

Why the system has this shape: [ADR-0001](../adr/0001-client-server-web-architecture.md). Security model: [ADR-0002](../adr/0002-role-based-security.md). Service rules: [ADR-0006](../adr/0006-automatic-reorder-policy.md) – [ADR-0012](../adr/0012-receiving-and-put-away-as-separate-steps.md).
