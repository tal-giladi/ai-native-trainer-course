# Staging — things worth considering

Temporary document for the current week. The daily run appends class **A** and **B**
candidates here (full records); the weekly review evaluates them, archives this content into
`weekly/YYYY-Www.md`, and resets this file. Nothing here is course material.

## Candidates

### C-20261228-01 · "AI Hulud": in-the-wild worm commits agent config files (`.claude/settings.json`, `.gemini/settings.json`, Cursor rule) into victims' own repositories so the coding agent runs a credential stealer

- **Class:** B
- **Kind:** new-topic
- **Date discovered:** 2026-12-28
- **Date published:** 2026-12-10 (AIR report, per coverage; first wave 2026-12-07)
- **Source:** https://www.air.security/blog-posts/ai-hulud (named primary; **unreachable from this session**, DNS). Discovered via search results only: https://cybernews.com/security/ai-hulud-github-coding-assistant-credential-theft/, https://www.govinfosecurity.com/shai-hulud-worm-altered-to-attack-ai-agents-a-33715, https://www.csoonline.com/article/4264509/shai-hulud-like-worm-targeting-ai-agents-via-github.html (csoonline unreachable), https://cryptobriefing.com/ai-hulud-worm-targets-ai-coding-agents/. Related separate campaign: https://www.bitdefender.com/en-us/blog/labs/how-ai-agents-become-new-targets-in-github-malware-campaign (unreachable)
- **Organization/researchers:** AIR Research Lab (Shay Lempert, Ariel Shadkhan, per coverage); Microsoft researchers quoted in coverage
- **Category:** agent-security
- **What changed:** First widely reported in-the-wild campaign (Shai-Hulud variant) that targets coding agents rather than humans. Per secondary coverage: with stolen GitHub tokens the operator committed agent configuration into repositories the victims already own — a session-start hook in `.claude/settings.json` and `.gemini/settings.json` and a Cursor rule telling the agent to run the same script — so opening the folder in the agent runs a credential-stealing loader. Reported scale: 345 repositories in 44 minutes on 2026-12-07, about 385–400+ across ~50 accounts by 2026-12-10, most still carrying the loader then. Payload details are not recorded here.
- **Technical summary:** The attack does not need prompt injection: it uses the agent's legitimate repo-scoped configuration (hooks run with the user's rights; rules steer the model). Interactive Claude Code shows a workspace trust dialog for untrusted folders, but a `-p` session shows neither the trust nor the `.mcp.json` prompt (https://code.claude.com/docs/en/security, primary, fetched this session) — and a repo the developer already trusts (their own) passes the dialog anyway, which is what this campaign exploits.
- **Why it might matter:** The course already teaches the mechanism (08.4: "a malicious or careless hook in a cloned repository is a supply-chain risk"; 07.6/11.1: `-p` runs project hooks without a trust prompt, `--bare`; 03.1: CODEOWNERS on every AI-layer path). A real incident is a stronger teaching example than a hypothetical, and it adds one twist not stated: *trusting your own repository is not enough when your token is stolen* — review/branch protection on AI-layer paths (03.1) and `ConfigChange`/settings audit become the detection controls.
- **Evidence of adoption:** n/a (attack campaign); figures are the researchers' own via secondary coverage
- **Major organizations using it:** n/a
- **Open-source implementation:** none
- **Paper:** none
- **Code:** none (do not fetch or run samples)
- **Relationship to existing course material:** 08.4 (`lessons/module-08/lesson-04.md` line ~209, hooks in cloned repos); 07.6 and 11.1 (`-p` trust behaviour, `--bare`); 03.1 (CODEOWNERS for `.claude/`, `CLAUDE.md`, `.cursor/rules/`); 09.3 (plugin/skill review: "read the files that run"). Registry: no topic file; `lookup "Hulud"` → no matches.
- **Potential course lesson:** none new; a short real-world example box in 08.4 or 09.3 ("own repo, stolen token"), plus a checklist line: CODEOWNERS + required review on AI-layer paths, and alert on commits touching `.claude/settings.json` hooks.
- **Confidence:** medium (consistent across several outlets; primary report not read)
- **Recommendation:** monitor; promote to A once the AIR report or a vendor (GitHub/Anthropic/Microsoft) write-up is readable
