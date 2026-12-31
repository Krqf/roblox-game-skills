# Economy and saving: extra lessons from the diving game

The main text is `make-roblox-game` (`references/economy.md`, `references/monetization.md`) and the skill
`player-data-persistence`. Only what those do not say is here. All numbers: diving game, simulated unless marked.

## Pacing
- **Speed is income.** Each cut in swim speed needed more loot value; +25% loot kept the same 30 minutes.
- **Pick a level gate from the spread.** A gate at level 17 was chosen because 99% of 2,000 simulated free players already have it when
  they can pay, so nobody waits.
- **Early levels come from things players already do.** Level 2 with the first find, level 5 at about 3 minutes.
- **A new system starts old players fairly.** They got XP for what they had done, never below the gear they owned.
- **Rewards on top of a lucky find stack.** One top-rarity find paid 139,100 coins in achievements at once.
- **Scaling both sides cancels out.** An enemy that takes half of max health makes health levels useless; use a fixed number.

## Holes that were closed
- Teleporting must cost what the way costs.
- A held pickup is timed on the server, and the cooldown starts only after a real trip.
- Leaving and joining again must not roll the loot again.

## Buying
- A pass bought in the first seconds after joining was taken away by the slower ownership check from the join. Merge ownership, never overwrite.
- An id of 0 that hides an item on live servers and makes it free in Studio lets the shop merge before its products exist.
- Studio testers who get everything for free never see a real start. Have a switch to turn that off.

## Saving
- A write that Roblox declined was counted as saved.
- An outdated server kept a save locked.
- Purchases that arrive while the save loads must wait.
