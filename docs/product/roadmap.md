# Project Roadmap

> **Planning horizon:** Approximately 6–7 months
> **Working capacity:** 20 hours per week
> **Progress rule:** Milestones are completed through evidence, not calendar dates.

---

## 1. Purpose

This roadmap connects two parallel journeys:

- **Product journey:** progressively build a useful educational platform for independent instructors and their students.
- **Engineering journey:** develop and demonstrate the professional skills required to design, build, test, secure, deploy and operate enterprise-quality software.

The engineering journey is driven by the product's needs. Each milestone should deliver a meaningful product capability while introducing concrete engineering challenges.

The roadmap is a sequence of outcomes and milestones, not a detailed task backlog. Implementation tasks belong in the development workflow; learning methods and weekly routines belong in the Practice Plan.

## 2. The product journey

The platform evolves around one central workflow:

1. An instructor prepares educational content.
2. The instructor generates a professional, printable document.
3. The instructor organizes content in a reusable library.
4. The instructor publishes resources to one or multiple student groups.
5. The instructor creates and assigns an online quiz.
6. Students complete assessments and receive results.
7. The instructor reviews student performance.

The assessment engine supports this journey but remains an independent Java library that other applications can reuse.

The first release prioritizes this complete, useful workflow over secondary features.

## 3. Milestones

### Milestone 0 — Engineering foundation and domain discovery

**Product outcome**

Establish the foundations needed to build the platform without committing prematurely to business module boundaries.

**Engineering journey**

Develop confidence with the current Java and Angular toolchain, establish professional repository practices, and translate the product brief into an initial domain model.

Focus areas:

- Java, Maven and Spring Boot foundations.
- Angular and TypeScript foundations.
- Git workflow, code review and repository organization.
- Initial automated testing and CI.
- Domain discovery: actors, workflows, business rules, invariants and data ownership.
- Initial database and migration conventions.
- Authentication, organization membership and tenant-isolation design.

**Key deliverables**

- Reproducible repository and local development environment.
- Backend and frontend application foundations.
- Automated build and test pipeline.
- Initial domain model and reviewed module boundaries.
- Initial architecture and security decisions recorded as ADRs.

**Exit evidence**

- A developer can clone, run and understand the repository in under 30 minutes.
- Build and automated checks run successfully.
- Initial business module boundaries and their dependencies are documented.
- Database, authentication and tenant-isolation approaches are sufficiently defined to begin business implementation.

---

### Milestone 1 — Content authoring and professional documents

**Product outcome**

An instructor can create and organize educational content and generate a professional, printable PDF.

This milestone establishes document creation and PDF generation as first-class product capabilities.

The initial authoring experience should support the content needed to prepare educational material, including text, exercises, questions, images and scientific formulas.

The PDF output should prioritize readability, print quality and predictable layout.

**Engineering journey**

Build strong foundations in full-stack application development through a real end-to-end feature.

Focus areas:

- Domain modeling and business logic separation.
- Spring Boot application structure and REST API design.
- Angular components, forms, state management and API integration.
- PostgreSQL relational modeling and transactions.
- Document composition and PDF generation.
- Scientific formula rendering.
- File handling, validation and storage.
- Input validation, authorization and error handling.
- Unit, integration and browser-level testing.

**Key deliverables**

- Initial educational content model.
- Instructor content authoring workflow.
- Professional PDF generation.
- Support for scientific formulas and required document elements.
- Document preview and download.
- Automated tests covering critical authoring and generation behavior.

**Exit evidence**

- An instructor can create educational content and produce a usable PDF without manual document formatting.
- Generated documents remain readable and printable.
- Core authoring and document-generation rules are tested.
- File access and ownership are protected.
- The implementation can be explained from the Angular interface through the backend and persistence layers.

---

### Milestone 2 — Educational library, organizations and groups

**Product outcome**

Instructors can organize, reuse and distribute educational resources.

The platform introduces the organizational structure needed for real classroom usage:

- Organizations as tenant boundaries.
- Instructors and administrators as organization members.
- Student accounts and group membership.
- Groups associated with academic years.
- A reusable educational library.
- Publishing resources to one or multiple groups.
- Students retaining their accounts when moving between academic years or groups.

**Engineering journey**

Develop reliable multi-tenant business workflows and strengthen the ability to design secure, maintainable application boundaries.

Focus areas:

- Domain relationships and ownership.
- Organization membership and authorization.
- Tenant isolation and access-control testing.
- Database constraints, indexes and query performance.
- Transaction boundaries and consistency.
- API contracts and pagination where needed.
- Angular application structure and responsive user experience.
- Integration testing with PostgreSQL and Testcontainers.
- Architecture tests and module dependency enforcement.

