---
name: commit
description: Package intended changes into coherent local Git commits. Use when creating commits, including during implementation or PR publication, or when asked to propose commit groups, write commit messages, or save a checkpoint.
---

# Commit

Inspect the branch, index, and working tree, including untracked files. Infer scope from the request and the work at hand: “commit the staged changes” and “commit this fix” need not select the same changes. If the evidence leaves a material choice, name the competing changes and ask which to include. Otherwise proceed without seeking approval for routine grouping. For a proposal only, leave repository state unchanged.

## Choose the boundary

Group changes by intent. Look for the smallest independently meaningful changes, using agreed delivery slices as a starting point when available. Keep a behavioral change with its regression coverage and any documentation or generated updates needed to use it. Don't split merely to separate files or meet a target commit count.

For example, an independently useful extraction of retry policy can precede a retry fix. If the extraction only makes that small fix easier to express, keep them together. In either case, the regression test belongs with the fix.

Order prerequisites before their consumers. Don't rewrite existing history without authorisation. If the user asks for a checkpoint, an unfinished snapshot is fine; describe it as such.

## Check the snapshot

Inspect what each commit will actually contain. Preserve unrelated edits **and their staging state**, including when intended and unrelated hunks share a file. Commit only intended repository deliverables. Exclude credentials and local-only scratch files, plans, and notes, even if Git does not ignore them. Never force-add or commit an ignored file, including one in an ignored directory. Do not change ignore rules merely to include local artifacts. If there is nothing in scope, say so rather than making an empty commit.

Passing tests in a working tree with additional changes doesn't prove a partial commit works alone. Reuse applicable results; when a split might leave a prerequisite out, check the intermediate snapshot in isolation without disturbing the user's work. Run required hooks and checks. If a hook modifies files, inspect the changes before including them; don't bypass a failure to produce a commit.

## Write the message and confirm the result

Follow applicable message, signing, and attribution conventions; consult recent commits if the guidance leaves the style open. If the repository has no established message convention, use `<type>: <brief description>`. Include a scope only when it adds meaningful clarity. Name the change or outcome in the subject. Add a body when a future maintainer would otherwise have to guess at a reason, constraint, or tradeoff.

Inspect the resulting commits and remaining state. Report hashes and subjects, any intended work left out, and material verification gaps or blockers.
