# Delegated tasks as the injection risk factor in coding agents

- **Topic ID:** delegated-task-injection-risk
- **Status:** WAIT
- **Next review:** 2027-02-14
- **Course change:** none
- **Candidates:** C-20261227-01

## Summary

A December 2026 preprint keeps the injected text fixed and changes only how the user phrases the task. When the user names the change ("scoped"), the planted request is rarely carried out; when the user hands over an artifact such as failing tests or an issue ("delegated"), it usually is. The authors argue for confirming sensitive changes through a channel the attacker cannot write to.

## Evidence

- https://arxiv.org/abs/2612.26127 — Gao and Li, 2026-12-16, cs.CR, not peer reviewed: attacker's change in 171/286 delegated vs 9/285 scoped runs over 36 repositories; a pre-write check stopped all attacks on two models until an adaptive attacker could read it (abstract only; authors' own numbers).
- 2026-12-27: a search found no replication.

## What would change the decision

An independent replication, peer review, or a vendor document that names task delegation as a risk factor. Then a short paragraph in 09.2 or 11.1 ("scope the task, not only the tools"), not a lesson.

## History

- 2026-12-27 — WAIT — a useful variable the course does not name, but one unreplicated preprint eleven days old — weekly/2026-W52.md — candidates C-20261227-01
