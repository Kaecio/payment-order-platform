# Payment & Order Platform

Backend platform for order management, payment processing, inventory control and asynchronous notifications.

The project is being developed as a **Modular Monolith**, using NestJS and TypeScript, with a focus on software architecture, data consistency, reliability, automated testing and backend engineering best practices.

## Architecture

The application follows a modular architecture with clearly defined boundaries.

Planned modules:

- Authentication
- Catalog
- Inventory
- Orders
- Payments
- Notifications

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Runtime |
| TypeScript | Programming language |
| NestJS | Backend framework |
| PostgreSQL | Relational database |
| Prisma | ORM |
| Redis | Cache and distributed coordination |
| RabbitMQ | Asynchronous messaging |
| Jest | Automated testing |
| Supertest | HTTP integration testing |
| Docker | Containerization |
| AWS | Cloud infrastructure |
| GitHub Actions | CI/CD |

## Project Structure

```text
src/
test/
docs/
  ADR/
  ARCHITECTURE.md
  PRODUCT_OVERVIEW.md
  REQUIREMENTS.md
```

## Getting Started

### Requirements

- Node.js 24+
- npm
- Docker

### Installation

```bash
npm install
```

### Development

```bash
npm run start:dev
```

### Build

```bash
npm run build
```

### Tests

```bash
npm test -- --runInBand
npm run test:e2e -- --runInBand
```

## Engineering Principles

- Modular architecture
- Separation of concerns
- Domain-driven design concepts
- SOLID principles
- Transactional consistency
- Idempotent payment processing
- Asynchronous communication
- Automated testing
- Observability and reliability

## Documentation

- [Product Overview](docs/PRODUCT_OVERVIEW.md)
- [Requirements](docs/REQUIREMENTS.md)
- [Architecture](docs/ARCHITECTURE.md)
- [ADR-001: Modular Monolith](docs/ADR/ADR-001-modular-monolith.md)

## Project Status

Currently in the foundation phase: NestJS application scaffold, initial test configuration and build validation completed.

See [PROJECT_STATUS.md](PROJECT_STATUS.md) for progress tracking.