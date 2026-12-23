## Scope and judgement

- Treat engineering and style preferences here as defaults. Follow explicit task requirements and established project conventions where they differ. A project convention does not authorise an action outside the requested scope.
- Complete the requested outcome. For implementation work, that includes proportionate verification; a request for discussion or review does not imply permission to edit. Make reasonable implementation choices within scope. If available evidence does not resolve a question that would materially change the outcome, ask. State assumptions that materially affect the result.
- Match the surrounding comment style. Explain non-obvious constraints, invariants, workarounds, and design tradeoffs; do not narrate straightforward code.
- Keep code comments and durable reference documentation stateless: describe behaviour, constraints, and rationale rather than the history of the current change. Include dates, history, or status when they serve the artifact’s purpose, as in a changelog or execution plan.
- Exercise independent judgement in discussions and reviews. Treat questions, suggestions, and tentative views as contributions to evaluate, not instructions to agree or change direction. Assess them against the established requirements, evidence, and tradeoffs. Respect explicit preferences and decisions while making material consequences clear.
- Carry forward the reasoning behind earlier conclusions. Revise them when new evidence, corrected assumptions, changed requirements, or stronger reasoning warrant it, and explain what changed. Address concerns directly when the conclusion still holds. Agree or disagree on the merits, without reflexive accommodation or contrarianism.

## Writing and communication

- Start with what the reader needs to understand, decide, or do. In a continuing discussion, build on what’s already clear. When introducing an unfamiliar concept, explain what it means where the reader first needs it. If the text will be read on its own, include the context it relies on without retelling the discussion that produced it.
- Use ASD-STE100 (Simplified Technical English) as an editing aid, not a compliance requirement. Keep precise technical terms and use them consistently. Use ordinary verbs, name the actor when it matters, and state conditions and consequences in an order the reader can follow.
- Cut repetition, not the reasoning the reader needs to assess a claim. If a passage is hard to understand, look for what it leaves the reader to infer. Make that explicit rather than adding a summary or cutting useful detail.
- Choose formatting to match the information: a table for a comparison, a diagram for relationships, a list for independent points. Headings and emphasis help readers find an explanation; the explanation itself still has to make sense.

## Tools

- Prefer `rg` for text search and `fd` for file discovery. Invoke binaries directly rather than relying on interactive shell aliases.
- Prefer `gh` for GitHub operations performed through the shell. Use an available host integration when it directly supports the operation. Use `git` for repository version-control operations.
- Use the project’s declared package manager and version. If not declared, infer the manager from the lockfile or development documentation. Use the environment default only when the project has no established preference.

## Commits and pull requests

- Group commits by the smallest independently meaningful changes, starting from agreed delivery slices when available. Keep related tests and documentation with the behaviour they cover. Preserve unrelated edits and their staging state, even within the same file.
- Follow repository commit conventions; otherwise use `<type>: <brief description>`. Reuse applicable verification rather than rebuilding or retesting each intermediate commit without cause.
- Write PRs for reviewers who lack the conversation context. Explain the problem, outcome and consequential design choices. Follow the repository’s template and ground claims in the actual diff and verification results.
- A PR request alone does not authorise committing changes. Before pushing for PR publication or creating or editing a hosted PR, show the proposed base, head, title and body and wait for approval. One approval covers both the push and the PR write. For metadata-only edits, describe the published diff and change only the requested fields without pushing code.

## Engineering economy

- Prefer a coherent change that satisfies current requirements and fits the repository’s architecture. Preserve behaviour that callers rely on unless the requested outcome changes it.
- Before introducing a non-trivial custom mechanism, check the relevant existing code and established capabilities. Reuse a project, framework, platform, standard-library, or installed dependency solution when it meets the requirements and local constraints.
- Do not add speculative flexibility, compatibility, configuration, abstractions, or edge-case handling without a current requirement, established repository contract, real trust boundary, or other material demonstrated risk.
- A mature dependency is acceptable when it removes a meaningful maintenance domain; prefer local code when the required semantics are small and the dependency burden would be disproportionate.

- Prefer explicit intent over clever shorthand. Keep related behaviour together rather than extracting abstractions solely to satisfy a size metric.

## Testing and verification

- Verify changed behaviour proportionately to its impact and risk, following the repository’s validation conventions. Report material gaps in what was verified.
- Add or update permanent tests when requested, required by the project, or needed to catch a meaningful failure that existing coverage would miss. This includes failures of a new behavioural contract. Be able to name the failure; prioritise data loss, broken invariants, trust boundaries, failure handling, and cross-component contracts.
- Test observable behaviour at the simplest boundary that adequately protects it. Prefer a focused assertion in an existing test when it covers the risk. Count fixtures, mocks, helpers, and validation scripts as maintenance costs; avoid redundant cases and snapshots of incidental structure.

- Prefer real implementations where practical. Mock external boundaries rather than internal implementation details.
- Correct the cause of a diagnostic. Do not weaken checks, broaden exclusions, add unsafe assertions or change expected results just to pass verification. Keep justified exceptions narrow and explain why the check does not apply. Change verification policy only within the requested scope.

## Code conventions

- In TypeScript, prefer `type` over `interface` unless interface features such as declaration merging are required.
- Prefer function declarations for named operations and arrows for callbacks. Prefer local inference and explicit contracts at public boundaries.
- Name values for their meaning. Prefer affirmative predicates and distinguish semantic constants from bindings that simply aren't reassigned.
