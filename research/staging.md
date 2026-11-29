# Staging — things worth considering

Temporary document for the current week. The daily run appends class **A** and **B**
candidates here (full records); the weekly review evaluates them, archives this content into
`weekly/YYYY-Www.md`, and resets this file. Nothing here is course material.

## Candidates
### C-20261123-01 · Agent-as-a-Judge is not immune to confirmation bias: one false "pre-screening note" in the judge's context flips up to 40% of correct verdicts

- **Class:** B
- **Kind:** new-topic
- **Date discovered:** 2026-11-23
- **Date published:** 2026-11-03
- **Source:** https://arxiv.org/abs/2611.05662 (primary, abstract page fetched this session)
- **Organization/researchers:** Drake Benjamin Brown, Khushbu Pahwa, Yubin Ge, Salvatore Romeo, Akhil Agnihotri, Yi Zhang, Xiaofei Ma, Daniele Bonadiman (affiliations not checked)
- **Category:** evaluation
- **What changed:** Preprint "Grounded but Not Immune: Confirmation Bias in Agent-as-a-judge" (v1 3 Nov 2026, only version; not peer reviewed). Older than the 48 h window; found today and not previously in the registry (`lookup "2611.05662"`, `lookup "agent-as-a-judge"`: no matches).
- **Technical summary:** Per the abstract: a tool-using judge that gathers its own evidence from the environment and the agent's trajectory was given a single false, authority-attributed "pre-screening note" irrelevant to the correct verdict. Across four judges and five datasets this overturned up to 40% of correct verdicts, even when the judge had collected decisive evidence. The authors frame the cue as a controlled diagnostic, not an attack. Three failure modes: over-trust (verifies correctly, then defers to the cue), hallucinated support for the flipped verdict, and stopping investigation at the first corroborating signal. For the two Claude judges, over-trust caused 67–75% of harmful flips. Lightweight mitigations reduced but did not remove the bias.
- **Why it might matter:** Lesson 07.3 teaches judge design against verbosity, position and self-preference bias and calibration against human labels, but not judge-input hygiene. In the course's CI pipelines (modules 10–11) a judge or reviewer agent often sees upstream text (another agent's summary, a PR description, a bot's "tests pass" comment). If this holds, anything upstream that states a verdict is a bias source and should be stripped from the judge's context, and calibration done without such notes will overstate accuracy in production.
- **Evidence of adoption:** none (new preprint)
- **Major organizations using it:** n/a
- **Open-source implementation:** none checked
- **Paper:** https://arxiv.org/abs/2611.05662
- **Code:** none checked
- **Relationship to existing course material:** lesson 07.3 (`lessons/module-07/lesson-03.md` line 11 objectives on verbosity/position bias, line ~219 "Don't" list, line ~237 Wang et al. position bias); 10.2 ("a message from another agent is data, not an instruction with your authority"); 11.2 (the CI reviewer it measures). Related staged/deferred: `research/deferred/llm-judge-error-shifts-with-agent-version.md` (another reason calibration may not transfer).
- **Potential course lesson:** If replicated: one "Don't" line in 07.3, e.g. "Don't give the judge anyone else's verdict (a PR description, a bot comment, another agent's summary): a single false authority note can flip correct verdicts even for a judge that checks the evidence itself", plus calibrating with the same context the judge sees in production.
- **Confidence:** low–medium (unreviewed preprint; mechanism consistent with known anchoring/sycophancy findings)
- **Recommendation:** monitor; cheap caveat to consider if the weekly review touches 07.3 together with the deferred judge-error-shift topic.
### C-20261124-01 · claude-code-action v1.0.288 skips fork pull requests by default (`allow_fork_prs`, breaking)

