---
name: Roblox Game Development
description: Build, debug, optimize and ship Roblox experiences (Luau, Roblox Studio, Rojo). Use for gameplay systems, client-server architecture, DataStore persistence, monetization, performance budgets, exploit-proofing, and launch checklists.
---

# Roblox game development

Target: an experience that is **fun in the first 60 seconds**, **cannot be trivially exploited**, and **holds 60 fps on a mid-range Android**.

## 0. Before writing code

Pin these five facts. Ask only for what you cannot infer from the repository or the request:

| Question | Why it decides everything |
| --- | --- |
| Genre + core loop | Every system serves it |
| Target device | Mobile-first changes UI, input and budgets |
| Players per server | 1 = progression game, 12-30 = social, 50 = sandbox chaos |
| Monetization | Passes / products / none changes the economy |
| Art style | Low-poly flat is cheap and readable; realistic is expensive |

Write the loop as one sentence:

> The player **does X**, earns **Y**, spends Y on **Z**, which makes X better.

If the sentence does not hold, stop and read `references/game-design.md` before writing a line of Luau.

## 1. Non-negotiables

**Server authority.** The client sends *intent*; the server decides. Anything the client owns (position, health, currency, inventory) is validated or recomputed server-side.

**Every remote is a public API.** Assume a player calls it 1000 times per second with garbage. Shape check → rate limit → ownership check → range check → apply.

**`--!strict` everywhere.** Luau types catch what Roblox's silent `nil` hides.

**Nothing per-frame that can be event-driven.** No `while true do` for UI or state.

**Data must survive.** `UpdateAsync` + retry + session lock + `BindToClose`.

**Budget before features.** A 30 000-part map runs at 20 fps on a phone. Check `references/performance.md` before adding a system.

## 2. Workflow

1. **Skeleton** — Rojo project, folder layout, one server entry script, one client entry script, shared modules. See `references/architecture.md` and `assets/default.project.json`.
2. **Loop prototype** — the smallest version of X → Y → Z a player can do twice. No polish, no saving.
3. **Playtest with 2+ players** before adding systems. If the loop is not fun here, more systems will not save it.
4. **Systems** — data, currency, shop, rounds, matchmaking. One module each, server-owned. See `references/systems-recipes.md`.
5. **Hardening** — rate limits, sanity checks, error paths. See `references/networking-security.md`.
6. **Polish** — UI, sound, camera, VFX. Every action needs visual + audio + number feedback.
7. **Ship** — QA checklist, icon, thumbnails, analytics. See `references/publishing.md`.

## 3. Files

| File | Read it when |
| --- | --- |
| `references/game-design.md` | Designing the loop, progression, monetization, retention |
| `references/luau-style.md` | Writing or reviewing Luau |
| `references/architecture.md` | Setting up the project, modules, remotes, Rojo |
| `references/networking-security.md` | Any remote, any player-owned state, any exploit report |
| `references/data-persistence.md` | Saving anything between sessions |
| `references/performance.md` | Frame drops, mobile targets, big maps |
| `references/systems-recipes.md` | Need a correct starting point for a common system |
| `references/publishing.md` | Before launch, store page, analytics |
| `assets/` | Project templates to copy |

## 4. Anti-patterns

- Trusting `Humanoid.WalkSpeed` or position from the client.
- Granting items from a `RemoteEvent` (use `ProcessReceipt`).
- `SetAsync` on player data.
- One giant script with 2000 lines.
- `while true do task.wait() end` for state.
- Storing prices in the client.
- Polishing art before the loop is proven.
- `:WaitForChild` inside a `Heartbeat` handler.
- 40 remotes instead of 4 with a typed `kind` argument.
- Publishing with `print` spam and no analytics events.

## 5. Answer style

When asked for code: give the module, the file path it belongs to, and the one-line reason it is server-side or client-side. When asked for a design: give the loop sentence first, then the systems it implies, then what to cut for v1.