**Key deliverables**

- Organization and membership workflows.
- Group and academic-year management.
- Student membership.
- Educational library.
- Resource publishing and sharing with groups.
- Authorization and tenant-isolation tests.

**Exit evidence**

- An instructor can organize students into groups and manage academic years.
- Educational resources can be reused and published to multiple groups.
- Students can move between groups without losing their accounts.
- Cross-organization and unauthorized resource access are prevented by tested rules.
- Module ownership and cross-module interactions remain explicit.

---

### Milestone 3 — Online assessments and independent assessment engine

**Product outcome**

Instructors can create quizzes, assign them to groups, collect student answers, automatically grade supported question types and display results.

The assessment engine becomes a distinct, reusable Java library rather than platform-specific grading code.

The platform integrates the engine through its public API.

**Engineering journey**

Develop deeper Java and domain-engineering skills, with particular attention to reusable library design and correctness.

Focus areas:

- Assessment domain modeling and business invariants.
- Pure Java design and dependency boundaries.
- Public API design and versioning.
- Assessment lifecycle and attempt rules.
- Question and answer modeling.
- Grading strategies and deterministic evaluation.
- Validation and edge cases.
- Concurrency and data consistency where relevant.
- Advanced unit and integration testing.
- Library packaging, documentation and release practices.

**Key deliverables**

- Independent assessment engine module.
- Documented public API.
- Meaningful engine test suite.
- Initial supported question and answer types.
- Quiz creation and assignment workflows.
- Student assessment attempt workflow.
- Answer collection, automatic grading and results.
- Platform integration with the engine.
- First versioned engine release.

**Exit evidence**

- The engine can be built and tested without Spring, JPA, HTTP or platform infrastructure.
- Its public API is documented and usable independently.
- Assessment rules are protected by meaningful tests.
- An instructor can assign a quiz and review results.
- A student can complete an assigned quiz and receive a result.
- Another Java developer can understand how to use the engine from its documentation.

---

### Milestone 4 — Complete learner journey and first product validation

**Product outcome**

Bring the initial product capabilities together into a coherent experience for instructors and students.

The first teaching organization validates the actual workflow:

- Instructors prepare educational material.
- Instructors generate and share printable resources.
- Students access resources through their groups.
- Instructors assign online quizzes.
- Students complete assessments.
- Instructors review results.

The platform should be French-first, smartphone-friendly and usable on modest devices and connections. Arabic and right-to-left support remain design considerations.

The first pilot is deliberately limited. Its access, privacy, hosting and operational gates are defined in `pilot-track.md`.

**Engineering journey**

Move from implementing individual features to validating a complete application as a product.

Focus areas:

- End-to-end testing and critical user journeys.
- Security review and tenant-isolation verification.
- Usability and responsive behavior.
- Performance analysis and database optimization.
- Error handling and operational diagnostics.
- Deployment, backup and recovery.
- Technical documentation and runbooks.
- Feedback-driven development and production-quality practices.

**Key deliverables**

- Integrated instructor and student journeys.
- Critical end-to-end tests.
- French-first responsive experience.
- Security and privacy validation.
- Reproducible pilot deployment.
- Backup and restore procedure.
- Pilot feedback and documented improvements.

**Exit evidence**

- The initial end-to-end workflow works for the intended users.
- Critical user journeys and security boundaries are tested.
- The application can be deployed and recovered using documented procedures.
- Feedback from real usage has been translated into prioritized improvements.
- The pilot does not compromise engineering quality or the project's learning priorities.

---

### Milestone 5 — Distributed architecture and operational maturity

**Product outcome**

Evolve the platform's internal architecture where real requirements and learning objectives justify it.

The product should continue to deliver its core educational workflows. Infrastructure and architectural changes must not become a substitute for product progress.

**Engineering journey**

Develop practical experience with distributed systems, event-driven architecture, service boundaries and operational reliability.

Focus areas:

- Event-driven architecture and Kafka.
- Event contracts, delivery semantics and idempotency.
- Retries, duplicate messages and failure handling.
- Distributed tracing with OpenTelemetry.
- Observability across services.
- Service extraction and independent deployment.
- Resilience and operational failure scenarios.
- Container orchestration with Kubernetes.
- Infrastructure as code with Terraform.
- CI/CD, deployment strategies and rollback.

**Key deliverables**

- A justified event-driven workflow using Kafka.
- Two deliberately extracted services, selected after domain boundaries and operational needs are understood.
- Explicit service contracts and data ownership.
- Distributed tracing across the relevant application flow.
- Automated deployment pipeline.
- Reproducible Kubernetes deployment.
- Demonstrated rollback.
- Documented failure drills and postmortems.

