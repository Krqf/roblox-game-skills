---
name: thumbnails-and-ui-art
description: Making the flat pictures of a Roblox game - thumbnails and the game icon, reference sheets and prompts for a picture generator, testing thumbnails with real clicks, item icons rendered from the real models, menu sheets and effect textures. Use for thumbnails, promo pictures, game-page images, icons, "make the thumbnail better", "nobody clicks on my game", or when the owner asks for a prompt or reference photos.
---
# Thumbnails and icons

Uploading them: `publish-roblox-game`, `references/creator-dashboard.md`. Art style of the game: `make-roblox-game`, `references/art-style.md`.

## Sizes and rules (Roblox docs, read 2026-12-30)
- Thumbnail 1920 x 1080, under 3 MB. Icon 512 x 512, also shown at 150 x 150. Keep the bottom 10 to 15% free: the player count covers it.
- Honest: only what is in the game. Fit for all ages: **no heavy blood, no violent contact, no gun pointed at the viewer or a character, no crosshair, nothing
  disfigured, no toilets, no gambling scenes, no weapons near schools and other public places**. No brands or real people.

## What a thumbnail must do
Somebody decides in half a second, on a phone, at the size of a stamp. So:
1. **One subject, one action, one question** ("will they notice it?").
2. One huge thing and a tiny player is the strongest shape we found.
3. The subject differs strongly from the background in brightness *and* color. Two main colors.
4. Detailed, blocky Roblox avatars, not smooth round toy figures: people should recognize Roblox.
5. A readable face or a clear back. The hero looks at the thing, **not into the camera**.
6. Words: none, or 2 to 5 big ones. Never over the subject.
7. **Test: shrink it to 160 x 90 and look for one second.** What is it? If you must explain, make it simpler.

What failed: many small things at once, everything glowing, a black silhouette with a white grin, a hunted animal that might only be startled, screenshots with menus.

## First: the reference folder (always)
Before the first thumbnail, prompt or concept, make a folder with many pictures of the **real game**. A picture generator that sees the real models draws this
game; without them it draws any game.
- `art/thumbnails/reference-pack/`, numbered folders: characters or creatures from four sides, their rare looks, bosses, action poses, everybody at true size next
  to the player, tools and their skins, the player (outfits, poses, from behind), empty places in several lights, what the player sees in play, props, game screens, old thumbnails.
- A wide mix beats every single model: something from each area and each kind, the rest on request.
- One script makes it all again from the models the game uses **now**. Old previews lie.
- Single pictures: plain gray behind, good light, 1920 x 1080, **no lettering**. Names only on one `_overview` sheet per folder, for choosing.
- A `README.md` in it: how to use it, the look, the rules, what each folder is for.
- Look at every sheet yourself: black parts (glow missing), missing faces (inside-out models), outdated models. No brands, nothing from other games.
- New content in the game: run the script again, then make the thumbnails.

## Making them
Three ways, best first for a small team:
1. **References and a prompt, a picture generator makes it.** [references/prompts.md](references/prompts.md). Give clean pictures of the *real models*: one model per sheet, plain gray
   background, no lettering (generators copy any text). Whoever has the generator runs it; without one Claude gives the pack to the owner.
2. **Own scene rendered in Blender** with the game's models and big light. Exact and repeatable; needs a good pose.
3. **A posed screenshot in Studio** at high graphics with free camera. Honest and quick, often a little flat.

Make 5 ideas as rough pictures, choose 2 or 3, finish those. Judge honestly but lightly: say what stops a click, not every flaw.

## Test them: opinions are weak evidence
Friends' votes and Claude's own ranking did **not** predict clicks. Only shown-and-clicked counts.
- Same goal, money and days for each picture. Keep one unchanged picture as control. **Change one thing** per new picture.
- Write down impressions, clicks, clicks / impressions, date.
- What one hunting game's ads showed (about 18,600 impressions, 376 clicks, 2.0% together): the best were pictures without words of *something dangerous the player hasn't
  noticed* (3.7 to 4.1%), the same game with a title across the picture 0.4 to 1.7%. **Small numbers from one game: a lead, not a law.**
- Below about 1,000 impressions per picture a difference means nothing.
- Keep several active on the home page once there are enough visitors, and add new ones with every big update.

## The icon
One face or one object, filling the square, thick outline, one strong background color, no words (or one short one). Check at 150 and at 50 pixels, and beside the icons of five similar games. It should look like the
thumbnails' sibling.

## Icons inside the game
- Render them from the game's own models with one script, one camera and one light, so a new item takes a minute. Clear outline, transparent background.
- Check at the size used on a phone card.
- Many small pictures of one kind go on one sheet with a generated table of places: one upload instead of dozens.
- Upload, read the id back, put it into the one icon config by script. A test checks that nothing is missing.
- **Pass and product pictures are cut round**: keep the corners empty.
