# Working with Pi evidence and trials

Use the installed Pi version's `skills.md`, `session-format.md`, `cli.md`, `json.md` and `sdk.md` for exact contracts. Check `pi --help` before relying on flags. No particular checkout, extension or evaluation runner is required.

## Identify the subject

Resolve an advertised skill from its supplied location. For an explicitly invoked skill, the expanded user message can identify the loaded file. Inspect the skill and relevant bundled references as **data**; don't invoke the subject in the evaluating session.

Distinguish the installed copy from the source being edited. Check resolved paths and compare contents when necessary. An installed directory may be a copy, not a symlink. For a proposed edit, inspect the relevant working tree, index and Git revisions. For historical use, prefer the text actually loaded over today's file. Don't infer the exact revision from a timestamp alone.

## Inspect sessions without running them

Use the current conversation for an in-session retrospective. For earlier work, prefer session tools such as Pipkin History. Check which projects the tool covers and select the scope that matches the question. If the tool only covers one project and the question spans projects, inspect relevant local sessions directly or report the coverage gap. Search hits are not a census or a record of everything the agent saw.

When local session inspection is in scope:

1. Check the active agent and session directories, including overrides. Pi normally saves JSONL under `~/.pi/agent/sessions/<project-directory>/`. Select by header ID, working directory, project identity and time, not just directory name. In-memory sessions may leave no file.
2. Filter locally before bringing content into the conversation. Count structured events first, then examine only the needed excerpts. Don't dump raw rows, reasoning, credentials or unrelated project content. Exclude the evaluation itself, experimental sessions and duplicated fork prefixes.
3. Follow `id` and `parentId` on the relevant branch. Don't treat file order as a single conversation or assume which leaf the user selected. Respect omissions and replacements. To assess visibility at a decision, consider compaction and edits at that point. Pi's SDK provides `parseSessionEntries`, `buildSessionProjection` and `buildSessionContext`; check the installed signatures. Never restore hidden material to fill a gap. Provider transformations can make exact reconstruction impossible.
4. Separate a skill advertised in a system section from an expanded `<skill ...>` user message or a successful read of its instructions. A read may be research rather than use. Match tool calls to results by ID. For codemode inspect nested call names, statuses and durations in `details.calls` when present. A script can catch failures or fail after successful calls. Don't count names in scripts, quoted output or the outer call as additional executions.
5. Record the relevant session, branch and entry IDs, model, effort and instruction evidence. Mark unavailable evidence unknown. Read historical captures only through authorised links. Don't resume, modify or rerun the original session to observe it.

## Stage a comparison

After approval, prefer an existing compatible runner. Otherwise use fresh Pi invocations for simple decisions or the SDK for multi-turn state and controlled tools. Never run a proposed skill against the user's live checkout. Stage each variant in its own disposable directory with the same skill name and relative references. Keep the evaluator, other variant, reports and grading criteria outside the trial's inputs.

For a self-contained, **explicitly invoked, text-only** decision case, a CLI invocation can look like this. Set the variables to the approved model, effort, absolute staged skill directory, its declared name and a sanitised request. Run from the disposable workspace with a separate private output path per attempt.

```sh
pi --mode json --no-session \
  --no-extensions --no-mcp --no-tools \
  --no-context-files --no-prompt-templates --no-skills \
  --skill "$variant" --model "$model" --thinking "$effort" \
  "/skill:$name $request" > "$events"
```

This strips normal resources and prevents tool-based investigation, including reading references. Use it only if the decision needs none of them. It is **not** a reproduction of normal discovery or a full implementation workflow.

- **Discovery:** `--no-skills` suppresses automatic discovery; explicit `--skill` paths still load. Supply the same surrounding catalogue in both variants, omit only the target for absence, enable the means to read skills and send a natural request. `--skill` makes a skill available; `/skill:name` invokes it. A skill with `disable-model-invocation: true` is intentionally hidden from automatic selection.
- **Realistic workflows:** Restore the relevant context files, tools, extensions and settings identically. `--no-extensions` disables built-ins too; explicit `-e` paths still load. A tool allowlist alone doesn't remove MCP. Verify the actual resources and model before trusting results. For a conversation prefix, use an isolated SDK session with the intended message roles. Remove any embedded original instructions being varied; don't leave both versions in context.
- **Isolation:** `--no-session` avoids persisting a conversation; `--session-dir` separates saved runs. Neither isolates files, credentials or services. A fork doesn't rewind a repository. Use an appropriate sandbox and controlled services for side effects. Don't copy personal credentials into fixtures or let trials access real publication targets. If safe isolation isn't available, narrow the evaluation and report the limitation.

Read JSON-mode stdout as newline-delimited events, with diagnostics on stderr. Inspect completed messages, tool results, stop reasons and errors alongside the process status. Distinguish partial events from final results and avoid double-counting usage. Keep only the evidence needed for the comparison, then dispose of trial resources and temporary material.
