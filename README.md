# Support Ticket Management System

A web application for a support team to track customer requests from submission
to closure. Customers report problems, agents work through a shared queue, and
administrators manage accounts and assignments.

**Current status** — The Spring Boot backend serves `GET /api/health`.
The ticket API, database integration and frontend are planned.

## Run the backend

Use JDK 21. The Maven Wrapper downloads Maven and dependencies on the first
build, which requires internet access. This version runs without Docker or a
database.

If you have multiple JDKs on macOS, select Java 21 for both Maven and the
`java` command in this terminal.

```sh
export JAVA_HOME="$(/usr/libexec/java_home -F -v 21)"
export PATH="$JAVA_HOME/bin:$PATH"
```

From the repository root, check that the wrapper reports Java 21, run the
tests and build the executable JAR.

```sh
cd backend
./mvnw --version
./mvnw verify
```

After `BUILD SUCCESS`, start the server from the same directory.

```sh
java -jar target/backend-0.0.1-SNAPSHOT.jar --server.address=127.0.0.1
```

### Check the health endpoint

Wait for `Started BackendApplication`. In a second terminal, run the following
request.

```sh
curl -i http://127.0.0.1:8080/api/health
```

Expect **HTTP 200 OK** with `Content-Type: application/json` and this body.

```json
{"status":"UP"}
```

`UP` means the backend can answer HTTP requests. This check does not query a
database or other services. Press `Ctrl+C` in the server terminal to stop it.

### Run the tests

Run `./mvnw test` from `backend/` to check that the Spring application context
loads and that the health endpoint returns the expected status code, content
type and JSON body. MockMvc runs the HTTP check without starting a server.
On Windows PowerShell, use `.\mvnw.cmd` in place of `./mvnw`.

## Planned workflow

1. A customer reports a VPN connection problem and selects a priority.
2. An agent claims the ticket, starts work and asks for details in a comment.
3. The agent records the solution and marks the ticket as resolved.
4. The customer confirms the fix and closes the ticket. The conversation and
   change history remain available for review.

## Technology choices

| Area | In use | Planned |
| --- | --- | --- |
| Backend | Java 21, Spring Boot 4.2.1, Spring MVC, Maven Wrapper | Spring Security |
| Data | — | PostgreSQL, Spring Data JPA, Hibernate, Flyway |
| Frontend | — | React, TypeScript, Vite, React Router, Fetch API, CSS Modules |
| API | REST, JSON, OpenAPI | — |
| Testing | JUnit 6, Spring Boot Test, MockMvc | Mockito, Testcontainers |
| Local development and CI | — | Docker Compose, GitHub Actions |

## Documentation

- [OpenAPI specification](docs/openapi.yaml) describes the implemented endpoints.
- [Architecture](docs/architecture.md) covers module boundaries, data ownership,
  permissions and the proposed REST API.
- [Roadmap](docs/roadmap.md) defines acceptance criteria for each milestone.

## Demo data

The demo will use fictional accounts and tickets. Keep local credentials in
environment variables and use only placeholders in shared configuration examples.
