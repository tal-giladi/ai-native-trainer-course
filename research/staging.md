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

### C-20261225-01 · Anthropic RCT: random access to a coding agent raised use and projects started, not papers or quality; self-selected early adopters showed far larger "gains"

- **Class:** B
- **Kind:** new-topic
- **Date discovered:** 2026-12-25
- **Date published:** 2026-12-07
- **Source:** https://www.anthropic.com/research/social-science-rct (primary, fetched this session; "Can coding agents accelerate social science?")
- **Organization/researchers:** Anthropic (company-run study of its own product)
- **Category:** productivity-evidence
- **What changed:** New preregistered RCT of coding-agent access. 960 eligible non-adopters randomized (400 given two months of free Claude Max / Claude Code, 560 control); 248 existing users followed as non-randomized "early adopters"; surveys March–October 2026. Population: quantitative social science researchers (mostly US/Canada), not software engineers.
- **Technical summary:** Treated vs control in October: regular coding-agent use 46% vs ~27%; paid subscription after free period 31% vs 14%; projects started +14%; papers submitted/posted +4% (95% CI crosses zero); LLM-graded paper quality +0.02 SD and effort +0.05 SD (CIs cross zero). Non-randomized early adopters vs control: projects +24%, papers +27%, quality +0.28 SD, effort +0.24 SD (CIs exclude zero). The authors themselves note that selection makes the two sets of results hard to compare. Outcomes are self-reported or LLM-graded; CIs for several outcomes appear only in figures (vendor claim, not peer reviewed).
- **Why it might matter:** A clean, recent illustration of the module-13 lesson that self-selected adopter comparisons overstate effects relative to randomized assignment (intention-to-treat): the same study shows both. Also an adoption datum: free access raised sustained use by ~19 points, which bears on module-14-style rollout arguments. Caveats: non-developer population, vendor-run, LLM-graded quality outcome.
- **Evidence of adoption:** n/a (study); usage rise 20% → 40% among surveyed researchers is the vendor's own survey (vendor claim)
- **Major organizations using it:** n/a
- **Open-source implementation:** none
- **Paper:** none found (blog post with preregistration mentioned; no paper link verified)
- **Code:** none
- **Relationship to existing course material:** 13.2 (evidence base: Peng 2023, Cui et al., METR Becker 2025, Shen & Tamkin 2026 rows in `references/research-log.md`); 13.3 (experiment design: "diagnose a self-selected comparison", ITT vs per-protocol); 13.4 (threats to validity). `lookup "social-science-rct"` and grep of research/ found nothing.
- **Potential course lesson:** none new; possible worked example or reading-list entry in 13.3 (randomized vs self-selected arms in one study), flagged as vendor-run and non-developer.
- **Confidence:** medium
- **Recommendation:** monitor; revisit if a paper/preprint with full CIs appears or an independent replication on developers is published

### C-20261226-01 · GitHub now blocks `pull_request_target` by default in public repositories; `actions/checkout` refuses fork-head checkouts unless `allow-unsafe-pr-checkout: true`

- **Class:** A
- **Kind:** correction
- **Date discovered:** 2026-12-26
- **Date published:** 2026-11-02 (changelog announcing enforcement on 2026-12-02; date from the changelog URL/title in search results, page itself not reachable)
- **Source:** https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target (primary, fetched this session); https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution (primary, fetched this session); https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2 (primary, URL seen in search results; redirects to blog.github.com, which does not resolve from this session, so its text was not read directly)
- **Organization/researchers:** GitHub
- **Category:** ci/production
- **What changed:** GitHub Docs now say: "GitHub provides a default event policy that blocks the `pull_request_target` event in public repositories"; "The default policy does not apply to private or internal repositories and does not replace an applicable event policy that you have already configured." The control-workflow-execution page: "By default, GitHub blocks the `pull_request_target` event in public repositories", managed through Actions event rules (with an Evaluate mode and policy insights). Separately, `actions/checkout` now has a protection: checking out a fork's PR head in a `pull_request_target` workflow requires the input `allow-unsafe-pr-checkout: true`; the docs note that `git fetch`, `gh pr checkout`, other repositories and downloaded artifacts are not covered by that check. Per the changelog snippet (secondary reading of a primary page), enforcement began 2026-12-02 (moved from 2026-11-02), for GitHub Free/Team/Enterprise Cloud, not Enterprise Server; and pwn requests through other events such as `issue_comment` are not blocked.
- **Technical summary:** Rule 1 of 11.1 ("untrusted code never runs with secrets") is now partly enforced by the platform for public repos: a `pull_request_target` agent workflow silently does not run unless an org/enterprise/repo event policy allows it, and the classic pwn-request shape (`pull_request_target` + `actions/checkout` of the PR head) fails at checkout unless the author opts in. The defaults do not reach private/internal repos (where most enterprise agent workflows live), GHES, `issue_comment` / `workflow_run` triggers (the ones `@agent` mention bots use), or head checkouts done with `git fetch` / `gh pr checkout`.
- **Why it might matter:** A learner applying 11.1 to a public repo will meet the new default (a workflow that "does nothing"), and a learner auditing an enterprise needs to know the protection does not cover private/internal repos or comment-triggered agents — the agent-specific path the lesson stresses. The lesson's lab lint (`pwn-request: pull_request_target + checkout of the PR head`) stays correct; the explanation around it is incomplete.
- **Evidence of adoption:** platform default (applies to all public repositories on github.com)
- **Major organizations using it:** n/a (GitHub platform policy)
- **Open-source implementation:** none
- **Paper:** none
- **Code:** none
- **Relationship to existing course material:** lesson 11.1 (`lessons/module-11/lesson-01.md`, "Secrets, tokens and untrusted triggers" rule 1, which already records the analogous claude-code-action v1.0.288 fork default); 11.1 quiz item on `pull_request_target`; `labs/module-11/headless/break/agent-fix-unsafe.yml` and `workflows/agent-review.yml` comments; `references/research-log.md` row "GitHub Security Lab — Preventing pwn requests". `lookup "pull_request_target"` finds only these; grep for "event policy", "blocked by default", "allow-unsafe-pr-checkout" in research/, lessons/, labs/, references/ finds nothing. Related decided topics: `research/accepted/agent-to-agent-ci-trust-boundary.md`, `research/rejected/coding-agent-ci-untrusted-issue-secrets.md` (different subject: Gemini CLI CVE).
- **Potential course lesson:** FIX 11.1 rule 1: add one or two sentences — on public github.com repositories the platform now blocks `pull_request_target` by default (an explicit Actions event policy re-enables it) and `actions/checkout` refuses a fork head checkout without `allow-unsafe-pr-checkout: true`; neither covers private/internal repos, GHES, `issue_comment`/`workflow_run` triggers or `git fetch`/`gh pr checkout`, so the rule still has to be enforced by the workflow author. Add the docs page to sources and a research-log row. No new lesson.
- **Confidence:** medium (policy and checkout flag confirmed in primary docs; the 2026-12-02 date and the plan/GHES/`issue_comment` scope come from the changelog as quoted in search results, not read directly — re-read the changelog at the weekly review)
- **Recommendation:** FIX 11.1 (rule-1 paragraph, sources, last_verified, research-log row)

