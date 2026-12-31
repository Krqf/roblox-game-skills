# Roblox game skills for Claude Code

26 skills that teach Claude to make a Roblox game with you, from "I have an idea" to a public game: design, 3D models, UI, economy, Robux shop,
saves, security, testing, **thumbnails, icon, trailer, and filling in create.roblox.com in your browser**. Written while making five real games,
with the mistakes included so you don't repeat them.

## What you need
- [Claude Code](https://claude.com/claude-code) (the install commands need the terminal version; afterward the desktop app's Code tab works too) and a paid Claude plan
- [Git](https://git-scm.com)
- [Roblox Studio](https://create.roblox.com) and a Roblox account
- Later: Blender for own 3D models, ffmpeg for the trailer. Claude tells you when.

## Install
In a terminal:
```
claude plugin marketplace add Krqf/roblox-game-skills
claude plugin install roblox-game-studio@krqf-roblox
```
Start a **new** Claude session in an empty folder and say:

> Let's make a Roblox game. My idea is ...

No idea yet? Say "make a game like <a game you like>, but my own". Game already there? Say "publish my Roblox game" or "make my thumbnails".

## Get the newest version
```
claude plugin marketplace update krqf-roblox
claude plugin update roblox-game-studio@krqf-roblox
```

## Where to start reading
| You want | Skill |
| --- | --- |
| a new game, step by step | `make-roblox-game` |
| everything set up from zero | `make-roblox-game/references/setup.md` |
| lessons for your kind of game | `make-roblox-game/references/game-types.md` |
| to publish, fill in the page, make a trailer | `publish-roblox-game` |
| more clicks | `thumbnails-and-ui-art` |
| something broke | `roblox-debugging`, `lessons-learned` |

## Good to know
- You stay in charge: signing in, ID checks, paying, the content questionnaire's Send button and Public are always yours.
- The games' own code isn't here. Claude writes yours.
- The design advice comes from playtests and one public game, not from millions of players. Roblox changes its rules often: facts carry the date they were checked.
- Free to use and change for your own games. Not made or endorsed by Roblox or Anthropic.
