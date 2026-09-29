# Crucible — Extended Reference

Load this when you need methodology depth beyond what SKILL.md provides.

## Table of Contents

1. [Epistemic Tag Taxonomy](#1-epistemic-tag-taxonomy)
2. [The Four Passes — Detailed](#2-the-four-passes--detailed)
3. [Completion Conditions — Detailed](#3-completion-conditions--detailed)
4. [Citation Conventions](#4-citation-conventions)
5. [Source-Diversity Heuristics](#5-source-diversity-heuristics)
6. [Research-Depth Tiering by Document Type](#6-research-depth-tiering-by-document-type)
7. [Handling Hard-to-Research Topics](#7-handling-hard-to-research-topics)
8. [When to Hand Off to a Different Skill](#8-when-to-hand-off-to-a-different-skill)
9. [Cost / Budget Guidance](#9-cost--budget-guidance)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. Epistemic Tag Taxonomy

Every substantive claim in a Crucible-produced document carries exactly one tag.

### `[CONFIRMED]`
Backed by an external source (citation required) OR an `[internal]` reasoning tag explaining why it's known from context (e.g., "[internal] — stated explicitly in the input transcript at line 42").

**Example:** "Claude Code's Stop hook intercepts agent exit attempts and re-feeds the same prompt back. `[CONFIRMED]` [ralph-wiggum/README.md]"

### `[HYPOTHESIS]`
A best-guess claim made by the author. Hedged language. Must be flipped to `[CONFIRMED]` (with citation) or `[REFUTED]` (and removed/inverted) before completion-promise can fire — OR explicitly preserved as a remaining open hypothesis with documented rationale.

**Example:** "Opus is the right subagent model for v0. `[HYPOTHESIS]` — based on the expectation that deeper iteration benefits from larger model context, but unconfirmed for this specific workload."

### `[UNKNOWN]`
An explicit gap. Phrased as a question. Must be resolved (researched, tagged differently, or escalated to Open Questions) before completion-promise fires.

**Example:** "Does Crucible's mission brief survive across ralph-wiggum iterations, or is each iteration a fresh context? `[UNKNOWN]`"

### `[CONCERN]`
A risk or failure mode that the author has surfaced. Doesn't need to be eliminated but must be either mitigated (with explanation) or accepted explicitly.

**Example:** "Token cost on 10-iteration deep-doc loops is non-trivial. `[CONCERN]` — mitigated by recommending sonnet for cost-sensitive runs and small-input dogfooding first."

### Special inline tags
- `[internal]` — used inside `[CONFIRMED]` claims to indicate the source is internal context (the input itself, prior conversation, project knowledge), not an external citation.
- `[deferred]` — marks a claim as intentionally out of scope for this document, with pointer to where it should live.
- `[refuted]` — used during iteration when research disproves a prior `[CONFIRMED]` or `[HYPOTHESIS]` claim. Refuted claims are removed or inverted before next pass.
- `[CONFIRMED-VIA-RECON]` (added v0.4.0) — a claim grounded in research done by a **separate recon/subagent earlier in the same session**, not by a direct tool call the Crucible-Author made in-loop. Legitimate provenance, but weaker than a direct read. **Rule:** a `[CONFIRMED-VIA-RECON]` claim must be **re-verified by the author's own direct read/grep before the completion promise can fire** (or downgraded to `[HYPOTHESIS]` if it can't be). Use it honestly when iteration 1 leans on prior-session recon; close it out in a later Research Pass. (Learned 2026-05-31 on a large spec run: iteration 1's citations came from sibling recon agents; iterations 2-4 re-verified each by direct read.)

### Tag density at scale (added v0.3.2, learned from real high-stakes runs)

Tagging every substantive claim works cleanly on documents under ~2,000 words. At larger scale (>3,000 words, especially vision/strategy/north-star docs), per-claim inline tags create visual noise that degrades readability — the same `[CONFIRMED] [internal — v0.1]` pattern repeats dozens of times.

Two patterns to manage this at scale:

**Pattern A — Section defaults.** At the top of a section, declare the default tag for the section:
```markdown
## 3. Architecture
*Default tag for this section: `[CONFIRMED] [internal — derived from the architecture synthesis notes, 2026-05-18]` unless otherwise marked.*

The 4-layer model separates inbound transport (L1), in-process delegation (L2), cross-runtime delegation (L3), and durable async (L4).

Each layer maps to actual scaling axes, not arbitrary categories. *[Override: this specific claim is `[HYPOTHESIS]` — derived from architectural reflection but not validated against production multi-agent systems.]*
```

Only claims that DEVIATE from the section default get inline tags. The default tag itself is the floor; deviations are the signal.

**Pattern B — Claim-class defaults.** For documents where many claims share an epistemic basis (e.g., "everything in the input transcript is `[CONFIRMED] [internal]` because it's quoting the user verbatim"):
```markdown
*All quoted statements from the user's 2026-05-18 transcript are `[CONFIRMED] [internal — verbatim]` unless explicitly hedged.*
```

**When to use which:**
- Section defaults work best for technical documents (architecture, specs) where claims within a section share a research basis.
- Claim-class defaults work best for narrative documents (vision, strategy, briefs) where claims share an authority basis.
- Stick with per-claim inline tags for documents under ~2,000 words OR when claims genuinely have wildly different bases.

**Section-default + new-citation interaction (added v0.3.5, learned from autonomy-doc iter 2 on 2026-05-19):**

When a section declares a default tag (Pattern A) and a claim within that section carries a NEW external citation, **the claim retains an inline tag for traceability** — even though its epistemic status matches the section default.

Rationale: citations should be greppable. A reader scanning for "what's the source for claim X" needs to find a citation marker adjacent to the claim, not inferred from the section header three pages up. Section defaults declutter prose; they don't suppress citation visibility.

Example:
```markdown
*Default tag for this section: `[CONFIRMED] [internal — derived from v0.1 draft]`.*

The system operates at machine speed when the work is machine-paced. This is the cluster claim.

Garikaparthi 2026 measured pre-task ETA overshoot at 4-7x across 68 tasks. `[CONFIRMED]` `[arxiv 2604.00010]`
```

Both claims are `[CONFIRMED]`; the second carries its inline tag because the citation is new and external. The first inherits the section default silently.

**Pattern C — Claim-cluster granularity (added v0.3.3, learned from vision doc iter 2 on 2026-05-19).**

The right level of tagging is **claim-clusters, not sentences.** A claim-cluster is a load-bearing assertion at a section-lead, phase-question, or completion-criterion. The supporting sentences within the cluster (table rows that are consequences, narrative beats that elaborate, examples that illustrate) inherit the cluster's tag implicitly and don't need their own.

Concrete distinction:
- **Sentence-level tagging (visual-noise failure mode):** Every line in a Phase walkthrough carries `[CONFIRMED] [internal — v0.1]`. Reader's eye starts skipping. Tagging becomes decorative.
- **Claim-cluster tagging (signal-preserving):** The phase's load-bearing claim ("the orchestrator cycles its internal phases; the operator authorizes each transition via `advance_phase`") carries one `[CONFIRMED]` tag. The downstream table of tools, notification names, and resources is treated as a consequence of that claim and doesn't re-tag.

Heuristic for spotting a claim-cluster:
- Section leads (the first 1-2 sentences declaring what the section asserts)
- Phase questions and completion criteria
- Single-sentence framing statements that, if removed, leave the section meaningless
- "Load-bearing" sentences — if this sentence were wrong, multiple downstream sentences become wrong

NOT claim-clusters:
- Table cells that enumerate consequences of a higher claim
- Worked-example narrative beats
- Citation-list entries
- Iteration Log entries
- Section transitions

**Empirical observation that justifies this pattern:** the same content tagged at sentence-level (a ~5,500-word north-star doc, v0.2) produced visual-noise failure; tagged at claim-cluster level (a ~7,500-word vision doc, v0.2) preserved signal. Length isn't the variable. Granularity is.

**Stop Check compatibility:** The Stop Check must scan for section defaults AND inline overrides AND `[DEFERRED → Open Q #N]` retags. Pre-scan the document for section-default declarations; treat every claim in that section as carrying the default unless explicitly overridden. Otherwise the literal scan would report "no inline `[CONFIRMED]` on this claim" and fail incorrectly.

**Migration:** Documents tagged inline at v0.1 can be refactored to section-defaults during a Refine Pass without changing the document's epistemic content — just the presentation. Document this in the Iteration Log.

---

## 2. The Four Passes — Detailed

### Hypothesis Pass (iteration 1 only)

Goal: Get a complete draft of the document on paper with every claim epistemically honest.

Steps:
1. Read the raw input in full. Take notes if useful.
2. Determine the target document's structure based on type:
   - `plan` → Goal, Approach, Phases, Risks, Success Criteria
   - `spec` → Overview, Architecture, Components, Interfaces, Acceptance Criteria
   - `report` → Executive Summary, Findings, Analysis, Recommendations
   - `vision` → TL;DR, Prime Directive, Bar (criteria), Scope, Open Questions
   - `brief` → Context, Decision, Options, Recommendation, Next Steps
   - `north-star` → Prime Directive, "Done" Criteria, Scope, Roles, Iteration Model
   - `strategy` → Situation, Goals, Options, Choice, Plan, Risks
   - `proposal` → Problem, Solution, Plan, Budget, Asks
   - `manuscript` → Abstract, Sections per target audience
   - `analysis` → Question, Method, Findings, Implications, Limitations
   - `custom` → ask the user for the structure
3. Draft each section. Tag every substantive claim.
4. Append `## Open Questions` listing every `[UNKNOWN]` as a question.
5. Append `## Iteration Log` with iter 1 entry.
6. Save to output path.
7. Exit normally — do NOT emit completion-promise.

### Research Pass

Goal: Close `[UNKNOWN]` tags with evidence.

Steps:
1. Re-read the working document.
2. Collect all `[UNKNOWN]` tags into a working list. Prioritize by:
   - High-stakes claims (load-bearing for the document's thesis)
   - Easy wins (likely to have authoritative sources)
   - Risks (claims that, if wrong, change the document materially)
3. For each `[UNKNOWN]` in priority order:
   - Choose the right tool: WebSearch (broad), WebFetch (specific URL), file reads (codebase / project docs), MCP tools (database, knowledge graph).
   - Capture the source + the answer.
   - Update the tag: `[UNKNOWN]` → `[CONFIRMED] [source]` or `[HYPOTHESIS]` (if evidence is suggestive but not definitive) or escalate to Open Questions if genuinely unanswerable.
4. Re-validate `[CONFIRMED]` claims if any new research contradicts them. Flip to `[HYPOTHESIS]` and re-research, or `[REFUTED]` and remove.
5. Update Iteration Log: "Iter N (Research): closed X, flipped Y, escalated Z to Open Questions."
6. Exit normally.

### Critique Pass

Goal: Find what's wrong with the document by asking naive questions.

Steps:
1. Read the document fresh, as if you've never seen it.
2. For three random major claims (or sections), ask:
   - "Why does this claim need to be here at all? What document fails if I delete it?"
   - "What's the assumption behind this that hasn't been surfaced as `[HYPOTHESIS]` or `[CONCERN]`?"
   - "If this turned out to be wrong, what else in the document breaks?"
3. For each surfaced issue:
   - If it's a new gap → add `[UNKNOWN]` tag.
   - If it's an unstated assumption → tag the parent claim with `[HYPOTHESIS]` if it wasn't already.
   - If it's a dependency on a refutable claim → add a `[CONCERN]` note.
4. Count new issues surfaced. Log: "Iter N (Critique): surfaced K new issues."
5. If K == 0 for this iteration AND K == 0 for the prior iteration → insight-decay confirmed.
6. Exit normally.

### Refine Pass

Goal: Make the document tighter and more coherent than it was when this iteration started — without changing what it claims.

Steps:
1. Read for clarity. Replace wordy prose with crisp prose.
2. Resolve internal contradictions — if two sections say different things, pick one and fix the other.
3. Promote `[HYPOTHESIS]` to `[CONFIRMED]` if new evidence supports it.
4. Remove or invert `[REFUTED]` claims.
5. Ensure structure matches the target document type's expected shape.
6. Update Iteration Log: "Iter N (Refine): K word delta, X contradictions resolved."
7. Run the Stop Check.

**Word-count expectations by iteration:**
- **Iter 2:** Document typically GROWS because Research Pass adds citations, specifics, and converts hypotheses into properly-sourced statements. Net growth of 50-100% is normal. Do not artificially compress to hit a target.
- **Iter 3+:** Document should STABILIZE then COMPRESS as redundancy gets removed and contradictions are resolved. Net change should trend toward zero or slightly negative.
- If iter 3+ keeps growing significantly, that's a signal the document is unbounded — surface as `[CONCERN]` and consider whether scope should be split.

### Stop Check

Goal: Decide whether to emit completion-promise.

Steps:
1. Scan the entire document for tags:
   - Are there any `[UNKNOWN]` tags remaining? → Not done.
   - Does every `[CONFIRMED]` claim have a citation or `[internal]` rationale? → If not, not done.
   - Is every substantive claim tagged? → If not, not done.
2. Check Critique Pass results for this iteration AND prior iteration:
   - Both yielded zero new issues? → Insight decay confirmed.
3. If ALL conditions are met → emit `<promise>PERFECTED</promise>` as the final action of this iteration.
4. If `--max-iterations` cap will be hit on next iteration → emit `<promise>CAPPED</promise>` after writing the `## IMPERFECT — Unmet Conditions` section.
5. Otherwise → exit normally; Ralph will re-feed.

---

## 3. Completion Conditions — Detailed

The five conditions, with edge cases:

### Condition 1 — Every claim has an epistemic tag
- "Claim" = a substantive assertion, recommendation, or factual statement. Not every sentence.
- Headers, transitions, and structural prose don't need tags.
- If unsure whether something is a claim, tag it — false positives are cheap.

### Condition 2 — Every `[CONFIRMED]` has a citation OR `[internal]` rationale
- Citations can be: URL, file path, document name, or `[internal]` with explanation.
- "Per the input transcript" is an `[internal]` rationale and is sufficient — but explain *which part* of the input.

### Condition 3 — No `[UNKNOWN]` tags remain
- A `[UNKNOWN]` can be "resolved" three ways:
  - Researched and converted to `[CONFIRMED]` with citation
  - Converted to `[HYPOTHESIS]` with rationale for why no authoritative answer exists
  - Escalated to `## Open Questions` AND the inline tag rewritten as `[DEFERRED → Open Q #N]` where N is the corresponding Open Questions item number
- **Critical:** when escalating to Open Questions, do NOT leave the inline `[UNKNOWN]` tag in place. Rewrite it to `[DEFERRED → Open Q #N]`. Otherwise the Stop Check will scan the body, find a residual `[UNKNOWN]`, and refuse to emit `<promise>PERFECTED</promise>` even though you've genuinely resolved the gap. (Discovered during v0.2 smoke testing on 2026-05-18.)

### Condition 4 — Most recent Critique Pass yielded zero NET-NEW UNRESOLVED failure modes

- "New failure mode" = new `[UNKNOWN]`, new `[HYPOTHESIS]` tag on a previously-`[CONFIRMED]` claim, or new `[CONCERN]`.
- **CRITICAL (v0.3.4):** A failure mode that is surfaced AND fully mitigated IN THE SAME PASS counts as ZERO net-new failure modes — the document is now stronger, not weaker. Mitigation must be (a) explicitly named, (b) written into the document, and (c) self-evident on read.
- A failure mode that is surfaced and left open (no in-doc mitigation, just escalated to Open Questions without a "here's what we'll do about it" plan) counts as ONE net-new failure mode.
- If Critique Pass yields ONLY confirmations that prior tags were correctly applied → counts as zero net-new failure modes.

**The v0.3.4 fix rationale:** prior versions of this condition counted ANY new `[CONCERN]` as a new failure mode, even when surfaced-and-mitigated in the same pass. This created a perverse incentive on late iterations — surfacing-and-mitigating (good behavior, makes the doc stronger) was mathematically equivalent to surfacing-and-leaving-open (bad behavior, leaves the doc weaker). Discovered during vision-doc iter 3 on 2026-05-19. Fixed by reframing as "net-new UNRESOLVED" rather than "net-new."

### Condition 5 — Prior iteration's Critique Pass also yielded zero net-new UNRESOLVED failure modes
- Why two consecutive: a single clean pass could be a fluke. Two in a row strongly suggests insight decay.
- The first Critique Pass of the run obviously can't satisfy condition 5 — Crucible needs minimum 3 iterations to possibly emit PERFECTED.
- Same v0.3.4 fix applies: prior-iteration Critique that surfaced-and-mitigated in-pass counts as zero for this condition.

---

## 4. Citation Conventions

**Preferred format:** Inline at end of claim, in square brackets.

`Claude's Stop hook intercepts agent exit attempts. [CONFIRMED] [ralph-wiggum/README.md, lines 11-27]`

**Multiple citations on one claim:**
`The Stop hook pattern can save token cost on iterative workloads. [CONFIRMED] [ghuntley.com/ralph/, 2389-research/claude-plugins README]`

**Internal citations:**
`The client prefers email over chat for status updates. [CONFIRMED] [internal — stated in the 2026-05-18 conversation transcript]`

**Citations section at bottom of document:**
At end of document, list all unique citations:
```
## Citations
- ralph-wiggum/README.md — https://github.com/anthropics/claude-code/tree/main/plugins/ralph-wiggum
- <author or site> — <what the source is>
- <repo or document> — <why it was cited>
```

---

## 5. Source-Diversity Heuristics

To mitigate researcher-bias amplification:

- For any claim citing a single source, ask: "Is there a contradictory source I should look for?"
- Prefer 2+ independent sources for high-stakes claims (load-bearing for document thesis).
- When all top search results come from the same author or organization, explicitly note that limitation: `[CONFIRMED] [single-source-only — only X author has written on this]`
- Distrust LLM-generated summaries as primary sources. Prefer primary documentation, code repositories, official announcements.
- Time-sensitive claims should cite dated sources.

---

## 6. Research-Depth Tiering by Document Type

Calibrate effort to the document's stakes.

| Document type | Min iterations | Research depth | When to stop early |
|---------------|----------------|----------------|---------------------|
| `brief` | 3 | Light — surface confirms | If 2 clean Critique Passes by iter 4 |
| `report` | 4 | Medium — verify key claims | If 2 clean Critique Passes by iter 6 |
| `plan` | 4 | Medium-deep — verify approach feasibility | If 2 clean Critique Passes by iter 6 |
| `spec` | 5 | Deep — verify all technical claims | Default cap |
| `vision` | 4 | Medium — verify market/strategic claims | If 2 clean Critique Passes by iter 6 |
| `north-star` | 4 | Medium-deep — verify scope & roles | If 2 clean Critique Passes by iter 6 |
| `strategy` | 5 | Deep — verify situational analysis | Default cap |
| `proposal` | 5 | Deep — verify cost/feasibility/precedent | Default cap |
| `manuscript` | 5+ | Deep — verify all factual claims | Default cap, may extend |
| `analysis` | 5 | Deep — verify method and findings | Default cap |

### Pre-seed research, then loop (added v0.4.0)

When a `spec` / `strategy` / `proposal` depends on **fast-moving external ground truth** (e.g. current protocol/standard/library state), do NOT make the in-loop Research Pass discover it cold. Instead:

1. **Before launching Crucible**, run dedicated research (web/Perplexity/subagents) and write the findings to files (a research folder).
2. **Fold the findings into the input brief** (cite the research files in the brief itself).
3. **Then launch the loop** — iteration 1 is grounded from the start, and the Research Pass refines/verifies rather than discovering, which avoids duplicate research and a weak first draft.

Rationale (learned 2026-05-31 on a large spec run): pre-seeding protocol and standards research before the loop produced a far stronger iteration-1 draft and let the in-loop passes focus on verification + critique. Pair this with `[CONFIRMED-VIA-RECON]` (§1) for honest provenance on the pre-seeded claims.

---

## 7. Handling Hard-to-Research Topics

Some claims simply can't be confirmed via external research. Examples:
- Internal organizational decisions ("the stakeholder wants X")
- Future predictions ("This will be valuable to clients")
- Aesthetic judgments ("This naming feels right")
- Process or methodology questions where no canonical authority exists

For these:
- Tag as `[HYPOTHESIS]` with an `[internal]` rationale.
- If they're load-bearing for the document, escalate to `## Open Questions` for the user to confirm/refute.
- Don't pretend to confirm something you can't actually verify.

---

## 8. When to Hand Off to a Different Skill

- **Need pure naive challenge without research?** → invoke `ralph-product` or `ralph-architecture` directly.
- **Need a decision packet with options?** → use a decision-packet pattern, not Crucible.
- **Need code or implementation?** → use the implementation lane (Claude Code's default behavior).
- **Need a quick lookup or one-shot answer?** → use WebSearch or Read directly.
- **Need ideation without convergence?** → stay in open conversation with the user, not Crucible (Crucible converges; ideation diverges).

---

## 9. Cost / Budget Guidance

Rough cost model (orders of magnitude only):

| Doc size | Iterations | Model | Est. tokens |
|----------|------------|-------|-------------|
| 1,000 words | 5 | opus | 50k–100k |
| 5,000 words | 10 | opus | 200k–500k |
| 10,000 words | 10 | opus | 400k–1M |
| 5,000 words | 10 | sonnet | 100k–250k |

Recommendations:
- First Crucible run on a new topic → use sonnet, cap at 5 iterations, evaluate output, then decide whether to re-run with opus.
- High-stakes finals → opus, default cap.
- Cost-sensitive iteration → sonnet, default cap.

---

## 10. Troubleshooting

**Subagent emits PERFECTED but doc still has `[UNKNOWN]` tags.**
→ Subagent faked the promise. Re-invoke with explicit reminder of completion conditions. Consider opening an issue against the subagent definition.

**Subagent hits cap with many `[UNKNOWN]` remaining.**
→ Topic is genuinely hard to research, OR mission brief was too broad, OR max-iterations too low. Read `## IMPERFECT — Unmet Conditions`. Decide: re-run with higher cap? Narrow the target? Convert unresolvable `[UNKNOWN]`s to documented Open Questions for the user?

**Subagent loops without convergence (Critique Pass keeps surfacing new issues).**
→ Document may be genuinely too broad. Consider splitting into multiple Crucible runs. OR the Critique Pass is being too aggressive — review the questions being asked.

**Document quality is worse than first draft.**
→ Researcher-bias amplification likely. Source diversity may be too narrow. Re-run with explicit instruction to diversify sources. OR the subagent's persona is over-tuning toward formality at the expense of clarity.

**Citations don't resolve.**
→ Tool calls failed silently, or the subagent hallucinated. Re-run with explicit "verify each citation by re-fetching" instruction in mission brief.

---

End of REFERENCE.md. Return to SKILL.md if you need entry-point guidance.
