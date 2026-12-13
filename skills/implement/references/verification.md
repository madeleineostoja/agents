# Verification

Establish that the intended behavior works. Keep the effort proportional to the change and its risk, and distinguish evidence from inference.

## Select the checks

Use the project's verification commands and environment. Where repository guidance is incomplete, consult relevant CI configuration and nearby tests to determine suitable checks. Ask only when the missing answer prevents trustworthy verification or determines the expected result.

Map acceptance criteria and affected contracts to evidence. Keep this mapping lightweight; it can remain in the conversation. Include failure modes that matter, such as account boundaries, destructive operations, stale state, retries, and integration between components, when the change touches them. Do not expand into an audit of unchanged behavior.

Choose the simplest adequate boundary:

| Claim | Suitable evidence |
| --- | --- |
| A domain rule or transformation works | A focused unit or integration check against meaningful inputs and outcomes |
| Persistence or access control is correct | A check across the relevant database or authorization boundary |
| The user can complete a changed journey | An applicable E2E test or direct exercise through the real application |
| Layout or appearance matches the intended design | Inspection of the rendered state against the actual reference |
| A required repository gate passes | A successful run of that gate on the candidate |

Inspect existing assertions before assuming coverage. A test's name is not evidence that it exercises the relevant state. A passing API test does not prove the browser sends the right request; a dialog-closing assertion does not establish that edits were discarded.

Add or update permanent tests when required by the repository or when they protect a meaningful changed contract that current coverage misses. Name the failure they would catch. Avoid tests that mirror implementation structure, duplicate equivalent coverage, or freeze incidental UI details.

For transformations or state transitions across a broad input domain, consider whether an invariant, inverse, or independent oracle would expose failures that a few examples would miss. Derive the property from the contract, not the implementation. Prefer existing testing tools and retain important boundary examples.

For a bug fix, establish where feasible that the regression check fails for the expected reason on the affected baseline and passes with the fix. Report any material limit on that evidence.

## Exercise UI and design criteria

Read or view the supplied mockups, screenshots, design files, and applicable design-system guidance. Identify the actual state and viewport each reference describes. If a reference cannot be accessed, say what remains unverified; do not substitute memory or assume its contents.

For a functional claim, a browser test run on this candidate is sufficient if it enters the relevant state and asserts the outcome. Don't replay the same journey manually unless the user wants a walkthrough or a different claim still needs evidence.

When direct inspection is needed, use the documented development setup and suitable test data. Confirm the browser reaches the intended checkout. For affected flows:

- Start from the relevant user and data state, perform the action, and inspect the result.
- Check meaningful alternate states such as empty, loading, validation failure, permission denial, or responsive layout when they form part of the requirement or changed behavior.
- Inspect screenshots when appearance is the claim. Compare the intended hierarchy, placement, spacing, typography, content, and interaction affordances; investigate differences that affect the design rather than chasing incidental pixel differences.
- Check keyboard/focus and accessible labels where the change affects those interactions or the repository requires them.
- Use console and network evidence to diagnose behavior, while retaining the user-visible observation as the basis of the functional verdict.

A successful build, a DOM snapshot, or a screenshot file that nobody inspected is not a visual comparison. Do not claim design acceptance solely because the app rendered without throwing.

## Handle unavailable checks

Try documented remedies and obvious low-cost setup fixes within scope. If a check remains blocked, record the missing prerequisite and continue independent verification. Do not spend an open-ended repair cycle on unrelated environment problems.

Distinguish a candidate defect from a pre-existing failure or an unavailable environment. Use comparison evidence where reasonably available; label uncertain attribution honestly. Missing evidence for a material requirement can still prevent readiness even when no defect has been demonstrated.

If the user would benefit from inspecting the result, keep a useful preview available where practical. Give the URL, the relevant state, and any limits on its lifetime; use an inspected screenshot when a live preview cannot be shared. Stop redundant services you started, not unrelated ones.

## Report evidence accurately

Distinguish these outcomes in the review guide where they matter:

- **Verified:** the check performed and observed result, on the relevant candidate.
- **Covered but not run:** the applicable test and assertion, without implying a passing result.
- **Failed:** expected behavior, its source, the observed behavior, and the smallest useful reproduction.
- **Blocked or uncertain:** the missing evidence, its consequence, and what would resolve it.

After edits, rerun checks whose conclusions the edits could invalidate. Include full commands, test identities, screenshots, or logs when they help someone reproduce or assess the result; avoid dumping routine output into the handover.
