---
name: robux-monetization
description: Adding or changing anything bought with Robux in a Roblox game - developer products, game passes, paid eggs and crates, timed boosts, paid gear, extra slots - with one receipt handler, grants that survive a rejoin, odds and region checks for paid random items, and items that stay hidden until they work. Use for any MarketplaceService prompt, Robux price, receipt bug, pass ownership check, or a request like "let players buy X with Robux".
---
# Robux items

What to sell and for how much: `make-roblox-game`, `references/monetization.md`. This is how to
build it safely. A lost purchase costs trust; a doubled one breaks the economy. Creating the items on
create.roblox.com: `publish-roblox-game`.

## Rules
- **One `ProcessReceipt`.** Roblox allows one per game. A new product is a new grant in it, never a second handler.
- **Grant once, saved first.** Return `PurchaseGranted` only when the grant is stored. The same receipt again grants
  nothing. A purchase that arrives while the save is loading waits.
- **Passes:** ownership comes from the check on join and from the prompt closing. Merge the two, never overwrite: a slow
  join check once took away a pass bought seconds earlier.
- **No id, no button.** An item without its Roblox id, or not yet on sale, is not shown to live players.
- **Build it to work before selling it.** Shop buttons that did nothing cost several rounds.
  Finish what the item does, let the owner try it through the dev menu, then switch it on.
- **Creating a product or putting one on sale needs the owner's yes each time**, with name, type, price and picture. Record
  the ids in one config file.
- **Paid random items:** `PolicyService` per player (`ArePaidRandomItemsRestricted`), odds in percent before buying, and the
  same for soft money that Robux can buy. The questionnaire must say they exist. Read `get_best_practices` ("Paid random
  items") for the rules of today.
- **Paid advantage is the owner's choice**; breaking the pace of the whole game never is. Simulate the strongest paid item at
  the start and at the end (`economy-tuning`).
- **Never press Buy or confirm in a purchase prompt.** The owner tests that.

## Order of work
1. Table of items: what it does, price, once or many times, what it does to the pace. The owner picks.
2. Config entry, grant, screen, tests: a grant, the same receipt twice, bought during the join check, player leaves
   mid-purchase, restricted region, full inventory.
3. The owner tries the effect through the dev menu.
4. With their yes: create the item off sale, fill in the id, put it on sale while the game is still private, one real test purchase by a
   person. One item at a time.
5. Say what was not tested: the real prompt, other regions, live receipts.
