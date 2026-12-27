---
name: roblox-debug
description: Find and fix the root cause of a Roblox or Luau problem. Use when the user shares an error from Output, a screenshot from Studio, a script that does not work, or describes a symptom such as lag, items duplicating, data not saving, a remote not firing, an infinite yield, UI not showing, or something that works in Studio but not in the live game.
---

# Roblox debugging

Goal: fix the cause permanently with the smallest safe change, and leave everything else working. Reply in the user's language, briefly; keep code and technical terms in English.

## Steps

1. **Read all of the code given**, and the error text exactly. If you have file tools or Studio MCP, read the scripts it touches as well, and reproduce the bug before you change anything.
2. **Locate it**: script, line, and side (server, client, or replication between them). In an Output stack trace, the first line that belongs to the user's code is the lead, not always the cause.
3. **Explain the mechanism** in one or two sentences: why does this code produce this symptom, at this time, for these players? If the explanation does not cover every symptom, it is not the root cause yet.
4. **If the evidence is not enough**, say what you suspect and how sure you are, and ask for one specific thing: a print at a named line, the other script, the server's Output. Do not present a guess as a diagnosis.
5. **Fix it.** Small file: the corrected file. Large file: the exact block to replace, with its location. Do not rewrite the system when a local fix is safer. Do not remove behaviour without saying so.
6. **Look for the same mistake** elsewhere in the code you can see.
7. **Give steps to confirm** the fix, including the case that failed.

Check any engine API involved against the current docs. A member that was renamed, deprecated or changed is a common cause. The `roblox-partner` skill has the steps for checking an API and dated notes.

## Where Roblox bugs usually hide

| Symptom | Check first |
| --- | --- |
| `attempt to index nil with ...` | Not replicated or streamed in yet; character respawned; `FindFirstChild` returned nil |
| `Infinite yield possible on ...` | Wrong name or parent; created only on the other side; streamed out |
| Works in Studio, not live | Load order and latency; API access setting; unpublished change; asset permissions; real server and client separation |
| Remote does nothing | Wrong side; handler connected after a yield; an extra `player` argument on the client; invocation queue full |
| Table arrives wrong | Mixed keys, gaps in arrays, metatables and functions do not cross remotes |
| Data resets or duplicates | A failed load saved as default data; no session lock; a value that cannot be saved, such as NaN or an Instance; `SetAsync` race (see `roblox-data`) |
| Handler runs several times | Connected again on each respawn or each open, never disconnected |
| Slower over hours | Connections or per-player entries that are never removed (see `roblox-performance`) |
| Strange scripts, admin commands or purchase windows that nobody made | A backdoor (see `roblox-security`) |
| Errors about a missing player after leaving | The engine destroys `Player` after the leave; read its data before the first yield |
| Event order differs | `SignalBehavior` is Deferred; property and remote order is not guaranteed |
| Purchase not granted | Receipt handler missing, erroring, or returning before the save |
| Jitter or rubber-banding | Network ownership changes; server and client both moving it; mispredictions under Server Authority |

## Report

Give, in this order: root cause (script, line, side), the fix, what changed and why, how to verify, and any related risk that you noticed. State the level reached: Reviewed, Analyzed (tool), Ran in Studio, or Tests passed. If you did not run it, say so.
