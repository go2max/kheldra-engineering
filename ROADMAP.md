# Roadmap

This roadmap is derived from Kheldra's own changelog, design notes, decision records and open work lists as of December 2026. It has **no dates on purpose**: Kheldra is a pre-alpha built in the open with players, and priorities move with what players and measurements show.

**Status key**

- **Shipped**: merged and live in the game.
- **In progress**: actively being worked on, or partly shipped with named gaps.
- **Planned**: designed or recorded as next work, not started.
- **Proposed**: an idea under consideration, not approved.

For what changed most recently, read the official [patch notes](https://kheldra.com/site/patch-notes.html) and the full [changelog](https://kheldra.com/site/changelog.html).

## World

| Item | Status | Notes |
|---|---|---|
| Heartlands (Map 1): 5000 x 5000 tiles, 13 settlements, levels 1 to 300 | Shipped | Chunked terrain, authored roads, fords and settlements; area grown around the original town without moving any existing coordinate |
| Heartlands ecology: about 18,000 monster territories | Shipped | Population follows players under a global budget ([deep dive](docs/deep-dives/world-population.md)) |
| Stillwater Frontier (Map 2): 1500 x 1500 tiles, 3 cities and 10 towns, levels 250 to 450 | Shipped | Settlement NPCs and services, inns in each city, waystones, ecology with an explicit budget, walkable fords, a Map 2 overview in the map panel |
| Map 2 polish | In progress | Open: live road graph, roads, river and territories on the Map 2 overview, the minimap on Map 2, and banker, storage and market registrar NPCs in the three cities |
| Waystone travel, discovered on foot, free with no cooldown | Shipped | Map-to-map travel goes through gates |
| Ashen Highlands, Thornwild Expanse, Shattered Dominion (Maps 3 to 5) | Planned | Map definitions, ground, settlements and gates exist; monsters, NPCs and quests are not authored yet |
| Land inactivity and reclamation policy | Proposed | A staged decay-and-release proposal exists; homes are currently never seized for inactivity |

## Content and gameplay

| Item | Status | Notes |
|---|---|---|
| Nine Map 1 mazes with room travel, puzzles, boss rooms and rewards | Shipped | ([deep dive](docs/deep-dives/instances-and-mazes.md)) |
| Old Watchtower Cellar (lever, door, deserter-captain boss, reward once per 24 hours) | Shipped | |
| Map 1 quest chains reconciled against live NPCs, monsters and landmarks, each tested start to finish | Shipped | |
| Generated weapons, armor and tools drop from monsters near their level | Shipped | Other generated item families have no source yet, by design |
| Scheduled world bosses | Shipped | |
| Spell research, talent milestones, wardrobe outfits, home decor presets | Shipped | Controls added for routes that already existed |
| Gameplay content expansion: distinctive monsters, useful spells, deeper crafting loops | In progress | Owner priority. Crafting tier inversions are fixed; station-bound recipes are planned |
| Map 2 dungeon room layouts | Planned | Map 2 dungeons currently finish on boss defeat and pay items only |
| The Gauntlet: an instanced wave arena with a leaderboard | Planned | The run lifecycle is built and tested as a module; routes, entry NPC and page are not wired |

## Player experience

| Item | Status | Notes |
|---|---|---|
| Live feed over Server-Sent Events with deltas | Shipped | ([deep dive](docs/deep-dives/live-feed.md)) |
| Smooth movement for other players and monsters | Shipped | Interpolation buffer, switchable in settings |
| Searchable player wiki and game database | Shipped | Items, spells, skills, monsters, NPCs, shops, recipes, dungeons, quests and more |
| Navigation and responsive layout overhaul for desktop, tablet and phone | In progress | Owner priority; a single navigation registry for the play client is in place |
| Clearer public metrics labels (characters online vs active accounts vs registered accounts) | In progress | |
| Planned-maintenance messaging that is distinct from a lost connection | In progress | The server reports the next planned restart and whether the last start was planned; the client side is open |

## Engine, persistence and scale

| Item | Status | Notes |
|---|---|---|
| Cheap mutations: footprint rollback, dirty-section saves, write-behind, off-thread commits | Shipped | ([deep dive](docs/deep-dives/persistence-and-rollback.md)) |
| Indexed boot reads, query-plan tests, migration tests for legacy saves, backup-restore rehearsal | Shipped | |
| Database and persistence hardening: measured query paths, bounded reads, recovery evidence | In progress | Owner priority; SQLite stays the live store until a change is separately approved |
| Fixed-rate 10 Hz movement tick with input intents | In progress | Built behind a flag, off by default |
| Zones and channels in one process, durable zone-transfer records, per-map ticks | In progress | Built behind flags, off by default |
| Separate zone processes | In progress | Prototype: workers hold a read-only slice; the main process stays the only writer |
| Load testing toward the 1,000 concurrent player target | Planned | On hold by owner decision until the test matrix is run; no capacity is claimed before it |
| Per-zone storage split | Planned | |
| Gateway and login split | Planned | A prototype exists but serves no traffic |
| Persistent socket transport (WebSocket) | Planned | Part of the long-term scaling plan; the SSE feed uses the same snapshot-and-delta model |
| Independent availability history | Planned | Process uptime is deliberately not presented as service uptime |

## Tools

| Item | Status | Notes |
|---|---|---|
| Map 1 world editor: terrain painting, placement moves, new spawn zones, undo and redo | Shipped | Exports reviewable JSON; a validator checks every export before anything is applied |
| Content Studio: draft monsters, NPCs, quests and spawns; export a validated artifact plus a diff for review | Shipped | Drafts never write live data; publishing goes through a reviewed pull request |
| Content Studio: full load, edit, review, version and rollback workflow | In progress | Owner priority |
| World editor for Maps 2 onward, NPC and service authoring, building interiors, patrol and quest graphs | Planned | |
