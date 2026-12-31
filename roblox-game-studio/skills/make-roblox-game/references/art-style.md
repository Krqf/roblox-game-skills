# Art style: faceted low-poly, made by script

How models, skins and icons were made with scripts, and what to do from the first hour next time. One style that worked, not the only one: change it to the
owner's taste, but settle it in the same order. File names are suggestions for yours. **[fact]** = Roblox or Blender, **[taste]** = one maker's choice.

## 1. Settle the look with one model first
1. Take one reference picture from the owner. Build **one** creature and **one** prop to it. Show them. Only then make the rest.
   Here a deer did that job; its first version was "too smooth and thin". The fix was the whole style: fewer, visible facets,
   fatter body, bigger head, eyes and ears, shorter legs.
2. Every later brief says "put your render beside the deer". Workers drift apart without one named benchmark.
3. After each batch, render **one line-up sheet of everything**. Wrong size and odd detail level show only side by side.

### Shape rules that held
- Chunky masses, flat color regions, big glossy eyes, two or three markings that name the species. It must read as a silhouette.
- Faceted surface, no smooth shading, no photo texture. Detail is geometry, and only where a player gets close.
- Feathers and fur are shaped plates and tufts. A turkey tail made of rows of balls looked like pearls until it became real feathers.
- Tools and weapons are the exception **[taste]**: real proportions traced from photos, in the same flat colors and facets.
- No plain Studio blocks as a finished surface. Terrain heaped up as a wall looked unfinished; a modeled wall kit replaced it
  (`tools/blender/lib/wallkit.py`).

### Triangle budgets (what shipped, not a Roblox limit)
| Thing | Triangles |
| --- | --- |
| Animal | 1,800 to 4,000; the largest ones 6,000 to 7,000 |
| Gun with all parts, no optic | up to 7,000 (first limit 3,000 was too tight for real curves) |
| Optic | 1,200 to 2,500, at most 3,500 |
| Raised stones on a skin | up to 10,000 extra, hidden on other players' guns beyond 60 studs |

Spend them on the silhouette. Delete faces buried in other parts. Count what repeats: the heaviest thing in the finished map was not a
hero model but thousands of trees and grass (`game-feel.md`, last section).

## 2. Color: one tiny palette picture per model
- 16 named cells in a 4x4 picture; each face's UV sits in the middle of a cell. One mesh, one material, any number of colors.
  Names used for animals: BODY, BACK, BELLY, ACCENT, EYEW, IRIS, PUPIL, NOSE, HOOF, INNER, HORN, MARK, X1 to X4.
- Why it paid off: a new coat is a **new 16-cell picture**, not a new mesh. Five rarity tiers for every animal cost no uploads: the client paints
  a 16x16 picture per species and tier. **[fact]** A published game needs "Allow Mesh / Image APIs" switched on in its settings for that.
- Keep UVs well inside the cell, or neighboring colors bleed at a distance.
- Code: `tools/blender/lib/critter.py`, client `src/client/Animals/RarityPresenter.luau`.

## 3. Models as Blender scripts
The script is the asset: Git can show it, a worker can change it, a lost .blend does not matter much.

**Animals** (`critter.py`): `new(name, palette, voxel, faces)`, add ellipsoids and tapered tubes, `mirror_*`, then `fuse()` = voxel remesh, light smooth, reduce to
`faces`. That turns overlapping blobs into one faceted skin. Crisp pieces (eyes, horns, hooves, claws) are added after the fuse with the `x_*` helpers. `finish()` checks and prints size
and triangles.

**Guns and optics** (`gun_bench.py`): one script, one background Blender, about 15 s, gives exact side views, three-quarter, rear, and triangles per part.
The loop that worked, at least three rounds per model:
1. Look at the photo at full size and **write the name of every part you see**. A charging handle was once modeled as a rear sight.
2. Measure outline points in photo pixels and build the profile from those points (`P(px, py)` in the gun scripts).
3. Render the same side, scale it over the photo, look at the overlay, fix.
4. Look from behind and at three-quarter: a real grip or stock is not a flat plate, a scope is not an empty tube.
5. Final sheet: photo above, matching render below.

Guns made from a written description were all redone. If one photo is not enough, look for more real product pictures before a second try.
The hard repeating part gets one good shared kit: `lib/grips.py` fixed bad grips everywhere at once; `lib/sight_kit.py` does optics.

**Contract for a model that code uses** (write it in the brief, test it at install):
- 1 unit = 1 stud. Front to Blender -Y, which becomes Roblox -Z. Creatures and props: origin on the ground. Held items: origin where the right hand holds.
- Moving pieces are separate children with fixed name endings (`_Mag`, `_Bolt`), with nothing of the body modeled inside them.
- Points code needs (muzzle, sight mount, bolt axis, foregrip) are custom properties on the object, exported to a config file. Nobody types them by hand.
- Normals outward, closed meshes: **[fact]** faces are one-sided in Roblox.

