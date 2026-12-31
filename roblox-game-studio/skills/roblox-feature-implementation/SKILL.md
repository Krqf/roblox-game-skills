---
name: roblox-feature-implementation
description: Building or changing a gameplay feature or system in a Roblox game, from the request to a verified result. Use when asked to build, add, extend or change game behavior in Luau. Not for research, design talk or docs only.
---
# Building a feature

1. **Understand.** Say back in one or two lines what the player will see. Copy the owner's words into the note.
   Do not add mechanics nobody asked for; suggest them. Ask only about taste, money and things hard to undo.
2. **Check for others' work** in the same files: open branches, pull requests, running agents.
3. **Read** the current-state note, the system's note, then the real code and who calls it. Search before writing a helper.
4. **Check the APIs.** `get_best_practices`, the fitting `rbx-*` skill, then the docs. Your memory of Roblox is old.
5. **Rules first:** the decision as a pure module with tests. Then the service, the remote with its checks
   (`roblox-security`), saved fields (`player-data-persistence`), then the UI.
6. **Follow the whole path**: button, remote, handler, save, state back, picture on the screen. A gate here had tests for every
   rule and could not be opened, because no client code sent the request and invisible collision filled the doorway.
7. **Think of the bad moments:** leaves in the middle, dies, full bag, two windows, menu open, second player, phone, controller, a very old save,
   just reset.
8. **Give every event a sign**: sound, movement or text. If a tester cannot tell it happened, it is a bug.
9. **Check:** all project checks, pictures of the UI, then the place. Prove the place runs this commit before trusting a test.
   Start Play only if the owner allows it.
10. **Unfinished or risky?** One switch, off, with a test.
11. **Commit**, update the notes, and report: what works, how it was checked, what nobody has seen yet.

Show a small version early, before polishing what the owner may refuse.
Numbers that change earning or speed: `economy-tuning`. Several agents: `make-roblox-game` (`references/agents-and-code.md`).
