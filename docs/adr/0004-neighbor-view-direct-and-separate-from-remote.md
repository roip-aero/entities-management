# Neighbor View is a direct, read-only GCS-to-GCS view of local entities, separate from Remote

Sync to Remote means "the operator chose to store this in the Data Center"; it does not mean "share with neighbors". Neighbor View instead shows another GCS's Local Store — including entities never synced and live entities at 3 Hz — over a direct connection between GCSs, so it keeps working when the Data Center is down. It is read-only, open to any GCS in the same Cabin and mode without approval, and needs a live connection. Visibility across Cabins exists only through the Remote Store.

## Considered Options

- **Route neighbor data through the Data Center** — rejected: the Data Center would have to hold every GCS's local data, collapsing Neighbor View into Remote, and would fail with the Data Center.
