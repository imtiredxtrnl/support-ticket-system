# Support Ticket Management System

A web application for a support team to track customer requests from submission
to closure. Customers report problems, agents work through a shared queue, and
administrators manage accounts and assignments.

**Current status** — The Spring Boot backend starts locally and has a test
that loads the Spring application context. The ticket API, database integration
and frontend are planned. There is no interactive demo yet.

## Run the backend

Use JDK 21. The Maven Wrapper downloads Maven and dependencies on the first
build, which requires internet access. This version runs without Docker or a
database.

If you have multiple JDKs on macOS, select Java 21 for this terminal with
`export JAVA_HOME="$(/usr/libexec/java_home -F -v 21)"`.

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

Wait for `Started BackendApplication`. In another terminal, check the response.

```sh
curl -i -H 'Accept: application/json' http://127.0.0.1:8080/
```

Expect **HTTP 404**. The server accepts requests, but the application has no
handler for `GET /` yet. Press `Ctrl+C` in the server terminal to stop it.

To run just the tests, use `./mvnw test` from `backend/`. On Windows PowerShell,
use `.\mvnw.cmd` in place of `./mvnw`.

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
| API | — | REST, JSON, OpenAPI |
| Testing | JUnit 6, Spring Boot Test | Mockito, MockMvc, Testcontainers |
| Local development and CI | — | Docker Compose, GitHub Actions |

## Documentation

- [Architecture](docs/architecture.md) covers module boundaries, data ownership,
  permissions and the proposed REST API.
- [Roadmap](docs/roadmap.md) defines acceptance criteria for each milestone.

## Demo data

The demo will use fictional accounts and tickets. Keep local credentials in
environment variables and use only placeholders in shared configuration examples.
