# Controlled comparisons

Design the smallest comparison that could change the decision. Before seeing outputs, state what should improve, what must not regress and what would make you keep the baseline. Follow the approval and privacy boundaries in [Eval](../SKILL.md).

## Choose what to vary

| Question | Comparison |
| --- | --- |
| Is an edit better? | Current revision versus candidate, with the same invocation method. For a rule, change just that rule where feasible. |
| Is a skill worth keeping? | Remove only that skill versus offer it normally. If the user habitually invokes it, also consider explicit use against the same natural request without it. |
| Is discovery the problem? | Normal availability versus explicit invocation. Inspect the trace: explicit invocation also changes when and how instructions enter context. |
| Did a model change matter? | Same inputs, resources and task budget with the two models. Note differences in supported tools or reasoning effort. |

Don't run all variants by default. For a skill the user explicitly invokes, an edit comparison should usually invoke both versions explicitly. In an absent condition, give the underlying task, not a broken skill command.

## Construct the cases

Derive cases from real requests, corrections, successful recoveries and revision history. Supply the fixtures and expected outcomes yourself. Use the original answer as evidence, not an answer key.

- **Decision:** Stop immediately before a consequential response. Restore the same visible conversation prefix and relevant evidence for each variant. Ask for the next response or action. This can test whether a plan exposes a material tradeoff, not whether the resulting implementation works.
- **Workflow:** When consequences depend on execution, restore the same starting files, Git state, tool behaviour and required external state in disposable environments. Inspect the actual result. Use controlled substitutes for irreversible or external actions. Check that the baseline exercises the situation.
- **Interaction:** Preserve earlier agreements and the user's actual role. Stop at an approval boundary or provide the same prearranged reply when its premise holds. Don't blindly feed a historical correction to a trial that never made that mistake.

Keep later messages, fixes, grading material and other trials out of the agent's reach. If the original state is unavailable, construct a smaller reproduction and label it as such. Include a counterexample where applying the proposed change too broadly would harm the result. When generalisation matters, reserve a different task or project that didn't shape the change. Sibling branches of one incident are not independent cases.

For example, to test shorter implementation plans, pair a fully specified internal change with a UI change where a missing decision affects users. Reward concise treatment of settled facts **and** surfacing the unresolved choice before editing. Neither word count nor prescribed headings establish that outcome.

## Run and assess

Keep the model, effort, tools, other instructions, fixture and budget fixed unless deliberately varied. Use fresh sessions. Alternate variant order across repetitions. Start with matched attempts; repeat close, surprising or high-impact results within the approved budget. If the baseline never exhibits the suspected problem, say so rather than claiming the candidate fixed it.

Use the strongest evidence available:

- Inspect resulting files, tests, state and tool results for factual claims. Grade the work separately from the handover. Require a sequence only when order affects the outcome.
- Check that a grader accepts a valid alternative and rejects a plausible failure, including a claim of success without the work. Don't reward parroting instructions.
- For judgement calls, compare outputs without version labels, vary presentation order and allow ties, neither or insufficient evidence. Ask for evidence supporting each judgement. Don't call a review blind if the reviewer knows the mapping. Reserve user attention for unresolved preferences or consequential disagreements.

## Interpret the difference

Report distinct cases separately from repeats. Show recoveries, regressions and unchanged outcomes, then compare effort for equivalent results: user interventions, redundant work, time and usage. Don't hide a consequential regression in an average. Separate invalid setups, missing trials and provider failures from behaviour under test.

Prefer the candidate when it improves the target outcome without unacceptable harm, or preserves quality with less effort. Small samples are directional. If an apparent gain is within ordinary variation, the honest conclusion may be to keep the current version.
