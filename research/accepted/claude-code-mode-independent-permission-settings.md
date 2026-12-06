# Claude Code mode-independent permission settings (blockWritesOutsideWorkingDirectories, denyInsteadOfPrompting)

- **Topic ID:** claude-code-mode-independent-permission-settings
- **Status:** ADD
- **Next review:** n/a
- **Course change:** lessons/module-09/lesson-05.md (Limitations: file-tool write/read block, two sentences; Sources annotation; instructor note). `denyInsteadOfPrompting`: no lesson change (see Evidence).
- **Candidates:** C-20261103-01, C-20261107-01

## Summary

Two opt-in `permissions` settings shipped a week apart. `permissions.blockWritesOutsideWorkingDirectories` (v2.1.314, 2026-10-30) makes Write, Edit and NotebookEdit refuse paths outside the working directories in every permission mode — a direct control for the file-tool gap 09.5 Limitations describes. `permissions.denyInsteadOfPrompting` (v2.1.319, 2026-11-06) denies any tool call that would wait on a permission prompt and continues the turn, in terminal sessions, subagents and teammates — the interactive/multi-agent counterpart of the headless `dontAsk` behaviour 11.1 teaches.

## Evidence

- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md (v2.1.314, v2.1.319) — re-fetched 2026-11-08, both bullets present (vendor changelog). Release tags cross-checked by the daily runs.
- code.claude.com/docs/en/permissions — DNS-unreachable from the 2026-11-08 review session; exact syntax, defaults and the pre-setting behaviour for subagents/teammates not confirmed.
- https://code.claude.com/docs/en/settings-reference (fetched 2026-11-15 during the W46 review, settings page "Exceptions to managed settings precedence") — `permissions.blockWritesOutsideWorkingDirectories` (v2.1.314+) and `permissions.denyInsteadOfPrompting` (v2.1.319+) are now in first-party docs; full semantics not yet read. Note for the 2026-12-06 review: the documentation condition may now be met.

- https://code.claude.com/docs/en/permissions (fetched 2026-12-06, section "Block file-tool reads and writes outside the working directories") — both block keys make the file tools refuse paths outside the working directories "in every permission mode, including `bypassPermissions`"; the write key covers Write, Edit, NotebookEdit (apart from some of Claude Code's own files such as plan files), "doesn't limit shell commands, MCP tools, or the programs hooks run", requires v2.1.314+; a warning not to rely on an `Edit(*)`-style allow rule to keep file tools in the working directories. Same page: `permissions.denyInsteadOfPrompting` in user or managed settings; "`dontAsk` is a permission mode of its own, while this key works with the permission mode you're in."
- https://code.claude.com/docs/en/headless (fetched 2026-12-06) — `--permission-prompts none` (v2.1.259+) is the one-run equivalent of `denyInsteadOfPrompting`; it matters when a `-p` run has a permission host (`canUseTool`, `--permission-prompt-tool`); since v2.1.302 `-p` runs start in Manual mode and deny unapproved calls. 11.1's `dontAsk` run contract is therefore still correct; no lesson change for this key. Subagent/teammate behaviour without the key is still not stated.

## What would change the decision

The first-party permissions reference documenting both settings (name, default, scope, interaction with permission modes and managed settings), and what a subagent/teammate does on a would-block prompt without `denyInsteadOfPrompting`. Then: one sentence in 09.5 Limitations (and possibly 08.4) for the write boundary, and one in 10.1/10.2 cross-referenced to 11.1 for prompt denial. Nothing either lesson says is currently wrong.

## History

- 2026-11-08 — WAIT — two single product settings, changelog-only, one and two weeks old; docs page unreachable; no lesson claim contradicted — weekly/2026-W45.md — candidates C-20261103-01, C-20261107-01
- 2026-12-06 — ADD — first-party permissions docs now define the file-tool block (scope, every mode incl. bypassPermissions, not shell/MCP/hooks, v2.1.314+), which closes the exact gap 09.5 Limitations names; added as two sentences in 09.5, no new lesson; denyInsteadOfPrompting documented but changes nothing a lesson states — weekly/2026-W49.md — candidates C-20261103-01, C-20261107-01
