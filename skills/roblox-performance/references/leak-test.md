# Leak test

Run it after building anything with players, characters, rounds, windows or objects that repeat. Checked against the docs on 2026-12-27.

## Reading

Read on the server, then on the client, with `execute_luau` in a playtest:

```lua
-- Read only. Run with execute_luau on Server, then on Client, during a playtest.
local Stats = game:GetService("Stats")
local tracked = Stats.MemoryTrackingEnabled
local function mb(tag: Enum.DeveloperMemoryTag): string
	return if tracked then string.format("%.2f", Stats:GetMemoryUsageMbForTag(tag)) else "not-tracked"
end
print(
	`[LEAK] instances={Stats.InstanceCount} luaHeap={mb(Enum.DeveloperMemoryTag.LuaHeap)} signals={mb(
		Enum.DeveloperMemoryTag.Signals
	)} heartbeatMs={string.format("%.2f", Stats.HeartbeatTime * 1000)}`
)
local cleanerModule = game:GetService("ReplicatedStorage"):FindFirstChild("Cleaner", true)
if cleanerModule then
	for name, value in cleanerModule:GetAttributes() do
		print(`[LEAK] {name}={value}`)
	end
end
```

If `Stats.MemoryTrackingEnabled` is false, the memory numbers are 0 and mean nothing. That is normal on most Android phones since December 2025. Test on a computer.

## Steps

The counts are our suggestion, not a Roblox rule.

1. Do the action once, because the first time fills caches. Wait 10 seconds and take the first reading.
2. Repeat the action 20 times: respawn, open and close, play a round, buy. Wait 10 seconds and read.
3. Repeat step 2 until there are four readings after the first.

One player cannot test leaving. Ask the user for a test with two or more, and read on the server after one leaves.

## Verdict

| Seen | Meaning |
| --- | --- |
| The live counts of the Cleaner module do not return to their first value | A certain leak in our code |
| Instances grow by a similar amount every round | Probably objects that are never destroyed |
| `LuaHeap` or `Signals` grows every round and never settles | Strong suspicion; repeat with more rounds |
| Growth in the first round, then stable | A cache, not a leak |

Never judge from one reading: garbage collection works in steps, so the number moves both ways. Compare growth, not absolute values.

To find the holder, ask the user to open the Developer Console (F9), choose LuauHeap, and take a snapshot before and after the repeats. **Unique References** and **Unparented Instances** show what is stuck and who holds it.
