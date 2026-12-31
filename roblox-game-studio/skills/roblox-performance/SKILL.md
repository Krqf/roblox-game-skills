---
name: roblox-performance
description: Roblox performance and memory - frame time, server load, network traffic, triangle and part counts, streaming, leaks, slow menus. Use when someone reports lag, before adding many creatures, players or effects, before release, or when asked to optimize without changing the look.
---
# Roblox performance

How to measure so numbers mean something, and measured results: `lessons-learned`, `references/performance.md`.
Cuts that kept the look: `make-roblox-game`, `references/game-feel.md` section 7.

## Steps
1. **Name the complaint**: which device, where, doing what. Frame rate, stutter, delay and slow loading have different causes.
2. **Measure or count first.** Built-in skills `rbx-perf-profiling` (frame time) and `rbx-scene-analysis` (what is in the place). Same spot, same camera, several rounds.
   Not allowed to play? Count: triangles by model type in one view, shadow casters, parts with CanTouch, instances, bytes per event. Say that it was counted, not timed.
3. **Sort by size.** Total triangles = model x copies. The culprit is usually something small repeated thousands of times.
4. Fix the largest first, invisible fixes before visible ones.
5. Measure again the same way. A change smaller than the spread between rounds is "could not tell".

## Usual suspects, in order
- Streaming off or radius too large; shadows on small parts; precise collision on scenery; CanTouch left on everywhere.
- Heavy trees and grass. Things in storage that still carry a live tag.
- The whole player state sent for each small change; effects sent to everybody; menus rebuilt on each update.
- Bodies posed every frame far away or off screen; parts created per shot instead of a pool.
- Connections and tables that outlive the player: clean up on `PlayerRemoving` and `Destroying`.

## Rules
- Bulk changes to the place: dry run, tag or old value kept, undo.
- Moving or scripted things come out of a model before it gets SLIM.
- Any cut the owner could see is **their** choice: two pictures and the number.
- No clever rewriting without a number. Keep the number in the system's note.
