# Economy: scale it from playtime, then prove it with simulated players

The example throughout is one game (hunt, fill a bag, sell, buy guns/bags/eggs, pay a gate, 10 areas in one line, prestige).
File names are suggestions for yours.

Almost every number below was **simulated, not measured on real players**. People played the first areas and found them good
(area 3 after 20-30 minutes). Areas 5-10 had not been played through by a person.

## 1. The rules (change them for your game, but choose)

- Tie the economy to playtime. Decide minutes first, prices second.
- Early areas are fast, late ones long; prestige and luck shorten them.
- Always something in sight: never a long stretch with no tool, bag, egg, quest or gate near.
- A top-rarity pet from area 1 may carry a player through the next area, then falls behind.
- Do not weaken what a player owns. Newer pets are stronger; old ones keep their number.
- One full bag in a new area pays for its cheap egg.
- Prestige rewards are things other players can see, not only multipliers.
- Paid advantage: see `monetization.md`.

## 2. Targets that were accepted (copy these as a first draft)

| What | Value |
| --- | --- |
| Minutes in area 1..9 | 7, 12, 20, 32, 52, 85, 135, 215, 345 (about x1.6 each) |
| First prestige run | 38 min; each later run x1.07 |
| Wait between rewards, 9 of 10 waits under | 2 min in area 1, rising to 9 in area 10 |
| Longest wait allowed | 5 min in area 1, rising to 20 |
| Share of an area's income that is its gate | 50% |
| Expensive egg | 4 full bags on arrival |

Anchor on the part somebody has played and called fine (here area 1), then grow from it.
The committed simulation gives 7.8 / 11 / 22 / 31 / 56 / 79 / 158 / 186 / 304 min, area 10 at about 14 h and
the last prestige (25) at about 37 h. A re-run moves single areas by up to 20% or so: do not chase that.

Known gap, not fixed: areas 7-9 have 30-50 minute stretches with no new gun, bag or gate.

## 3. How the numbers scale

| Thing | Rule | Why |
| --- | --- | --- |
| Base income per catch | x2 per area | the rest of the growth comes from pets |
| Pet coin boost | x3 per area; an area's expensive egg x2 its cheap one | new eggs matter without fading old pets |
| Area 1 boosts, common to top | +40, 80, 160, 300, 550, 1600% | |
| Cheap egg odds | 34/26 common, 26 green, 11 blue, 3 purple | |
| Expensive egg odds | 44 green, 34 blue, 16 purple, 5.5 legendary, 0.5 mythic | never a common |
| Gates | 15K, 400K, 6.5M, 70M, 2.25B, 40B, 600B, 10T, 175T | solved from minutes, not chosen |
| Bag | 4% of the area's minutes | |
| Guns, 4 in an area | 4.5, 7.5, 11, 15% of the area's minutes | the last one was 19-20% and too expensive |
| Prestige | coins +50% a level, prestige currency +15% | resets coins, guns, bags, gates; keeps pets, records, paid things |
| Rare variants | 1 in 14 (x2) to 1 in 7,000 (x215) | |
| Size 0.5-10x | pay size^1.6, health ^1.1, weight ^2 | a giant is a jackpot, but fills the bag |

- Keep every price an exact whole number below 2^53. A first solve gave 75 quadrillion; slower income
  growth fixed it. A test holds this.
- Sort a shop by a `tier` field, never by save index. Saves store the index, so it must not move.
- Equal price = equal earnings. Fit weapon damage with a bench (coins per minute including misses, reloads,
  overkill, trips), not by damage per second. `tools/sim/gun_bench.py --fit`.
- An area's best gun must still earn 90-95% of the next area's first gun, or arriving feels like a loss
  (it was 60-78%).

## 4. The tools and their order

```
targets.py + content*.py   what you decide: minutes, odds, names, shares
solve.py                   plays many players, moves prices until minutes match -> fitted.json (about 5 min)
build_design.py            -> data/design.json (the one source of numbers)
gun_bench.py --fit, then build_design.py again
tools/gen_config.py        -> src/shared/Config (generated, never edited by hand)
gun_bench.py --save        -> gun_rates.json
economy_sim.py --save --players 24 --hours 100 --workers 5   -> pacing.json (about 8 min)
write_notes.py             tables in the notes
```

- `solve.py` is a damped loop: price x (target / measured)^0.7, 14 steps, 20 players a step.
- `tests/unit/Economy.spec.luau` fails if gates or prestige prices changed and the sim was not run
  again. Copy that idea: a stale simulation is worse than none.
- `tools/sim/player_model.py` is the player: finds, skips, spooks, misses, reloads, gets knocked down, fills
  the bag, sells, then buys whatever gets it to the gate soonest.
