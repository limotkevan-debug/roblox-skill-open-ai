# Architecture and project layout

## The only layout that scales

```text
src/
├── server/                 -- ServerScriptService
│   ├── init.server.luau    -- bootstrap: require services in order
│   └── services/
│       ├── PlayerService.luau
│       ├── DataService.luau
│       ├── EconomyService.luau
│       └── RoundService.luau
├── client/                 -- StarterPlayerScripts
│   ├── init.client.luau    -- bootstrap: require controllers
│   └── controllers/
│       ├── HudController.luau
│       └── InputController.luau
└── shared/                 -- ReplicatedStorage
    ├── config/
    │   └── Config.luau     -- every constant, price, balance number
    ├── net/
    │   └── Net.luau        -- remote definitions + typed helpers
    └── types.luau          -- shared type definitions
```

Rules:

- **`shared/` runs on both sides.** No `Players.LocalPlayer` in it, no server-only service.
- **One responsibility per module.** `DataService` saves; it does not know what a coin is.
- **Services are required once**, at the top of the entry script, in dependency order. Return the table, do not run logic at require time.
- **Controllers own UI.** Services never touch `PlayerGui`.

## Remote design: few, typed, named

Do not create one remote per action. Create a handful and discriminate on a `kind` field.

```lua
--!strict
-- shared/net/Net.luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

local folder = ReplicatedStorage:FindFirstChild("Net")
if not folder then
	folder = Instance.new("Folder")
	folder.Name = "Net"
	folder.Parent = ReplicatedStorage
end

local function getRemote(name: string, class: "RemoteEvent" | "RemoteFunction"): any
	local existing = folder:FindFirstChild(name)
	if existing then
		return existing
	end
	if not RunService:IsServer() then
		return folder:WaitForChild(name, 10)
	end
	local remote = Instance.new(class)
	remote.Name = name
	remote.Parent = folder
	return remote
end

local Net = {
	Action = getRemote("Action", "RemoteEvent"),      -- client -> server intent
	State = getRemote("State", "RemoteEvent"),        -- server -> client sync
	Query = getRemote("Query", "RemoteFunction"),     -- rare, cached reads
}

return Net
```

`Action` payload is always a table: `{ kind = "buy", id = "speed_boost" }`.

## Client → server: intent only

```lua
-- client
Net.Action:FireServer({ kind = "buy", id = "speed_boost" })

-- server
Net.Action.OnServerEvent:Connect(function(player, payload)
	-- validate payload shape FIRST, then dispatch
	if type(payload) ~= "table" or type(payload.kind) ~= "string" then
		return
	end
	local handler = ActionHandlers[payload.kind]
	if handler then
		handler(player, payload)
	end
end)
```

Never send a price, a reward amount, or a target player's currency from the client.

## Server → client: state, not instructions

Send the new state; let the client render it.

```lua
Net.State:FireClient(player, { coins = 120, level = 3 })
```

If you need many fields, send a diff, not the whole profile, once the profile is large.

## Bootstrap order

```lua
--!strict
-- server/init.server.luau
local DataService = require(script.services.DataService)
local EconomyService = require(script.services.EconomyService)
local PlayerService = require(script.services.PlayerService)

DataService.start()
EconomyService.start()   -- depends on DataService
PlayerService.start()    -- depends on both
```

`start()` functions connect events and return. Nothing blocks the main thread.

## Rojo

`default.project.json` maps `src/` into the DataModel:

```json
{
  "name": "MyGame",
  "tree": {
    "$className": "DataModel",
    "ServerScriptService": {
      "$path": "src/server"
    },
    "ReplicatedStorage": {
      "$path": "src/shared"
    },
    "StarterPlayer": {
      "StarterPlayerScripts": {
        "$path": "src/client"
      }
    }
  }
}
```

Use `rojo serve` + the Rojo Studio plugin. Commit the project file. Never edit scripts only in Studio if the repo is the source of truth — the next sync overwrites them.

## Module pattern

```lua
--!strict
local DataService = {}

local Players = game:GetService("Players")
local profiles: { [number]: any } = {}

function DataService.start()
	Players.PlayerAdded:Connect(function(player)
		-- load
	end)
	Players.PlayerRemoving:Connect(function(player)
		-- save
	end)
end

return DataService
```

No top-level side effects beyond service lookups. Tests and tools can require the module safely.
