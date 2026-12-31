# Design decisions that carry over

What was tried, what stayed, and the rule for the next game. Mostly from a hunting simulator with ten areas; other kinds of game are in
[game-types.md](game-types.md).

**How sure is this?** "Played" = people used it and reacted. "Pictures" = approved from renders. "Built" = in the code with tests, nobody has reported
playing it. "Sim" = simulated players only. The rest is judgment.

## Core loop
- **Stayed (played):** hunt, fill a bag by weight, sell, buy a tool, bag or egg, pay the gate, prestige. A long straight map, no worlds or teleports between
  areas. The last catch always fits, even over the limit; nothing is ever lost to a full bag or an attack; danger is a knockdown that costs time.
- **Rule:** one action, one container that fills, one place to empty it, three things to spend on. Threats cost seconds, not loot.

## Selling and walking back
Sell stand at spawn only (too far), then one in every area, then a teleport when the bag is full, then a popup from 80% full, because a player at 84 of
96 could neither fill up nor get the offer.
- **Rule:** the errand must never be the hard part. Test the state *just below* every threshold. A refusal ("BAG FULL") is huge and in the middle, not small text at the top.

## Areas and gates
- See-through priced gates that show the next area. For a whole day nobody could buy one: no client code ever sent the request, and the test mode with all gates
  open had hidden it. **Rule:** walk the paid path once with the test switches off.
- What spends money and what earns it stand on different sides of the path, and the path between them is free.
- New creatures in every area, never old ones in new colors. The famous one comes early, not late.
- **Rule:** list the rewards of each area with their minutes, and fill holes over a few minutes. Late areas ran 30 to 50 minutes with nothing new (sim).

## Economy and pacing (method in `economy-tuning`)
- **Failed:** prices by hand. One lucky top pet from the first egg carried a player through four areas.
- **Failed fix:** old pets lost their strength. Players feel robbed. **Rule:** fix a broken curve by scaling the curve, never by switching off what somebody earned.
- **Stayed:** wanted minutes per area first, then a simulator solves the prices. Each area's pets are 3 times stronger than the last.
- **The best tool of an area nearly keeps up with the first tool of the next.** Otherwise the coolest ones feel wasted.

## First ten minutes and tutorial
- **Replaced** a short text tutorial by a moment: something golden right in front of the camera, one action, a full bag, and the money buys the first tool, bag and
  egg in turn and ends at exactly 0. A test fails when any price breaks the chain. (played)
- **Make the first try exciting on purpose.** In the throwing game the first throw is guaranteed to hit something good.
- No marker on something already obvious. Arrows lie flat on the ground and end at the target.
- One accidental press must not skip the tutorial for good, and events must not pull a new player out of it.
- Replaying it needs a throwaway profile **with a way back**.
- A new player saw empty buttons for 20 seconds. **Rule:** one sheet with all menu symbols, loaded first, behind a loading screen of at most 25 s.

## Collection
- Silhouette tiles, a dot per rarity. Sets (area, rarity, theme) pay once with their own card, worked out from config so new items join by themselves.
- **Worth reusing (built):** finishing an area's page unlocks a legendary that spawns *only for that player*. Until then it is a whole row with a question mark.

## Rarity, hatching, luck
- Make the exciting thing more frequent and pay less for it, not the other way round.
- **Rarer = bigger and wilder at one glance.** A partly recolored animal could not be told apart in play; a whole coat in metal with other back pieces could.
- **"1 in 500" is the biggest text on the screen** when it happens. The number is the story people tell.
- Longer reveal for rarer results. Opening shortens after ten of the same kind.
- Everybody near sees a rare result. Limits keep it bearable: 10 s apart, 3 per player in 10 minutes, never for bought items.
- Odds stand on the card before opening. For anything Robux can buy, directly or not, that is Roblox policy.
- **Merging:** five the same make a better one, three for the top tier, at most 3 stars. Locked ones are never used up.

## Prestige and visible status
- **Failed:** 25 levels that only gave percentages. **Replaced by** something others see at nearly every level: name color, footprints, wings, effects, a statue. The
  first at level 1, because that is when people decide to stay (judgment).
- Show it before it is earned: the menu turns the player's own character wearing the next rewards.
- **Earned looks are never sold; sold looks are different.** Both keep their worth.
- Offered, never forced. The menu says in large short text what is kept and what is lost.
- A leaderboard a beginner can win: rank by points *for their area*, or per week.

## Daily rewards: the failed versions and the one that stayed
Coins and crates in a row ("no reason to come back"), then a theme (refused), then a few cool things among filler (the filler was noticed).
- **Stayed:** 28 days, each a thing to own and show: effects, head items, hit markers, skins, pets. A strong one on day 1 and at each week's end. A missed day costs nothing.
- **Rule:** plan art for a month of ownable things before writing the reward code. Effects are the cheap ones. Never add a streak that punishes one missed day.

## Events
- **Failed:** boosts that switched themselves on. Nobody understood why. **Replaced by** the server *earning* the boost together in 75 to 90 s: shoot balloons, chase a thief. (played)
- **Rule:** every event answers in one glance what to do, how far we are, what we get. Never two big events at once.

## Bosses
- An own move per boss, chains of attacks at low health, a dizzy window with extra damage, a last stand. Everyone is brought in, nobody loses anything.
- Fairness is a test: a player who only walks and reacts half a second late can dodge everything.

## Help between players
Help must pay both, and never less for the one who finished. A friend on the server gives a flat +10%.

## Notifications and suggestions
- One line at the top, one at a time. Cards that open by themselves ask one shared gate first: not in a menu, the tutorial, an opening, a boss or while aiming.
- **A new button arrives when it is needed**, one at a time. An upgrade card shows only when something is affordable.
- Shop suggestions come when the item would have helped. None in the first 5 minutes, 8 minutes apart, 3 or 4 a visit, none after two closes, never anything random.

## Camera, controls, devices
- **Decide the camera before the first animation.** First and third person together cost double work on every pose.
- **Clicking a button beats "press E"** for shops and stations: it works the same on every device.
- Locked mouse: one key frees it, a click on the world locks it again.
- **The first build has the phone layout.** "Covers too much" came up late in every game.

## Cheating
The server checks movement loosely on purpose and puts a player back only after several bad looks in a row: better to miss a cheater than to punish lag.
