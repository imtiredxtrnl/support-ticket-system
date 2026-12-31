# Support Ticket Management System

A web application for a support team to track customer requests from submission
to closure. Customers report problems, agents work through a shared queue, and
administrators manage accounts and assignments.

**Project status** — The architecture and MVP scope are agreed. This repository
currently contains the design and implementation plan. Application code, build
scripts, automated tests and a runnable demo are still to come.

## Planned workflow

1. A customer reports a VPN connection problem and selects a priority.
2. An agent claims the ticket, starts work and asks for details in a comment.
3. The agent records the solution and marks the ticket as resolved.
4. The customer confirms the fix and closes the ticket. The conversation and
   change history remain available for review.

## Technology choices

| Area | Planned stack |
| --- | --- |
| Backend | Java 21, Spring Boot 4.x, Spring MVC, Spring Security, Maven Wrapper |
| Data | PostgreSQL, Spring Data JPA, Hibernate, Flyway |
| Frontend | React, TypeScript, Vite, React Router, Fetch API, CSS Modules |
| API | REST, JSON, OpenAPI |
| Testing | JUnit 6, Mockito, MockMvc, Testcontainers |
| Local development and CI | Docker Compose, GitHub Actions |

## Documentation

- [Architecture](docs/architecture.md) covers module boundaries, data ownership,
  permissions and the proposed REST API.
- [Roadmap](docs/roadmap.md) defines acceptance criteria for each milestone.

## Running, testing and demo

The first runnable milestone will include verified startup and test commands.
The demo will use fictional accounts and tickets. Keep local credentials in
environment variables and use only placeholders in shared configuration examples.
