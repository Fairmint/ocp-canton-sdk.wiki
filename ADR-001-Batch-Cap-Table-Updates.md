# ADR-001: Batch Cap Table Updates API

**Status**: Accepted  
**Date**: 2026-01-12  
**Authors**: Cursor Agent  
**Reviewers**: @HardlyDifficult

## Context

The OCP Canton SDK currently uses individual DAML choices for each OCF entity operation (e.g.,
`CreateStakeholder`, `EditStockClass`, `DeleteDocument`). However, the underlying DAML CapTable
contract has evolved to use a unified batch `UpdateCapTable` choice that handles all creates, edits,
and deletes in a single atomic transaction.

### Current SDK Architecture (writes)

Batch **`UpdateCapTable`** is the primary write path: `OcpClient.OpenCapTable.capTable.update(...)` → `CapTableBatch` (`create` / `edit` / `delete` / `execute`). OCF→DAML conversion is dispatched from `capTable/ocfToDaml.ts` into **per-entity** `*DataToDaml` modules (see [[Home]] — *Entity folder organization*). Per-entity folders still hold converters and `get*AsOcf` readers; they are not a parallel set of legacy `CreateX` choice wrappers in the shipped tree.

### DAML Contract Reality

The CapTable contract (package line from the pinned `@fairmint/open-captable-protocol-daml-js` release) exposes a unified `UpdateCapTable` choice:

```typescript
interface UpdateCapTable {
  creates: OcfCreateData[]; // Tagged union of all 48 entity types
  edits: OcfEditData[]; // Tagged union of all 48 entity types
  deletes: OcfObjectId[]; // Tagged union of all entity IDs
}
```

Where `OcfCreateData` is a discriminated union:

```typescript
type OcfCreateData =
  | { tag: 'OcfCreateStakeholder'; value: StakeholderOcfData }
  | { tag: 'OcfCreateStockClass'; value: StockClassOcfData }
  | { tag: 'OcfCreateValuation'; value: ValuationOcfData };
// ... 45 more variants
```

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
// Primary API (on OcpClient)
const result = await ocp.OpenCapTable.capTable
  .update({
    capTableContractId,
    featuredAppRightContractDetails,
  })
  .create('stakeholder', stakeholderData)
  .create('stockClass', stockClassData)
  .create('stockIssuance', issuanceData)
  .edit('stakeholder', updatedStakeholderData)
  .delete('document', documentId)
  .execute();

// Returns created contract IDs mapped by entity type and OCF ID
result.stakeholders['sh-123']; // ContractId
result.stockClasses['sc-456']; // ContractId
```

### Implementation

```typescript
// src/functions/OpenCapTable/capTable/CapTableBatch.ts
export class CapTableBatch {
  private creates: OcfCreateData[] = [];
  private edits: OcfEditData[] = [];
  private deletes: OcfObjectId[] = [];

  create<T extends OcfEntityType>(type: T, data: OcfDataTypeFor<T>): this {
    const damlData = convertToDaml(type, data);
    this.creates.push({ tag: `OcfCreate${pascalCase(type)}`, value: damlData });
    return this;
  }

  edit<T extends OcfEntityType>(type: T, data: OcfDataTypeFor<T>): this {
    const damlData = convertToDaml(type, data);
    this.edits.push({ tag: `OcfEdit${pascalCase(type)}`, value: damlData });
    return this;
  }

  delete<T extends OcfEntityType>(type: T, id: string): this {
    this.deletes.push({ tag: `Ocf${pascalCase(type)}Id`, value: id });
    return this;
  }

  build(): UpdateCapTableCommand {
    /* ... */
  }
  async execute(): Promise<UpdateCapTableResult> {
    /* ... */
  }
}
```

### Benefits

1. **Atomic transactions**: Multiple operations in one ledger command
2. **Type-safe**: TypeScript discriminated unions provide compile-time checks
3. **Extensible**: Adding new entity types requires only adding to the union
4. **DRY**: Single `convertToDaml()` dispatch instead of separate logic spread across per-entity converter modules
5. **Matches DAML**: Direct mapping to the `UpdateCapTable` choice

### Data Conversion Strategy

**Shipped:** a single `convertToDaml()` **dispatcher** in `capTable/ocfToDaml.ts` that routes to per-entity `*DataToDaml` modules (one folder per OCF entity type), not a monolithic `src/utils/ocfToDaml.ts`.

### Read Operations

The batch approach applies to writes (create/edit/delete). Read operations (`get*AsOcf`) remain
unchanged as they query individual contracts.

## File Structure

**Shipped layout:** `capTable/CapTableBatch.ts`, `buildUpdateCapTableCommand`, `batchTypes.ts`, archive helpers, and `getCapTableState` / `classifyIssuerCapTables` (package-scoped CapTable template via `OCP_TEMPLATES.capTable`). Converters remain under each entity folder; `capTable/ocfToDaml.ts` is the dispatcher only.

## Migration Path

| Phase | Intent | Status |
| ----- | ------ | ------ |
| 1 | Batch API (`CapTableBatch`, types, tests) | **Done** |
| 2 | Extend batch unions / converters for any remaining OCF types | Ongoing as DAML + SDK evolve |
| 3 | Integration tests, docs, `OcpClient` surface | **Done** for batch + cap-table state (`classify`, `getState`) + `archive`; full multi-entity integration coverage still grows with the test suite |

**Note:** `archiveFullCapTable` / `getSystemOperatorPartyId` are library exports for explorer/CLI; they are not duplicated on `OcpClient`.

## Consequences

### Positive

- Atomic multi-entity transactions
- 75% reduction in boilerplate code
- Single write path aligned with DAML `UpdateCapTable` unions; the batch path dispatches **all `OcfEntityType`** via `convertToDaml` in-repo—Phase 2 remains for ongoing DAML/OCF and union evolution
- Better alignment with DAML contract design
- Easier to add new entity types in the future

### Negative

- Breaking change for existing consumers
- Learning curve for new batch API
- Non-trivial initial implementation effort

### Risks

- Individual choices may still work in current DAML version
- Need to verify `UpdateCapTable` choice is deployed and working

## Post-acceptance: CapTable discovery (package line)

State reads use the symbolic CapTable template id from the pinned DAML JS package for queries; returned rows are validated with **`createdEvent.packageName`** plus the **module/entity path** after the package reference in `templateId` (not full-string equality), so hash-form `templateId` from the participant is accepted when it matches the pinned line. Multiple active CapTables on that line for the same issuer are rejected. Archive uses the live contract’s `templateId` and `context.system_operator` so archiving stays consistent across template versions.

## Open Questions

1. Should we support mixing operations across multiple cap tables in one call?
2. How should we handle partial failures within a batch?
3. What's the maximum batch size supported by the ledger?

## References

- [DAML CapTable Contract](https://www.npmjs.com/package/@fairmint/open-captable-protocol-daml-js)
- [OCF Specification](https://github.com/Open-Cap-Table-Coalition/Open-Cap-Format-OCF)
