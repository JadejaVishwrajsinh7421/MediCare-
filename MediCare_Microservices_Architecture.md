# MediCare — Microservices Architecture & Implementation Blueprint

**Project:** MediCare  
**Architecture:** Microservices  
**Frontend:** React  
**Backend:** ASP.NET Core Web API (.NET 10)  
**Database:** SQL Server + Entity Framework Core  
**API Gateway:** YARP  
**Service communication:** REST + RabbitMQ  
**Payment gateway:** Razorpay (Test Mode initially)  
**Payment methods:** Online payment + Cash on Delivery (COD)  
**Refunds:** Planned for a later phase

---

## 1. Project overview

MediCare is a medicine management platform that helps users manage personal medicine inventory, track expiry dates, receive dose reminders, find pharmacy stock, place medicine orders, and track order/payment updates.

The backend is organized into business-focused microservices. Each service owns its business logic and data. Services communicate through REST APIs when an immediate response is required and RabbitMQ events when work can happen asynchronously.

### Main goals
- Manage user accounts and authentication.
- Maintain a medicine catalogue.
- Track user-owned medicine batches, expiry dates, and quantities.
- Manage pharmacy profiles, medicine prices, and available stock.
- Place and track medicine orders.
- Accept online payments and Cash on Delivery.
- Send dose, expiry, stock, order, and payment notifications.

## 2. Architecture decisions

| Area | Decision |
|---|---|
| Architecture | Microservices |
| Backend | ASP.NET Core Web API, .NET 10 |
| Frontend | React |
| Database | SQL Server |
| ORM | Entity Framework Core |
| API Gateway | YARP |
| Synchronous communication | REST over HTTP |
| Asynchronous communication | RabbitMQ |
| Payment provider | Razorpay |
| Payment modes | Online + COD |
| Refunds | Later phase |
| Initial deployment | Docker Compose |
| Orchestration | Kubernetes not required initially |

A single SQL Server instance may host multiple independent databases. Each service owns its database; other services must not directly query or modify it.

## 3. Microservices and bounded contexts

These are business boundaries, not Kubernetes clusters.

| # | Service | Responsibility | Database |
|---:|---|---|---|
| 1 | Identity Service | Accounts, login, registration, roles, JWT | `MediCare_IdentityDb` |
| 2 | Medicine Catalogue Service | Master medicine information | `MediCare_CatalogueDb` |
| 3 | Inventory Service | User medicine batches, quantities, dose plans | `MediCare_InventoryDb` |
| 4 | Pharmacy Service | Pharmacy profiles, stock, and prices | `MediCare_PharmacyDb` |
| 5 | Order Service | Orders, order items, order lifecycle | `MediCare_OrderDb` |
| 6 | Payment Service | Payment attempts, gateway references, payment status | `MediCare_PaymentDb` |
| 7 | Notification Service | Notification records and delivery status | `MediCare_NotificationDb` |

### 3.1 Identity Service

**Owns:** `Users`

Responsibilities:
- Register and authenticate users.
- Hash and validate passwords.
- Issue JWT access tokens.
- Manage roles such as Admin, User, and Pharmacy.
- Provide authorized user-profile lookups when required.

Suggested endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register account |
| POST | `/api/auth/login` | Login and issue token |
| GET | `/api/users/me` | Get current profile |
| GET | `/api/users/{id}` | Authorized internal user lookup |
| PUT | `/api/users/me` | Update profile |

Security: store password hashes, never plain-text passwords. Keep JWT signing keys in secure configuration and protect internal lookup endpoints.

### 3.2 Medicine Catalogue Service

**Owns:** `Medicines`

Responsibilities:
- Maintain the master list of medicines.
- Store medicine name, brand, strength, description, and other catalogue attributes.
- Provide medicine search and details to Inventory and Pharmacy services.
- Allow authorized administrators to manage catalogue records.

