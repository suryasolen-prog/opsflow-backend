# OpsFlow Backend

OpsFlow is the REST API for the OpsFlow project and task management application. It provides authentication, project and task data, project membership, and role-based authorization.

## Technology stack

- Java 21 and Spring Boot
- Spring Web MVC, Spring Data JPA, Spring Security
- PostgreSQL and Flyway migrations
- JWT authentication (JJWT) and BCrypt password hashing
- Bean Validation and SpringDoc OpenAPI / Swagger UI
- Maven, JUnit 5, and Spring Boot Test
- Docker

## Core capabilities

- JWT-based login and protected API routes
- User administration
- Project and project-member management
- Task creation, assignment, updates, and listing
- Request validation and consistent exception handling
- Versioned database schema migrations
- OpenAPI documentation and health endpoint

## Roles and access

The application defines four roles: `ADMIN`, `MANAGER`, `DEVELOPER`, and `TESTER`.

- **ADMIN:** administrative access, including user management and project/task operations.
- **MANAGER:** project and task management; user administration is restricted.
- **DEVELOPER / TESTER:** access is scoped to assigned project data. They can view projects, tasks, and team information permitted by project membership; write operations are restricted by backend authorization.

The backend is the authority for permissions. Hiding a control in the frontend is not a security boundary.

## Authentication

Login:

```http
POST /api/auth/login
```

Use the returned JWT on protected requests:

```http
Authorization: Bearer <JWT>
```

Passwords are stored using BCrypt hashing.

## API route overview

| Area | Routes |
|---|---|
| Authentication | `POST /api/auth/login` |
| Users | `/api/users` and `/api/users/{id}` |
| Projects | `/api/projects` and `/api/projects/{id}` |
| Project members | `/api/projects/{projectId}/members` |
| Project tasks | `/api/projects/{projectId}/tasks` |
| Individual tasks | `/api/tasks/{id}` |

For the complete request/response contract, use the live OpenAPI documentation.

## Configuration

Set these environment variables in your local environment or deployment platform:

- `DB_USERNAME`
- `DB_PASSWORD`
- `JWT_SECRET`

See [`.env.example`](.env.example) for variable names. Replace all example values with your own credentials and a strong secret. Never commit real passwords, tokens, or secrets.

The application uses PostgreSQL and Flyway. Migration scripts are stored in `src/main/resources/db/migration/`. Hibernate validates the schema at startup; schema changes should be made through versioned Flyway migrations.

## Run locally

Prerequisites: Java 21 and a reachable PostgreSQL database.

On Windows:

```powershell
.\mvnw.cmd clean verify
.\mvnw.cmd spring-boot:run
```

On macOS/Linux:

```bash
./mvnw clean verify
./mvnw spring-boot:run
```

Configure the required environment variables before starting the application. The default local address is `http://localhost:8080`.

## API documentation and health

- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`
- Health: `GET /actuator/health`

## Architecture

The backend follows a layered structure:

- Controllers handle HTTP requests and responses.
- Services contain business rules.
- Repositories handle persistence.
- Entities map persisted data.
- DTOs define API payloads.
- Security components validate JWTs and enforce authorization.
- Exception handlers return consistent error responses.

## Verification

Run the automated checks with:

```bash
./mvnw clean verify
```

A previous recorded run completed with 54 tests and no failures or errors. Re-run the command against the current checkout before using that count as release evidence.

## Deployment

The production backend is hosted on Render:

- Service: `opsflow-backend`
- URL: https://opsflow-backend-pkrq.onrender.com

Set database and JWT values as Render environment variables. Do not place secrets in the repository. Free-tier services may sleep when idle, so the first request after inactivity can take longer.

## Related application

- Frontend repository: https://github.com/suryasolen-prog/opsflow-frontend
- Frontend application: https://opsflow-frontend-omega.vercel.app/
