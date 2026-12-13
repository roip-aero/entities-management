# Entities are a fixed header plus an opaque legacy payload

The legacy entity structure is not yet known and must stay compatible with legacy code. Every entity is therefore a fixed Header (id, type, owner, source, sync flag, version, updated time, live/static, cloned-from, optional geo) and an opaque Payload carrying the legacy structure. Ownership, sync, housekeeping and search work on the Header alone; per-type search fields are added only once the legacy schema arrives. Large entities are always sent whole, never as diffs.
