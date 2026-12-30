# henua v0.2 — Event Sourcing design

Living document for the event-sourcing layer of henua. Extends
the v0.1 building blocks (`aggregate.fold_events`,
`domain_event.EventEnvelope`, `event_bus`, `repository_effect`)
with the apparatus the v0.1 design explicitly scoped out:
**persistent event streams, stream-version OCC, replay from
storage, CQRS read models, and process managers**.

> **Status:** design. No code yet. The first consumer driving the
> shape is a flow/workload-coordination product (event-sourced
> Kanban + Theory-of-Constraints + Monte-Carlo forecasting); this
> design is written against that real use case, not in the
> abstract.

## Context

henua sits above kohau and ahu, below manutara/hopu:

```
kaikai → ahu → kohau → henua → { manutara, hopu }
```

v0.1 shipped the *patterns*; v0.2 ships the *engine*. The v0.1
design (`docs/design.md` §*Roadmap v0.2*) names four lanes:

1. **Event sourcing** — a stream type + `replay(stream, initial, step)` that pulls events from storage; stream-version identifiers.
2. **CQRS read models** — query-side projections that subscribe to the event bus.
3. **Sagas / Process Managers** — long-running coordinators across bounded contexts.
4. **Persistent Repositories via kohau** — `with_sqlite` / `with_postgres` adapters for the Repository effect.

This document specifies lanes 1–3 (lane 4 is the kohau-backed
Repository adapter, designed alongside but shipped independently).

## Non-negotiable principles carried from v0.1

These are decisions v0.1 already made; v0.2 honours them.

1. **The surface stays pure where it can.** henua does not call
   `Clock` or generate ids itself — the caller supplies id and
   timestamp from its own effect row and id sequence
   (`domain_event.kai` rationale). The EventStore is the *only*
   new effect, and it is the I/O boundary, nothing else.
2. **No `protocol Aggregate`.** An aggregate is a value type + a
   pure `apply(state, event) -> state`. Replay is `fold_events`.
   v0.2 adds storage *around* that fold, never inside it
   (Decision 1, Decision 3).
3. **One domain-event sum type per bounded context.** The store
   is agnostic to the domain — it carries bytes, the context
   owns encode/decode (Decision 4).
4. **Effect-as-port for the variable axis.** Where v0.1 made
   `Repository[a, i]` an effect (Decision 9) because the axis of
   variation is `(a, i)`, v0.2 makes `EventStore` an effect for
   the same reason: the production adapter (kohau) and the test
   adapter (in-memory) are handler substitution, not a DI
   container. **Tests run against in-memory; production against
   kohau; the domain code is identical.**
5. **Two-shape discipline.** Pure form for tests, wrapped form
   for production — the same discipline ahu, kohau, and the v0.1
   Repository already pin.

## Substrate already in place (verified, not assumed)

v0.2 builds on shipped code; it does not reinvent it.

| What v0.2 needs | What v0.1 / kohau v0.2 already provides |
|---|---|
| Replay a stream against a step | `aggregate.fold_events(initial, events, step)` — pure, propagates the step's row |
| Apply one event | `aggregate.apply_event(state, event, step)` |
| Event metadata wrapper | `domain_event.EventEnvelope[ev]` + `EventMeta { id, at_unix_ms }` |
| In-process pub/sub for projections | `event_bus` — `make_in_memory`, `subscribe`, `publish` |
| Transactional persistence | `kohau.sqlite.client.with_tx(c, body)` — BEGIN/COMMIT-or-ROLLBACK, all in `Actor[SqlMsg]`, no `Ffi` |
| Parameterised SQL | `client.exec / query_row / query_rows / query_scalar` with `Bind = BindText \| BindInt` |
| Saga state machine | `ahu.cell` / `ahu.restart` (recursive step function = state machine) |

The gap is genuinely small: a stream identity + version, a byte
codec boundary, the `EventStore` effect with two adapters, a
`replay` helper, a `ReadModel` convention, and a `Saga` shape.

