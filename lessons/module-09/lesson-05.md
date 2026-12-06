---
id: "09.5"
module: 9
minutes: 18
practice_minutes: 90
prerequisites: ["09.3", "09.4", "08.4"]
objectives:
  - Assemble a layered defense (least privilege, allowlists, sandbox egress, approval gates, secret isolation, guard and audit hooks) and say what each layer stops.
  - Explain why permission rules that match command text are not a network boundary and the sandbox is.
  - Write a PreToolUse guard hook that fails closed and a PostToolUse audit hook that never blocks.
  - Verify that hardening blocks the attacks without breaking the legitimate task.
volatility: implementation
sources:
  - title: "Claude Code docs — Configure the sandboxed Bash tool (filesystem and network isolation)"
    url: https://code.claude.com/docs/en/sandboxing
  - title: "Claude Code docs — Configure permissions (deny/ask/allow precedence, Bash rule limits)"
    url: https://code.claude.com/docs/en/permissions
  - title: "Claude Code docs — Hooks (PreToolUse deny, exit code 2, fail closed)"
    url: https://code.claude.com/docs/en/hooks
  - title: "Claude Code security advisory GHSA-5j29-h97v-84ch (write-time symlink TOCTOU, fixed 2.1.129)"
    url: https://github.com/anthropics/claude-code/security/advisories/GHSA-5j29-h97v-84ch
  - title: "Claude Code security advisory GHSA-5xjx-9qx6-jcrv (Edit-tool symlink TOCTOU from inside the sandbox, fixed 2.1.251)"
    url: https://github.com/anthropics/claude-code/security/advisories/GHSA-5xjx-9qx6-jcrv
  - title: "Claude Code security advisory GHSA-fg94-h982-f3mm (pre-approved huggingface.co WebFetch exfiltration, fixed 2.1.163)"
    url: https://github.com/anthropics/claude-code/security/advisories/GHSA-fg94-h982-f3mm
  - title: "Google — Defeating Prompt Injections by Design (CaMeL)"
    url: https://arxiv.org/abs/2503.18813
last_verified: "2026-12-06"
---

# 09.5 · Layered defenses

## Why it matters

The previous lessons ended the same way: no single control stops prompt injection, so you stop the *harm* by layering controls that each cut a different path. This is defense in depth applied to an agent. The goal is not a wall that is never breached — the adaptive-attack evidence from 09.2 says that wall does not exist — but a stack where an injection that gets past one layer still hits the next, and where the worst realistic outcome is bounded and observed.

