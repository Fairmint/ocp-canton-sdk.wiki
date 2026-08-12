# Environment and observability

Use constructor injection when an application already owns a configured Canton runtime. It keeps
authentication, connection reuse, logging, and lifecycle visible. Environment helpers are a
convenience, not a second source of network truth.

[`src/environment.ts`](https://github.com/Fairmint/ocp-canton-sdk/blob/main/src/environment.ts)
contains the supported presets and `CANTON_*` parsing. Hosted configurations require explicit API
URLs and OAuth credentials. Factory coordinates are a pair; partial overrides are rejected.

## Command evidence

The constructor accepts `logger`, `metrics`, and `defaultContext`. Write calls can add or override
`workflowId`, `commandId`, `submissionId`, and Canton trace context.

Observed write paths emit best-effort submitted, succeeded, and failed hooks. Hook failures do not
change a ledger command's outcome. Integrators must prevent loggers from exposing secrets or
sensitive OCF payloads.

Use a stable command ID for one logical operation and a distinct submission ID for each attempt.
Correlate ambiguous failures with Canton completions or updates before retrying. The current
[observability source](https://github.com/Fairmint/ocp-canton-sdk/blob/main/src/observability.ts) and
tests define the exact hook surface.
