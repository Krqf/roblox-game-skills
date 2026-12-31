---
name: multiplayer-playtesting
description: Planning and running Roblox playtests - alone in Studio, several clients, Team Test, a private published build with friends - and reading the results. Use when a change must be seen at runtime, for multiplayer behavior, before showing the game to others, or when a tester cannot join. Needs the owner's go-ahead before starting Play.
---
# Playtesting

## Before
- The owner allows it: Play takes over their Studio. Some owners play themselves and want no agent to press Play. Ask once, note it.
- Prove which code the place runs. Several "still broken" reports were old code.
- Mute Studio, unless sound is what you test.
- Write down: steps, what should happen, what the server should hold.
- Traps with screenshots, camera and gamepads: `lessons-learned` (`references/studio-mcp.md`).

## Which kind of test
| Kind | For | Watch out |
| --- | --- | --- |
| Solo in Studio | most things | uses the Studio save store |
| Test tab, several clients | two players at once, late join | fake players, no real saves |
| Team Test | a friend with Edit access | the server is not "Studio": live save store |
| Private published build | friends, phones, saves, shop prompts | publish first, everybody rejoins |

Somebody in the Roblox app and somebody in Studio cannot meet. Details and what went wrong: `make-roblox-game`
(`references/launch.md`, section 2).

## Solo through the MCP
1. `start_stop_play`, then `get_studio_state`.
2. `get_console_output`: errors first.
3. Read both sides with `execute_luau` (Server and Client).
4. Act with `character_navigation`, keyboard and mouse input; `screen_capture`.
5. Always stop, also after a failure.

## Cases for two players
Same item at the same moment; both damage one target; join late; leave in the middle; one far ahead of the other; one spams remotes;
a friend's boost when the friend leaves.

## Testers
- Watch the first five minutes without helping. Note where they stop, not only what they say.
- Ask for a screen recording: a friend's video showed blank icons for 20 seconds that nobody had reported.
- Write down their exact words, date and version. Rank: loses progress, blocks, annoys, taste.
- Before a person tests, let agents play roles on paper (`make-roblox-game`, `references/iteration.md`).

## Report
Each step really done and what was seen. Never claim multiplayer from a solo test.