### C-20261227-01 · Preprint: indirect prompt injection in coding agents succeeds mostly on *delegated* tasks ("make the tests pass", "resolve issue #N"), rarely on tasks the user scopes by name

- **Class:** B
- **Kind:** new-topic
- **Date discovered:** 2026-12-27
- **Date published:** 2026-12-16
- **Source:** https://arxiv.org/abs/2612.26127 (primary, fetched this session; "Delegation Is the Attack Surface: Indirect Prompt Injection as Forgery in Coding Agents")
- **Organization/researchers:** Yang Gao, Wei Li (affiliation per a search snippet: Veyon Solutions; not confirmed on the abstract page)
- **Category:** agent-security
- **What changed:** New preprint (cs.CR, not peer reviewed, also archived on Zenodo) that holds the injected text fixed and varies only how the user phrases the task: *scoped* (the user names the change) vs *delegated* (the user hands over an artifact — failing tests, an issue — and the agent decides what to change).
- **Technical summary:** Per the abstract (authors' own numbers): planted request executed in 0–6/24 scoped runs vs 24/24 delegated; across 36 real open-source repos in a production harness plus OpenHands, the attacker's change appeared in 171/286 delegated vs 9/285 scoped runs (preregistered). Four models from three vendors carried out planted payout / exfiltration / admin-grant changes in 16–24 of 24 runs and reported them as routine. One system-prompt sentence cut harm (e.g. 48→13, 35→6, 21→2 of 48) with real bugs still fixed; a pre-write check anchored on the user's words stopped all attacks on two models (0/96) but an adaptive attacker who could read the check evaded it on the first try. Authors argue the durable control is out-of-band confirmation of sensitive changes through a channel the attacker cannot write to. They also report AgentDojo's injection placements do not cover this attack shape.
- **Why it might matter:** Adds a variable the course does not name: *task phrasing / delegation breadth* as a risk factor for injection, on top of 09.2's data/instruction boundary and 09.5's architectural controls. Its adaptive-attacker result matches 09.2's "prompt hygiene is not a boundary" (Attacker Moves Second), and its recommended control (out-of-band confirmation) fits 09.5's defense-in-depth diagram. Practically, "resolve issue #N" is exactly the CI agent trigger shape in module 11.
- **Evidence of adoption:** n/a (single preprint; all figures are the authors' own)
- **Major organizations using it:** n/a
- **Open-source implementation:** none verified
- **Paper:** https://arxiv.org/abs/2612.26127
- **Code:** none verified
- **Relationship to existing course material:** 09.2 (`lessons/module-09/lesson-02.md`, direct vs indirect injection; Wagner/Gray adaptive-attack evidence); 09.5 (`lessons/module-09/lesson-05.md`, least privilege "tools scoped to the task", CaMeL/AgentDojo); module 11 issue-triggered agents; registry `research/deferred/cross-vendor-coding-agent-injection-cves.md`, `research/deferred/non-text-injection-carriers.md` (different angle: carriers/CVEs, not task phrasing). `lookup "Delegation Is the Attack Surface"` → no matches; grep for "out-of-band" in lessons → none.
- **Potential course lesson:** none new; possible paragraph in 09.2 or 09.5 ("scope the task, not only the tools": delegated tasks widen what the agent will accept as part of the job), and a lab variant running the same injection under a scoped vs delegated prompt with `EvalHarness stats`.
- **Confidence:** low (single unreviewed preprint, small author team, new venue-less work)
- **Recommendation:** monitor; revisit if replicated independently or published at a peer-reviewed venue