---

## Lane 1 — Event sourcing

### 1.1 The `EventStore` effect

The store is the I/O boundary. It is **agnostic to the domain**:
it carries opaque bytes plus metadata, never a domain sum type.
Serialisation is the bounded context's job (§1.4).

```kaikai
# A stream groups all events of one aggregate instance.
# Convention: "<context>-<aggregate>-<id>", e.g. "flow-board-42".
pub type StreamId = String

# A persisted event as the store sees it: opaque payload + the
# metadata the store assigns or verifies. `version` is the
# per-stream sequence (1-based); `global_pos` is the store-wide
# monotonic position used to drive projections (§ Lane 2).
pub type StoredEvent = {
  stream:     StreamId,
  version:    Int,
  global_pos: Int,
  type_tag:   String,        # event type name, for codec dispatch
  payload:    Array[Byte],   # BinSerialize output (§1.4)
  at_unix_ms: Int,           # caller-supplied timestamp
}

# Optimistic-concurrency expectation on append.
pub type Expected
  = NoStream            # the stream must not exist yet
  | StreamExists        # any current version is fine
  | AtVersion(Int)      # current version must equal this

pub type AppendError
  = VersionConflict(expected: Int, actual: Int)  # OCC failure
  | StoreError(String)

pub effect EventStore {
  # Append events to a stream under an OCC expectation. Returns
  # the new stream version on success. The whole append is one
  # transaction: all events land or none do.
  append(stream: StreamId, expected: Expected, events: [NewEvent])
    : Result[AppendError, Int]

  # Read one stream's events from a version (inclusive), in order.
  read(stream: StreamId, from: Int) : [StoredEvent]

  # Read across all streams from a global position, in order.
  # Drives projections and the catch-up subscriptions of Lane 2.
  read_all(from: Int, limit: Int) : [StoredEvent]
}

# What the caller hands to `append`: payload + type tag + the
# caller's timestamp. version and global_pos are assigned by the
# store, not the caller.
pub type NewEvent = {
  type_tag:   String,
  payload:    Array[Byte],
  at_unix_ms: Int,
}
```

**Why `Expected` is a sum type, not a bare `Int`.** Three real
cases: creating an aggregate (`NoStream`), appending to an
existing one at a known version (`AtVersion`), and append-anywhere
(`StreamExists`, rare — mostly integration streams). A bare
`expected: Int` cannot express "must not exist", and conflating
"version 0" with "no stream" is a classic event-store bug.

**Why `append` takes a list.** A single command may legitimately
produce several events (the disruption protocol emits
`FlowItemDisplaced` → `WIPViolated` → `FlowCommitmentMade` as one
atomic decision). They must land in one transaction with
contiguous versions, or the OCC guarantee is meaningless.

### 1.2 Stream-version OCC — the load-bearing invariant

This is the single most important addition in v0.2, and the v0.1
design flagged it as a user-extension precisely because it is
where soundness lives.

The cycle for any command handler:

```kaikai
fn handle_command[s, ev, cmd, e](
  id:      StreamId,
  cmd:     cmd,
  empty:   s,
  apply:   (s, ev) -> s,
  decide:  (s, cmd) -> Result[String, [ev]],
  encode:  (ev) -> NewEvent,
  decode:  (StoredEvent) -> ev,
) : Result[AppendError, Int] / EventStore = {
  let history = EventStore.read(id, 1)
  let events  = history | decode
  let state   = fold_events(empty, events, apply)         # v0.1 helper
  let version = history.length()                           # current version
  match decide(state, cmd) {
    Err(_)      -> Ok(version)                             # no-op, no append
    Ok(new_evs) ->
      EventStore.append(id, AtVersion(version), new_evs | encode)
  }
}
```

The `AtVersion(version)` expectation is the whole game: if two
writers rebuild from the same `version` and both try to append,
the store admits the first and returns `VersionConflict` to the
second. **Without this, two concurrent commands can each pass a
WIP-limit check against the same snapshot and both commit —
violating the invariant the aggregate exists to protect.** The
caller retries on conflict (re-read, re-decide, re-append).

