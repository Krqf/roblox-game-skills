---
name: roblox-ui-development
description: Building or changing Roblox user interfaces - HUD, menus, shop, popups, scaling across computer, phone and console, mouse, touch and gamepad input, UI driven by server data. Use for any screen or menu task, when the UI "looks terrible" or cluttered, or when a card sticks, overlaps or steals the mouse.
---
# Roblox UI development

Style, layout, sizes, popup rules and how to build the kit: `make-roblox-game`, `references/ui.md`. **Read it before drawing anything.** Phones: `phone-ui-qa`. Page art: `thumbnails-and-ui-art`.

## Steps
1. **Look first.** What does the project have (theme, kit, window manager)? Reuse it. A new project: write the kit first (`references/ui.md`, section 1), do not start with bare Frames.
2. **State the one thing the screen is for** and the one button that does it. Cut words until it still works.
3. **Sample-data scene** for the picture tool, then the code, then three pictures (computer, phone both ways). Look, fix, show the owner.
4. **Data flow:** the server sends state, UI draws it, clicks send intent. UI never decides a price or a reward. A shown price comes from the same config the server uses.
5. **Input:** mouse, touch and gamepad each get a way in and out. First person: opening a window frees the mouse, closing gives it back.
6. Check in Studio or in play what a picture cannot show, or say it was not done.

## Rules
- Code-built UI in Git beats Studio-built UI when agents do the work: it can be reviewed, tested and photographed.
- One module opens windows; one at a time. Cards that come by themselves wait for a quiet moment.
- Any popup: exit timer and X are set up **before** decoration and sound. An error in confetti must not trap the player.
- Redraw only what changed. Rebuilding a long list at each state update made menus lag.
- `ScreenInsets = CoreUISafeInsets`; one `UIScale` per screen edge; offsets on a reference size.
- Item pictures of the real thing, loaded early in one sheet. No gray stand-ins.
- Never overwrite a UI that a person built in Studio; ask which one is the source.

## Done when
Pictures at all sizes were looked at, no label is cut off, the console is clean, checks pass, and the report says what nobody has tried yet (often controller and TV).
