# TPM Templates for AI Features

Program management templates for AI work: a PRD built for LLM features, eval acceptance criteria, a launch gate document, and model-change release notes.

Standard PRD templates assume the feature either works or does not. LLM features do not give you that: acceptance criteria are distributions, failure is a budget rather than a bug count, and "done" includes behavior you must prove the feature will never exhibit. These templates bake that in, so the hard questions get asked at kickoff instead of at the incident review.

They come from running production AI agents and the delivery process around them. Plain markdown, no tooling. Copy, fill, delete what does not apply.

## The templates

- [llm-feature-prd.md](templates/llm-feature-prd.md): the PRD. Its backbone is the behavior spec: what the feature must always do, must never do, and when it hands off to a human.
- [eval-acceptance-criteria.md](templates/eval-acceptance-criteria.md): turns "it should work well" into named sets, thresholds, and a sign-off.
- [go-no-go-gate.md](templates/go-no-go-gate.md): one page per launch decision, with the evidence table and the risks someone actually accepted by name.
- [model-change-release-notes.md](templates/model-change-release-notes.md): what changed, what the evals say, what users may notice, and how to roll back. Write these even for "invisible" model swaps; those are the ones that surprise people.

## How they fit together

The PRD defines behavior, the eval criteria make the behavior testable, the gate doc decides the launch on that evidence, and the release notes record what shipped. If you use a staged release process, the gate doc pairs with [ai-release-readiness-framework](https://github.com/avilaricardoe/ai-release-readiness-framework), and model changes get [model-swap-checklist](https://github.com/avilaricardoe/model-swap-checklist).

Maintained by Ricardo Avila. I work as an AI delivery lead and senior TPM in Austin, TX; more at [512ai.co](https://512ai.co).
