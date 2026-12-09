# Prepare and publish Linear tickets

Start from the agreed work, not from the tracker structure. Check the intended team and project, existing milestones, and related issues. Reuse suitable items within the requested scope. If the destination is ambiguous, resolve that rather than guessing or creating a project.

## Write the slices as tickets

Give each ticket an outcome-based title. Expand the slice for a reader who has the ticket and repository but not the planning conversation:

- Explain the problem, the result this slice delivers, and any material exclusion.
- State the required behavior and applicable shared constraints. Link to references for evidence and detail: if old clients must remain compatible, say so in the ticket rather than relying on the reader to discover the obligation in an RFC.
- Describe observable acceptance, including important failure behavior, UX states, or visual expectations where relevant.
- Name any prerequisite and what it provides. Include rollout conditions or unavoidable human actions that affect completion.

Use only the detail the slice needs. A ticket should neither duplicate the whole design nor leave a material decision hidden in “see RFC.”

## Map and verify the delivery structure

Use milestones for agreed delivery outcomes that group slices. Use direct blocking relationships for genuine prerequisites, not list order or milestone membership.

For a draft-only request, return the prepared tickets and relationships without writing to Linear. For publication, resolve any missing approval of the destination, material design, or breakdown. Present the missing decision, not every ticket body unless needed. “Put those in Linear” authorizes publication of an already agreed breakdown; it does not authorize unrelated rewrites, reassignment, or status changes.

Create or update the intended items, then use their actual IDs to apply milestone membership and blockers. Verify the ticket content, membership, and dependency direction against the agreed breakdown; check for duplicates or cycles. Return links to what was published.

If a write is uncertain or partially succeeds, retain known IDs and read the destination before retrying. Report what exists and what remains. If publication is unavailable, return the unpublished content rather than implying it was saved.
