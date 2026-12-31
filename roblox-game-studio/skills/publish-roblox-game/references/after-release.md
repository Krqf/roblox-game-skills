# After release: numbers, updates, ads

## 1. Record it before you need it
`AnalyticsService`, server only, live game only: nothing arrives from Studio, and charts take up to a day (docs: production/analytics, read 2026-12-30).
- **Onboarding funnel** (`LogOnboardingFunnelStepEvent`): joined, loaded, first action, first reward, first purchase in the game, second area. 6 to 10 steps.
  **Never reorder or renumber steps after release**: add new ones at the end or start a new funnel. Up to 10 funnels.
- **Economy** (`LogEconomyEvent`): every coin in and out with its reason. Up to 5 currencies.
- **Custom events:** up to 100 names; put details into the custom fields, not into new names. Worth having: what the player was doing when they left, minutes until each area, reveal skipped, shop opened /
  prompt shown / bought, frame rate by device.
- One module sends everything, with a test that a failing call never disturbs the game.

## 2. What to look at, in this order
1. **Errors** (Analytics > Errors), first day. A red error for every phone player beats any design question.
2. **Funnel:** the largest drop is the next thing to fix. Often it is before the first action.
3. **First session length and what they were doing when they left.**
4. **Day 1 return.** Compare with the similar games Roblox shows, not with a number from the internet.
5. **Home page: impressions, qualified play-through rate** per thumbnail.
6. Only then shop numbers: opened, asked, bought.

Fewer than a few hundred players say little. Write "12 of 40" and not "30%". Change one thing at a time and note the date, or you won't know what helped.
Players' own words (page comments, community, Discord) tell you *why*.

## 3. Updates
Small and steady beats big and late. Each: one new thing visible in the first minute, two fixes players asked for, a new thumbnail when the thing can be shown. Order: test in the private copy or Studio, publish,
restart outdated servers, read errors after ten minutes. Put risky things behind a switch in config.

## 4. Ads (docs: production/promotion/ads-manager, read 2026-12-30)
- `create.roblox.com/advertise`. Age 13+ and a verified email; a card needs 18+. Robux can become ad credits and **cannot be turned back**. The **owner** pays and starts it; Claude prepares.
- Goals: *All plays* is good for testing thumbnails; *Only longer plays* for finding testers; *Roblox Kids and Select* counts toward the 100 engaged players.
- **An ad brings people in; it does not make them stay.** First fix the funnel.
- Thumbnail test: same goal, same money, same days, one changed thing. Write down impressions, clicks, plays, cost. See `thumbnails-and-ui-art`, "Test them".

## 5. Outside Roblox
Short vertical videos of the one moment people laugh at or don't believe, the game's name on screen, link in the profile. A Discord server with: welcome, announcements, play here, bugs, ideas. Ask in the
game for nothing but a favorite at a good moment, and never reward likes or favorites.
