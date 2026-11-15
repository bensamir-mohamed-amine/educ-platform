# 🏛️ Architecture

> **Document de référence architectural**
>
> Définit les principes, contraintes et règles que toute contribution au projet doit respecter. Il sert de référence commune aux développeurs et aux agents IA.

---

## 01 · 🎯 Purpose & Documentation Boundaries

This document defines the architectural principles, constraints and design rules for the platform.

It describes the intended architecture and the rules that implementations must respect.

| Document             | Responsibility                                           |
| -------------------- | -------------------------------------------------------- |
| **Project Charter**  | Mission, priorities and non-negotiable principles        |
| **Product Brief**    | Product vision, users, capabilities and scope            |
| **Architecture**     | Architectural principles, constraints and design rules   |
| **Technology Stack** | Selected technologies, versions and adoption stages      |
| **ADRs**             | Rationale and history of significant technical decisions |
| **Roadmap**          | Implementation order and milestones                      |

**Documentation rule:** When an implementation decision changes the architecture, the relevant documentation must be updated.

---

## 02 · 🧭 Architectural Direction

### 2.1 Modular Monolith First

The initial platform backend will be built as a **modular monolith**.

The application will have clearly defined internal modules, explicit responsibilities and controlled dependencies.

We will not introduce microservices simply to follow a trend or imitate a large enterprise architecture.

A module may become a separate service only when there is a concrete justification:

- Independent scaling requirements.
- Independent deployment or operational requirements.
- A meaningful business or ownership boundary.
- Isolation requirements that justify the additional complexity.

> **Rule:** Service extraction must be documented through an ADR and must preserve clear domain boundaries.

### 2.2 Independent Assessment Engine

The assessment engine is a separate, reusable Java library.

It must:

- Remain independent of Spring, persistence frameworks, HTTP and infrastructure.
- Encapsulate assessment domain rules.
- Expose a documented and stable public API.
- Be usable by applications other than this platform.
- Be independently tested and versioned.

The platform may integrate the engine, but platform-specific concerns must not leak into it.

### 2.3 Architectural Style

We will use **domain-oriented modular design** and apply **Hexagonal Architecture** where it provides clear value.

The goal is to keep business rules independent from infrastructure and delivery mechanisms.

**Design principles:**

- Explicit module responsibilities.
- Clear boundaries between domain and infrastructure.
- Dependency inversion where appropriate.
- Small, cohesive interfaces.
- Simple designs that are easy to test and explain.

We will avoid unnecessary abstractions, speculative generalization and patterns without a concrete purpose.

---

## 03 · 🧩 Domain & Module Design

### 3.1 Modules Are Discovered, Not Guessed

The final business module structure is **not yet approved**.

We will identify modules through domain discovery and design, rather than deciding their names and responsibilities prematurely.

Before locking the initial module boundaries, we must understand:

- Main actors and their responsibilities.
- Core business capabilities and workflows.
- Business rules and invariants.
- Important domain concepts and relationships.
- Transaction boundaries and consistency requirements.
- Data ownership.
- Dependencies between business capabilities.

We will use domain modeling techniques, including DDD concepts where useful, to identify cohesive boundaries.

The resulting module design must be reviewed before substantial feature implementation.

### 3.2 Module Definition Requirements

Every approved business module must have:

| Requirement      | Expected definition                               |
| ---------------- | ------------------------------------------------- |
| Responsibility   | Clearly stated purpose                            |
| Domain ownership | Rules and data it owns                            |
| Public interface | Explicit exposed contracts                        |
| Dependencies     | Documented relationships with other modules       |
| Communication    | Defined interaction mechanism                     |
| Verification     | Tests protecting its boundaries where appropriate |

A module must not access another module's internal implementation or persistence structures directly.

Cross-module interaction must happen through explicitly exposed contracts, interfaces or domain events, according to the use case.

### 3.3 Dependency Rules