Suggested endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/medicines` | Search/list medicines |
| GET | `/api/medicines/{id}` | Get medicine details |
| POST | `/api/medicines` | Add medicine |
| PUT | `/api/medicines/{id}` | Update medicine |
| DELETE | `/api/medicines/{id}` | Deactivate/remove where safe |

### 3.3 Inventory Service

**Owns:** `UserMedicines`

Responsibilities:
- Add a medicine to a user's personal inventory.
- Track batch number, expiry date, quantity, and daily usage.
- Calculate estimated remaining stock.
- Support dose schedules and dose-related actions.
- Detect low stock and approaching expiry.
- Publish events for relevant alerts.

Suggested endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/inventory` | Get current user's inventory |
| POST | `/api/inventory` | Add inventory item |
| GET | `/api/inventory/{id}` | Get inventory item |
| PUT | `/api/inventory/{id}` | Update batch/quantity/details |
| DELETE | `/api/inventory/{id}` | Remove inventory item |
| PATCH | `/api/inventory/{id}/quantity` | Adjust quantity |
| POST | `/api/doses/{id}/taken` | Mark dose taken |
| POST | `/api/doses/{id}/snooze` | Snooze reminder |

**Remaining-stock estimate:** `Estimated days remaining = Current quantity / Daily usage`

This is an estimate. A more complete scheduler should account for dose frequency and units.

**Scope note:** The current eight-table design stores dose times in a simplified field. A production-grade scheduler would normally use separate dose schedule and dose history tables; those can be added in a later schema revision.

### 3.4 Pharmacy Service

**Owns:** `Pharmacies`, `PharmacyMedicines`

Responsibilities:
- Maintain pharmacy profiles and verification status.
- Associate a pharmacy profile with an Identity Service user ID.
- Maintain pharmacy-specific medicine prices and stock.
- Search pharmacies and compare availability.
- Validate and reserve stock for an order workflow.
- Release reservations when an order is cancelled or payment fails.

Suggested endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/pharmacies` | Search pharmacies |
| GET | `/api/pharmacies/{id}` | Pharmacy details |
| POST | `/api/pharmacies` | Create pharmacy profile |
| PUT | `/api/pharmacies/{id}` | Update pharmacy profile |
| GET | `/api/pharmacies/{id}/medicines` | List pharmacy stock |
| PUT | `/api/pharmacy-stock/{id}` | Update stock/price |
| POST | `/api/stock-reservations` | Reserve stock for an order |
| POST | `/api/stock-reservations/{id}/confirm` | Confirm reservation |
| POST | `/api/stock-reservations/{id}/release` | Release reservation |

Reservation endpoints are a proposed workflow boundary. Reliable reservations may require an additional reservation table in the Pharmacy database.

### 3.5 Order Service

**Owns:** `Orders`, `OrderItems`

Responsibilities:
- Create orders for users.
- Store selected pharmacy and delivery address.
- Store order items and purchase-time unit prices.
- Calculate totals on the server.
- Track order and delivery status.
- Coordinate stock reservation and payment outcomes.
- Publish order lifecycle events.

Suggested endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/orders` | Create order |
| GET | `/api/orders` | Get current user's orders |
| GET | `/api/orders/{id}` | Get order details |
| PATCH | `/api/orders/{id}/cancel` | Request cancellation |
| PATCH | `/api/orders/{id}/status` | Authorized status update |
| GET | `/api/orders/{id}/items` | Get order items |

Order rules:
- One order belongs to one pharmacy.
- If items are fulfilled by different pharmacies, create separate orders.
- `OrderItems` stores `OrderId` as its parent reference.
- `OrderItems.UnitPrice` captures the price at purchase time.
- `Orders.TotalAmount` is calculated by the backend.
- Never trust a total amount submitted by the React client.

### 3.6 Payment Service

**Owns:** `Payments` (new table)

Responsibilities:
- Create payment attempts for an order.
- Integrate with Razorpay for online payments.
- Support Cash on Delivery.
- Verify Razorpay payment signatures on the backend.
- Receive and verify payment webhooks.
- Track pending, successful, failed, and COD collection states.
- Publish payment events for Order and Notification services.
- Add refunds in a later phase.

