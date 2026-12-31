# From files to the place: code, models, pictures, saving, publishing

The working path between Git and Roblox Studio, and every trap met on it. File names are suggestions for yours; [setup.md](setup.md) has the simple way for small games.
Generic Studio tool quirks also live in `lessons-learned` (`references/studio-mcp.md`). Studio changes often: trust the live tool list over this file.

## 1. Who owns what
| In Git | In the place |
| --- | --- |
| all code under `src/`, model scripts, data, install scripts | map, terrain, lighting, imported meshes, place settings |

- Managed code is never edited in Studio. The place is never the only copy of a decision: whatever builds it is a script in `tools/studio/`.
- The place file is not in Git. **Losing an unsaved place loses the installs**, so save after each load and note the commit in `docs/CurrentState.md`.
- `$ignoreUnknownInstances: true` on every service in `default.project.json`, or a sync deletes the map.

## 2. Code into Studio without live sync
Live `rojo serve` needs a click in the plugin and pushes half-finished work into a place someone is playing. We used pack and apply:
The scripts named here are **not in this plugin**: Claude writes them from this description when a project needs them. Until then: `rojo plugin install`, `rojo serve`, then
Connect in Studio's Rojo panel while nobody is playing.

1. Commit. `sh tools/check.sh` must be clean (it prints type errors, lint and tests).
2. `bash tools/dev/sync.sh <new name>` builds the **last commit** in its own worktree, runs every spec and puts two .rbxm files in the newest Studio's `content` folder.
3. Run your loader script through `execute_luau` (Edit) with the same name. Wanted answer: "DONE: every script in the place is this code".
4. Delete the two files. Ask for a save (section 7).

Why it is safe (`tools/studio/make_sync.py`, `sync_code.luau`): a checksum of every script now **and of every version it ever had in Git**. An old version is replaced; a script somebody edited in Studio
stops the load and is named. It also stops during a playtest and when code does not compile. Removed scripts go to `ServerStorage._RemovedCode`.

**Facts it rests on**
- `game:GetObjects("rbxasset://name.rbxm")` reads from `%LOCALAPPDATA%/Roblox/Versions/<newest>/content`. The file is **cached by name: use a new name every time**. A Studio update makes a new folder.
- This is how anything too long for one `execute_luau` call gets in. `tools/dev/mk_install.luau` packs a script; then `loadstring(module.Source)()`.
- Scripts in Studio may not fetch from localhost. The `upload_image` tool can: `python -m http.server` in the picture folder, about 20 pictures per call.

## 3. Install scripts (map, props, kits)
Every change to the place is a script with this shape:
- `APPLY = false` first: count and print, change nothing. Read the report. Then apply.
- Refuse while a playtest runs. Safe to run twice: replace only its own things (named or tagged).
- One undo step; old values kept in an attribute, with `undo = true` for bulk changes. Example: `tools/studio/opt_touch.luau`.
- An installer states the uploads it needs and checks them before building. Example: `daily_install.luau`; a spec compares its sizes with the model's json.
- `lune run place-check` (write it first) makes a read-only script that lists what the code expects from the place and what is missing. Run it after every install; "merged" does not mean "in the place".

Traps:
- `ChangeHistoryService:TryBeginRecording` returns nil inside `execute_luau`, because the tool already records. Accept nil. After a crash the old recording stays open until Studio restarts.
- `require` in Edit is cached: test a **clone** of the module, or you run the old code.
- **[fact]** Parts over 2,048 studs are cut to that size. Split long walls.
- `CollisionFidelity` set on a detached copy silently did nothing; set it on the part in the place.
- Edits made in Edit during a playtest are kept, but the running game does not show them.

## 4. Models up and in
1. Export GLB with an own file name per batch (up to about 20 MB went through).
2. Upload with `open_cloud_invoke` (assets endpoint), ask for the result until done, note the id in the repo by script.
3. `insert_asset` into `ServerStorage.ImportStaging`, then the install script moves pieces to where the code looks.

