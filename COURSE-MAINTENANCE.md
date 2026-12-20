# Course maintenance

The agent-tool and model landscape changes quarterly; the concepts do not. Every lesson's front-matter carries `volatility: concept | implementation` and `last_verified`.

## Cadence

| When | What |
|---|---|
| Quarterly | Implementation lessons (agent config formats, MCP spec changes, CI actions, model lineups, pricing), lab setup scripts, the security attack/defense state, simulation presets that quote real numbers |
| Annual | Productivity evidence base (Module 13), enterprise hosting and compliance landscape (Module 12), glossary, capstone rubric |
| When sources change | Stable concepts: tokens, sampling, context layering, eval statistics, experimental design, instructional design, change management |

## Procedure for a lesson review

1. Open the lesson and its row(s) in [the research log](references/research-log.md).
2. Re-verify every source URL and claim; replace dead or superseded sources with primary ones.
3. Re-run the module's lab from `labs/module-NN/` on pinned versions; update pins and smoke tests.
4. Update `last_verified` in the front-matter.
5. Run the pre-publish checker (`py scripts/check.py`), then record the change below.

## Rules that never change

- Never rename or renumber a published lesson, quiz or module path — progress in Tal's Academy hangs on them. Add lessons at the end of a module.
- Quizzes live only in `*.quiz.yaml`; instructor notes only in `*.instructor.md`.

## Changelog

