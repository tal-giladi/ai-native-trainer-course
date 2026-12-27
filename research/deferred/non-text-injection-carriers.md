# Prompt injection through non-text carriers decoded by tools (steganographic images via MCP)

- **Topic ID:** non-text-injection-carriers
- **Status:** WAIT
- **Next review:** 2027-02-14
- **Course change:** none
- **Candidates:** C-20261026-02

## Summary

A preprint shows instructions hidden in images (LSB, DCT, metadata) pass text scanners and surface only after an MCP tool decodes them; keyword/regex filtering let 62.5% of 24 adaptive payloads through, and a proposed decode-time provenance-binding + taint-tracking scheme blocked all 24 (authors' testbed).

## Evidence

- https://arxiv.org/abs/2610.31974 — single preprint (daily run 2026-10-26); small attack set; code link unverified; no production MCP client implements the defense.
- 2026-12-27 (weekly review, search results only): "GhostCommit" (ASSET Research Group, University of Missouri-Kansas City, disclosed 2026-07-11) — proof of concept in which `AGENTS.md` points a coding agent to a PNG whose rendered text tells it to leak `.env`; reported to work on Cursor and Antigravity, with AI reviewers skipping or missing the image. The disclosure (https://asset-group.github.io/disclosures/ghostcommit), Malwarebytes and CSA pages do not resolve from this session, and no vendor statement was found.

## What would change the decision

Reading the GhostCommit disclosure (or a vendor advisory) directly and confirming which agents and versions it affects. Then one or two sentences in 09.2 or 09.5 ("text filters and text-only reviewers do not see instructions rendered in an image"); the course already teaches that no filter is a boundary, so a lesson is unlikely.

## History

- 2026-11-01 — WAIT — single preprint with a small attack set; the general point is mostly covered by 09.2/09.5 — weekly/2026-W44.md — candidates C-20261026-02
- 2026-12-27 — WAIT — a real proof of concept against coding agents surfaced (GhostCommit), which would meet the bar, but its primary disclosure could not be read, so nothing is taught yet — weekly/2026-W52.md — candidates none new
