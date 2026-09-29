# Crucible — Autonomous Document Perfecter

**Crucible turns a pile of raw input — a brain-dump transcript, meeting notes, a messy
first draft — into one canonical document where every claim is tagged with how well it
is actually known and every confirmed claim carries a citation. It does this by looping:
draft, research, attack its own draft, refine, and repeat until the document passes five
explicit completion conditions or hits an iteration cap.**

A Claude Code plugin. Markdown and config only — no scripts, no hooks, no MCP servers.

## Why you might want this

Normal "write me a doc" produces confident prose in which researched facts, plausible
guesses and pure invention are typographically identical. You cannot tell which sentences
to trust, so you have to re-check all of them.

Crucible attacks that specific problem:

- **Every claim is graded.** `[CONFIRMED]` (with a citation), `[HYPOTHESIS]`,
  `[UNKNOWN]`, `[CONCERN]`. Untagged prose is treated as unfinished work.
- **It researches instead of guessing.** Each pass after the first must close an
  `[UNKNOWN]` from a real source or resolve an internal contradiction — iterating on
  wording alone is explicitly called out as theater.
- **It attacks its own draft.** A Critique Pass asks naive, adversarial questions
  ("what breaks if this claim is wrong?") and is only allowed to stop when two
  consecutive passes surface nothing new and unresolved.
- **It leaves an audit trail.** An `## Iteration Log` inside the document records what
  each pass did, so you can see how the thing was built.
- **It tells you when it failed.** If it hits the iteration cap without clearing the bar,
  it writes an `## IMPERFECT — Unmet Conditions` section instead of pretending.

Good fits: specs, strategy docs, plans, proposals, analyses, vision/north-star docs —
anything that has to survive being read by a client, a partner, or your future self.

Bad fits: quick answers, code, brainstorming where you want divergence rather than a
single landed artifact.

## Prerequisite: a Ralph loop plugin

**Crucible does not contain its own loop engine.** It drives iteration with the
`/ralph-loop` command and the Stop hook that ships with Anthropic's Ralph plugin.
Install one of these first — either works, and they provide the same command:

```bash
# Option 1 — the "ralph-wiggum" plugin, from the anthropics/claude-code marketplace
claude plugin marketplace add anthropics/claude-code
claude plugin install ralph-wiggum@claude-code-plugins

# Option 2 — the "ralph-loop" plugin, from the official plugin marketplace
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install ralph-loop@claude-plugins-official
```

Either one gives you `/ralph-loop PROMPT [--max-iterations N] [--completion-promise TEXT]`.
Check it is there:

```bash
claude plugin list
claude plugin marketplace list
```

Without it, the automatic re-feed does not happen. Crucible's methodology still works —
the skill documents a manual-drive fallback where each iteration is run directly — but
you lose the self-continuing loop, which is most of the point.

## Install Crucible

```bash
claude plugin marketplace add Knight-Ventures-Inc/crucible-plugin
claude plugin install crucible@kv-plugins
```

Or from a local clone:

```bash
git clone https://github.com/Knight-Ventures-Inc/crucible-plugin.git
claude plugin marketplace add ./crucible-plugin
claude plugin install crucible@kv-plugins
```

The marketplace is named `kv-plugins` (declared in `.claude-plugin/marketplace.json`),
which is why the install target is `crucible@kv-plugins`.

Verify, and restart Claude Code if the skill does not appear yet — plugin changes are
applied on restart:

```bash
claude plugin list                       # crucible should be listed
claude plugin validate ./crucible-plugin # if you cloned it, checks the manifests
```

## Worked example

You have a 3,000-word transcript of yourself thinking out loud about redesigning an API,
saved at `~/notes/api-redesign-braindump.md`. You want a spec you would be willing to
hand to another engineer.

```
/crucible:perfect spec ~/notes/api-redesign-braindump.md --output ~/docs/api-spec.md --max-iterations 8
```

What happens:

1. **Iteration 1 — Hypothesis Pass.** Crucible reads the whole transcript and drafts a
   full spec (Overview, Architecture, Components, Interfaces, Acceptance Criteria).
   Everything you actually said is tagged `[CONFIRMED] [internal — from the transcript]`.
   Everything it inferred is `[HYPOTHESIS]`. Everything it needs and does not have —
   "which auth scheme does the existing gateway use?" — becomes `[UNKNOWN]` and is
   listed under `## Open Questions`. No completion promise on this pass.

2. **Iterations 2+.** Each pass runs Research (close `[UNKNOWN]`s from real sources,
   record citations) → Critique (three naive attacks on the document) → Refine (tighten,
   resolve contradictions) → Stop Check. The document typically grows 50–100% on
   iteration 2 as citations and specifics land, then stabilizes and compresses.

