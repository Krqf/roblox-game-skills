# Playtesting, verification and phone UI

From the diving game. How to run a test: `multiplayer-playtesting`. Phone checks: `phone-ui-qa`.

## What counts as evidence
- Prove the place runs your branch's code before claiming anything.
- Every report ends with what was **not** covered. A fix made but not seen again is **Unverified**.
- Re-test in a fresh Play after a fix. Several fixes only proved out on the second play: a
  banner hid under the tutorial card, a card's Skip/Next text sat under a higher-ZIndex
  button, the achievement popup covered a window's X.
- "Looks the same" needs the same cameras before and after.
- Checks by calculation find what a playtest misses: raycasts along routes, a reach check for all 216 loot spots, rays for gaps in
  walls.
- Tune live, then code it: water color was tried on `Terrain.WaterColor` in Play (Storm 0.35,
  Blood 0.5), then written in code and checked again.

## Fake players find real bugs
Four agents in the roles speed runner, cheater, kid and quitter (2026-12-16) found:
- teleporting to the deepest loot and the buyer paid 29,450 coins in about 15 s;
- Mythic loot taken without holding the button;
- one find paying 139,100 coins in achievements;
- dying during an egg spin hid the death screen;
- stacked windows confusing a kid.

What held up: 288,000 flooded requests in 10 s, 30 purchases at once, double claims. Run the roles
against any new economy or purchase feature (eight roles: `make-roblox-game`, `references/iteration.md`).

## Phone layout traps
- **A desktop HUD covers Roblox's touch controls.** The side menu sat on the thumbstick zone and
  another bar ran under the jump button. Short screens get a one-button menu, and action
  buttons sit around the jump button.
- **Use fixed pixel sizes for touch buttons.** Sprint at 112 px covered Up; 80 × 46 fixed it.
- **`UIStroke` draws outside the frame**, so an 8 px gap between panels left about 1 px. Leave 16 px.
- **Top-center panels collide.** Stack them through one layout module and let glides
  re-aim, or a snap mid-glide is overwritten.
- **A button's label and icon must follow its ZIndex**, or the words vanish behind it.
- **Popups wait while a window or the tutorial card is open**, and never sit on a close X.
- **Check `TextFits` on the smallest phone** (Galaxy A06, 705 × 280): a 240 px hint overflowed a
  121–135 px bar.
- Rebinding keys on touch pauses controls for 8 s: hide it on touch.
- Roblox's chat covers HUD plaques near the top left; the player list and window scrims cover
  popups.
- Read button rectangles in the Device Simulator with `execute_luau` and check them against the jump
  button; keep the rule in pure `ScreenLayout` math with Lune tests for each phone size.

## Make every event visible
- Playtest muted, and treat any event you can't tell happened as a bug. An enemy's bite and
  a rescue teleport had no sign; the fix was one feedback module (shake, red flash, pop, a setting to
  switch shake off) and a notice when the game moves the player.
- Use hysteresis for state that flips at a boundary: bobbing at the surface flipped the underwater
  sound every half second.
- Don't give away a result early: the pet plaque showed the new pet's bonus while the egg reveal was
  still spinning.
- One window at a time.

## Colors and textures under water
- Rarity colors must read against water: Mythic (255, 64, 96) looked pink; (255, 40, 40) worked.
  The white Common outline barely shows on pale sand.
- Roblox's stock particle textures are not what their names say: `forcefield_glow` is tinted blue,
  `explosion01_core` goes blue-gray, `fire_sparks` is nearly black. `smoke_main` and `sparkles_main`
  are white and take color well.
