# Is it ready to release?

Everything on the *game* side before release day. The page, pictures, questionnaire and create.roblox.com are in the skill `publish-roblox-game`.

## 1. Start these early: they take days or need the owner
1. **Name.** Say it out loud, check that no known game uses it. It also sits in the loading screen.
2. **Age check, ID or face check, 2-step verification** on the owner's account.
3. **Whose game is it?** Person or group. Passes and products belong to the game's owner: decide before making them.
4. **Who can play at first?** A new game reaches only age-checked players 16 and older. Younger ones come later
   (`publish-roblox-game`, "Who can play"). Tell the owner before they plan a big launch.

## 2. Testing with friends: what really happened
- **A person in the Roblox app and a person in Studio cannot be in the same session.** Both in the published private build, or both in the same **Team Test**.
- **Team Test uses the live save store.** `RunService:IsStudio()` is false on its server. A solo Studio test uses the Studio store.
- **Session lock:** a friend must leave the old server before the new one can load their save.
- **Save is not publish, and a publish does not update running servers.** Publish, everybody leaves, everybody joins again. State which version a tester has.
- **Links to a private game fail** for people without access. Invite early testers in Studio: File > Invite early testers, up to 10 friends of similar age, needs the inviter's
  age check (read 2026-12-30).

## 3. The first 45 seconds
- Loading screen (`ReplicatedFirst`, at most 25 s) loads the start area's pictures; small icons share one sheet.
- Then something happens at once: one action, one big reward.
- Daily card, news and offers open after the tutorial, not over it.
- Join as a new player on a phone and count the seconds until you *do* something.

## 4. Checklist
**In Studio** (File > Game Settings, some also on create.roblox.com)
- [ ] Security: **Allow Mesh / Image APIs** on if anything is painted at run time. Without it those looks are missing *only in the live game*.
- [ ] Security: Enable Studio Access to API Services, for save tests.
- [ ] Devices: phone, tablet, computer. Console only if somebody played it there.
- [ ] Server size and streaming set.

**In the game**
- [ ] The dev menu's tester list is empty or names only the owner, checked on the **server**; "unlock all" works only in Studio.
- [ ] Every not-ready feature has one switch, off, and a test that it is off.
- [ ] Items with id 0 or off sale are not shown to live players.
- [ ] Every script inside third-party models was read.
- [ ] Wipe test saves or not: the owner decides.
- [ ] Analytics funnel in place (`publish-roblox-game`, `references/after-release.md`): what isn't recorded on day one is lost.

**Seen in the published private build**
- [ ] New-player run on a computer and on a real phone, by touch alone.
- [ ] Join, earn, leave, join: progress is there. Then change servers quickly.
- [ ] Two players: same item at once, leave in the middle, rejoin.
- [ ] Global leaderboards (they need a published game).
- [ ] Sound with headphones: no clipping, nothing annoying after five minutes.
- [ ] Frame rate on the weakest phone you have.

## 5. Order for release day
1. Checklist above, on the version that will go out.
2. Page, pictures, questionnaire filled in (`publish-roblox-game`).
3. Paid items on, one by one, each with the owner's yes and one real test purchase (a pass needs a second account: the owner already counts as owning it).
4. Final publish, all old servers closed.
5. The **owner** presses Public. An agent never does.
6. First day: server errors, failed saves, first-session length, where people leave.

## 6. Console: not proven
A game that was switched on for console still could not be found on an Xbox while it was private and unrated; nobody confirmed why. A controller on the
computer tests the buttons, not speed or reading distance.
