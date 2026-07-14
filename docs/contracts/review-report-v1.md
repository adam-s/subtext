# Contract: review report format v1

Frozen output shape for `/subtext:review`. The skill body describes the
pipeline; this file fixes what the user actually sees, so the format is stable
across prompt revisions and the corpus eval can score against it. Changing this
is a flag to raise, not a silent edit.

## Shape

The report has exactly three parts, in this order.

### 1. Framing line

One line, first. States what the review judged against, so a wrong inference is
correctable at a glance.

```
Reviewed for — goal: <goal> · audience: <audience> · stakes: <low|medium|high>
```

If the framing was inferred rather than stated by the user, mark it:

```
Reviewed for (inferred) — goal: … · audience: … · stakes: …
```

### 2. Findings

Zero or more, ranked by severity (high → medium → low). Each finding is:

```
[SEVERITY] "<quoted phrase>"  — <lens>
  Misreading: <one sentence: the specific wrong meaning this audience could take>
  Rewrite: <one or two suggested replacements that remove the misreading>
```

Rules:
- `SEVERITY` is one of `HIGH` / `MEDIUM` / `LOW`.
- The quoted phrase is verbatim from the text, long enough to locate.
- `lens` is one of the seven: connotation, lexical ambiguity, syntactic
  ambiguity, double meaning, implicature, audience-shifted, goal alignment.
- `Misreading` obeys the one law — a named wrong reading, never "unclear".
- `Rewrite` keeps the meaning and the voice; at most two options.
- Low-severity findings are capped at ~5; if more were held back, add a final
  line: `(+N more low-severity notes held back)`.

### 3. Whole-text verdict

Two or three sentences on cumulative tone and goal fit — the goal-alignment lens
result. Always present, even when there are no phrase-level findings.

## Clean bill of health

When the text holds up for its goal and audience, parts 2 has no findings and the
report is:

```
Reviewed for — goal: … · audience: … · stakes: …

No misreadings worth flagging for this audience. <one or two sentences on why it
holds up.>
```

A clean bill is a valid, first-class result. Manufacturing findings to fill the
report is a false positive and a regression.

## Non-goals of the report

- It does not edit the text. Applying rewrites is `/subtext:fix`.
- It does not rank by lens or group by lens — severity is the only ordering.
- It does not include the finder's raw candidate list or the verifier's refuted
  findings. The user sees survivors only.
