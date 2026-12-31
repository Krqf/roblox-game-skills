# Game feel: guns, sound, effects, creatures, speed

What felt wrong in play, why, and what replaced it. Written for a shooter; sections on sound, effects and speed hold for any game. **Vehicles, digging and breakable ground are not covered**: nothing was built with them. For those
read Roblox's own guides first (`get_best_practices`, `http_get`) and make a playable test of the movement before anything else. File names are suggestions for yours.
**"Not seen in play"** means built and tested in code only. Believe those parts last.

## 1. Holding a tool
1. **Look up photos of people doing it before writing a pose.** Carrying took four rounds because it was turned in code: sideways at the neck and stock above the head both looked silly. Settled: long guns barrel up on the back, short ones across the chest, on the model's own sling.
2. **Do not mix engine IK, animations and welds.** IKControls plus a welded torso looked broken. What works: one module poses torso, arms and gun in the same frame (`src/shared/Hunting/BodyPose.luau`, `ArmIk.luau`, `GunRig.luau`), after the animator. Stance: body turned about 40 degrees, both hands on the gun.
3. **Avatar hands cannot close [fact].** Cloned avatar arms in first person looked like gray blocks. They became glove meshes and at last modeled bare hands in the avatar's skin color on slim arms (last version not seen in play).
4. Everybody else sees the third-person pose. Check both cameras.
5. Points come from the model (grip, foregrip, muzzle, bolt axis), see `art-style.md` section 3.
6. Small touches that were liked: the hand really works the bolt, an inspect key (F).

## 2. Aiming, sights, recoil
- Read the aim button's state every frame. Roblox also turns the camera with the right mouse button, and separate press and release events left a random zoom behind. Aim only with the tool out and no window open.
- `UserInputService.MouseDeltaSensitivity` did not change the locked camera here. Scale the look input instead (`src/client/Hunting/LookSpeed.luau`: 0.8 from the hip, 0.55 aiming).
- Sights are models with a real sight line. The eye goes to the line; nothing is painted on the screen.
- Scope surround: solid black was disliked, blur flickered, a light see-through dark ring passed.
- At most two zoom steps per optic, one key.
- Recoil: a fixed path per gun that players can learn, very small, back to rest only by what the player has not already pulled down (`src/shared/Rules/Recoil.luau`). No chance in it. Bolt guns: none.
- Aim assist: controller and touch, and only a trace on mouse. Strength never tuned by a real controller player.

## 3. The shot
- **Muzzle flash: a quarter of what you first think**, 0.045 s, follows the muzzle each frame, never in the sight line, tiny while scoped. The first one hid the target.
- Client shows the shot at once; the server checks and decides (`src/server/Hunting/HuntingService.luau`, `src/shared/Rules/ShotCheck.luau`). It rewinds the target to where the shooter saw it, and forgives a near miss.
- **Measure hit boxes from the mesh** (`tools/blender/measure_heads.py`, `gen_hitboxes.py`). Guessed head boxes missed, or counted antlers.
- Test holding the trigger through **four full magazines with random lag**. An instant-reload bug showed only there.
- Bullet trails: thin ribbons look cheap. A drawn streak that grows with the bullet, stays a moment, and bursts on impact works. Keep it under the sight line and narrow at the target (`src/client/FX/BulletTrailFx.luau`).
- Preload effect pictures or the first shots show white bars.

## 4. Hit and kill effects
- Own hit: red highlight on the target; other players' hits: white. Sound, number and mark together.
- Cartoon hit puffs that everybody nearby sees. **A setting turns the red into a pale puff.** No pools, stains or wounds: that keeps the age rating down. Birds lose feathers.
- Send others' effects through an unreliable remote and only to players near (hits 300 studs, misses 120). 12 emitters in a pool were enough.
- Falling must look like that animal falling: hit, buckle, land, about 0.5 + 1.4 s, before any special effect.
- Special kill effects: one shared kit (`src/client/FX/Kills/`), one strong idea each, over in about 2 s, with a "Less motion" version.
- Effects use capped pools: when full, skip the effect (`src/client/FX/FxPool.luau`). Never create parts per shot.

## 5. Sound
**Claude cannot hear.** Sounds were picked by title, length and license. Tell the owner that and ask them to listen; give 3 options for important ones.
| Source | Use |
| --- | --- |
| Creator Store, official partner libraries | first choice, no upload, licensed for Roblox |
| Freesound (CC0 only), Kenney (CC0) | when the store has nothing |
| Sonniss GDC packs | fine to use in a game, upload private, do not pass the files on |
| Community uploads on the store | avoid: often ripped, and removed later |

Note source and license with every id, in the config.

- One gunshot = layers: click, body, low thump, mechanism, tail. Vary pitch slightly.
- **Do not cut the tail.** A carbine sounded silenced because its tail stopped at 0.18 s; 0.34 s fixed it. A gun with a suppressor should sound it, others must not.
- Fast fire: fixed voices (15 in the ears, 17 in the world), a limiter, casings only every third shot.
- Coming back to the window played everything "fast forward". Mute on focus loss, empty the queue, come back over 0.6 s.
- A sound that loads late is left out, not played late.
- Ambience: no sudden animal screams (jungle screeches were removed). High squeaks on a repeated event were hated: anything heard every few seconds must be soft and low.
- Player: `src/client/Sound/SoundPlayer.luau` + `Config/Sounds`; menu sounds hang on one hook in `Ui.luau`.

## 6. Creatures that move
- The server moves an invisible root; each client draws and animates the body. Cheap, smooth, and the server alone decides.
- **Attach the body with a `Weld` and an explicit C0.** A `WeldConstraint` keeps the offset it had when it was made: bodies hung 46 to 8,313 studs away.
- Streaming can bring a root twice. Remove the old body when a new one arrives.
- Getting stuck is the main AI bug. In a simulation 29% got stuck; with "no progress for a moment, choose another way" 0.3% (`src/shared/Rules/AnimalUnstick.luau`). Write that simulation early.
- Plant feet: legs reach the real ground, the body tilts with the slope. It removes most of the cheap look.
- Fairness by numbers: animals hit by touch players flee at 65% speed.
- Small animals vanished in the grass. Shorten the grass and enlarge the animal; do not add markers.

## 7. Less lag, same look
Cuts that nobody can see, in the order we would do them again:
1. Streaming on; target radius 512 instead of 1024 (largest single win in our earlier game; numbers in `lessons-learned`, `references/performance.md`).
2. Shadows off on small and decorative parts, `CanTouch`/`CanQuery` off where unused, box collision on what nobody hits closely.
3. Swap the most repeated heavy models: new jungle trees saved 351,000 triangles.
4. Pose by distance and view (`src/shared/Rules/ViewTier.luau`): every frame to 70 studs, every 2nd to 140, every 4th to 200, then never; off screen every 6th.
5. Send only what changed (`src/shared/NetState.luau`): 64 KB to 0.4 KB per kill in a test under Lune.
6. Redraw only the tiles that changed.
7. SLIM on scenery in chunks of about 200 studs. Take anything that moves or is scripted out of those models first.

Found late, look for it early: models in `ServerStorage` that still carried a CollectionService tag were treated as live (37 spawn zones); grass blades were 41% of the triangles in one view.
**Never measured in play here:** the frame rate. All of this is counted, not felt. Cuts that *can* be seen (less grass, fewer trees) go to the owner as a choice with a picture.
