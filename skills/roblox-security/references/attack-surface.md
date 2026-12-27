# Attack surface

Source: Creator Hub *Security* section, `https://create.roblox.com/docs/scripting/security/security-tactics` and its neighbours. Checked 2026-12-27.

## Checklist for every remote

In this order, cheapest first, returning early:

1. **Rate** - a token bucket per player per action, forgotten when the player leaves. The engine's own limit protects the network, not your logic.
2. **Type** - `typeof(x)`. A table can imitate an Instance: require `typeof(x) == "Instance"`, `IsA` the expected class, and `IsDescendantOf` the expected container.
3. **Numbers** - finite, in range, and whole where a count is meant. NaN passes `amount > coins` because every comparison with NaN is false. Check each component of a `Vector3` or `CFrame`.
4. **Strings** - limit `#text` first, then reject when `utf8.len(text)` is nil.
5. **Tables** - known fields only, with a limit on count and depth.
6. **Permission** - does this player own the item, belong to the team, have the level?
7. **State** - alive, not trading, round running, cooldown over by a server timestamp.
8. **Distance** - from server positions, with a tolerance for latency.
9. **After any yield** - check the balance and the state again.

Then act on server values only. The client sends an ID; price, damage and reward come from server config.

## Never in a remote

- A price, damage, reward or currency amount sent by the client
- A path or Instance of the client's choice that the server deletes or changes freely
- A client value that reaches `require`, `InsertService` or an asset ID
- One player's message relayed to everyone unchecked. The server is a gate, not a relay
- `RemoteFunction:InvokeClient` in important logic: the client may never answer

## Prompts, detectors, touches

They are remotes in disguise.

- `ClickDetector` has no server checks at all: not distance, not whether it is enabled.
- Only `ProximityPrompt.Triggered` has a server distance check. Its events can arrive while `Enabled` is false, and the client controls `HoldDuration`. Time a hold on the server if the time matters.
- `Touched` can be fired or suppressed by the client. Use spatial queries on the server for anything valuable.
- Anchor important interactables. An unanchored one can be carried to the exploiter through network ownership.

## Movement, combat, tools

- Competitive games: consider Server Authority (see the `roblox-partner` skill). It removes movement cheats instead of detecting them.
- Otherwise measure horizontal speed over time, with room for latency, jumps, vehicles and legitimate teleports. When in doubt return the player to the last valid position; do not kick on the first signal.
- Obby: checkpoints in order, and a minimum possible time.
- Weapons: the server checks ammo, fire rate, range, team and walls, and computes the damage.
- Moving parts that matter: `SetNetworkOwner(nil)`.
- The real inventory is server data. A `Tool` is only its appearance, because exploiters can re-parent tools.
- Leave `Workspace.RejectCharacterDeletions` on, and `ServerScriptService.LoadStringEnabled` off.

## Admin, secrets, places

- Check admin rights on the server on every command, by `UserId` or group rank. Log each command and who used it. Limit grants and bans, in case an admin's account is stolen.
- Keys and webhook addresses go in the secrets store, read with `HttpService:GetSecret` and limited to one domain. Never in a script or an attribute.
- Server logic, drop tables and unreleased content never go in a container that replicates. What reaches a client can be extracted, even when it is disabled.
- Secondary places: set Access Control to **Secure within universe only**. Kicking after the join is too late, because the content has already replicated.
- Do not carry currency or items in teleport data.
- Development happens in a separate private experience.

## Crashing the server

- Limit every costly action a client can trigger: cloning models, creating parts, pathfinding, data store calls, messages to everyone.
- Cap the instances each player can create, and remove them when the player leaves.
- No loop whose count comes from a client.
- Text that other players see goes through `TextService:FilterStringAsync`.