Suggested endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/payments/create` | Create online payment attempt |
| POST | `/api/payments/verify` | Verify checkout response |
| POST | `/api/payments/webhook/razorpay` | Receive Razorpay webhook |
| GET | `/api/payments/{id}` | Get payment details |
| GET | `/api/payments/by-order/{orderId}` | Get payment for an order |
| POST | `/api/payments/cod` | Record COD selection/intent |

**Suggested online payment statuses:** `Pending`, `Authorized`, `Success`, `Failed`, `Cancelled`. Future refund statuses may include `RefundPending` and `Refunded`.

**COD statuses** should be distinguishable from online payment statuses. For example, COD can be `PendingCollection` until collected, then `Collected`. Do not mark COD as paid at order creation.

Payment security:
- Keep Razorpay secret credentials on the backend.
- Never put secret keys in React or commit them to source control.
- Verify checkout signatures on the backend.
- Verify webhook signatures before processing payloads.
- Handle duplicate webhook deliveries idempotently.
- Do not mark an order paid solely because the browser reports success.
- Store gateway identifiers and payment status, not raw card details.
- Follow current official Razorpay documentation for SDK/API details.

### 3.7 Notification Service

**Owns:** `Notifications`

Responsibilities:
- Store user notifications.
- Consume events from other services.
- Send dose reminders and system alerts.
- Send low-stock and expiry alerts.
- Send order and payment status notifications.
- Track read/unread and action status.

Suggested endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/notifications` | Get current user's notifications |
| PATCH | `/api/notifications/{id}/read` | Mark notification read |
| PATCH | `/api/notifications/read-all` | Mark all as read |
| DELETE | `/api/notifications/{id}` | Delete notification |

A scheduler such as Hangfire may handle scheduled reminders. RabbitMQ is a message broker, not a scheduler.

## 4. Database ownership and table mapping

The original eight-table design is mapped to the service that owns each table. Payment Service adds one table.

| Table | Owning service | Database |
|---|---|---|
| `Users` | Identity | `MediCare_IdentityDb` |
| `Medicines` | Medicine Catalogue | `MediCare_CatalogueDb` |
| `UserMedicines` | Inventory | `MediCare_InventoryDb` |
| `Pharmacies` | Pharmacy | `MediCare_PharmacyDb` |
| `PharmacyMedicines` | Pharmacy | `MediCare_PharmacyDb` |
| `Orders` | Order | `MediCare_OrderDb` |
| `OrderItems` | Order | `MediCare_OrderDb` |
| `Notifications` | Notification | `MediCare_NotificationDb` |
| `Payments` (new) | Payment | `MediCare_PaymentDb` |

### 4.1 Cross-service IDs

With database-per-service:
- Do not create SQL foreign keys between service databases.
- Store external IDs such as `UserId`, `MedicineId`, `OrderId`, and `PharmacyId` as reference values.
- Validate references through the owning service's API or trusted events.
- Do not share another service's EF Core DbContext or entity classes.
- Each service owns its migrations and schema.

Examples:
- `Inventory.UserId` refers to Identity's user ID, not a cross-database FK.
- `Inventory.MedicineId` refers to Catalogue's medicine ID.
- `Pharmacies.UserId` refers to Identity's user ID.
- `Orders.UserId` and `Orders.PharmacyId` refer to Identity and Pharmacy IDs.
- `Payments.OrderId` refers to Order Service's order ID.
- Notification references to orders or inventory items are IDs, not cross-database FKs.

### 4.2 Suggested Payments table

| Column | Suggested type | Notes |
|---|---|---|
| `PaymentId` | `INT` PK | Internal payment ID |
| `OrderId` | `INT` | External Order Service reference |
| `PaymentMethod` | `VARCHAR(30)` | `Online`, `COD` |
| `Gateway` | `VARCHAR(50)` NULL | e.g. Razorpay |
| `GatewayOrderId` | `VARCHAR(100)` NULL | Gateway order reference |
| `GatewayPaymentId` | `VARCHAR(100)` NULL | Gateway payment reference |
| `Amount` | `DECIMAL(10,2)` | Amount expected/attempted |
| `Currency` | `VARCHAR(10)` | `INR` |
| `PaymentStatus` | `VARCHAR(30)` | Payment attempt status |
| `CreatedAt` | `DATETIME2` | Created timestamp |
| `PaidAt` | `DATETIME2` NULL | Successful payment timestamp |

