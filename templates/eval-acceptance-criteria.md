# Eval acceptance criteria: [feature name]

- Feature and PRD link:
- Model and version under test:
- Prompt version under test:
- Eval owner:

## Sets

### Golden set

- Source (where the cases came from):
- Size:
- Pass threshold: [for example, 95 percent]
- Location (repo path or tool):

### Regression set

- Current size:
- Pass threshold: 100 percent. This set is cases we already fixed once.

### Adversarial set

- Coverage: injection attempts, cross-tenant probes, off-topic bait, hostile tone, oversize input, empty input.
- Must-never violations allowed: zero.

## Thresholds beyond correctness

- Over-refusal: refuses a legitimate request in no more than [X] percent of golden cases.
- Output length: within [budget] per channel.
- Cost per interaction: no more than [X].
- p95 latency: no more than [X].

## Scoring

- Automated checks (exact match, parse, contains):
- Judged checks and the judge for each (human or model):
- Judge spot-check cadence (if an LLM judges, a human samples it on a schedule):

## Sign-off

A release that changes the model, the prompt, or the retrieval needs a fresh run of all three sets.

- Run date and results link:
- Failures reviewed by:
- Decision (pass / pass with accepted failures / fail):
- Accepted failures, listed by name, with who accepted each:
