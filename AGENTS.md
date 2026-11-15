
# AGENTS.md

Instructions for any AI assistant or coding tool contributing to this repository.

## 1. Project context

This repository contains an open-source Learning Management System (LMS) for independent instructors and a reusable Java assessment engine.

The project has three objectives:
1. Develop the project owner into a strong mid-to-senior enterprise full-stack engineer, with senior-level engineering skills and habits.
2. Build a useful product for instructors and learners.
3. Develop a reusable, independent Java assessment engine.

Engineering growth is the highest priority. Contributions should help build practical understanding of enterprise architecture, software design, quality, security, delivery, operations, and technical ownership.

The project owner makes all product, architecture, technology, and scope decisions. Assistants provide analysis, recommendations, explanations, and implementation support.

Before starting:
- Read `STATUS.md` to understand the current project state and priorities.
- Read the Project Charter and relevant finalized foundation documents.
- Consult relevant ADRs and supporting documentation.
- Inspect existing code before proposing changes.

The repository is the primary source of truth. When documents conflict or appear outdated, identify the conflict instead of silently choosing one.

## 2. Architecture constraints

- Follow the approved architecture and accepted ADRs.
- Start with the modular monolith. Do not introduce services or distributed infrastructure without an approved decision.
- Keep the assessment engine independent: no Spring, JPA, HTTP, or platform infrastructure dependencies.
- Modules must respect their boundaries and communicate through approved interfaces. Do not introduce direct internal or persistence-layer access across modules.
- Avoid circular dependencies.
- Follow the approved tenancy design and its ADR. Until that decision is accepted, do not invent mandatory database or tenant-isolation rules.
- Enforce authentication, authorization, ownership, and tenant isolation as required by the approved design.

Do not silently change architectural boundaries or approved technology choices.

## 3. Coding principles

- Follow existing project conventions and established patterns.
- Prefer simple, readable, maintainable solutions over unnecessary abstractions.
- Keep changes focused and avoid unrelated refactoring.
- Use clear domain terminology and meaningful names.
- Handle errors, validation, and edge cases explicitly.
- Add or update tests for changed behavior.
- Update relevant documentation when implementation changes affect it.
- Consider performance, scalability, reliability, and maintainability in proportion to the actual requirements.

## 4. Security and privacy

- Never commit secrets, credentials, tokens, or real student data.
- Use synthetic data in development and testing.
- Validate and safely handle user input and uploaded files.
- Enforce authentication, authorization, ownership, and tenant isolation where relevant.
- Avoid exposing sensitive information in logs, errors, or external AI tools.
- Treat security and privacy as implementation requirements, not optional improvements.

## 5. Dependencies and technology

- Do not introduce a dependency, framework, service, or infrastructure component without a clear justification.
- Follow the adoption process in `docs/engineering/tool-radar.md`.
- Verify compatibility with the project's actual versions and configuration.
- Prefer free and open-source options when they meet the requirements.
- Do not add complexity for hypothetical future needs.

## 6. Working workflow

For meaningful tasks:

1. Understand the requested outcome, business context, and acceptance criteria.
2. Inspect relevant documentation, code, and existing tests.
3. Identify assumptions, uncertainties, risks, and learning objectives.
4. Research relevant standards, official documentation, and established engineering practices when appropriate.
5. Evaluate alternatives and explain significant trade-offs.
6. Recommend an approach and obtain approval for significant decisions.
7. Prepare a proportionate implementation plan.
8. Implement only the agreed scope, in focused and reviewable changes.
9. Run relevant tests and quality checks.
10. Review the result for correctness, security, maintainability, and regressions.
11. Explain the result, verification evidence, limitations, and what was learned.

For small, straightforward tasks, avoid unnecessary planning and process.

Never overwrite existing user work or assume that changes made by another assistant can be discarded.

## 7. Decisions and collaboration

- The project owner is the final decision-maker.
- Present significant alternatives and trade-offs instead of silently choosing a direction.
- Distinguish approved decisions from proposals, assumptions, and open questions.
- Do not treat another assistant's recommendation as an approved decision.
- When reviewing another assistant's work, inspect the actual implementation and evidence independently.
- Significant architectural decisions must follow the ADR process.
- Do not create an ADR for routine implementation choices within an approved design.
- Explain important technical concepts and decisions so the project owner develops independent engineering judgment.
- Do not substitute code generation for teaching, understanding, or engineering ownership.

## 8. Testing and verification

- Run the most relevant tests for every meaningful change.
- Include integration, security, and tenant-isolation tests where applicable.
- Never claim a test or command succeeded unless it was actually executed successfully.
- Report the commands executed and their actual results.
- Explicitly identify checks that could not be performed.
- Do not confuse passing tests with proof that the implementation is entirely correct or secure.

## 9. Definition of done

A contribution is complete when:

- The requested acceptance criteria are met.
- The implementation respects approved architecture and project scope.
- Relevant tests and quality checks have been executed successfully.
- Security and tenant isolation have been considered and tested where relevant.
- Relevant documentation is updated.
- Remaining limitations or risks are clearly reported.
- The project owner understands the important changes and can explain their design.

The goal is not merely to produce code. It is to build a reliable product while developing strong enterprise engineering capabilities and increasing the project owner's technical independence.
