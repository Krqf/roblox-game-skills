---
name: player-data-persistence
description: Saving and loading player data on Roblox - DataStoreService or a library, session locks, versions and migration, autosave and shutdown, paid items in saves, resets, testing safely. Use for any task that reads or writes persistent data (currency, inventory, progress, settings) or when a save is lost, stuck or refused.
---
# Player data

Reuse before you write: take the set from your last game, or a maintained library such as ProfileStore (check its state first).
Writing your own? A shape that held up in small tests: `PlayerData` (service), `Store` (the only code that touches DataStoreService), and pure
`Profile` and `SessionLock` rules with tests. A new game then only changes the fields in `Profile`.

## Rules
- Server only. One key per player with the **user id in the key** and in the key's UserIds, for data-removal requests.
- Write only with `UpdateAsync`. Lock and data change in the same write.
- **Lock:** `{jobId, time}`; autosave refreshes it (120 s); it expires (600 s). A new server retries for about 30 s, then kicks with "try again".
  Never load a second copy.
- **Same server rejoin:** wait for the leaving save to finish, or the old save frees the new lock.
- **Never treat a damaged or unreadable save as a new player.** Refuse and kick. This was a real bug found in review.
- Refuse a save from a newer version, so an old server cannot damage it.
- Save on leave and in `BindToClose`, all players in parallel.
- A write Roblox declined is not a save. Report success only from the result.
- `version` plus one pure migration per step, tested with real old saves. Then a `sanitize` that repairs each field alone.
- A new field must be in the defaults **and** in `sanitize`, or it disappears on load (settings switches were lost this way).
- **Ids in saves never change** (item index, animal id). Change the shown name; map old ids in a migration. Lists have a maximum.
- **Paid things live outside** what prestige or a reset clears, and count as given only after a confirmed save
  (`make-roblox-game`, `references/monetization.md`).

## Testing
- Rules, migrations and repair: unit tests.
- Give Studio its own store name. **A Team Test server is not "Studio"**: `IsStudio()` is false there, so it uses the live store.
- Studio needs "Enable Studio Access to API Services". Show a clear line in the output when nothing will be saved.
- Give the owner a "reset my progress" that keeps settings and purchases, and a tutorial trial that saves nothing.
- Check by hand in a private published build: join, earn, leave, join; then change servers quickly.
- Never write live stores from a tool, a test or Open Cloud.
