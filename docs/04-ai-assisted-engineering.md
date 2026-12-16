# 4 · Human-led, AI-assisted engineering

[← Decisions](03-decisions.md) · Next: [Verification →](05-verification.md)

MindTab is built by one engineer working with AI coding agents. I lead architecture, technical specifications, integration design and release decisions, using AI coding agents (Claude Code and Codex) for substantial implementation work under my review and acceptance.

[![Six stages. 1 Requirements and decisions, by me: scope and limits, risk level, definition of done. 2 Specification and architecture, drafted by agents and approved by me: criteria, contracts and ADRs. 3 Implementation by AI agents: parallel agents, scoped context, one branch each, tests with the code. 4 Independent review by another model in a fresh session, with findings graded P0 to P3. 5 Automated quality gates: tests, type checks, build and CI test gates on the exact commit. 6 Acceptance and release, by me: go or no-go on the evidence, with merge and deployment approved separately. A correction loop runs finding, fix, regression test and re-review until no P0 or P1 finding is open. A no-go, a failed condition or a wider scope stops the work and returns it to me.](../diagrams/ai-engineering-lifecycle.png)](../diagrams/ai-engineering-lifecycle.svg)

*The lifecycle used on MindTab. Cross-model review covers selected changes and phases, not every change.*

## Who does what

| Area | Me | AI agents and automation |
|---|---|---|
| Requirements | Scope, constraints, risk level, acceptance criteria | Draft options and questions |
| Architecture | Module boundaries and tenancy; approve decisions and contracts | Draft decision records and contracts for review |
| Implementation | Split the work, set the context, resolve conflicts | Write code and tests, each agent on its own branch |
| Review | Decide which findings block acceptance | A different model reviews in a fresh session |
| Release | Go / no-go; approve merge and deployment separately | Not delegated to agents |

## How the work is controlled

- **Written boundaries for agents.** One agent directive in every repository, risk levels for each piece of work, scoped authorisations with stop conditions, and a handoff registry so parallel agents do not collide.
- **Stop instead of improvise.** If a condition fails, the scope grows or the evidence does not match, the work stops and comes back to me.
- **Corrections are tested.** A review finding is fixed together with a regression test and reviewed again.
- **Release stays human.** Merge and deployment are separate approvals, given against an exact commit and recorded ([section 5](05-verification.md)).

## What this does not mean

- It is not "AI wrote it and I shipped it": the specifications, the architecture and the release decisions are mine, and nothing is accepted without the evidence in [section 5](05-verification.md).
- It is not "I typed every line": substantial implementation work is done by AI agents, under my review and acceptance.
- MindTab has no AI feature in production. This section is about how the software is engineered.