**Exit evidence**

- Service boundaries are justified through documented decisions rather than arbitrary decomposition.
- The extracted services can be deployed and operated independently.
- Asynchronous workflows handle failures, retries and duplicate messages safely.
- Distributed traces make it possible to follow a request or business operation across services.
- A Kubernetes deployment can be reproduced and rolled back.
- Operational behavior and trade-offs can be explained without relying on notes or AI.

---

### Milestone 6 — Evaluated AI capability and engineering consolidation

**Product outcome**

Introduce one useful AI capability into the educational workflow, selected according to product value and available evidence.

A candidate is instructor-assisted question generation: the instructor provides educational context, reviews generated questions and decides what to include in a quiz.

AI output must remain subject to instructor approval. It must not silently become authoritative educational content.

**Engineering journey**

Develop practical AI engineering skills while consolidating the professional capabilities demonstrated throughout the project.

Focus areas:

- LLM integration and application boundaries.
- Prompt design and structured outputs.
- Evaluation datasets and measurable quality criteria.
- Failure handling and cost considerations.
- Prompt injection and untrusted input.
- Data privacy and secure AI integration.
- AI-assisted development practices and verification.
- Technical communication, system design and interview preparation.

**Key deliverables**

- One integrated AI capability.
- Defined evaluation criteria and representative test cases.
- Evaluation results and documented limitations.
- Security tests for relevant AI threats.
- Technical design and ADR documenting the integration.
- Final project documentation and engineering portfolio evidence.

**Exit evidence**

- The AI capability solves a defined product problem.
- Its quality is evaluated rather than judged through a few demonstrations.
- Security tests cover relevant risks.
- Limitations and failure modes are documented.
- The implementation can be explained, including its trade-offs and why AI is appropriate for the use case.

---

## 4. Continuous tracks

These activities run throughout the roadmap. They are not separate phases.

### 4.1 Engineering quality

Every milestone must include appropriate:

- Automated tests and quality checks.
- Security and authorization verification.
- Architecture and dependency discipline.
- ADRs for significant decisions.
- Technical documentation.
- Self-review and code review.
- Evidence that the implementation works.

### 4.2 Assessment engine

The engine is developed alongside the platform's assessment needs, but its boundaries remain independent from the beginning.

Its first release should provide a useful, documented Java API. Broader adoption by other Java developers is validated after that release.

### 4.3 Career and interview preparation

Career preparation starts immediately and continues alongside implementation.

Maintain regular practice in:

- Java coding and problem solving.
- System design and architecture discussions.
- Behavioral interview stories.
- Technical communication in English and French.
- Explaining project decisions and trade-offs.
- Job applications and feedback collection.

The public project becomes progressively stronger evidence as milestones are completed. Job applications must not wait for the project to be finished.

### 4.4 Engineering reflection

Record meaningful engineering evidence throughout the project:

- ADRs for significant decisions.
- Design documents for substantial technical problems.
- Blameless postmortems for failures and incidents.
- Failure drills for reliability and recovery.
- Demonstrations and explanations of completed milestones.

The objective is not to maximize document count. Each artifact must capture a real decision, learning outcome or operational lesson.

---

## 5. Milestone completion standard

A milestone is complete when all four dimensions are demonstrated:

| Dimension | Required evidence |
|---|---|
| **Product** | The promised capability works in a realistic user workflow. |
| **Engineering** | The implementation meets the relevant architecture, testing, security and quality expectations. |
| **Operations** | The capability can be run, diagnosed and maintained at the required maturity level. |
| **Understanding** | The owner can explain the design, implementation, trade-offs and failure modes independently. |

A milestone may take longer than expected. The response to schedule pressure is to reduce optional scope, not to bypass its quality or exit criteria.

## 6. Scope and sequencing rules

The roadmap must remain aligned with the Project Charter, Product Brief, Architecture and Technology Stack.

- Build the useful educational workflow before adding secondary product capabilities.
- Treat authoring and PDF generation as core product work.
- Keep the assessment engine independent throughout development.
- Discover and validate module boundaries before extracting services.
- Introduce Kafka for justified asynchronous communication, not ordinary in-process module interactions.
- Introduce Kubernetes and Terraform as part of operational maturity, not as prerequisites for the first useful product release.
- Introduce AI through a defined educational use case with measurable evaluation and security tests.
- Keep security, testing, interview preparation and job applications continuous.
- Revisit sequencing when new evidence justifies a change; record significant decisions.

The roadmap guides the order of outcomes. `STATUS.md` records current progress and the next concrete task. The Practice Plan defines how learning time is used. The Pilot Track defines the conditions under which real users receive access.
