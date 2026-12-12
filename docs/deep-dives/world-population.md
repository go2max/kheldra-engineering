# World population: spawning, respawn and the ecology budget

**The problem.** Map 1 is 5000 x 5000 tiles and has around 18,000 authored monster territories. If every territory held its monsters all the time, the server would simulate on the order of 70,000 monsters for a handful of players. If territories only fill when a player arrives, the world feels empty and the first player into an area gets a burst of spawn work all at once. And whatever the spawner does, it must never put a monster in a town, never delete a monster someone is fighting, and never take away a corpse someone is about to loot.

Kheldra solves this with three cooperating spawners, one shared corpse rule, and a population budget that follows the players.

> Code excerpts below are short, simplified extracts from the private source, shown for illustration. Names and numbers match the source as of December 2026.

## Contents

- [Three spawners](#three-spawners)
- [Authored slots: stable identity, respawn timers, the corpse rule](#authored-slots)
- [The Map 1 ecology: simulate only what players can see](#the-map-1-ecology)
- [Admitting spawns fairly under a cap](#admitting-spawns-fairly-under-a-cap)
- [Keeping cold-start cost bounded](#keeping-cold-start-cost-bounded)
- [The Map 2 ecology: an explicit budget](#the-map-2-ecology)
- [Safety rules every spawner obeys](#safety-rules-every-spawner-obeys)
- [How it is tested](#how-it-is-tested)

## Three spawners

| Spawner | Where | Population model | Persistence |
|---|---|---|---|
| Authored slots | Fixed named encounters around the starter town, plus a chicken-farm pen | Each slot always exists: alive, a corpse, or waiting to respawn | Slots and their timers are saved and survive restarts |
| Map 1 ecology | ~18,000 spawn zones across the Heartlands | Only zones near players are populated, under a global cap | Ephemeral: live ecology monsters are dropped when no one is near |
| Map 2 ecology | Territories on the Stillwater Frontier | Each zone has an authored target; the map has a fixed budget | Ephemeral, same corpse rule as Map 1 |

All three run inside the one-second simulation tick, after the tick has decided there is work to do. When per-map ticking is enabled, each spawner runs only for the maps that are due that tick.

```mermaid
flowchart TD
    TICK([Simulation tick]) --> A[maintainWildernessSpawns<br/>authored slots]
    TICK --> B[maintainChickenFarm<br/>authored pen]
    TICK --> C[maintainMap1Ecology<br/>player-windowed zones]
    TICK --> D[maintainMap2Ecology<br/>budgeted zones]
    A & B & C & D --> S[spawnMob]
    S --> M[(world.mobs)]
    M --> AI[stepEnemies]
```

## Authored slots

An authored slot is a fixed record: id, home position, name, stats and loot. The id is the slot's identity for its whole life, so a respawned wolf at `wild-wolf-01` is the same slot as the one that was killed, and a save can be reloaded without duplicating or losing encounters.

Each tick, for each slot:

```mermaid
stateDiagram-v2
    [*] --> Alive: no record yet, spawn
    Alive --> Dead: killed
    Dead --> Scheduled: tick sets respawnAt and corpse expiry
    Scheduled --> Scheduled: before respawnAt, or corpse still lootable
    Scheduled --> Alive: respawnAt passed and corpse looted or expired
```

The respawn delay is a per-region table with a hard floor, so no region can be farmed faster than the floor allows. Regions close to town respawn *slower* than deeper regions, so a nearly risk-free ring outside the walls cannot out-earn the wilderness. The delay shortens when players are nearby, so a busy area does not starve, but never below a second floor:

```js
// Excerpt: wilderness-spawns.mjs (simplified)
export function repopMsFor(id, playersNear = 0) {
  const base = tableRepopMs(id);           // region table, never below the ecology floor
  const n = playersNear > 0 ? playersNear : 0;
  return n === 0 ? base
                 : Math.max(REPOP_SCALED_FLOOR_MS, Math.round(base / (1 + 0.25 * n)));
}
```

**The corpse rule.** A new monster never overwrites a corpse that is still eligible for loot. A slot respawns only when its timer has passed *and* its loot has been claimed or its loot window has expired. The loot window is generous (minutes, not seconds) so a player can finish a fight, recover and come back for the drop.

**Self-repair.** Two kinds of drift in old saves are repaired in place without resetting the monster: a monster saved inside the town (from before town protection existed) is moved back to its authored home with its health and identity kept, and a slot saved before a new combat flag existed picks the flag up. A slot whose authored home lies inside the starter town is a data error and stops the tick, which the tests catch long before a deploy.

## The Map 1 ecology

The Map 1 ecology turns ~18,000 zones into a population that follows the players.

Each zone is data: a centre, a radius (about 25 tiles), a biome, a level range, a monster family and a species list. A loader interns repeated strings (biomes, families, loot tables, species names) and freezes the parsed objects, so 18,000 zones do not each hold their own copies.

Every tick:

1. **Find the window.** Each Map 1 player has a 100 x 100 tile window centred on them. A zone is a candidate when its circle overlaps any player's window. Zones are pre-bucketed into a coarse spatial grid, so this lookup costs a few grid cells per player, not a scan of 18,000 zones.
2. **Cap active zones.** The number of active zones scales with the number of players online, between a floor and a ceiling (16 and 64 by default, both tunable). Candidates are sorted by distance to the nearest player, then by zone id, so the cap cuts the same zones on every run.
3. **Despawn what nobody can see.** A live ecology monster whose zone is no longer active is removed, *unless it is engaged*: it has a target, is in a fight, or took damage in the last 30 seconds.
4. **Size each zone to its crowd.** A zone holds 4 monsters for a lone player, plus 2 for each extra player nearby, up to 12.
5. **Admit new spawns** under the global cap (300 live Map 1 ecology monsters) and a per-tick limit (12 spawns started per tick by default).

```mermaid
flowchart LR
    P[Players on Map 1] --> W[100x100 window<br/>per player]
    W --> G[Zone grid lookup]
    G --> O{Circle overlaps<br/>a window?}
    O -- yes --> SORT[Sort: nearest player,<br/>then zone id]
    SORT --> CAP[Keep the first N<br/>N scales with players online]
    CAP --> SLOTS[Empty slots in active zones<br/>4 + 2 per extra nearby player, max 12]
    SLOTS --> JIT[Order by stable hash<br/>of slot id]
    JIT --> ADMIT{Under global cap and<br/>per-tick limit?}
    ADMIT -- yes --> SPAWN[spawnMob<br/>level from zone range]
    ADMIT -- no --> DEFER[Deferred to a later tick]
```

Monster level comes from the territory, not from the species' raw stats: the species in a zone are spread across the zone's level range, the first species at the floor and the last at the ceiling. That level drives the monster's displayed level and its aggro behaviour (players far above a monster's level are ignored).

### Why ephemeral is safe here

Ecology monsters are interchangeable members of a territory, unlike the named authored slots, so dropping them when nobody is near loses nothing a player can notice. That choice is what makes the population budget possible: simulation cost is bounded by how many players there are and where they stand, not by the size of the world.

## Admitting spawns fairly under a cap

When many zones empty at once (a restart, or a group sweeping through an area), there are more empty slots than the per-tick limit admits. If they were admitted in zone order, the same zones would always refill first and the rest would always wait.

Instead each slot gets a fixed pseudo-random rank from a hash of its id, and slots are admitted in rank order:

```js
// Excerpt: maps/map1-ecology.mjs
// FNV-1a over a slot id, then the murmur3 finaliser so ids that differ
// only in a trailing digit still scatter.
export function spawnJitter(id) {
  let h = 0x811c9dc5;
  for (let i = 0; i < id.length; i++) { h ^= id.charCodeAt(i); h = Math.imul(h, 0x01000193); }
  h ^= h >>> 16; h = Math.imul(h, 0x85ebca6b);
  h ^= h >>> 13; h = Math.imul(h, 0xc2b2ae35);
  h ^= h >>> 16;
  return h >>> 0;
}
```

The rank is stable from run to run, so behaviour is reproducible in tests, but it spreads admission across zones. A mass refill is admitted over several ticks rather than in one spike, and no zone is always first.

## Keeping cold-start cost bounded

Placing a monster needs a walkable tile. Each zone has a small set of slot offsets spread across its territory; a slot tries its own offset first and falls back to the first walkable one. Checking walkability reads terrain, and terrain is generated in 64 x 64 chunks on demand. The first look at a cold chunk costs tens of milliseconds of synchronous CPU.

So the ecology resolves at most **two cold zones per tick** and caches every resolved position (including "no walkable position", which is cached too). A player walking into a fresh area sees it fill over a few seconds instead of the server stalling for a frame while dozens of chunks generate.

Each ecology pass reports how many spawns it started, how many it deferred and how long it took, and those numbers go into the server's health metrics.

## The Map 2 ecology

Map 2 uses the same corpse sweep and engagement rule but a different population model: an explicit, authored budget.

The budget comes from a written formula in the spawn data. It takes Map 1's live density (4 monsters per 25-tile-radius territory), scales it to Map 2's much larger territories with a headroom factor, and rounds each zone's target. The data file records the formula, the inputs, the resulting total, an allowed band for the total and a tick ceiling. A test checks the zone targets against the formula.

At runtime, the zones nearest the Map 2 players are active (a small fixed number), each fills up to its own target, and the whole map never exceeds the budget plus a small headroom. After spawning, a monster that landed on settlement ground (for example because the spawn point was nudged to the nearest walkable tile) is deleted immediately.

Some Map 2 towns deliberately have no territory of their own. They are safe hubs served by their neighbours' territories, and a test pins exactly which settlements have no zone, so adding one is a deliberate change rather than an accident.

## Safety rules every spawner obeys

| Rule | How it is enforced |
|---|---|
| No monster spawns on settlement or town ground | Walkability checks exclude settlement polygons; the town footprint is checked per slot; Map 2 deletes any monster that lands on protected ground |
| No monster is despawned mid-fight | `isEngagedMob`: engaged, targeting, or damaged in the last 30 s |
| No corpse is replaced while it can still be looted | Respawn requires the timer to pass *and* the loot to be claimed or expired |
| Respawn is never faster than the floor | Per-region table with a floor; the player-scaled delay has its own floor |
| A protected activity area blocks spawning and movement | Wired into spawning and movement; no area is defined yet, so it is currently a tested no-op |
| Spawn work per tick is bounded | Active-zone cap, global mob cap, per-tick spawn limit, two cold zones per tick |

Where spawn circles drawn in data reach into a settlement, the overlap was accepted rather than shrinking the circles (shrinking them would have collapsed the Map 2 budget), and a test runs the real spawn functions on every overlapping zone to prove the monsters still land outside settlement ground.

## How it is tested

- Ecology weights, monster ids and spawn caps are validated across Map 1 and Map 2.
- A test keeps monsters above level 25 out of the beginner area, and another pins that beginner routes stay safe while long roads to distant regions are meant to be dangerous.
- Map 2 spawn caps are checked against the documented formula.
- A spawn-baseline tool captures the Map 1 population so a balance change can be compared before and after.
- The enemy AI behaviour (pull radius, chase, leash, flee, packs, separation, attacker limit) is measured by a simulation tool that runs the real AI step on the real map geometry with virtual time and no randomness, and pinned by tests.
