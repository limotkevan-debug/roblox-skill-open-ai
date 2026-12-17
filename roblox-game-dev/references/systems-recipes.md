# System recipes

Correct starting points for the systems every Roblox game needs. Copy, then adapt names to `Config`.

## Currency / economy

Server-only table, client only receives state.

```lua
--!strict
local EconomyService = {}

local Net = require(game:GetService("ReplicatedStorage").shared.net.Net)
local Config = require(game:GetService("ReplicatedStorage").shared.config.Config)
local DataService = require(script.Parent.DataService)

function EconomyService.get(player: Player): number
	local profile = DataService.get(player)
	return profile and profile.coins or 0
end

function EconomyService.add(player: Player, amount: number): boolean
	if amount <= 0 then return false end
	local profile = DataService.get(player)
	if not profile then return false end
	profile.coins += amount
	Net.State:FireClient(player, { coins = profile.coins })
	return true
end

function EconomyService.spend(player: Player, amount: number): boolean
	if amount <= 0 then return false end
	local profile = DataService.get(player)
	if not profile or profile.coins < amount then return false end
	profile.coins -= amount
	Net.State:FireClient(player, { coins = profile.coins })
	return true
end

return EconomyService
```

## Shop (game pass + product)

```lua
--!strict
local MarketplaceService = game:GetService("MarketplaceService")
local Players = game:GetService("Players")

local Config = require(game:GetService("ReplicatedStorage").shared.config.Config)
local DataService = require(script.Parent.DataService)

local ShopService = {}

function ShopService.ownsPass(player: Player, passId: number): boolean
	local ok, owns = pcall(function()
		return MarketplaceService:UserOwnsGamePassAsync(player.UserId, passId)
	end)
	return ok and owns == true
end

function ShopService.start()
	MarketplaceService.ProcessReceipt = function(receipt)
		local player = Players:GetPlayerByUserId(receipt.PlayerId)
		if not player then
			return Enum.ProductPurchaseDecision.NotProcessedYet
		end

		-- idempotency: ignore a receipt already applied
		local profile = DataService.get(player)
		if not profile then
			return Enum.ProductPurchaseDecision.NotProcessedYet
		end
		if profile.appliedReceipts and profile.appliedReceipts[receipt.PurchaseId] then
			return Enum.ProductPurchaseDecision.PurchaseGranted
		end

		local product = Config.Products[receipt.ProductId]
		if not product then
			return Enum.ProductPurchaseDecision.NotProcessedYet
		end

		-- grant server-side
		if product.kind == "coins" then
			profile.coins += product.amount
		elseif product.kind == "item" then
			table.insert(profile.inventory, product.itemId)
		end

		profile.appliedReceipts = profile.appliedReceipts or {}
		profile.appliedReceipts[receipt.PurchaseId] = true

		-- persist before granting the decision
		DataService.save(player, false)
		return Enum.ProductPurchaseDecision.PurchaseGranted
	end
end

return ShopService
```

`ProcessReceipt` must be **idempotent** and must **save before returning `PurchaseGranted`**, or the player can lose the purchase on a crash.

## Daily reward

```lua
local DAY = 86400

function DailyService.claim(player: Player): boolean
	local profile = DataService.get(player)
	if not profile then return false end
	local now = os.time()
	local last = profile.lastDaily or 0
	if now - last < DAY then
		return false
	end
	profile.lastDaily = now
	profile.coins += Config.DailyReward
	Net.State:FireClient(player, { coins = profile.coins })
	return true
end
```

Use server time (`os.time()`), never client time.

## Leaderboard (per-server, cheap)

```lua
local leaderstats = Instance.new("Folder")
leaderstats.Name = "leaderstats"
leaderstats.Parent = player

local coins = Instance.new("IntValue")
coins.Name = "Coins"
coins.Value = EconomyService.get(player)
coins.Parent = leaderstats
```

For global leaderboards use an `OrderedDataStore` updated every few minutes, and render the cached result — never query it per player join.

## Round system

```lua
--!strict
local RoundService = {}

local Players = game:GetService("Players")
local Config = require(game:GetService("ReplicatedStorage").shared.config.Config)

local state = "Waiting"
local timeLeft = Config.IntermissionTime

local function setState(newState: string)
	state = newState
	Net.State:FireAllClients({ roundState = newState, timeLeft = timeLeft })
end

function RoundService.start()
	task.spawn(function()
		while true do
			setState("Intermission")
			timeLeft = Config.IntermissionTime
			while timeLeft > 0 do
				task.wait(1)
				timeLeft -= 1
			end

			local participants = Players:GetPlayers()
			if #participants < Config.MinPlayers then
				continue
			end

			setState("Playing")
			timeLeft = Config.RoundTime
			while timeLeft > 0 do
				task.wait(1)
				timeLeft -= 1
			end

			setState("Ending")
			task.wait(5)
		end
	end)
end

return RoundService
```

One authoritative loop. Clients only render `roundState`.

## Matchmaking (teleport to reserved server)

```lua
local TeleportService = game:GetService("TeleportService")
local Players = game:GetService("Players")

local function startMatch(players: { Player })
	local code = TeleportService:ReserveServer(game.PlaceId)
	for _, player in players do
		TeleportService:TeleportToPrivateServer(game.PlaceId, code, { player })
	end
end
```

Never accept a `PlaceId` or reserved code from the client.

## NPC with minimal cost

- One `Humanoid` per NPC, `HumanoidStateType` reduced to what is needed.
- No `Humanoid` at all for static NPCs — animate a mesh with `TweenService`.
- Cap NPC count; despawn far ones.
- `CanQuery = false` on NPC parts that are never raycast.

## Inventory UI (client)

- Server sends the inventory table on change.
- Client renders from that table into a `UIListLayout` inside a `ScrollingFrame`.
- Reuse item frames; do not rebuild the whole list on every change.

## Config module (single source of numbers)

```lua
--!strict
return {
	IntermissionTime = 15,
	RoundTime = 180,
	MinPlayers = 2,
	DailyReward = 50,
	Shop = {
		speed_boost = { price = 100, kind = "pass", id = 123456 },
	},
	Products = {
		[987654] = { kind = "coins", amount = 500 },
	},
}
```

Prices, times, and rewards live here. The client may read `Config` for display, but the server re-reads it for truth.
