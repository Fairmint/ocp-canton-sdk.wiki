# Observability and Tracing

OCP write operations support optional **logging**, **metrics**, and **command context** forwarding to Canton. Hooks are best-effort: failures inside `SdkLogger` or `SdkMetrics` callbacks do not change ledger command outcomes.

Types are exported from the package root (`CommandContext`, `SdkLogger`, `SdkMetrics`, `OcpObservabilityOptions`, `CommandObservabilityOptions`).

## Command context

`CommandContext` fields are merged onto Canton `submitAndWaitForTransactionTree` params:

| Field | Purpose |
| ----- | ------- |
| `workflowId` | Business process ID persisted by Canton on submitted commands |
| `commandId` | Unique command ID for deduplication and operator diagnostics |
| `submissionId` | Unique submission ID for retry tracking through completions |
| `traceContext` | Distributed tracing metadata forwarded to Canton and SDK logs |

**Merge order:** client `defaultContext` → per-call `defaultContext` (if any) → per-call `context`. Later values override earlier ones for each field.

**`commandId` precedence (cap table batch only):** `CapTableBatch.commandId` / `capTable.update({ commandId })` **>** merged `context.commandId` **>** merged `defaultContext.commandId` **>** auto-generated id (`update-captable-...`) when omitted.

## Client configuration

Pass hooks on the `OcpClient` constructor:

```typescript
import { Canton } from '@fairmint/canton-node-sdk';
import { OcpClient, type SdkLogger, type SdkMetrics } from '@open-captable-protocol/canton';

const logger: SdkLogger = {
  debug: (msg, ctx) => console.debug(msg, ctx),
  info: (msg, ctx) => console.info(msg, ctx),
  warn: (msg, ctx) => console.warn(msg, ctx),
  error: (msg, ctx) => console.error(msg, ctx),
};

const metrics: SdkMetrics = {
  commandSubmitted: (templateId, choice) => { /* … */ },
  commandSucceeded: (templateId, choice, durationMs) => { /* … */ },
  commandFailed: (templateId, choice, errorType) => { /* … */ },
};

const canton = new Canton({ network: 'localnet' });
const ocp = new OcpClient({
  ledger: canton.ledger,
  logger,
  metrics,
  defaultContext: { workflowId: 'cap-table-sync' },
});
```

`ocp.observability` exposes the resolved client-level options (`logger`, `metrics`, `defaultContext`).

### Per-call overrides

Write params extend `CommandObservabilityOptions`: optional `logger`, `metrics`, `defaultContext`, and `context`. Per-call `logger` / `metrics` override the client defaults for that submission only.

```typescript
await ocp.OpenCapTable.issuerAuthorization.authorize({
  issuer: issuerPartyId,
  context: {
    commandId: 'authorize-issuer-42',
    traceContext: { traceparent: '00-…' },
  },
});
```

## Hook signatures and when they fire

Implemented in `submitObservedTransactionTree` (`src/observability.ts`):

| Hook | When |
| ---- | ---- |
| `logger.debug('Submitting Canton command', …)` | Immediately before ledger submit |
| `metrics.commandSubmitted(templateId, choice)` | Same moment |
| `logger.info('Canton command succeeded', …)` | After successful submit (includes `updateId`, `durationMs`) |
| `metrics.commandSucceeded(templateId, choice, durationMs)` | Same moment |
| `logger.error('Canton command failed', …)` | On submit failure (includes `errorType`, `errorMessage`, `durationMs`) |
| `metrics.commandFailed(templateId, choice, errorType)` | Same moment |

Log/metric context includes `operation`, `templateId`, `choice`, and the resolved `workflowId`, `commandId`, `submissionId`, and `traceContext`.

## Wired write paths

These paths call `submitObservedTransactionTree` today:

| API | `operation` telemetry |
| --- | --------------------- |
| `OpenCapTable.capTable.update()` → `CapTableBatch.execute()` | `capTable.update` |
| `OpenCapTable.capTable.archive()` | `archiveCapTable` |
| `createFactory()` (package export) | `createFactory` |
| `OpenCapTable.issuerAuthorization.authorize()` | `authorizeIssuer` |
| `OpenCapTable.issuerAuthorization.withdraw()` | `withdrawAuthorization` |

`archiveFullCapTable` does not forward observability options.

Read paths and manual `CapTableBatch.build()` (submit outside the SDK) do not invoke these hooks unless you wire them yourself.

## Environment helpers caveat

`OcpClient.create()`, `fromEnv()`, `forLocalNet()`, `forDevNet()`, `forTestNet()`, and `forMainNet()` build Canton clients from presets or env vars but **do not** accept `logger`, `metrics`, or `defaultContext` today. Use `new OcpClient({ ledger, … })` with injected clients when you need write observability.

## Peer dependency

`traceContext` requires **`@fairmint/canton-node-sdk` ≥ 0.0.208** (see `package.json` `peerDependencies`).

## Examples

### Idempotent cap table update with tracing

```typescript
const batch = ocp.OpenCapTable.capTable.update({
  capTableContractId,
  actAs: [issuerParty],
  commandId: 'update-cap-table-123', // stable across retries
  context: { traceContext: { traceparent: '00-abc…' } },
});

batch.create('stakeholder', stakeholderData);
await batch.execute();
```

### Standalone `createFactory` with metrics

```typescript
import { createFactory } from '@open-captable-protocol/canton';

await createFactory(ledger, {
  systemOperator: operatorPartyId,
  metrics,
  context: { workflowId: 'bootstrap-factory' },
});
```

## For contributors

`submitObservedTransactionTree` is the internal helper for observed writes. New ledger-mutating entry points should route through it (or equivalent) so logging, metrics, and context forwarding stay consistent.
