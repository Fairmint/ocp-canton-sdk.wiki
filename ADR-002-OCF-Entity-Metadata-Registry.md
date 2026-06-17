# ADR-002: OCF Entity Metadata Registry

**Status**: Accepted
**Date**: 2026-06-16
**Authors**: OCP SDK maintainers

## Context

OCF entity metadata (DAML batch tags, create-argument field names, CapTable map keys, OCF `object_type` values) was duplicated across:

- `capTable/batchTypes.ts` — batch unions and tag maps
- `capTable/damlToOcf.ts` — read dispatch and field maps
- `capTable/getCapTableState.ts` — CapTable field → entity type
- `utils/ocfZodSchemas.ts` — schema lookup by entity type
- `utils/cantonOcfExtractor.ts` — manifest extraction

Drift between these copies caused subtle bugs (wrong tags, missing fallbacks, stale read types).

## Decision

**Single source of truth:** `ENTITY_REGISTRY` in `src/functions/OpenCapTable/capTable/batchTypes.ts`.

Each entry (`OcfEntityRegistryEntry`) defines:

- `objectType` — canonical OCF `object_type`
- `dataField` — DAML create-argument field for entity payload
- `dataFieldFallbacks` — optional alternate fields for older templates
- `capTableField` — CapTable map storing id → contract id
- `securityIdField` — optional `*_by_security_id` map (issuances)
- `batchName` — suffix for `OcfCreate*` / `OcfEdit*` / `OcfDelete*` tags
- `supportsCreate` / `supportsDelete` — flags (e.g. issuer is edit-only)

**Derived maps** (do not edit by hand):

- `ENTITY_TAG_MAP`
- `ENTITY_DATA_FIELD_MAP`
- `ENTITY_DATA_FIELD_FALLBACK_MAP`
- `ENTITY_OBJECT_TYPE_MAP`
- `FIELD_TO_ENTITY_TYPE`
- `SECURITY_ID_FIELD_TO_ENTITY_TYPE`

**Read routing map** (maintain alongside `ENTITY_REGISTRY`):

- `OCF_OBJECT_TYPE_TO_ENTITY_TYPE` — inverse of `ENTITY_OBJECT_TYPE_MAP` for types with first-class readers; excludes `planSecurity*` aliases. Unit test enforces parity with `ENTITY_REGISTRY`.

`damlToOcf.ts` and `getCapTableState.ts` import/re-export from `batchTypes.ts`. `SupportedOcfReadType` is an alias of `OcfEntityType`.
`OcpClient.OpenCapTable.getByObjectType()` uses `OCF_OBJECT_TYPE_TO_ENTITY_TYPE` to route an OCF `object_type` plus contract id to the matching typed `.get()` reader. Unsupported types throw `OcpValidationError` with `UNKNOWN_ENUM_VALUE`.

**Legacy `OCF_METADATA`** (`src/utils/ocfMetadata.ts`) remains separate — a partial registry (template IDs, OCF id paths) for transaction helpers only. It is not auto-derived from `ENTITY_REGISTRY`.

## Consequences

### Positive

- One place to register a new entity type; derived consumers stay in sync
- Lower risk of batch/read/state drift
- Clear split: entity registry vs transaction-helper metadata

### Negative

- Contributors must know to update `ENTITY_REGISTRY` (see [[Contributing]] and [[Home]])
- `OCF_METADATA` may still need manual updates for helper coverage

## References

- [[ADR-001-Batch-Cap-Table-Updates|ADR-001]] — batch `UpdateCapTable` API
- [PR #388](https://github.com/Fairmint/ocp-canton-sdk/pull/388) — refactor implementation
- [PR #396](https://github.com/Fairmint/ocp-canton-sdk/pull/396) — `getByObjectType()` read helper
- `src/functions/OpenCapTable/capTable/batchTypes.ts` — registry source

_Last reviewed: 2026-06-17_
