# Entity System — Design

Status: agreed design, pre-implementation. Deferred items are listed at the end.
Vocabulary follows [GLOSSARY.md](../../GLOSSARY.md); key decisions are recorded in [docs/adr](../adr/).

## 1. Context

A **Cabin** contains a **Data Center** and 3–5 **GCSs** (ground control stations), each on its own PC.
Every GCS runs many apps and services (map, flight, …) that today depend on a legacy entities service.
That service is both the GCS's entity database and the hub that keeps **Selection**, **Search** and **Edit** state in sync across apps — select a target in the map app and it is selected in the flight app, where the operator can fly to it.

The new system replaces that service while keeping its API for existing apps, and adds:

- working fully offline from the Data Center,
- storing chosen entities remotely in the Data Center,
- seeing other GCSs' entities (**Neighbor View**),
- live entities arriving at ~3 Hz alongside one-time entities,
- hard separation between **Operation** and **Sim** modes.

Scale: 3–5 GCSs per Cabin, ~1000 entities of which ~10% are large (flight plans etc.), ~100 live entities at 3 Hz (~300 msg/s). GCSs run Windows now, Linux later. Data Center runs Docker Compose.

## 2. Topology

```
                      Cabin (one per mode: Operation | Sim)
 ┌───────────────────────────────────────────────────────────────────┐
 │  Data Center (Docker Compose)                                      │
 │   ┌──────────────────────┐  ┌────────────┐  ┌──────────────────┐   │
 │   │ Remote Entities Svc  │──│ PostgreSQL │  │ Management Tool  │   │
 │   │ REST + SignalR       │  └────────────┘  └──────────────────┘   │
 │   │ live ingest endpoint │                                         │
 │   └──────────▲───────────┘                                         │
 │              │ sync (owned entities)  / subscribe (others')        │
 │   ┌──────────┴──────────┐          ┌─────────────────────┐         │
 │   │ GCS-1               │◄────────►│ GCS-2               │  ...    │
 │   │ Entities Service    │ Neighbor │ Entities Service    │         │
 │   │ SQLite + memory     │ (read)   │ SQLite + memory     │         │
 │   │ live ingest endpoint│          │                     │         │
 │   │  ▲   ▲   ▲          │          │                     │         │
 │   │ map flight legacy…  │          │                     │         │
 │   └─────────────────────┘          └─────────────────────┘         │
 └───────────────────────────────────────────────────────────────────┘
```

- Each GCS runs exactly one **Entities Service** (per mode). All apps on the GCS talk only to it.
- The Data Center runs the **Remote Entities Service**, PostgreSQL, and the **Management Tool**.
- Services discover each other automatically via mDNS / DNS-SD. Announcements carry Cabin ID, mode, GCS ID (or `DC`) and API endpoint; anything from another Cabin or mode is ignored.

## 3. Entity model

Every entity = fixed **Header** + opaque **Payload** ([ADR-0002](../adr/0002-header-and-opaque-legacy-payload.md)).

| Header field   | Meaning |
|----------------|---------|
| `id`           | GUID, globally unique, generated offline (see below) |
| `type`         | Entity type (POI, target, route, flight plan, …) |
| `owner`        | GCS ID, or `DC` for entities ingested at the Data Center |
| `source`       | Origin of live data — presentation only |
| `syncToRemote` | Per-entity flag (static entities owned by this GCS; live too) |
| `version`      | Monotonic counter, incremented by the owner on every change |
| `updatedAt`    | Last change time |
| `kind`         | `live` or `static` |
| `clonedFrom`   | Source entity ID if this is a Clone, else null |
| `geo`          | Optional position, used by Search |

The Payload carries the legacy structure (to be provided). The core never interprets it; per-type search fields beyond the Header are added once the schema is known.

IDs ([ADR-0003](../adr/0003-id-scheme.md)):

- **Static entities** created by a user: UUIDv7 (`Guid.CreateVersion7()`).
- **Live entities**: UUIDv5 derived from `(source, sourceTrackId)`, so the same track gets the same ID whichever endpoint receives it — no duplicates.

Large entities are always transferred whole; no diffs.

## 4. Stores and ownership

([ADR-0001](../adr/0001-local-first-with-per-entity-remote-sync.md))

**Local Store** (per GCS). Every entity is created here. Any operation is allowed on local data.

**Remote Store** (per Cabin, in the Data Center). Holds current state only — no history.

- An entity reaches the Remote Store only when the operator turns on **Sync to Remote** for it. The flag stays on; every later change is pushed.
- Only the **Owner** may write an entity to the Remote Store. Owner = the GCS ID that created/ingested it, set from each GCS's local configuration.
- Turning sync off, or deleting a synced entity locally, deletes the remote copy.

**Offline.** Remote operations are rejected while disconnected. Local changes to synced entities are pushed on reconnect; the higher `version` wins. Because there is a single writer per entity, there is nothing to merge.

