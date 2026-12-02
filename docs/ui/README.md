# UI design — Warehouse Management System

Screen mockups for every screen in the feature specs, one sub-folder per feature, plus the screen hierarchy and the main screen flows. The **Screen Requirements** section in each feature spec is the source of truth for labels, buttons, and states; the images show the layout. Floor screens (put-away, picking, load truck) are drawn at tablet size; My Route is drawn at phone size.

## Screens by feature

| Feature | Screens | Folder |
|---------|---------|--------|
| [Feature 1 — User Login and Roles](../../features/feature-1-user-login.md) | [Login](./feature-1/login.png), [Home](./feature-1/home.png) | [feature-1/](./feature-1/) |
| [Feature 2 — Item Management](../../features/feature-2-item-management.md) | [Items](./feature-2/items.png), [Item dialog](./feature-2/item-dialog.png), [Reorder Levels dialog](./feature-2/reorder-levels-dialog.png), [Adjust Quantity dialog](./feature-2/adjust-quantity-dialog.png) | [feature-2/](./feature-2/) |
| [Feature 3 — Supplier Management](../../features/feature-3-supplier-management.md) | [Suppliers](./feature-3/suppliers.png), [Supplier dialog](./feature-3/supplier-dialog.png) | [feature-3/](./feature-3/) |
| [Feature 4 — Customer Management](../../features/feature-4-customer-management.md) | [Customers](./feature-4/customers.png), [Customer dialog](./feature-4/customer-dialog.png) | [feature-4/](./feature-4/) |
| [Feature 5 — Supplier Ordering (Automatic Reorder)](../../features/feature-5-supplier-ordering.md) | [Supplier Orders](./feature-5/supplier-orders.png), [Print Order](./feature-5/print-order.png) | [feature-5/](./feature-5/) |
| [Feature 6 — Receiving](../../features/feature-6-receiving.md) | [Receiving — Dock](./feature-6/receiving.png), [Receive Order](./feature-6/receive-order.png) | [feature-6/](./feature-6/) |
| [Feature 7 — Directed Put-Away](../../features/feature-7-directed-put-away.md) | [Put-Away queue](./feature-7/put-away-queue.png), [Put-Away Task](./feature-7/put-away-task.png), [Locations](./feature-7/locations.png) | [feature-7/](./feature-7/) |
| [Feature 8 — Customer Ordering](../../features/feature-8-customer-ordering.md) | [My Orders](./feature-8/my-orders.png), [New Order](./feature-8/new-order.png), [Order Detail](./feature-8/order-detail.png), [Customer Orders](./feature-8/customer-orders.png) | [feature-8/](./feature-8/) |
| [Feature 9 — Directed Picking](../../features/feature-9-directed-picking.md) | [Pick Queue](./feature-9/pick-queue.png), [Pick Stop](./feature-9/pick-stop.png), [Pick List](./feature-9/pick-list.png) | [feature-9/](./feature-9/) |
| [Feature 10 — Shipping](../../features/feature-10-shipping.md) | [Route Assignments](./feature-10/route-assignments.png), [Load Truck](./feature-10/load-truck.png), [Manifest](./feature-10/manifest.png) | [feature-10/](./feature-10/) |
| [Feature 11 — Delivery and Routes](../../features/feature-11-delivery-routes.md) | [Truck Routes](./feature-11/truck-routes.png), [Route Stores](./feature-11/route-stores.png), [My Route](./feature-11/my-route.png), [Delivery Exceptions](./feature-11/delivery-exceptions.png) | [feature-11/](./feature-11/) |

---

## 1. Screen hierarchy

![Screen hierarchy](./screen-hierarchy.png)

### Which cards each role sees on Home

| Role | Cards |
|------|-------|
| Office Worker | Items, Suppliers, Customers, Supplier Orders, Customer Orders, Truck Routes, Delivery Exceptions |
| Manager | Items, Suppliers, Customers, Supplier Orders, Receiving, Put-Away, Locations, Customer Orders, Pick Queue, Route Assignments, Truck Routes, Delivery Exceptions |
| Receiver | Items, Supplier Orders, Receiving, Put-Away |
| Picker | Items, Pick Queue |
| Driver | Load Truck, My Route |
| Customer | My Orders |

---

## 2. Screen flows

![Screen flows](./screen-flow.png)

| Flow | Steps |
|------|-------|
| **A. Auto-order and send** (office) | Supplier Orders → expand order (see **Why** each line was ordered) → **Print order** (shows **Our Account #**) → **Mark Sent** |
| **B. Receive and put away** (receiver) | Receiving — Dock → search by supplier / account # → **Receive** → enter good and damaged cases ("2 cases short") → **Save Receipt** → **Go to Put-Away** → **Start** → **GO TO C-N** → **Confirm** each stop |
| **C. Store places an order** (customer) | My Orders → **+ New Order** → search, **Add** (one item **Out of stock**) → **Submit Order** → Order Detail (**New**) |
| **D. Directed picking** (picker) | Pick Queue → **Get Next Order** (earliest truck) → Bin dialog → Pick Stop **GO TO B-N** → **Confirm** (short → next lot added) → **Finish Picking** → "Stage in Lane R1" |
| **E. Ship** (manager, driver) | Route Assignments (truck + driver) → driver: Load Truck (last stop first) → **Mark Loaded** each → **Print Manifest** → **Dispatch Truck** (orders → **Shipped**) |
| **F. Deliver** (driver, office) | My Route (stop order) → **Delivered** (Received by) — or **Could not deliver** → office sees Delivery Exceptions |