**Blender traps**
- MCP safe mode refuses `os`, `open`, classes, `try/except NameError`, functions or lambdas as arguments, and scripts over about 20,000 syntax nodes. Background Blender has none of these limits: prefer it.
- Several workers in one open Blender overwrite each other's materials and images (animals turned black after image names were made twice). Give each worker a background Blender.
- A relative output path in background Blender may land in `C:\build`. Pass absolute paths.
- Save the .blend yourself before Blender closes; workers must not save it.

## 4. Rigs and animation
- **[fact, seen here]** Open Cloud took no animation clips made in Blender. So walk cycles are Luau: bones posed each frame by gait functions
  (`src/client/Animals/AnimalGait.luau`, styles quad, hopper, upright, bird). Bonus: speed, slope and foot planting adapt, and there is nothing to upload or get moderated.
- Make movement differ by animal, not only by size. A dangerous one gets a clear 0.4 s warning pose before it charges.
- Bone names must be **unique per rig** in one file: the importer merges equal names (`glb_prefix_bones.py`). Bones without weight disappear.
- Antler tips and ear tufts drifted off the head: automatic weights split them. Pin every loose or hard piece 100% to one bone (`pin_cells`).
- Check with pictures: the lowest point per mode (sinking into the ground), stretched parts, left-behind parts. `render_animal_moves.py` poses the Blender rig with the game's own Luau,
  so the sheet shows what the game will do.

## 5. Making rare things look rare
1. **Change the whole silhouette and material, not a stripe.** A partly recolored animal could not be told apart in play. What shipped: whole coat in metal, plus back pieces that differ per tier
   (Silver plates, Gold crest, Diamond gems, Crystal shards, Galaxy stars).
2. Look at it on the real model at real distance before making all of them.
3. **Glow [fact]:** `Neon` on a MeshPart with a texture does not glow. Either drop the texture and use a flat Neon part, or use an emissive map in a SurfaceAppearance (strength around 1.5 on pets looked right; more washed out).
4. **Metal in flat light is just its base color [fact].** Gold came out lemon or gray. Paint the reflections (dark brown to near-white bands) into the color picture and use metalness lightly.
5. Decoration that hangs off or circles a held item must fold in while aiming. Most of it was clutter anyway **[taste]**.

### Skins (camos) on many weapons
- One second set of weapon meshes with atlas UVs, then **one picture set per camo** (color, normal, roughness, metalness). More than 30 camos on 39 guns need one set each, not one per camo and gun.
  Files: `tools/camos/` (`camo_meshes.py`, `draw_*.py`, `render_camos.py`).
- One strong idea per camo; render it on a weapon with large flat sides.
- **The diamond lesson, six rounds:** scattered small stones (sparse, washed out), painted facets ("look flat"), raised stones in mixed sizes, and at last one identical cut stone, 0.06 studs apart, in a honeycomb from edge to edge.
  When someone names a reference, first write down its base metal, element shape, size, spacing, coverage and sparkle. Match all of them in round one. Own drawing, own name, no logo.
- Stones: `tools/camos/diamond_stones.py` (lays any small shape over flat panels, cuts at the rims).

## 6. Icons
- Render icons **from the exported models**, never draw stand-ins: `tools/icons/render_icons.py`, then `finish_icons.py` (512x512, transparent, dark outline that belongs to the UI). Same light and three-quarter view for all.
- Judge at the size they are shown. Ability icons needed a 15 px outline because they are tiny on screen.
- **Menu symbols go into one sheet** (1024 px, 256 px cells, 3 px empty edge: `menu_sheet.py`), loaded by the loading screen. With one upload per symbol, a new player saw empty buttons for about 20 s.
- Ids are filled in by script (`fill_ids.py`), never by hand. Clear old raw pictures first: stale ones once overwrote new ones.

## 7. Showing work
- One PNG as soon as **each** piece is done, then a sheet with everything. Give the sheet to the owner before the upload: a repaint is free, an upload is permanent.
- Neutral light gray background, same scale, a 5-stud figure for size.
- Say "Blender render, not seen in Studio" when that is what it is. Studio light is flatter.

## 8. Thumbnails and game icon
All of it is in the skill `thumbnails-and-ui-art`. Only the model part here:
- Reference sheet: one model, four sides, gray, **no lettering at all** (the generator copies any text). `tools/thumbs/render_refs.py`.

## 9. Own work only
Study a reference for its qualities, then use your own shapes, drawings and names. No maker names, logos or readable markings on models. A model "based on" a famous game item keeps some takedown risk even when changed: say so to the owner once.