Recommended additions for a robust implementation: `IdempotencyKey`, `FailureReason` (without sensitive payment data), `UpdatedAt`, and a processed-webhook record or event ID.

An order may have multiple payment attempts. Keeping one row per attempt is usually clearer for auditability.

## 5. High-level architecture

```mermaid
flowchart TB
    Client[React Frontend] --> Gateway[YARP API Gateway]

    Gateway --> Identity[Identity Service]
    Gateway --> Catalogue[Medicine Catalogue Service]
    Gateway --> Inventory[Inventory Service]
    Gateway --> Pharmacy[Pharmacy Service]
    Gateway --> Order[Order Service]
    Gateway --> Payment[Payment Service]
    Gateway --> Notification[Notification Service]

    Identity --> IDB[(Identity DB)]
    Catalogue --> CDB[(Catalogue DB)]
    Inventory --> INDB[(Inventory DB)]
    Pharmacy --> PDB[(Pharmacy DB)]
    Order --> ODB[(Order DB)]
    Payment --> PAYDB[(Payment DB)]
    Notification --> NDB[(Notification DB)]

    Order <--> Pharmacy
    Payment <--> Order

    Identity -. events .-> MQ[(RabbitMQ)]
    Catalogue -. events .-> MQ
    Inventory -. events .-> MQ
    Pharmacy -. events .-> MQ
    Order -. events .-> MQ
    Payment -. events .-> MQ
    MQ -. events .-> Notification
    MQ -. payment/order events .-> Order
```

This is a logical architecture view. Each service owns its data and exposes only the APIs/events required by other services.

## 6. Communication strategy

### REST — immediate responses
- React asks Identity to authenticate.
- Order Service asks Pharmacy Service to reserve stock.
- Payment Service asks Order Service for trusted order details and amount.
- React requests order history through the gateway.

### RabbitMQ — asynchronous events
- Order created.
- Payment succeeded or failed.
- Order cancelled.
- Stock became low.
- Medicine is approaching expiry.
- Dose reminder is due.

Do not use RabbitMQ for every request. REST is simpler when the caller needs an immediate response.

### Suggested event catalogue

| Event | Publisher | Consumers |
|---|---|---|
| `OrderCreated` | Order | Payment, Notification |
| `PaymentSucceeded` | Payment | Order, Notification |
| `PaymentFailed` | Payment | Order, Notification |
| `PaymentCollectionPending` | Payment | Notification |
| `OrderConfirmed` | Order | Notification |
| `OrderCancelled` | Order | Pharmacy, Payment, Notification |
| `OrderStatusChanged` | Order | Notification |
| `StockLowDetected` | Inventory | Notification |
| `MedicineExpiringSoon` | Inventory | Notification |
| `DoseReminderDue` | Inventory/scheduler | Notification |

Events should include stable identifiers and only the information consumers need. Never publish passwords, access tokens, payment secrets, or unnecessary personal data.

## 7. Main workflows

### 7.1 Registration and login
1. React sends registration/login request through YARP.
2. Identity Service validates the input.
3. Identity Service stores the user/password hash or verifies credentials.
4. Identity Service returns a JWT.
5. React sends the JWT on later protected requests.
6. Gateway and services validate authentication/authorization according to the chosen security design.

### 7.2 Add medicine to personal inventory
1. User searches the Medicine Catalogue.
2. React receives medicine details and selects one.
3. Inventory Service validates the medicine ID with Catalogue Service when required.
4. Inventory Service stores batch, expiry date, quantity, and daily usage.
5. Inventory Service calculates estimated remaining stock.
6. Inventory Service can publish low-stock or expiry events.

