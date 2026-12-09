---
name: plan
description: Work with the user to shape software requirements, UX, solution design, acceptance, and delivery slices. Use for collaborative planning, from exploring an idea to breaking down an agreed design, rather than for a step-by-step implementation plan.
---

# Plan

Help the user turn an intended change into an agreed, buildable design. Take responsibility for moving the discussion forward: find out how the system works, notice what needs deciding, and recommend a solution. An unfamiliar feature may need several rounds of discussion; a small change may need only a short proposal.

The starting context determines what planning remains. The request determines how far to go. An agreed RFC and a request for slices can start at delivery shaping; “put those slices in Linear” can start at publication. The stages below are not gates or a required format for each response.

## 1. Establish the starting point

Identify the intended outcome, what is already settled, and what the user wants now. Read the supplied material and inspect relevant existing behavior, contracts, and repository guidance. Distinguish decisions from suggestions and examples. If sources conflict or a reference is inaccessible, explain the gap when it affects the recommendation.

Use the nature of each uncertainty to decide what to do next:

- **Discoverable fact:** investigate it rather than asking the user to supply it. Stop when further investigation is unlikely to change the design or delivery boundaries.
- **Consequential design choice:** recommend a direction and explain what choosing differently would change for users, shared contracts, ownership, scope, rollout, or a costly commitment. Seek the user's judgment where that choice is not already settled.
- **Implementation choice:** when several approaches satisfy the design without materially different consequences, specify the constraint that matters and leave the mechanism open.

## 2. Work through the solution

Start with who needs what outcome and how current behavior falls short. Work through the experience and the system changes together. Make shared concepts, responsibilities, and externally relied-upon behavior clear enough that the parts will fit. Specify an exact interface or state transition when something depends on it; precision is not the same as prescribing code.

Use the [design guidance](references/design.md) for questions about shared contracts, UX, visual references, or observable acceptance. Develop the parts that affect this change, not a questionnaire. Challenge unsupported assumptions, offer a reasoned default, and ask focused questions that advance the design.

If a decision depends on evidence that cannot reasonably be obtained now, name the evidence and the work it affects. Continue with independent decisions. When you think the design is ready, say why; distinguish your recommendation from what the user has agreed.

## 3. Shape delivery where useful

One coherent change needs no artificial breakdown. For larger work, use the [slicing guidance](references/slicing.md) to propose meaningful outcomes that can be accepted and reviewed separately. Keep coupled changes together when splitting them would leave an invalid intermediate state.

For discussion, give each slice a working title, its outcome, and any real prerequisite or rollout condition. Explain surprising boundaries. When the user wants buildable slices, expand each with the relevant behavior, constraints, and observable acceptance so it can be understood without this conversation.

## 4. Conclude at the requested outcome

For discussion or an in-session proposal, keep the result in the conversation. Make clear which decisions are settled, which remain open, and what they affect. Before calling work buildable, check whether someone could recognize completion without having to settle an unstated product or architectural choice.

Use the destination the user requested. If a durable artifact would help other readers, suggest it rather than creating one by default.

- [RFC writing](references/rfc.md) — when asked to draft or revise a design for review.
- [Linear tickets](references/linear.md) — when asked to prepare tickets or publish slices, milestones, and dependencies in Linear.

Agreement on a design is not authorization to publish it. Respect draft-only requests; carry forward authorization already given for an agreed result and destination.