- The place must have been **published once**, or uploads fail with PLACE_NOT_PUBLISHED.
- Permissions (upload, folders, HTTP) are granted by the person in the MCP settings. Do not press them yourself.
- **Uploads are permanent.** Show the picture first. Whether to ask each time depends on the project's instruction file.
- An approval belongs to one `studio_id`. When Studio reopens, the id changes: list again, and expect to be asked again.
- `insert_asset` turns the model toward the camera (we got 20.2 degrees). Reset it with `PivotTo`, never trust the inserted angle.
- The importer merges bones and rigs with equal names. Unique names per rig.
- A model is right only when checked in the place: size, front to -Z, collision, anchored, picture shown.

## 5. Pictures and gray or white meshes
| What you see | Cause here | Do |
| --- | --- | --- |
| White or gray gun with a new skin | too many texture packs at once: server answers 429 or 502 | wait some minutes, install again, smaller batches |
| New picture stays gray all session | used within minutes of the upload; the failure is remembered | wait 5 minutes before first use; else upload again and rejoin |
| Old picture although a new one was uploaded | same bytes, or a stale raw file: the old id came back | check the file, change it, upload again |
| Rare colors flat only in the live game | "Allow Mesh / Image APIs" is off | the owner switches it on |
| Effect shows as white bars at first | picture not loaded | preload it |

- `ContentProvider:PreloadAsync` with raw ids reports failures that are none, and once blocked an installer for 300 s. Judge with your eyes, not with it.
- "No asset content representation found" right after SLIM is switched on is noise.
- Test one skin on one gun before installing thirty.

## 6. Screenshots from Studio
- `screen_capture` is black, old or times out when Studio is **minimized or fully covered**. Ask the person to leave the window visible. Do not retry ten times.
- Give `camera_position` and `look_at`. The first picture after a move is often stale: take two.
- "Target is not reachable": wait 20 to 30 s.
- **Put the camera back.** After a capture the camera was once left Scriptable and the owner could not move in their own Studio. Set `CameraType` to Custom at the end and read it back.
- It can leave GUIs out (always BillboardGuis and Edit previews). For menus use the picture tool ([ui.md](ui.md), section 8).
- In the Edit view during a playtest it fails.

## 7. Saving, publishing, testing
- **Save is not publish.** Friends see only what was published, and running servers keep the old version. Never send a play link without "publish first".
- `save_place` is refused during a playtest. Save only after checking the place still holds the last load: Studio may have been reopened from an older version.
- Publishing, making public, and turning on paid items are the owner's clicks. The publish window can release for real: read it to them.
- **[fact, seen here]** Team Test runs on a Roblox server where `IsStudio()` is false: it uses the **live** saves. It is easy to believe the opposite.
- Saves in Studio need "Enable Studio Access to API Services". Use a separate store name for Studio.
- To check a save, read the key. `ListKeys` lagged and looked empty.
- Unknown: whether invited early testers get the saved or the published version. Look it up before promising.

## 8. Playtest rules
1. Agree once who presses Play and write it down. Whatever the answer: never touch a window the owner is playing in, and stop what you started.
2. While they play: read the console and look at instances, change nothing.
3. They stop, you load, ask for the save, then name **three things** to try.
4. Keep the list "in the place, not seen in play". It grew to dozens of items here and hid which bug came from which change.
5. Read the console yourself after each test; do not ask the owner to copy errors.

## 9. Windows and shell
- Very long shell commands and heredocs get refused: write a file and run it.
- `export PATH="$HOME/.rokit/bin:$PATH"` before lune, rojo, stylua.
- `stylua` on a whole folder flips line endings of files you never touched: name the files.
- Send `2>&1` with luau-lsp, or errors are invisible and it looks clean.
- One worktree per worker that commits. Shared `build/` files get overwritten by the other one.
