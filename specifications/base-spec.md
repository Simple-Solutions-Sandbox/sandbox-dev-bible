# Product Inventory Application -- Base Specification

## Summary

The application ingests product data from two incompatible sources (CSV
and JSON), transforms and normalizes the data into a unified domain
model, persists it into a PostgreSQL database, and exposes it via a
secured REST API.

The backend is responsible for: - Reading and parsing both data
sources - Converting price formats (net ↔ gross) - Resolving
inconsistencies (missing fields, duplicates, nulls) - Producing a clean,
unified product dataset

The system exposes this data through a REST API, which is consumed by a
React frontend that displays, filters, and sorts the products.

The entire system runs in a fully containerized local environment using
Docker Compose and Make, with no local runtime dependencies required.

---

## Business Goal

- Demonstrate data normalization from heterogeneous sources
- Provide single unified product view
- Teach industry-standard stack (Spring + React + Docker + DB)
- Deliver a fully reproducible local environment

---

## Technical Stack

- Java 21, Spring Boot 3
- Spring Security (JWT)
- PostgreSQL 16
- Liquibase
- OpenAPI / Swagger
- Docker & Compose
- React

---

### Backend API

GET /api/products

Query params: - filter - sort - onlyValid

---

### Security

- JWT stateless auth
- Protected endpoints: /api/products/\*\*

---

### Database

- PostgreSQL (container)
- Liquibase migrations

---

### Frontend

- Product list
- Filtering / sorting
- Error + loading states
- Invalid records highlighted

---

### Containerization

- backend
- postgres
- frontend

---

### Developer Workflow and commands

```bash
make build   # build Docker images
make run     # build and start containers (detached)
make stop    # stop and remove containers
make logs    # follow container logs
make reset   # stop containers and remove volumes
```

---

## Scope

### Data Ingestion & Normalization

- Read CSV and JSON
- Normalize into unified model:
  - sku
  - name
  - manufacturer
  - finalPriceHuf
  - stock
  - ean
  - updatedAt
  - source
  - valid
- Handle:
  - price conversion (net ↔ gross)
  - missing fields
  - duplicates (SKU)
  - null values

---

## Acceptance Criteria

- Both CSV and JSON data sources are successfully read and processed
  on application startup
- All records are transformed into the unified product model
- Price conversion is correct and consistent across all records
- Duplicate products (based on SKU) are resolved deterministically
- Invalid or incomplete records are marked with `valid=false`
- Data is persisted into PostgreSQL using Liquibase-managed schema
- API endpoint `/api/products`:
  - returns normalized data
  - supports filter, sort, and onlyValid query parameters
- JWT authentication is enforced on protected endpoints
- React frontend:
  - fetches data from backend API
  - displays product list
  - supports filtering and sorting
  - clearly indicates invalid records
- Full system starts successfully with `make run` and is usable
  without manual setup

---

## Definition of Done

- Backend:
  - Clean layered architecture (controller/service/repository)
  - Proper DTO usage and separation of concerns
  - Error handling implemented
- Database:
  - Liquibase migrations automatically applied on startup
  - Schema versioned and reproducible
- API:
  - OpenAPI/Swagger UI available and accurate
  - Endpoints documented
- Security:
  - JWT authentication implemented and validated
- Frontend:
  - Functional UI with basic UX (loading, error, empty states)
- DevOps:
  - Docker Compose setup works from fresh clone
  - Makefile commands fully functional
- Documentation:
  - README present with setup instructions
- System:
  - Application starts without errors
  - No manual steps required after clone
