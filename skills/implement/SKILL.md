---
name: implement
description: Take one coherent software change through approach approval, implementation, verification, independent review, and local acceptance. Use when the user wants this reviewed implementation workflow, not for design discussion alone, standalone review, or PR delivery.
---

# Implement

## 1. Establish the change

Start with the request and what the user has already agreed. The context may be in this conversation, a ticket, or a linked design. Establish the intended outcome, scope, and relevant constraints. Distinguish accepted decisions from suggestions.

Read repository guidance and inspect the intended checkout, existing changes, and affected contracts. Check prerequisites that the approach depends on; don't silently take on missing work. Investigate discoverable facts rather than asking the user. If a decision remains that materially affects the outcome or design, explain the consequences and recommend a direction.

Determine whether the change affects what users see or can do, even if the request does not mention UI work. Inspect applicable design references and existing UI patterns. Identify which consequential design decisions they settle and which remain open.

## 2. Present the implementation plan

Before editing, present the proposed implementation for review. Lead with a short title that names the change. Use **Approach** and **Verification** headings. Even when the design is already agreed, state how you intend to implement and check it so the user can catch a mismatch.

### Approach

Explain how you will deliver the outcome rather than restating the request. Give each independently reviewable decision its own bullet. Lead with the concrete choice (“Make the placed order the source of truth for eligibility”), not a category (“Business logic”). Keep the choice and its rationale together; split choices the user could reasonably accept or reject separately.

Anchor the design in the existing system. Identify what you will extend, reuse, replace, or keep separate, and show how the affected parts will work together. Surface details that could change the reviewer’s judgment: a public contract callers will rely on, a new business rule and where it is enforced, or the point at which data becomes authoritative or a side effect occurs. These are prompts for judgment, not fields to fill in.

Make user-visible changes explicit: say what will be new or different for the user. Briefly explain the basis for the design. If no applicable design reference was found, say so; if a known reference could not be inspected, say that instead. Distinguish behavior that follows an agreed design or existing pattern from behavior you propose. Describe consequential unresolved choices concretely enough for the user to correct them before editing, without recapping the settled flow.

Make clear which constraints are already agreed and which choices you recommend. If another viable approach has materially different consequences, explain the tradeoff alongside the recommendation. If the choice depends on an unresolved assumption, state what would change if it were wrong. Omit routine coding details, file inventories, and alternatives already ruled out by the requirements.

### Verification

Use bullets that pair a concrete check with its expected result. For the important claims in the approach, say which automated coverage you will add, extend, or rely on. Choose a test boundary that can catch the failure: for example, use a placement request spec to show that the server rejects a changed selection and creates no order, rather than relying on a disabled button as evidence of server enforcement.

Identify manual checks when they provide different evidence, such as whether a user can see exactly what they are confirming. Don’t substitute a list of routine commands for a test plan. Verification should show how you will establish a rule, not introduce the rule for the first time.

End the turn after presenting the plan and wait for the user’s reply before editing. Do not append a generic permission question. If a substantive decision needs the user’s judgment, ask that specific question instead. Once the user approves the approach, start work without asking again.

## 3. Implement and verify

Own the implementation within the agreed scope. Fit the existing architecture and preserve unrelated work. Choose ordinary implementation details without another checkpoint. If new evidence calls for a consequential departure from the approved approach or outcome, explain the departure, recommend a direction, and wait for approval before making that change.

Use the [verification guidance](references/verification.md) to match evidence to the claims the change makes. Run required repository gates and check the changed behavior on the actual candidate. Fix in-scope defects and rerun checks whose conclusions the edits could invalidate. Distinguish a missing check from a demonstrated defect; report either when it affects confidence.

When the user or repository workflow calls for commits, use the `commit` skill at coherent milestones rather than deferring all grouping until the end.

## 4. Obtain independent review

Ask the Review subagent to inspect the candidate. Supply the intended outcome, accepted requirements and design decisions, exact comparison (including relevant uncommitted work), verification evidence, and known gaps. Keep the candidate stable during review: don't edit a shared checkout under the reviewer.

Assess findings against the requirements and evidence. Fix justified in-scope problems and verify the revisions. Request a targeted recheck if a consequential repair or unresolved concern warrants it; don't repeat review merely to obtain a clean verdict.

## 5. Hand over for human review

Lead with what changed for the user or system and why. Put the most useful way to assess the change first. For a user-facing feature, start with how to try it. For an internal change, start with the contract or design decision that explains it. A small fix may need only a paragraph.

### Make the result easy to try

Consider what the user would benefit from seeing or doing, even if no UI code changed. Automated coverage can establish that a flow works without giving the user a chance to judge the experience. Prepare that opportunity without asking the user to perform verification you could do yourself.

- For a web UI, provide a live preview when practical. Reuse a suitable server or start one using the project's documented setup. Confirm it serves the intended checkout and open the relevant screen before sharing its direct URL. Keep the preview available during review and state any limits on its lifetime.
- Prepare a useful starting state with existing fixtures, test accounts, or safe local data where practical. Give the shortest path from that state to the changed behavior: what to do, what to expect, and what deserves the user's judgment. Include any setup the user still needs, such as signing in.
- Match the instructions to the change. A CLI change may need only an example invocation and expected output. If a live preview is impractical, explain how to run the change locally or share an inspected screenshot when appearance is what matters.

### Guide implementation review

Explain the choices that deserve attention. For a substantial change, suggest a reading order: start with the behavior or contract that explains the design, then trace the important interactions. Point to a file or symbol when it helps the reader follow that path. Don't reproduce the diff or inventory every changed file.

Summarize what you verified, what independent review examined and established, and what remains uncertain. If consequential revisions were not independently reviewed, say how that limits the assessment.

## 6. Address feedback and reach local acceptance

Invite local review. Address feedback in the same context and reverify affected behavior; ordinary revisions do not need a new approach approval. Refresh the preview and review instructions as needed so the user can assess the revised result.

A result ready for review is not yet accepted. Local acceptance by the user completes this workflow. Stop services you started when they are no longer needed, leaving existing services alone. Local acceptance does not authorise publication or merge.
