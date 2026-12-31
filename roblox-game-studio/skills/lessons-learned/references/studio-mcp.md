# Studio MCP and Studio quirks

Each of these cost a session time. Tool names change between Studio versions, so trust the live tool list. From the diving
game unless marked.

## Camera, screenshots and what they leave out
- **The MCP resets `CurrentCamera.CameraType` to Custom after every `execute_luau`.** For a
  measurement, set Scriptable and sample inside the same call, setting the CFrame again each frame.
  In Play, captures work best from the follow camera.
- **`screen_capture` leaves out every BillboardGui** (they drew in
  Studio's window but not in the capture), **and UI that Edit-mode
  previews draw into CoreGui**. To check name plates, pins or a preview, read sizes,
  positions and `TextFits` back with `execute_luau`, or ask the developer for a screenshot of the
  Studio window.
- **Particles only show in a capture taken with no camera arguments**, from Studio's own camera,
  after the emitters have run a few seconds.
- **Rigs don't animate in Edit.** AnimationConstraint joints stay put; pose rigs with joint math or
  by hand for a picture.

## Input
- **A gamepad plugged into the dev PC leaks into every test.** It switches `PreferredInput` to
  Gamepad, draws its selection box on the touch thumbstick, and its left stick rests at about
  (1, 0.28), which walks the character away. Sink both sticks with a test-only high-priority
  `ContextActionService` binding (test code, never committed), and take touch readings right after a
  tap.
- **MCP mouse clicks sometimes miss buttons**. Keyboard selection plus Enter
  worked.
- To hold the character at a spot, anchor the root part on the client; it resets on Stop.

## Device Simulator (plugin API, `execute_luau` in Edit)
- The calls that exist: `GetDeviceListAsync`, `SetDeviceAsync`, `GetSimulatorStateAsync`,
  `StopSimulationAsync`. `GetAvailableDevicesAsync` does not exist. Ids look like `iphone_17_pro`,
  `samsung_galaxy_a06`.
- **Write down its state first and put it back after**: device, Edit/Play/Saved quality, graphics
  mode, toolbar open. The developer works in that Studio after you.
- Memory is "Not simulated" unless you set it; without it a run shows render cost, not what a 2–4 GB
  phone keeps loaded.

## Plugin toggles
- `list_plugin_actions` lists Studio's toggles with their state; `open_plugin` flips one. Mute is
  row "Mute" (Standalone / Feature / AppConfiguration / ToggleAudio). Read it back after.
- The Assistant cannot write `GameSettings.MasterVolume`; don't try other ways to silence a test.

## Writes that behave differently from what you'd expect
- **Game scripts can't write `Workspace.FallenPartsDestroyHeight`** ("lacking capability
  PluginOrOpenCloud"). The write killed both main scripts and nothing loaded. Set it as
  a saved place property; code only checks it.
- `CollisionFidelity` writes from `execute_luau` do work on parts in the place (1,564 read back as
  Hull). A test on a detached copy had said otherwise: test on the real instance, with undo.
- `ContentProvider:PreloadAsync` on mesh id strings reports Failure for every mesh. It means nothing.
- A Folder has no `GetBoundingBox`; compute bounds from the parts.
- A place moved from another file doesn't bring its Workspace settings. Check every Workspace setting after a move.

## Console noise you can ignore
The avatar asset warning, DataStore refusals in Studio, leaderboards retrying their
writes, engine ContentId warnings, and SLIM "No asset content representation found" lines right
after SLIM is switched on. Anything else at join is worth reading.

## Syncing code
- A forgotten `rojo serve` on an old branch once wiped about 78 of main's 103 scripts from the shared
  place for everyone. Guard it: Rojo's `blockedPlaceIds` refuses plain `rojo serve`, and
  one script that insists on a clean, current `main` does the sync.
- Another way without a server: a script that packs `src`, compares the place with the last version, and stops if somebody edited code in Studio
  (`make-roblox-game`, `references/studio-pipeline.md`).
- The Rojo widget can be driven by tools. Find Connect / Accept / Disconnect under
  `PluginGuiService["Rojo <version>"]` with `execute_luau` (center = `AbsolutePosition + AbsoluteSize/2`)
  and click with `user_mouse_input` and its `plugin_gui_id`. Before Accept, scroll the "Sync changes"
  list with `capture_plugin_gui` and look for red (removed) rows: only rows on screen are drawn.
- Then prove it: compare a checksum of each script in the place with the files. Missing or old means another checkout is being served;
  extra means someone edited code in Studio.
- Don't switch the sync checkout's branch while its server runs. A black map means someone left a
  lighting preview on; a vanished Rojo panel is only closed (Plugins tab).

## Running long scripts
- Long code does not belong in a tool call. Write a small script that runs a file in Edit through the MCP (not included here). Keep the
  committed script on dry run; copy it to scratch to apply.
- (Hunting game) The studio id changes each time the place is opened again: list the Studios first.
- Studio can close mid-test. Reopen, check its saved state, run again, and say whether the Device
  Simulator was put back. Don't relaunch Studio yourself without the developer's OK.
- Roblox's `mcp.bat` can point at an old Studio after an auto-update; use the newest
  `StudioMCP.exe`.
