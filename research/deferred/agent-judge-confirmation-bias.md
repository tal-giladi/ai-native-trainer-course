# Agent-as-a-judge confirmation bias from a false upstream verdict in the judge's context

- **Topic ID:** agent-judge-confirmation-bias
- **Status:** WAIT
- **Next review:** 2027-01-17
- **Course change:** none
- **Candidates:** C-20261123-01

## Summary

A November 2026 preprint reports that a tool-using judge that gathers its own evidence can still be flipped by one false, authority-attributed "pre-screening note" placed in its context: up to 40% of correct verdicts overturned across four judges and five datasets, through over-trust, hallucinated support and stopping at the first corroborating signal. If it holds, anything upstream that states a verdict (a PR description, a bot's "tests pass" comment, another agent's summary) is a bias source to strip from a judge's input, and calibration without such notes overstates production accuracy.

## Evidence

- https://arxiv.org/abs/2611.05662 — Brown et al. (2026), "Grounded but Not Immune: Confirmation Bias in Agent-as-a-judge", v1 2026-11-03, not peer reviewed; abstract read by the daily run (2026-11-23). Authors frame the cue as a diagnostic, not an attack; lightweight mitigations reduced but did not remove the effect.
- Related context (not replication): https://arxiv.org/abs/2611.14581 (single author, tau2-bench: an LLM judge passed 10–11 of 11 forbidden DB writes that a rule-based check caught; daily/2026-11-26.md C-line). Consistent with known anchoring/sycophancy findings.

## What would change the decision

Peer review or an independent replication on coding-agent judges (CI reviewer, patch grader). Then one "Don't" line in 07.3 ("don't show the judge anyone else's verdict") plus calibrating with the same context the judge sees in production; possibly a sentence in 11.2. Not a new lesson. Consider together with `llm-judge-error-shifts-with-agent-version` (same review date).

## History

- 2026-11-29 — WAIT — single unreviewed preprint; mechanism plausible and the fix is cheap, but not yet replicated — weekly/2026-W48.md — candidates C-20261123-01
