# Performance

## Targets

| Device | Frame budget | Notes |
| --- | --- | --- |
| Mid-range Android | 16.6 ms (60 fps) | The real target. Test here first. |
| Low-end Android | 33 ms (30 fps) | Acceptable floor for a complex game |
| Desktop | 16.6 ms | Easy mode; do not optimize against it |
| Console | 16.6 ms | Similar to desktop, but memory-constrained |

Server: keep the main thread under ~5 ms per frame. A server at 20 Hz tick with 30 ms of Lua work is already dropping.

## The big costs, in order

1. **Draw calls from unique parts.** 30 000 parts is 30 000 draw calls. Merge static geometry.
2. **Transparency and overlapping transparency.** Fill rate, especially on mobile.
3. **Particle emitters.** Each is a simulation; 50 emitters is a stutter.
4. **Humanoid count.** Every `Humanoid` runs state machine + physics. NPCs with Humanoids are expensive; use a single `Humanoid` per NPC and disable unneeded states.
5. **`while true do` loops.** A 60 Hz loop per system compounds.
6. **Instance churn.** Creating/destroying parts every frame causes GC spikes.

## Static geometry

- Union or mesh large decorative clusters; a wall of 200 bricks is 200 draw calls.
- `StreamingEnabled = true` on the workspace for large maps. Set `StreamingMinRadius` / `StreamingTargetRadius` deliberately.
- Use `Model:PivotTo` for moving groups, not per-part `CFrame` writes.

## Instance creation

```lua
-- bad: parent first, then set 6 properties (6 replication events)
local part = Instance.new("Part")
part.Parent = workspace
part.Size = Vector3.new(4, 1, 2)
part.Anchored = true
part.Color = Color3.new(0.2, 0.8, 0.3)

-- good: set everything, parent last (1 replication event)
local part = Instance.new("Part")
part.Size = Vector3.new(4, 1, 2)
part.Anchored = true
part.Color = Color3.new(0.2, 0.8, 0.3)
part.Parent = workspace
```

For pools of repeated objects (bullets, floating text, particles), create once and reuse:

```lua
local pool: { BasePart } = {}

local function acquire(): BasePart
	return table.remove(pool) or Instance.new("Part")
end

local function release(part: BasePart)
	part.Parent = nil
	table.insert(pool, part)
end
```

## Client loops

- UI updates: drive from events (`GetPropertyChangedSignal`, `RemoteEvent`), not `RenderStepped`.
- `RunService.RenderStepped` is for camera and input only. Gameplay logic goes in `Heartbeat`.
- Throttle: update HUD at 10 Hz, not 60.

```lua
local accumulator = 0
RunService.Heartbeat:Connect(function(dt)
	accumulator += dt
	if accumulator < 0.1 then return end
	accumulator = 0
	updateHud()
end)
```

## Physics

- Anchor everything that does not move. An unanchored decorative part is a physics body forever.
- `CanCollide = false` on props, foliage, particles.
- `CanTouch = false` and `CanQuery = false` on parts that never need touch or raycast events. This alone can double frame rate on dense maps.
- Collision groups: put players, NPCs, and props in separate groups; disable collisions between groups that never interact.
- Avoid `Touched` for continuous detection; use spatial queries or `GetPartBoundsInBox` on a timer.

## Rendering settings that matter

| Setting | Value | Effect |
| --- | --- | --- |
| `Lighting.Technology` | `Future` on desktop, `ShadowMap` on mobile | Future is expensive |
| `Lighting.GlobalShadows` | on | Off looks flat |
| Shadow-casting lights | ≤ 2-3 | Each is a shadow pass |
| `MaterialService` | `Use2022Materials` | Cheaper than legacy in some cases; test |
| `Terrain` | avoid for small maps | Voxel terrain is heavy; parts are cheaper |

## Measuring

- **MicroProfiler** (`F9` in Studio, or `Ctrl+F6`) — the only truth for frame time. Look for the biggest bar, fix that, repeat.
- **Developer Console** (`F9`) — memory, script performance, network.
- **Server**: `Stats` service, or log `os.clock()` deltas around suspect code.
- Always measure on a **real mid-range device** or with the Device Emulator set to a low-end profile, not on your dev machine.

## Budget table (starting point)

| Thing | Budget |
| --- | --- |
| Total parts (streamed in) | < 10 000 visible |
| Unique meshes | < 200 |
| Transparent parts overlapping | < 10 in view |
| Particle emitters active | < 20 |
| Lights with shadows | ≤ 3 |
| Server Lua per tick | < 5 ms |
| Client Lua per frame | < 4 ms |
| Remote calls per player per second | < 20 |

## Quick wins checklist

- [ ] `CanTouch = false` / `CanQuery = false` on static props.
- [ ] Anchor all decorative parts.
- [ ] Merge static geometry into meshes/unions.
- [ ] `StreamingEnabled` on large maps.
- [ ] Parent instances last.
- [ ] Object pools for repeated effects.
- [ ] HUD throttled to 10 Hz.
- [ ] No `while true do task.wait() end` polling where an event exists.
- [ ] Shadow-casting lights ≤ 3.
- [ ] Tested on low-end emulator, not just desktop.