The SQLite enforcement is a `UNIQUE(stream, version)` constraint
plus the `with_tx` bracket: the append reads `MAX(version)` and
inserts inside one transaction; a conflicting concurrent insert
fails the unique constraint and the tx rolls back, surfacing as
`VersionConflict`.

### 1.3 SQLite schema (kohau-backed adapter)

Append-only. One events table; an optional snapshots table for
Lane 1.5. `global_pos` is the autoincrement rowid — store-wide
monotonic ordering for free.

```sql
CREATE TABLE events (
  global_pos INTEGER PRIMARY KEY AUTOINCREMENT,
  stream     TEXT    NOT NULL,
  version    INTEGER NOT NULL,
  type_tag   TEXT    NOT NULL,
  payload    BLOB    NOT NULL,
  at_unix_ms INTEGER NOT NULL,
  UNIQUE(stream, version)              -- OCC enforcement
);
CREATE INDEX events_by_stream ON events(stream, version);

CREATE TABLE snapshots (                -- Lane 1.5, optional
  stream     TEXT    PRIMARY KEY,
  version    INTEGER NOT NULL,          -- version the snapshot reflects
  state_blob BLOB    NOT NULL,
  at_unix_ms INTEGER NOT NULL
);
```

> Note: kohau v0.2's `Bind` is `BindText | BindInt` today. BLOB
> payloads need a `BindBlob(Array[Byte])` variant — **a small
> kohau addition this lane forces** (the C shim already binds
> blobs via `sqlite3_bind_blob`; only the kaikai `Bind` sum type
> and the dispatch arm are missing). This is exactly the kind of
> upstream pressure the product is meant to apply.

The append, inside `with_tx`:

```kaikai
fn append_tx(tx: Pid[SqlMsg], stream: StreamId, expected: Expected, evs: [NewEvent])
    : Result[String, Int] / Actor[SqlMsg] = {
  let current = match client.query_scalar(tx,
    "SELECT COALESCE(MAX(version), 0) FROM events WHERE stream = ?",
    [BindText(stream)]) { Ok(n) -> n  Err(m) -> 0 }
  match check_expected(expected, current) {
    Err(conflict) -> Err(conflict)                # rolls back the tx
    Ok(())        -> insert_all(tx, stream, current, evs)
  }
}
```

The whole thing rides `client.with_tx(c, ...)`, so commit/rollback
and atomicity come from kohau; henua adds only the version logic.

### 1.4 Serialisation — `BinSerialize`, not hand-rolled

Each context's domain-event sum type derives `BinSerialize`
(kaikai ships `#[derive(BinSerialize)]` for records and sum types,
with derive-time combinators for `[T]` / `Option[T]` / `Char`).
The context provides one `encode` (event → `NewEvent`) and one
`decode` (`StoredEvent` → event), both tiny:

```kaikai
#[derive(Show, Eq, BinSerialize)]
type FlowEvent
  = WorkItemCommitted(Int, Int)
  | WorkItemCompleted(Int, Int)
  | WIPViolationExpedited(Int, Int, reason: String)

fn encode(e: FlowEvent, now: Int) : NewEvent =
  NewEvent { type_tag: tag_of(e), payload: to_bytes(e), at_unix_ms: now }

fn decode(s: StoredEvent) : FlowEvent = from_bytes(s.payload)!
```

**Event versioning is the context's responsibility, not the
store's** (the store only keeps `type_tag` + bytes). The
recommended convention — to be validated by the product, then
documented here — is a `type_tag` that carries a version suffix
(`WorkItemCommitted.v2`) plus an `upcast(old) -> new` function the
`decode` dispatches on. henua may ship an `upcast` helper if the
product shows the bare convention is awkward; this is the open
question §*Versioning* below.

### 1.5 Snapshots and `replay`

