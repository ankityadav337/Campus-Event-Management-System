# Team 4 — Campus Event Management System: Shared Project Contract

**This document is the single source of truth.** Every contributor and every AI coding assistant must follow it. If the existing repository, database, or approved bootcamp requirement differs, stop and ask the Tech Lead before changing shared names or architecture.

## 1. Team ownership

| Person | Ownership |
|---|---|
| Tech Lead (you) | Architecture decisions, shared contracts, GitHub review/merge, integration, testing coordination and deployment |
| Database + Backend Developer (one person) | PostgreSQL schema/scripts/docs **and** Spring Boot/JPA/backend APIs/security/tests |
| Frontend Developer (one person) | React UI, Axios integration, frontend tests/build |

There is one combined DB+Backend owner. Do not assign separate database and backend branches or create duplicate database/backend projects.

## 2. Approved baseline technology

- Java 17 or 21; Spring Boot 3.x; Maven.
- Spring Web, Spring Data JPA, PostgreSQL Driver, Validation, Spring Security and JWT.
- PostgreSQL, administered using pgAdmin 4.
- React + Vite + JavaScript + Axios + Bootstrap.
- Git/GitHub; Postman for API testing.
- Local frontend: `http://localhost:5173`
- Local backend: `http://localhost:8080`
- PostgreSQL default port: `5432`
- API base path: `/api`

Do not independently upgrade to Spring Boot 4, change Java major version, introduce microservices, or add Redis/Kubernetes for the MVP. Confirm the exact Java/Spring versions already in the repository before changing them.

## 3. Database naming — important

The project has previously been configured locally with the database name **`campus_event_management`**. Use this as the agreed local database name unless the Tech Lead explicitly confirms that the team's existing PostgreSQL database has a different name. Every local machine may have its own database instance, but the database name and schema must be consistent.

The database developer must inspect the existing database and existing project files before writing or running destructive SQL. **Never drop or recreate an existing database just to make the code work.**

Local JDBC URL:
`jdbc:postgresql://localhost:5432/campus_event_management`

Local username/password are machine-specific and must never be committed.

## 4. Repository layout

```text
campus-event-management-system/
├── backend/                 # Spring Boot Maven project
├── frontend/                # React + Vite project
├── database/
│   ├── schema.sql
│   ├── sample_data.sql      # optional, clearly labelled test data
│   └── README.md
├── docs/
│   ├── PROJECT_CONTRACT.md
│   ├── API_CONTRACT.md
│   ├── DATABASE_SCHEMA.md
│   ├── ER_DIAGRAM.md
│   ├── TECH_LEAD_RUNBOOK.md
│   └── roles/
│       ├── DB_BACKEND_DEVELOPER.md
│       └── FRONTEND_DEVELOPER.md
├── postman/
├── .gitignore
└── README.md
```

Adapt to the existing repository if it already has a valid structure. Do not create nested `backend/backend` or `frontend/frontend` folders.

## 5. Required entities/tables and relationships

Required domain entities: `User`, `Venue`, `Event`, `Registration`, `DigitalPass`, `Attendance`.

Required SQL table names (unless an existing approved schema uses different names and the Tech Lead formally updates this contract):
`users`, `venues`, `events`, `registrations`, `digital_passes`, `attendance`.

Relationships:
- One user (ADMIN) can create many events (`events.created_by`).
- One venue can host many events (`events.venue_id`).
- One student user can have many registrations.
- One event can have many registrations.
- One registration has zero or one digital pass.
- One registration has zero or one attendance record.
- One admin user can mark many attendance records (`attendance.marked_by`).

Recommended logical columns (not permission to overwrite an existing schema):
- users: user_id, name, email, password_hash, role, created_at
- venues: venue_id, name, location, capacity
- events: event_id, title, description, venue_id, event_date, registration_deadline, capacity, created_by, status, created_at
- registrations: registration_id, user_id, event_id, registered_at, status
- digital_passes: pass_id, registration_id, pass_code, generated_at
- attendance: attendance_id, registration_id, marked_by, attendance_status, marked_at

Use SQL `snake_case`; Java class names PascalCase; Java properties and JSON names camelCase. Document actual column names, types, nullability, primary keys, foreign keys, unique constraints and indexes in `DATABASE_SCHEMA.md`.

Important constraints: unique user email; unique `(user_id,event_id)` registration; unique pass code; at most one pass per registration; at most one attendance row per registration; positive capacities; documented role/status values. Store BCrypt password hashes only, never plain-text passwords.

## 6. Business rules

Roles: `ADMIN`, `STUDENT`.
- Admin: create/update/manage events, view participants, mark attendance, view statistics.
- Student: browse events, register, view own registrations and digital passes.
- Registration must reject unknown/closed events, registrations after the deadline, full events and duplicate registrations.
- Backend must derive the student identity from the authenticated principal. Never trust a `userId` sent by the browser.
- Registration and digital-pass creation should be one transaction.
- Do not generate more than one pass or attendance record for a registration.
- Enforce rules in backend services and database constraints where appropriate.

## 7. API agreement

All endpoints use `/api`, JSON properties are camelCase, and date/time values use ISO-8601. See `API_CONTRACT.md`. The frontend must use the agreed paths and property names; it must not guess endpoints.

## 8. Configuration

Backend `application.properties` should read local settings from environment variables, for example:

```properties
spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/campus_event_management}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME:postgres}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true
server.port=${PORT:8080}
```

If the existing project already uses a safe equivalent configuration, preserve it. Do not put real passwords or JWT secrets in Git.

Frontend local `frontend/.env.local`:

```env
VITE_API_BASE_URL=http://localhost:8080/api
```

Commit only `.env.example` with placeholder values, never `.env.local`.

CORS must allow the exact local frontend origin `http://localhost:5173`; deployed origin is added during deployment.

## 9. Engineering rules

- Backend flow: Controller → Service → Repository.
- Use DTOs for API requests/responses; do not serialize JPA entities directly.
- React calls the backend REST API; React never connects directly to PostgreSQL.
- Keep API error responses consistent and do not expose password hashes/secrets.
- Do not commit `.env`, `.env.local`, passwords, JWT secrets, `node_modules`, `target`, build output, or IDE-specific workspace files.
- Do not use machine-specific absolute file paths.
- If a schema, package name, API route, or DTO mismatch appears, stop and report it to the Tech Lead. Do not silently invent a replacement.

## 10. Definition of integrated MVP

The project is not considered integrated until:
1. Approved SQL creates/updates the agreed schema on a clean local PostgreSQL instance.
2. Spring Boot connects to PostgreSQL and starts with Hibernate validation enabled.
3. React starts and retrieves event data from the backend.
4. Admin can create an event.
5. Student can register for an event and see a unique digital pass.
6. Duplicate, closed, expired and full-event registrations are rejected.
7. Admin can view participants and mark attendance.
8. The team verifies the saved records in PostgreSQL and tests the APIs in Postman.
