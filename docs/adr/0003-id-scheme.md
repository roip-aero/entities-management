# UUIDv7 for created entities, UUIDv5 from (source, track ID) for live entities

IDs must be unique even when a GCS is offline, so they are GUIDs generated locally. User-created entities get a UUIDv7 (time-ordered, good index locality). Live entities get a deterministic UUIDv5 derived from (source, source track ID): if the receiver generated a random ID, the same track arriving at both the local and the remote live endpoint would appear twice. Deterministic IDs make duplicate arrivals collapse into one entity without assigning sources to endpoints.
