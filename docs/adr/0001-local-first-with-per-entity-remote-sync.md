# Local-first stores with per-entity sync to remote and a single remote writer

Each GCS must keep working without the Data Center, so every entity is created in the GCS's Local Store, where any operation is allowed. An entity reaches the Remote Store only when the operator turns on Sync to Remote for it, and only its Owner (the GCS ID) may write it there. Offline, remote operations are rejected; local changes to synced entities are pushed on reconnect and the higher version wins. Because there is exactly one writer per remote entity, no merge or conflict resolution is needed — anyone else who wants to change it makes a Clone.

## Considered Options

- **Multi-writer with merge on reconnect** — rejected: conflict resolution would become the hardest part of the system.
- **Data Center as the only source of truth, GCS as cache** — rejected: breaks offline operation.
- **Queueing remote operations while offline** — rejected in favour of rejecting them; offline work happens locally and syncs through the per-entity flag.