- Side studies worth copying: `styles.py` (when people prestige), `pet_slots.py`, `gifts.py`,
  `fit_paid_gun.py` (paid gun as a ratio of the best free one), `camo_sim.py`.

**Player types.** Run them all; the typical one hides problems.

| Type | Found here |
| --- | --- |
| typical, good, casual (slow, 38% misses) | the spread to design for |
| lucky: top pet from the first eggs | the original economy broke here |
| unlucky: most purple+ rolls become blue | must still progress |
| habit: buys the most expensive gun, spends a third of the purse on eggs | 2-3x slower; **not fixed**; the shop should show what a purchase earns |
| no pets | area 2 takes 83 min, area 3 401: pets are not optional, so teach them |
| prestige never / when handy / at once | area 10 at 34 / 15 / 16 h; both prestige styles are fine |

**What the simulator does not know:** other players, server boosts, bosses, breaks, wandering. The seconds
to find an animal and the aim numbers are guesses. In the first real playtest measure catches and
selling trips per minute, put them in, and solve again.

## 5. Mistakes, and what replaced them

| Mistake | What happened | Now |
| --- | --- | --- |
| Pets too strong | One mythic from an 8K egg carried a player through four areas; areas 1-6 took 4-11 min each, first prestige at 16.7 min | minutes first; pets x3 per area |
| Fading old pets (lost 2/3, then 4/5 per area) | felt like being robbed | full boost everywhere |
| Expensive last gun of an area | 19-20% of the area's time for something soon replaced | 15%, and it carries into the next area |
| More expensive guns that were worse | ten of them, found only by the bench | price, tier and earnings climb together (test) |
| Gifts not scaled to the area | a fixed small gift is worthless later; an uncapped one skips areas. The first cap (the next gate) was too tight | worth N average catches of the player's furthest area, at most half the gate three areas ahead |
| Gifts are not free | they bring area 10 about 27% sooner | simulate with `--gifts` before adding a reward |
| Stacked rare boost with no limit | up to x121 | each tier adds less; ceiling x3.5 |
| Fixed-strength paid pet | +2.6M% made areas 1-6 trivial (area 8 in 81 min) | grows with the area (about 199 min) |
| Quests that need a place the player left or cannot reach | stranded | any animal outside the furthest area counts; no gate quests past area 4 |
| First bag on arrival paid for the gate and both eggs | nothing to work for | egg = one bag, expensive egg = four |
| First prestige at 51 min | too far for a first session | about 35-39 min |
| Area 4 at 47 min | | gate 80M to 70M |
| Cosmetic crates for coins | a tester could never afford one | about 8x cheaper |
| Two pet abilities did nothing | 38% of ability rolls were wasted | a second agent checked every effect in code |
| Pet store full in under 3 hours | | bulk delete and auto delete |
| Extra pet slots | 4th -14% time, 5th -25%, 10th -30 to 40% | sold as passes knowingly |
| Prestige "head start" (begin at area N) | 37.1 h against 35.6 h: no real effect | rewards became things to show |

Two process mistakes:
- A background simulation that was "stopped" kept running and overwrote `pacing.json` with old prices.
  Kill it by process id with its children, and check the prices written in the file.
- **Have a second agent model the economy from the design file alone**, without seeing the first model.
  It matched 1,715 formula values, differed 25-30% on times, and found most of the table above.

Tuning by feedback: people speak in feel ("push it up slightly"). Change one target, solve again, and answer in
minutes ("area 3 now takes 22 minutes, before 19"), not in prices.

## 6. A new game's economy in about an hour of work

1. Write the loop in one line, and the three or four things money buys. Name the reset and what survives it.
2. Write (or take from your last game) the solver, the player types and the report. Describe this game's action in `player_model.py`:
   seconds to find, chance to fail, pay, capacity, trip to sell.
3. Agree on the minutes per area and the first-reset time with the owner, as a short table. Nothing else.
4. Set shares: gate half, first cheap random item one full load, expensive one four, tools 5-15%.
5. Solve, then run every player type. Look at the lucky one, the habit one and the longest wait first.
6. Script the first five minutes exactly. Here the first catch pays 800 = the first gun, the next quests pay the first bag
   and the first egg, and the player ends on 0 coins with each menu used once.
7. Add gifts, dailies and paid boosts **last**, each simulated against the same table.
8. Put pacing.json and the target table under a test. Then play the first 30 minutes for real and correct
   the guesses before tuning anything late.

What to change for a new game: the action model, the content lists, the rarity table. What to keep: time first,
one source file for numbers, player types, the stale-simulation test.
