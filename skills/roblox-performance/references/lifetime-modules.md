# Lifetime modules

Three small ModuleScripts for projects that have no cleanup library. If the project already uses Trove, Janitor or Maid, use that and do not add these. Put them in `ReplicatedStorage.Shared`. Add `BudgetedLoop` only when many objects really update all the time.

Status: tested outside Studio against a simulation of the Roblox API, not yet run in Studio. Say so to the user, run them in the project's playtest, and report the result.

## Cleaner

```lua
--!strict
-- Owns everything that one system, player or character creates, and releases all of it once.
local RunService = game:GetService("RunService")

export type Job = RBXScriptConnection | Instance | thread | (() -> ())

local Cleaner = {}
Cleaner.__index = Cleaner

type Fields = { _jobs: { Job }, _destroyed: boolean }
export type Cleaner = typeof(setmetatable({} :: Fields, Cleaner))

local IS_STUDIO = RunService:IsStudio()
local SIDE = if RunService:IsServer() then "Server" else "Client"
local liveCleaners = 0
local liveJobs = 0
local publishQueued = false

-- Studio only: exposes the live counts as attributes, so that a leak test can read them.
local function publish()
	if not IS_STUDIO or publishQueued then
		return
	end
	publishQueued = true
	task.defer(function()
		publishQueued = false
		script:SetAttribute(`Live{SIDE}Cleaners`, liveCleaners)
		script:SetAttribute(`Live{SIDE}Jobs`, liveJobs)
	end)
end

local function cancelThread(job: thread)
	if coroutine.status(job) == "suspended" then
		task.cancel(job)
	elseif coroutine.status(job) ~= "dead" then
		-- A running thread cannot cancel itself: do it at its next yield.
		task.defer(function()
			if coroutine.status(job) == "suspended" then
				task.cancel(job)
			end
		end)
	end
end

local function release(job: Job)
	if typeof(job) == "RBXScriptConnection" then
		job:Disconnect()
	elseif typeof(job) == "Instance" then
		job:Destroy()
	elseif type(job) == "thread" then
		cancelThread(job)
	elseif type(job) == "function" then
		job()
	end
end

-- One failing job must not stop the others from being released.
local function releaseSafely(job: Job)
	local ok, problem = pcall(release :: any, job)
	if not ok then
		warn(`[Cleaner] cleanup failed: {problem}`)
	end
end

function Cleaner.create(): Cleaner
	liveCleaners += 1
	publish()
	return setmetatable({ _jobs = {}, _destroyed = false } :: Fields, Cleaner)
end

-- Takes ownership of a job and returns it. After destroy() the job is released at once,
-- which covers code that yielded while the player left.
function Cleaner.add<T>(self: Cleaner, job: T): T
	if self._destroyed then
		releaseSafely(job :: any)
		return job
	end
	table.insert(self._jobs, job :: any)
	liveJobs += 1
	publish()
	return job
end

-- Releases one job early. Use it for short-lived jobs in a long-lived cleaner.
function Cleaner.remove(self: Cleaner, job: any)
	local index = table.find(self._jobs, job)
	if index then
		table.remove(self._jobs, index)
		liveJobs -= 1
		publish()
		releaseSafely(job)
	end
end

function Cleaner.destroy(self: Cleaner)
	if self._destroyed then
		return
	end
	self._destroyed = true
	liveCleaners -= 1
	local job = table.remove(self._jobs)
	while job do
		liveJobs -= 1
		releaseSafely(job)
		job = table.remove(self._jobs)
	end
	publish()
end

return Cleaner
```

## PlayerLifetime

Works on the server and on the client. It needs `Cleaner` next to it.

```lua
--!strict
-- Gives each player and each character a Cleaner that ends exactly when they do.
local Players = game:GetService("Players")

local Cleaner = require(script.Parent.Cleaner)

type Cleaner = Cleaner.Cleaner
type CharacterEntry = { model: Model, cleaner: Cleaner }

local PlayerLifetime = {}

-- Returns a function that stops observing and releases everything.
function PlayerLifetime.observe(
	onPlayer: (player: Player, cleaner: Cleaner) -> (),
	onCharacter: ((player: Player, character: Model, cleaner: Cleaner) -> ())?
): () -> ()
	local playerCleaners: { [Player]: Cleaner } = {}
	local characters: { [Player]: CharacterEntry } = {}

	local function endCharacter(player: Player, model: Model?)
		local entry = characters[player]
		if entry and (model == nil or entry.model == model) then
			characters[player] = nil
			entry.cleaner:destroy()
		end
	end

	local function startCharacter(player: Player, model: Model)
		local entry = characters[player]
		if not onCharacter or not playerCleaners[player] or (entry and entry.model == model) then
			return
		end
		endCharacter(player)
		local cleaner = Cleaner.create()
		characters[player] = { model = model, cleaner = cleaner }
		task.spawn(onCharacter, player, model, cleaner)
	end

	local function endPlayer(player: Player)
		endCharacter(player)
		local cleaner = playerCleaners[player]
		if cleaner then
			playerCleaners[player] = nil
			cleaner:destroy()
		end
	end

	local function startPlayer(player: Player)
		if playerCleaners[player] then
			return
		end
		local cleaner = Cleaner.create()
		playerCleaners[player] = cleaner
		cleaner:add(player.CharacterAdded:Connect(function(model: Model)
			startCharacter(player, model)
		end))
		cleaner:add(player.CharacterRemoving:Connect(function(model: Model)
			endCharacter(player, model)
		end))
		task.spawn(onPlayer, player, cleaner)
		if player.Character then
			startCharacter(player, player.Character)
		end
	end

	local added = Players.PlayerAdded:Connect(startPlayer)
	local removing = Players.PlayerRemoving:Connect(endPlayer)
	for _, player in Players:GetPlayers() do
		startPlayer(player)
	end

	return function()
		added:Disconnect()
		removing:Disconnect()
		local player = next(playerCleaners)
		while player do
			endPlayer(player)
			player = next(playerCleaners)
		end
	end
end

return PlayerLifetime
```

