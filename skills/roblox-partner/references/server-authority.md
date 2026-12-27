# Server Authority

Sources: `/docs/projects/server-authority`, `/docs/projects/server-authority/techniques`, announcements on DevForum: 4727993 (2026-07-09) and 5035614 (2026-12-16). Checked 2026-12-23.

Status: **fully released** on 2026-07-09. The security page on network ownership still calls it beta; the announcement is newer. Developers in that thread reported gaps, so prototype before committing a live game.

## When to choose it

- Choose it for shooters, melee combat, racing, sports: movement and physics cheats decide matches there.
- Skip it for simulators, tycoons, social games: the default mode is simpler, and normal remote validation covers the economy.
- Converting an existing game is a rewrite of its core loop, not a switch. Say so before the user starts.

## Required Workspace settings

Setting `AuthorityMode = Server` sets the other five.

`AuthorityMode = Enum.AuthorityMode.Server`, `NextGenerationReplication`, `PlayerScriptsUseInputActionSystem`, `SignalBehavior = Deferred`, `UseFixedSimulation`, `StreamingEnabled`.

## Rules

1. Core simulation lives in a ModuleScript initialized on **both** sides, inside `RunService:BindToSimulation()`.
2. Inside that callback, use only members with the **Simulation Access** label.
3. Input comes from the Input Action System only, never `UserInputService.InputBegan`. The `InputContext` must be a descendant of the `Player`: copy it there from the server.
4. Synchronized custom state goes in **attributes**, written only inside the callback for predicted instances. Limits: first 64 attributes, names and string values up to 50 characters.
5. Time comes from `time()`. `os.clock()`, `os.time()` and `tick()` do not roll back.
6. `Destroy()` and re-parenting throw inside the callback. Set an attribute there and remove the instance outside, for example in `PostSimulation` on the server.
7. The callback runs again during resimulation, so it must have no side effects: no sounds, no remotes, no currency. Trigger effects outside, from the resulting state.
8. Do not cache `AnimationTrack` across frames. Use `Animator:GetTrackByAnimationId()`.
9. `EquipTool` and `UnequipTools` have no Simulation Access, so they fail inside the callback. The release post says that tools are fully supported and the guide says they are not: test your exact use. For predicted weapons, weld a Model and track the equipped state in an attribute.
10. Pass a `StepFrequency` to `BindToSimulation` explicitly. The `Hz60` default was still Pending when checked.
11. Read the player's camera with `Player:GetCameraState()`. The older `CameraAction` replication was removed at full release.
12. Remotes still work for discrete events, but their order against property and attribute updates is not guaranteed.

Debug with `RunService.Misprediction`, `RunService.Rollback`, `RunService:GetPredictionStatus()` and `RunService:IsResimulating()`. In the Roblox client, Ctrl+Shift+F6 opens the Server Authority Visualizer: `Resim Steps` at or above `Max Resim Steps` means added input latency. Studio Assistant has its own Server Authority skill for conversion and audits. Test with the network simulator, because with zero latency every prediction looks right.

Server Authority stops position and physics cheats. It does not validate purchases, trades or remotes.
