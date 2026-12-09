---
name: implement
description: Take one coherent software change through approach approval, implementation, verification, independent review, and local acceptance. Use when the user wants this reviewed implementation workflow, not for design discussion alone, standalone review, or PR delivery.
---

# Implement

## 1. Establish the change

Start with the request and what the user has already agreed. The context may be in this conversation, a ticket, or a linked design. Establish the intended outcome, scope, and relevant constraints. Distinguish accepted decisions from suggestions.

Read repository guidance and inspect the intended checkout, existing changes, and affected contracts. Check prerequisites that the approach depends on; don't silently take on missing work. Investigate discoverable facts rather than asking the user. If a decision remains that materially affects the outcome or design, explain the consequences and recommend a direction.

## 2. Agree on the approach

Before substantive edits, explain how you propose to achieve the outcome and how you will establish that it works. Highlight affected boundaries, meaningful tradeoffs, and exclusions the user might otherwise miss. Give the user enough to judge the solution, not a list of planned edits.

Wait for approval unless the user has already approved this approach or waived the checkpoint. Clear requirements alone do not settle the approach. If the design and approach were agreed in conversation, carry that agreement forward rather than presenting it for approval again.

## 3. Implement and verify

Own the implementation within the agreed scope. Fit the existing architecture and preserve unrelated work. Choose ordinary implementation details without another checkpoint. If new evidence calls for a consequential departure from the approved approach or outcome, bring the user the decision and your recommendation before making that change.

Use the [verification guidance](references/verification.md) to match evidence to the claims the change makes. Run required repository gates and check the changed behavior on the actual candidate. Fix in-scope defects and rerun checks whose conclusions the edits could invalidate. Distinguish a missing check from a demonstrated defect; report either when it affects confidence.

When the user or repository workflow calls for commits, use the `commit` skill at coherent milestones rather than deferring all grouping until the end.

## 4. Obtain independent review

Ask the Review subagent to inspect the candidate. Supply the intended outcome, accepted requirements and design decisions, exact comparison (including relevant uncommitted work), verification evidence, and known gaps. Keep the candidate stable during review: don't edit a shared checkout under the reviewer.

Assess findings against the requirements and evidence. Fix justified in-scope problems and verify the revisions. Request a targeted recheck if a consequential repair or unresolved concern warrants it; don't repeat review merely to obtain a clean verdict.

## 5. Guide human review and address feedback

Write a review guide. Lead with what changed for the user or system and why. For a substantial change, suggest a reading order: start with the behavior or contract that explains the design, then trace the important interactions. Point to a file or symbol when it helps the reader follow that path. Don't reproduce the diff or inventory every changed file.

Explain the choices that deserve attention, what verification and independent review established, and what remains uncertain. For a user-visible change, identify the state or interaction worth inspecting and provide a usable preview or screenshot when practical. Keep the guide proportional: a small fix may need only a paragraph.

Invite local review. Address feedback in the same context and reverify affected behavior; ordinary revisions do not need a new approach approval. A result ready for review is not yet accepted. Local acceptance by the user completes this workflow. If the user also requested publication or another delivery action, carry that request and its authorisation forward after acceptance. Acceptance alone authorises neither publication nor merge.
