# Changing a map

How maps are built: `make-roblox-game` and `studio-place-building`. Numbers here are from the diving game unless marked.

- **Look at the real place, not a copy.** A local copy of an island had 5,929 objects, the shared place about 32,000.
- **Bulk edits are scripts**: dry run, apply, undo, a tag on everything changed, old values kept. A color pass over 4,846 parts also dulled 26 puzzle clues that shared
  the color; a second run with the rule fixed put them back. Exclude gameplay parts by tag, not by color.
- **Terrain:** archive before and after, and compare under other people's parts.
- **Read one voxel for one point.** A region exactly on a 4-stud grid line came back empty.
- **Ids must be unique.** The same landmark built twice gave 12 double puzzle ids; the server skipped half, depending on load order.
- **The camera avoids only parts that collide.** Visible walls without collision put the camera inside the wood.
- **Collision that players cannot see is worse** (hunting game): a mesh frame with Hull collision filled a gate opening, and corn blocked a whole area. Doorways need
  separate boxes; plants a person would push through have no collision and let shots pass.
- **What code needs in the place is a contract**: tags, attributes, facing. Check it with a script that also walks or raycasts the routes.
- **Merged code does not move models.** New pets were gray balls until their install script ran in the shared place.
- **Workspace settings do not come along** when a map is moved to another place. Check every one.
- **Developer showrooms leave before release.**
