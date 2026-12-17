# Game design that survives Roblox

## The first 60 seconds

- The player performs the core verb within **10 seconds** of spawning.
- No tutorial walls. Teach with level design: the first coin is three steps away, the first enemy is weaker than the player.
- Show a number going up immediately. It is the cheapest fun that exists.
- Give a reason to come back tomorrow: daily reward, energy refill, rotating shop.

If a new player cannot answer "what am I supposed to do?" in 5 seconds, nothing else matters.

## Session shape

Median Roblox sessions are short (roughly 8-15 minutes on mobile). Design a **run of 3-8 minutes** so one session contains two or three loops. Anything that requires 40 uninterrupted minutes will not be played.

## Retention benchmarks (approximate, 2025-2026)

| Metric | Healthy new game | Diagnosis if below |
| --- | --- | --- |
| D1 | 20-30 % | Problem is the first minute: icon, thumbnail, onboarding |
| D7 | 8-15 % | Problem is depth: progression runs out |
| D30 | 3-6 % | Problem is content cadence and social hooks |

D1 is mostly a **store page** problem, not a game problem. Fix the icon and the thumbnail before rewriting systems.

## Progression

- Three currencies maximum at launch: **soft** (earned), **hard** (bought), **meta** (XP / level).
- Every faucet needs a sink inside the same session. Currency that only accumulates is dead weight.
- Costs grow faster than rewards (exponential cost, linear reward) — that is the wall that creates goals.
- The player must always see the **next unlock**: "Level 12 → new tool".
- Prestige/rebirth is the cheapest way to multiply content: reset progress, keep a multiplier.

## Monetization

| Type | Use for | Notes |
| --- | --- | --- |
| Game pass | Permanent unlock: x2 income, VIP area, extra slot, cosmetic | One-time purchase, check with `UserOwnsGamePassAsync` |
| Developer product | Consumable: currency pack, boost, revive | Repeatable, `ProcessReceipt` must be idempotent |
| Premium payout | Passive | Driven by playtime of Premium users |

- Roblox keeps 30 %. Price with that in mind.
- **Never sell power that breaks the loop for non-payers.** Sell time, convenience, cosmetics, status.
- The first purchase should feel like a gift: a cheap starter product, then the upsell.
- Limited-time offers convert far better than permanent ones, but they must be honest.
- Disclose odds for any paid random item — it is required and it builds trust.

## Social

Games with a reason to talk retain 2-3× better.

- Trading, teams, guilds, co-op objectives, per-server leaderboards.
- Give dead players something to do (spectate, vote, shop).
- Name display and emotes are free social currency.

## Game feel checklist

Every action needs all four:

1. **Visual** — tween, particle, screen shake, colour flash.
2. **Audio** — a distinct sound per outcome (success / fail / crit).
3. **Number** — floating text with the value.
4. **Haptic** — `HapticService` on mobile, where supported.

A silent action reads as a broken action.

## Instrumentation

- Custom events at every funnel step: `join`, `first_action`, `first_reward`, `first_purchase`, `level_up`, `quit_stage`.
- Watch the drop-off between `join → first_action`. That is where most games die.
- Compare cohorts by join date; a patch that "feels better" but drops D1 is a regression.

## Scope discipline

For a first release: **one loop, one map, three upgrades, one shop, one leaderboard.** Everything else is v1.1. The most common cause of a dead Roblox game is a 9-month build with no players.