- Dependencies must be intentional and documented.
- Business logic must not depend directly on infrastructure details.
- Circular module dependencies are not allowed.
- Shared code must not become an uncontrolled common module.
- Domain models must not be shared merely to avoid defining clear contracts.
- Module boundaries must be verifiable through automated architecture tests where practical.

---

## 04 · 🛠️ Technology & Infrastructure Direction

The selected technology stack and its exact versions are maintained in `technology-stack.md`.

The following technologies are part of the intended technical direction:

| Technology    | Intended role                  |
| ------------- | ------------------------------ |
| Java          | Backend language               |
| Spring Boot   | Backend application framework  |
| Angular       | Web application                |
| PostgreSQL    | Primary relational database    |
| Flyway        | Database schema migrations     |
| Keycloak      | Identity and access management |
| Kafka         | Event-driven communication     |
| OpenTelemetry | Distributed observability      |
| Docker        | Application containerization   |
| Kubernetes    | Container orchestration        |
| Terraform     | Infrastructure as code         |

### Adoption Principles

Technology adoption is progressive. Selecting a technology does not mean introducing it before its architectural prerequisites are ready.

- **Keycloak:** planned as an early integration, after repository initialization and foundational preparation.
- **Kafka:** introduced when the event-driven architecture phase begins, not as a replacement for simple in-process communication inside the initial modular monolith.
- **Kubernetes and Terraform:** introduced progressively as part of the cloud-native delivery path.

Exact versions, configurations, integration patterns and deployment choices must be verified and documented before implementation.

---

## 05 · 🗄️ Data Architecture & Tenancy

### 5.1 Tenant Model

An **organization is the platform's tenant boundary**.

An organization may represent:

- An independent instructor.
- A group of instructors, such as a training center.

A user may belong to multiple organizations. Their role and permissions are defined in the context of their membership.

Teachers, students and administrators must be modeled according to their organization membership and responsibilities.

The detailed membership model and authorization rules will be defined during domain and security design.

### 5.2 Data Isolation

Tenant-owned data must be isolated between organizations.

> **Security invariant:** A user must never access another organization's data without explicit authorization.

The initial database isolation strategy is expected to use a shared PostgreSQL database and schema, with tenant ownership represented explicitly in the data model.

The detailed enforcement strategy, including whether PostgreSQL Row-Level Security is appropriate as an additional defense, must be evaluated and recorded in an ADR before implementation.

Tenant isolation must be tested at application and data-access boundaries.

### 5.3 Database Rules

- PostgreSQL is the primary relational database.
- Database schema changes must be versioned and reproducible through Flyway.
- Data ownership must follow module boundaries.
- Cross-module data access must not bypass module contracts.
- Transactions must have explicit boundaries.
- Data consistency requirements must be understood before introducing asynchronous processing.

---

## 06 · 🔐 Security Architecture

Security is a continuous architectural concern, not a final implementation phase.

### 6.1 Authentication & Authorization

Authentication and authorization are distinct responsibilities.

**Keycloak** will provide the identity and authentication foundation.

The application remains responsible for enforcing business authorization, including:

- Organization membership.
- Role-based permissions.
- Resource ownership.
- Access to groups, educational resources and assessments.
- Student access to assigned activities and results.

> A valid authenticated identity does not automatically imply permission to access a resource.

### 6.2 Security Requirements

Every feature must consider:

- Authentication and authorization.
- Tenant isolation.
- Resource ownership and access checks.
- Input validation.
- Mass-assignment protection.
- Secure file upload and download.
- Sensitive data exposure.
- Appropriate auditability.

Uploaded files must be validated and stored outside the application's public web root. Malware scanning must be considered according to the upload architecture and deployment environment.

Security tests must cover unauthorized access and cross-tenant access attempts.

Threat modeling should be applied proportionally to the risk of each feature and to major architectural changes.

---

## 07 · 🧪 Testing & Quality Strategy

Testing must protect business behavior, architectural boundaries and security.

### 7.1 Testing Levels

