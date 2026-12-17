# Luau style and idioms

## Header

```lua
--!strict
```

Every new script. `--!nonstrict` only for legacy code being migrated. Add `--!optimize 2` in hot server modules if profiling justifies it.

## Naming

| Kind | Case | Example |
| --- | --- | --- |
| ModuleScript table | PascalCase | `InventoryService` |
| Function / method | camelCase | `getItemById` |
| Local variable | camelCase | `playerData` |
| Constant | SCREAMING_SNAKE | `MAX_SLOTS` |
| Instance | PascalCase | `SwordTool` |
| Remote | Verb + noun | `RequestPurchase` |
| Attribute | PascalCase | `IsSprinting` |
| Type | PascalCase | `ItemStack` |

## Module skeleton

```lua
--!strict
local InventoryService = {}

local Players = game:GetService("Players")

export type ItemStack = { id: string, count: number }

local inventories: { [number]: { ItemStack } } = {}

function InventoryService.get(player: Player): { ItemStack }
	return inventories[player.UserId] or {}
end

function InventoryService.add(player: Player, id: string, count: number): boolean
	if count <= 0 then
		return false
	end
	local list = inventories[player.UserId]
	if not list then
		list = {}
		inventories[player.UserId] = list
	end
	list[#list + 1] = { id = id, count = count }
	return true
end

return InventoryService
```

## Do

- `task.wait()`, `task.spawn()`, `task.delay()` — never `wait`, `spawn`, `delay`.
- Generalized iteration when order does not matter: `for _, item in items do`.
- String interpolation: `` `Hello {player.Name}` ``.
- Early returns instead of nested `if`.
- Cache services at the top of the module.
- `Instance.new("Part")` → set properties → set `Parent` **last**.
- Attributes for replicated scalars: `part:SetAttribute("Health", 10)` is cheaper than a `NumberValue` and survives replication.
- `pcall` around anything touching the network: `DataStoreService`, `HttpService`, `MarketplaceService`.
- `table.freeze` for constant lookup tables.
- `warn` for recoverable problems, `error` for programmer mistakes.

## Don't

- `game:GetService` inside a loop or a `Heartbeat` handler.
- `:FindFirstChild(name, true)` in hot paths — it recurses.
- `while true do task.wait() end` for state that could be an event.
- Magic numbers scattered across files; put them in a `Config` module.
- Deep `require` chains between modules that need each other (circular requires fail silently or at runtime).

## Type pitfalls

- `FindFirstChild` returns `Instance?` — narrow it before use:

```lua
local part = model:FindFirstChild("Hitbox")
if not part or not part:IsA("BasePart") then
	return
end
-- part is now BasePart
```

- `::` casts are unchecked assertions. Prefer a real check.
- `table.find` on a typed array returns `number?`.

## Client/server split

A module in `shared/` must run on both sides. No `game.Players.LocalPlayer` there — it is `nil` on the server. Pass the player in as an argument.
