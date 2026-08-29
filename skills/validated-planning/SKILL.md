---
name: validated-planning
description: Create or revise an implementation plan in docs/plans/, validate it with reviewer, consult oracle, resolve unclear questions with scout from code/history/docs, then restructure it into gated incremental phases and require final reviewer revalidation after implementation.
---

# Validated Planning

Use this skill when the operator wants a real implementation plan, not immediate coding.

## Core instruction

Fulfil this workflow exactly:

1. Write down the operator's plan in `docs/plans/`.
2. Validate with `reviewer` that the plan achieves what the operator wants to accomplish.
3. Consult the plan with the `oracle` subagent.
4. If anything remains unclear, try resolving the questions with `scout`.
5. When researching with `scout`, check whether the answer already exists in:
   - the code
   - git history
   - existing documentation
   - ADRs
   - PRDs
   - other plans
   - any other relevant docs
6. When the plan is solid enough, restructure it into incremental phases.
7. Make each phase an increment toward completing the plan.
8. End each phase with validation by tests, linters, validators, and the `reviewer` subagent.
9. Treat that validation as a hard prerequisite before proceeding to the next phase.
10. After all phases are implemented, revalidate the implementation with `reviewer` against the plan file and against project conventions.

## Goal

Produce a plan file under `docs/plans/` that:
- captures what the operator wants to accomplish
- is checked by `reviewer` for goal fit and completeness
- is checked by `oracle` for consistency and hidden gaps
- uses `scout` to resolve unclear questions from the codebase, git history, existing plans, ADRs, PRDs, and other documentation
- is restructured into incremental phases
- breaks each implementation phase into smaller implementation parts suitable for a weaker model
- requires implementation to be carried out by the `worker` subagent
- blocks later phases until the current phase passes tests, linters, validators, and `reviewer`
- requires final `reviewer` revalidation of the finished implementation against the plan file and project conventions

## Required context sweep

Before drafting or revising the plan, inspect the most relevant available sources.

Always check:
- related files in `docs/plans/`
- the current code for affected areas
- git history when prior rationale or attempts may matter
- nearby documentation relevant to the requested work

Also check these when they exist and are relevant:
- ADRs
- PRDs
- architecture docs
- design docs
- validation docs
- testing docs
- roadmap or scope docs

## Workflow

1. Restate the operator goal in your own words.
2. Decide whether to create a new file in `docs/plans/` or revise an existing one.
3. Draft the plan in `docs/plans/` early so the file becomes the working source of truth.
4. Ask `reviewer` whether the plan would achieve the operator's goal.
5. Ask `oracle` whether the plan is coherent, complete enough to execute, and aligned with existing decisions and conventions.
6. If anything remains unclear at any point, ask `scout` focused questions.
7. Use `scout` to look for answers in code, git history, ADRs, PRDs, existing plans, and other docs before inventing new structure.
8. Revise the plan with the findings.
9. Repeat the `reviewer` + `oracle` loop until the plan is solid enough to execute, and keep iterating with `oracle` before calling the plan solid.
10. Restructure the plan into incremental phases.
11. For each implementation phase, also split the work into smaller implementation parts that a weaker model can execute safely.
12. Require the implementation work for each phase to be carried out by the `worker` subagent.
13. Make each phase an implementation gate: do not proceed to the next phase until the current one passes its validation gate.
14. After implementation of all phases, run a final `reviewer` validation against:
    - the plan file
    - project conventions
    - any relevant local standards or guardrails

## Phase rules

Every phase must be a real increment toward completion, not a bucket of unrelated tasks.

For each phase include:
- phase objective
- value delivered by the phase
- affected paths or subsystems
- prerequisites or dependencies
- implementation notes
- smaller implementation parts suitable for execution by a weaker model
- explicit instruction that implementation is performed by the `worker` subagent
- explicit validation gate

Each validation gate must include:
- tests
- linters
- validators
- `reviewer` validation

State explicitly that the next phase starts only after the current phase passes its validation gate.

## Plan structure

Prefer a structure like:
- Objective
- Scope
- Non-negotiables
- Desired outcome
- Relevant context and references
- Assumptions and resolved findings
- Open questions
- Incremental phases
- Validation strategy
- Final acceptance criteria

## Research prompts for scout

Use `scout` when the plan is unclear in ways the project may already answer, for example:
- where a similar flow already exists
- which module or service owns a concept today
- whether an earlier attempt exists in git history
- whether an ADR, PRD, or design doc already settled a design question
- whether another plan already defined a compatible phase boundary
- which tests, linters, or validators are already the standard gate for the touched area

## Output requirements

When using this skill, produce:
- the plan file path under `docs/plans/`
- a short summary of the operator goal
- the main assumptions and resolved questions
- the reviewer verdict
- the oracle verdict
- the final phase list with validation gates
- the per-phase worker implementation breakdown
- the final implementation revalidation requirement

## Constraints

- Keep `docs/plans/` as the source of truth for the plan itself.
- Prefer tightening the plan with evidence over inventing new architecture.
- Reconcile the draft with existing decisions and documentation before calling it ready.
- If an expensive-to-reverse decision is still unsettled, call for an ADR or equivalent decision record before implementation spreads.
- Keep the phases incremental and reviewable enough to map to implementation slices later.
