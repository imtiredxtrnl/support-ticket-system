# Implementation roadmap

The [architecture](architecture.md) defines the target behavior. Each milestone
below has an observable outcome. Deliver working UI, HTTP and database changes
together when a feature crosses those boundaries.

## Milestone 2 in progress — Local startup

The design and repository setup are complete. Follow the [backend instructions](../README.md#run-the-backend)
to reproduce the completed checks.

- [x] Build the backend with the Maven Wrapper on Java 21 and pass the context test.
- [x] Start the JAR and confirm that the server responds on port 8080.
- [x] Verify that `GET /api/health` returns HTTP 200 and `{"status":"UP"}` with
  MockMvc and document the response in [OpenAPI](openapi.yaml).
- [ ] Start PostgreSQL with Docker Compose and connect the backend.
- [ ] Verify that Flyway runs against PostgreSQL.
- [ ] Start the React frontend and verify that Vite forwards API requests.

## Milestones and acceptance criteria

| # | Milestone | Acceptance criteria |
| --- | --- | --- |
| 0 | Design | Roles, lifecycle, module boundaries, stack and MVP scope are agreed. |
| 1 | Repository | The first commit on `main` contains the README, ignore rules, architecture and roadmap. |
| 2 | Local startup | Backend and frontend start from documented commands. The backend connects to PostgreSQL, Flyway runs and the first automated check passes. |
| 3 | Registration | A visitor can register through the UI. The database stores a password hash. Duplicate email and attempts to self-register as staff are handled safely. |
| 4 | Sessions | A user can sign in and out. Protected requests require authentication. Writes without valid CSRF protection fail. |
| 5 | Ticket creation | A customer creates an unassigned `OPEN` ticket. The server sets the requester and rejects invalid input, including customer-selected `CRITICAL`. |
| 6 | Customer list and detail | Tickets survive restart. A customer can list and open their tickets. A second customer cannot retrieve them by ID. |
| 7 | Agent queue | Agents can filter the queue and claim unassigned tickets. They can read other agents' tickets but cannot change them. Authorized staff can set `CRITICAL`. |
| 8 | Lifecycle and history | The UI supports all allowed transitions. Invalid transitions fail. History includes creation and assignment, and a failed event write rolls back the change. |
| 9 | Comments | A requester and assigned agent can exchange comments. Unauthorized access fails. Closed tickets reject all changes. |
| 10 | Administration | An administrator can manage roles, disable accounts and reassign tickets. Affected sessions lose access when permissions change. |
| 11 | Portfolio demo | A fresh checkout builds and runs from the README. CI passes. The demo includes fictional accounts, screenshots and a verified walkthrough. |

## Checks throughout development

- Add unit tests for domain rules and integration tests for HTTP, access control
  and PostgreSQL as each feature lands. Cover rejected actions and boundaries.
- Update [OpenAPI](openapi.yaml) with each HTTP contract change. Keep startup and
  test commands current. Add CI when the first build is available.
- Check forms, keyboard navigation, narrow layouts, loading, empty and error
  states with each user-facing change.
- Review the diff for secrets, personal data and unrelated files before committing.

## MVP walkthrough

1. A customer registers, signs in and reports a VPN problem.
2. A second customer cannot open the ticket, its comments or its history.
3. An agent finds the ticket, claims it and starts work.
4. The customer and agent exchange comments. The agent resolves the issue.
5. The requester closes the ticket. All roles can only read the closed ticket
   within their existing access rights.
6. An administrator reviews the recorded actions and demonstrates account
   controls using a separate demo account.

## After the MVP

Reopening, attachments, notifications, service-level targets, analytics,
advanced search, concurrent assignment handling and public hosting are
optional follow-up work. Select each extension separately.