| Test level             | Primary responsibility                                                |
| ---------------------- | --------------------------------------------------------------------- |
| **Unit tests**         | Domain rules and isolated business logic                              |
| **Integration tests**  | Persistence, framework integration and infrastructure adapters        |
| **API tests**          | Application contracts and authorization behavior                      |
| **Architecture tests** | Module boundaries and dependency rules                                |
| **End-to-end tests**   | Critical user journeys through the web application                    |
| **Engine tests**       | Independent verification of assessment engine behavior and public API |

PostgreSQL integration tests should use a real PostgreSQL instance through Testcontainers where appropriate.

The assessment engine must be testable without starting Spring or platform infrastructure.

### 7.2 Quality Gates

Automated CI checks should progressively enforce:

- Successful build.
- Automated tests.
- Architecture rules.
- Code formatting and static analysis.
- Dependency vulnerability checks.
- Container build and security checks where applicable.

> **Quality principle:** Coverage percentage alone is not a quality objective. Tests must provide meaningful protection for business rules, security and critical behavior.

---

## 08 · 📊 Observability & Reliability

Observability must be introduced from the beginning and improved as the architecture evolves.

The application should progressively support:

- Structured application logs.
- Relevant operational metrics.
- Distributed tracing.
- Correlation across asynchronous operations.
- Health and readiness checks.
- Meaningful error reporting.

**OpenTelemetry** is the intended instrumentation standard.

Asynchronous communication must account for:

- Delivery failures.
- Duplicate messages.
- Retries.
- Eventual consistency.

Reliability mechanisms must be introduced according to actual system needs, not speculatively.

---

## 09 · 🚀 Delivery & Deployment

Development and delivery practices must make the application reproducible and maintainable.

The project will progressively introduce:

1. Docker-based local development.
2. Automated CI/CD.
3. Reproducible deployment configuration.
4. Environment-specific configuration and secret management.
5. Container orchestration.
6. Infrastructure as code.

Kubernetes and Terraform belong to the progressive cloud-native delivery path. They must not delay the initial development of useful, tested application functionality.

Deployment, backup, recovery, monitoring and rollback procedures must be documented as the platform moves toward production.

---

## 10 · 📝 Architecture Decision Management

Significant architectural and technology decisions must be recorded as **ADRs**.

An ADR should explain:

| Element      | Description                               |
| ------------ | ----------------------------------------- |
| Context      | Problem or situation requiring a decision |
| Decision     | Chosen direction                          |
| Alternatives | Options considered                        |
| Consequences | Trade-offs and implications               |
| Status       | Current decision state                    |

### Decision Evolution

Decisions may evolve when new evidence justifies a change.

When a decision is superseded:

- The ADR history must be preserved.
- The current documentation must reflect the new approved direction.
- Affected implementation and documentation must be updated.

> **Important:** Proposals must never be presented as approved decisions.

---

## 11 · ✅ Architecture Validation Before Implementation

Before implementing the first substantial business features, we must establish:

- [ ] Repository structure and build conventions.
- [ ] Initial domain model and business module boundaries.
- [ ] Module dependency rules.
- [ ] Database and migration conventions.
- [ ] Authentication and authorization integration approach.
- [ ] Tenant isolation strategy.
- [ ] Automated testing and CI foundations.
- [ ] Local development and execution instructions.

**Keycloak integration** follows repository initialization and these foundational preparations.

Its integration must be validated against the application's actual identity, organization and membership model.

The architecture should be sufficiently defined to guide implementation, while leaving room for evidence-based evolution.

---

## 12 · 🔄 Change Policy

Architecture is not frozen.

Changes are allowed when supported by:

- New domain understanding.
- Concrete technical constraints.
- Measured operational evidence.
- Security or reliability requirements.
- Significant changes in product scope.

Changes must preserve the project's priorities: engineering quality, maintainability, security, testability and a useful product.

> **Final architectural objective**
>
> The objective is not to build the most complex architecture. It is to build an architecture that is **understandable, reliable, evolvable and appropriate to the product**.
