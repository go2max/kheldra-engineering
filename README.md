<p align="center">
  <a href="https://kheldra.com"><img src="assets/kheldra-hero.jpg" alt="Kheldra world art: a walled town with a forge, market stalls and a training yard beside open wilderness" width="820"></a>
</p>

<h1 align="center">Kheldra Engineering</h1>

<p align="center">
  <b>How an original, persistent browser MMORPG is built.</b><br>
  <a href="https://play.kheldra.com/play">Play in your browser</a> ·
  <a href="https://kheldra.com">kheldra.com</a> ·
  <a href="https://kheldra.com/site/patch-notes.html">Patch notes</a> ·
  <a href="https://kheldra.com/site/wiki/index.html">Wiki</a>
</p>

## What Kheldra is

Kheldra is an original, persistent MMORPG that runs in the browser with nothing to install. It is set in a dark, realistic industrial fantasy world and combines classless progression (any character can learn any skill), melee, archery and magic combat, PvE hunting and dungeons, wilderness PvP with clearly disclosed risk, taming and summoning, mounts and vehicles, farming, construction, manufacturing and a player-driven economy.

It is in **connected pre-alpha** and open to everyone. Characters, skills, achievements and legitimately earned wealth persist: there are no seasonal wipes, and the game's rules rule out pay-to-win.

| | |
|---|---|
| ![The Kheldra homepage](assets/screenshots/homepage.jpg) | ![The game's sign-in screen at play.kheldra.com](assets/screenshots/play-login.jpg) |
| The public homepage | The play client's sign-in screen |

## Why this repository exists

Kheldra's source code is private. This repository is the public engineering view of it: how the game actually works, what was hard, and how those problems were solved, without publishing the code itself.

Everything here was written from the real source, design notes and decision records. Small code excerpts are included where they make a point clearer; they are short, simplified, and marked as excerpts. Where something exists only behind a flag, only as a prototype, or only as a plan, the docs say so.

## At a glance

- **One authoritative server.** A single Node.js process owns the world. The browser predicts and draws; the server decides every outcome.
- **No external dependencies.** The server uses only Node's standard library, its built-in SQLite module, and a few vendored, license-tracked helpers pinned by commit and checksum.
- **A large world.** The Heartlands map alone is 5000 x 5000 tiles, served in 64 x 64 tile chunks and populated from about 18,000 monster territories. Five maps are defined, two are live.
- **Cheap mutations.** Rollback copies and saves scale with what an action changes, not with the size of the world.
- **Streaming state.** Players receive a snapshot and then deltas over Server-Sent Events, built once per change and shared across viewers.
- **Tested like a product.** More than 1,300 test files cover gameplay, persistence, world data and end-to-end flows; content and map data are validated like code.

## Documentation

| Document | What it covers |
|---|---|
| [Architecture](docs/architecture.md) | The whole system: client and server, server authority, the mutation queue, the simulation tick, persistence, maps and regions, monsters and NPCs, the client, and the scaling path |
| [World population](docs/deep-dives/world-population.md) | Spawning and respawn: authored slots, the player-windowed Map 1 ecology, fair admission under a cap, bounded cold starts, and the budgeted Map 2 ecology |
| [Persistence and rollback](docs/deep-dives/persistence-and-rollback.md) | Making every action atomic and durable without copying or saving the whole world: footprint rollback, dirty-section saves, write-behind, off-thread commits |
| [The live feed](docs/deep-dives/live-feed.md) | Streaming world state over Server-Sent Events, incremental diffs that are verified byte for byte, back-pressure, and client-side smoothing |
| [Instances and mazes](docs/deep-dives/instances-and-mazes.md) | Dungeon and maze runs inside one shared world: deterministic layouts, encounter placement, party scaling, room-graph mazes, and never stranding a player |
| [Roadmap](ROADMAP.md) | What is shipped, in progress, planned and proposed, derived from the project's own records |
| [Changelog](CHANGELOG.md) | Where the official patch notes and full changelog live |

## System overview

```mermaid
flowchart LR
    B[Browser<br/>Canvas client] -- "actions (HTTP POST)" --> S[Authoritative<br/>Node.js server]
    B -- "terrain chunks" --> S
    S -- "snapshot + deltas (SSE)" --> B
    S -- "checkpoints" --> D[(SQLite)]
    T((1 s simulation tick)) --> S
```

Read [the architecture overview](docs/architecture.md) for the full picture.

## Playing and feedback

- **Play:** [play.kheldra.com/play](https://play.kheldra.com/play)
- **What changed:** [patch notes](https://kheldra.com/site/patch-notes.html)
- **Community:** [Discord](https://discord.gg/YGpU6Ejth)
- **Found a bug or have an idea?** Open an issue with the [bug report](https://github.com/go2max/kheldra-engineering/issues/new?template=bug_report.yml) or [feature request](https://github.com/go2max/kheldra-engineering/issues/new?template=feature_request.yml) template.

## Rights

The text and diagrams in this repository describe Kheldra for engineering readers. No license is granted here for Kheldra's name, world, art, screenshots or game content.
