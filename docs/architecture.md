# Architecture

This document records the agreed MVP design. The [roadmap](roadmap.md) tracks
implementation. The [OpenAPI specification](openapi.yaml) describes the
implemented API. Planned endpoints and database details remain drafts until
reviewed for their respective milestones.

## System boundaries

One repository will contain a React frontend and a Spring Boot modular monolith.
The backend runs as one Java process and owns one PostgreSQL database. This
keeps deployment simple and lets a ticket change and its history entry commit
in one database transaction.

```mermaid
flowchart LR
    Browser["React in the browser"] <-->|"HTTP / JSON"| Security["Spring Security"]
    Security <--> API["Spring MVC controllers"]
    API <--> Services["Application services and domain rules"]
    Services <--> Repositories["Spring Data JPA repositories"]
    Repositories <--> Database[("PostgreSQL")]
```

### Backend

Organize Java packages by feature. Add API, application, domain and persistence
packages within a feature as responsibilities emerge.

| Module | Owns | Responsibility |
| --- | --- | --- |
| `identity` | `users` | Registration, authentication, sessions, account status and roles |
| `ticket` | `tickets` | Customer views, queue, access rules, assignment, priorities and transitions |
| `comment` | `comments` | Conversation and authorship, using ticket access rules |
| `audit` | `ticket_events` | Append and read ticket history in chronological order |

Controllers validate request DTOs with Bean Validation. Application services
coordinate authorization, domain rules, persistence and transactions.
Repositories handle data access. Response DTOs define which fields leave the
backend. JPA entities stay internal.

Modules use each other's application methods. For example, `comment` asks
`ticket` whether the current user can comment. The ticket API checks visibility
before reading history from `audit`. A failed history write rolls back the
associated business change.

### Frontend

Use React and TypeScript with feature areas for authentication, tickets,
comments and administration. React Router maps pages to URLs. A shared Fetch
client handles JSON, session expiry, CSRF headers and API errors. Keep form
state close to its components and scope styles with CSS Modules.

The English UI will include sign-in and registration, a customer list and
creation form, a shared ticket detail page, the agent queue and user management.
Each page should support keyboard navigation and narrow screens, with explicit
loading, empty and error states where applicable.

## Business rules

Each user has one role. Public registration always creates a `CUSTOMER`.
Administrators control elevated roles. The initial administrator provisioning
procedure must be agreed before privileged accounts are introduced.

| Action | CUSTOMER | AGENT | ADMIN |
| --- | --- | --- | --- |
| Create a ticket | Yes | No | No |
| Read tickets, comments and history | Own tickets | Entire queue | All tickets |
| Assign a ticket | No | Claim an unassigned ticket for self | Assign or reassign |
| Set priority | At creation, up to HIGH | Assigned tickets | All tickets |
| Add a comment | Own tickets | Assigned tickets | All tickets |
| Start work or mark resolved | No | Assigned tickets | All tickets |
| Close a resolved ticket | Own tickets | No | All tickets |
| Manage accounts and roles | No | No | Yes |

**Closed tickets are read-only for everyone.** This rule takes precedence over
the table. The MVP excludes ticket deletion, reopening, private notes and
comment editing or deletion.

Customers choose `LOW`, `MEDIUM` or `HIGH`. An assigned agent or an administrator
can also set `CRITICAL`.

| From | To | Preconditions |
| --- | --- | --- |
| New ticket | `OPEN` | The authenticated customer becomes the requester. The ticket starts unassigned. |
| `OPEN` | `IN_PROGRESS` | An assignee exists and the actor can start work. |
| `IN_PROGRESS` | `RESOLVED` | The actor can mark the ticket resolved. |
| `RESOLVED` | `CLOSED` | The actor is the requester or an administrator. |

Assignment and starting work are separate actions. Reject all other status
transitions. Apply the same visibility rules to ticket lists, individual
tickets, comments and history, including requests made outside the UI.

## Data model

