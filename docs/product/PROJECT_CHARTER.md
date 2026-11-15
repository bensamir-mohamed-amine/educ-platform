# Project Charter

> **Version:** 1.1 &nbsp;|&nbsp; **Date:** November 2, 2026 &nbsp;|&nbsp; **Owner:** Mohamed Amine Ben Samir

---

> *This charter is short on purpose: what we are doing, why, and the rules we do not break. Details live in the documents listed at the end.*

---

## 🎯 Mission

Become a strong mid-to-senior enterprise full-stack engineer (Java, Spring Boot, Angular, databases, cloud-native delivery) by building a useful open-source learning platform with a reusable assessment engine.

---

## 🏆 Goals, in priority order

1. **Engineering growth and employability.** Be able to design, build, test, explain and operate enterprise-quality software independently.
2. **A useful product for real instructors and students.** The first user is an independent mathematics instructor of lycée students (the owner's father). The product is for independent instructors in general, not for him alone.
3. **An open-source assessment engine** that other Java developers can reuse.

> **Rule on Conflict:** When goals conflict, goal 1 wins. The pilot never weakens it.

---

## 📍 Starting point

3+ years of startup experience in Java, Spring Boot and Angular; a long break from coding; Kafka known only conceptually; no public portfolio; AI engineering still being learned. Gaps to close: enterprise practices (architecture boundaries, testing depth, security, observability, delivery), hands-on distributed systems, and public evidence of all of it.

---

## 🚀 Success at about six to seven months (at 20 hours a week)

- A public repository another developer can clone, run and understand in under 30 minutes.
- An assessment engine released as a versioned library with a documented API and meaningful tests.
- At least 10 ADRs, 3 design docs and 5 blameless postmortems.
- A working learner journey across Angular, Spring Boot, PostgreSQL and Kafka, with two extracted services and distributed tracing.
- One evaluated AI feature with security tests.
- A reproducible Kubernetes deployment with a demonstrated rollback.
- Interview readiness: 8 to 10 behavioral stories, coding and system-design fluency.
- Job applications running from now, not after the project.

---

## 📜 Principles

1. **Learn by building.** Every technology gets a real use case, an implementation, and evidence of understanding.
2. **Modular monolith first;** extract two services deliberately later.
3. **The assessment engine is its own module from day one,** with no Spring, JPA or HTTP dependency.
4. **Evidence, not dates, defines progress.** Adjust the schedule, not the quality.
5. **Depth over breadth.** Cut scope before quality.
6. **Security, testing and AI-assisted development are continuous,** not phases.
7. **AI is a tool, not an authority.** Review, verify, and stay accountable.
8. **Pragmatism over fashion.** Newer or more distributed is not automatically better.
9. **If you cannot explain it without notes or AI,** it is not done.
10. **Friendly users change polish,** never security or privacy.

---

## 🔍 Scope

* **Building:** a companion platform for classroom teaching (groups, document sharing, quizzes with automatic grading) plus the assessment engine.
* **Not building in v1:** video hosting, payments, live classes, a native mobile app, SCORM, a marketplace.

---

## 🛠 Priorities

### 🔹 Master — Core professional engineering skills
Java, JVM, Spring Boot, Spring Security, SQL, databases and transactions, Angular, TypeScript, RxJS, API design, software architecture, DDD, hexagonal architecture, system design, testing, security, performance, Git, code review, CI/CD, Docker, cloud-native fundamentals and maintainable design.

### 🔹 Implement and explain — Modern engineering practices
Kafka and event-driven architecture, distributed systems, microservices, failure handling, resilience patterns, Kubernetes, Terraform, cloud deployment, observability, OpenTelemetry, AI engineering, LLM integration, RAG, evaluation, AI security and AI-assisted software development.

### 🔹 Understand conceptually — Advanced or specialized topics
Service mesh, event sourcing, GraphQL, model fine-tuning and multi-agent systems. Move any of these into hands-on implementation when a concrete project need or learning objective justifies it.

---

## ✅ Definition of done

- **Feature:** acceptance criteria met; tests at the right level; authorization and tenant-isolation tests; safe migration; observable; self-reviewed; documented; explainable without notes.
- **Milestone:** working software, tests or measurements, an ADR or runbook, and a spoken explanation of the trade-offs.

---

## ⚖️ Decision rules

- The owner decides. Significant decisions are recorded as ADRs.
- A new technology must pass the add-a-technology test: what will I learn, where does it belong, how will I test it, what evidence will show I understand it.
- If behind, cut in this order: RAG and AI extras; depth of Terraform and GitOps; Angular polish beyond core flows; the second extracted service; the Maven Central release.
- **Never cut:** tests, security tests, ADRs, postmortems, interview preparation, job search.
- Do not reopen the overall architecture without new evidence.

---

## 🔒 Locked defaults

| Decision | Default |
| :--- | :--- |
| **Hours per week** | 20 |
| **Target role** | Mid-level Java/Angular full-stack with senior habits |
| **Cloud** | Local first; use a low-cost provider or paid server when a real environment is needed |
| **Development tools and dependencies** | No mandatory paid tools or services; prefer free and open-source options |
| **Hosting and infrastructure** | May be paid when needed; free tiers, credits and learning programs can be explored but are not required |
| **License** | Open; to be decided before public release |
| **Pilot hosting** | Small VPS candidate, confirmed by an ADR before the first pilot |
| **Student login method** | Open until the phase 1 design |

---

## 📂 Where things live

| Document | Purpose |
| :--- | :--- |
| `STATUS.md` | Current phase, verified progress, blockers, next task |
| `AGENTS.md` | Instructions every AI coding tool reads |
| `docs/roadmap.md` | Phases, deliverables, failure drills, exit evidence, calendar |
| `docs/architecture.md` | Technology baseline, modules, tenancy, security, testing, engine release policy |
| `docs/product/product-brief.md` | Users, first journey, scope, hypotheses, product milestones |
| `docs/pilot-track.md` | How and when the first instructor gets access, and the gates |
| `docs/ai-collaboration.md` | How we work with two AI assistants; adopted practices |
| `docs/tool-radar.md` | Build-versus-adopt options and the adopt check |
| `docs/learning/practice-plan.md` | Learning method, interview preparation, weekly rhythm, templates |
| `docs/adr/` | Decisions and their rationale |