### 7.3 Place an order — online payment
1. User selects a pharmacy and medicine items.
2. React submits item IDs and quantities to Order Service.
3. Order Service validates user, pharmacy, item availability, and current prices.
4. Order Service asks Pharmacy Service to reserve stock.
5. Order Service creates the order and order items with server-calculated prices and total.
6. Order Service publishes `OrderCreated`.
7. Payment Service creates a Razorpay order using the trusted order amount.
8. React opens Razorpay Checkout using returned public checkout details.
9. User completes or abandons checkout.
10. React sends the checkout response to Payment Service for signature verification.
11. Payment Service verifies the signature and processes the result idempotently.
12. Razorpay webhook provides an additional payment update; Payment Service verifies its signature.
13. Payment Service publishes `PaymentSucceeded` or `PaymentFailed`.
14. Order Service consumes the event and updates order/payment state.
15. Pharmacy stock reservation is confirmed or released as appropriate.
16. Notification Service consumes the event and notifies the user.

**Failure handling:** A payment can succeed even if the browser closes or a response is delayed. Webhooks and reconciliation are important. Consumers must tolerate duplicate and out-of-order events.

### 7.4 Cash on Delivery
1. User selects COD at checkout.
2. Order Service creates the order with payment method COD and a pending collection state.
3. Payment Service records the COD selection/intent.
4. Order is processed and delivered.
5. At delivery, collection is recorded by an authorized workflow.
6. Payment Service updates COD collection status.
7. Notification Service sends the relevant update.

COD must not be treated as an already-collected payment.

### 7.5 Cancel an order
1. User requests cancellation.
2. Order Service checks whether cancellation is allowed based on order state.
3. Order Service coordinates stock release with Pharmacy Service.
4. If online payment already succeeded, a refund workflow will be needed.
5. Refund support is out of scope for the first version. Do not mark a successful payment as refunded unless the gateway refund has actually completed.
6. Publish `OrderCancelled` and notify the user.

### 7.6 Dose reminders and expiry alerts
1. Inventory Service stores dose and expiry information.
2. A background scheduler checks due reminders and upcoming expiry dates.
3. Inventory Service publishes an event or the scheduler sends a command to Notification Service.
4. Notification Service stores and delivers the notification.
5. User can view, mark read, or act on the notification.

## 8. Distributed transactions and reliability

A normal SQL transaction cannot atomically update databases owned by multiple microservices.

For workflows involving Order, Pharmacy, and Payment:
- Use a Saga-style process with explicit states and compensating actions.
- Reserve stock before confirming the order.
- Release stock when the order/payment workflow fails or expires.
- Confirm a reservation only when the workflow reaches the appropriate state.
- Use idempotency keys for payment creation and event handling.
- Expect RabbitMQ messages to be delivered more than once.
- Track processed event IDs to avoid applying the same event twice.
- Consider the transactional outbox pattern so business data and its event are reliably recorded together.
- Add retry policies and dead-letter queues for messages that repeatedly fail.
- Validate all order/payment state transitions.

Do not claim that payment, stock update, and order update are one atomic transaction across services.

## 9. Suggested repository structure

