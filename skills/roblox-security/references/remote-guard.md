# RemoteGuard

A small ModuleScript for payload validation and per-player rate limiting. Use it in a project that has no equivalent, instead of writing a new one. Create it in `ServerScriptService` as a ModuleScript named `RemoteGuard`. It has no dependencies.

It covers the general checks in `attack-surface.md`: rate, type, numbers, strings and arrays. Permission, state and distance depend on the game, so write those in the handler.

```lua
--!strict
-- RemoteGuard: payload validation and per-player rate limiting for remotes.
-- Place in ServerScriptService (ModuleScript). No dependencies.
--
-- Usage:
--   local buyLimiter = RemoteGuard.newLimiter(5, 10) -- burst of 5, refilled over 10 seconds
--   BuyItem.OnServerEvent:Connect(function(player, itemId, quantity)
--       if not buyLimiter:allow(player.UserId) then return end
--       if not RemoteGuard.isShortString(itemId, 40) then return end
--       if not RemoteGuard.isIntegerInRange(quantity, 1, 99) then return end
--       -- now check ownership, state and distance, then use server-side prices
--   end)
--   Players.PlayerRemoving:Connect(function(player) buyLimiter:forget(player.UserId) end)

type Bucket = { tokens: number, last: number }

export type Limiter = {
	allow: (self: Limiter, userId: number) -> boolean,
	forget: (self: Limiter, userId: number) -> (),
}

local RemoteGuard = {}

-- NaN and infinity have type "number" but defeat range checks, so reject them first.
function RemoteGuard.isFinite(value: unknown): boolean
	return type(value) == "number" and math.isfinite(value)
end

function RemoteGuard.isNumberInRange(value: unknown, min: number, max: number): boolean
	return type(value) == "number" and math.isfinite(value) and value >= min and value <= max
end

function RemoteGuard.isIntegerInRange(value: unknown, min: number, max: number): boolean
	return type(value) == "number" and math.isfinite(value) and value % 1 == 0 and value >= min and value <= max
end

-- maxBytes counts bytes, not characters: one Arabic letter takes 2 bytes in UTF-8.
function RemoteGuard.isShortString(value: unknown, maxBytes: number): boolean
	return type(value) == "string" and #value > 0 and #value <= maxBytes and utf8.len(value) ~= nil
end

-- True only for a gap-free array of at most maxItems items that all pass isItemValid.
function RemoteGuard.isArrayOf(value: unknown, maxItems: number, isItemValid: (item: unknown) -> boolean): boolean
	if type(value) ~= "table" then
		return false
	end
	local count = 0
	for key, item in value :: { [unknown]: unknown } do
		count += 1
		if count > maxItems or not RemoteGuard.isIntegerInRange(key, 1, maxItems) or not isItemValid(item) then
			return false
		end
	end
	return count == #(value :: { unknown })
end

-- Token bucket: allows a burst of `capacity`, refilled evenly over `windowSeconds`.
-- `clock` is replaceable for tests.
function RemoteGuard.newLimiter(capacity: number, windowSeconds: number, clock: (() -> number)?): Limiter
	assert(capacity >= 1, "capacity must be at least 1")
	assert(windowSeconds > 0, "windowSeconds must be positive")

	local now = clock or os.clock
	local refillPerSecond = capacity / windowSeconds
	local buckets: { [number]: Bucket } = {}

	local limiter = {} :: Limiter

	function limiter.allow(_self: Limiter, userId: number): boolean
		local current = now()
		local bucket = buckets[userId]
		if not bucket then
			bucket = { tokens = capacity, last = current }
			buckets[userId] = bucket
		end

		bucket.tokens = math.min(capacity, bucket.tokens + (current - bucket.last) * refillPerSecond)
		bucket.last = current

		if bucket.tokens < 1 then
			return false
		end
		bucket.tokens -= 1
		return true
	end

	-- Call on PlayerRemoving, or the table grows for as long as the server lives.
	function limiter.forget(_self: Limiter, userId: number)
		buckets[userId] = nil
	end

	return limiter
end

return RemoteGuard
```
