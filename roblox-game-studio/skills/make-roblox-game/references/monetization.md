# Selling for Robux: what to sell, and how it is built

**No price here is proven by many sales.** They were compared with prices seen in similar games. **[fact]** = Roblox docs, day in brackets: check again. Creating the
items on create.roblox.com: `publish-roblox-game`.

## 1. Decide first (the owner)
- Power for money: fine, only looks, or a little? Write it down; it changes everything. In a player against player game sell only looks.
- Every price, and a yes before any item is created or switched on. "Create them" does not mean "sell them".
- Count the items. Ten good ones beat thirty. Ask before adding one more.
- Never sell what proves time played. Never push anything random at a player. No fake urgency.

## 2. What to sell, by kind of game
| Kind | Worked as a list (R$ from comparing games, untested) |
| --- | --- |
| Areas and upgrades | starter pack 99, 2x earnings 249, bigger bag 149, a strong tool that grows with the area 249 to 599, skip the opening 99, short boosts 19 to 49, extra slots |
| Collect | lucky boost, faster throws, 2x, auto, a gift to another player |
| Puzzle | hints in packs, season card, themes |
| Player against player | skins, effects, finishers, emotes: looks only |
| Merge and defense | 2x coins, stronger team, a starter pack, revive once |

Lessons:
- **A paid tool must grow with the player's furthest area**, or it is junk in two hours. Fit it as a ratio of the best free one, and simulate it at the start and at the end.
- **When two paid items are close, lower the more expensive one.**
- **Boost pages show before and after** side by side. A page with only the new odds confused people.
- 2x and 2x = 3x (add), never 4x (multiply).
- **Paid items must look like the best things in the game.** Ordinary models in the shop sold the idea that there is nothing special.
- Bought time stops during boss fights and loading.
- A gift to another player is its own product, not a trick with a pass.
- Shapes of famous products get changed *before* anyone has paid.
- Read each shop line as a stranger. Promise nothing the item doesn't do.

## 3. The shop itself
- Item page before every purchase: big moving picture, what it does, limits, odds in numbers if random, price.
- One-press buying where the need is; Roblox's own prompt is always the last step.
- Suggestions: none in the first 5 minutes, 8 minutes apart, 3 or 4 a visit, stop after two closes, never random items.
- Owned paid things survive prestige and stand on their own shelf.
- Price text comes from `GetProductInfoAsync`, never typed. That is also needed for regional prices and price tests.

## 4. Roblox rules met on the way
- **Paid random items [fact, 2026-12-30]** include anything random bought with a currency that Robux can buy, and also luck boosts. Show every outcome with its number chance, adding to 100%,
  before buying, updated when luck changes it. An "(i)" without a word is not enough.
- `PolicyService:GetPolicyInfoForPlayerAsync`: `ArePaidRandomItemsRestricted` true **or a failed call** = do not offer. Test with the Player Emulator set to a restricted country.
- Declare them in the content questionnaire.
- Not allowed: countdowns that restart, a "sale" that never ends, pressure words such as "LAST CHANCE".
- Items cannot be deleted. Create them off sale and with final names.
- **Selling another game's passes stopped working on 2026-05-30 [fact].**
- Items of a new game are enrolled in **Managed pricing** by default **[fact, 2026-12-30]**: Roblox tests prices and lowers them in some regions. The owner decides, in Monetization > Managed Pricing.
- Subscriptions, private servers and rewarded ads must each be switched on in the dashboard. Rewarded video ads need a public game with about 2,000 visitors a month
  and an ID check **[fact, 2026-12-30]**: not part of a release.

## 5. How buying is built (copy the shape)
| Module | Job |
| --- | --- |
| `Config/RobuxShop` | every item: key, id, order, picture, text. Id 0 = hidden on live servers, free in Studio |
| `Rules/Purchases` | pure receipt logic with tests |
| `RobuxService` | the only `ProcessReceipt`, passes, prices, prompts |
| `RobuxItems` | what each key gives |

1. **One `ProcessReceipt` for the whole game.**
2. Item and receipt note go into the save in one step with no yield between. A receipt already noted gives nothing again. Keep the last 500.
3. `PurchaseGranted` only after the save is really stored. Otherwise "not yet": Roblox asks again.
4. Wait for the profile when a receipt comes in during join.
5. An item can be bought only if it has an id, a handler, its model exists, Roblox says it is for sale and, if random, policy says yes.
6. A pass once seen is written to the save. A slow ownership check never takes one away.
7. **The game's owner counts as owner of all its own passes.** Leave the maker out when testing "does not own it", or test with a second account.
8. Leave Roblox's free trials for passes off, or handle them: ownership calls can count a trial as owned.
9. Paid things live outside the part of the save that prestige or a reset clears.
10. In Studio everything shows "TEST (free)". An agent never presses a real Buy button.

Render every shop state (unowned, owned, not ready, restricted) before switching on: one list crashed as soon as an unowned paid item was on sale.

## 6. Switching on
One item at a time, each with the owner's yes: put it on sale, then a person buys it on the live private build (a product: the owner; a pass: a second account with access), check item, save after rejoin, and receipt note.
Start with a starter pack and one comfort item.
