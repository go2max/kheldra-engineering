# Persistence, rollback and the save path

**The problem.** Kheldra keeps the whole world in memory as one object and runs one mutation at a time. That design makes every action atomic without locks, and it makes the game easy to reason about. But it puts two costs on the critical path of every single action: a way to undo the action if it fails halfway, and a way to make the result durable. Done naively, both scale with the size of the whole world, so every player makes every other player's actions slower.

This page is the story of measuring that cost and removing it without weakening the guarantees.

> Code excerpts below are short, simplified extracts from the private source, shown for illustration.

## Contents

- [The guarantees](#the-guarantees)
- [What the first version cost](#what-the-first-version-cost)
- [Rollback: declared footprints instead of whole-world copies](#rollback-declared-footprints)
- [Saving: dirty sections and cached text](#saving-dirty-sections-and-cached-text)
- [Two durability classes](#two-durability-classes)
- [Off-thread commits with pipelined revisions](#off-thread-commits)
- [The simulation tick's own rollback](#the-simulation-ticks-own-rollback)
- [Recovery and operations](#recovery-and-operations)
- [What is not claimed](#what-is-not-claimed)

## The guarantees

These held before the optimisation work and still hold after it:

1. **An action either happens completely or not at all.** If a handler throws after changing half the world, the world is put back exactly as it was.
2. **Anything that moves value is durable before it is acknowledged.** If the player sees "you bought the sword", the purchase is on disk.
3. **One writer.** No second process can open the save and write from a stale copy of the world.
4. **Corruption is detected.** A snapshot that fails its checksum or revision check is refused on load, not silently used.

## What the first version cost

In the first version every action did this:

```mermaid
flowchart LR
    A[Action arrives] --> C["Deep copy the<br/>whole world"]
    C --> H[Run handler]
    H --> S["Serialize the whole world<br/>+ hash it + write it<br/>(full fsync)"]
    S --> R[Reply]
```

A profile under a load-test bot (October 2026, on a heavily loaded development machine, so treat absolute latencies as pessimistic) found that roughly three quarters of server CPU went to this plumbing, not to gameplay: the save (serialize, hash, write) and the per-action deep copy were the top two functions, and routing, game logic and enemy AI were each under 1%. A microbenchmark of the per-action cost on synthetic worlds showed why it could not be tuned away:

| Characters in world | World payload | Cost per action (copy + serialize + hash + write) |
|---|---|---|
| 50 | ~1 MB | ~15 ms |
| 500 | ~6 MB | ~99 ms |
| 2,000 | ~22 MB | ~441 ms |

Cost per action grew linearly with world size, so total cost grew with the square of the player count. Only about 5% of what was written on each move was data that had changed. Much of the rest was static terrain and idempotency receipts.

These are dated measurements of code that no longer exists, recorded here to explain the design. They are not a statement of current capacity.

The plan that followed made one rule: **a mutation must cost in proportion to what it changes, not to the size of the world.**

## Rollback: declared footprints

There are about 250 action handlers. Two ways to avoid the whole-world copy were considered:

- **Validate, then write.** If every handler did all its checks before its first write, no copy would be needed. But many handlers validate and mutate in several interleaved steps, and that cannot be proven safe for 250 handlers by inspection. Getting it wrong would silently weaken rollback.
- **Declared footprints.** Each handler that has been audited declares what it can touch. Only that is copied. Every handler that has not been audited keeps the exact previous whole-world copy.

The second was chosen, because it fails safe: forgetting to declare a footprint costs performance, not correctness.

A footprint plan names entities, sections and a bounded slice of analytics:

```js
// Excerpt: rollback.mjs (shape of a plan)
// entities:        {section: [ids]}  deep-copy world[section][id], restore in place
// shallowEntities: {section: [ids]}  shallow copy, for maps whose values are replaced, never edited
// sections:        [keys]            deep-copy whole small top-level sections
// analytics:       accountId         bounded copy of analytics for that account
```

Two details make it safe:

- The **event ledger** is always covered. It is append-only (producers push new entries, only a trim removes from the front), so a shallow slice of the array restores it exactly. Deep-copying up to a hundred thousand entries per action is avoided entirely.
- Any **new top-level key** a handler creates is removed again on rollback.

And a verification mode compares every partial restore against a full snapshot, so the footprints can be checked under a test workload.

## Saving: dirty sections and cached text

The world is stored as one snapshot row plus side tables. The trick is that the snapshot row does not have to be rebuilt from scratch.

- The store keeps a **fingerprint cache**: the exact JSON text of each top-level section from the last save, and for the large id-keyed sections (characters, mobs, guilds, accounts), the text of each entry.
- A save can be given a **dirty hint**: which sections, or which entries of a section, changed. Untouched sections reuse their cached text. Changed ones are re-serialized and compared.
- The result is byte-for-byte the same JSON a whole-world serialization would produce, so the row format and the loader did not change at all.

```mermaid
flowchart TD
    ACT[Action with declared footprint] --> FP["Footprint:<br/>characters: [id], accounts: [id]"]
    FP --> ROLL[Used for rollback copy]
    FP --> HINT[Reused as dirty hint]
    HINT --> SAVE[Save]
    SAVE --> CACHE{Section in hint?}
    CACHE -- no --> REUSE[Reuse cached JSON text]
    CACHE -- yes --> RESER[Re-serialize that section<br/>or just those entries]
    REUSE & RESER --> ROW[Assemble snapshot text]
```

The same audited footprint does double duty: it says what to copy for rollback and what to re-serialize for the save.

The hint is trusted only when it is known to be complete. The **safe path**, which re-serializes and compares every section, is used for:

- any persist that did not name what it touched,
- the first save after boot,
- the save after a failed save,
- and at least once a minute regardless, which bounds the drift of in-memory-only changes such as monsters wandering.

Other parts of the old payload were moved out of the snapshot entirely: static terrain is regenerated from its seed and never saved, the event history lives in an append-only table where each save writes only new rows, and per-chunk terrain edits live in their own table where a save writes only the chunks that changed.

## Two durability classes

Not every action needs an fsync before the reply. Walking one tile does not; buying a sword does.

```js
// Excerpt: write-behind.mjs (simplified)
// Durable by default: only allowlisted actions may use the soft path, so a new action
// that moves gold or items is saved synchronously without anyone remembering to list it.
export const SOFT_ACTIONS = new Set(['move', 'attack', 'spell', 'rest', 'talk', /* ... */]);

// Result-aware: a soft action that grants XP, loot or items must be durable.
export function isSoftResult(name, result) {
  if (!SOFT_ACTIONS.has(name)) return false;
  if (name === 'attack') return result?.type === 'attack' && result.remainingHp > 0;
  if (name === 'spell')  return result?.type === 'spell'  && result.killed === false;
  return true;
}
```

The important design choice is the direction of the default. The set of soft actions is an **allowlist**, and even an allowlisted action becomes durable when its *result* shows that something valuable happened (a kill, a drop, an item consumed). A new feature is durable unless someone deliberately argues otherwise.

Soft actions only mark the world dirty. A write-behind timer coalesces them into at most one checkpoint every few seconds. A crash can lose at most that interval of walking and ordinary combat. A durable action flushes immediately and the reply waits for the commit.

```mermaid
sequenceDiagram
    participant P as Player
    participant Q as Mutation queue
    participant WB as Write-behind
    participant W as Commit worker
    P->>Q: move
    Q->>WB: mark dirty
    Q-->>P: ok (immediately)
    P->>Q: buy item
    Q->>WB: flush (durable)
    WB->>W: commit
    W-->>WB: committed
    Q-->>P: ok (after commit)
    Note over WB: timer fires later:<br/>one checkpoint covers<br/>all soft changes so far
```

## Off-thread commits

A full-sync commit waits for the disk. On the main thread, that wait held the event loop, so even reads and health checks stalled behind every save.

Now the SQLite connection, and its exclusive lock, belong to a worker thread:

1. The main thread serializes the snapshot (using the cache above) and collects the new event rows.
2. It **reserves** the next revision number and event sequence numbers, and posts the commit to the worker.
3. The worker applies commits strictly in posting order, each in one transaction that checks the stored revision first.
4. The main thread's promise settles when the commit has returned.

Saves are pipelined: a second save can be serialized and posted while the first is still committing. If any commit fails, every commit queued behind it fails too, because its revision check cannot match, and the main thread rolls its reservations back to the last committed state so the next save recomputes from scratch.

```sql
-- Illustration of the optimistic revision check each commit performs (names simplified)
UPDATE snapshot
   SET revision = :next, checksum = :sum, payload = :text
 WHERE revision = :expected;   -- zero rows updated means someone else's view of the world; refuse
```

Write-behind checkpoints may commit with a relaxed sync setting; durable saves always commit with full sync.

## The simulation tick's own rollback

The one-second simulation tick also runs under a rollback copy, and it used to deep-copy the world every second. Three changes removed most of that:

- **Copy only what the tick mutates.** A fixed list of collections (characters, mobs, summons, dungeon runs, offers, stalls, duels and a few more) is deep-copied. Static catalogs and terrain are shared, and the event ledger is sliced.
- **Skip idle ticks.** The copy is taken only when the tick has work: something is due, or there is ambient work and a player is online. An idle tick never copies the world.
- **Save only real change.** A cheap fingerprint of what the tick can change is compared before and after. Ambient wandering stays in memory and rides along with the next real save. A tick that moved gold is saved durably, compared by a separate fingerprint over every gold balance.

The server reports how many rollback copies the tick took and their cumulative cost on its health endpoint, so a regression shows up as a number.

## Recovery and operations

- **Restart safety.** On boot, every dungeon run is ended and its members put back where they entered, so a restart never strands a character inside an instance. Any half-finished zone transfer is completed or rolled back from its persisted state.
- **Planned vs unplanned starts.** A clean stop is recorded. On the next boot the server reports whether this start followed a clean stop (planned) or not (unplanned), and the median restart duration from recent clean restarts.
- **Snapshots before deploys.** The deploy job takes a verified snapshot of the save before deploying a new build, and deploys nothing if the snapshot or the test suite fails.
- **Rehearsed restore.** An automated test backs up a world, destroys it, restores it and checks state equality, and checks that a truncated snapshot is refused.
- **Bounded boot reads.** The boot-time event window and the archive prune use indexes rather than full table scans, with query-plan tests for every index.
- **Legacy saves.** Migration tests load saves from older layouts. Older snapshots that carried events inline are moved into the events table on the first save.

## What is not claimed

- SQLite here is **single-process, single-writer** by design. Horizontal multi-writer coordination is not supported.
- A PostgreSQL adapter exists but is not wired into the server, has not run against a real database, and is not used.
- Request receipts deduplicate retries only for callers that send a request id, and only within this one process.
- The capacity effect of this work has not been re-measured at scale. Load testing is on hold by the owner's decision, and the project does not quote a player capacity until a load test proves one.