**Clone.** Anyone may clone any entity they can see (remote, neighbor, live). The Clone is a new static entity owned by the cloner, with `clonedFrom` set. No notifications flow from the source to the Clone.

**No ownership transfer** ([ADR-0005](../adr/0005-no-ownership-transfer.md)). If a GCS is gone, its remote entities stay read-only until removed; others clone to continue.

**Management Tool** (Data Center): view remote entities, query the DB, remove entities. Nothing else — it cannot assign GCS IDs or change ownership. When it removes a synced entity, the owner keeps its local copy and its Sync to Remote is turned off; offline edits made meanwhile do not resurrect it.

## 5. Live entities

([ADR-0006](../adr/0006-live-entities-in-memory-and-read-only.md))

- Both the local Entities Service and the Remote Entities Service expose a **live ingest endpoint**.
- Owner = whoever ingested it (GCS ID or `DC`). `source` is shown to users but carries no authority.
- Live entities are read-only for everyone, owner included. They can be cloned into a static entity (e.g. "freeze as POI").
- Held in memory only, never persisted. After a restart they reappear when the feed resumes.
- May Sync to Remote at the full 3 Hz.
- When a feed stops: marked **Stale**, then removed according to the owner's housekeeping policy.

## 6. Views, modes and subscriptions

**View Mode** — set through an API on the Entities Service, for the whole GCS: `local`, `remote`, or `both`.

- Subscribed apps receive entities according to the View Mode.
- On a View Mode change subscribers receive a `reset` followed by a full snapshot.
- In `both`: the local version wins for entities this GCS owns; the remote version wins for entities owned by others.

**Neighbor View** ([ADR-0004](../adr/0004-neighbor-view-direct-and-separate-from-remote.md)) — a read-only, direct GCS-to-GCS subscription to another GCS's **local** entities, including live ones at 3 Hz. Open to any GCS in the same Cabin and mode, no approval needed. Requires a live connection; works without the Data Center. Cross-Cabin visibility exists only through the Remote Store.

**Housekeeping policy** — every subscription to Remote or to a Neighbor carries a config that controls what happens to its entities on timeout (e.g. keep and mark stale, remove after N seconds).

## 7. Shared UI state

- **Selection**, **Search** and **Edit** state are owned by the GCS's Entities Service and synced across all its apps.
- They are visible to Neighbors as read-only markers ("GCS-2 selected this", "GCS-2 is editing this route"); a Neighbor can never change another GCS's state.
- Entities from Remote and Neighbors can be selected, searched and flown to.
- Search runs inside the Entities Service over Header fields, across what the current View Mode shows plus subscribed Neighbors.

## 8. Operation and Sim separation

([ADR-0007](../adr/0007-sim-and-operation-as-separate-deployments.md))

- Operation and Sim are **separate deployments**, not a flag: separate Entities Service processes, separate SQLite and PostgreSQL databases, separate ports and live endpoints. The Data Center runs a separate Sim stack.
- Discovery is scoped by Cabin ID + mode; a Sim GCS can never see an Operation Neighbor or Remote, and vice versa.
- There is no path in the service to move entities between modes. A future export/import tool would live outside it and require operator confirmation.
- A GCS runs one mode at a time, chosen at startup; switching means a restart.
- Every app (legacy included) connects to the instance for the GCS's current mode. The mode is reported in the connection handshake, and apps must clearly display SIM vs OPERATION.

## 9. Interfaces

([ADR-0008](../adr/0008-dotnet-rest-signalr-sqlite-postgres.md))

- **REST** — CRUD on entities, Sync to Remote toggle, View Mode, Clone.
- **SignalR over WebSockets** — subscriptions (snapshot, upsert, delete, reset, stale), live updates, Selection/Search/Edit events.
- The same API is served by the local Entities Service (to its apps, and read-only to Neighbors) and by the Remote Entities Service.
- **Legacy compatibility layer** — the existing legacy API, exposed unchanged by the Entities Service so current apps keep working. Specified once the legacy API is provided.

## 10. Technology and deployment

| Concern       | Choice |
|---------------|--------|
| Language      | C#, .NET 10 LTS, ASP.NET Core |
| Messaging     | REST + SignalR (WebSocket transport) |
| GCS storage   | SQLite (static entities); live entities in memory |
| Remote storage| PostgreSQL |
| Discovery     | mDNS / DNS-SD, scoped by Cabin ID + mode |
| GCS hosting   | Native Windows Service; systemd after Linux port |
| DC hosting    | Docker Compose (Remote Entities Service, PostgreSQL, Management Tool) — one stack per mode |

## 11. Deferred and known risks

- **Security / authentication** between services — to be decided. Mutual TLS with per-GCS-ID certificates was suggested; it would also enforce ownership on remote writes.
- **Duplicate GCS IDs** — GCS IDs come from local config with no detection. Accepted risk; revisit with security.
- **Legacy schema and API** — to be mapped onto the Header/Payload and the compatibility layer when provided.
- **Multicast availability** on the cabin network — required for mDNS discovery; verify.
