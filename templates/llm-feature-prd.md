# PRD: [feature name]

- Owner:
- Status: draft / in review / approved
- Last updated:

## Problem

What users deal with today, in their words. One paragraph. If you cannot name a real user who has this problem, stop here.

## Users and usage

- Who uses this:
- How often, and in what moment:
- What they do today instead:

## Behavior spec

The core of an LLM feature PRD. Everything else serves this section.

### Must always

The behaviors that define the feature working. Specific and testable.

- Example: answers pricing questions using current prices from [source], never from model memory.

### Must never

The behaviors that end the feature. Each one becomes a zero-tolerance eval case.

- Example: never states another customer's information, under any prompt.
- Example: never confirms an action before the system of record confirms it.

### Hands off to a human when

Escalation is a feature requirement, not an apology.

- Example: the user asks twice for the same thing without resolution.
- Example: the request involves money above [threshold].

## Failure budget

LLM features fail at some rate. Decide what rate is acceptable, for what kind of failure, before building.

- Acceptable: [for example, a clumsy phrasing, a missed upsell]
- Budgeted: [for example, under X percent task failure, measured by eval set]
- Never acceptable: [the must-never list above]

## Eval plan

- Golden set source and size:
- Adversarial set source:
- Who scores, and how subjective cases are judged:
- Link to the eval acceptance criteria doc:

## Guardrails

- Tool allowlist (what the feature can do, enforced outside the model):
- Data boundary (what it can see, enforced in retrieval):
- Rate and spend caps:
- Kill switch location:

## Rollout

- Gates planned (sandbox, staging, shadow, pilot, scale) and any skipped, with reason:
- Pilot slice:
- Watch window and owner:

## Costs

- Expected cost per interaction:
- Monthly ceiling at projected volume:
- Latency budget:

## Open questions

- Question, owner, date needed:
