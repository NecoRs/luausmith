---
name: roblox-data
description: Save player data and run an economy safely in a Roblox game. Use when the user works on data saving or loading, ProfileStore, DataStoreService, currency, shops, inventories, rewards, trading, developer products, game passes, leaderboards or data migration, or reports lost data, rollbacks, duplicated items or purchases that were not granted.
---

# Roblox data and economy

Lost data and duplicated items end games, so correctness comes before speed here. Reply in the user's language, briefly; keep code and technical terms in English.

## Load what fits

| Task | Read |
| --- | --- |
| Saving, loading, ProfileStore, limits, migration | `references/saving.md` |
| Currency, developer products, game passes | `references/purchases.md` |
| Trading, rare items, duplication | `references/trading.md` |

## Rules that never bend

1. One server module owns player data. No other system touches the store. Use the save library that the project already has; if it has none, write this module on `DataStoreService`, and do not add a library.
2. A failed load is not a new player. Kick with a clear message; never hand out default data that could later be saved.
3. One server at a time holds a player's data (session lock).
4. Check and take the money with no yield between them, and allow one operation per player at a time.
5. Nothing that a client sent is saved until it was checked. One value that cannot be saved makes the whole save fail, and the player returns to old data after giving items away.
6. A purchase is confirmed only after the save that contains it.
7. Deleting, resetting or migrating real data needs the user's yes, after a test on one account.

## Before you change an existing save system

Read which store, key and format the live game uses. Never swap the save system of a published game directly: propose a migration with a way back. Test in a separate experience or with a mock store, because Studio access to API services on the live game touches real players.
