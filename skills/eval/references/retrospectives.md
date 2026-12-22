# Retrospectives and instruction audits

A retrospective can establish where work went wrong. It rarely establishes what a different instruction would have caused. Use it to make a decision or narrow the next question.

## Select comparable evidence

Start with the incident, change or outcome the user cares about. For an open-ended review, inspect the subject's intended purpose and recent revisions, then sample relevant uses. Prioritise avoidable rework, delay, incorrect outcomes, lost user control and repeated demands on the user's attention.

- Choose cases where the behaviour could have mattered. To assess plan approval, count opportunities to start editing, not every conversation mentioning a plan.
- Look for a comparable success, a recovery and a case where the suspected problem would have been reasonable. Check some examples outside obvious failures or keyword hits. A search for complaints cannot establish a failure rate.
- For a before/after comparison, check what actually changed: model, task mix, repository, tools, guidance, explicit invocation or ordinary discovery. Distinguish sessions, distinct incidents and repeated attempts. Report the selection and denominator behind counts.
- Stop when further inspection is unlikely to change the recommendation. If coverage is weak, narrow the claim rather than extrapolating.

## Reconstruct the decision

Find the original request and what was already settled. Work forward to the relevant action, its result and the user's response. Distinguish what the agent could know then from what you learned later. Cite the session, branch and relevant entries or repository revision. Prefer a short evidence trail over a transcript dump.

For each plausible finding, establish:

1. **Opportunity:** Was the rule applicable? Was the instruction available, loaded and still visible when it mattered? Unknown is different from missed.
2. **Action:** What did the agent actually do? Did a repeated action obtain new evidence, recover from failure or duplicate existing work?
3. **Consequence:** What changed for the user? Identify an incorrect result, avoidable interruption, extra work or delay. For timing, account for overlapping work and time waiting for the user.
4. **Alternative:** What could the agent reasonably have done instead, with the evidence and authority it had?

A user reply might correct an error, express a preference, add a requirement, answer a legitimate question, explore an option or change direction. Don't count all follow-ups as corrections. An approval turn can prevent expensive rework. Inspect what it caught before calling it overhead.

## Challenge the explanation

Check the relevant instruction revision, project conventions, tool availability and actual results. A correct answer after several failed attempts can hide real friction. A bad outcome despite following instructions can point to defective guidance rather than poor compliance.

For an audit, look for conflicts between instructions, stale paths, missing prerequisites, ambiguous decision boundaries and requirements whose cost exceeds their benefit. Check whether a claimed conflict is resolved by scope or precedence. Don't infer that a rule is redundant just because agents usually follow it, or unnecessary because the sampled situations never exercised it.

Compare another plausible cause: discovery, lost context, tool failure, unavailable information, model judgement or a legitimate preference. Look for evidence that would disprove your explanation. Recurrence alone is not a reason to intervene.

## Decide where to act

Prefer fixing the source of friction. An unavailable command may need a repository fix, not another global rule. A successful workaround may reveal a simpler default. A disagreement about taste may need the user's judgement rather than a grader.

When a change looks worthwhile, state the predicted improvement, a nearby behaviour to protect and an observation that would overturn the recommendation. If no consequential, avoidable problem survives scrutiny, report that result and stop.