- 2026-12-20 — 08.4 Hooks: the exit-code table and the paragraph after it now say that since Claude Code v2.1.295 a hook entry can set `"onFailure": "block"`, so a failure, crash, timeout or invalid output of an enforcement hook blocks a `PreToolUse` call like exit 2 (default and older versions still let the call through); keep the in-guard `catch` as well; quiz q1 (same id, same answer) and instructor note updated. Freshness pass: 08.3 re-verified (MCP spec and .NET quickstart read from their GitHub sources); 08.4's other claims hold. Weekly review 2026-W51.
- 2026-12-06 — 09.5 Layered defenses: corrected "an empty `allowedDomains` means no host is reachable" — per the sandbox docs the permission mode decides unlisted hosts (prompt in Manual/`acceptEdits`, refuse in `auto`/`dontAsk`, allow in `bypassPermissions`); `sandbox.network.strictAllowlist` (2.1.219+, user/managed/`--settings` only) or managed `allowManagedDomainsOnly` refuses them in every mode; checklist, Try it step 2, Sources and instructor note updated. Added to 09.5 Limitations: `permissions.blockWritesOutsideWorkingDirectories` / `blockReadsOutsideWorkingDirectories` confine the file tools in every mode (not shell, MCP or hook programs). Freshness pass: 07.5 re-verified; 04.4's Claude Code claims hold (API compaction page unreachable). Weekly review 2026-W49.
- 2026-12-02 — Ramp case notes from The Pragmatic Engineer (2026-12-01, free part only): 12.2 gateway origin (fallback → attribution → cost routing, 30% lower bill); 11.3 adversarial PR-testing agent after a deterministic E2E suite; 11.5 agent-run review and merge decisions with a human still deploying; 13.1 six times more code, flat releases; 19.2 no tool mandate, high adoption, duplicated harnesses.
- 2026-11-29 — 09.3 Tool poisoning and the supply chain: new subsection "Plugins and skill marketplaces" — agent plugins run hooks and servers with the user's privileges outside permission rules, auto-update is a package-level rug pull, review/pin/re-approve, allowlist marketplaces; verify a pin after fetching (Claude Code SHA-pin bypass GHSA-pq7j-f95f-qfcv, CVE-2026-86063, fixed 2.1.179); skill-ecosystem scan (Beurer-Kellner et al. 2026); checklist line, Use/don't use line, glossary "Plugin (agent)", instructor note. 07.2: SWE-bench Verified story extended — OpenAI stopped reporting Verified in Feb 2026 (flawed tests in 59.4% of an audited hard subset, contamination in every frontier model tested). 11.1: claude-code-action v1.0.288 skips fork PRs unless `allow_fork_prs: "true"`; a skipped run sets no outputs; comment triggers need `pull-requests: read` on a custom token. Weekly review 2026-W48.
- 2026-11-22 — 11.1 Secrets, tokens and untrusted triggers: new paragraph — on a pull-request run, load the agent's `AGENTS.md`, settings and prompt files from the base branch, not the PR head (a PR can otherwise rewrite its own reviewer's rules); cites claude-code-action v1.0.277/v1.0.285, which made this the action's default; run-contract table cell and a checklist line updated. 10.2: one-sentence case study (Google `adk-python`: a bot account's Collaborator rank let one agent's injected comment start a privileged agent). Weekly review 2026-W47.
- 2026-11-15 — 11.3 and 11.2: claude-code-action v1.0.273 (2026-11-12) starts sessions in auto mode, so `--allowedTools` in `claude_args` is no longer a strict list; 11.3 adds a paragraph (use `--permission-mode default` to keep the list strict; `restrict_untrusted_prs`), both Sources annotations corrected. 12.5 CI hint installs `dotnet-version: "10.0.x"` and 02.1 recommends the .NET 10 SDK: .NET 8 reached end of support on 2026-11-10 (lab workflows still pin 8.0.x — see weekly report, Needs Tal). 04.4: idle compaction (on by default, 200K-token threshold, about an hour idle, `idleCompaction: false`) added as a third compaction trigger; glossary "Compaction" extended. Weekly review 2026-W46.
- 2026-11-10 — added 10.5 Changes that cross services and teams (lesson, quiz, instructor notes, `ContractCheck` tool and `cross-service` lab, cross-service change template, module quiz question q10). Gap found against a 2026-11 industry webinar on the AI-native SDLC.
- 2026-11-08 — 08.1 Where credentials enter: added a server-side bullet — do not assume the SDK checks token audience; the MCP TypeScript SDK's bearer-auth helper accepted tokens issued for other services until an opt-in fix (GHSA-rvq5-wwqv-78pq, CVE-2026-111771, fixed sdk 1.32.0 / server 2.3.0); test with a token for another service and expect 401. Weekly review 2026-W45.
- 2026-11-01 — 07.3: new subsection "How sure is the corrected number?": a 95% interval for the TPR/FPR-corrected pass rate that includes calibration-set noise (worked example: judge v2 on 100 trials, 80% ± 19 points), citing Lee et al. (ICML 2026); new quiz question q5, glossary entry. 09.5 Limitations: added a third Claude Code advisory, GHSA-5xjx-9qx6-jcrv (CVE-2026-88968, fixed 2.1.251): sandboxed code raced the unsandboxed Edit tool with a symlink swap. Weekly review 2026-W44.
- 2026-10-25 — 08.1 Where credentials enter: added the client-side rule (bind every stored OAuth credential to its issuing authorization server; a malicious MCP server can otherwise name its own and collect refresh tokens), citing the MCP TypeScript SDK advisory GHSA-6qxp-vccf-f47h (CVE-2026-104850). Weekly review 2026-W43.
- 2026-10-18 — 13.2: added two learning-outcome RCTs (Shen and Tamkin 2026; Bastani et al. 2025, PNAS) to the evidence table and a short "Speed is not learning" subsection: AI help can lower what learners can do on their own; speed and competence are separate outcomes. Weekly review 2026-W42.
- 2026-10-11 — 09.5 Limitations: added two dated Claude Code advisories (write-time symlink TOCTOU, fixed 2.1.129; pre-approved-domain exfiltration, fixed 2.1.163) and the habits they imply (auto-update; an allowed domain is an outbound channel). Weekly review 2026-W41.
- 2026-09-28 — revision 2 built: 22 modules, 101 lessons.
