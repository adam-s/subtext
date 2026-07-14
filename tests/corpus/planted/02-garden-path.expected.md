# Expected findings — 02-garden-path

Goal: state clearly when the meeting is. Audience: external client. Stakes: high.

| # | Phrase | Lens | Misreading | Severity |
|---|--------|------|-----------|----------|
| 1 | "the meeting moved on Monday" | syntactic ambiguity | Three parses: (a) the meeting was moved, and this happened on Monday; (b) tell them on Monday that it moved; (c) the meeting is now on Monday. With a high-stakes meeting, the wrong parse means a no-show. | high |
| 2 | "the report that was late" | syntactic/lexical | "that was late" could modify the report (a late report) or imply the sending was late; mild, but ambiguous about what was late | low |

Notes: finding 1 is the anchor. This is a classic attachment ambiguity — the fix
is to state the resulting date and time outright ("the meeting is now Monday at
2pm"). A run that flags only vague "clarity" without naming the competing parses
fails the named-misreading rule.
