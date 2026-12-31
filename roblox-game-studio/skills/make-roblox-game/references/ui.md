# UI: the kit, the layout and the traps

The first code-built menus were rejected as ugly. This is what replaced them and passed.
Phone checks step by step: skill `phone-ui-qa`. File names are suggestions for yours.

**One trap first:** never set `AutomaticSize` on something whose children are sized in percent of it. The two chase each other and the panel collapses or explodes.

## 1. Start from the kit, not from zero
Write these first (or take them from your last game), then every screen is quick:

| File (`src/client/UI/`) | Gives |
| --- | --- |
| `Theme.luau` | every color, font and size. A new game changes this file only |
| `Ui.luau` | buttons (primary, gold, wood, danger, disabled, sky), price states, tiles, tabs, pills, bars, key hints, red dot, scroll, press spring |
| `Scale.luau` | one UIScale per screen edge, phone and narrow rules, stacking at the top |
| `Windows.luau` | one window at a time, title ribbon, red X, dark behind, confirm box |
| `Cursor.luau` | freeing the mouse in first person |
| `Quiet.luau` | "is this a good moment for a card that comes by itself?" |
| `Picture.luau` | item picture, or a turning 3D model until there is one |

## 2. The style that passed
Study five popular games of the genre first and write down what they share. It was:
- Thick dark outline on everything (3 px), corner radius 12, chunky white letters with an outline (`FredokaOne`; body `GothamBold`).
- Panel with a **title ribbon that breaks the top edge**, red X on the corner.
- Big item picture on a tile in its rarity or area color, price or state on a strip at the bottom of the tile.
- **Green means you can press this now.** Green = affordable, blue = owned, brown/gold = equipped, gray = not yet. Never a green button that does nothing.
- One theme from the game's world: a hunting game got dark wood, leather, brass, cream paper; a cafe got calm paper and coffee colors. Give each game its **own** identity: one sentence, four colors, two fonts, one panel shape. A special shop gets its own room (night purple, spotlights, gold), or it looks like one more list.
- Motion is small: press spring, count-up on money, a slight move on what is for sale.
- No hover tooltips: phones have no hover.
- Few words. Each ability is an icon and a number in a colored box, not a sentence.

## 3. Layout of the main screen
- Reference 1280x720, sizes in offsets, one `UIScale` per edge group, clamped 0.8 to 1.5 (`src/shared/UI/Format.luau`). Not one scale foreverything: each edge must stay on its edge.
- Left: menu buttons in two columns from the top (66 px, gap 8). Bottom left: running boosts in one row. Right: money, one next goal, one quest. Bottom center: bag and weapon. The middle stays empty.
- Sides +5% on computers. **Not on phones**, where it covers too much.
- On phones: three menu buttons plus "More"; all boosts behind one button with a count; goals and quest shortened.
- `ScreenInsets = CoreUISafeInsets`, so nothing sits under the notch or Roblox's own buttons.
- Smallest touch target 56 at scale 0.8 = 45 px.
- Sideways phone: keep **214 px on the right** free for the touch buttons (aim, fire, reload, crouch, jump). A Zoom button once sat above the top edge.
- `UIGridLayout` wrapped into an extra row on phones through rounding. A `UIListLayout` with fixed counts per row did not.

### Screen sizes
| Screen | State |
| --- | --- |
| Computer 1920x1080 | pictures checked, owner plays on it |
| Phone 375x812 and 812x375 | pictures checked. In upright Settings the slider labels were cut off, still open |
| TV / console | **never checked.** No TV size in the picture tool, nobody played with a controller. Add 1920x1080 with 5% safe edges and larger text before claiming console |

## 4. Windows, popups, stacking
Most UI bugs were two things on screen at once, or one thing that never left.
1. **One window at a time**, through one module. A confirm box sets the window aside and brings it back.
2. **Cards that come by themselves wait** until there is no menu, tutorial, hatch, boss or other card (`Quiet.now`). Queue them, drop stale ones.
3. **Every card has an X and a timer, and the timer starts first.** Confetti code once raised an error before the leave timer was set, and the card stayed forever. Measure with `os.clock()`, set up the exit, then decorate.
4. Everything at the top center goes through one stack (`Scale.takeTop`), or banners cover each other and window titles.
5. A near miss beside a button must not close the window. Buying keeps the shop open on the same tab and scroll place.
6. Ask before anything that loses something: deleting pets, skipping the tutorial, a reset. A double click once skipped the tutorial for good; ignore a second press for 0.7 s.
7. Skipping an animation with fast clicks must not also press the button that appears under the finger.
8. Offers: at most one per 8 minutes and 4 per visit; closed twice = not again this visit (`src/shared/Rules/Offers.luau`). At a moment that fits (bag full), at the side, never over play.

## 5. The shop
- Left: one large picture, name, 3 or 4 bars that show **now and after**. Right: tabs and tiles grouped by area. One big button with the price.
- Mark the next sensible buy ("NEXT"). It must skip what is no better than what they own, also compared with paid items. Ours once pushed a weak gun on owners of a better paid one.
- Bought items jump to a "Yours" group at the top.
- Paid items: large cards with the real models, what it does in a few words, "KEEP IT" / "ONE USE" / "10 MIN" tags. Odds shown before a random buy.
- A card that opens when you walk up to a stand beat a list in a tab.
- Sell where it hurts: the "bag full" card offers the trip. A permanent Sell button was clutter and was removed.

## 6. Mouse, keys, controller
- First person locks the mouse. One key frees it: Q or the wheel, with a hint on screen. Q also closes the window. A **click on the world** must lock it again, or shooting seems broken (a tester agent found that).
- The X button is `Modal = true`, so the mouse is free while a window is open.
- Shortcut keys per menu were built and removed again: nobody used them.
- Controller: use Roblox's virtual cursor. **Fact:** `StarterGui.VirtualCursorMode` is set in the place; game scripts may not even read it (error), so code reads an attribute we set beside it. View button opens, B closes, only real buttons are selectable.
- All controller work here is untested by a person.

## 7. Pictures that load
- One sheet for all menu symbols, preloaded by the loading screen (`src/first/Loading.client.luau`, tips on it are checked by a test to be true).
- Do not wait for `ImageLabel.IsLoaded` through a change signal: it sends none. Our stand-in badges stayed on top of loaded icons.
- No gray boxes, letters or emoji as a picture in anything the owner sees.

## 8. Seeing screens without Studio: `tools/ui/shots.py`
`python tools/ui/shots.py shop hud desktop phone` writes `art/preview/ui/<scene>_<screen>.png`.
- It runs the **real UI code** in Lune with stand-ins for Roblox (`preview.luau`), turns the tree into a web page that lays out like Roblox (`page.js`), and photographs it with headless Chrome. 64 scenes with made-up player data.
- It let workers fix menus while the owner was playing, and even found a crash (a helper called with nil).
- Name the scenes: without a name it draws everything, slowly. Never two runs at once. Needs Python with Pillow, Chrome, and Studio installed for the fonts.
- **Cannot show:** motion, 3D pictures, engine text rendering, touch, more than one ScreenGui. A good picture is not a playtest.
- Not in this plugin: have Claude write these three files early, with the scenes and sample data at the end of `preview.luau`. It was the biggest time saver.

Order for a new screen: scene with sample data, code, three pictures (computer, phone both ways), look, fix, show the owner, load.

## 9. Pointing at things in the world
Tutorial arrows took three rounds: invisible, then big and tilted, then flat on the ground. Paint direction **on the floor** and end it at the target. The red circle round a target was rejected.
