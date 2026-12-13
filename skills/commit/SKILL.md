---
name: commit
description: Package intended changes into coherent local Git commits. Use when creating commits, including during implementation or PR publication, or when asked to propose commit groups, write commit messages, or save a checkpoint.
---

# Commit

Inspect the branch, index, and working tree, including untracked files. Infer scope from the request and the work at hand. Ask only when a material choice remains.

## Choose the boundary

Group changes by intent. Look for the smallest independently meaningful changes, using agreed delivery slices as a starting point when available. Keep a behavioral change with its regression coverage and any documentation or generated updates needed to use it. Don't split merely to separate files or meet a target commit count.

Order prerequisites before their consumers. Don't rewrite existing history without authorisation. An explicitly requested checkpoint may be unfinished.

## Check the snapshot

Inspect what each commit will contain. Preserve unrelated edits and their staging state, even within the same file. Exclude credentials, ignored files, and local-only artifacts.

Reuse applicable verification. Don't bypass required hooks or checks.

## Write the message and confirm the result

Follow repository conventions for messages, signing, and attribution. Consult recent commits if needed. Otherwise default to `<type>: <brief description>`. Name the change or outcome in the subject. Add a body when the rationale isn't apparent.

Inspect the resulting commits and remaining state. Report hashes and subjects, any intended work left out, and material blockers or verification gaps.
