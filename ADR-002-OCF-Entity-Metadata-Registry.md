# ADR 002: OCF entity metadata registry

**Status:** Accepted  
**Date:** 2026-06-16

## Decision

Keep batch tags, DAML data fields, CapTable map fields, OCF object types, and create/delete support in
one `ENTITY_REGISTRY`. Derive the maps consumed by batch, read, state, schema, and extraction paths.

The inverse OCF read-routing map remains explicit and is checked for parity. Transaction-helper
metadata with different responsibilities stays separate.

## Consequences

Adding an entity has one discoverable metadata entry and fewer drift-prone parallel maps. The
registry must stay aligned with the pinned OCF and DAML package lines.

## Drill down

- [`batchTypes.ts`](https://github.com/Fairmint/ocp-canton-sdk/blob/main/src/functions/OpenCapTable/capTable/batchTypes.ts)
- [Implementation PR](https://github.com/Fairmint/ocp-canton-sdk/pull/388)
- [Read helper follow-up](https://github.com/Fairmint/ocp-canton-sdk/pull/396)
