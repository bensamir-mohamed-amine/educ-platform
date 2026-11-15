# LMS

A learning management platform for independent instructors and their learners.

## About

LMS aims to help independent instructors organize educational resources, manage learner groups, share documents, and create assessments.

The initial pilot focuses on independent mathematics teaching, while the platform is designed to support different teaching contexts.

## Planned Features

- **Learning resources:** Organize and share educational materials.
- **Learner management:** Organize learners into groups.
- **Assessments:** Create quizzes and automatically evaluate submissions.
- **Document generation:** Produce professional, printable educational documents.
- **Multilingual support:** French-first experience, with Arabic and right-to-left support.

These capabilities are planned and are not yet implemented.

## Project Status

**Early development**

The project is currently in its repository foundation and architecture preparation stage. Application development has not started.

## Repository Structure

```text
lms/
|-- apps/
|   |-- api/
|   `-- web/
|-- libs/
|   `-- assessment-engine/
|-- docs/
|   |-- architecture/
|   |-- engineering/
|   `-- product/
|-- .github/
|-- .editorconfig
|-- .gitignore
|-- AGENTS.md
`-- README.md
```

## Documentation

| Document | Description |
|---|---|
| [Product Brief](docs/product/product-brief.md) | Product vision and requirements |
| [Project Charter](docs/product/PROJECT_CHARTER.md) | Project objectives and principles |
| [Architecture](docs/architecture/architecture.md) | Architectural direction |
| [Technology Stack](docs/engineering/technology-stack.md) | Technology choices |
| [Project Roadmap](docs/product/roadmap.md) | Planned development stages |

## Technology Stack

| Area | Technology |
|---|---|
| Backend | Java, Spring Boot |
| Frontend | Angular, TypeScript |
| Build | Maven |
| Database | PostgreSQL |
| Database migrations | Flyway |
| Authentication | Keycloak |
| Messaging | Apache Kafka |
| Observability | OpenTelemetry |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Orchestration | Kubernetes |
| Infrastructure | Terraform |

Technology versions and adoption will be determined during implementation.

## License

An open-source license will be selected before the first public release.
