# Testing

Sources: `TestService`, `StudioTestService` references, `/docs/studio/testing-modes`. Checked 2026-12-23.

## Native tests

The engine reference documents a test API in `TestService`. It is recent, and no announcement for it was found, so confirm that it exists in the user's Studio before you build on it: `TestService.Enabled` must be readable during a playtest. Keep an existing TestEZ or Jest-Lua suite if the project has one; TestEZ itself has had no recent release.

It works only while `TestService.Enabled` is true: playtesting in Studio (Play, Play Here, Run) or a Team Test server. In Edit mode and in live servers the methods throw, so guard first.

```lua
-- Script in ServerScriptService
local ServerScriptService = game:GetService("ServerScriptService")
local TestService = game:GetService("TestService")

if not TestService.Enabled then
	return
end

local Wallet = require(ServerScriptService:WaitForChild("Wallet"))

local suite = TestService:RegisterSuite("Wallet", { Tags = { "economy" }, TimeoutSec = 10 })

suite:RegisterTest("rejects NaN", function(test)
	local wallet = Wallet.create(100)
	test:Check(wallet:spend(0 / 0), false)
	test:Check(wallet:getBalance(), 100, "balance must not change")
end)

local result = TestService:RunTestsAsync({ Suite = "Wallet" })
if result.Status ~= Enum.TestRunStatus.Pass then
	warn(result.Summary)
end
```

`Check` records a failure and goes on. `Require` stops the test. Both compare actual with expected.

Other tools: `StudioTestService` starts a server with up to 8 simulated clients and can disconnect them. `UserInputService:CreateVirtualInput()` simulates hardware input. `StudioDeviceSimulatorService` switches devices. Outside Studio, pure modules can run in the standalone Luau runtime, and Open Cloud Luau Execution runs tests in CI.

## What to cover

Choose from this list by what the system can break:

- Join, leave during load, rejoin fast, respawn during an action, two players acting at once
- Hostile payloads: the list in the `roblox-security` skill
- Data store failure on load, on save and at shutdown
- 200 ms or more of latency and packet loss, with the network simulator
- Phone, tablet, gamepad
- Memory after many repeats: the leak test in the `roblox-performance` skill
- The features next to the change (regression)

Put the rules in pure functions, so that most of this needs no running place.

Report results with the levels in SKILL.md: Reviewed, Analyzed, Ran in Studio, Tests passed.
