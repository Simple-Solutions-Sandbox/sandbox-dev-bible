## Task 1 – Product Form & CRUD

### Description

Implement a frontend product management flow for creating, editing, and deleting products through the backend API.

The UI must provide a product form with a few core fields, for example:

- SKU
- name
- manufacturer
- finalPriceHuf
- stock
- ean

The solution must work with the existing backend persistence model using PostgreSQL and Liquibase-managed schema. Any create, update, or delete action must be executed through the API and stored in the database correctly.

### Acceptance Criteria

- User can open a create product form from the UI
- User can create a new product with the required fields
- User can edit an existing product
- User can delete an existing product
- Form validation exists for required fields and basic invalid input
- After each successful operation, the list view is updated
- All data-changing operations work with the backend API and persist correctly in PostgreSQL

### Definition of Done

- Create/edit form implemented
- Delete action implemented
- Client-side validation implemented
- Success and error feedback visible in the UI
- CRUD flow works end-to-end with backend + PostgreSQL
- No direct frontend-only mock solution is used