Replay from version 1 is correct but O(stream length). For
long-lived aggregates, snapshot every N events: store the folded
state as a blob at a version, then replay only the tail.

```kaikai
pub fn replay[s, ev](
  store_read: (StreamId, Int) -> [StoredEvent],   # from EventStore
  decode:     (StoredEvent) -> ev,
  apply:      (s, ev) -> s,
  snapshot:   Option[(Int, s)],                   # (version, state)
  id:         StreamId,
) : (s, Int) =                                    # (state, version)
  match snapshot {
    None              -> fold_from(store_read, decode, apply, empty_marker, id, 1)
    Some((ver, snap)) -> fold_from(store_read, decode, apply, snap, id, ver + 1)
  }
```

Snapshots are an **optimisation, never the source of truth** — the
event log is. A corrupt or absent snapshot only costs a full
replay, never correctness. Ship `replay` without snapshots first;
add the snapshot arm when a real aggregate's replay is measurably
slow.

---

## Lane 2 — CQRS read models

A read model is a fold over the *global* event stream that writes
a read-optimised view. It is exactly `fold_events`, but the step
has a write effect (it persists the projected view) and the
events come from `read_all` / the event bus rather than one
stream.

```kaikai
# A projection: fold the global stream into a persisted view.
# `pos` is the global position it has consumed up to — persisted
# alongside the view so the projection resumes after a restart
# (catch-up subscription) without reprocessing.
pub type ReadModel[ev, e] = {
  name:  String,
  apply: (StoredEvent, ev) -> Unit / e,   # write the projected change
}
```

Two delivery modes, both supported:

- **Live** — the command handler publishes decoded events to
  `event_bus` after a successful append; subscribed projections
  update synchronously, in process. Lowest latency; this is what
  feeds LiveView-style UI updates in the consumer.
- **Catch-up** — a projection reads `read_all(from: its_pos)` in
  a loop (an `ahu.cell` driving the poll), updating its view and
  advancing `pos`. Survives downtime; rebuilds from zero by
  resetting `pos` to 0. This is how a *new* projection is
  back-filled from history.

**Projections are eventually consistent and the UI must assume
it.** The canonical trap (carried from the Commanded world): after
dispatching a command, do *not* immediately read the projection to
confirm — it may still show the prior state. The UI updates when
it receives the event (via `event_bus` → PubSub-equivalent), not
when the command returns. The consumer's read models — lead-time
distribution, cumulative-flow snapshots, the board view — are all
this shape.

Idempotency: a projection's `apply` must tolerate seeing an event
twice (a restart mid-batch can re-deliver). Keying writes by
`(stream, version)` or upserting by the view's natural key keeps
projections idempotent without coordination.

---

## Lane 3 — Sagas / Process Managers

A saga coordinates a long-running decision across aggregates. In
this product it *is* the disruption protocol: a new urgent demand
arrives, the saga assesses impact, proposes displacement, and on
the leader's decision emits commands to multiple aggregates.

A saga is an `ahu.cell` whose recursive step is its state machine.
It subscribes to domain events, holds its own state (persisted as
its own event stream — a saga is itself an aggregate), and emits
commands.

```kaikai
type DisruptionState
  = Idle
  | AwaitingDecision(new_item: Int, candidates: [Int])
  | Resolved

# step: (state, incoming) -> (state, [command_to_dispatch])
fn disruption_step(s: DisruptionState, ev: DomainOrDecision)
  : (DisruptionState, [Command]) = match (s, ev) {
    (Idle, UrgentDemandRegistered(item))      -> (AwaitingDecision(item, assess()), [])
    (AwaitingDecision(item, _), LeaderChose(Displace(victims))) ->
      (Resolved, displace_commands(victims) ++ [commit(item)])
    (AwaitingDecision(item, _), LeaderChose(Reject)) -> (Resolved, [reject(item)])
    _ -> (s, [])
  }
```

