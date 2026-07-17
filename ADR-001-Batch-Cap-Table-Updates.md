# ADR 001: Batch Cap Table updates

**Status:** Accepted  
**Date:** 2026-01-12

## Decision

Use `OcpClient.OpenCapTable.capTable.update()` and `CapTableBatch` as the primary write path. The
builder maps OCF-shaped creates, edits, and deletes into one DAML `UpdateCapTable` exercise.

## Why

- related changes are atomic;
- one typed dispatcher matches the DAML union;
- entity-specific conversion stays discoverable in per-entity folders; and
- callers can build, inspect, submit, and retry one coherent command.

`commandId` is stable across retries of the same logical update; `submissionId` identifies an
attempt. Reads remain individual contract queries and may require `readAs`.

## Drill down

- [Batch implementation](https://github.com/Fairmint/ocp-canton-sdk/tree/main/src/functions/OpenCapTable/capTable)
- [LocalNet integration tests](https://github.com/Fairmint/ocp-canton-sdk/tree/main/test/integration)
- [Original implementation PR](https://github.com/Fairmint/ocp-canton-sdk/pull/388)
