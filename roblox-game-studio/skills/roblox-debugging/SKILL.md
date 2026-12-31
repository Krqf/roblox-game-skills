---
name: roblox-debugging
description: Finding the cause of Roblox and Luau problems - errors, wrong or random behavior, things stuck on screen, objects in the wrong place, failing tests, type errors, code that is not in the place. Use when something is broken, "still" broken after a fix, or only fails for some players.
---
# Roblox debugging

## Steps
1. **Exact symptom.** Read the console yourself. From an owner's message or screenshot, name the object meant before searching; the wrong object was fixed more than once.
2. **Is this the code that ran?** Loaded? Published? Old server? Playtest started before the load? "Still broken" was often this.
3. **Read the path** from input to effect, server and client. Compare with the last commit where it worked.
4. **One guess, one test.** Best is a small spec that fails for the same reason. For random bugs, simulate many runs with random lag and timing.
   In Studio: read-only probes, or the built-in `rbx-debug` skill.
5. **Fix the cause and its siblings.** Search for the same pattern everywhere.
6. Keep the spec, run all checks, and write cause and fix into the project log.

## Patterns that really happened
| Symptom | Cause |
| --- | --- |
| Card or effect never leaves | an error between showing and setting the exit timer: set the exit first |
| Body floats far away or teleports | `WeldConstraint` kept an old offset: `Weld` with explicit C0 |
| Two copies of one creature | streaming brought it in twice: remove the old one |
| Aim or zoom at random | press and release events lost: read the button's state each frame |
| Gun refills at once | works for one magazine: test four, with random lag |
| Everything replays fast after switching windows | queues ran on in the background: drop them on focus loss |
| Works for the owner, white or silent for a friend | asset permission, a setting only the published game needs, or a slow download |
| Icons hidden by stand-ins | waiting for a change signal that is never sent |
| A server script dies at start | a property game code may not touch |
| Hitting looks right but does not count | target moved during the lag: rewind; or guessed hit boxes: measure |
| Type check is suspiciously clean | the tool's error output was hidden |

## Rules
- Say what you saw and what you concluded, separately. "Not confirmed" is a fine cause.
- "Fixed" only after the same steps no longer show it. Otherwise: "fixed in code, not seen in play".
- Two failed fixes in a row: stop, throw away the theory, collect new facts.
- Start Play only where the owner has allowed it.
