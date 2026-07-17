# Cap Table operations

`OcpClient.OpenCapTable` groups OCF object readers, issuer authorization, and the CapTable lifecycle.
Entity reads return `{ data, contractId }`; `data.object_type` discriminates the OCF output.

## Atomic updates

`capTable.update()` builds one `UpdateCapTable` exercise, so related creates, edits, and deletes
succeed or fail together:

```ts
const batch = ocp.OpenCapTable.capTable.update({
  capTableContractId,
  actAs: [issuerParty],
  commandId: 'issuer-sync-42',
});

batch.create('stakeholder', stakeholder);
batch.create('stockClass', stockClass);
batch.edit('issuer', updatedIssuer);
const result = await batch.execute();
```

Use a stable command ID when retrying the same logical batch. `build()` is available when the caller
needs to inspect or submit the command itself.

## Reads and lifecycle

- `classify(issuerPartyId)` is scoped to the package line pinned by this SDK.
- `getState(issuerPartyId)` returns the active CapTable inventory or `null`.
- `archive()` requires its contract preconditions; clear entity maps first.
- Readers accept `readAs` when the authenticated Ledger API identity differs from the visibility
  party.

Ledger submission can succeed even when a client times out. Query completions or updates before
retrying, and preserve identifiers for reconciliation. Drill into the
[CapTable implementation](https://github.com/Fairmint/ocp-canton-sdk/tree/main/src/functions/OpenCapTable/capTable)
and integration tests for the exact entity registry and result types.
