# Entities Management

The entity system shared by the ground control stations of a cabin: where entities live, who may change them, and how they are seen across apps, stations and the data center.

## Topology

**Cabin**:
One deployment unit made of a Data Center and 1–n GCSs.
_Avoid_: site, shelter

**GCS**:
A ground control station: one PC in a Cabin, identified by its GCS ID, running many apps over one Entities Service.
_Avoid_: station, console, client

**Data Center**:
The Cabin's shared server, hosting the Remote Store and the Management Tool.
_Avoid_: server, backend, cloud

**Entities Service**:
The single service on each GCS that stores entities and keeps shared UI state for all its apps.
_Avoid_: entity DB, entity manager

**Management Tool**:
The Data Center tool that may view remote entities, query the database and remove entities — nothing else.
_Avoid_: admin console

## Entities

**Entity**:
A domain object such as a point of interest, target, route or flight plan, made of a Header and a Payload.
_Avoid_: object, item, record

**Header**:
The fixed part of every Entity that the system understands (identity, ownership, sync, version, kind, position).
_Avoid_: metadata, envelope

**Payload**:
The legacy-defined body of an Entity, carried without interpretation.
_Avoid_: data, body, content

**Live Entity**:
An Entity fed continuously (~3 times a second) from a source; never editable.
_Avoid_: track (as a synonym), dynamic entity

**Static Entity**:
An Entity created once and changed only by explicit operations.
_Avoid_: one-time entity, fixed entity

**Source**:
The origin of a Live Entity's data, shown to users but carrying no authority.
_Avoid_: owner (they differ)

**Stale**:
The state of an Entity whose feed or connection timed out and that awaits housekeeping.
_Avoid_: expired, dead

## Ownership and stores

**Owner**:
The GCS (by GCS ID), or the Data Center, that created or ingested an Entity — the only one allowed to write it to the Remote Store. Never changes.
_Avoid_: creator, author

**Local Store**:
A GCS's own entity store, where every Entity is created and any operation is allowed.
_Avoid_: local DB, cache

**Remote Store**:
The Cabin's shared entity store in the Data Center, holding only Entities their Owners chose to sync.
_Avoid_: central DB, server DB

**Sync to Remote**:
A per-Entity choice that keeps the Entity in the Remote Store, with every later change pushed, until turned off.
_Avoid_: publish, upload, share

**Clone**:
A new Static Entity copied from any visible Entity, owned by whoever made it and unaffected by later changes to the original.
_Avoid_: fork, copy

## Views

**View Mode**:
The Entities Service setting — local, remote or both — that decides which Entities its apps receive.
_Avoid_: source mode, filter

**Neighbor**:
Another GCS in the same Cabin and Mode.
_Avoid_: friend, peer

**Neighbor View**:
A read-only, live view of a Neighbor's Local Store.
_Avoid_: friend mode

**Selection**, **Search**, **Edit** state:
Which Entities a GCS currently has selected, matched or open for editing; shared across its apps and shown to Neighbors as read-only markers.
_Avoid_: focus, highlight

## Modes

**Mode**:
Whether a deployment is for real operations (Operation) or training (Sim); the two never exchange Entities.
_Avoid_: environment, profile

**Operation**:
The Mode for real missions.
_Avoid_: live mode, prod

**Sim**:
The Mode for simulation and training.
_Avoid_: test mode, training mode
