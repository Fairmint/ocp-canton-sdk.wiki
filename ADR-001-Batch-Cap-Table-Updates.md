# ADR-001: Batch Cap Table Updates API

**Status**: Accepted
**Date**: 2026-01-12
**Authors**: OCP SDK maintainers
**Reviewers**: @HardlyDifficult

This ADR is **accepted** and **implemented** in the shipped SDK: `OcpClient.OpenCapTable.capTable.update()` returns `CapTableBatch` with `create` / `edit` / `delete` / `execute` (and `build()` for manual submission).

## Context

Before this change, the OCP Canton SDK used individual DAML choices for each OCF entity operation (e.g.,
`CreateStakeholder`, `EditStockClass`, `DeleteDocument`). The underlying DAML CapTable
contract had evolved to expose a unified batch `UpdateCapTable` choice that handles all creates, edits,
and deletes in a single atomic transaction.

### Current SDK Architecture (writes)

Batch **`UpdateCapTable`** is the primary write path: `OcpClient.OpenCapTable.capTable.update(...)` → `CapTableBatch` (`create` / `edit` / `delete` / `execute`). OCF→DAML conversion is dispatched from `capTable/ocfToDaml.ts` into **per-entity** `*DataToDaml` modules (see [[Home]] — *Entity folder organization*). Per-entity folders still hold converters and `get*AsOcf` readers; they are not a parallel set of legacy `CreateX` choice wrappers in the shipped tree.

### DAML Contract Reality

The CapTable contract (package line from the pinned `@fairmint/open-captable-protocol-daml-js` release) exposes a unified `UpdateCapTable` choice. At the TypeScript boundary the SDK uses DAML-generated unions (`Fairmint.OpenCapTable.CapTable`):

- `creates: OcfCreateData[]`
- `edits: OcfEditData[]`
- `deletes: OcfDeleteData[]` (tagged delete payloads, not bare strings)

`CapTableBatch` fills these arrays using `ENTITY_TAG_MAP` (derived from `ENTITY_REGISTRY` in `batchTypes.ts`) and `convertToDaml()` so callers pass native OCF shapes and entity type keys (e.g. `'stakeholder'`, `'document'`).

### Problems motivating this change (pre-batch SDK)

1. **Not aligned with DAML contract**: Individual choices may be deprecated or removed
2. **No batch support**: Cannot create multiple entities atomically
3. **Maintenance burden**: Many per-choice entry points and parallel call sites to keep consistent as the surface grew
4. **Fragmented coverage vs unified unions**: The CapTable contract’s OCF unions were not reflected by a single write path; gaps and drift were harder to spot than with one batch-aligned pipeline
5. **Inconsistent patterns**: Entities differed in signatures, validation, and how they reached DAML

## Decision

**Redesign the SDK to use the batch `UpdateCapTable` choice with a fluent batch builder API.**

### Fluent Batch Builder API

```typescript
// Primary API (on OcpClient) — params: capTableContractId, actAs, optional readAs, optional capTableContractDetails
const result = await ocp.OpenCapTable.capTable
  .update({
    capTableContractId,
    actAs: [issuerParty],
    readAs: optionalReadAsParties,
    capTableContractDetails: { templateId: ledgerCapTableTemplateId },
  })
  .create('stakeholder', stakeholderData)
  .create('stockClass', stockClassData)
  .create('stockIssuance', issuanceData)
  .create('warrantIssuance', warrantIssuanceData)
  .edit('stakeholder', updatedStakeholderData)
  .delete('document', documentId)
  .execute();

// result extends UpdateCapTableResult with updateId; e.g. createdCids, editedCids, updatedCapTableCid (field names per DAML release)
```

**Delete API:** `delete(type, id)` — entity type plus OCF object id. Issuer cannot be created or deleted via batch (`create('issuer', …)` and `delete('issuer', …)` throw).

### Implementation (shipped)

`CapTableBatch` (`src/functions/OpenCapTable/capTable/CapTableBatch.ts`) holds arrays of `OcfCreateData`, `OcfEditData`, and `OcfDeleteData`. For each `create`/`edit`, it runs `convertToDaml(type, data)` and pushes `{ tag, value }` using the tags from `ENTITY_TAG_MAP`. For `delete`, it pushes the delete tag and id. `build()` constructs the `ExerciseCommand` for `UpdateCapTable`; `execute()` submits via the injected ledger client and merges `updateId` from the transaction tree into `CapTableBatchExecuteResult`.

### Benefits

1. **Atomic transactions**: Multiple operations in one ledger command
2. **Type-safe**: TypeScript discriminated unions provide compile-time checks
3. **Extensible**: Adding new entity types requires only adding to the union
4. **Single dispatch**: One `convertToDaml()` entry point routing to per-entity modules (not a monolithic converter file)
5. **Matches DAML**: Direct mapping to the `UpdateCapTable` choice

### Data Conversion Strategy

**Shipped:** a single `convertToDaml()` **dispatcher** in `capTable/ocfToDaml.ts` that routes to per-entity `*DataToDaml` modules (one folder per OCF entity type), not a monolithic `src/utils/ocfToDaml.ts`.

### Read Operations

