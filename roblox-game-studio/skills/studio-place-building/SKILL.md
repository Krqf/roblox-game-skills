---
name: studio-place-building
description: Building or changing the world of a Roblox place with checked-in Luau scripts - map areas, terrain, walls and gates, stations, dressing, bulk changes - with a dry run, one undo step, and checks of the result. Use whenever a task changes Workspace, terrain or Lighting, or asks to "build", "add an area", "dress", "move" or "fix" something in the world, even for a one-line edit.
---
# Building the place

The place is not in Git, so the **script** that built it is what can be read, repeated and undone. Models come from Blender
(`blender-to-roblox-asset`), looks from `make-roblox-game` (`references/art-style.md`), loading and saving from
`references/studio-pipeline.md`.

## Before
- Edit mode only, and only when no playtest runs. In a Team Create every edit is live for everyone: say what will change.
- Look first, read-only: what is there, which names, tags and attributes the code needs.
- Plan the map as data (positions, sizes, paths) and draw it as a picture outside Studio. Correcting a picture is cheap.

## The script
- `local APPLY = false` first: it counts and prints, changes nothing, and says "ready" or lists the problems. Run it like that
  every time. Two exports once used the same part name; only the dry run showed it.
- One undo step (`ChangeHistoryService:TryBeginRecording`). Studio sometimes keeps an old recording open: handle nil.
- Replace only parts it owns, by name. Never empty a shared folder. Safe to run twice.
- Yield in big loops (about every 1,000 parts), or Studio freezes and the connection drops.
- Keep what the code relies on: tags, attributes, names, facing, pivot.
- Test it in Lune against a made-up place: right sizes, others' parts untouched, nothing changed on a dry run.

## After
1. Read back: counts, sizes, nothing floating or buried, every gate and station reachable.
2. Look from a player's eye height, not from above. Test pieces go far away in a folder with your own name; remove them.
3. Count parts and distinct meshes; far things must be allowed to stream out, and code must not expect them.
4. Write down what was built, by which script, and what nobody has looked at. The owner saves, or asks you to.
