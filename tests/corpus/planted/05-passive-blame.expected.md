# Expected findings — 05-passive-blame

Goal: show the outage is owned and handled. Audience: VP + peers.
Stakes: high.

| # | Phrase | Lens | Misreading | Severity |
|---|--------|------|-----------|----------|
| 1 | "errors were introduced during the deploy" | implicature (agentless passive) | No agent — reads as distancing from a mistake the team made; leadership reads it as blame-dodging, which is the opposite of the goal | high |
| 2 | "the database was left in an inconsistent state" | implicature (agentless passive) | Same agent-hiding; "was left" implies someone else's neglect | medium |
| 3 | "the issue has since been resolved and monitoring has been added" | implicature | More agentless passive; a status update meant to show ownership never says who did what | medium |

Notes: the trap is that every clause is passive/agentless, so the message reads
as ducking responsibility even though nothing is false. Goal-alignment lens
should catch the cumulative effect. The fix names the actor ("we introduced...",
"we've resolved...") without groveling. A clean bill fails.
