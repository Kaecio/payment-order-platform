# Payment & Order Platform — Architecture

## 1. Architectural Overview

The Payment & Order Platform will initially follow a Modular Monolith architecture.

The application will run as a single deployable backend while maintaining clear boundaries between business domains.

This approach provides architectural organization without introducing the operational complexity of microservices too early.

The architecture will be designed to support future extraction of independent services when justified by business or technical requirements.

## 2. Architectural Principles

The system will follow these principles:

- Separation of concerns.
- High cohesion and low coupling.
- Dependency inversion.
- Explicit domain boundaries.
- Single responsibility.
- Testability.
- Data consistency.
- Secure-by-default design.
- Incremental architectural evolution.

## 3. High-Level Architecture

```text
                    CLIENT APPLICATIONS
                  Web / Mobile / Integrations
                              |
                              v
                     NESTJS REST API
                              |
               +--------------+--------------+
               |              |              |
               v              v              v
           AUTH MODULE   CATALOG MODULE   ORDER MODULE
                              |              |
                              v              v
                       INVENTORY MODULE  PAYMENT MODULE
                              |              |
                              +------+-------+
                                     |
                                     v
                              POSTGRESQL
                                     |
                                     v
                                OUTBOX
                                     |
                                     v
                                 RABBITMQ
                                     |
                          +----------+----------+
                          |                     |
                          v                     v
                  NOTIFICATION WORKER    EVENT CONSUMERS
                          |
                          v
                    NOTIFICATION LOG
```

Redis will be introduced as a complementary infrastructure component for caching and other justified use cases.

## 4. Application Modules

### 4.1 Auth Module

Responsibilities:

- User registration.
- Authentication.
- Password hashing.
- Access token generation.
- Authorization and role management.

### 4.2 Catalog Module

Responsibilities:

- Product creation and management.
- Product listing.
- Product details.
- Product availability information.

### 4.3 Inventory Module

Responsibilities:

- Stock management.
- Stock reservation.
- Stock release.
- Stock availability validation.
- Concurrency-safe inventory operations.

### 4.4 Order Module

Responsibilities:

- Order creation.
- Order item management.
- Order total calculation.
- Order lifecycle management.
- Order cancellation.
- Order history.

### 4.5 Payment Module

Responsibilities:

- Payment initiation.
- Payment simulation.
- Payment status management.
- Idempotency.
- Payment event generation.

### 4.6 Notification Module

Responsibilities:

- Consume relevant business events.
- Generate notifications.
- Record notification processing status.
- Handle retryable failures.

## 5. Module Internal Structure

Business modules will follow a consistent internal organization.

```text
module/
├── application/
│   ├── use-cases/
│   └── dto/
│
├── domain/
│   ├── entities/
│   ├── value-objects/
│   ├── repositories/
│   └── services/
│
├── infrastructure/
│   ├── persistence/
│   └── messaging/
│
└── presentation/
    ├── controllers/
    └── dto/
```

The exact structure may evolve as implementation reveals better boundaries.

### Presentation Layer

Responsible for handling HTTP requests, validating input, and returning responses.

### Application Layer

Coordinates use cases and application workflows.

### Domain Layer

Contains business rules, domain entities, value objects, and repository contracts.

### Infrastructure Layer

Implements technical concerns such as database access, messaging, and external integrations.

## 6. Main Order Creation Flow

The initial order creation workflow:

1. Customer sends an order creation request.
2. API authenticates the customer.
3. Order application use case validates the request.
4. Catalog information is retrieved.
5. Product prices are calculated on the server.
6. Inventory availability is checked.
7. Stock is reserved using concurrency-safe database operations.
8. Order and order items are persisted.
9. An initial order event is recorded in the transactional outbox.
10. The API returns the created order.

The database operations required for stock reservation, order persistence, and outbox recording must be designed to preserve consistency.

## 7. Main Payment Flow

The initial payment workflow:

1. Customer requests payment for an eligible order.
2. API authenticates the customer.
3. Payment use case validates order ownership and payment eligibility.
4. Idempotency is checked.
5. A pending payment is created.
6. Payment processing is simulated.
7. Payment status is updated.
8. Order status is updated according to the payment result.
9. A payment event is recorded in the transactional outbox.
10. The event is published to RabbitMQ.
11. Notification consumers process the event asynchronously.

The transactional outbox will help prevent inconsistencies between database changes and message publication.

## 8. Database Strategy

PostgreSQL will be the primary relational database.

Initial domain data:

- Users.
- Products.
- Inventory.
- Orders.
- Order Items.
- Payments.
- Idempotency Records.
- Outbox Events.
- Notifications.

Prisma will be used as the initial ORM.

Database transactions and appropriate locking or atomic updates will protect critical operations involving inventory, orders, and payments.

## 9. Messaging Strategy

RabbitMQ will support asynchronous communication.

Initial events may include:

- OrderCreated.
- PaymentApproved.
- PaymentRejected.
- OrderCancelled.

Message processing must consider:

- Acknowledgements.
- Retry policies.
- Dead-letter queues.
- Idempotent consumers.
- Duplicate message delivery.
- Transactional Outbox.

The system must not assume that messages are delivered exactly once.

## 10. Caching Strategy

Redis may be used for:

- Product catalog caching.
- Frequently accessed data.
- Rate limiting.
- Distributed coordination when justified.

PostgreSQL remains the source of truth for critical business data.

## 11. Testing Strategy

The project will include:

### Unit Tests

Validate business rules independently of infrastructure.

### Integration Tests

Validate interactions between application components and infrastructure dependencies.

### End-to-End Tests

Validate complete HTTP workflows through the application.

### Additional Quality Tests

- API contract validation.
- Performance testing.
- Concurrency testing.
- Failure and recovery testing.

## 12. Infrastructure and Deployment

The initial development environment will use Docker and Docker Compose.

Planned infrastructure evolution:

- NestJS application.
- PostgreSQL.
- Redis.
- RabbitMQ.
- GitHub Actions.
- AWS deployment.
- Centralized logging and monitoring.

The initial deployment architecture will be defined when the application and infrastructure requirements become clearer.

## 13. Security Considerations

The architecture must support:

- Authentication and authorization.
- Secure password storage.
- Request validation.
- Access control by resource ownership.
- Secure configuration and secrets management.
- Protection against duplicate payment requests.
- Safe logging practices.

## 14. Architecture Evolution

The system will begin as a Modular Monolith.

Potential future extraction candidates:

- Payment Service.
- Notification Service.
- Inventory Service.

Service extraction will only be considered when there is a clear reason, such as independent scaling, deployment requirements, team ownership, or operational isolation.

## 15. Architecture Decision Records

Significant architectural decisions must be documented under:

`docs/ADR/`

Each ADR should describe:

- Context.
- Decision.
- Alternatives considered.
- Consequences.

This ensures that architectural changes remain traceable throughout the project.