```text
MediCare/
├── frontend/
│   └── medicare-client/
├── backend/
│   ├── MediCare.sln
│   ├── ApiGateway/
│   │   └── MediCare.ApiGateway/
│   ├── Services/
│   │   ├── Identity/
│   │   │   ├── MediCare.Identity.Api/
│   │   │   ├── MediCare.Identity.Application/
│   │   │   ├── MediCare.Identity.Domain/
│   │   │   └── MediCare.Identity.Infrastructure/
│   │   ├── Catalogue/
│   │   │   ├── MediCare.Catalogue.Api/
│   │   │   ├── MediCare.Catalogue.Application/
│   │   │   ├── MediCare.Catalogue.Domain/
│   │   │   └── MediCare.Catalogue.Infrastructure/
│   │   ├── Inventory/
│   │   │   ├── MediCare.Inventory.Api/
│   │   │   ├── MediCare.Inventory.Application/
│   │   │   ├── MediCare.Inventory.Domain/
│   │   │   └── MediCare.Inventory.Infrastructure/
│   │   ├── Pharmacy/
│   │   │   ├── MediCare.Pharmacy.Api/
│   │   │   ├── MediCare.Pharmacy.Application/
│   │   │   ├── MediCare.Pharmacy.Domain/
│   │   │   └── MediCare.Pharmacy.Infrastructure/
│   │   ├── Order/
│   │   │   ├── MediCare.Order.Api/
│   │   │   ├── MediCare.Order.Application/
│   │   │   ├── MediCare.Order.Domain/
│   │   │   └── MediCare.Order.Infrastructure/
│   │   ├── Payment/
│   │   │   ├── MediCare.Payment.Api/
│   │   │   ├── MediCare.Payment.Application/
│   │   │   ├── MediCare.Payment.Domain/
│   │   │   └── MediCare.Payment.Infrastructure/
│   │   └── Notification/
│   │       ├── MediCare.Notification.Api/
│   │       ├── MediCare.Notification.Application/
│   │       ├── MediCare.Notification.Domain/
│   │       └── MediCare.Notification.Infrastructure/
│   ├── BuildingBlocks/
│   │   ├── EventContracts/
│   │   ├── Messaging/
│   │   └── Observability/
│   └── docker-compose.yml
└── docs/
    ├── MediCare_ER_Diagram_and_Requirements.md
    └── MediCare_Microservices_Architecture.md
```

**BuildingBlocks guidance:**
- Keep only genuinely shared technical abstractions and versioned event contracts here.
- Do not put all domain entities, repositories, or DbContexts in a shared project.
- Avoid making every service depend on every other service's implementation.
- Keep event contracts small, stable, and versioned.

For a student project, the four-layer split is optional. If it creates too much overhead, start with one API project per service and introduce layers as needed.

## 10. Implementation roadmap

### Phase 1 — Architecture foundation
- [ ] Create repository and `MediCare.sln`.
- [ ] Create the seven service projects.
- [ ] Configure independent connection strings and databases.
- [ ] Add EF Core and initial migrations per service.
- [ ] Establish API conventions, validation, logging, and error handling.
- [ ] Add YARP gateway and route configuration.

### Phase 2 — Identity and Catalogue
- [ ] Implement registration and login.
- [ ] Implement JWT authentication and role authorization.
- [ ] Implement medicine CRUD and search.
- [ ] Test services independently and through the gateway.

### Phase 3 — Inventory
- [ ] Implement personal inventory CRUD.
- [ ] Add batch and expiry tracking.
- [ ] Implement remaining-stock estimate.
- [ ] Add dose reminder scheduling.
- [ ] Publish low-stock and expiry events.

### Phase 4 — Pharmacy and Orders
- [ ] Implement pharmacy profiles.
- [ ] Implement pharmacy medicine prices and stock.
- [ ] Implement stock reservation and release.
- [ ] Implement order and order-item creation.
- [ ] Calculate totals on the backend.
- [ ] Implement order status transitions.

### Phase 5 — Payments
- [ ] Create Payment Service and Payments database.
- [ ] Configure Razorpay Test Mode.
- [ ] Create online payment attempts from trusted order data.
- [ ] Integrate Razorpay Checkout in React.
- [ ] Verify payment signatures on the backend.
- [ ] Implement and verify Razorpay webhooks.
- [ ] Implement idempotent payment updates.
- [ ] Add COD selection and collection status.
- [ ] Test success, failure, cancellation, duplicate webhook, and delayed webhook scenarios.
- [ ] Defer refunds to a later phase.

### Phase 6 — RabbitMQ and Notifications
- [ ] Configure RabbitMQ.
- [ ] Define and version event contracts.
- [ ] Publish and consume order/payment events.
- [ ] Implement notification persistence and read status.
- [ ] Implement low-stock, expiry, and dose notifications.
- [ ] Add retry and dead-letter handling.

