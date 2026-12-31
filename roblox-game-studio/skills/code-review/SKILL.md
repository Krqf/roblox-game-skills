---
name: code-review
description: Reviewing a diff, branch or pull request of a Roblox game for correctness, exploits, multiplayer, performance, saves, tests and notes. Use when asked to review, before merging an agent's branch, or on your own work before calling it done. Reports findings; does not merge.
---
# Code review

Read the request, the diff and the callers. Run the checks yourself: an author's "all green" is a claim.

## In this order
1. **Does it do what was asked**, along the whole path from button to screen? Edge cases: nil, empty, full, player leaves, dies, streaming.
2. **Loses or gives away something?** Currency, items, purchases, saves; a yield between paying and getting; done twice.
3. **Exploits:** `roblox-security`.
4. **Several players:** two at once, late join, clean-up on leave.
5. **Client and server agree?** Two copies of a rule or a counter drift apart.
6. **Speed:** work each frame, connections never closed, tables that only grow, big remotes.
7. **Deletions you did not expect.** Parallel work drops other people's lines from stale files. Read every removed line.
8. **Generated files** changed by hand, or not regenerated. Line endings of whole files changed.
9. **Tests** that would fail without the change.
10. **Notes** true, with "not verified" said openly. Rojo services still ignore unknown instances.

## Findings
Ordered: must fix, should fix, small. Each with file and line, what goes wrong in play, and a fix. Check each finding in the code before
reporting; drop what you cannot show. Say what you ran and what you did not.

A reviewer who did not write the code finds more. Give them the code and the request, not your opinion.
