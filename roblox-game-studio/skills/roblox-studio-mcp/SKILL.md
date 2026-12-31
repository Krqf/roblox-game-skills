---
name: roblox-studio-mcp
description: Using the Roblox Studio MCP tools safely - choosing the right Studio, reading the place, running Luau, loading code, screenshots, uploads, saving, and staying out of the owner's playtest. Use whenever a task looks at or changes a live Roblox Studio place, or when a Studio tool fails, times out or returns a black picture.
---
# Roblox Studio MCP

Code loading, installers, uploads, saving and publishing in detail: `make-roblox-game`, `references/studio-pipeline.md`.
More tool quirks: `lessons-learned`, `references/studio-mcp.md`. Building the map: `studio-place-building`.

## Start
1. `list_roblox_studios`, choose by **name**, ask if two fit. The `studio_id` changes when Studio reopens: list again after any "not found".
2. `get_studio_state`: editing or playing? If playing, only read.
3. Before engine code: `get_best_practices`, then the fitting built-in skill (`list_roblox_skills`). Trust the live tool list over any file.
4. No tools or an empty list: tell the person (Studio open, Assistant, Manage MCP Servers, enable) and go on with files. Never report Studio results you did not get.

## Reading
`search_game_tree`, `inspect_instance`, `script_read`, `script_grep`, `get_console_output`, `screen_capture`, `http_get` for docs. `execute_luau` returns the script's `return` value; default to snippets that change nothing.

## Changing
- Code that lives in Git: change the file and load it. Never edit it in Studio.
- Place content: a script with a dry run, an undo step, and "stop if a playtest runs".
- Check the project's instruction file for what is allowed without asking. If it is silent, ask before uploads and place changes. Always ask before spending, publishing, making public, or creating products.
- Agree once whether you may start Play and send input, and note the answer in the project. Never in a window the owner is playing in; always stop what you started.
- Permission windows are the person's to press.

## When it fails
| Symptom | Do |
| --- | --- |
| Black, old or timed-out screenshot | Studio is minimized or covered: ask to leave it visible. Take two after moving the camera |
| Owner cannot move the view | you left the camera Scriptable: set it to Custom, read it back |
| No GUI in the picture | normal: read positions or use pictures made outside Studio |
| "Target is not reachable" | wait 20 to 30 s |
| `TryBeginRecording` returns nil | normal inside the tool: accept nil |
| Old behavior after a change in Edit | `require` is cached: test a clone |
| Script too long | pack it as .rbxm in Studio's content folder, new name each time |
| `save_place` refused | a playtest runs |

## Finish
Read the console, look at what changed, say whether the place was **saved** and whether it was **published**. They are different, and players only see the second.
