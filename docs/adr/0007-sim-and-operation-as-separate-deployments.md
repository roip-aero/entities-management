# Sim and Operation are completely separate deployments

For safety, Sim and Operation are not a flag on entities: they are separate Entities Service processes with separate databases, ports, live endpoints and Data Center stacks. Discovery is scoped by Cabin ID + mode, so neither can see the other's Neighbors or Remote. The service offers no path to move entities between modes; any future export/import tool lives outside it and requires operator confirmation. A GCS runs one mode at a time, chosen at startup, and switching requires a restart. Every connection handshake reports the mode and apps must display SIM vs OPERATION.

## Considered Options

- **Mode flag on each entity** — rejected: a single bug could leak sim targets into operations.
- **Both modes running simultaneously on one GCS** — rejected for now as less safe; revisit only if training alongside live operations becomes a real need.
