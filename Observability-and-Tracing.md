# Observability and Tracing

Broader observability hooks (`CommandContext`, `SdkLogger`, `SdkMetrics`, per-call `context` on writes) are **not yet implemented** in this SDK.

## What exists today: `commandId`

`OpenCapTable.capTable.update()` and `CapTableBatch` accept an optional **`commandId`** for deterministic `UpdateCapTable` retries. When omitted, `CapTableBatch.execute()` generates a unique id (`update-captable-...`).

```typescript
const batch = ocp.OpenCapTable.capTable.update({
  capTableContractId,
  actAs: [issuerParty],
  commandId: 'update-cap-table-123',
});

batch.create('stakeholder', stakeholderData);
await batch.execute();
```

The id is forwarded to `ledger.submitAndWaitForTransactionTree({ commandId, ... })`. Reusing the same `commandId` on retry helps Canton deduplicate duplicate submissions.

Other write paths (e.g. `issuerAuthorization.authorize()`) manage command IDs internally unless documented otherwise on that function.