### Phase 7 — Reliability and deployment
- [ ] Add health checks.
- [ ] Add structured logging and correlation IDs.
- [ ] Add Dockerfiles and Docker Compose.
- [ ] Add integration tests for service workflows.
- [ ] Add outbox/idempotency where needed.
- [ ] Document environment setup and deployment.
- [ ] Add refunds only after the payment/order lifecycle is reliable.

## 11. Development and security checklist

### General
- [ ] Use DTOs rather than exposing EF entities directly.
- [ ] Validate input on the server.
- [ ] Use async I/O where appropriate.
- [ ] Apply authorization to every protected operation.
- [ ] Store secrets in environment variables or a secret manager.
- [ ] Keep development and production configuration separate.
- [ ] Add pagination and filtering to list endpoints.
- [ ] Use UTC timestamps consistently.

### Database
- [ ] Each service owns its DbContext and migrations.
- [ ] No cross-service SQL joins or foreign keys.
- [ ] Use `DECIMAL` for monetary amounts.
- [ ] Add unique constraints and indexes where needed.
- [ ] Use concurrency handling for stock updates.
- [ ] Preserve order-item purchase-time prices.

### Payments
- [ ] Never trust the amount supplied by the browser.
- [ ] Fetch payable amount from trusted Order Service data.
- [ ] Never expose Razorpay secret key to the frontend.
- [ ] Verify checkout and webhook signatures.
- [ ] Make webhook processing idempotent.
- [ ] Store gateway references for reconciliation.
- [ ] Do not store card numbers, CVVs, or raw payment credentials.
- [ ] Distinguish COD pending collection from collected payment.
- [ ] Do not claim a refund before gateway confirmation.

### Messaging
- [ ] Use durable queues where required.
- [ ] Handle duplicate messages.
- [ ] Add retry limits and dead-letter queues.
- [ ] Include event IDs and correlation IDs.
- [ ] Consider an outbox for reliable event publication.
- [ ] Keep event payloads free of secrets and unnecessary personal data.

## 12. Practical implementation advice

Microservices introduce network communication, deployment, monitoring, data consistency, and failure-handling complexity. For a college project, implement the boundaries incrementally rather than trying to finish all seven services at once.

A practical order is:
1. Identity
2. Catalogue
3. Inventory
4. Pharmacy
5. Order
6. Payment
7. Notification

Run services locally and use one SQL Server instance with separate databases. Add RabbitMQ and Docker Compose after the core REST workflows are working. Kubernetes is not necessary for the initial implementation.

The seven services are logical ownership boundaries. They do not require seven Kubernetes clusters. They can run as separate local processes or containers.

## 13. Glossary

| Term | Meaning |
|---|---|
| Microservice | Independently owned business capability with its own implementation and data |
| Bounded context | A clear business domain boundary with its own language and model |
| API Gateway | Entry point that routes client requests to backend services |
| YARP | .NET reverse-proxy toolkit suitable for building an API Gateway |
| RabbitMQ | Message broker used for asynchronous communication |
| Event | A fact that has already happened, such as `PaymentSucceeded` |
| Saga | Sequence of local transactions with compensating actions |
| Idempotency | Repeating the same request/event does not apply an operation more than once |
| Outbox pattern | Stores an event with business data so it can be reliably published later |
| Database per service | Each service exclusively owns and controls its data store |

## 14. Official documentation

- ASP.NET Core: https://learn.microsoft.com/aspnet/core/
- EF Core: https://learn.microsoft.com/ef/core/
- YARP: https://learn.microsoft.com/aspnet/core/fundamentals/servers/yarp
- RabbitMQ tutorials: https://www.rabbitmq.com/tutorials
- Razorpay .NET integration: https://razorpay.com/docs/payments/server-integration/dot-net/
- Razorpay Standard Checkout: https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/

---

**Document status:** Architecture blueprint for implementation. Endpoint names, event contracts, state machines, and database fields are proposed starting points; finalize and version them as each service is implemented.
