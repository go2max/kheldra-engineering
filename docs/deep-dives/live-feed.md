# The live feed: streaming world state to the browser

**The problem.** Every player needs to see the other players and monsters around them move. The first client did this by polling a snapshot endpoint, which costs a full HTTP request, an auth check and a full serialization per player per poll, and still shows movement in jumps. The obvious next step, sending each viewer only what changed, has a trap: if 300 players stand on one map, a naive implementation diffs 300 copies of nearly the same payload after every change.

Kheldra streams state over **Server-Sent Events** and organises the work so that the expensive parts are done once per change, not once per viewer.

> Code excerpts below are short, simplified extracts from the private source, shown for illustration.

## Contents

- [Why Server-Sent Events](#why-server-sent-events)
- [The protocol](#the-protocol)
- [The cost model](#the-cost-model)
- [Incremental diff with byte-for-byte verification](#incremental-diff-with-verification)
- [Wire size](#wire-size)
- [Back-pressure and lifecycle](#back-pressure-and-lifecycle)
- [On the client: drawing a smooth world from a jittery stream](#on-the-client)
- [Evidence](#evidence)

## Why Server-Sent Events

Actions already travel as ordinary HTTP POSTs, which carry the session, run through the fair mutation queue, and return a result. What was missing was a cheap *server-to-client* channel. SSE gives that with no extra dependency (the server uses only Node's standard library), works through ordinary HTTP infrastructure, reconnects automatically in the browser, and is decoded transparently when the whole response is gzip-encoded.

A WebSocket transport is part of the longer-term scaling plan. The SSE feed was built so the same snapshot-and-delta model can move to another transport later.

## The protocol

```mermaid
sequenceDiagram
    participant B as Browser
    participant H as Feed hub
    participant Q as Mutation queue
    B->>H: GET /feed?characterId=...
    H-->>B: event: snapshot (everything this viewer can see)
    loop after each mutation (coalesced per map)
        Q->>H: notify(mapId, {characters:[ids], mobs:[ids]})
        H-->>B: event: delta (only entities whose serialized form changed)
    end
    B->>H: page hidden for a long time
    H-->>B: stream closed (client reopens when visible)
```

- A stream starts with one **snapshot** event: the characters, monsters, NPCs and summons this viewer can see.
- After that it receives **delta** events holding only the entities whose serialized form changed for that viewer, and the ids of entities that left.
- With the fixed-rate movement tick enabled, an **ack** event carries the newest accepted input sequence for the viewer's own character, so the client can reconcile its prediction.
- The client opens one stream per character session and closes it while the tab is hidden.

A delta is built directly from the cached raw entity strings, so unchanged entities are never re-serialized:

```js
// Excerpt: feed.mjs. Delta frame between two {kind: Map(id -> raw JSON)} objects, or null when nothing changed.
export function diffParts(prev, next) {
  const pieces = [];
  for (const kind of ['characters', 'mobs', 'npcs', 'summons']) {
    const before = prev?.[kind] || new Map(), after = next?.[kind] || new Map(), upsert = [], remove = [];
    for (const [id, raw] of after) if (before.get(id) !== raw) upsert.push(raw);
    for (const id of before.keys()) if (!after.has(id)) remove.push(id);
    if (upsert.length || remove.length)
      pieces.push('"' + kind + '":{"upsert":[' + upsert.join(',') + '],"remove":' + JSON.stringify(remove) + '}');
  }
  return pieces.length ? '{' + pieces.join(',') + '}' : null;
}
```

## The cost model

The feed rides on the server's read cache. Every viewer's projection is built by the same cached read path the old snapshot endpoint used, and the cache returns the *same payload object* while the viewer's map and account revision have not changed. Each payload is compact JSON text with an etag.

From there, four rules keep the per-viewer cost small:

1. **Split once, share everywhere.** A payload is split into per-entity raw JSON strings by a linear scanner, without parsing and re-serializing each entity. The split is cached by payload etag and shared by every stream that sees that payload.
2. **Build each delta once.** The delta frame for a given step from etag A to etag B is built once per notification pass, and the same string is written to every stream that made that step.
3. **Coalesce per map.** Notifications are coalesced per map for a short window, so a burst of mutations is one pass. The first pass after a quiet period runs immediately.
4. **Skip duplicates.** A delta identical to the last one sent on a stream is not sent again.

```mermaid
flowchart LR
    MUT[Mutations on map M] --> CO[Coalesce per map<br/>short window]
    CO --> PASS[One notification pass]
    PASS --> RC[Read cache:<br/>payload per viewer revision]
    RC --> SPLIT["Split payload into<br/>per-entity strings<br/>(cached by etag)"]
    SPLIT --> DF["Delta A->B<br/>(built once per step)"]
    DF --> S1[Stream 1]
    DF --> S2[Stream 2]
    DF --> SN[Stream N]
```

## Incremental diff with verification

Even with sharing, a full diff scans every entity in the payload. Most notifications change a handful of entities: one character moved, two monsters took damage. So the notifier passes an advisory **hint**: which entity ids of which kinds changed.

A stream that has a recorded *layout* of its last payload (the byte offset of every entity) uses the hint to do much less work:

1. Compare the untouched stretches of text *between* the changed entities with native string comparison.
2. Parse only the changed entities and diff only those against the stream's last-sent copy.
3. **Verify byte for byte**: every untouched stretch must equal the last payload and the lengths must line up.

If anything does not verify (an entity entered or left, the order changed, or an entity changed that the hint did not name) the stream falls back to the full scan and diff, which produces exactly the same delta text.

The design point is that **the hint can only make the feed faster, never wrong.** A missing or incorrect hint costs a full diff; it cannot change what a player sees. That matters in a codebase with a few hundred action handlers, where it is unrealistic to prove that every one of them reports every entity it touches.

A small implementation note from the source: substring equality was chosen over `startsWith` for the stretch comparison because it measured about fifteen times faster in V8.

## Wire size

- **Gzip with per-frame flush.** A client that accepts gzip gets the whole stream gzip-encoded, with a sync flush after every frame, so frames arrive as soon as they are written and the browser decodes them transparently.
- **Drop server-only fields.** Fields the client never reads are removed from feed entities before diffing and before the snapshot is framed. A field is only removed after confirming the client code never references it (for example the monster's leash anchor and its loot table, which only server logic uses).
- **Small deltas.** A character position delta is about 45 bytes. The source's own estimate for twenty moving characters at 10 updates a second is roughly 9 KB/s raw and about 2 KB/s gzipped per observer.

## Back-pressure and lifecycle

- A stream whose socket buffer grows past a bound is dropped as a slow consumer, instead of letting the server buffer without limit.
- The hub has a total stream limit. Past it, a new stream is refused with `503` and a `Retry-After` header, and the client backs off.
- A stream hidden for a long time (the page reports its visibility) is closed, and the client reopens it when the page is visible again.
- A heartbeat keeps idle connections alive through proxies.

## On the client

The feed delivers samples at a coalesced rate with network jitter. Drawn naively at the newest position, other players and monsters stop and go. The client instead keeps a small sample buffer per remote entity:

- The last six samples per entity, in fixed typed arrays, so there is no per-frame allocation.
- Each entity is drawn about **120 ms in the past**, interpolated between the two samples around that moment.
- When the next sample is late, the entity keeps moving on its last velocity, easing out, for at most 250 ms, then glides back to the last reported position, so a player who stopped does not drift.
- It **snaps** without blending on first sighting, a jump of more than a few tiles (a teleport), a change of map or interior, a death or respawn, and a clock restart.
- Walk or idle animation and facing come from the *drawn* motion, so there is no flicker between updates.
- The player's own hero is not delayed: it is predicted locally and reconciled against the server.

Players can switch the smoothing off in settings.

## Evidence

The smoothing was measured by replaying recorded feed timing, with jitter, through both the old drawing path and the new one, and counting stall frames (frames where a moving entity did not move) and step variance:

| Feed interval | Drawing path | Stall frames | Stall then jump | Step std dev (tiles) |
|---|---|---|---|---|
| 150 ms | old | 150 of 643 | 69 | 0.038 |
| 150 ms | new | 3 | 2 | 0.009 |
| 100 ms | old | 11 of 644 | 0 | 0.009 |
| 100 ms | new | 0 | 0 | 0.006 |

The ideal step at walking speed and 60 fps is 0.040 tiles; lower variance means steadier motion. These are controlled replays on a development machine, not production measurements.

The feed itself is covered by tests for the SSE wire format, incremental diff equivalence against the full diff, acknowledgements, load, and one stream per session.
