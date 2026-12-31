---
name: test-generation
description: Writing automated tests for a Roblox game - Lune unit specs for pure Luau, specs that build the Rojo place, services with stand-ins, and checks in Studio. Use when adding or changing behavior, fixing a bug, setting up tests for a new game, or improving coverage.
---
# Tests for a Roblox game

| Code | Test | Where |
| --- | --- | --- |
| Pure module | `tests/unit/<Module>.spec.luau` | Lune |
| Service with engine calls | same, with stand-in players, signals and clock | Lune |
| Project structure | build with `rojo build`, read with `@lune/roblox` | Lune |
| Real engine behavior | `rbx-unit-test`, or a read-only `execute_luau` | Studio only |

A new game needs `tests/harness.luau` (a small `describe`, `it`, `expect`) and `.lune/test.luau` (finds every `*.spec.luau`, runs it, counts, exits with an error on a
failure). Write them once, about 150 lines together, or take them from your last game. Below: how a spec looks with them.

```luau
--!strict
local Module = require("../../src/shared/Rules/Module")
local Harness = require("../harness")

return function(t: Harness.Context)
	t.describe("Module.fn", function()
		t.it("does the thing", function()
			t.expect(Module.fn(1)).toBe(2)
		end)
	end)
end
```

## Tests that paid off
- Prices, tiers and strength climb together; every price is an exact whole number.
- The simulation was run with today's prices.
- Every old save version loads, and a damaged one is refused.
- Receipts: twice, during loading, save failed.
- Every remote: wrong types, NaN, too many arguments, flood. And: some client code sends it.
- Generated files match their source.
- Switched-off features are off.
- Layout math for each phone size.
- One test for each fixed bug.

## Habits
- Use a seeded random function passed in, and a clock passed in.
- Break the code once to see the test fail.
- Test names say the rule in player words, with who asked and when. That stops a later agent from "fixing" a decision.
- Passing tests do not show that a player can do it. Say what was not seen in play.
