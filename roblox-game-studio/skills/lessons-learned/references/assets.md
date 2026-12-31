# Assets, Blender, uploads and permissions

Making models: `make-roblox-game` (`references/art-style.md`) and `blender-to-roblox-asset`. These are the traps. Diving game unless marked.

## Ownership
- **The place's owner and the uploader should be the same account.** Otherwise `InsertService:LoadAsset` refuses ("Requester does not have permission for
  Asset"). Either insert as the uploader with the MCP's `insert_asset`, or grant the experience Use on the asset.
- **Grant Use on the model and on every mesh inside it.** One kit needed 56 grants.
- **Not proven:** that another account's meshes load for players on a live server.
- **Icons and thumbnails must be uploaded by the experience's owner.**
- Open Cloud would not upload from a place that was never published; File > Import 3D did.
- (Hunting game) Never upload a file again while the first upload is still waiting: you get two assets. Write the id down at once.

## The right way round
- FBX arrives at 1 Blender unit = 1 stud. GLB arrives at 1 m = 1 stud, not anchored, at a random turn.
- If the front does not look to -Z after import, turn it by half (`CFrame.Angles(0, math.pi, 0)`). Set `PrimaryPart.PivotOffset`; `WorldPivot` alone did not hold.
- Parts must be white, or baked vertex colors do not show.
- Name meshes by item and material, and let the install script set materials. It skips and reports what fails to load.
- Mirrored CFrames turn parts inside out: build the frame again with `CFrame.lookAt`.
- GLB export: use the active scene and collection only, or Blender exports its other scenes too.

## Blender
- The MCP works only while Blender's window is open, and it is one shared window. For several agents use background Blender with a script each.
- Every model is a script in Git, never a `.blend` file.
- If the desktop app sees its own copy of AppData, install add-ons from a normal terminal, and export outside AppData to a folder that Studio's MCP may read.
- Smart App Control can block unsigned Python; a python.org environment worked.

## Paid generation and moderation
- Mesh, image and video generators cost credits. Ask first, every time. One free plan spent 30-40 credits and gave no file.
- Moderation refuses harmless things (a pirate flag, an "instant camera"). Describe the shape, never a brand or a known figure.

## Sound
- Licensed partner tracks on the Creator Store need no upload. The owner approves each.
- Free models can hide `require(<id>)`: read every script inside.
