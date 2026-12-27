# Cross-skill composition risk (individually clean skills, unsafe combinations)

- **Topic ID:** cross-skill-composition-risk
- **Status:** ADD
- **Next review:** n/a
- **Course change:** lessons/module-09/lesson-03.md (new subsection "Clean skills, unsafe set", one checklist line, two sources; instructor note; no new lesson, quiz unchanged). Lab pending: connect a read-only notes server and a write-capable tickets server separately, then together, and compare `CanaryCheck trifecta`.
- **Candidates:** C-20261026-01

## Summary

KnotScryer (arXiv preprint) builds a capability-flow graph across agent skills and finds chains where one benign skill's output feeds another into an insecure sink; per-skill scanners miss these. Authors report 612 insecure compositions among 13,598 marketplace skills that individually passed scanning (vendor-independent but self-reported).

## Evidence

- https://arxiv.org/abs/2610.32155 — single non-peer-reviewed preprint, fetched by the daily run 2026-10-26 and 2026-10-31; numbers from the authors' own pipeline; code not confirmed.
- 2026-12-27 (weekly review): https://arxiv.org/html/2610.32155 read in full text — 612 chains executed on three frameworks and three LLMs; 84 (13.7%) made only of skills Cisco's single-skill scanner rated safe; email-read + email-send case fails when the sending skill is removed (Tsinghua, NTU, Zhongguancun Lab).
- https://arxiv.org/abs/2606.00448 (Wang et al., CMU/Georgia Tech/Glasgow and others, 2026-05-30, preprint) — independent method on the same registry: 211,575 individually safe pairs, 22.25% flagged, 18.2% of flagged hits valid under human audit; realization depends on the host model.
- https://arxiv.org/abs/2606.15242 (Xie et al., ECNU/A*STAR, 2026-06-13, preprint) — SCR-Bench: near-zero attack success for isolated skills, 33.6% average when composed (sandboxed mocks).
- https://arxiv.org/abs/2608.16246 (CompoSkill) and https://arxiv.org/abs/2610.05943 (Runaway Reaction) — two more preprints on the same risk; abstracts only.

## What would change the decision

n/a (accepted). Peer-reviewed measurements, or a vendor marketplace that checks the installed set, would justify updating the figures and naming a tool.

## History

- 2026-11-01 — WAIT — single unreplicated preprint; the idea is plausible and not taught, but needs independent evidence — weekly/2026-W44.md — candidates C-20261026-01
- 2026-12-27 — ADD — the asked-for independent evidence exists (three groups with different methods); taught as a short subsection in 09.3 on reviewing the installed set, tied to the lethal trifecta — weekly/2026-W52.md — candidates C-20261026-01
