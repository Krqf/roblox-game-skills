---
name: knowledge-base-maintenance
description: Keeping a game project's notes true and useful for the next session - what to update after a change, how to write system notes, decisions, owner feedback, log lines and known problems, and how to clean up stale notes. Use after any change to code, map, economy or a decision, when setting up notes for a new game, or when notes disagree.
---
# Project notes

Chats end and context runs out. What is not in a note is gone, above all the owner's exact words.

## A small set is enough
| Note | Holds |
| --- | --- |
| `CurrentState.md` | what exists now, what nobody has checked; replaced, not added to |
| `Log.md` | one dated line per change; only added to |
| `Architecture.md` | structure, contracts, who owns what |
| `Systems/<Name>.md` | what it does, files, rules, status |
| `GameDesign/` | owner briefs word for word, economy, lists |
| `Feedback/` | playtests: words, date, version, ranked findings, state |
| `Release/` | launch list |
| `TASTE.md`, `LESSONS.md` | what the owner likes and rejects; what each feature taught (`make-roblox-game`) |
| `Handoffs/` | `session-handoff` |

## Rules
- **Quote the owner**, with the date. Later words win; mark the older ones as replaced.
- Label: implemented, planned, proposed, assumed, not verified. Never write a plan as a fact.
- Note the refused idea too, and why. Otherwise the next session suggests it again.
- Each number lives in one place. Tables of numbers are generated, or they go stale: here several tables showed an older simulation than the data file.
- Roblox facts get a source and the day they were read.
- Change a note in the same commit as the thing. Edit before you create.
- No user ids, emails, tokens or private names.

## Clean up
When two notes disagree: running game, then code, then newest log line, then other notes. Fix the loser at once.
Now and then compare each system note with its files, and check the date and heading of `CurrentState.md` first.
If the repo has a notes check, run it.
