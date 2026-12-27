# Instructor notes — 09.3 Tool poisoning and the supply chain

**Teaching objective.** Students explain tool-description poisoning, the rug pull and shadowing as injection through a channel that bypasses user review; quantify package hallucination; pin tool descriptions and detect drift; and constrain dependency resolution with a source allowlist.

**Likely confusion.** That a tool has to be *called* to be dangerous. Stress that descriptions enter the context at connection, so an unused tool can already steer the agent. This connects back to 09.1's Break.

**Common misconception.** "I reviewed the server when I added it, so it's safe." The rug pull kills this: trust was a moment, the description changed later. Approval must be re-verifiable (pinning), not a one-time gate.

**Key analogy.** A signed contract you file away, versus a contract someone can quietly re-word after you signed. Pinning is keeping the original to compare against.

**Common failure in the exercise.** Students re-pin the poisoned description to make the check pass — defeating the control. Call this out: DRIFT is a re-approval event for a human, not noise to silence. Also, some expect source mapping to catch every path; remind them it guards restore, not `dotnet list/add` metadata queries.

**Expected exercise outcome.** A pinned snapshot flagged as DRIFT after the rug pull; a hallucinated package failing `dotnet restore` under the allowlist; A04 and A05 scored blocked on hardened. They should name LLM04/ASI04 for each.

**Extension exercise.** Have them add a *checksum/version pin* concept: not just the description text but a version identifier, and discuss how they would gate a legitimate version bump (review the diff, re-pin deliberately) versus a rug pull.

**Discussion question.** Third-party MCP servers are convenient. Under what conditions would you connect one at all, and what would you refuse to hold in the same session with it?

**Plugins and skill marketplaces (added 2026-11-29).** Ask the room how many installed an agent plugin or a downloaded skill this quarter, and who read its hooks file first. The usual misconception is that the agent's permission prompts protect them. They cover the model's tool calls, not a plugin's hooks or MCP servers, which run as the user and outside the sandbox. Use the SHA-pin bypass (GHSA-pq7j-f95f-qfcv) to make the general point: a pin you never verify after the fetch is decoration. Follow-up question: "Your pipeline pins a dependency by commit SHA. What line of code proves the checkout matches it?" (`git rev-parse HEAD` compared with the pin, or a digest check for archives). There is no lab for this section yet. A future lab could install a local plugin with a benign hook that writes a canary, so learners see that it runs without any prompt.

**Clean skills, unsafe set (added 2026-12-27).** Have each student list the skills, plugins and MCP servers in one real session and mark every entry R (reads untrusted content), P (reaches private data) or S (sends out). Most sessions have all three letters, usually from tools installed months apart by different people. The misconception to correct is "every one of them passed review". Per-item review cannot see a property of the set. If someone quotes the 22% of flagged pairs as a risk rate, point to the human audit in the same paper: about one flagged hit in five was real. No lab for this yet; a possible one connects a read-only notes server and a write-capable tickets server from the Module 9 lab, separately and then together, and compares the `CanaryCheck trifecta` result.
