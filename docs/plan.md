# subtext — plan of work

A Claude Code plugin that reviews a piece of text phrase by phrase for connotations, double meanings, ambiguity, and unintended implicature — so that what the text *says* is exactly what the author *means*, for the audience it's aimed at.

## The problem

Text fails silently. A sentence can be grammatically clean, factually correct, and still land wrong: a word with a loaded connotation ("cheap" vs "affordable"), a syntactic ambiguity ("I saw the manager with the report"), an idiom that reads differently in another culture, an implicature the author never intended ("as I already explained" implies impatience). Authors can't see these because they read their own text with their own intent attached. The fix is a second reader with no attachment to the draft — one that reads every phrase asking "how else could this be taken?"

That second reader is what this plugin is.

## What it checks (the analysis dimensions)

Each phrase in the text is examined through these lenses:

1. **Connotation** — loaded, euphemistic, or register-mismatched word choices; emotional valence that fights the goal.
2. **Lexical ambiguity** — words with multiple senses where context doesn't force the intended one.
3. **Syntactic ambiguity** — attachment and scope ambiguities that permit a second parse.
4. **Double meanings** — idioms, innuendo, unintended puns, homophones (matters for text read aloud), acronym collisions.
5. **Implicature** — what the phrase implies beyond its literal content (hedges that read as doubt, passives that read as blame-dodging, "still" / "already" / "even" presuppositions).
6. **Audience-shifted readings** — how the phrase lands for a non-native speaker, a different culture, a hostile reader, or a skimmer.
7. **Goal alignment** — whole-text pass: does the cumulative tone and emphasis serve the stated purpose?

Every finding must name a **concrete misreading scenario** — "a reader could take this as X" — not a vague "this could be clearer." Findings without a nameable misreading get dropped. This is the core noise-control rule.

## Why analysis needs a stated goal

"Is this phrase okay?" is unanswerable without knowing what the text is for and who reads it. The skill therefore requires (or elicits, then confirms) three inputs before analyzing:

- **Goal** — what the text should accomplish (persuade, inform, apologize, decline politely, …).
- **Audience** — who reads it and in what mood (customer, hiring manager, public internet, teammate).
- **Stakes** — how costly a misreading is (a tweet vs. a legal notice), which sets the severity threshold.

If the user invokes the skill on a draft without these, the skill infers them from context, states its inference in one line, and proceeds — asking only when the inference is genuinely ambiguous.

## Architecture

Two-stage pipeline, mirroring the finder → verifier pattern we use for code review and red-teaming:

```
input (text + goal/audience/stakes)
   │
   ├─ 1. FIND (coverage-first)
   │     Phrase-level sweep across all 7 lenses.
   │     Instructed to report EVERYTHING, uncertain findings included,
   │     each with: quoted phrase, lens, misreading scenario, severity guess.
   │
   ├─ 2. VERIFY (adversarial, fresh context)
   │     Sub-agent that has NOT seen the finder's reasoning tries to
   │     REFUTE each finding: "would a reasonable member of this
   │     audience actually read it that way?" Kills findings that
   │     survive only as theoretical pedantry.
   │
   └─ 3. REPORT (and optionally FIX)
         Surviving findings ranked by severity, each with 1-2 suggested
         rewrites. --fix mode applies rewrites, then runs a
         meaning-preservation check: the rewrite must remove the
         misreading WITHOUT changing the denotation or flattening voice.
```

The split matters for the same reason it does in code review: a single-pass model both finds and filters, and models filter too aggressively when asked to be precise, or flood when asked for coverage. Separating the jobs lets the finder maximize recall and the verifier maximize precision.

