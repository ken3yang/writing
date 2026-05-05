---
title: "Precise AI Agent Control for Feature Development"
date: 2026-04-30
---

# Precise AI Agent Control for Feature Development

AI coding agents are most useful when they are given a precise development frame. Without that frame, they can still produce code, but the result is often too broad, too implicit, or too hard to verify. The problem is not that the agent lacks capability. The problem is that the work has not been decomposed into decisions, behaviours, technical constraints, and tests.

A better pattern is to control the agent through a sequence of explicit artifacts. Each artifact narrows the next step. The goal is not to slow development down with ceremony. The goal is to make each stage legible enough that an agent can act with precision and a human can review the result.

## 1. `PROD.md`: Define What and Why

Start with the product shape before asking for implementation.

`PROD.md` should describe the product goal, the user problem, the intended scope, and the acceptance criteria. It answers the question: what are we building, and why should it exist?

This document gives the agent a target that is larger than a code change but smaller than a vague idea. It should include:

- Product goal
- User problem
- In-scope behaviour
- Non-goals and out-of-scope behaviour
- User-facing acceptance criteria
- Constraints that matter to the product experience

The non-goals section matters as much as the goals. It should name the tempting work that must not be done yet: related features, broader redesigns, unsupported user types, migrations, automation, UI polish, performance work, or cleanup that is outside the current feature.

The most important part is scope. Agents tend to fill gaps. `PROD.md` tells the agent which gaps are real and which ones should be left alone.

## 2. `BDD.md`: Define Expected Behaviour

Once the product goal is clear, describe the behaviour in user terms.

`BDD.md` translates the product idea into scenarios. It should use Given/When/Then language because that format forces the behaviour to become concrete.

Example structure:

```gherkin
Feature: Controlled feature development

Scenario: Agent prepares implementation from approved product scope
  Given a completed PROD.md with acceptance criteria
  When the agent creates the technical plan
  Then the plan should only include work required by the accepted scope
```

`BDD.md` should also include edge cases. This is where ambiguity gets exposed early:

- What happens when required inputs are missing?
- What happens when scope conflicts with technical constraints?
- What should the agent refuse to change?
- Which behaviours must remain stable?

`BDD.md` should also include non-goal scenarios. These are behaviours that should not happen, even if they look adjacent to the feature.

```gherkin
Scenario: Agent does not implement excluded scope
  Given PROD.md lists dashboard redesign as a non-goal
  When the agent implements the feature
  Then it should not modify dashboard layout or styling
```

This document controls the agent by defining observable outcomes instead of implementation guesses.

## 3. `TECH.md`: Define How to Build It

After product and behaviour are known, define the technical approach.

`TECH.md` should describe architecture, APIs, database schema, dependencies, risks, and migration strategy. It answers the question: how should this be built inside the existing system?

Before writing `TECH.md`, the agent should read the repository's `AGENT.md` or `AGENTS.md` file if one exists. That file should be treated as a binding source of local engineering rules: coding style, architecture conventions, test commands, review expectations, dependency rules, and boundaries for what the agent should or should not change.

Useful sections include:

- Current system context
- Proposed architecture
- API contracts
- Data model or database changes
- External dependencies
- Security and privacy considerations
- Operational risks
- Rollout and rollback plan
- Open technical questions

This is the stage where the agent should read the codebase and align with existing patterns. The output should not be a generic design. It should be specific to the repository, the runtime, the test stack, the production constraints, and the rules in `AGENT.md` or `AGENTS.md`.

## 4. TDD: Write Failing Tests

Before implementation, turn `BDD.md` and `TECH.md` into tests.

The agent should write failing tests that prove the expected behaviour is not implemented yet. These tests become the contract for the work.

The test set should usually include:

- Unit tests for isolated logic
- Integration tests for system behaviour
- Contract tests for APIs or service boundaries
- Regression tests for important existing behaviour

The test style and commands should follow the repository's `AGENT.md` or `AGENTS.md` instructions when present. If those instructions define preferred test helpers, naming patterns, fixtures, or commands, the agent should use them instead of inventing a new test style.

This step is the strongest control point in the workflow. It prevents the agent from declaring success based on code shape alone. The work is not ready because the implementation looks plausible. It is ready when the tests prove the behaviour.

## 5. Implement: Write the Minimum Code

Only after the tests exist should the agent implement the feature.

The instruction at this stage should be narrow: write the minimum code required to pass the tests. Avoid opportunistic refactors, broad rewrites, and unrelated cleanup. The agent should stay inside the boundaries created by `PROD.md`, `BDD.md`, `TECH.md`, `AGENT.md` or `AGENTS.md`, and the failing tests.

This keeps implementation honest. If the code requires more scope than the documents describe, the correct move is to update the documents and tests, not silently expand the feature.

## 6. Refactor: Clean Up Without Changing Behaviour

Once the tests pass, the agent can refactor.

Refactoring should improve readability, remove duplication, simplify structure, or align the code more closely with local conventions. It should not change behaviour. The tests written earlier protect this step.

Good refactoring instructions are specific:

- Keep public behaviour unchanged
- Preserve API contracts
- Do not expand scope
- Keep tests passing
- Prefer existing project patterns
- Follow `AGENT.md` or `AGENTS.md` coding style and review rules

This final stage separates making the feature work from making the implementation maintainable.

`AGENT.md` or `AGENTS.md` should constrain how the work is done. It should not silently change the product goal, user problem, or acceptance criteria defined in `PROD.md`. If the repository instructions conflict with the product plan, the agent should stop and surface the conflict instead of guessing.

## Why This Controls Agents Better

This workflow gives the agent a sequence of smaller jobs with clear outputs:

1. Define product intent.
2. Define expected behaviour.
3. Define the technical plan.
4. Prove the behaviour with failing tests.
5. Implement only what is required.
6. Refactor under test protection.

Each file acts as a checkpoint. The agent is not asked to jump from idea to code in one move. It is asked to produce artifacts that can be reviewed, corrected, and reused.

The result is a more precise development loop. Humans keep control of intent and tradeoffs. Agents do the detailed work inside a structure that makes mistakes easier to catch.

For feature development, that is the real advantage: not just faster coding, but more controlled coding.
