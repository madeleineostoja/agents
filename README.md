# agents

Personal config for coding agents — global rules in `AGENTS.md` and custom skills under `skills/`.

## Subagent roles

- [Explore](agents/explore.md) — Trace a concrete question without changing the checkout or external services.
- [Review](agents/review.md) — Independently assess a stable candidate and report findings to the caller.

The `pi-subagents` extension discovers these files in `<Pi agent directory>/agents/`. The roles use the tools in a Pi setup with Pipkin installed. Set their model preferences in your Pi settings.

## Skills

- [commit](skills/commit/SKILL.md) — Package intended changes into coherent local commits or propose how to group them.
- [eval](skills/eval/SKILL.md) — Investigate agent behaviour or compare changes to skills, instructions and models. Invoke explicitly in Pi, e.g. `/skill:eval plan` or `/skill:eval this session`.
- [implement](skills/implement/SKILL.md) — Agree on an approach, implement and verify the change, then guide human review through local acceptance.
- [manual-test](skills/manual-test/SKILL.md) — Exercise changed browser flows locally and report existing E2E coverage without running automated tests.
- [plan](skills/plan/SKILL.md) — Work with the user to shape requirements, agree on a design and acceptance criteria, and split the work into delivery slices when useful.
- [pr](skills/pr/SKILL.md) — Draft or update PR text, or preview and publish a PR from existing commits.