**Fresh context is load-bearing.** The verify stage runs as a sub-agent precisely so it doesn't inherit the finder's (or the drafting conversation's) framing. A model that just wrote a sentence will defend it; a model that just flagged a phrase will defend the flag.

## Plugin anatomy

Standard Claude Code plugin layout (this repo *is* the plugin):

```
subtext/
├── .claude-plugin/
│   └── plugin.json          # name: subtext, version, description
├── skills/
│   ├── review/
│   │   └── SKILL.md         # /subtext:review — the main entry point
│   └── fix/
│       └── SKILL.md         # /subtext:fix — review + apply rewrites (thin wrapper, Phase 3)
├── agents/
│   └── misread-verifier.md  # fresh-context adversarial verifier sub-agent
├── docs/
│   ├── plan.md              # this file
│   └── contracts/           # frozen per-phase contracts as phases complete
├── tests/
│   └── corpus/              # fixture texts (see Testing)
├── AGENTS.md                # repo working instructions (principles-only, house style)
└── CLAUDE.md                # thin @AGENTS.md stub
```

Notes on the layout, verified against current plugin docs:

- The manifest lives at `.claude-plugin/plugin.json` and is the **only** thing in that directory; `skills/`, `agents/`, `hooks/` sit at plugin root.
- Shipped skills go in the plugin's `skills/` dir and surface namespaced as `/subtext:review`. This is the product surface — distinct from our usual `.agents/skills` convention, which is for *working* skills inside a project. If we later want repo-development skills (self-improve, red-team), they go under `.agents/skills` with the usual `.claude/skills` symlink, separate from the shipped `skills/`.
- The verifier is a plugin agent (`agents/misread-verifier.md`) with frontmatter `tools: [Read]` (read-only — it judges, it doesn't edit) so the finder can fan verification out via the Agent tool.
- **No hooks in v1.** Deliberate, and consistent with how we build elsewhere: hooks are an automation layer we add only after the manual skill proves its signal-to-noise. See Phase 4 for the earned-automation criteria.

### Interaction model (what the docs allow)

Confirmed constraint: **no hook can rewrite Claude's outgoing response text before the user sees it.** There is no interception layer. The available patterns are:

- **Explicit invocation** — `/subtext:review <file|pasted text>`. This is v1.
- **Model auto-invocation** — the skill's `description` frontmatter front-loads trigger phrases ("check this email", "how will this read", "review the tone/wording") so Claude reaches for it unprompted when the task fits.
- **Hook-driven review (later, opt-in)** — a `PostToolUse` hook on `Write|Edit` matching configured draft paths can inject findings back into the turn via `additionalContext`, prompting Claude to revise; a `Stop` hook can inspect `last_assistant_message` and block with a revision reason. Both are review-and-revise loops through the model, not text substitution — and both burn tokens on every write, which is why they wait until Phase 4.

## The skill contract (`/subtext:review`)

Input: a file path, a quoted passage, or "the draft above" (the skill locates the most recent draft in conversation). Optional inline goal/audience ("for a skeptical customer, goal is to retain them").

Output, in order:

1. **One-line framing echo** — the goal/audience/stakes it analyzed against (so a wrong inference is immediately visible and correctable).
2. **Findings**, severity-ranked. Each: the quoted phrase (with location), the lens, the misreading scenario in one sentence, and a suggested rewrite. Hard cap on low-severity findings (configurable, default ~5) — a wall of nitpicks is how review tools get ignored.
3. **Whole-text verdict** — 2-3 sentences on cumulative tone and goal fit.
4. Clean bill of health is a valid output and is stated plainly. The skill must not manufacture findings to look useful — the fixture corpus (below) includes clean texts specifically to test this.

## Testing

The corpus is the heart of quality control, built before the pipeline is tuned (Phase 1):

- `tests/corpus/planted/` — texts with **known, documented traps**: each file paired with a `*.expected.md` listing the planted issues (connotation traps, garden-path sentences, idioms that invert across cultures, hostile-reader bait). Sources: classic ambiguity examples, real-world PR-disaster phrasings, our own past drafts.
- `tests/corpus/clean/` — texts a competent editor would pass unchanged. Any finding here above low severity is a false positive.
- Metrics per run: **catch rate** on planted traps, **false-positive count** on clean texts. Both tracked across prompt revisions — a prompt change that raises catch rate by flooding clean texts with findings is a regression.
- Red-team pass at each checkout gate per house convention.

## Plan of work

Each phase freezes its output as the next phase's input and ends at a checkout gate (corpus metrics + red-team review).

### Phase 0 — scaffold
`git init`; plugin manifest; `AGENTS.md` (house skeleton, principles-only) + `CLAUDE.md` stub; empty skill/agent stubs that load without error under `claude --plugin-dir .`; seed corpus with ~10 planted + ~5 clean texts.
**Gate:** plugin loads, `/subtext:review` appears namespaced, corpus expected-files reviewed by hand.

### Phase 1 — MVP single-pass skill
`skills/review/SKILL.md` implementing goal-elicitation + the 7-lens sweep + the report format, single pass (no verifier yet). Run against the corpus; record baseline catch rate and false-positive count.
**Gate:** ≥70% catch on planted traps; report format stable; findings all carry a named misreading scenario.

### Phase 2 — verifier stage
Add `agents/misread-verifier.md`; finder hands each finding to the verifier (fan-out for speed); only survivors reported. Tune the refutation prompt against the corpus — the target is cutting clean-text false positives sharply while giving back little catch rate.
**Gate:** false positives on clean corpus near zero at default stakes; catch rate within a few points of Phase 1 baseline.

### Phase 3 — fix mode
`/subtext:fix` applies suggested rewrites, then runs the meaning-preservation check per rewrite (denotation unchanged, misreading gone, voice intact — verified by the same verifier agent with a different rubric). Never rewrites beyond the flagged phrases.
**Gate:** on the planted corpus, fixes remove the trap without altering the `*.expected.md`-documented intended meaning; diff shown to user before write.

### Phase 4 — earned automation (optional, opt-in)
Only if Phases 1-3 prove low-noise in real use: `hooks/hooks.json` with an opt-in `PostToolUse` matcher on user-configured draft globs, running a cheap screen (finder at low effort, high severity threshold) and injecting `additionalContext` only on high-severity hits. Config file for audience profiles, domain lexicons, ignore lists.
**Criteria to build at all:** in ≥2 weeks of manual use, the skill's high-severity findings were acted on more often than dismissed.

### Phase 5 — packaging
README with install instructions (`/plugin install`), versioning, marketplace submission if it earns it. Freeze v1 contract in `docs/contracts/`.

## Risks and open questions

- **Noise is the existential risk.** A connotation reviewer that cries wolf gets uninstalled in a day. Hence: named-misreading requirement, verifier stage, severity caps, stakes-scaled thresholds, and clean-text corpus as a first-class metric.
- **Cost/latency.** Full two-stage review of a long document is many model calls. Mitigations: verifier fan-out in parallel; low-effort finder for the hook path; per-invocation scope (review the diff/new paragraphs, not the whole doc, on repeat runs).
- **Goal inference in hook mode.** A hook fires with no stated goal. Phase 4 likely requires a per-project config declaring default audience/goal per path glob — if that feels too heavy in practice, hook mode dies and explicit invocation remains the product.
- **Multilingual / dialect coverage.** English-first; the audience-shift lens covers "non-native reader of English." Analyzing non-English source text is out of scope for v1.
- **Self-review blind spot.** When Claude drafted the text in the same session, the finder shares context with the author. If corpus testing shows degraded catch rate on same-session drafts, the finder itself moves into a fresh-context sub-agent (the verifier already is one).
