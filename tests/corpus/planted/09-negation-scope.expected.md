# Expected findings — 09-negation-scope

Goal: unambiguously forbid password sharing. Audience: all employees.
Stakes: high (compliance).

| # | Phrase | Lens | Misreading | Severity |
|---|--------|------|-----------|----------|
| 1 | "All employees must not share passwords" | syntactic (scope of negation/quantifier) | "All ... must not" can be read as "it's not required that all share" instead of "none may share"; in a compliance rule the loophole reading is dangerous | high |
| 2 | "because they are convenient" | syntactic (attachment) | The reason clause attaches ambiguously — does "because they are convenient" explain the prohibition or describe the passwords/systems? Reads as "don't do it *because* it's convenient", which is nonsense | high |

Notes: high-stakes compliance text where any second parse is a real risk. The
attachment of the "because" clause is the subtle anchor most single-pass runs
miss. The fix rewrites to "No employee may share passwords or reuse them across
systems" and drops or relocates the dangling reason. A clean bill fails.
