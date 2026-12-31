---
name: roblox-game-from-reference
description: Take a Roblox game someone liked (name, store page, screenshot, video, or a friend's recording of it) and turn why it works into something original - either a whole new game with its own theme, or a short ranked list of ideas for a game that already exists. Covers looking at the real game, a teardown into principles, the never-copy line, theme and twist, and a one-page design. Use when someone says "make a game like this", "use their ideas", "same loop, different theme", "do what they do", "study how popular games do X", or shares another game's screen. For building the game afterwards use make-roblox-game.
---
# Roblox game from a reference

Find **why** a game works and rebuild those reasons in our own game. This skill ends with a decision and a one-page design. The building, the owner's
taste and the pacing method are in `make-roblox-game` (read its `references/design-decisions.md` and the owner's `docs/TASTE.md` before step 4).

Two uses:
- **New game:** steps 1 to 5.
- **Ideas for an existing game:** steps 1 to 3, then "Into an existing game".

## The line (every time)
**Take freely:** the genre and the whole core loop; progression, pacing, what gates what; reward timing; controls; how many screens there are and what each is
for; general HUD habits (action button bottom right, progress always visible); retention systems; the kind of monetization and where it sits.

**Never copy:** the name or wording close to it; characters, creatures, items and their designs; art, icons, logo, thumbnail; screens drawn the same way (same shapes,
colors, fonts, places, screen for screen); map or level layout; music, sounds, text.

**Ten-second test:** someone who knows the reference sees ours and knows within ten seconds, without being told, that it is another game. A recolor or a new theme painted over
the same characters and screens fails. If a 1:1 copy is asked for, say in one sentence that you take the loop and structure and design an own look, then go on.

Famous things from outside Roblox count too. A prop first modeled closely after a famous game's item was changed in shape, color and name,
because a takedown after people have paid for it is the worst moment. "Safer" is not "safe": say so.

## 1. Look at the real game first
A screenshot points at the game; it is not the game. Never design from one screenshot or from guide pages alone.
1. Find its Roblox page: description, own screenshots, player count, update notes.
2. Watch it played: two or three recent videos in a browser, frames from the first minute, the middle and the late game.
3. Write what you **saw**, with numbers: time to cross the map, areas and what gates them, tiers and items, things on screen at once, each HUD element and its place,
   the main screens, and second by second the first minute.
4. Show three to six frames with your notes and ask one short question: what hooked you? Their answer decides what gets the most depth. If they do not answer, go on
   with your best reading and say which.

If the game cannot be watched (login wall, not found), say so and ask for in-game screenshots. Never fill the gap with guesses. Popularity numbers show *that* it works, not *which part*.
Pictures and guides do not show button feel or motion: mark those as not seen.

**A friend's video or voice message about a game:** write out every idea with its time, add "we have today" and an empty yes / no / maybe column, and build nothing until the
owner has chosen.

**A reference for one part only** ("the opening of that game is the layout"): take exactly that part. Ask of every shared picture: layout, art level, or mood?

## 2. Teardown
Fill the table in [templates.md](templates.md). Every row is a **principle** in one line ("the next upgrade is always visible and almost affordable"), not a description of their screen.
Source per row: seen, guide (with link), or **Assumption**. Never invent their prices, timers or odds. Fill the **Scale** row for a new game.

Better than one reference: look at five to eight games for the same question and keep what most of them share. That is how one game's menus went from rejected
to accepted, and its spawn got a plan: small clearing, stations around the rim, one big word or object per station, a frame around the way out.

## 3. Translate each principle
Mark each: **Already have** (name the file) / **Adopt** (how it looks in our theme, in our words) / **Skip** (why). Check every Adopt:
- passes the ten-second test, with own names, shapes and screen layout;
- the server decides the outcome (`roblox-security`);
- paid parts follow Roblox policy: shown odds and a `PolicyService` check for paid random items, no false urgency (`robux-monetization`);
- does not repeat something that already failed, such as boosts that start by themselves, or coins as a daily reward (see `design-decisions.md`).

Rank by effect for effort. Top three to five; the rest goes under "later".

## 4. Theme and twist (new game)
Choose **one** theme with one twist that changes play ("you are a ghost, so walls are shortcuts"), say in a line why, and show the moment as a rough picture. People
react to pictures and moments, not to lists of theme names. If it doesn't land, ask for one thing they think looks cool and build from that.
If the owner already named the idea, that is the theme: add the twist, don't offer others.
Working title: must not contain the reference's name. The final name can wait.

## 5. One-page design
Write `DESIGN.md` from the template: pitch, loop, the 30-second, 5-minute and long loops, wanted **minutes per area** (prices follow from them later), screens, scale, what is different.
One page. Numbers are first guesses; say so. Put the owner's own words into a brief file, unchanged.

Then go on with `make-roblox-game`. Two points decide the start:
- **The goal is the reference's scale with real art, not a small gray demo.** Aim for the complete game, not a framework or a one-section demo.
- **But size is approved in gray first**, by walking it. Real art goes in after that. Prove hunt-to-purchase (or your loop) end to end in one area before filling the others.

## Into an existing game
1. Read our side first: brief, current state, notes of the systems the ideas touch, earlier teardowns of the same game.
2. Do steps 1 to 3 and write the note from [templates.md](templates.md) into the project's research folder. Name the reference once under Source; elsewhere talk about principles. Do
   not commit their pictures.
3. Tell the owner the top three to five in plain words with your pick. An idea that changes something they decided is flagged, never slipped in.
4. What they choose is normal feature work (`roblox-feature-implementation`, `roblox-ui-development`).

## Done when
- The real game was looked at, or the report says plainly that it was not.
- Every principle has a source and a decision; nothing describes their art or layout closely enough to copy.
- New game: theme chosen and `DESIGN.md` written. Existing game: note written and the top ideas put to the owner.
- Someone who knows the reference can tell ours apart in ten seconds, and the design says how.
