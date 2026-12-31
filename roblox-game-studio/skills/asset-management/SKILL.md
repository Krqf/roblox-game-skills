---
name: asset-management
description: Rules for Roblox assets - models, meshes, pictures, sounds, animations, Creator Store inserts, AI generation, ownership and permissions, the id register, licenses, and what belongs in Git. Use when adding, finding, buying, generating, auditing or referencing any asset, or when an asset does not load for players.
---
# Asset management

Making a model: `blender-to-roblox-asset`. Sound sources and how to layer them: `make-roblox-game`, `references/game-feel.md` section 5.
Traps with real cases: `lessons-learned`, `references/assets.md`.

## Rules
1. **Everything visible is made for the game** (Blender script or own drawing) in the game's style. No glued Studio blocks, not even "for now": stand-ins stay.
2. **Every id has one home**: a config file filled by script, plus name, type, source, license and date in the register. No ids scattered in code.
3. **Own names, own drawings.** No brands, logos or copied characters. Something close to a known game item keeps a takedown risk: tell the owner once.
4. **Uploads are permanent and act on a person's account.** Follow the project's instruction file on asking. If it says nothing, ask once for the whole project. Always ask before spending money or credits, publishing, or creating products.
5. **The owner of the experience should own the assets.** Otherwise grant Use on the model and on each mesh and picture. Game page pictures must come from the experience's owner.

## Git
- In: scripts, palette and skin pictures, exports needed to install again, prompts, the register.
- Out: place files, Blender backups, renders that a script makes again, other people's reference pictures.

## Creator Store
1. Prefer Roblox's own and official partner accounts. Community uploads are often ripped and disappear.
2. Insert into a personal place or staging folder. **Read every script inside**; refuse `require(<number>)`, `getfenv`, `loadstring`, hidden code, unknown remotes. Remove scripts that are not needed.
3. Note it in the register.

## Generators (mesh, texture, picture, sound)
- They cost credits or quota: ask first with the exact prompt and number.
- Describe features, never brands or character names; moderation refuses some harmless words too.
- Results rarely match a set. Use them for ideas or one-off pieces, not beside modeled ones.

## Sounds
Claude cannot hear. Choose by title, length and license, say so, and let the owner listen. CC0 or Roblox-licensed only, or a license you have read.

## Done when
It shows in the place at the right size and color, brought no scripts along, is in the register, and it is clear whether it was seen in play.
