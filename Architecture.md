# Architecture

```text
application -> OcpClient -> canton-node-sdk -> Canton Ledger JSON API
                    |
                    +-> OCF validation and OCF/DAML conversion
```

## Sources of truth

1. The pinned [Open Cap Format submodule](https://github.com/Fairmint/ocp-canton-sdk/tree/main/libs/Open-Cap-Format-OCF)
   defines public OCF fields and semantics.
2. The generated DAML dependency in [`package.json`](https://github.com/Fairmint/ocp-canton-sdk/blob/main/package.json)
   defines the contract types and choices used by the checkout.
3. [`src/index.ts`](https://github.com/Fairmint/ocp-canton-sdk/blob/main/src/index.ts) defines the
   supported TypeScript package surface.
4. Unit, declaration, and LocalNet integration tests prove conversion and ledger behavior.

Public OCF types live under [`src/types`](https://github.com/Fairmint/ocp-canton-sdk/tree/main/src/types).
Per-entity folders own OCF/DAML conversion and reads; the CapTable registry and dispatchers compose
them for atomic updates and state reads.

Do not infer a contract ID, template ID, field, or choice from old prose. Inspect the pinned packages
and current source. Upgrading the OCF submodule or DAML package is a coordinated compatibility
change, and a successful TypeScript build alone does not prove ledger compatibility.
