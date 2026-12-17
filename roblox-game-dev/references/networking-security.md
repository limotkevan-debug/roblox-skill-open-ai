# Networking and security

## The mental model

**Every `RemoteEvent` and `RemoteFunction` is a public HTTP endpoint** that any player can call with any payload, as often as they want, from an executor. Your server is the only trusted machine.

## Validation pipeline (apply to every remote)

```lua
--!strict
local MAX_CALLS_PER_SECOND = 10

local lastCall: { [number]: number } = {}

local function rateLimited(player: Player): boolean
	local now = os.clock()
	local last = lastCall[player.UserId] or 0
	if now - last < 1 / MAX_CALLS_PER_SECOND then
		return true
	end
	lastCall[player.UserId] = now
	return false
end

local function handleBuy(player: Player, payload: any)
	-- 1. shape
	if type(payload) ~= "table" then return end
	if type(payload.id) ~= "string" or #payload.id > 64 then return end
	-- 2. rate
	if rateLimited(player) then return end
	-- 3. ownership / state (server truth)
	local profile = DataService.get(player)
	if not profile then return end
	-- 4. rules (server truth: price from Config, not from payload)
	local item = Config.Shop[payload.id]
	if not item then return end
	if profile.coins < item.price then return end
	-- 5. apply
	profile.coins -= item.price
	InventoryService.add(player, payload.id, 1)
	Net.State:FireClient(player, { coins = profile.coins })
end
```

Order matters: cheap checks first. A garbage payload should die in microseconds.

## What the client must never control

| Value | Why | Server does |
| --- | --- | --- |
| Position / velocity | Teleport, fly, clip through walls | `Humanoid:MoveTo` targets, sanity distance checks |
| `WalkSpeed` / `JumpPower` | Speed hacks | Set on server, never trust client write |
| Health / damage dealt | God mode, one-shot | Compute damage server-side from equipped tool + stats |
| Currency / inventory | Dupe, free items | Server owns the table; client only receives |
| Prices / rewards | Free purchases | Read from `Config` on server |
| Cooldowns | Spam abilities | Timestamp on server per player |
| Hit detection | Shoot through walls | Server raycast from a validated origin |

Movement is the hardest. A pragmatic guard:

```lua
local MAX_SPEED = 40 -- studs/s, generous vs WalkSpeed 16

task.spawn(function()
	while true do
		task.wait(1)
		for _, player in Players:GetPlayers() do
			local character = player.Character
			local root = character and character:FindFirstChild("HumanoidRootPart")
			if root and root.AssemblyLinearVelocity.Magnitude > MAX_SPEED then
				root.AssemblyLinearVelocity = root.AssemblyLinearVelocity.Unit * MAX_SPEED
			end
		end
	end
end)
```

Do not teleport players back on every tick — it fights legitimate lag and creates rubber-banding. Clamp, then investigate.

## RemoteFunction traps

- A client can **never return** from a `RemoteFunction` invoked by the server, and the server can **hang forever** waiting on a client that never responds. Never `InvokeClient` from the server for anything gameplay-critical.
- `InvokeServer` from the client can be spammed: it is a remote like any other, rate limit it.
- Prefer `RemoteEvent` + explicit response event for anything that can fail.

## Combat / hit validation

```lua
local function onHit(player: Player, target: Instance)
	-- never trust the target the client sent
	if not target or not target:IsA("Model") then return end
	local targetPlayer = Players:GetPlayerFromCharacter(target)
	if not targetPlayer or targetPlayer == player then return end

	local character = player.Character
	local root = character and character:FindFirstChild("HumanoidRootPart")
	local targetRoot = target:FindFirstChild("HumanoidRootPart")
	if not root or not targetRoot then return end

	local origin = root.Position
	local direction = (targetRoot.Position - origin)
	if direction.Magnitude > 20 then return end -- range check

	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = { character }
	local result = workspace:Raycast(origin, direction.Unit * 20, params)
	if not result or not result.Instance:IsDescendantOf(target) then return end

	-- apply damage server-side
end
```

## Common exploit vectors

| Vector | Symptom | Fix |
| --- | --- | --- |
| Remote spam | Server lag, free items | Rate limit + shape check |
| Client-set attributes | Infinite stats | Recompute from server tables |
| `Humanoid.WalkSpeed` write | Speed hack | Reapply server value; never read client value |
| Tool duplication | Economy inflation | Tools are server-created; validate `Backpack` count |
| `FireServer` with another player | Griefing | Always use `player` argument, never trust a `targetPlayer` field |
| `LoadCharacter` spam | Server stress | Cooldown per player |
| Unanchored part physics | Launch exploit | Anchor decorative parts; `CanCollide = false` for props |
| `HttpService` proxy | Data exfiltration | Never expose a remote that fetches arbitrary URLs |

## Teleport / cross-server

`TeleportService:TeleportAsync` with a reserved server for matchmaking. Never trust a `PlaceId` or `JobId` from the client — resolve it on the server from your own table.

## Logging

Log every rejected remote with the player and the reason, but **rate limit the log too** — a spammer can otherwise fill your output and hide real errors.

```lua
warn(`[net] reject {player.Name} kind={payload.kind} reason=shape`)
```

## Checklist before shipping

- [ ] Every remote validates shape, rate, ownership, and range.
- [ ] No price, reward, or cooldown value is read from the client.
- [ ] Damage and purchases are computed server-side.
- [ ] `InvokeClient` is not used for gameplay.
- [ ] Character movement is clamped, not trusted.
- [ ] Rejected calls are logged with a rate limit.
