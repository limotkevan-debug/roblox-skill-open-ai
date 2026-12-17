# Data persistence

## Rules

1. **`UpdateAsync`, never `SetAsync`.** `SetAsync` overwrites a save that another server may have just written.
2. **One save per player, keyed by `UserId`.** Never by name.
3. **Session lock** so two servers cannot write the same profile.
4. **`BindToClose`** with a bounded wait so shutdown does not lose saves.
5. **Retry with backoff** on every DataStore call.
6. **Version the schema** so you can migrate old saves.

## Session-locked profile module

```lua
--!strict
local DataService = {}

local DataStoreService = game:GetService("DataStoreService")
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local store = DataStoreService:GetDataStore("PlayerProfile_v1")
local SESSION_LOCK_TTL = 60 -- seconds

local profiles: { [number]: any } = {}
local loaded: { [number]: boolean } = {}

local DEFAULT_PROFILE = {
	version = 1,
	coins = 0,
	level = 1,
	xp = 0,
	inventory = {},
}

local function deepCopy<T>(value: T): T
	if type(value) ~= "table" then
		return value
	end
	local copy = {}
	for key, item in value :: any do
		copy[key] = deepCopy(item)
	end
	return copy :: any
end

local function retry<T>(fn: () -> T, attempts: number): (boolean, T?)
	for attempt = 1, attempts do
		local ok, result = pcall(fn)
		if ok then
			return true, result
		end
		warn(`[data] attempt {attempt} failed: {result}`)
		task.wait(2 ^ attempt)
	end
	return false, nil
end

function DataService.load(player: Player)
	local key = `player_{player.UserId}`
	local ok, data = retry(function()
		return store:UpdateAsync(key, function(old)
			old = old or deepCopy(DEFAULT_PROFILE)
			if old.__lock and os.time() - old.__lock < SESSION_LOCK_TTL then
				return nil -- another server holds the lock
			end
			old.__lock = os.time()
			return old
		end)
	end, 4)

	if not ok or data == nil then
		warn(`[data] could not load {player.Name}`)
		player:Kick("Could not load your data. Please rejoin.")
		return
	end

	profiles[player.UserId] = data
	loaded[player.UserId] = true
end

function DataService.get(player: Player)
	return profiles[player.UserId]
end

function DataService.save(player: Player, release: boolean?)
	local profile = profiles[player.UserId]
	if not profile then
		return
	end
	local key = `player_{player.UserId}`
	local snapshot = deepCopy(profile)
	if release then
		snapshot.__lock = nil
	end
	retry(function()
		return store:UpdateAsync(key, function()
			return snapshot
		end)
	end, 3)
end

function DataService.start()
	Players.PlayerAdded:Connect(function(player)
		DataService.load(player)
	end)

	Players.PlayerRemoving:Connect(function(player)
		DataService.save(player, true)
		profiles[player.UserId] = nil
		loaded[player.UserId] = nil
	end)

	game:BindToClose(function()
		if RunService:IsStudio() then
			return
		end
		local pending = 0
		for _, player in Players:GetPlayers() do
			pending += 1
			task.spawn(function()
				DataService.save(player, true)
				pending -= 1
			end)
		end
		local deadline = os.clock() + 20
		while pending > 0 and os.clock() < deadline do
			task.wait(0.1)
		end
	end)

	-- autosave
	task.spawn(function()
		while true do
			task.wait(120)
			for _, player in Players:GetPlayers() do
				DataService.save(player, false)
			end
		end
	end)
end

return DataService
```

## What to save

| Save | Do not save |
| --- | --- |
| Currency, level, XP | `Humanoid` state |
| Inventory, equipped items | Position (unless a base-building game needs it) |
| Unlocks, quest progress | UI state |
| Settings (volume, keybinds) | Transient buffs (they should expire on rejoin) |
| Timestamps (last login, daily reward) | Anything reconstructible from config |

Keep the profile under a few KB. DataStore value limit is ~4 MB but reading and writing that per player per autosave is a mistake.

## Schema versioning

```lua
local MIGRATIONS = {
	[1] = function(profile) profile.stamina = 100 return profile end,
	[2] = function(profile) profile.pets = {} return profile end,
}

local function migrate(profile)
	local version = profile.version or 1
	while MIGRATIONS[version] do
		profile = MIGRATIONS[version](profile)
		version += 1
		profile.version = version
	end
	return profile
end
```

Run `migrate` right after load, before the profile is used.

## Studio vs live

- In Studio, `DataStoreService` works only with **API access enabled** in Game Settings, and it writes to the live store. Use a `RunService:IsStudio()` branch to swap in an in-memory mock while developing.
- Never test destructive migrations against the live store.

```lua
local function getStore()
	if RunService:IsStudio() then
		return MockStore -- in-memory, same interface
	end
	return DataStoreService:GetDataStore("PlayerProfile_v1")
end
```

## Ordering guarantees

- Loads happen in `PlayerAdded`; anything that reads the profile must **wait** for it:

```lua
local function waitForProfile(player: Player): any
	local timeout = os.clock() + 10
	while not DataService.get(player) and os.clock() < timeout do
		task.wait(0.1)
	end
	return DataService.get(player)
end
```

- Save on `PlayerRemoving` **and** `BindToClose`. Both can fire.
- Session lock TTL must be longer than the worst-case save time, or a crashed server releases the lock while still writing.

## Failure policy

| Failure | Action |
| --- | --- |
| Load fails after retries | Kick with a clear message; do not start with a default profile (it will overwrite real data) |
| Save fails on leave | Retry; if it still fails, the next session's load will use the last good save |
| Lock held by another server | Wait and retry; if it persists, kick |
| Profile is corrupt | Back up the raw value under `player_<id>_corrupt_<timestamp>`, then load default |

Never silently load defaults on a failed read. That is how players lose everything.