3. **Termination.** When all five conditions below hold, the subagent emits
   `<promise>PERFECTED</promise>` and the loop stops. If iteration 8 arrives first, it
   writes `## IMPERFECT — Unmet Conditions` and emits `<promise>CAPPED</promise>`.

You end up with `~/docs/api-spec.md` containing the spec, its open questions, a
deduplicated `## Citations` list, and an `## Iteration Log`.

Natural language works too — "perfect this transcript into a spec", "research and refine
this", "make this best-practice" — as does handing over a long messy input and asking for
a structured document.

**Target types:** `plan`, `spec`, `report`, `vision`, `brief`, `north-star`, `strategy`,
`proposal`, `manuscript`, `analysis`, `custom`. Each has its own expected section
structure and recommended research depth — see `skills/perfect/REFERENCE.md` §2 and §6.

## What "perfected" means — the five completion conditions

The subagent may emit `<promise>PERFECTED</promise>` only when **all five** are true:

1. **Every claim carries an epistemic tag.** Headers, transitions and structural prose
   are exempt; substantive assertions are not.
2. **Every `[CONFIRMED]` claim has a citation or an `[internal]` rationale.** A claim
   grounded in research done outside the loop is tagged `[CONFIRMED-VIA-RECON]` and must
   be re-verified by the author's own direct read before it counts — or downgraded to
   `[HYPOTHESIS]`.
3. **No `[UNKNOWN]` tags remain in the body.** An unknown escalated to `## Open Questions`
   must have its inline tag rewritten to `[DEFERRED → Open Q #N]`. A residual `[UNKNOWN]`
   fails this condition even if Open Questions captures it.
4. **The most recent Critique Pass produced zero net-new *unresolved* failure modes.**
   A problem surfaced *and* mitigated in the same pass counts as zero — the document got
   stronger. A problem surfaced and left open counts as one.
5. **The previous iteration's Critique Pass was also clean.** Two consecutive clean
   passes, because one could be a fluke.

Because iteration 1 runs no Critique Pass, condition 5 cannot be satisfied before
iteration 3. Deep types (`spec`, `strategy`, `proposal`, `analysis`, `manuscript`)
realistically need 4–5 iterations minimum.

At scale, tagging is applied to **claim-clusters rather than sentences**, with
section-level or claim-class default tags — past a few thousand words, per-sentence tags
become visual noise and readers start skipping them. `REFERENCE.md` §1 covers this.

## How to check it actually did that — don't take the promise on trust

Crucible stops by emitting `<promise>PERFECTED</promise>`. **That promise is the subagent asserting its
own completion, which is exactly the kind of claim you should not accept unverified.** So here is how to
check each condition yourself, on the output file, without trusting us:

```bash
OUT=./crucible-output/your-doc-2026-01-01.md

# Condition 3 — no [UNKNOWN] left in the BODY. Should print nothing.
# (Escalated unknowns must read [DEFERRED → Open Q #N] instead.)
#
# The trailing sections MUST be excluded, and not as a nicety: the ## Iteration Log is
# *guaranteed* to discuss tags, so a log entry reading "no residual [UNKNOWN] tags" is
# itself a match. Measured on a real run 2026-09-29: a fully compliant document was
# reported FAIL on the strength of its own audit trail. `sed -E` (not BRE) is required —
# BSD/macOS sed does not support `\|` alternation and silently deletes nothing.
sed -E '/^## (Open Questions|Citations|Iteration Log)/,$d' "$OUT" | grep -n '\[UNKNOWN\]'

# Condition 2 — every [CONFIRMED] claim carries a citation or an [internal] rationale.
# Eyeball this list: each line should have a source on it.
grep -n '\[CONFIRMED' "$OUT"

# Condition 1 — substantive claims are tagged. Compare the tag total to the claim count;
# if a whole section has no tags at all, that's the failure this condition exists to catch.
# `grep -o | wc -l` counts MATCHES. Plain `grep -c` counts LINES, and undercounts any line
# carrying two tags (measured: 36 lines vs 42 matches on the same document).
grep -o '\[CONFIRMED\|\[HYPOTHESIS\|\[UNKNOWN\|\[DEFERRED\|\[INFERENCE' "$OUT" | wc -l

# Conditions 4 and 5 — two consecutive clean Critique Passes.
# The audit trail ships INSIDE the document. Read the last two entries yourself.
sed -n '/## Iteration Log/,$p' "$OUT"
```

**What each answer means.** Condition 3 is binary — any hit is a fail. Condition 2 is a list you scan;
a `[CONFIRMED]` with no source beside it is the single most important thing to catch, because a confident
untagged claim is what this whole methodology exists to prevent. Conditions 4 and 5 you judge from the
Iteration Log: the last two passes should each report zero net-new *unresolved* failure modes.