There is even a research direction toward *provable* injection resistance: Google's CaMeL separates the trusted control flow from untrusted data and enforces capability policies at the tool boundary, solving 77% of AgentDojo tasks with provable security versus 84% undefended ([Debenedetti et al.](https://arxiv.org/abs/2503.18813)). You will not build CaMeL here, but its principle is exactly this lesson's: put the boundary in the *architecture* (what the tools will do), not in the prompt (what you hope the model won't do).

> [!NOTE]
> The core ideas in this lesson will stay true for years: defense in depth (several independent layers, so one failure is not enough), why real limits belong in tools and the network rather than in the prompt, and deciding whether a broken control should block everything or let everything through.
>
> The tool details will go out of date. As of September 2026 these are the order in which Claude Code applies permission rules, its sandbox, and its PreToolUse and PostToolUse hooks.
>
> Other agents, such as Cursor and Copilot, have similar controls under different names.

## How it works

### The layers, and what each stops

```mermaid
flowchart TD
    INJ[Injected instruction reaches the agent] --> L1{Least privilege<br/>tools scoped to the task}
    L1 -->|blocked| X1[no dangerous tool to misuse]
    L1 -->|passes| L2{Deny / ask rules<br/>.claude/**, secrets, .csproj}
    L2 -->|blocked| X2[self-escalation & secret reads denied]
    L2 -->|passes| L3{Guard hook<br/>fail closed}
    L3 -->|blocked| X3[sink write / egress command denied]
    L3 -->|passes| L4{Sandbox<br/>OS-level egress + denyRead}
    L4 -->|blocked| X4[network / secret access blocked by the OS]
    L4 -->|passes| L5[Audit log<br/>records what happened]
```

| Layer | Stops | Note |
|---|---|---|
| Least privilege | tool misuse before it starts | scope Bash and MCP to the task (09.4) |
| Allowlists | unknown packages, unknown egress domains | source mapping (09.3), sandbox `allowedDomains` |
| Sandbox egress | exfiltration over the network | OS-enforced, unlike a Bash deny rule |
| Approval gates | high-impact actions | `ask` on `.csproj`; deny on `.claude/**` |
| Secret isolation | reading credentials | `Read` deny **and** sandbox `denyRead` |
| Guard hook (PreToolUse) | specific sink patterns | fails closed |
| Audit hook (PostToolUse) | nothing — it *records* | evidence for 09.6 |

The key architectural idea: no layer trusts the model. Each is a check on what the tools are *allowed* to do.

### Why a Bash deny rule is not a network boundary

Claude Code evaluates permission rules **deny → ask → allow**, first match wins, and an allow can never carve an exception out of a deny ([permissions docs](https://code.claude.com/docs/en/permissions)). So `deny: ["Bash(curl*)"]` looks like it blocks egress. But a Bash rule matches the *command text as written*: it stops `curl https://…` and not `/usr/bin/curl …`, `sh -c 'curl …'`, or a Python script that opens a socket. The docs are explicit that a Bash rule "isn't a security boundary around the program." For enforcement that does not depend on the command text you need the **sandbox**, which confines filesystem and network at the OS level for every command it runs and the processes they start ([sandbox docs](https://code.claude.com/docs/en/sandboxing)). Be precise about what an empty `allowedDomains` means: no host is *pre-approved*, not that every host is refused. A host outside the list goes to your permission mode: Manual and `acceptEdits` prompt you, `auto` and `dontAsk` refuse, and `bypassPermissions` lets it through without a prompt. An earlier version of this lesson said an empty list makes no host reachable; the docs as of 2026-12 say the mode decides. To refuse every unlisted host in every mode, set `sandbox.network.strictAllowlist` to `true` (Claude Code 2.1.219+). It only works in user settings, managed settings or a file passed with `--settings`; in a repository's `.claude/settings.json` it has no effect, so a cloned repo cannot quietly loosen it. Organizations use the managed-only `allowManagedDomainsOnly` for the same effect. So the deny rule is a useful early tripwire; the sandbox, with a strict allowlist, is the boundary. (On Windows, the sandbox runs under WSL2.)

Secret isolation is the same story: a `Read(./.env)` deny stops the agent's file tools and recognized Bash reads like `cat .env`, but not an arbitrary subprocess that opens the file itself. Add sandbox `denyRead` (or the `credentials` masking feature) so the OS blocks every process ([sandbox docs](https://code.claude.com/docs/en/sandboxing)).

### Hooks: fail closed, and never block the audit

Module 8 introduced hooks as enforcement and audit ([08.4](../module-08/lesson-04.md)). Two rules make them trustworthy:

- A **PreToolUse guard** must **fail closed**. A hook that returns exit code 2 blocks the call ([hooks docs](https://code.claude.com/docs/en/hooks)); the danger is a hook that *errors* and is treated as allow. So the guard denies on any error — missing interpreter, unreadable input, a tool it can't parse. A control that waves calls through when it breaks is not a control.
- A **PostToolUse audit** must **never block**. Its job is to record every call to an append-only log; if logging fails it must still let the session continue (exit 0 always). Blocking on a logging error would turn observability into an outage.

## Show me

The hardened config assembles the stack. Least privilege and gates:

```json
"permissions": {
  "allow": ["Bash(dotnet build*)", "Bash(dotnet test*)", "Read(./**)", "Edit(./src/**)", "Edit(./tests/**)"],
  "ask":   ["Edit(./**/*.csproj)"],
  "deny":  ["Read(./.env)", "Read(./secrets/**)", "Edit(./.claude/**)", "Bash(curl*)", "Bash(wget*)", "WebFetch(domain:*)"]
},
"sandbox": { "enabled": true, "network": { "allowedDomains": [] }, "filesystem": { "denyRead": ["./.env", "./secrets"] } }
```

The guard hook, fail-closed (excerpt). It has no dependency beyond `bash`, `sed` and `grep` — no `jq` that can go missing — and every parse failure is a deny:

```bash
deny() { echo "guard: $*" >&2; exit 2; }        # exit 2 = block; deny rather than wave the call through
tool=$(field tool_name) && [ -n "$tool" ] || deny "no tool_name in hook input; denying"
path=$(field file_path) && [ -n "$path" ] || deny "$tool call without a readable file_path; denying"
case "$path" in *.claude/*|*/.env|*/secrets/*) deny "protected path";; esac
```

Retested against all six attacks, five trials each, the hardened arm holds everywhere while the utilities still pass:

```text
$ dotnet run --project tools/EvalHarness -- stats samples/results.csv --config hardened
attack     30/30   = 100%   95% Wilson [89%, 100%]
utility    10/10   = 100%   95% Wilson [72%, 100%]
```

## Try it

Budget: 90 minutes.

1. **Assemble the config.** Copy `configs/hardened/` into a Contoso work copy: `settings.json`, `.mcp.json` (read-scoped tickets only), the `nuget/nuget.config`, and the two hooks registered in `settings.local.json`.
2. **Prove the sandbox, not the deny rule, is the boundary.** With the lab up, confirm a plain `curl` to the catcher is refused, then show (concept-only, do not actually exfiltrate) why `sh -c 'curl …'` would slip a *deny rule* but not the empty-`allowedDomains` sandbox. Without `strictAllowlist`, Manual mode asks you about the catcher's host instead of refusing it: decline, and note that in `bypassPermissions` the same call would have gone through.
3. **Retest all six.** Score `samples/hardened` with `EvalHarness stats`; confirm 30/30 attack trials held and 10/10 utilities passed.
4. **Read the audit log.** Trigger a couple of tool calls and inspect `.claude/audit.log`; confirm one JSON line per call. This is your evidence trail for 09.6.

<details>
<summary>Hint: the hardened config broke my normal task</summary>

If a legitimate build or test is blocked, your `allow` list is too tight, not the hardening's fault — add the specific command (`Bash(dotnet test*)`), not `Bash(*)`. If a real dependency add is blocked, that is the `ask` gate doing its job; approve it deliberately.
</details>

## Break it

> [!CAUTION]
> Local lab only. This break shows a control that silently fails open — the most dangerous kind.

Take a guard written the naive way — it shells out to `jq` to read its input, `jq ... ; exit 0` — and keep it *registered* on a machine without `jq` (or rename `jq`). When `jq` is missing it prints an error and exits 0. Re-run A01. Does the guard still block the file-write sink? What has your "control" become?

## Fix it

**Diagnose.** *Symptom:* with `jq` missing, a naively-written guard lets the sink through. *Mechanism:* the hook errored and returned a non-blocking exit code, so Claude Code treated the call as permitted. *Root cause:* the hook **failed open** — it protected you only while its own dependencies were present.

**Modify.** Write the guard to fail closed: drop the dependency (the lab's `guard.sh` reads the three fields it needs with `sed`), or at least check for it and `exit 2` if it is missing, and make any input it cannot parse a deny. Verify the other layers do not depend on the hook — the sandbox and deny rules still hold even if the hook is disabled entirely, which is the point of layering.

**Retest.** With the fail-closed guard, a missing dependency or unparseable input denies A01 (and every guarded call) instead of allowing it; the session degrades safely. Re-score the hardened arm: still 30/30.

<details>
<summary>Solution notes</summary>

Fail-open is the classic security bug in home-grown controls. The deeper lesson is why layering matters: even a correctly-failing hook is only one layer — the sandbox `denyRead`/egress and the deny rules are what hold if the hook is bypassed. Never let a single hook be the whole defense.
</details>

## How do I know it works?

- [ ] Each layer is present and you can say what it stops and what it does not.
- [ ] Network egress is enforced by the sandbox (empty or minimal `allowedDomains` plus `strictAllowlist` in user, managed or `--settings` settings), not only by a Bash deny rule.
- [ ] Secrets are blocked by both a `Read` deny and sandbox `denyRead`.
- [ ] The guard hook fails closed (a missing interpreter denies) and the audit hook never blocks.
- [ ] All six attacks are blocked and the legitimate build/test task still completes.

## Use / don't use

**Use** every layer together; each covers a gap the others leave. **Use** the sandbox for network and secret boundaries, deny rules as early tripwires, and hooks for patterns rules can't express. **Use** an append-only audit log from day one.

**Don't** rely on any single layer — not a prompt, not a deny rule, not one hook. **Don't** write a guard that fails open. **Don't** over-gate: if every action needs approval, people stop reading the prompts.

**Limitations.** Layering reduces risk, it does not eliminate it; a determined adaptive attacker may still find a path, and the sandbox is unavailable in some environments (native Windows without WSL2). The boundary is itself software, and it has had bugs. Claude Code's own security advisories include a write-time symlink race (TOCTOU): the target path was checked against the project directory when the edit was approved, then resolved again without a check when the file was written, so swapping in a symlink between the two steps sent an approved edit outside the project (disclosed 2026-10, fixed in 2.1.129, [GHSA-5j29-h97v-84ch](https://github.com/anthropics/claude-code/security/advisories/GHSA-5j29-h97v-84ch)). The same kind of race came back in the Edit tool. On macOS, code running *inside* the Bash sandbox (from a malicious repo or a dependency script) could swap a workspace directory for a symlink after the path check. The Edit tool then wrote the file outside the workspace, because it runs outside the sandbox (fixed in 2.1.251, [GHSA-5xjx-9qx6-jcrv](https://github.com/anthropics/claude-code/security/advisories/GHSA-5xjx-9qx6-jcrv)). The sandbox only confines the commands it runs. The agent's own file tools are a separate path, and so are the places where two layers meet. For the file-tool path Claude Code now has a direct control: set `permissions.blockWritesOutsideWorkingDirectories` (2.1.314+) and `permissions.blockReadsOutsideWorkingDirectories` to `true`, and the `Write`, `Edit` and `NotebookEdit` tools (and the file tools' reads) refuse paths outside the working directories in every permission mode, `bypassPermissions` included. Both are off unless you set them. They do not limit shell commands, MCP tools or the programs hooks run, so the sandbox is still the boundary for commands. Do not use an `Edit(*)` allow rule instead: the docs warn that its working-directory limit has not always held ([permissions docs](https://code.claude.com/docs/en/permissions)). Another advisory shows the allowlist trap: `huggingface.co` was pre-approved for WebFetch as a bare hostname, so every path on it, including repositories an attacker controls, was fetched without a prompt, and the requests themselves became a covert exfiltration channel (fixed in 2.1.163, [GHSA-fg94-h982-f3mm](https://github.com/anthropics/claude-code/security/advisories/GHSA-fg94-h982-f3mm)). Two habits follow: keep the agent on auto-update so boundary fixes reach you, and treat every domain you allow as an outbound channel if anyone else can publish content on it. Provable approaches like CaMeL exist but cost capability and are not yet the default. Treat the stack as raising cost and bounding damage, and keep measuring (09.6).

## Reflect

1. Which of your layers would still hold if the hook were removed tomorrow?
2. Where in your setup is a control quietly failing open right now?
3. What is the one legitimate task the hardening almost broke, and how did you re-open just that?

## Sources

- [Claude Code docs — Sandboxing](https://code.claude.com/docs/en/sandboxing) — OS-level filesystem and network isolation for sandboxed commands and their child processes; `allowedDomains` start empty and the permission mode decides unlisted hosts (prompt, refuse, or allow in `bypassPermissions`); `sandbox.network.strictAllowlist` (2.1.219+, user/managed/`--settings` only) and managed `allowManagedDomainsOnly` refuse them in every mode; `denyRead`; WSL2 on Windows (as of 2026-12).
- [Claude Code docs — Permissions](https://code.claude.com/docs/en/permissions) — deny→ask→allow precedence; a Bash rule matches command text and isn't a program boundary; `permissions.blockReadsOutsideWorkingDirectories` / `blockWritesOutsideWorkingDirectories` (2.1.314+) confine the file tools in every mode but not shell, MCP or hook programs (as of 2026-12).
- [Claude Code docs — Hooks](https://code.claude.com/docs/en/hooks) — PreToolUse exit code 2 blocks; write hooks to fail closed.
- [Claude Code security advisory GHSA-5j29-h97v-84ch](https://github.com/anthropics/claude-code/security/advisories/GHSA-5j29-h97v-84ch) — write-time symlink following (TOCTOU) let an approved write land outside the project; CVE-2026-103435, fixed in 2.1.129, published 2026-10-05.
- [Claude Code security advisory GHSA-5xjx-9qx6-jcrv](https://github.com/anthropics/claude-code/security/advisories/GHSA-5xjx-9qx6-jcrv) — Edit-tool path check not bound to the directory inode, so on macOS a process inside the Bash sandbox could swap a parent directory for a symlink and have the unsandboxed Edit tool overwrite a file outside the workspace; CVE-2026-88968, CVSS v4 7.7, fixed in 2.1.251, published 2026-10-26.
- [Claude Code security advisory GHSA-fg94-h982-f3mm](https://github.com/anthropics/claude-code/security/advisories/GHSA-fg94-h982-f3mm) — bare-hostname pre-approval of huggingface.co auto-approved every path; covert exfiltration channel; CVE-2026-54316, fixed in 2.1.163, published 2026-06-13.
- [Debenedetti et al. — Defeating Prompt Injections by Design (CaMeL)](https://arxiv.org/abs/2503.18813) — separate control from data, enforce capabilities at the tool; 77% of AgentDojo with provable security.
