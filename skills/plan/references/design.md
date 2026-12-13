# Design and acceptance

Use the parts that expose a real decision or risk. Do not produce a complete design taxonomy for a small change.

## Establish the outcome

Identify the actor, the situation, what they need to accomplish, and the problem with current behavior. Separate the intended result from a suggested solution. Preserve explicit constraints and exclusions; do not add plausible future requirements without a current reason.

For an existing design, confirm its applicable decisions and investigate only the gaps that affect delivery. For an unfamiliar feature, discuss enough of the end-to-end experience to avoid locally sensible slices that conflict with the overall product.

## Decide the shared contracts

Consider the concepts and boundaries the rest of the work will rely on:

- Ownership and authority: which user, account, service, or system owns a record or may act on it.
- Identity and lifecycle: creation, transitions, retention, retirement or deletion, and what existing records mean.
- Data and interfaces: required shapes, invariants, API behavior, integration assumptions, and compatibility.
- Responsibilities: which existing component owns each concern, and where a new boundary is actually needed.
- Delivery and operation: migration, rollback, activation, observability, or human actions where they materially affect the outcome.

When a domain term could refer to different actors, records, states, or actions, resolve the distinction if it changes behavior or a shared contract. Check existing definitions and code before asking the user. Test the interpretation against a concrete scenario and use the agreed terminology consistently across the design and acceptance criteria.

Prefer existing capabilities and concepts when they satisfy the requirements. Explain the present need for a new subsystem, dependency, abstraction, or configurable mechanism. Leave internal code organization to implementation unless an established contract constrains it.

For example, an import may need to finish after the browser closes, and retrying must not duplicate records. Those are design constraints. Using the existing job queue may be an ordinary implementation choice if it meets both. Introducing a second queue that operators must monitor and recover is a design decision: explain why the existing queue is insufficient and what the new commitment buys.

For a costly or difficult-to-reverse decision that remains open, compare credible alternatives against the same representative use case. Show how each affects callers or users, where responsibility and complexity fall, and what changing direction later would involve. Explain which tradeoff determines the recommendation and what evidence could change it.

## Include UX and UI in the solution

Treat the experience as part of the behavior, not a final styling pass. Establish the entry point, information hierarchy, primary flow, relevant states, and recovery paths. Include navigation, labels and content, keyboard/focus behavior, and responsive behavior where they affect usability.

Inspect supplied screenshots, Figma frames, prototypes, or an existing running interface using available tools. Establish their applicability:

- Is the reference authoritative for layout and appearance, an interaction example, or only inspiration?
- Which state and viewport does it show? What materially necessary states are missing?
- Which established components or product conventions should it preserve?
- Does it conflict with required behavior, accessibility, or the current design system?

Resolve material contradictions with a recommendation. Do not infer hidden interactions from a static image or treat every visible pixel as an independent acceptance criterion. If no design exists, propose an experience using existing patterns. Ask for input on consequential UX choices, not routine component details.

## Write acceptance that can be demonstrated

State observable results and the conditions that matter. Cover the primary outcome and distinct, consequential failure modes. Avoid restating each implementation step as a criterion or generating an exhaustive matrix by default.

For a form, a proportionate set might establish that valid data becomes visible in the correct account, a failed submission retains the input with a useful error, and the required dialog behavior works with a keyboard. A supplied design may additionally constrain layout, hierarchy, density, and specified responsive states.

Describe evidence when it would otherwise be ambiguous:

- A behavioral contract may be demonstrated through an existing integration test or the real application flow.
- A visual criterion needs inspection of the rendered result against the applicable reference at the relevant state and viewport. Passing a build does not demonstrate it.
- A migration or performance constraint may need a specific representative dataset or measurable threshold.

Do not invent numerical budgets, accessibility promises, threat models, or compatibility commitments. Derive them from the user's goals, established contracts, applicable standards, and concrete risks. Say when a necessary acceptance decision remains open.

## Use uncertainty productively

A bounded probe can answer a fact that source and documentation cannot settle. For example, if an integration's actual retry behavior determines which recovery flow is feasible, specify the behavior to observe and the decision it informs. The result is evidence for that decision, not authority to choose the product behavior on the user's behalf.

When an interaction or layout is hard to judge from a description, propose a small working example and name the decision it should help resolve. For example, trying a bulk edit on a long list could reveal whether users can tell which items will change before they confirm.
