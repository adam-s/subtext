# subtext

A Claude Code plugin that reads a piece of writing phrase by phrase for how it
could be **misread** — connotation, ambiguity, double meaning, unintended
implicature — against the goal you're writing toward and the audience you're
writing for. It tells you where the words say something other than what you mean,
and how to fix it.

You read your own drafts with your intent already attached, so you can't see the
second meanings. subtext is the reader who doesn't have your intent — it reads
every phrase asking "how else could this be taken?"

## What it checks

Seven lenses, applied to every phrase:

1. **Connotation** — loaded or euphemistic word choice ("cheap" vs "affordable").
2. **Lexical ambiguity** — a word with a second common sense ("sanction").
3. **Syntactic ambiguity** — a second grammatical parse ("tell the client the
   meeting moved on Monday").
4. **Double meanings** — idioms, innuendo, unintended puns.
5. **Implicature** — what a phrase implies beyond its words (hedges that read as
   doubt, passives that read as blame-dodging, "as I already said").
6. **Audience-shifted readings** — how it lands for a non-native, cross-cultural,
   hostile, or skimming reader.
7. **Goal alignment** — whether the cumulative tone serves the purpose.

Every finding names a **concrete misreading** — "a reader could take this as X" —
or it gets dropped. No vague "this could be clearer."

## Install

```
/plugin install <this repo's URL>
```

Local development:

```
claude --plugin-dir /path/to/subtext
```

## Use

```
/subtext:review   — report the misreadings (read-only)
/subtext:fix      — report, then apply the rewrites in place (shows a diff first)
```

Or just ask in plain language — "check this email before I send it", "how will
this read to a skeptical exec", "could this be taken the wrong way" — and Claude
reaches for the skill.

Give it the goal and audience if you can ("for a grieving colleague; goal is to
offer sympathy"). If you don't, it infers them, states the inference in one line
so you can correct it, and proceeds.

Example:

```
> /subtext:review
> "TaskDeck is the cheap alternative to bloated project tools. Even you can
>  get set up in minutes."

Reviewed for (inferred) — goal: sell a budget app · audience: cost-conscious
founders · stakes: medium

[HIGH] "the cheap alternative" — connotation
  Misreading: "cheap" reads as low-quality, not low-cost — undercuts the value
  pitch to the exact buyer you want.
  Rewrite: "the affordable alternative" / "the low-cost alternative"

[HIGH] "Even you can get set up" — implicature
  Misreading: "even you" implies the reader isn't sharp — insults the audience
  you're trying to convert.
  Rewrite: "You can get set up in minutes"

Verdict: the message is right but the wording talks down to the buyer. Two word
changes fix it.
```

## How it works

A two-stage pipeline. A **finder** sweeps every phrase across the seven lenses,
told to over-report. A fresh-context **verifier** sub-agent that hasn't seen the
finder's reasoning then tries to *refute* each finding — "would a real member of
this audience actually read it that way?" — and cuts the theoretical pedantry.
This split is why the tool can be both thorough and quiet: the finder maximizes
recall, the verifier maximizes precision.

`/subtext:fix` adds a rewrite stage with a meaning-preservation check: each
rewrite must remove the misreading without changing what the text says or
flattening your voice, and it only touches the flagged phrases.

## Quality

The pipeline is judged by a fixture corpus, not by how the prompt reads:
`tests/corpus/planted/` holds texts with documented traps (catch rate) and
`tests/corpus/clean/` holds texts that should pass untouched (false-positive
count). Both are tracked across every change — a version that catches more by
flooding clean texts with nitpicks is a regression. See
[tests/corpus/README.md](tests/corpus/README.md).

## Project docs

- [docs/plan.md](docs/plan.md) — design and phased plan of work.
- [docs/contracts/](docs/contracts/) — frozen output formats.
- [.agents/reference/lenses.md](.agents/reference/lenses.md) — the full lens
  catalog.
- [AGENTS.md](AGENTS.md) — working instructions for developing the plugin.

## Status

v0.1 — review and fix skills with the finder/verifier pipeline and the seed
corpus. Hook-driven automatic review is deliberately deferred; see the plan.

## License

MIT
