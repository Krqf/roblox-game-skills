---
name: make-roblox-game
description: Makes a new Roblox game from an idea, or takes one further, from the first sentence to a public game - setup from zero, one-page design, art style, economy, UI, Robux shop, testing, and then thumbnails, icon, trailer and create.roblox.com. Built from five real games. Use it first whenever someone wants to start, plan, design, build or speed up a Roblox game ("let's make a Roblox game", "I have an idea for a Roblox game", "what do I do next with my game"), and for any bigger feature in one. It names the smaller Roblox skill to load for each part.
---
# Make a Roblox game

Five games stand behind this, all made by one person with Claude in December 2026: a hunting simulator (public), a player
against player shooter, a throw-and-collect game, a merge defense game and a cafe of logic puzzles. The aim is to be
**faster each time**: start from the decisions that held, and don't repeat the mistakes.

**What is proven and what isn't.** The routes, tools and traps were really walked. The design rules come from playtests with
a few people and one public game a few days old. So "this broke" is solid, "this felt good" is fair, and "players will
stay" or "this price sells" is a guess. Your own numbers beat anything here.

**Words used.** *The owner* is the person whose game it is: the one talking to you. File names such as
`src/shared/Rules/Offers.luau` are the names used in those games. **The code is not in this plugin**: take them as a
suggested name and job for a module you write.

## Before the first idea is built
1. New computer, or no project yet? [setup.md](references/setup.md): programs, Studio connection, project skeleton.
2. Read the owner's taste, if they have written it down: `references/your-taste.md` in this skill is the empty form. Copy it into
   the project as `docs/TASTE.md`, ask the five questions on top, and add to it after each playtest.
3. Is there a reference game or video? Use the `roblox-game-from-reference` skill: go and look at it, take the loop, never
   the look.
4. Which kind of game is it? Read its part of [game-types.md](references/game-types.md).

## The order that works
Each step ends with something the owner can see or play. Do not wait for the whole game.

| Step | Do | Done when | Read |
| --- | --- | --- | --- |
| 1. One page | Loop in one line, theme, what a player shows off, first ten minutes, areas and gates, what is sold. Template: `roblox-game-from-reference/templates.md`. Pick the small things yourself; one question at most beyond the five taste questions | Sent, with a picture. Go on unless they object | [design-decisions.md](references/design-decisions.md) |
| 2. Skeleton | Repo, checks, saves, network, UI kit, dev menu, loading into Studio. The owner makes the new place and publishes it once as **private**: uploads fail before that | Checks pass and an empty place runs the code | [setup.md](references/setup.md), [agents-and-code.md](references/agents-and-code.md) |
| 3. One area, whole loop | Do, carry, sell, buy better, open the gate, with a few finished models. Gray blocks only to agree on size | The owner played it and it feels good | [game-feel.md](references/game-feel.md), [art-style.md](references/art-style.md) |
| 4. Numbers | Config tables and a simulator, before there are ten areas to correct | The simulated times fit the targets | [economy.md](references/economy.md) |
| 5. All areas | Models, map, enemies, tools, in parallel with several agents | Pictures approved, then played | [art-style.md](references/art-style.md), [studio-pipeline.md](references/studio-pipeline.md) |
| 6. Reasons to stay | Collection, daily things, events, prestige, visible status | A player always sees the next goal | [design-decisions.md](references/design-decisions.md) |
| 7. Robux shop | Items that already work in the game, buttons last | Each item bought once in a test, with the owner's yes | [monetization.md](references/monetization.md) |
| 8. Ready to release | New-player run, two players, phone, saves. Account checks started early: some take days or weeks | The list is ticked | [launch.md](references/launch.md) |
| 9. Pictures and trailer | Icon, 3 to 5 thumbnails, a 30 s gameplay video | Files in one publish folder | skill `thumbnails-and-ui-art`, then `publish-roblox-game` |
| 10. create.roblox.com | Page text, settings, uploads, questionnaire, shop items, in the owner's browser | Everything filled in; the **owner** presses Send and Public | skill `publish-roblox-game` |
| 11. After release | Read the numbers, fix the first drop, test new thumbnails, update | First change made because of a number | skill `publish-roblox-game` |

Between all steps: [iteration.md](references/iteration.md), how one round of feedback becomes finished work.
UI at any step: [ui.md](references/ui.md).

A small game (one screen, one loop) skips steps 4 and 5 and can be ready in a day or two. Ten areas took about a week.

## Rules that saved or cost the most
1. **Agree once who presses Play.** Ask on the first day whether you may start playtests in Studio, and write the answer in
   the project. Either way: never touch a window the owner is playing in, and always stop what you started.
2. **Show pictures before play**: models, screens and maps drawn outside Studio catch most problems.
3. **Never say it works in the game when only tests passed.** Say what was seen, by whom.
4. **Stop at two or three features nobody has played.** Get a ten-minute playtest before the next one.
5. **Cool beats useful, and filler is worse than nothing.** A reward must be something you'd show a friend.
6. **Less on the screen.** No new permanent button without removing one; phones first.
7. **Numbers live in config, rules in pure tested modules, decisions on the server.** Then a wish is a small change.
8. **Scale everything per area** the day it is made: prices, gifts, pets, paid items.
9. **Look up Roblox features before using them**; memory is out of date.
10. **Ask before** creating or selling Robux items, publishing, spending money or credits, deleting. Other small choices:
    decide, and mention them.
11. **Everything goes to a private GitHub repo from the first day.** One game lived on one laptop for a week.

## Smaller skills in this plugin
- **Publishing:** `publish-roblox-game`, `thumbnails-and-ui-art`
- **Models and assets:** `blender-to-roblox-asset`, `asset-management`
- **Screens:** `roblox-ui-development`, `phone-ui-qa`
- **Studio and map:** `roblox-studio-mcp`, `studio-place-building`, `multiplayer-playtesting`
- **Code:** `roblox-architecture-design`, `roblox-feature-implementation`, `roblox-security`, `player-data-persistence`,
  `test-generation`, `roblox-debugging`, `roblox-performance`, `dependency-analysis`, `code-review`
- **Numbers and money:** `economy-tuning`, `robux-monetization`
- Skills called `rbx-*` come from Studio itself: load them with the Studio tool `get_roblox_skill`
- **Working on:** `github-task-management`, `knowledge-base-maintenance`, `session-handoff`, `lessons-learned`

## Make the next one faster
When a feature is accepted or thrown out, write the lesson the same day in the project's `docs/LESSONS.md`: two or three lines, what was
tried, what the owner or the players did, what to do next time. Read that file at the start of the next game. Correct what turned
out wrong instead of adding beside it.