The batch approach applies to writes (create/edit/delete). Reads still query individual contracts, but **`get*AsOcf`** and related helpers forward optional **`readAs`** into **`getEventsByContractId`** via **`readSingleContract`**. Cap-table state building applies issuer **`readAs`** when resolving the issuer contract from the CapTable payload. Pass **`readAs`** when the authenticated Ledger API party differs from the party that can see the contract (same pattern as batch **`readAs`**).

## File Structure

**Shipped layout:** `capTable/CapTableBatch.ts`, `buildUpdateCapTableCommand`, `batchTypes.ts`, archive helpers, and `getCapTableState` / `classifyIssuerCapTables` (package-scoped CapTable template via `OCP_TEMPLATES.capTable`). Converters remain under each entity folder; `capTable/ocfToDaml.ts` is the dispatcher only.

## Migration Path

| Phase | Intent | Status |
| ----- | ------ | ------ |
| 1 | Batch API (`CapTableBatch`, types, tests) | **Done** |
| 2 | Extend batch unions / converters for any remaining OCF types | Ongoing as DAML + SDK evolve |
| 3 | Integration tests, docs, `OcpClient` surface | **Done** for batch + cap-table state (`classify`, `getState`) + `archive`; entity/workflow suites plus `production/productionDataRoundtrip.integration.test.ts` cover multi-entity batch paths on LocalNet |

**Note:** `archiveFullCapTable` / `getSystemOperatorPartyId` are library exports for explorer/CLI; they are not duplicated on `OcpClient`.

## Consequences

### Positive

- Atomic multi-entity transactions
- Less boilerplate than maintaining many parallel per-choice write paths
- Single write path aligned with DAML `UpdateCapTable` unions; the batch path dispatches **all `OcfEntityType`** via `convertToDaml` in-repo—Phase 2 remains for ongoing DAML/OCF and union evolution
- Better alignment with DAML contract design
- Easier to add new entity types in the future

### Negative

- Breaking change for existing consumers
- Learning curve for new batch API
- Non-trivial initial implementation effort

### Risks

- Individual choices may still work in current DAML version

## Post-acceptance: CapTable discovery (package line)

State reads use the symbolic CapTable template id from the pinned DAML JS package for queries; returned rows are validated with **`createdEvent.packageName`** plus the **module/entity path** after the package reference in `templateId` (not full-string equality), so hash-form `templateId` from the participant is accepted when it matches the pinned line. Multiple active CapTables on that line for the same issuer are rejected. Archive uses the live contract’s `templateId` and `context.system_operator` so archiving stays consistent across template versions.

## Post-acceptance: Package scope (v0.4.0)

**ADR status:** still **Accepted** — batch `UpdateCapTable` remains the primary cap-table write path.

In **v0.4.0**, non-OCP helpers (CantonPayments, PaymentStreams, CouponMinter) were **removed** from this npm package. They were never part of this ADR’s batch design; consumers that need those flows call the same **`ledger`** / **`validator`** instances passed into `OcpClient` (see `OcpClient` TSDoc and [[Home]] — *OcpClient API*).

Issuer setup on a **custom** ledger (no mainnet/devnet factory in `ocp-factory-contract-id.json`) uses a separate public helper, **`createFactory`**, to deploy **`OcpFactory`** before `AuthorizeIssuer` — not part of batch `UpdateCapTable`; see [[Home]] and [PR #382](https://github.com/Fairmint/ocp-canton-sdk/pull/382).

## Post-acceptance: Idempotent retries (`commandId`)

`capTable.update()` and `CapTableBatch` accept an optional **`commandId`**. Pass a stable value to retry the same `UpdateCapTable` submission without double-applying when the ledger supports command deduplication. If omitted, the SDK generates one at `execute()` time. Batch `commandId` takes precedence over `context.commandId` and `defaultContext.commandId`.

## Post-acceptance: Write observability ([PR #389](https://github.com/Fairmint/ocp-canton-sdk/pull/389))

Broader hooks (`SdkLogger`, `SdkMetrics`, `CommandContext` with `workflowId` / `submissionId` / `traceContext`) now wrap batch `execute()` and other OCP writes via `submitObservedTransactionTree`. Client-level config and per-call `context` are documented on [[Observability-and-Tracing|Observability and Tracing]].

## Post-acceptance: daml-js 0.3.x alignment ([PR #395](https://github.com/Fairmint/ocp-canton-sdk/pull/395))

The pinned `@fairmint/open-captable-protocol-daml-js` peer range is now **≥ 0.3.3 < 0.4.0** (OpenCapTable **0.3.x** package line). The batch `UpdateCapTable` API and ADR design are unchanged; follow [[Home#daml-upgrade-testing|DAML Upgrade Testing]] when bumping daml-js.

## Open Questions

These remain open for future ADR or issue tracking:

1. Should we support mixing operations across multiple cap tables in one call?
2. How should we handle partial failures within a batch?
3. What's the maximum batch size supported by the ledger?

## References

- [DAML CapTable Contract](https://www.npmjs.com/package/@fairmint/open-captable-protocol-daml-js)
- [OCF Specification](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF)

_Last reviewed: 2026-06-19_
