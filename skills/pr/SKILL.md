---
name: pr
description: Draft a pull request title and body, update an existing PR's metadata, or publish existing commits for review. Use when the user wants PR text or a change to a hosted PR.
---

# PR

## Identify what the reviewer will see

- **Text only:** Draft the title and body for the requested change. If the proposal includes local edits, distinguish it from what's already published. Return the text without changing local or remote state. A draft *description* is not a remote draft PR.
- **Metadata update:** Describe the existing PR's published diff, even if the local branch is ahead. Change only the requested fields; don't push code.
- **Publication:** Use the intended branch's existing commits. Inspect the full PR diff and commit range against the intended base (the parent branch for stacked work). Leave unrelated worktree changes alone. If essential work is still uncommitted, or the range includes unrelated commits, explain the mismatch and pause rather than staging, committing, or rewriting the branch.

Resolve the repository, base, head, and any existing PR from the request and repository state. Ask if a material ambiguity remains. When updating a PR, read its current description; preserve useful human explanations and attachments while correcting stale claims.

## Write for someone who wasn't in the conversation

Give the reviewer enough context to understand why the change exists and what it achieves without first reading a ticket. Use a title that names the outcome. Follow the repository's template, title conventions, and required disclosures. Put the explanation where it fits the template rather than adding a second set of headings.

For example, a small fix might need only this body:

> An expired upload token left users waiting through retries that could never succeed. The uploader now reports the authentication error immediately and still retries temporary server failures. A regression test checks that a rejected token produces only one request.

Beyond problem and outcome, include what helps someone assess *this* change: perhaps a non-obvious design choice, a migration constraint, or where to start reviewing a complex interaction. Link the relevant issue; use closing keywords only if the PR completes it.

Ground claims in the candidate, not just the intended design. Reuse verification that still applies; distinguish observed results from assumptions and explain any gap that affects confidence. A screenshot can clarify a visual change and a comparable measurement can substantiate a performance claim; neither is a routine deliverable. Sanitise shared evidence. Don't invent a result or imply that unfinished work is complete.

## Before a remote write

Show the proposed base and head, title, and body before pushing or writing to the PR. Ask for approval of the proposed write and wait before changing remote state. If the text is unchanged from a draft the user has seen, refer to that draft rather than repeating it. For publication, one approval covers both the push and the PR write.

For publication, push the approved head if needed and create or update the intended PR. Create a ready PR unless a remote draft was requested; preserve an existing PR's base and draft/ready state unless asked to change them. For metadata alone, apply only the approved edit.

Read back the result and report the PR URL, what changed, and any material limitation. If a write's outcome is uncertain, inspect remote state before retrying. Publication does not imply passing checks, merge readiness, or permission to merge.
