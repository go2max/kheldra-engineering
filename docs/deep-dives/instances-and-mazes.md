# Instances: dungeons, mazes and party runs

**The problem.** A persistent MMORPG wants private content: a party enters a dungeon and gets its own monsters, its own puzzle state and its own boss, while the open world carries on around it. In Kheldra that has to work inside a single in-memory world with one mutation queue and one save, and it has to survive the awkward cases: a member disconnects, the owner logs out mid-run, the server restarts with a party inside, the system clock moves backwards, or a party re-enters the same dungeon a minute after finishing it.

> Code excerpts below are short, simplified extracts from the private source, shown for illustration.

## Contents

- [Three kinds of instance](#three-kinds-of-instance)
- [A run is a record, not a process](#a-run-is-a-record-not-a-process)
- [Entering: validate everything, then spawn](#entering-validate-everything-then-spawn)
- [Deterministic maze layouts](#deterministic-maze-layouts)
- [Placing encounters by walking distance](#placing-encounters-by-walking-distance)
- [Scaling difficulty to the party](#scaling-difficulty-to-the-party)
- [Room-by-room mazes, puzzles and boss gates](#room-by-room-mazes)
- [Leaving: disconnects, logouts and restarts](#leaving-disconnects-logouts-and-restarts)
- [Inside the instance](#inside-the-instance)
- [What is next](#what-is-next)

## Three kinds of instance

| Kind | Content | Layout |
|---|---|---|
| Starter dungeons | Three short dungeons near the starter town, each with three encounters ending in a boss | Generated per run from a seeded maze |
| Map 1 mazes | Nine authored mazes across the Heartlands, levels 1 to 300, each anchored to a settlement | Authored room graph: entry, combat, treasure, puzzle, combat, boss, exit |
| Map 2 dungeons | Three authored dungeons on the Stillwater Frontier | Authored layout; boss must be defeated and the roster cleared to finish |

All three share one storage shape and one lifecycle. The Map 1 mazes and Map 2 dungeons run through the same adapter as the starter dungeons, which is why they could be added without a second instance system.

## A run is a record, not a process

There is no separate process or world copy per instance. A run is a record in the world, keyed by the owner and the dungeon:

```mermaid
classDiagram
    class Run {
        id: ownerId + dungeonId
        sequence: global run counter
        ownerId
        members[]
        returnPositions: where each member came from
        layout: grid of floor and wall cells
        positions: member tile positions in the instance frame
        mobIds[]: instance monsters
        currentRoom, visitedRooms[] (mazes)
        solvedPuzzles[], defeatedBoss (mazes)
        completed, startedAt, completedAt
    }
    class Mob {
        id: "d" + sequence + "m" + index
        scope: instance
        dormant: boss waits until woken
    }
    Run "1" --> "*" Mob : mobIds
```

Instance monsters live in the same monster collection as the open world but carry an `instance` scope, and their ids embed the run's **sequence number**, a counter that only goes up. Two consequences:

- No two runs can ever share a monster id, even replays of the same dungeon by the same party.
- Any event in the history (a kill, a loot claim, a completion) can be traced to exactly one run.

When a party re-enters a dungeon it has completed, the previous run is preserved under an immutable history key built from its sequence number before the new run is written. A history key that already exists is treated as corruption and the entry is refused.

## Entering: validate everything, then spawn

Entering a dungeon touches the party, the monster collection, the run table and the event history. The entry function is written so that **every predictable check happens before the first monster is spawned**:

```mermaid
flowchart TD
    E[enterDungeon] --> C1[Character exists, alive, not busy,<br/>on the right map, near the entrance]
    C1 --> C2[No unfinished run for this dungeon;<br/>run history consistent]
    C2 --> C3[Party valid: unique members,<br/>leader included, none already in a run]
    C3 --> C4[Every member alive, on map,<br/>near the entrance]
    C4 --> C5[Maze rules: party size and<br/>level range from the blueprint]
    C5 --> C6[Next sequence number valid;<br/>no monster id collision;<br/>encounter stats in bounds]
    C6 --> L[Build layout and placements]
    L --> SP{Spawn monsters}
    SP -- any spawn throws --> UNDO[Delete every monster<br/>spawned so far, rethrow]
    SP -- ok --> W[Write sequence, history,<br/>run record, entry event]
```

The spawn loop itself is wrapped so that if any spawn fails, every monster already spawned for that run is deleted before the error propagates. Combined with the mutation queue's rollback, a failed entry leaves no trace.

## Deterministic maze layouts

The starter dungeons generate a fresh maze for every run, but the layout is a pure function of the dungeon id and the run sequence. The same run always produces the same maze, which makes runs reproducible in tests and lets a layout be re-derived from its record.

```js
// Excerpt: dungeon-layout.mjs. Uses the vendored BSD-3-Clause rot.js EllerMaze.
export function dungeonInstanceLayout(sequence, dungeonId) {
  let hash = 2166136261;                      // FNV-1a over the dungeon id
  for (const ch of dungeonId) { hash ^= ch.charCodeAt(0); hash = Math.imul(hash, 16777619); }
  const seed = ((hash ^ sequence) >>> 0) || 1;
  const width = 25, height = 19, cells = Array.from({length: height}, () => Array(width).fill(1));
  new EllerMaze(width, height, new RNG().setSeed(seed)).create((x, y, v) => { cells[y][x] = v; });
  const floor = [];
  for (let y = 0; y < height; y++) for (let x = 0; x < width; x++) if (cells[y][x] === 0) floor.push({x, y});
  return {format: 'kheldra-dungeon-v1', width, height, seed, cells,
          entrance: floor[0], exit: floor[floor.length - 1]};
}
```

The authored mazes use the same `kheldra-dungeon-v1` grid format, so everything downstream (placement, movement, line of sight) works on both.

## Placing encounters by walking distance

The first version placed encounters by row order through the grid. In a maze that can seal a guard *behind* the dormant boss, so the party cannot reach it without fighting the boss first.

Placement now runs a breadth-first search from the entrance over floor cells, collects every tile more than a few steps from the entrance (excluding the exit tile in mazes), and spaces the encounters evenly along that list in walking-distance order. The last encounter, the boss, lands farthest from the entrance, so guard routes are always open.

```js
// Excerpt: dungeons.mjs (simplified)
const queue = [{...layout.entrance, distance: 0}], seen = new Set([key(layout.entrance)]), tiles = [];
for (let i = 0; i < queue.length; i++) {
  const t = queue[i];
  if (t.distance > 3 && !isExit(t)) tiles.push(t);
  for (const [dx, dy] of [[1,0],[-1,0],[0,1],[0,-1]]) {
    const n = {x: t.x + dx, y: t.y + dy, distance: t.distance + 1};
    if (layout.cells[n.y]?.[n.x] === 0 && !seen.has(key(n))) { seen.add(key(n)); queue.push(n); }
  }
}
const placements = ids.map((_, i) => tiles[Math.floor((i + 1) * (tiles.length - 1) / ids.length)]);
```

If a layout has too few reachable tiles for its encounters, entry is refused rather than stacking monsters.

## Scaling difficulty to the party

Encounter strength grows with party size and with the party's average level. Party size adds the most; level adds on top:

```js
// Excerpt: dungeons.mjs
export function dungeonScale(partyCount, partyLevel) {
  const n = Math.max(1, partyCount), lvl = Math.max(1, partyLevel);
  return {
    hp:     (100 + 30 * (n - 1)) / 100 * (1 + 0.05 * (lvl - 1)),
    attack: (100 + 12 * (n - 1)) / 100 * (1 + 0.03 * (lvl - 1)),
  };
}
```

Scaling changes monster health and attack only. It **does not multiply gold or loot**, so splitting into smaller parties or padding a party cannot farm more reward. Scaled stats are rounded, clamped to hard bounds, and the final encounter is always a heavy-hitting boss with its own loot table.

## Room-by-room mazes

The nine Map 1 mazes are authored blueprints: a small grid, a set of rooms with kinds (entry, combat, treasure, puzzle, boss, exit), a neighbour graph, a level range and a party size. Their combat encounters are real Map 1 species, taken from the spawn zone whose minimum level is closest to the maze's minimum level, so maze monsters and open-world monsters share stats and loot tables.

The run enforces a few invariants:

```mermaid
stateDiagram-v2
    [*] --> Entry
    Entry --> Rooms: walk to an adjacent room only
    Rooms --> Rooms: walk to an adjacent room only
    Rooms --> PuzzleSolved: solve puzzle from beside its room
    PuzzleSolved --> Rooms
    Rooms --> BossRoom: puzzle room unlocked
    BossRoom --> BossDefeated: boss killed while owner stands in the boss room
    BossDefeated --> Exit: exit room unlocked
    Exit --> [*]: finish requires a visited path entry to exit
```

- **Walking follows the room graph.** A party can only move to an adjacent room, so every visited room is on a real path from the entry.
- **Puzzle rooms are locked until solved.** A wrong answer leaves the run unchanged; a reset locks the room again.
- **The boss can be hit only from the boss room**, and only once that room's puzzle is solved.
- **The exit needs the boss dead and a path.** Finishing checks that a path from the entry to the exit exists through rooms the party actually visited.
- **Bosses get sequence-scoped ids** too, so a replayed boss never reuses an id.

### The Old Watchtower Cellar

The first maze, a level 1 to 25 cellar under the starter town's watchtower, adds a lever and a door. The lever cage room sits on every route from the entry to the boss room (a breadth-first search test over the authored grid proves it), and the door follows the lever, so a wrong or repeated pull is recoverable. The boss reward can be claimed once per character per 24 hours. A refused claim still completes the run and counts the kill; only the reward is withheld, and the player is told when the next claim opens.

That reward window produced a good bug. A restored backup or a clock that moved backwards could leave a stored claim time *in the future*. The exit path treated that as an error, which stranded the character inside the cellar. The fix treats a future claim as "reward locked" rather than as a failure, so the run always completes, and a test pins it.

## Leaving: disconnects, logouts and restarts

A character must never be stuck inside an instance. Four exits cover every case:

| Situation | What happens |
|---|---|
| Player abandons | The owner abandoning ends the run for everyone; any other member leaving just leaves. Each member is returned to where they entered. |
| Logout | Every character of that account leaves its dungeon or maze at once. |
| Dropped connection | A character whose account has no live session for a short grace period is taken out by the simulation tick and put back where it entered. If that was the owner, the run is abandoned for everyone. |
| Server restart | On boot every unfinished run is ended and every member returned to where they entered, with a small apology grant of gold and healing supplies. |

Return positions are captured per member when the run starts, including the map each member came from, so an ejected character returns to the right map.

## Inside the instance

- **Authoritative coordinates.** Member and monster positions in an instance are in the instance's own grid frame, and movement is checked against its walls.
- **Line of sight.** Ranged attacks inside instances use a grid raycast against the layout, so nobody shoots through a maze wall. Diagonal steps that only touch at a corner are handled explicitly, so a wall on one corner does not block an attack with an open path.
- **Pathing.** Instance monsters use tile pathing on the layout grid.
- **Shared credit.** Healing and support done during an engaged dungeon fight count toward a member's contribution, so a healer shares in the reward. Out-of-fight healing and pre-fight preparation do not count.
- **Corpse search.** Inside an instance the interact key finds nearby lootable corpses.

## What is next

- **The Gauntlet**, an instanced wave arena, exists as a pure lifecycle module: waves, continue or claim, single-use claims, defeat and timeout, a 60-second reconnect grace, and forfeits that keep only banked rewards. Time and randomness are injected so runs replay identically. It is not yet wired to routes, an entry point or a page.
- **Map 2 dungeon room layouts** are not authored yet; Map 2 runs pay items only.
- **Separate instance processes** are part of the scaling plan (dungeons first), but today instances run in the main process.
