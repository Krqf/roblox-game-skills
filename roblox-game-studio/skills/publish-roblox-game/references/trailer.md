# The gameplay video

Two different videos, don't mix them:
| | Game page on Roblox | TikTok, YouTube, Discord |
| --- | --- | --- |
| Content | only real gameplay from this game | anything honest: renders, jokes, voice |
| Voice, singing | not allowed | fine |
| Text | little, only what explains play ("Merge two to upgrade") | fine |
| Boasts, prices, "free" | not allowed | careful |

**Roblox's rules** (docs: production/publishing/thumbnails, read 2026-12-30): shows only what is really in the game, no better graphics than the game has, no real-life footage, no
voice-over, no lyrics. Free camera, cuts, small color changes and your logo are fine. 3 uploads a month; refused ones count. The docs name music from Roblox's catalog as allowed; for your own
instrumental keep the proof that it is yours. The upload page shows the length limit; 24 to 30 seconds is plenty.

## 1. Plan
Write 8 to 12 shots, best first. **The first second is the most exciting picture of the whole game**, no logo, no loading screen, no walking.
Order that works: payoff, how you get it, bigger payoff, friends or a boss, the rarest thing, name of the game.
It must be understood **without sound**.

## 2. Record
- Studio's own recording through the connection (`video_capture`, start and stop during a playtest), or OBS, or Windows Game Bar. 1920 x 1080, 30 or 60 frames.
- Prepare each shot with the dev menu, then hide it: no dev buttons, no Studio frame, no test text, no other people's names.
- Free camera: Shift + P in a solo playtest. Slow, one direction per shot.
- Record each shot three times, two seconds longer than needed. If the owner plays better, let them play.
- Record the game's sounds too, or add the same sounds later.

## 3. Cut on the beat
- One beat = 60 / BPM seconds. At 120 BPM: 0.5 s. Shots are 1, 2, 4 or 8 beats long, and cuts land **on** beats.
- Find the drop in the music and put the best moment exactly there; count backward from it.
- Quick shots around the drop, one long shot where something needs to be understood.

ffmpeg, one shot of 2 seconds from second 12.4:
```
ffmpeg -ss 12.4 -i take3.mp4 -t 2 -vf "scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,fps=30" -an -c:v libx264 -crf 16 s01.mp4
```
Join and add music (`list.txt` has one `file 's01.mp4'` per line):
```
ffmpeg -f concat -safe 0 -i list.txt -i music.wav -t 28 -af "afade=t=out:st=26:d=2,alimiter=limit=0.9" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -b:a 192k -movflags +faststart trailer.mp4
```
Put the list of shots in a small script, so one change makes the whole video again.

## 4. Check
- One picture per second on one sheet (`-vf "fps=1,scale=320:-1,tile=6x5"`): black frames, dev menus, names, empty moments?
- Under 100 MB, plays on a phone, first picture works as a still, understood without sound.
- Watch it against the rules above **before** using one of the 3 uploads. Claude cannot hear: the owner listens once.

## 5. Vertical version
1080 x 1920, 12 to 20 s, the same first second, the subject in the middle, text away from the lower fifth and the right edge.