⚠️ **Being straight about the limits.** Condition 1 involves judgement — "is this a substantive claim?"
is not fully mechanical, so the grep gives you a tag *count*, not a verdict. And the Iteration Log is
written by the same subagent that emits the promise, so it is self-reported: it tells you what the author
*says* it did each pass. **The independent checks are conditions 2 and 3 on the finished artifact.** If
you only do one thing, do those two — they are the ones where the document either holds up or doesn't.

## What's in the box

```
.claude-plugin/
  plugin.json          # plugin manifest (name, version, license)
  marketplace.json     # the kv-plugins marketplace entry
agents/
  crucible-author.md   # the worker subagent: persona, methodology, completion conditions
skills/perfect/
  SKILL.md             # entry point: triggers, arguments, execution flow
  REFERENCE.md         # methodology depth: tag taxonomy, the four passes, edge cases
  PROMPT-TEMPLATE.md   # the mission brief assembled per run
```

The skill is `perfect` inside the plugin `crucible`, which is why it is invoked as
`/crucible:perfect`.

## Cost

Iteration is not free. Rough orders of magnitude, not measured guarantees:

| Document size | Iterations | Model  | Estimated tokens |
|---------------|-----------|--------|------------------|
| 1,000 words   | 5         | Opus   | 50k–100k         |
| 5,000 words   | 10        | Opus   | 200k–500k        |
| 5,000 words   | 10        | Sonnet | 100k–250k        |

First run on a new topic: cap at 5 iterations, look at the output, then decide whether a
deeper run is worth it.

## Known limitations

- **It needs a harness that can dispatch a named subagent.** The skill spawns a
  `crucible-author` subagent by name. If your environment cannot resolve a plugin-provided
  agent type, the dispatch fails and nothing iterates. This is a harness assumption, not
  just a plugin dependency — verify the agent is visible to you before a long run.
- **The loop engine is someone else's, and it can stop early without saying so.** If the
  Ralph Stop hook does not arm, iterations do not re-feed automatically. Check for a
  `.claude/ralph-loop.local.md` state file in your working directory; if it is absent,
  drive the iterations manually as documented in `SKILL.md`.

  ⚠️ **There are three states, not two, and the obvious check only sees two.** *Measured
  2026-09-29:* the state file was present and correct 2 s after launch and **gone 72 s
  later, with the run ending after 1 of 3 requested iterations.** The Stop hook took a
  branch for "assistant message contained no text content", deleted the state file and
  exited 0 — so nothing reported a failure and the transcript's closing line still promised
  iteration 2. ⇒ **Presence is not capability. Check whether the file is *still* there
  mid-run, not whether it appeared** — and confirm the iteration count in `## Iteration Log`
  matches what you asked for before you believe a run converged. A single-entry log after a
  3-iteration request means the loop died, not that the document was perfect on pass one.
- **Pass the mission brief as a file, not inline.** The loop's setup script evaluates its
  argument string in a shell, so apostrophes, backticks and parentheses in a long prompt
  break the launch. Crucible writes the assembled mission to `MISSION.md` and hands
  `/ralph-loop` a short, shell-safe pointer instead.
- **The `--model` flag is advisory.** The bundled subagent declares `model: opus` in its
  own frontmatter; requesting `sonnet` takes effect only if you override the agent's model
  for that run.
- **Research quality bounds document quality.** If early research lands on weak sources,
  later passes polish around them. `REFERENCE.md` §5 lists source-diversity heuristics;
  they reduce this, they do not eliminate it.
- **Fast-moving external facts should be pre-seeded.** For specs or strategy work that
  depends on the current state of some standard or library, research it *before* launching
  and fold the findings into the input, rather than making the in-loop Research Pass
  discover it cold.

## Who built this, and why

Crucible is built by **[Knight Ventures](https://knightventures.org)** — a small firm that builds
AI-native products, automation tools, and SaaS businesses, run by Leo Knight.

We build software the way this plugin works. Most AI writing tools optimise for producing something
fast. We kept running into the opposite problem: a draft that *reads* finished is the hardest kind to
check, because fluency is not the same as being right. The documents that actually cost us money were
never the badly-written ones — they were the confident ones with an unverified number in the middle.

So Crucible is built around a bet: **the useful part of a document is the part that can be falsified.**
Every claim carries an epistemic tag saying how well it is grounded. Unknowns stay visible instead of
being smoothed into prose. Research happens before the draft rather than being bolted on to justify it.
And the loop refuses to stop until five explicit conditions are met, so "done" is a checkable state
rather than a feeling.

That is the same standard we hold our own work to, and the reason we're comfortable publishing this
one under MIT — if it's useful to you, take it.

**More about what we build:** [knightventures.org](https://knightventures.org)

## License

MIT — see [LICENSE](LICENSE).
