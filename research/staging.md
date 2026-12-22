# Staging — things worth considering

Temporary document for the current week. The daily run appends class **A** and **B**
candidates here (full records); the weekly review evaluates them, archives this content into
`weekly/YYYY-Www.md`, and resets this file. Nothing here is course material.

## Candidates

### C-20261222-01 · Claude Code ZDR no longer covers the default model: Opus 5.6 is a "Covered Model" that requires data retention

- **Class:** A
- **Kind:** correction
- **Date discovered:** 2026-12-22
- **Date published:** 2026-12-21
- **Source:** https://code.claude.com/docs/en/zero-data-retention (primary, fetched this session, section "Model availability under ZDR"); https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md (primary, fetched, 2.1.354: "Changed the default Opus to one that requires data retention, unless your organization is confirmed for zero data retention"); https://www.anthropic.com/news/claude-opus-5-6 (primary, fetched, release 2026-12-21)
- **Organization/researchers:** Anthropic
- **Category:** enterprise/hosting/compliance
- **What changed:** With Claude Opus 5.6 (released 2026-12-21) becoming the Claude Code default on most plans, the ZDR page now says Opus 5.6 is a "Covered Model" that requires data retention unless Anthropic confirms the organization is eligible to use it under ZDR and the org accepts the required terms. Fable 5 / 5.1 / 5.2 are also Covered Models that require retention by default. In a ZDR org these models are absent or disabled in `/model` and the server rejects requests (`In order to access this model, your organization or workspace must have data retention enabled.`); the documented workaround is `/model claude-opus-5-5`. 2.1.354 also says Enterprise plans get Opus 5.6 / Sonnet 5.6 off until an admin enables them, and Bedrock stays on older Opus/Sonnet in EU, Japan and Australia while no 5.6 profile exists there.
- **Technical summary:** ZDR is no longer a property of the organization alone; it is organization × model. The newest/default models can carry a model-specific retention requirement, so "we have ZDR" does not mean "every request is unretained" or "developers get the default model". The same docs page (data-usage) now also lists a session-quality-survey transcript share ("Yes" uploads transcript, subagent transcripts and raw session log; retained up to 6 months; local archive under `~/.claude/feedback-bundles/` on Bedrock/Google Cloud/Foundry), another row-8 feedback copy.
- **Why it might matter:** Lesson 12.4's data-handling inventory teaches that the contract decides which retention applies. A learner advising an enterprise would act on "ZDR available to qualified Enterprise organisations" by assuming it covers all model use. The new fact changes the advice: pin the model per org (managed model settings), expect the default to fail in ZDR orgs, and add "model-specific retention requirements" as a row legal must see. Residency/region gaps (Bedrock EU/JP/AU on older models) also touch 12.1's "newest models lag in some regions" point.
- **Evidence of adoption:** vendor documentation and changelog only (vendor policy, not a claim about effect)
- **Major organizations using it:** n/a (vendor policy)
- **Open-source implementation:** none
- **Paper:** none
- **Code:** none
- **Relationship to existing course material:** lesson 12.4 (`lessons/module-12/lesson-04.md`, "Rows 8 and 9…" paragraph and the retention inventory rows 5 and 8; reading list entry for Data usage); lesson 12.1 (regional model availability); `references/research-log.md` row for Claude Code Data usage. `lookup "Covered Models"` and grep for "requires data retention" find nothing in course or registry.
- **Potential course lesson:** FIX 12.4: the sentence "commercial accounts have a 30-day standard retention, with zero data retention available to qualified Enterprise organisations" is now incomplete in a way a learner would act on; add that ZDR is per organization *and per model* (some models, including the default Opus 5.6 as of 2026-12, require data retention unless separately approved), plus the 6-month survey-share retention as a row-8 copy. Optionally one sentence in 12.1 that Bedrock EU/JP/AU stay on older models at launch.
- **Confidence:** high
- **Recommendation:** FIX 12.4 (one or two sentences, refresh last_verified and the research-log row); no new lesson
