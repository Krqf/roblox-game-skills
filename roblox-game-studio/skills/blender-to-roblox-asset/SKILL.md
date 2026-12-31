---
name: blender-to-roblox-asset
description: The route from an idea to a 3D model players see in Roblox - a Blender script, renders to judge it, export, upload, an install script, and checks in the place. Use for any new or changed prop, tool, weapon, creature, pet, building or kit piece, or when a model comes in white, gray, turned, the wrong size, in pieces, or does not load.
---
# Blender to Roblox

Style, budgets, palette and rig rules: `make-roblox-game`, `references/art-style.md`. Upload and import traps in full:
`references/studio-pipeline.md` there. Rules about ids, licenses and asking: `asset-management`.

## 1. Before modeling
- Look for an existing model or kit piece first.
- Style benchmark: put every new model beside the first approved one.
- A real object: collect photos, write down every part's name, measure the outline. Never model it from a description.
- Write the contract: size in studs, where the origin is, which pieces move, which points code needs.

## 2. Model as a script
- One script per model or set in the project's Blender folder. The script is the asset; the .blend is a copy.
- 1 unit = 1 stud, front to Blender -Y (Roblox -Z), origin on the ground or where the hand holds it. Normals outward.
- One mesh, one tiny palette picture through UVs. (Vertex colors also work; then the part must be white in Studio.)
- Prefer a **background Blender** (`blender -b --factory-startup --python-exit-code 1 --python script.py -- args`), absolute paths. The MCP safe mode blocks `os`, `open`, classes and
  functions as arguments, and workers sharing one open Blender break each other's work.

## 3. Judge it
- Render side, three-quarter, front and rear. Lay the side render over the photo for real objects. Three rounds is normal.
- Render rigs in several poses; look for stretched or left-behind pieces and feet below the ground.
- One sheet with everything at the same scale. **Show it to the owner now**: uploads are permanent.

## 4. Export and upload
- GLB or FBX with unique object, bone and file names (the importer merges equal ones). Bones without weight vanish.
- FBX: Apply Scalings = FBX Unit Scale. GLB: `use_active_scene` and `use_active_collection`, or other scenes come along. Check the size after import; scale has differed by format.
- The place must have been published once. The person grants upload permission in Studio.
- Upload under the account or group that owns the experience. Otherwise grant the experience Use on the model **and every mesh and picture in it**.
- Ids go into config by script, with source and date in the asset register.

## 5. Install
- `insert_asset` to a staging folder in ServerStorage, then an install script: dry run first, replaces only its own things, one undo step.
- Reset the angle with `PivotTo` (insert turns models to the camera). Set collision, anchoring and size on the part **in the place**.
- "Merged" is not "installed": run the place check.

## 6. Check in the place
- Size beside a player, facing, color in the game's own light, collision, first and third person if it is held.
- White or gray: texture limits or a picture used too soon after upload. Wait, then install again.
- Report what was seen in Blender, in Edit and in play as three different things.
