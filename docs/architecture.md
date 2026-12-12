# Kheldra architecture

This is a high-level map of how Kheldra runs: what the browser does, what the server owns, how the world is simulated, how it is saved, and how the world is laid out. The deep dives go further on the hardest parts:

- [World population: spawning, respawn and the ecology budget](deep-dives/world-population.md)
- [Persistence, rollback and the save path](deep-dives/persistence-and-rollback.md)
- [The live feed: streaming world state to the browser](deep-dives/live-feed.md)
- [Instances: dungeons, mazes and party runs](deep-dives/instances-and-mazes.md)

Everything here was written from the game's source code and internal design notes as of December 2026. Kheldra is in **connected pre-alpha**. Where a system exists in code but is switched off by default, or is designed but not built, this page says so.

## Contents

1. [The shape of the system](#1-the-shape-of-the-system)
2. [Server authority](#2-server-authority)
3. [The request path and the mutation queue](#3-the-request-path-and-the-mutation-queue)
4. [The simulation tick](#4-the-simulation-tick)
5. [Persistence](#5-persistence)
6. [The world: maps, chunks and regions](#6-the-world-maps-chunks-and-regions)
7. [Monsters and NPCs](#7-monsters-and-npcs)
8. [The browser client](#8-the-browser-client)
9. [Scaling path](#9-scaling-path)
10. [Engineering practice](#10-engineering-practice)

## 1. The shape of the system

Kheldra is one authoritative Node.js server and a browser client. The server has **no external npm dependencies**. It uses the Node standard library, Node's built-in SQLite module, and a small set of vendored, license-tracked helpers (for example a priority queue, an A* implementation and a maze generator). Each vendored component is pinned to an upstream commit with file checksums in a provenance manifest.

```mermaid
flowchart LR
    subgraph Browser
        UI[Canvas 2D renderer<br/>+ DOM panels]
        PRED[Local movement<br/>prediction]
        SMOOTH[Remote entity<br/>interpolation buffer]
    end

    subgraph Server["Node.js game server (single process)"]
        HTTP[HTTP routes<br/>~250 action handlers]
        Q[Mutation queue<br/>one task at a time]
        SIM[Simulation tick<br/>1 s]
        WORLD[(In-memory world)]
        FEED[Feed hub<br/>SSE snapshot + deltas]
        CHUNK[Chunk store<br/>64x64 tiles, LRU]
    end

    DB[(SQLite<br/>WAL, single writer)]

    UI -- "POST actions (move, attack, craft...)" --> HTTP
    UI -- "GET /mapChunk" --> CHUNK
    HTTP --> Q
    SIM --> Q
    Q --> WORLD
    WORLD -- "changed entity ids" --> FEED
    FEED -- "text/event-stream" --> SMOOTH
    Q -- "checkpoint" --> DB
```

The main pieces:

| Piece | What it does |
|---|---|
| HTTP server | Built on Node's `http` module. Serves the game page, static assets, and the JSON action routes. |
| Mutation queue | Every change to the world, whether from a player request or from the simulation, runs as one task in a single queue. |
| In-memory world | The whole game state is one in-memory object: characters, mobs, dungeons runs, markets, guilds and so on. |
| Simulation tick | A once-per-second pass that spawns and moves monsters, finishes crafting, expires offers and corpses, and runs other clock-driven work. |
| Feed hub | Streams a per-viewer snapshot, then deltas, over Server-Sent Events. |
| Chunk store | Generates and caches 64x64 tile chunks of terrain on demand, so a 5000x5000 tile map is never fully held in memory. |
| SQLite store | Saves the world. One writer, write-ahead logging, checksummed revisions. |

## 2. Server authority

The browser is a view and an input device. It never decides an outcome.

- **Movement.** The client predicts its own hero's movement so walking feels instant, but each step is sent to the server, which checks it against map walkability, collision and protected ground before it is accepted. The server's position is the one every other player sees.
- **Combat.** Damage, hits, deaths, experience and loot are computed on the server. The enemy AI module states the rule in its header: *server-authoritative enemy pursuit and damage, no client-provided damage.*
- **Economy.** Gold and item movements, trades, escrow, market orders, crafting and rewards are all server-side operations with server-side checks.
- **Ownership.** Each authenticated action names a character, and the server checks that the session's account owns that character before running it.
- **Content.** Monster stats, loot tables, quests, NPCs and map data are server data. The client receives only what it needs to draw.

```mermaid
sequenceDiagram
    participant C as Browser
    participant S as Server
    participant W as World state
    C->>C: predict step locally
    C->>S: POST action {character, input}
    S->>S: check session owns character
    S->>W: validate against world rules
    alt valid
        S->>W: apply change
        S-->>C: result
        W-->>C: change appears in feed deltas
    else invalid
        S-->>C: refusal
        C->>C: reconcile to server position
    end
```

## 3. The request path and the mutation queue

The world is a single mutable object, so the server runs one mutation at a time. That makes every action atomic with respect to every other action without locks, but it means the queue must be both fast and fair.

- **Fairness.** The queue keeps a lane per account and serves lanes round-robin. A player who sends a burst of requests waits behind everyone else's next request, not in front of it. Both the per-account backlog and the global backlog are bounded, and a full queue refuses new work instead of growing.
- **Yielding.** When the queue has been running tasks back to back for a few milliseconds, it yields to the event loop so timers, health checks and streaming connections still get time during a backlog.
- **Rollback.** If an action throws partway through, the world is restored to how it was before the action. Rather than copying the whole world for every action, audited handlers declare a *footprint* (which characters, sections or entries they can touch), and only that footprint is copied. Unaudited handlers still get a full copy. See [persistence and rollback](deep-dives/persistence-and-rollback.md).
- **Receipts.** A client can attach a request id to an action so a retried request is recognised rather than applied twice.

```mermaid
flowchart LR
    A1[Account A requests] --> LA[Lane A]
    A2[Account B requests] --> LB[Lane B]
    A3[Simulation / system work] --> LS[System lane]
    LA --> RR{Round robin}
    LB --> RR
    LS --> RR
    RR --> T[Run one task<br/>with rollback copy]
    T -->|ok| P[Persist: durable or write-behind]
    T -->|throws| R[Restore footprint]
```

## 4. The simulation tick

A one-second interval pushes a simulation task onto the same mutation queue, so the simulation never races a player action.

```mermaid
flowchart TD
    START([every 1 s]) --> SWEEPS[Periodic sweeps:<br/>sessions, ground items, fires,<br/>offline dungeon members]
    SWEEPS --> CHARS[One pass over characters:<br/>regeneration, regrowth, due crafting, due deaths]
    CHARS --> WORK{Any due work, or<br/>ambient work with<br/>a player online?}
    WORK -- no --> IDLE([idle tick: no copy, no save])
    WORK -- yes --> COPY[Rollback copy of<br/>simulation-mutable state only]
    COPY --> BOSS[World boss schedule<br/>and phase pulses]
    BOSS --> SPAWN[Spawning:<br/>authored slots + map ecologies]
    SPAWN --> CRAFT[Crafting, companions,<br/>summons, rentals]
    CRAFT --> AI[Enemy AI step]
    AI --> EXP[Expiries: offers, stalls,<br/>cargo, land, lodging, duels]
    EXP --> SIG{World fingerprint<br/>changed?}
    SIG -- "only ambient wandering" --> MEM([keep in memory,<br/>save with next real write])
    SIG -- "real change" --> SAVE([persist])
```

Three ideas keep the tick cheap:

1. **Skip idle ticks.** Due work (respawns, deaths, crafting, expiring offers) always runs. Ambient work (monsters wandering, ecology top-ups) only matters to someone who can see it, so with no player online it is skipped, and with it the rollback copy.
2. **Copy only what the tick can change.** The tick's rollback copy covers the collections the simulation mutates (characters, mobs, summons, dungeon runs, offers and a few more). Static catalogs and terrain are shared, and the append-only event ledger is sliced rather than deep-copied.
3. **Persist only real change.** A cheap fingerprint (counts and totals of the things the tick touches) is compared before and after. A tick where monsters merely wandered stays in memory and is saved with the next real write. A tick that moved gold is saved durably.

### Fixed-rate tick and per-map passes (behind flags)

Two further steps exist in code but are **off by default**:

- **A 10 Hz intent tick.** Instead of posting each movement step, the client sends a movement intent (a direction or a target). Each tick takes the newest intent per character, turns it into one step, validates it with the same movement rules, and records the accepted input sequence so the client can reconcile. The scheduler never queues a backlog: after a stall it runs at most two catch-up ticks and then realigns to the current time.
- **Per-map passes.** Spawn and enemy steps run once per map that has players or live monsters, with a scheduler that measures the time each map takes and budgets it. Idle maps are skipped.

## 5. Persistence

The live store is SQLite, using Node's built-in driver.

- **One writer.** The store takes an exclusive lock for its lifetime, so a second server process cannot open the same save and accept writes from a stale copy of the world.
- **Write-ahead log, full sync.** Committed saves survive a process crash.
- **Checksums and revisions.** Each snapshot carries a revision and checksum that are validated on load.
- **Append-only events.** The event history lives in its own table. Each save writes only events added since the last save, so the snapshot row stays small however long the history grows.
- **Section-aware saves.** Each top-level section of the world (and each entry of the large id-keyed sections such as characters and mobs) keeps a cached copy of its last serialized text. A save that knows which sections changed re-serializes only those.
- **Off-thread commits.** The SQLite connection lives on a worker thread. The main thread serializes the snapshot and posts it, and the event loop is not held while SQLite waits for the disk.
- **Two durability classes.** Movement, ordinary combat hits and UI preferences are *soft*: they mark the world dirty, and a timer writes a checkpoint a few seconds later. Everything else, including any action that moves gold or items, kills a monster or consumes an item, is *durable*: the action is acknowledged only after the commit.

```mermaid
flowchart LR
    ACT[Action finishes] --> KIND{Soft or durable?}
    KIND -- soft --> MARK[Mark dirty] --> TIMER[Write-behind timer<br/>one checkpoint per interval]
    KIND -- durable --> NOW[Save now,<br/>reply after commit]
    TIMER --> PLAN
    NOW --> PLAN[Dirty-section plan<br/>from the action's footprint]
    PLAN --> SER[Serialize changed sections<br/>reuse cached text for the rest]
    SER --> WK[Commit worker thread]
    WK --> TX[(One SQLite transaction:<br/>snapshot row + new events<br/>+ changed chunk rows)]
```

The full design, and the measurements that drove it, are in [persistence and rollback](deep-dives/persistence-and-rollback.md).

**Operational safety around persistence:** the deploy job takes a verified snapshot of the save before deploying a new build and deploys nothing if the snapshot or the test suite fails. A backup, destroy and restore rehearsal runs as an automated test. The server also runs a scheduled daily restart with an in-game heads-up, signs players out cleanly before it, and records whether each start followed a clean stop, so a planned restart is never reported as a crash.

## 6. The world: maps, chunks and regions

Kheldra's world is a set of large tile maps joined by gates. Each map is data: a JSON definition with its bounds, settlements, gates, walls, ground zones and an authored level band. All map definitions are validated when the server starts, and bad map data stops the server at boot rather than failing in play.

| Map | Region | Size (tiles) | Content band (levels) | State |
|---|---|---|---|---|
| Map 1 | Kheldra Heartlands | 5000 x 5000 | 1 to 300 | Live: 13 settlements, ecology spawning, quests, mazes |
| Map 2 | Stillwater Frontier | 1500 x 1500 | 250 to 450 | Live: 3 cities and 10 towns, ecology spawning, NPCs, mazes |
| Map 3 | Ashen Highlands | 1750 x 1750 | 400 to 600 | Defined: ground, 13 settlements, gates; spawns, NPCs and quests not yet authored |
| Map 4 | Thornwild Expanse | 2000 x 2000 | 550 to 800 | Defined: ground, 13 settlements, gates; spawns, NPCs and quests not yet authored |
| Map 5 | Shattered Dominion | 2250 x 2250 | 750 to 1000 | Defined: ground, 13 settlements, gates; spawns, NPCs and quests not yet authored |

Content bands are recommendations for where spawns and encounters are pitched. They are **not** entry restrictions: any level can walk anywhere, use portals, enter cities and bank. A test keeps the bands in the server module and in each map file in step. The character level cap (5000) is separate from the bands.

```mermaid
flowchart LR
    M1["Map 1<br/>Heartlands<br/>L1-300"] <-- gate --> M2["Map 2<br/>Stillwater Frontier<br/>L250-450"]
    M2 <-- gate --> M3["Map 3<br/>Ashen Highlands<br/>L400-600"]
    M3 <-- gate --> M4["Map 4<br/>Thornwild Expanse<br/>L550-800"]
    M4 <-- gate --> M5["Map 5<br/>Shattered Dominion<br/>L750-1000"]
```

### Chunked terrain

A 5000 x 5000 map is 25 million tiles, so terrain is never materialized whole.

- Terrain is served in **64 x 64 tile chunks**. Each chunk holds three small typed arrays (about 12 KB). A bounded LRU cache keeps recently used chunks; chunks around the starter town are pinned.
- **Map 1** terrain is generated deterministically from noise fields, then layered: the hand-authored core around the starter town wins inside its rectangle, then authored river fords, then sparse per-tile terrain overrides that are kept in reviewable JSON. The outer ring of the map is an impassable mountain wall.
- **Map 2** has no generator. Its chunks are read from authored ground zones (a base surface, then zones drawn in order). Unknown ground kinds are an error, so a new kind cannot be served silently.
- When the map grew, new area was added *around* the original content. Every existing coordinate, id and saved character position stayed valid, and the terrain pattern near the starter town was preserved and blended outward so there is no visible seam.
- Terrain is regenerable, so it is left out of the world save entirely.

### Settlements and protected ground

Each settlement is a polygon. Monsters never spawn on, wander onto, or chase into settlement ground; the spawner refuses those positions and the AI steps around them. Settlements carry their services (merchants, healers, smiths, inns, guards, portal stewards, quest givers) through NPC records, and automated tests check every Map 2 settlement against a required service list.

### Travel

- **Gates** move a character to the paired gate on another map.
- **Waystones** in settlements are discovered on foot; once discovered, travel between them on the same map is free. A test checks that every settlement on all five maps has exactly one walkable portal arrival and that arrivals connect.
- **Roads** on Map 1 are checked for connectivity with a union-find over the planned road graph, so every settlement and portal arrival is provably in one connected component.

## 7. Monsters and NPCs

There are three sources of monsters, all spawned through the same server function:

```mermaid
flowchart TD
    subgraph Authored["Authored slots"]
        WS[Fixed wilderness encounters<br/>near the starter town]
        FARM[Chicken farm pen]
    end
    subgraph Ecology["Zone ecologies"]
        E1[Map 1: ~18,000 authored<br/>spawn zones]
        E2[Map 2: zones with a<br/>fixed mob budget]
    end
    subgraph Instances["Instances"]
        DG[Dungeon and maze runs<br/>per party]
    end
    WS --> SPAWN[spawnMob]
    FARM --> SPAWN
    E1 --> SPAWN
    E2 --> SPAWN
    DG --> SPAWN
    SPAWN --> MOBS[(world.mobs)]
    MOBS --> AI[Enemy AI step]
```

- **Authored slots** are a fixed list of named encounters. Each slot keeps its identity across restarts; it respawns on a timer after its corpse is looted or its loot window expires.
- **Zone ecologies** are where most monsters come from. Map 1 has around 18,000 authored spawn zones, each with a biome, a level range, a family and a species list. Only zones near players are simulated, under a global cap that scales with the number of players online. This is the subject of the [world population deep dive](deep-dives/world-population.md).
- **Instances** spawn a party's monsters when a run starts, with ids that embed the run's sequence number so no two runs ever share a monster. See [instances and mazes](deep-dives/instances-and-mazes.md).

The **enemy AI** is deterministic: it uses no random number generator. Idle wandering picks stops from a hash of the monster id and a counter. Monsters pull from a radius that shrinks as the player outlevels them, chase at walking pace, leash back to their home and heal, flee at low health (some species), join nearby pack members, keep a small separation from each other, and limit how many can melee one player at once. A wall-following step stops them sticking on trees, rocks and ponds. Dungeon monsters use tile pathing inside their instance.

**NPCs** are data: rosters per map, with dialogue, shop stock and quest hooks. Roster tests check that NPC ids are unique across maps, that Map 2 NPCs stand inside their settlement with no two on one tile, and that every Map 1 dialogue tree resolves.

## 8. The browser client

The play client is a single page that draws the world on an HTML Canvas 2D context, with DOM panels for inventory, crafting, journals, guilds, markets and the rest.

- **Terrain** is requested chunk by chunk for the character's current map. In-flight chunk requests are cancelled on reconnect or map change, so stale terrain is never drawn.
- **World state** arrives over the live feed: one full snapshot, then deltas. See [the live feed](deep-dives/live-feed.md).
- **Own movement** is predicted locally and reconciled against the server.
- **Other players and monsters** are drawn about 120 ms in the past from a small sample buffer, interpolating between server samples, extrapolating briefly when a sample is late, and snapping on teleports, map changes and deaths.
- **Assets** are versioned and long-cached; pages and game data are served compressed.

## 9. Scaling path

1,000 concurrent players is the engineering target. It is **not** a measured capacity, and the project's own documentation forbids claiming it until a load test proves it.

The work so far has followed a measured, staged plan in which every phase sits behind a flag and older clients keep working:

| Phase | Scope | State |
|---|---|---|
| 0 | Make a mutation cheap: no whole-world copy, no whole-world save per action | Shipped (footprint rollback, dirty-section saves, write-behind, off-thread commit) |
| 1 | Fixed-rate tick with movement intents | Built, behind a flag, off by default |
| 2a | Zones and channels in one process, durable zone-transfer records, per-map ticks | Built, behind flags, off by default |
| 2b | Separate zone processes | Prototype: a zone host can fork workers that hold a read-only slice; the main process remains the only writer |
| 3 | Storage split per zone | Not started |
| 4 | Gateway and login split | Prototype only, not serving traffic |

The zone-transfer record is a small persisted state machine (`requested -> leaving -> arrived -> done`) with a monotonically increasing epoch, so a handoff cut short by a crash can be completed or rolled back after a restart: the destination becomes authoritative only once it has confirmed arrival.

A PostgreSQL backend exists as an adapter but is not wired into the server and is not used.

## 10. Engineering practice

- **Tests.** The server has more than 1,300 test files run with Node's built-in test runner: unit, HTTP, persistence, traversal, economy conservation, world data validation and end-to-end flow tests (for example a scripted new-player journey and two-player presence).
- **Content is validated like code.** Map definitions, spawn zones, NPC rosters, dialogue trees, quest chains, loot references and level bands are all checked by tests and validators. A cross-reference validator reports any dangling item, NPC, quest, recipe, skill or loot reference.
- **Every change is one pull request with a changelog line.** The changelog is written for players and drives the public [patch notes](https://kheldra.com/site/patch-notes.html).
- **Honest status.** The internal docs separate "code exists", "merged" and "accepted". A unit test is evidence only for what it exercises; a startup smoke test is not a gameplay pass.
- **Original content.** All art and world content must be original or explicitly licensed, and reused code needs a provenance review before it is vendored.
