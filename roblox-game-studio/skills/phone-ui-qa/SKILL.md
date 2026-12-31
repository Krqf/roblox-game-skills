---
name: phone-ui-qa
description: Checking that a Roblox game works on phones - screen against the thumbstick and touch buttons, text that fits, windows, touch-only controls, pictures of screens without Studio, the Device Simulator, and the phone playtest. Use after any UI or HUD change, before calling a feature done, and when someone says it "doesn't fit", "covers too much" or can't be done on mobile.
---
# Phone UI QA

Cheapest check first: layout math, then pictures, then the simulator, then a real phone. Building UI: `roblox-ui-development`.
Accepted phone layout and why: `make-roblox-game`, `references/ui.md`. More traps: `lessons-learned`, `references/playtesting-and-phones.md`.

## Sizes to check
| Screen | Pixels |
| --- | --- |
| upright | 375 x 812 |
| sideways | 812 x 375 |
| sideways, usable area, iPhone 17 Pro | 750 x 323 |
| sideways, usable area, Galaxy A06 (smallest real one) | 705 x 280 |
| worst case | 640 x 300 |

## 1. Rules to hold
- Nothing under the thumbstick (bottom left), the touch buttons (right side, about 214 px sideways) or Roblox's top buttons. The middle is empty.
- Touch target at least 45 px **after** scaling. Outlines (`UIStroke`) draw outside: leave 16 px between panels.
- At most three menu buttons plus "More"; running effects behind one button.
- No hover, no key hints on touch. Every action has a button.
- `UIListLayout` with fixed counts instead of `UIGridLayout` where one extra row would break the screen.
- Put positions in a pure module and test "nothing overlaps" for each size.

## 2. Pictures without Studio
With a picture tool in the project (how to build one: `make-roblox-game`, `references/ui.md`, section 8): draw the scene at both phone sizes, then **look at the picture**.
Check cut-off labels, wrapped rows, two cards on top of each other, a window title under a banner. It does not show touch or motion.

## 3. Device Simulator
- Load `rbx-device-simulator-lua` with the Studio tool `get_roblox_skill` (`rbx-*` skills come from Studio, not from this plugin). Write down its state, put it back at the end.
- `screen_capture` can leave GUIs out (always BillboardGuis and Edit previews): read `AbsolutePosition`, `AbsoluteSize` and `TextFits`.
- A gamepad plugged into the computer fakes gamepad input.

## 4. In play
Go through the real loop by touch alone: move, look while firing, aim, reload, sell, open and close every window, a card during a window, the tutorial. Bugs found here that no picture showed:
- a tap on the world moved the aim there for good (touch must aim at the middle);
- the zoom button was above the screen edge;
- moving targets were too hard by touch (fixed with a slower escape and light aim help; the strength still needs tuning).

## 5. Report
Which phone or size, which commit, seen as picture / simulator / real phone. List what you did not reach.
