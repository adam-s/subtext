# AGENTS.md

Canonical instructions for coding agents working on this repo. Agent-specific
entry points (e.g. [CLAUDE.md](CLAUDE.md)) reference this file.

**This file holds generalized principles and policy only — never a specific
fact, path, constant, lens name, or report format.** The concrete things live
where they can be verified and version-controlled: [docs/](docs/), the frozen
contracts under [docs/contracts/](docs/contracts/), the reference material in
[.agents/reference/](.agents/reference/), the shipped skill bodies, and the
fixture corpus under [tests/corpus/](tests/corpus/). If a rule here names a
particular instance, it is in the wrong place — rewrite it as a principle, or
move the fact to the file that owns it. Any example below is one illustration of
many, not a spec.

## What this repo is

This repo **is** a Claude Code plugin. It ships a review skill that reads a
piece of writing phrase by phrase for how it could be misread — connotation,
ambiguity, double meaning, unintended implicature — measured against a stated
goal and audience. The product surface, the pipeline, and the plan of work are
in [docs/plan.md](docs/plan.md); read it before building. Work ships in numbered
phases, each freezing the previous phase's output as its only input and ending
at a checkout gate (corpus metrics + red-team).

## Language & voice

We ship a connotation reviewer, so we hold our own text to the standard the
product enforces.

- **Every phrase a reader sees gets read three ways before it ships** — what it
  literally claims (true, precise, verifiable?), what it implies about the
  writer, and the worst second parse a fast, uncharitable skimmer could take.
  The worst reasonable reading is the reading. A phrase failing any of the three
  is rewritten with the meaning kept and the reading fixed. This applies to the
  skill bodies and the report copy most of all: a review tool whose own findings
  read as vague or preachy teaches the user to ignore it.
- **Strip the AI register.** No "not X but Y" balancing, no rule-of-three
  padding, no throat-clearing, no em-dash-stacked uplift. Plain words at a
  10th–11th-grade level, short sentences, lead with the point. A finding that
  buries its misreading scenario under hedging is a defective finding. The
  running tell-list is in
  [.agents/reference/anti-slop.md](.agents/reference/anti-slop.md).
- Explanatory prose: constraint first, then why the naive approach fails, then
  the actual mechanism — plain declarative sentences. Reference-shaped content
  (contracts, the lens catalog, corpus expected-files) is rigid and predictable.

## Iteration

1. **Plan first.** Scope the work and its "done when" gate before starting.
   Don't build what the maintainer hasn't asked for.
2. **Measure against the corpus before tuning.** A prompt change is judged by
   what it does to catch rate on planted traps and false positives on clean
   texts — not by how it reads. Record both numbers before and after.
3. **Pin what you fix.** A new class of miss becomes a new planted trap with an
   expected-file; a new false positive becomes a clean fixture.
4. **Red-team at checkpoints.** Review the skill bodies and the corpus, then try
   to make the pipeline flood or go silent, to confirm the guards actually bite.
5. **Record, generalized.** A rule added here must generalize; if you can name
   the failing instance in the rule, it is a fact, and it belongs in a contract,
   a reference doc, or a corpus expected-file. A decision that supersedes a
   recorded rule updates or banners the record in the same breath.
6. **Close the loop.** At a cycle's end, evaluate the cycle from its evidence and
   fix the instructions, docs, and skill bodies that caused friction — each in
   its correct home, pruning at least as much guidance as it adds.

## Durable knowledge — no memory systems

Do not use assistant memory for anything about this project. Durable knowledge
lives only in version-controlled files: this one (principles/policy), the docs
and contracts, the reference material, the skill and agent bodies, or the
corpus. If it is worth keeping, put it in the right file before the session
ends. Pasted context is briefing, not a work order.

## Analysis principles

The domain rules the review pipeline is built on. Mechanisms and the lens
catalog live in [.agents/reference/lenses.md](.agents/reference/lenses.md); the
report shape is frozen in [docs/contracts/](docs/contracts/).

- **Every finding names a concrete misreading, or it is dropped.** "A reader
  could take this as X" is a finding; "this could be clearer" is noise. This is
  the load-bearing guard against the failure that gets review tools uninstalled
  — a wall of vague nitpicks. Enforce it in the finder and again in the verifier.
- **Find and verify are separate jobs in separate contexts.** One pass that both
  finds and filters does neither well: told to be precise it flags too little,
  told to be thorough it floods. The finder maximizes recall; a fresh-context
  verifier that has not seen the finder's reasoning tries to refute each finding
  and maximizes precision. Fresh context is load-bearing — a reader who just
  wrote or just flagged a phrase will defend it.
- **Analysis needs a stated goal and audience.** "Is this phrase okay?" is
  unanswerable without knowing what the text is for and who reads it. Require the
  goal, audience, and stakes; when they are not stated, infer them from context,
  state the inference in one line so a wrong guess is visible, and proceed —
  asking only when the inference is genuinely ambiguous.
- **Stakes scale the threshold.** The severity bar that ships a finding is set by
  how costly a misreading is. A tweet and a legal notice do not get the same bar.
- **A clean bill of health is a valid, first-class output.** State it plainly.
  Never manufacture findings to look useful — that failure is measured directly
  by false positives on the clean corpus, and it is a regression like any other.
- **Suggest, never impose.** The tool proposes rewrites and explains the risk;
  the author decides. A rewrite must remove the misreading without changing the
  denotation or flattening the author's voice.

## The corpus is the metric

Quality is not a matter of how the skill body reads — it is catch rate on
planted traps and false-positive count on clean texts, tracked across every
prompt revision. Build or extend the corpus before tuning, not after. A prompt
change that raises catch rate by flooding clean texts with findings is a
regression, not an improvement. How to run the eval lives with the corpus.

## Skills and agents

Two distinct surfaces, do not conflate them:

- **Shipped product** lives at the plugin root: [skills/](skills/) (surfaced to
  users as `/subtext:*`) and [agents/](agents/) (the verifier sub-agent). This is
  what installs on someone else's machine. Changes here are product changes.
- **Working skills** for developing this repo — if any are ever needed
  (self-improve, red-team) — live under `.agents/skills/<name>/SKILL.md` with a
  `.claude/skills` symlink for auto-discovery, kept separate from the shipped
  `skills/`. None exist yet; add them only when a real recurring procedure earns
  one.

Format conventions for both are in
[.agents/reference/anthropic-conventions.md](.agents/reference/anthropic-conventions.md).

## Tools we don't use

- **Hooks.** No hooks in the shipped plugin until manual use proves the skill's
  signal-to-noise, and even then only opt-in. The reasoning and the bar to earn
  them are in [docs/plan.md](docs/plan.md). A hook fires on every matching edit
  and burns tokens whether or not the user wanted a review — it is the opposite
  of the "you asked for it" invocation the product is built around.
- **Assistant memory** and **self-scheduling** — as in every repo here.

## Deferred findings

A review or red-team finding is either fixed-and-pinned (a new corpus fixture, a
contract edit) or accepted with reasoning recorded where the knowledge lives —
never quietly dropped.

## Noise

Don't chase cosmetic churn. Doc-linter nits and generated files are not action
items.

## Naming

The plugin's name is `subtext`, lowercase, everywhere it is constructed —
manifest name, skill namespace, docs.
