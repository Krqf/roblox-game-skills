# Lessons by kind of game

One part per kind, from the game that taught it. State on 2026-12-30: only the hunting simulator was public; the others had been played by their maker and a few testers.
So these are lessons of making, not of player numbers.

## For every kind: test the fun with one minute of play
Build the 20 seconds that repeat, with one finished model, and play it before anything else. If it isn't fun with nothing to earn, no upgrade saves it.

## Throw, open, collect (incremental)
Loop: throw or open, something comes out, it earns, buy better.
- **Each result has four beats:** build-up, pulse, shake, payoff. Common is quick, rare takes longer and changes the light, the sound and the camera.
- **Three upgrades with three different jobs** (how much, how lucky, how fast). Two upgrades that feel the same are one too many.
- **Something to buy every few minutes**, checked by a simulator, and shown as a small card only when it can be paid.
- Split every area in two, so a goal is always half as far.
- People skipping the reveal is a number to record: it says when the reveal is too long.
- One palette with one metal as trim. But do not mute everything: gray-brown "taste" looked dead beside other games.
- Music quieter than you think.
- **A twist that hurts nobody.** The joke must work without a victim.
- **Real people:** make up your own characters. A parody of a real person can be taken down even with a changed name and face, and invented characters are yours to keep.

## Merge and defense
Loop: buy, merge two into one better, they fight waves, boss, next area.
- **CALM rules**, written after the first version was a wall of moving things: at rest everything is still; motion only answers the player; surroundings darker and
  quieter than what matters; one word on screen at a time; new buttons arrive one at a time.
- **An identity sheet before the first menu:** one sentence, four colors, two fonts, one shape for panels, what it never does. Without it every screen looks like a different game.
- Beating a boss leaves a trophy that stays visible on the base.
- After several losses in a row help quietly: a small boost, not a popup about being bad.
- Something sold for power should multiply strength, not the number of units on the field: units cost frame rate.

## Many small games on one kit
- One game = four parts: `Info`, `Rules` (pure: `new`, `step`, `bot`), `Models`, `View`. A new idea is playable in an evening because shop, saves and menus are shared.
- **Level 1 is won at the first or second try.** One try takes 20 to 120 s. The player buys something after nearly every try.
- Upgrades each solve a *different* problem the player just met.
- **A win rate hides the feeling.** Simulated bots said 50%, but losses came early and felt hopeless. Make the end the hardest part and measure how *close* losses are.
- One life and a cheap way back beats three lives.
- The player aims. Help that takes over control is felt as "it plays itself".
- Drop a game that isn't fun after two rounds. Keeping the kit is the win.

## Puzzles
- No lives, no timer in the lesson, unlimited tries. Show mistakes when a visible rule is broken, and **never reveal the solution by accident**: a legal but wrong
  move is accepted without a mark.
- Levels are made beforehand by a tool that proves **exactly one solution** and rates the difficulty by which steps are needed.
- **If no move can be wrong it is no puzzle.** Check with a player that moves at random.
- Test with a simulated player that thinks only sometimes; the middle tiers aimed at about 55% wins for it.
- Teach by doing: one rule per lesson, on the real board.
- Matches: everyone gets the same board at the same moment, fastest right answer wins. Bots fill empty seats and are marked as bots.
- Reasons to return: a daily puzzle, a weekly league, a streak with a friend, a season by month.
- Sell helpers, looks and a season card. No random boxes in a calm game. Rooms calm too: few colors, soft light, one thing to look at.

## Player against player
- **In a fight within seconds of joining**, but land in the lobby first so people know where they are.
- **The same random kit for both.** Then nobody loses to a wallet, and variety comes free. Only looks are sold. Same hit boxes for every look.
- Bots for empty servers: they punish mistakes and miss sometimes. A bot that kills at once ends the visit.
- Weapons must feel different: hits to kill, range, sound, movement. Ten guns that differ by 5% are one gun.
- When aiming and shooting move the **gun** a lot and the **view** a little. The gun lowers at walls.
- Maps: calm and natural, two or three clear routes, no place to be shot from everywhere. The landscape around is closed, with no holes; two surfaces at one height flicker.
- One new thing at a time after a fight; the next goal is always visible.
- Rewards never count twice against the same opponent in a row (friends farming each other).
- Player against player raises the age rating question early: see `publish-roblox-game`.

## Hunt, gather and sell with areas
See [design-decisions.md](design-decisions.md), [economy.md](economy.md) and [game-feel.md](game-feel.md): they come from this kind.
