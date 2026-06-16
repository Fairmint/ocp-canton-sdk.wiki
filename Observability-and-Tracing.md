# Observability and Tracing

The SDK accepts optional command context and observability hooks on write operations. These options are non-breaking: callers can omit them and keep the existing behavior.

## Command context

```typescript
import { OcpClient, type CommandContext } from '@open-captable-protocol/canton';

const defaultContext: Partial<CommandContext> = {
  workflowId: 'issuer-onboarding',
};

const ocp = new OcpClient({
  ledger: canton.ledger,
  validator: canton.validator,
  defaultContext,
});
```

Supported context fields:

- `workflowId`: business process identifier persisted by Canton on submitted commands.
- `commandId`: command identifier used for diagnostics and ledger command deduplication.
- `submissionId`: submission identifier used for retry tracking through completions.
- `traceContext`: distributed tracing metadata forwarded to Canton command submissions and included in SDK log context.

`workflowId`, `commandId`, `submissionId`, and `traceContext` are forwarded to Canton command submissions when present. Trace-context forwarding requires `@fairmint/canton-node-sdk` with submit-and-wait `traceContext` support.

## Logger hooks

Pass any logger that implements the `SdkLogger` interface:

```typescript
import type { SdkLogger } from '@open-captable-protocol/canton';

const logger: SdkLogger = {
  debug: (message, context) => console.debug(message, context),
  info: (message, context) => console.info(message, context),
  warn: (message, context) => console.warn(message, context),
  error: (message, context) => console.error(message, context),
};

const ocp = new OcpClient({
  ledger: canton.ledger,
  logger,
});
```

Write operations emit:

- `debug` before command submission.
- `info` after successful submission, including `updateId` and `durationMs`.
- `error` when ledger submission fails, including `durationMs`, `errorType`, and `errorMessage`.

Logger failures are best-effort and do not change ledger command outcomes.

## Metrics hooks

Pass any metrics adapter that implements `SdkMetrics`:

```typescript
import type { SdkMetrics } from '@open-captable-protocol/canton';

const metrics: SdkMetrics = {
  commandSubmitted: (templateId, choice) => statsd.increment('ocp.command.submitted', { templateId, choice }),
  commandSucceeded: (templateId, choice, durationMs) =>
    statsd.timing('ocp.command.duration', durationMs, { templateId, choice }),
  commandFailed: (templateId, choice, errorType) =>
    statsd.increment('ocp.command.failed', { templateId, choice, errorType }),
};

const ocp = new OcpClient({
  ledger: canton.ledger,
  metrics,
});
```

Metrics failures are also best-effort and do not change ledger command outcomes.

## Per-call context

Per-call context merges over client defaults:

```typescript
await ocp.OpenCapTable.issuerAuthorization.authorize({
  issuer: issuerParty,
  context: {
    workflowId: 'issuer-onboarding',
    commandId: 'authorize-issuer-123',
    submissionId: 'submission-123',
    traceContext: { traceId, spanId },
  },
});
```

`capTable.update()` also accepts a top-level `commandId` for deterministic `UpdateCapTable` retries:

```typescript
const batch = ocp.OpenCapTable.capTable.update({
  capTableContractId,
  actAs: [issuerParty],
  commandId: 'update-cap-table-123',
  context: {
    workflowId: 'cap-table-import',
    traceContext: { traceId, spanId },
  },
});

batch.create('stakeholder', stakeholder);
await batch.execute();
```

For `capTable.update()`, the top-level `commandId` takes precedence over `context.commandId` and `defaultContext.commandId`.
