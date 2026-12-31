# Performance: what was measured in the diving game

Measured 2026-12-16 to 12-19 in Studio on one PC, never on a real phone. Workflow: `roblox-performance`. The numbers are that
map's; take the method and the order of size.

## How to measure so the numbers mean something
- **One spot, one camera.** Pin the character (anchor the root part on the client), set the camera
  to Scriptable in the same `execute_luau` call that samples, and set its CFrame again every frame
  while sampling. The MCP puts the camera back to Custom after each call.
- **Let streaming settle.** Wait about 15 s after moving before you sample, then average over 4 s
  of frames. Settle again for 1.5 s after each toggle.
- **Several rounds, report the spread.** Two 3 s rounds drifted 6.69 → 7.61 ms of
  render CPU with nothing changed. That is bigger than most single fixes. If the effect is smaller
  than the drift, say "could not tell apart".
- **Look at `Stats.RenderCPUFrameTime` and `Stats.RenderGPUFrameTime`.** The dev PC is capped at
  60 fps (16.7 ms frames), so frame time and FPS barely move.
- **Count what is on the client.** Parts, MeshParts, lights and emitters under `Workspace`, plus
  `Stats.InstanceCount` and the stream regions, before and after.
- **Studio's memory figure (about 6.6 GB) is Studio's.** It says nothing about a phone. The Device
  Simulator's memory limit is "Not simulated" unless you turn it on.
- **A/B on the client before you cut anything.** In Play, switch the candidates off on the client
  only (`Enabled = false`, `Emitter:Clear()`) and compare. Nothing persists after Stop, so it is
  safe, and it tells you whether a cut is worth what it costs the look.

## What turned out expensive
- **Streaming radius.** At 1,024 studs (LowMemory) the client held 38,775 parts and 507 lights at
  the spawn. At 512 (Opportunistic) it held 9,451 and 126. Render CPU 7.74 → 5.71 ms, render GPU
  4.14 → 0.89 ms. Nothing visible was lost: under water shapes fade out by 400–600 studs anyway, and
  everything above water past 512 studs was already in SLIM models.
- **Many small shadow casters.** 5,192 parts under 2 studs had `CastShadow` on. Switch it off for small parts.

## What turned out cheap
- **PointLights without shadows.** With all 144 nearby lights switched off, render CPU fell 6.33 →
  6.26 ms. They could stay.
- **Particles at normal rates.** The waterfall (Spray 140 a second plus Mist 30) cost about 0.13 ms.
  Players who need it can switch particles off in Settings, which covers map emitters too.

## Streaming and SLIM behavior
- **Opportunistic streams out slowly.** A run right after shrinking the radius still held content
  from far away. Rejoin before measuring an "after".
- **SLIM is built in the cloud after the first play.** Right after switching `LevelOfDetail` on,
  joins log "No asset content representation found while do_not_fallback_to_baseline is set to
  true": 256, then 91, then 80 on three joins a minute apart. Expect it; rejoin after 1–2 minutes.
- **SLIM needs a model big enough to matter.** The script picked only static models with 20 or
  more parts and 20 or more studs across, with no gameplay tags. Small houses did not qualify.
- **Far away costs nothing on the client.** A second world 13,000 studs off with 45,556 objects never streamed in.

## Writing changes from `execute_luau`
- `CollisionFidelity` writes **do** take effect in the shared place (1,564 changed, all read back
  as Hull). An earlier test on a detached copy had suggested they do not.
- Use dry / apply / undo with tags and keep old
  Workspace values in attributes. Skip anything inside gameplay-tagged
  instances and folders.
