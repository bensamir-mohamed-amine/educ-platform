# Technology Stack

## 1. Purpose

This document defines the technologies selected for the project, their responsibilities and the rules governing their adoption and maintenance.

It is the source of truth for technology choices. Exact implementation details belong in the relevant configuration files and Architecture Decision Records (ADRs).

## 2. Technology Selection Principles

Technology choices must:

- Support the project's architecture and product requirements.
- Prefer mature, actively maintained and well-documented solutions.
- Prefer free and open-source development tools and dependencies.
- Be compatible with the existing technology stack.
- Provide clear value without introducing unnecessary complexity.
- Be reasonably replaceable to avoid unnecessary vendor lock-in.

Infrastructure and hosting may involve paid services when justified.

A new technology must solve an identified problem. It must not be introduced simply because it is popular or commonly used in enterprise environments.

## 3. Selected Technology Stack

The following table is the authoritative overview of the project's selected technologies and intended adoption stages.

| Area | Technology | Responsibility | Adoption |
|---|---|---|---|
| Backend language | Java | Backend and assessment engine development | Foundation |
| Backend framework | Spring Boot | Backend application | Foundation |
| Frontend | Angular | Web application | Foundation |
| Build system | Maven | Java builds and dependency management | Foundation |
| Database | PostgreSQL | Primary relational database | Foundation |
| Database migrations | Flyway | Versioned database schema management | Foundation |
| Identity | Keycloak | Identity and authentication | Early |
| Messaging | Apache Kafka | Event-driven communication | Progressive |
| Observability | OpenTelemetry | Application instrumentation and tracing | Progressive |
| Containerization | Docker | Application containers and local environments | Foundation |
| CI/CD | GitHub Actions | Automated build, testing and delivery | Foundation |
| Orchestration | Kubernetes | Container orchestration | Progressive |
| Infrastructure as Code | Terraform | Infrastructure provisioning | Progressive |

Adoption stages:

- **Foundation:** Introduced during repository and application initialization.
- **Early:** Introduced after foundational preparation, before or during early application development.
- **Progressive:** Introduced when the corresponding architectural or operational requirements are addressed.

The adoption stage describes intended timing, not the technology's importance.

## 4. Testing & Code Quality

Testing is a core engineering requirement. The following tools are selected for the project's testing and quality practices.

| Technology | Responsibility |
|---|---|
| JUnit 5 | Java automated testing |
| Mockito | Test doubles and isolated component testing |
| Testcontainers | Integration testing with real infrastructure |
| Playwright | Browser-based end-to-end testing |
| ArchUnit | Automated architecture and dependency rules |

Code formatting, static analysis and dependency vulnerability scanning must also be integrated into the development and CI workflows. Their exact tooling and configuration will be established during repository initialization.

Testing strategy and required test levels are defined in `architecture.md`.

## 5. Version Management

Exact versions must be verified against official sources when a technology is introduced or upgraded.

Version selection must consider:

- Active maintenance and security support.
- Compatibility with the rest of the stack.
- Breaking changes and migration effort.
- Long-term maintenance implications.

Selected versions must be explicitly pinned or managed through the appropriate project configuration files. Builds must be reproducible.

Major upgrades and significant compatibility changes must be evaluated before adoption and documented through an ADR when they affect architectural or long-term technology decisions.

## 6. Technology Evaluation & Changes

Before introducing a new technology or replacing an existing one, evaluate:

- License and openness.
- Maintenance and project health.
- Security and reliability.
- Compatibility with the existing stack.
- Operational and maintenance complexity.
- Exit and replacement cost.
- Learning and engineering value.

The Tool Radar is used to compare technologies and document evaluations.

Significant decisions must be recorded in ADRs. Once approved, this document must reflect the current selected stack.

Technology choices may evolve when new evidence justifies a change. Historical decisions remain traceable through ADRs.