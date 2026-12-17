# Publishing and launch

## Before you publish

- [ ] Core loop is fun with 2+ players in Studio.
- [ ] No `print` spam; use `warn` for recoverable issues only.
- [ ] Data saves and loads across two sessions.
- [ ] Every remote validated (see `networking-security.md`).
- [ ] Tested on low-end mobile emulator at 30 fps+ (see `performance.md`).
- [ ] `BindToClose` saves; session lock works.
- [ ] No free items from the client; prices server-side.
- [ ] Analytics events fire at every funnel step.

## Store page

The store page decides D1 more than the game does.

| Asset | Rule |
| --- | --- |
| Icon | One readable subject, high contrast, no text smaller than 20 % of the icon. Reads at 64×64. |
| Thumbnails | Show the core verb and a number going up. First thumbnail is the hook. |
| Title | Genre + a concrete promise: "Parkour Obby: 100 Stages", not "Super Fun Game". |
| Description | First line: what the player does. Then features. Then controls. |
| Genre | Pick the closest existing genre; do not invent one. |

Test the icon by shrinking it to 64 px and asking someone what it shows.

## Publishing settings

- **Age rating**: answer honestly; it affects reach.
- **Private servers**: useful for testing with friends, but do not rely on them for launch.
- **Paid access**: only if the game is complete; free games get far more players.
- **Devices**: enable mobile, tablet, desktop, console — mobile is the majority of players.

## Analytics

Roblox built-in analytics gives you retention, playtime, and revenue. Add custom events for the funnel:

```lua
local AnalyticsService = game:GetService("AnalyticsService")

AnalyticsService:LogCustomEvent(player, "first_action")
AnalyticsService:LogCustomEvent(player, "first_purchase", 1)
AnalyticsService:LogCustomEvent(player, "level_up", newLevel)
```

Watch:

- `join → first_action` drop-off (where games die).
- D1, D7, D30 by cohort.
- Session length vs. your designed run length.
- Revenue per paying user and conversion rate.

A patch that "feels better" but lowers D1 is a regression. Measure before and after.

## Launch sequence

1. **Soft launch** — publish, invite 10-20 players (friends, Discord). Fix the top 3 complaints.
2. **Iterate the first minute** — icon, thumbnail, onboarding. This is where most gains are.
3. **Add one system** based on the biggest retention gap, not on what you want to build.
4. **Scale** — only after D1 > 20 % and D7 > 8 % do you spend on promotion.

Do not run ads on a game with D1 under 15 %. You are paying for players who leave.

## Updates

- Ship small and often. A weekly update beats a quarterly rewrite.
- Announce updates in the description and with an in-game banner.
- Keep a changelog; players notice when a bug they reported is fixed.
- Never break saves. Migrate schemas (see `data-persistence.md`).

## Community

- Discord server linked in the description.
- Respond to the first 50 reviews personally.
- Watch the Roblox DevForum for engine changes that affect you.

## Common launch killers

| Killer | Fix |
| --- | --- |
| No players in the first week | Soft launch with a community; fix the first minute |
| Exploiters ruin the economy | Harden remotes before launch, not after |
| Mobile crashes | Test on low-end emulator; cap parts and particles |
| Data loss | Session lock + `UpdateAsync` + `BindToClose` |
| Store page ignored | Redo icon and first thumbnail; they are the ad |
| Feature creep before launch | Ship one loop; everything else is v1.1 |
