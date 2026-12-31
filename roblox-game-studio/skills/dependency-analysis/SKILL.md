---
name: dependency-analysis
description: Finding out what a change to a Roblox game affects, and deciding whether to add or upgrade a package or tool. Use before changing a shared module, a remote, a saved field, a config shape or the project structure, and whenever a new package, plugin or tool version is considered.
---
# What does this touch?

## A change
1. Who requires the module: `rg "ModuleName"` in src and tests, or the repo's dependency map if it has one.
2. Links that no `require` shows:
   - remotes: both ends;
   - attributes and CollectionService tags;
   - objects in the place found by name or path;
   - saved fields and ids;
   - generators: is this file made from another one?
   - tools that read the config (simulator, picture scripts, test data);
   - text that states the number.
3. Moving or renaming something in the place breaks code silently. Keep a list of what the code needs there, and check it with a script.
4. Limits that must agree with each other, such as top speed and shot distance.
5. Others working on it: tell them, or wait.

## A new package or tool
Default answer: no. One full game shipped with no runtime packages, only small own modules (signal, rate limiter, argument checks).
Take one if it saves real risk or weeks. Then check: last release, open issues, license, types, server or client. Read its docs, not your memory.
Pin the exact version, note why, and tell others to install.

## Upgrades
One at a time, read the change list, run all checks. Studio updates itself: tool names and plugin behavior can change overnight.
