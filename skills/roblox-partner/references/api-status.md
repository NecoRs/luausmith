# Platform status

**Checked 2026-12-23** on the official pages: engine docs for Studio 0.751, weekly updates to December 14, the December 18 recap, luau.org. Older than about a month? Check again with the `roblox-updates` skill before you rely on it.

DevForum links are `https://devforum.roblox.com/t/<number>`.

## Deadlines that break games

| Date | Change | Do |
| --- | --- | --- |
| 2027-01-21 | `GetProductInfoAsync()` stops filling `ProductId` for assets and game passes. Developer products and `receiptInfo.ProductId` are not affected (5027988) | Use the ID you passed in |
| May 2027 | Platform-integrated chat becomes required. Scripts can no longer read message text; `OnIncomingMessage`, `Player.Chatted` and custom chat rendering stop being useful (4948433, `/docs/chat/platform-integrated-chat`) | Build commands on `TextChatCommand` and windows on `TextChannelWindow` now |
| Past: 2026-05-29 | Selling another game's passes and developer products ended (4618396) | Donations go through `PromptRobuxTransferAsync` and its receipts |

## Use this, not that

| Do not start with | Use | Status |
| --- | --- | --- |
| `ContextActionService:BindAction` | Input Action System | Released 2026-06-11 (4678416). `BindAction` is planned for deprecation, not yet deprecated |
| `TeleportService:Teleport`, `ReserveServer`, `TeleportToPrivateServer`, `TeleportPartyAsync` | `TeleportAsync` from the server | Old ones deprecated |
| `MarketplaceService:GetProductInfo` | `GetProductInfoAsync` | Old one deprecated |
| `Player:LoadCharacter` | `LoadCharacterAsync` | Old one deprecated |
| `BadgeService:CheckUserBadgesAsync` | `GetUserBadgesAsync` | Deprecated in 751, December 2026 |
| `ProcessReceipt` in new code | `BindReceiptHandler` | Both work; a bound handler wins |
| The separate open-source Studio MCP server | The MCP server built into Studio | Old one no longer developed |
| Per-server data store budgets | Per-experience budgets | Live 2026-07-29 (4739240) |
| Hand-written buffer encoders | `SerializationService:SerializeValue` | Released December 2026 (5035493) |

## Released

- **Server Authority** - 2026-07-09 (4727993); less input latency and a client visualizer on 2026-12-16 (5035614). Details in `server-authority.md`.
- **New type solver** - general release announced 2025-11-20 (4084991). Strict-mode scripts opt in with `Workspace.UseNewLuauTypeSolver`. The announcement keeps the old engine only through 2026.
- **`const` variables** - in the Roblox docs (`/docs/luau/variables`).
- **Require aliases**, short names for long module paths - 2026-12-07 (5022154).
- **Teleports testable in Studio** with `TeleportAsync` - 2026-11-05 (4977640).
- **`CreateAssetAsync` and `CreateAssetVersionAsync`** for plugins, MCP and Open Cloud - December 2026 (5035325).
- **Device Trust API** - 2026-10-27, Android and Web first (4961129). Other platforms report `Unknown`, so never treat `Unknown` as cheating.

## Not ready for a live game

- **`export` values and cyclic requires** - Studio Beta since 2026-11-12 (4988432), although Luau itself has them. Keep returning a table.
- **`if local` bindings** - in Luau (recap of 2026-12-18). Not found in the Roblox docs, so availability in Roblox is unconfirmed.
- **Luau classes** - experimental.
- **Headless Studio** - Early Access since 2026-12-18, by application (5038555).
- **Improved Navigation** for pathfinding - Early Access (5035446).
- **UIBlur** and **High-Fidelity Motion** - Studio Beta (5025072, 5023799).

## Announced only

From the Creator Roadmap, fall 2026 (4880208), with target dates that can move: built-in player data management with session locking and transactions (early 2027), QueueService (early 2027), serverless compute functions (early 2027), place branching and merging (early 2027). Do not design around them; keep the data layer behind one module, so that it can be replaced.

## Official sources that disagree

| Topic | Conflict | Rely on |
| --- | --- | --- |
| Server Authority status | The network-ownership guide says beta; the announcement says full release | Announcement, newer |
| `Tool` under Server Authority | Announcement: "fully supported". Guide: "aren't fully supported", and `EquipTool` cannot be called inside the simulation | Test the exact use. Inside `BindToSimulation`, follow the guide |
| `BindToSimulation` default rate | The enum page says `Hz60` is the default; the change is still listed as Pending | Pass the frequency explicitly |
