# Setup from zero

For someone who has Claude Code and nothing else. Do the parts marked **person** by asking; do the rest yourself. Versions are the ones that
worked in December 2026: check for newer ones, then pin them.

## 1. Programs
| Program | For | Needed |
| --- | --- | --- |
| Roblox Studio | the game | yes, **person** installs and signs in |
| Git and a GitHub account, `gh auth login` | copies of everything, private repo | yes, **person** signs in |
| Rokit (github.com/rojo-rbx/rokit) | installs the Roblox tools below | yes |
| Python 3 with Pillow | pictures, economy simulator | soon |
| Blender | own 3D models | when you make models |
| ffmpeg | trailer | at release |
| Google Chrome | pictures of menus outside Studio; Claude in Chrome for create.roblox.com | soon |

Smallest start: Studio only. Claude can build straight in Studio through the connection in part 2. Take files and Git as soon as the game is more than an evening.

## 2. Connect Claude to Studio (the Studio MCP server is built into Studio)
1. **Person:** open Studio, open Assistant, "...", **Manage MCP Servers**, switch on **Enable Studio as MCP server**.
2. **Person:** in Assistant Settings > MCP Servers, open **Quick connect** and switch on **Claude Code**. A green dot shows a connection.
   Not in the list? Install Claude Code, restart Studio. By hand on Windows, in PowerShell:
   `claude mcp add --scope user Roblox_Studio -- cmd.exe /c "%LOCALAPPDATA%\Roblox\mcp.bat"`. On a Mac:
   `claude mcp add --scope user Roblox_Studio -- /Applications/RobloxStudio.app/Contents/MacOS/StudioMCP`.
   Steps read 2026-12-30 at create.roblox.com/docs/studio/mcp; menus move, so read it again if they don't fit.
3. Start a new Claude session and ask it to list the open Studios.

Trap: that `mcp.bat` can point at an old Studio after an update. If the connection dies after an update, start the `StudioMCP.exe` in the newest folder under
`%LOCALAPPDATA%\Roblox\Versions`.

Permissions for uploads, Open Cloud and local folders are in Assistant's settings, MCP Permissions. The **person** switches them on: asset read and write for
uploads, plus the folder with your exports.

## 3. The project
```
my-game/
  CLAUDE.md               standing rules: what needs a yes, who presses Play, where things are
  rokit.toml  selene.toml  stylua.toml  default.project.json  .gitignore
  src/shared   src/server   src/client   src/first
  tests/unit   .lune/       tools/        docs/
```

`rokit.toml`
```toml
[tools]
rojo = "rojo-rbx/rojo@7.7.1"
luau-lsp = "JohnnyMorganz/luau-lsp@1.71.0"
stylua = "JohnnyMorganz/StyLua@2.7.0"
selene = "Kampfkarren/selene@0.33.0"
lune = "lune-org/lune@0.11.2"
```
`rokit install` asks once whether you trust each tool: the person answers. In Git Bash: `export PATH="$HOME/.rokit/bin:$PATH"`.

`selene.toml`
```toml
std = "roblox"
[lints]
shadowing = "allow"
```
`stylua.toml`
```toml
syntax = "Luau"
column_width = 120
line_endings = "Unix"
indent_type = "Tabs"
quote_style = "AutoPreferDouble"
```
`default.project.json`
```json
{
  "name": "My Game",
  "servePort": 34890,
  "globIgnorePaths": ["**/*.spec.luau", "**/*.md"],
  "tree": {
    "$className": "DataModel",
    "ReplicatedStorage": { "$ignoreUnknownInstances": true, "Shared": { "$path": "src/shared" } },
    "ReplicatedFirst": { "$ignoreUnknownInstances": true, "First": { "$path": "src/first" } },
    "ServerScriptService": { "$ignoreUnknownInstances": true, "Server": { "$path": "src/server" } },
    "StarterPlayer": {
      "$ignoreUnknownInstances": true,
      "StarterPlayerScripts": { "$ignoreUnknownInstances": true, "Client": { "$path": "src/client" } }
    }
  }
}
```
- `$ignoreUnknownInstances: true` on every service, or a sync deletes what was built in Studio.
- Give each project its own `servePort`. Two projects on one port once put one game's code into another game's place.

`.gitignore`: `build/`, `sourcemap.json`, `roblox.yml`, `.luau-lsp/`, `__pycache__/`, `*.blend1`, `*.rbxl.lock`.

## 4. One check command
Write `tools/check.sh` on day one and keep it green:
1. `rojo sourcemap default.project.json -o sourcemap.json`
2. `selene src`
3. `luau-lsp analyze --definitions=<types file> --sourcemap=sourcemap.json src 2>&1` (keep the `2>&1`: errors go to stderr, and without it everything looks clean)
4. `lune run test` (needs `.lune/test.luau` and `tests/harness.luau`: write them first, see the skill `test-generation`)

Types file: `https://raw.githubusercontent.com/JohnnyMorganz/luau-lsp/<version>/scripts/globalTypes.None.d.luau`, kept in `.luau-lsp/`.
Steps 2 to 4 can run at the same time. A check nobody reads is worse than none.

## 5. Getting code into Studio
Two ways, choose one per project:
- **Small game, one main file:** `rojo build -o build/MyGame.rbxl`, open that file. The whole place comes from Git, map included: save it from Studio as `map/Map.rbxm` and add
  `"Workspace": { "$ignoreUnknownInstances": true, "Map": { "$path": "map/Map.rbxm" } }` to `"tree"`. Keep
  **one** current file and move old ones to `old/`: with six numbered files nobody knows which one is meant.
- **Map built in Studio:** load only the scripts into the open place. See [studio-pipeline.md](studio-pipeline.md).

## 6. Modules worth writing first
| Module | Job |
| --- | --- |
| `Net` | the one list of remotes; each states its argument checks and rate |
| `Guard`, `RateLimiter` | the checks |
| `PlayerData`, `Profile`, `SessionLock` | saves, see `player-data-persistence` |
| `NetState` | sends only what changed to each client |
| `Theme`, `Ui`, `Scale`, `Windows` | the UI kit, see [ui.md](ui.md) |
| `DevMenu` | any area, any item, any event, reset, and a way back to own progress. Named testers only |
| `Purchases`, `RobuxService` | the one receipt handler, see [monetization.md](monetization.md) |
| `tests/harness` | small describe / it / expect for Lune |

Second game: copy these from your first one and change content, not machinery.

## 7. Before the first upload
The place must be **published once** (File > Publish to Roblox, private is fine), or uploads fail with PLACE_NOT_PUBLISHED. Decide first whether the game belongs
to the person or to a group: passes and products belong to the game's owner.
