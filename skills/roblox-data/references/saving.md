# Saving

Sources: `https://create.roblox.com/docs/cloud-services/data-stores` and the ProfileStore documentation. Checked 2026-12-27.

## Choice

ProfileStore (publisher and version in the `roblox-partner` skill's library list) for player data in most games. Roblox's own sample at `/docs/cloud-services/data-stores/player-data-purchasing` is a reference to read, not a finished module. DataStore2 is legacy. Roblox announced built-in session locking for early 2027, so keep the data layer behind one module.

## ProfileStore

Server only. Read the module in the project before writing against it.

On join:

- `StartSessionAsync` with a key from the `UserId`, and a `Cancel` function that returns true once the player has left.
- `nil` means that the session did not start: kick with a clear message.
- `AddUserId`, then `Reconcile`, then connect `OnSessionEnd` to drop the record and kick the player.
- If the player left while it loaded, call `EndSession` at once.

During play:

- Before each change check `IsActive`, with no yield between the check and the change.
- The library saves on an interval and at shutdown. Do not add a second autosave or shutdown save.
- Do not use DataStoreService on the same keys.

On leave: `EndSession` in `PlayerRemoving`.

In tests: the store's `Mock` version. `RemoveAsync` deletes for good and needs the user's yes.

## What can be saved

Numbers, strings, booleans and plain tables. These make a save fail or damage it: an Instance, a `Vector3` or other Roblox type, a NaN key or value, a table that mixes named and numbered keys, a string that is not valid UTF-8, more than 4 MB.

- Prefer to save an ID from your own table instead of the text a client sent.
- Free text such as a pet name: limit the length, check `utf8.len`, then filter before anyone sees it.
- Settings are data too: fixed names, a type and a range for each.
- Cap every list that grows with play.
- Save the result of a rare random reward before showing it, or players leave and roll again.
- Log each failed save with the `UserId` and the reason. Repeats from one player are a sign of abuse.

## Without a library

- `UpdateAsync` when the write depends on the old value. The session lock is written in the same `UpdateAsync` that reads the data. Return `nil` to cancel. The callback must not yield.
- Retry with growing delays, in order per key. A late retry of an old write overwrites newer data, and a failed call may still have been written.
- `game:BindToClose` saves all players in parallel, with a time limit.
- Save on an interval with a random offset per player, on leave, at shutdown and at purchase.

## Format changes

Keep a `Version` number, and migrate step by step with pure functions. Keep old fields for one release. Player keys follow one pattern, so that deletion requests can be automated.

## Limits

Budgets are per experience and shared with Open Cloud. Older advice that gives "60 + players x 10" per server is out of date.

| Standard store, requests per minute | Limit |
| --- | --- |
| Read | 300 + concurrentUsers x 40 |
| Write | 300 + concurrentUsers x 20 |
| List | 300 + concurrentUsers x 2 |
| Remove | 300 + concurrentUsers x 40 |

`UpdateAsync` spends from both read and write. A value holds 4,194,304 characters at most. Names and keys: 50 characters. Check the numbers again before designing near them.

## Which service

| Need | Use |
| --- | --- |
| Permanent player data | DataStore |
| Leaderboard | OrderedDataStore, refreshed on an interval |
| Queue, matchmaking, short-lived shared state | MemoryStore; items expire |
| Tell all servers | MessagingService: best effort, never the only copy of something valuable |
| Secrets | Secrets store with `HttpService:GetSecret`, never a script |
