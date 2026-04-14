# Product Inventory Application

## Overview

Goal: build a Product Inventory system that ingests incompatible data
sources, normalizes them, and exposes them via a secured API with a
frontend UI.

---

## Specification

Full project requirements and tasks:

- [Base Specification](./specifications/base-spec.md)

### Frontend Tasks

- [Task 1 – Product Form & CRUD](./specifications/01-task-product-form-CRUD.md)
- [Task 2 – Export Filtered Products](./specifications/02-task-export-flitered-products.md)
- [Task 3 – Email Notification](./specifications/03-task-emial-notification.md)

---

## Tech Stack

### Backend

- Java 21
- Spring Boot 3
- Spring Security (JWT, stateless)
- Spring Data JPA
- Liquibase
- OpenAPI / Swagger (springdoc)

### Database

- PostgreSQL 16 (containerized)

### Frontend

- React (Vite-based)

### DevOps / Local Environment

- Docker
- Docker Compose
- Makefile-based workflow

---

## Architecture

Frontend (React) -> Backend (Spring Boot) -> PostgreSQL

---

## Features

- Data ingestion from CSV and JSON
- Data normalization
- REST API
- JWT-based security
- Product filtering and sorting
- Basic UI for product listing

---

## Local Development

### Prerequisites

- Docker
- Docker Compose
- Make

(No local Java, Node, or PostgreSQL required)

---

### Commands

```bash
make build   # build Docker images
make run     # build and start containers (detached)
make stop    # stop and remove containers
make logs    # follow container logs
make reset   # stop containers and remove volumes
```

---

## API

Base URL: http://localhost:8080\
Swagger UI: http://localhost:8080/swagger-ui.html

---

## Notes

- System must be runnable from a fresh clone
- No manual setup allowed
- All configs must be versioned

---

## Goal

- Understand full-stack development flow
- Learn container-based development
- Work with real-world data inconsistencies
- Apply clean architecture and best practices