```mermaid
erDiagram
    USERS ||--o{ TICKETS : requests
    USERS o|--o{ TICKETS : handles
    USERS ||--o{ COMMENTS : writes
    TICKETS ||--o{ COMMENTS : contains
    USERS ||--o{ TICKET_EVENTS : triggers
    TICKETS ||--o{ TICKET_EVENTS : records
```

| Table | Columns |
| --- | --- |
| `users` | `id`, `email`, `password_hash`, `role`, `enabled`, `created_at` |
| `tickets` | `id`, `title`, `description`, `status`, `priority`, `requester_id`, `assignee_id`, `created_at`, `updated_at` |
| `comments` | `id`, `ticket_id`, `author_id`, `body`, `created_at` |
| `ticket_events` | `id`, `ticket_id`, `actor_id`, `event_type`, `details`, `created_at` |

Use `BIGINT` primary keys and foreign keys for user and ticket references.
Only the assignee is optional among these references. Enforce unique normalized
email addresses, required fields and allowed role, status and priority values
in PostgreSQL. Disabling an account preserves its existing references.

Use timestamps with time zone. Store event-specific details in `JSONB`, such
as the previous and new status. Record creation, assignment, status changes,
priority changes and comment additions. Keep comment text in `comments`.

Flyway owns schema evolution. Review column limits, constraints and indexes
for the customer list and agent queue alongside the relevant migrations.

## Session and access control

Spring Security authenticates users against adaptive password hashes via
`PasswordEncoder`. The browser receives a session ID in an `HttpOnly` cookie
with an explicit `SameSite` policy and `Secure` over HTTPS. Server-side sessions
fit the single browser client and single backend instance.

Protect state-changing requests, including login and logout, with CSRF tokens.
The client obtains a token before its first write and refreshes it after login
and logout. Invalidate affected sessions after account blocking or role changes.
The server checks permissions on every protected operation.

## REST API

### Implemented health check

For `GET /api/health`, Spring MVC calls `HealthController.getHealth()` and
serializes the returned `HealthResponse` record as `{"status":"UP"}`. The
controller needs no service or repository because the check only confirms
that the HTTP layer responds. It does not check database connectivity.

### Planned endpoints

All paths in the table are relative to `/api`.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/auth/register`, `/auth/login`, `/auth/logout` | Register, sign in or sign out |
| GET | `/auth/me`, `/auth/csrf` | Current user or CSRF token |
| GET, POST | `/tickets` | List visible tickets or create a ticket |
| GET | `/tickets/{id}` | Read a ticket |
| PATCH | `/tickets/{id}/assignee` | Claim or assign a ticket |
| PATCH | `/tickets/{id}/status`, `/tickets/{id}/priority` | Change status or priority |
| GET, POST | `/tickets/{id}/comments` | Read or add comments |
| GET | `/tickets/{id}/events` | Read history |
| GET | `/admin/users` | List users |
| PATCH | `/admin/users/{id}/role`, `/admin/users/{id}/enabled` | Change role or account state |

For example, the creation form sends `title`, `description` and `priority`.
The backend derives the requester from the session, sets `OPEN`, saves the
ticket and records its creation. The client receives `201 Created` and a ticket
DTO, then opens the detail page.

Proposed errors use Spring `ProblemDetail` with a stable application code.
Use `400` for invalid input, `401` for missing authentication, `403` for
forbidden actions, `404` for missing or invisible tickets and `409` for state
conflicts. Review request bodies, pagination, filters, error fields and the
CSRF exchange before implementing each contract.

## Delivery and verification

Use Java 21, Spring Boot 4.x and the Maven Wrapper. Let Spring Boot manage
JUnit 6 and related dependencies. Verify exact versions before installation.
Use unit tests for business rules, MockMvc for HTTP and authorization, and
Testcontainers with PostgreSQL for migrations, queries and rollback behavior.
Exercise the critical workflow in a browser and run builds and tests in
GitHub Actions as they become available.

During development, Vite proxies `/api` to Spring Boot and Docker Compose runs
PostgreSQL. For the planned demo, Nginx serves the frontend and forwards
`/api` to the backend under the same origin. Use fictional data and environment
variables for secrets. Public hosting is optional.