Why a cell and not a bespoke construct: the v0.1 design already
decided sagas "will use ahu's restart helpers and nurseries, not a
henua-specific construct" (§*Out of scope (permanent)*). henua's
contribution is the **convention and a thin `Saga` wrapper** that
brackets the cell with: subscribe-to-bus on start, persist state
as a stream, dispatch the emitted commands through the same
command path aggregates use. The saga survives a crash because it
rebuilds from its own event stream — identical to any aggregate.

---

## Module layout (proposed)

New files in `henua/henua/`, each with its v0.1-style header doc
and a tier-1 fixture under `tests/`:

```
henua/henua/
  event_store.kai          # EventStore effect + StoredEvent/Expected/NewEvent
  event_store_memory.kai   # with_in_memory adapter (tests)
  event_store_sqlite.kai   # with_sqlite adapter over kohau (#[unstable])
  replay.kai               # replay + snapshot helpers
  read_model.kai           # ReadModel convention + catch-up driver
  saga.kai                 # Saga wrapper over ahu.cell
```

Mirrors the two-shape discipline: `event_store_memory` is the pure
test adapter, `event_store_sqlite` the production one. A consumer's
domain code declares `/ EventStore` and never names which adapter
closes it — the composition root chooses (`with_in_memory` in
tests, `with_sqlite` in `main`).

## What this lane forces upstream (the point of the exercise)

Building this against a real product surfaces concrete pressure on
the lower layers — which, since the same author maintains them, is
the maturation mechanism, not a blocker:

- **kohau**: add `BindBlob(Array[Byte])` to the `Bind` sum type
  (the C shim already supports blob binding). Needed for event
  payloads.
- **kohau**: confirm `query_rows` returns blobs as `Array[Byte]`,
  not lossy text — the read path of the event store depends on it.
- **kaikai**: exercise `#[derive(BinSerialize)]` on real,
  evolving sum types — the first true test of event versioning
  ergonomics. Findings feed the §*Versioning* question.
- **ahu**: the saga and the catch-up projection both want a
  long-lived supervised cell; this is the first heavy use of
  `restart` outside kohau's connection cell.

## Open questions

- **Versioning / upcasting.** `type_tag` suffix + `upcast`
  function, or additive-only events? Decide from the product's
  first event-schema change, not before. henua ships an `upcast`
  helper only if the bare convention proves awkward.
- **`ReadModel` as a shipped module vs. convention.** v0.1 left
  this open ("whether it warrants its own module or whether
  Repository + EventBus is enough"). Lean toward a thin module
  once two real projections share the catch-up driver.
- **Postgres adapter.** kohau v0.2 already carries a
  `postgres_shim.{c,h}`; the `event_store_postgres` adapter is a
  natural sibling once the SQLite one stabilises. Same effect,
  different handler.
- **Global ordering across multiple writers.** SQLite's
  autoincrement rowid gives total order on one node; a
  multi-node future (unlikely for this product) would need a
  different `global_pos` source. Out of scope for v0.2.

## Trade-offs vs other event-sourcing engines

| Engine | What it ships | What henua v0.2 does instead |
|---|---|---|
| **Elixir Commanded + EventStore** | Router, aggregate processes, process managers, Ecto projections, mature OCC | The same shapes as thin conventions over `fold_events` + `EventStore` effect + `ahu.cell`; OCC via `UNIQUE(stream,version)` + `with_tx`. No DSL, no process registry — handler substitution is the seam. |
| **EventStoreDB** | Dedicated event database, subscriptions, projections engine | One SQLite (or Postgres) table with a global rowid; catch-up via `read_all`. No separate service to operate. |
| **Rust cqrs-es / Java Axon** | Trait/annotation-heavy aggregate + event-store abstractions | Pure `apply` + an `EventStore` effect; the variable axis is the effect's adapter, not a generic bound or an annotation. |
| **EventStore (Elixir lib)** | Postgres-backed streams, optimistic append, subscriptions | The kohau-backed adapter is the same idea, expressed as a kaikai effect so tests never touch a database. |
