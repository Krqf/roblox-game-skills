---
name: roblox-architecture-design
description: Deciding or changing the structure of a Roblox game - modules and services, client and server split, remotes, state sync, config, folder layout, Rojo project, libraries - and writing the decision down. Use when starting a new game's code, for "how should we structure X", or for a change to default.project.json. Not for a normal feature inside a settled structure.
---
# Roblox architecture

**New game:** start from the structure that held up over 600 commits and many agents: `make-roblox-game`
(`references/agents-and-code.md`, section 7). Copy it, then change only what this game needs.

## Principles
- Numbers in config, decisions in pure modules, engine work in thin services. Pure modules are what agents can test without Studio.
- One owner for each piece of state. Others use its functions or listen to a signal.
- Systems talk one way through a few named signals with a written contract.
- The server decides; the client draws and asks.
- Send changes of state, not the whole state.
- One place computes all multipliers, one place handles receipts, one place writes saves.
- Server-only code and secrets never in shared folders.
- Prefer plain structure that can be read from the file tree. Add a library only for a real need (`dependency-analysis`).

## Rojo
- Map your own folder inside each service (`ReplicatedStorage.Shared`), never the whole service with `$path`.
- Keep `$ignoreUnknownInstances: true` on services, or a sync deletes what was built in Studio. Hold this with a test.
- Code belongs to Git, the world belongs to the place. Say which side owns each thing.
- Two games on one computer: different `servePort`.

## Making a decision
1. Read the architecture note, earlier decisions and the code.
2. Give two or three options with cost, testability and risk. Check library claims in their docs.
3. Recommend one. Ask the owner only when it changes what they pay, see or maintain; otherwise decide and note it.
4. Write a short decision note: what, why, what was refused. Replace old decisions openly, never silently.
5. Check `get_best_practices`: Roblox may already have the system.
