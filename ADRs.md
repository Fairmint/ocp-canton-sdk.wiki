# Architecture decisions

| ADR | Status | Decision |
| --- | --- | --- |
| [[ADR 001 Batch Cap Table Updates]] | Accepted | Use one fluent, atomic `UpdateCapTable` write path |
| [[ADR 002 OCF Entity Metadata Registry]] | Accepted | Derive batch, read, and state metadata from one registry |

ADRs record durable choices, not API catalogs. Always verify the implementation links against the
current package line.
