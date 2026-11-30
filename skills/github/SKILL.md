---
name: github
description: Use the GitHub CLI (gh) when the task needs GitHub data or actions, such as reading a linked file, reviewing a PR, inspecting Actions, or updating an issue. Confirm before making changes on GitHub.
---

# GitHub

Use `gh` for GitHub work. Prefer a dedicated subcommand when it fits; otherwise use `gh api`. Consult `gh <command> --help` for the installed version’s syntax and options.

When reading a link, use the repository, path, and version it identifies. A link to a branch, tag, or commit is not a request for the default branch. Read individual files through the API; clone into a temporary directory only when the task needs a local checkout.

Reads do not need confirmation. Before any action that changes GitHub, state the target and the effect, then wait for explicit confirmation. For a comment, issue, or review, show what you will publish. If the command’s effect is unclear, check its help before proceeding.
