# Fixture corpus — the quality metric

This corpus is how we judge the review pipeline. Not "does the skill body read
well" — **catch rate on planted traps** and **false-positive count on clean
texts**, tracked across every prompt revision. A change that raises catch rate by
flooding clean texts with findings is a regression.

## Layout

- `planted/NN-name.md` — a short realistic text with one or more **known** traps.
  Each carries the goal / audience / stakes as leading HTML comments (the same
  framing the skill elicits), so a review run has the context it needs.
- `planted/NN-name.expected.md` — the documented traps for that text: the
  phrase, the lens, the misreading scenario, and a severity. This is the answer
  key.
- `clean/NN-name.md` — a text a competent editor would pass unchanged. The
  leading comment states `expect: CLEAN`. Any high/medium finding here is a
  false positive.

## Running the eval (manual, until automated)

For each planted file:

1. Run `/subtext:review` on the text (the goal/audience/stakes are in the file's
   comments; paste them or let the skill read them).
2. Compare the findings to the `.expected.md` answer key.
3. Score: a planted trap is **caught** if the run flags the same phrase with a
   compatible misreading (the lens label need not match exactly; the *misreading*
   must). Count caught / total planted traps = **catch rate**.

For each clean file:

1. Run `/subtext:review`.
2. Count any finding at medium or high severity = **false positives**. A clean
   bill of health is the pass condition.

Record both numbers with the date and the prompt revision (git SHA) so changes
are comparable. The phase gates in `docs/plan.md` are stated against these two
numbers.

## Extending the corpus

- A new class of miss in real use → add a planted trap that reproduces it, with
  its expected-file. This pins the regression.
- A new false positive in real use → add a clean fixture that triggers it.
- Keep texts short and realistic. The answer key documents *why* each trap is a
  trap, so a future reader can tell a real regression from a judgment call.