## BudgetedLoop

```lua
--!strict
-- One Heartbeat connection for many items: each item runs at most every `interval` seconds,
-- and one frame starts no new item after `budget` seconds of work.
local RunService = game:GetService("RunService")

local BudgetedLoop = {}
BudgetedLoop.__index = BudgetedLoop

export type Config<T> = {
	interval: number,
	budget: number,
	step: (item: T, elapsed: number) -> (), -- must not yield
}

function BudgetedLoop.create<T>(config: Config<T>)
	return setmetatable({
		_config = config,
		_items = {} :: { T },
		_indexOf = {} :: { [T]: number },
		_lastRun = {} :: { [T]: number },
		_cursor = 1,
		_connection = nil :: RBXScriptConnection?,
	}, BudgetedLoop)
end

function BudgetedLoop._run(self: any)
	local config = self._config
	local items = self._items
	local start = os.clock()
	local remaining = #items
	while remaining > 0 and #items > 0 do
		remaining -= 1
		if self._cursor > #items then
			self._cursor = 1
		end
		local index = self._cursor
		local item = items[index]
		self._cursor = index + 1
		local elapsed = start - self._lastRun[item]
		if elapsed >= config.interval then
			self._lastRun[item] = start
			local ok, problem = pcall(config.step, item, elapsed)
			if not ok then
				warn(`[BudgetedLoop] step failed: {problem}`)
			end
			if items[index] ~= item then
				self._cursor = index -- the step removed an item: another one now has this place
			end
			if os.clock() - start >= config.budget then
				return
			end
		end
	end
end

function BudgetedLoop.add(self: any, item: any)
	if self._indexOf[item] then
		return
	end
	table.insert(self._items, item)
	self._indexOf[item] = #self._items
	-- A random phase keeps items that were added together from running in the same frame.
	self._lastRun[item] = os.clock() - math.random() * self._config.interval
	if not self._connection then
		self._connection = RunService.Heartbeat:Connect(function()
			BudgetedLoop._run(self)
		end)
	end
end

function BudgetedLoop.remove(self: any, item: any)
	local index = self._indexOf[item]
	if not index then
		return
	end
	local last = table.remove(self._items)
	if last ~= item then
		self._items[index] = last
		self._indexOf[last] = index
	end
	self._indexOf[item] = nil
	self._lastRun[item] = nil
	-- No items: no per-frame cost.
	if #self._items == 0 and self._connection then
		self._connection:Disconnect()
		self._connection = nil
	end
end

function BudgetedLoop.destroy(self: any)
	while #self._items > 0 do
		self:remove(self._items[#self._items])
	end
end

return BudgetedLoop
```

## Example

A Script in `ServerScriptService`:

```lua
--!strict
local CollectionService = game:GetService("CollectionService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Shared = ReplicatedStorage:WaitForChild("Shared")
local BudgetedLoop = require(Shared.BudgetedLoop)
local PlayerLifetime = require(Shared.PlayerLifetime)

local lastHit: { [Player]: number } = {}

PlayerLifetime.observe(function(player, cleaner)
	lastHit[player] = 0
	cleaner:add(function()
		lastHit[player] = nil
	end)
end, function(_player, character, cleaner)
	local humanoid = character:WaitForChild("Humanoid", 10)
	if not (humanoid and humanoid:IsA("Humanoid")) then
		return
	end
	-- If the character died during the wait, add() disconnects this at once.
	cleaner:add(humanoid.Died:Connect(function()
		print("died")
	end))
end)

-- 5 decisions per second for each NPC, at most about 1 ms of work per frame for all of them.
local npcLoop = BudgetedLoop.create({
	interval = 0.2,
	budget = 0.001,
	step = function(npc: Model, _elapsed: number)
		npc:SetAttribute("Thinking", true)
	end,
})
for _, npc in CollectionService:GetTagged("Npc") do
	if npc:IsA("Model") then
		npcLoop:add(npc)
	end
end
CollectionService:GetInstanceRemovedSignal("Npc"):Connect(function(npc)
	npcLoop:remove(npc)
end)
```

Do not add short-lived jobs to a long-lived cleaner without `remove`: that is a leak too. Saving player data stays in the data module, not in a cleaner.
