---
name: economy-tuning
description: Setting or changing how fast players earn and progress in any Roblox game - prices, income, gates, XP, drop odds, pet and boost strength, prestige, gifts, daily rewards, walk speed. Use whenever such a number changes, when a new game needs its first economy, or when someone says it feels too slow, too grindy or too easy.
---
# Economy tuning

A number changed by feel breaks pacing somewhere else. Decide in minutes of play, let a simulator find the
prices, and write down the result. Method, targets, mistakes and a one-hour setup for a new game:
`make-roblox-game` (`references/economy.md`). Read it before a first economy or a big change.

## Workflow
1. **Find the source of the numbers.** If the config is generated, change the source file and generate again.
2. **Baseline.** Run the simulator before you touch anything and keep the output. No simulator? Build a small one
   first; the reference describes how to build one.
3. **Change numbers, not logic**, unless the rule is wrong. Then change the pure rule and its test first.
4. **Simulate again**, with more than the typical player: lucky, unlucky, slow, spends badly, never resets.
5. **Report in player words**: "area 3 takes 22 minutes, before 19; longest wait 4 minutes". The owner picks.
6. **Test and note.** A test should fail when prices changed and the simulation was not run again.

## Check what the change touches
- **Gates:** choose from the spread of simulated players, not the average.
- **Stacking:** pets, boosts, events, friends, gifts. Give every multiplier a ceiling and say whether it adds or multiplies.
- **Speed and capacity** are income. A faster walk or a bigger bag needs a price or goal change.
- **Robux:** what does the strongest paid item skip, and does it still help ten hours later?
- **Free rewards** shorten the game too: simulate gifts and dailies.
- **Old saves:** nobody should end up below what they already own.
- **Stats that scale both sides** cancel out (more health, damage as a share of health).

Simulated is not measured. Say which one a number is, and replace the simulator's guesses after the first real playtest.