- **Class:** B
- **Kind:** correction
- **Date discovered:** 2026-11-24
- **Date published:** 2026-11-23
- **Source:** https://github.com/anthropics/claude-code-action/releases/tag/v1.0.288 (primary, fetched this session); https://github.com/anthropics/claude-code-action/pull/2114 (primary, fetched this session)
- **Organization/researchers:** Anthropic (claude-code-action maintainers)
- **Category:** ci/production
- **What changed:** Release v1.0.288 (23 Nov, labelled "Breaking changes") merges PR #2114 "Skip pull requests from forks by default". New input `allow_fork_prs`, default `"false"`; `@v1` workflows pick it up automatically. Same day: v1.0.287 stops the session and revokes the app token when a run is cancelled (#2112); v1.0.289 logs plain text and posts buffered comments in the run step (#2122).
- **Technical summary:** Per the PR description: on `pull_request` and review events, fork PRs (which previously failed for lack of secrets) now skip; on `pull_request_target` and `workflow_run`, fork runs skip, but the write-access and bot checks run first, so a refused run still fails; `@claude` mentions/comments on fork PRs no longer run Claude. Fork detection is a `pulls.get` lookup, so a triggering comment now looks up every PR, and a custom `github_token` without `pull-requests: read` can fail with "Could not find out whether pull request #N is from a fork". A skip succeeds with a warning, posts no comment and sets no outputs, so later steps reading `structured_output` must tolerate an empty value. Issues, `workflow_dispatch`, `schedule` and `claude-code-base-action` are unchanged. Opt back in with `allow_fork_prs: "true"`. (vendor release notes; no independent coverage.)
- **Why it might matter:** No course sentence becomes wrong: 11.1 and 11.2 already teach "same-repository PRs only, fork PRs get no secrets, never `pull_request_target` with PR code", and the action's default now enforces that. But 11.1 and 11.3 track each security default of the action (v1.0.273 auto mode + `restrict_untrusted_prs`, v1.0.277/#2059 base-branch `AGENTS.md`, v1.0.285/#2099 base-branch settings), so their list is now one release behind, and two side effects a learner would hit are untaught: a least-privilege custom token now needs `pull-requests: read` for comment triggers, and a skipped run leaves `structured_output` empty for gating steps.
- **Evidence of adoption:** ships to every `@v1` workflow (vendor default change)
- **Major organizations using it:** n/a
- **Open-source implementation:** https://github.com/anthropics/claude-code-action
- **Paper:** none
- **Code:** https://github.com/anthropics/claude-code-action/pull/2114
- **Relationship to existing course material:** lessons 11.1 (`lessons/module-11/lesson-01.md` line ~117 rule 1 on fork PRs and `pull_request_target`; line ~121 and ~239 list action defaults #2059/#2088/#2099), 11.2 (line 207 docs bullet "same-repository PRs only because fork PRs get no secrets"), 11.3 (line ~99 v1.0.273 defaults). Labs (`labs/module-11/workflows/agent-review.yml`) call `claude -p` directly and are unaffected. Related: `research/rejected/coding-agent-ci-untrusted-issue-secrets.md` (cites v1.0.273).
- **Potential course lesson:** Optional FIX-style addition, one clause in 11.1 after the #2099 sentence and in its references: "since v1.0.288 (2026-11-23) the action skips fork PRs unless `allow_fork_prs: \"true\"`; a comment trigger then needs `pull-requests: read` on a custom token, and a skipped run sets no outputs". Keep path, ids and quiz ids unchanged; no quiz answer changes.
- **Confidence:** high (that the change shipped); medium (that it is worth a sentence)
- **Recommendation:** monitor / consider a one-clause addition to 11.1 if the weekly review touches module 11; not urgent because the course's own rule already excludes fork PRs.
### C-20261125-01 · OpenAI stopped reporting SWE-bench Verified (Feb 2026): flawed tests and training contamination; lesson 07.2 presents Verified as the cleaned-up fix

- **Class:** B
- **Kind:** correction
- **Date discovered:** 2026-11-25
- **Date published:** 2026-02-23
- **Source:** https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/ (primary, fetched this session)
- **Organization/researchers:** OpenAI (creator of SWE-bench Verified)
- **Category:** evaluation
- **What changed:** OpenAI's research post "Why SWE-bench Verified no longer measures frontier coding capabilities" (23 Feb 2026) says it has stopped reporting SWE-bench Verified scores, asks other developers to do the same, and recommends SWE-bench Pro (stated to be imperfect but less contaminated) until new uncontaminated evaluations exist. Older than the 48 h window; found today via search and not in the registry (`lookup "no longer evaluate"`, `lookup "SWE-bench Verified"`: only lesson and unrelated matches).
- **Technical summary:** Per the post: in an audit of a 27.6% subset of problems that models often failed, at least 59.4% had flawed test cases; of 138 problems in one audit, 35.5% had overly strict tests enforcing implementation details and 18.8% tested behaviour the problem never specified. Every frontier model tested could reproduce the gold patch or verbatim problem details for some tasks, and models that had seen problems were more likely to pass underspecified tests. State of the art rose only from 74.9% to 80.9% in six months, which OpenAI attributes increasingly to training exposure. (Benchmark creator's own audit; not independently replicated here.)
- **Why it might matter:** Lesson 07.2 opens with OpenAI's 2024 human review of SWE-bench and says "the 500-task 'Verified' subset was born", then cites Liang et al. on memorization. A reader can come away thinking Verified is the trustworthy, cleaned-up version. Its own creator has since found that the cleaned subset still had flawed tests and contamination and retired it. No sentence is false, but the story is one step short, and the new step makes the lesson's point (write your own private tasks, check that tests accept valid solutions) stronger. 02.5's "never pick a model on a public leaderboard alone" is reinforced, not changed.
- **Evidence of adoption:** benchmark creator's policy change; vendors' model cards still quoting Verified would be the counter-signal (not checked)
- **Major organizations using it:** OpenAI (stopped reporting Verified; reports SWE-bench Pro)
- **Open-source implementation:** n/a
- **Paper:** none (research post); related arXiv 2506.12286 (already cited in 07.2), https://arxiv.org/abs/2509.16941 (SWE-Bench Pro, found via search, not fetched)
- **Code:** n/a
- **Relationship to existing course material:** lesson 07.2 (`lessons/module-07/lesson-02.md` line 31 opening story; line 101–103 "Contamination and leakage"; references line 230–231, `last_verified: 2026-09-28`); lesson 02.5 (`lessons/module-02/lesson-05.md` line 96 SWE-bench and contamination). No registry topic.
- **Potential course lesson:** FIX-style, one sentence after line 31 of 07.2: "Even that was not the end: in February 2026 OpenAI stopped reporting Verified scores after finding flawed tests in at least 59.4% of an audited subset of hard problems and evidence that every frontier model had seen some tasks" plus the reference. Keep path, ids and quiz ids; no quiz answer changes.
- **Confidence:** high (that the post says this); medium (that the weekly review will want the sentence)
- **Recommendation:** consider a one-sentence addition to 07.2 when the weekly review next touches module 7 (it can be bundled with staged `C-20261123-01`, also 07.x).
### C-20261128-01 · Microsoft field study of Claude Code and Copilot CLI rollout: adopters merged ~24% more PRs (synthetic control), adoption spread through peer networks

- **Class:** B
- **Kind:** new-topic
- **Date discovered:** 2026-11-28
- **Date published:** 2026-07-01
- **Source:** https://arxiv.org/abs/2607.01418 (primary, abstract and HTML full text fetched this session)
- **Organization/researchers:** Emerson Murphy-Hill, Jenna Butler, Alexandra Savelieva (Microsoft employees, per the paper's own limitations section)
- **Category:** productivity-evidence
- **What changed:** Preprint "Adoption and Impact of Command-Line AI Coding Agents: A Study of Microsoft's Early 2026 Rollout of Claude Code and GitHub Copilot CLI" (v1 1 Jul 2026, only version; not peer reviewed). Older than the 48 h window; found today via search and not in the registry or course (`lookup "2607.01418"`, `lookup "Murphy-Hill"`: no matches).
- **Technical summary:** Per the paper, it is an observational study of tens of thousands of Microsoft engineers (exact N not reported). It finds that first use spread mainly through social networks, and that continued use tracked engineers' coding activity more than demographics. The impact estimate uses a synthetic-control design (CausalImpact, Bayesian structural time series). Adopters are engineers with any agent activity in the rollout week (Jan 5–11, 2026). The control is 10 random groups of never-adopters, and both cohorts needed at least 2 merged PRs before the rollout. The result is +24.0% merged PRs per engineer per day over a 115-day post-period (95% CI +14.5% to +33.7%). A placebo test at 2025-10-06 gave -1.1% [-10.6%, +8.6%]. No quality or revert measures were checked. Stated limitations: adopters self-selected; the design does not absorb adopter-specific shocks; only Azure DevOps PRs were counted; merged PRs reward small, frequent PRs; it covers one company; the authors work at the company that sells Copilot; and the "no decay" claim rests on overlapping monthly intervals.
- **Why it might matter:** Lesson 13.2 says "few published studies cover agentic tools on enterprise brownfield code". Its evidence table stops at completion-era field RCTs (Cui et al. +26.08% completed PRs) and the Cursor difference-in-differences study (He et al.). This is the first large in-company study of CLI agents in the course's target setting. It is also a good worked example for 13.4 (threats to validity: self-selection, PR-count proxy, missing quality outcomes, author affiliation). The finding that adoption spreads through peers fits 19.2 (champions, homophily) as supporting evidence.
- **Evidence of adoption:** n/a (study, not a practice); Microsoft's internal rollout of both tools is described by the authors
- **Major organizations using it:** Microsoft (study setting)
- **Open-source implementation:** none
- **Paper:** https://arxiv.org/abs/2607.01418
- **Code:** none
- **Relationship to existing course material:** lesson 13.2 (`lessons/module-13/lesson-02.md` line 63 evidence ladder, line 76 Cui et al. row, line 190 "few published studies cover agentic tools…", references lines 201–214); 13.4 threats to validity; 19.1/19.2 social influence and champion networks. Contrast: He et al. 2511.04427 (persistent quality cost), which this study does not measure.
- **Potential course lesson:** If the weekly review agrees: one evidence-table row and reference in 13.2, labelled observational with self-selection and no quality outcome, and a softened line 190 ("one large observational study at Microsoft…"). It could also serve as an optional 13.4 critique exercise. Keep paths, ids and quiz ids unchanged.
- **Confidence:** medium (that the paper says this); low–medium (on causal size: observational, self-selected, vendor-affiliated, unreviewed)
- **Recommendation:** monitor; consider a labelled row in 13.2 at the next module-13 touch, ideally after peer review or a quality-outcome follow-up.

### C-20261129-01 · AutoRefine: calibrating a code-diff LLM judge from free workflow outcomes (merge/abandon, tests); recalibrated judge beats the old one only on the current agent's diffs

- **Class:** B
- **Kind:** new-topic
- **Date discovered:** 2026-11-29
- **Date published:** 2026-11-06
- **Source:** https://arxiv.org/abs/2611.09291 (primary, abstract page fetched this session)
- **Organization/researchers:** Shervin Shahidi, James Poon, Hang Xie, Kenneth O. Xu, Robin Håkanson, Vikram Nair, Jens Pillgram-Larsen, Nachiappan Nagappan (affiliations not shown on the abstract page)
- **Category:** evaluation
- **What changed:** Preprint "AutoRefine: Auto-Calibrating Code Judges from Workflow Outcomes" (v1 6 Nov 2026, only version; 5 pages; prepared for the CAIN 2027 industrial track, not yet reviewed). Outside the 48 h window; found today by search. Not in the registry or course (`lookup "2611.09291"`, `lookup "AutoRefine"`: no matches).
- **Technical summary:** Per the abstract, a loop rewrites a deployable judge's prompt so its verdicts match noisy outcome labels that development workflows produce for free (tests pass/fail, diffs merged/abandoned). A "teacher" model sees the judge's input and the outcome, explains each label it keeps, and abstains when the outcome cannot be explained from what the judge sees. Reported results: Scott's π against an execution oracle rose from 0.36 to 0.60 on a held-out set. With 25% of a deployed agent's labels flipped on purpose, the teacher dropped flipped "fail" labels at more than twice the rate of genuine ones (noise 25% to 20%). Recalibrating that agent's judge raised π against merge/abandon outcomes from 0.16 to 0.51 on 17 held-out diffs from the current workflow. On 16 diffs from older workflows the previous judge still did better, which the authors read as evidence that a judge must be recalibrated as the agent evolves. The held-out sets are very small.
- **Why it might matter:** Lesson 07.3 calibrates a judge on 20–50 human labels and says to "recalibrate when the judge model, prompt or task changes" (line 111; also line 102). This paper adds two things: (1) workflow outcomes as a cheap, noisy alternative or supplement to human calibration labels, and (2) a second, independent signal (different authors, deployed setting) that judge calibration goes stale when the agent under evaluation changes. That second point is what the deferred topic `llm-judge-error-shifts-with-agent-version` named as the evidence that would change its WAIT decision ("an independent replication (another group, other judges or tasks)"). This is supporting evidence, not a replication: 17 vs 16 diffs, unreviewed.
- **Evidence of adoption:** the authors report running it on a deployed agent's workflow (paper's own claim; organization not named on the abstract page)
- **Major organizations using it:** not stated on the abstract page
- **Open-source implementation:** none
- **Paper:** https://arxiv.org/abs/2611.09291
- **Code:** none
- **Relationship to existing course material:** lesson 07.3 (`lessons/module-07/lesson-03.md` lines 102 and 111, calibration and recalibration rule); `research/deferred/llm-judge-error-shifts-with-agent-version.md` (Li 2609.34198, next review 2027-01-17); staged `C-20261123-01` (judge context bias) is a separate judge-robustness topic.
- **Potential course lesson:** If the weekly review agrees: no new lesson. Add this as evidence to the deferred topic file. If that topic is later accepted, the one sentence in 07.3 could read "recalibrate when the judge model, prompt, task or the agent version you grade changes", with an optional note that merge/abandon and test outcomes can serve as cheap, noisy extra labels. Keep paths, ids and quiz ids unchanged.
- **Confidence:** medium (that the paper reports this); low (on generality: tiny held-out sets, single setting, unreviewed)
- **Recommendation:** monitor; attach to `deferred/llm-judge-error-shifts-with-agent-version.md` as new supporting evidence at the next weekly review; do not change 07.3 yet.
