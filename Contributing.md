# Contributing to OCP Canton SDK

## Code Style Guide

This document outlines the coding patterns and conventions used in this project to ensure
consistency and maintainability.

### TypeScript Standards

#### Strict Typing

- **Never use `any`** — it bypasses the type checker; use explicit types and DAML-generated types instead
- **`unknown` is allowed only at untyped boundaries** (e.g. external JSON); narrow with type guards, `typeof`, or `in` before reading properties — do not treat `unknown` as a free-form escape hatch
- Always specify explicit types for function parameters and return values
- Prefer type inference for local variables where the type is obvious
- Use proper DAML-generated types from `@fairmint/open-captable-protocol-daml-js`
- **Use type guards** instead of `as any` casts when dealing with external data
- **Extract minimal types** from external libraries when full types are too complex

```typescript
// ❌ Bad - using 'any' to bypass type checking
function process(data: any): any {
  return data;
}

const event = response.event as any; // ❌ Bad

// ✅ Good - proper types
function process(data: OcfStockCancellation): ProcessedData {
  return { ...data, processed: true };
}

// ✅ Good - type guard for external data
function isCreatedEvent(event: unknown): event is CreatedEventData {
  return typeof event === 'object' && event !== null && 'CreatedTreeEvent' in event;
}

if (isCreatedEvent(event)) {
  const contractId = event.CreatedTreeEvent.value.contractId; // Type-safe!
}
```

#### Type Utilities

Use the type conversion utilities from `src/utils/typeConversions.ts`:

- `normalizeNumericString(value)` - Normalize and validate DAML numeric string fields
- `optionalNumberToString(value)` - Pass through optional numeric strings, null for absent values
- `optionalString(value)` - Convert empty strings or undefined to null
- `cleanComments(comments)` - Filter and clean comments arrays
- `dateStringToDAMLTime(date)` - Convert date strings to DAML time format
- `monetaryToDaml(monetary)` - Convert monetary objects to DAML format

### Create Function Pattern

**Cap table writes:** Use batch **`UpdateCapTable`** via `OcpClient.OpenCapTable.capTable.update()` / `CapTableBatch` as the primary path for creates, edits, and deletes on the CapTable (see [[ADR-001-Batch-Cap-Table-Updates|ADR-001]]). Per-choice `Create{Entity}` / `buildCreate...Command` patterns below still apply where you exercise legacy issuer-scoped choices or mirror the same field-mapping discipline in `*DataToDaml` converters.

All "create" functions should follow this consistent pattern:

```typescript
export function buildCreate{Entity}Command(
  params: Create{Entity}Params
): CommandWithDisclosedContracts {
  const { {entity}Data: d } = params;

  // Validation (fail fast)
  if (!d.id) throw new Error('{entity}.id is required');

  const choiceArguments: Fairmint.OpenCapTable.Issuer.Create{Entity} = {
    {entity}_data: {
      // List all fields explicitly (DO NOT use spread operator)
      id: d.id,
      security_id: d.security_id,
      date: dateStringToDAMLTime(d.date),
      quantity: normalizeNumericString(d.quantity),
      optional_field: optionalString(d.optional_field),
      comments: cleanComments(d.comments),
    },
  };

  const command: Command = {
    ExerciseCommand: {
      templateId: Fairmint.OpenCapTable.Issuer.Issuer.templateId,
      contractId: params.issuerContractId,
      choice: 'Create{Entity}',
      choiceArgument: choiceArguments,
    },
  };

  const disclosedContracts: DisclosedContract[] = [params.featuredAppRightContractDetails];

  return { command, disclosedContracts };
}
```

#### Key Principles

1. **List all fields explicitly** - DO NOT use spread operator (`...d`)
2. **Use type-safe utilities** instead of inline conversions
3. **Inline single-use functions** - avoid helper functions that are only called once
4. **Validate early** - throw errors at the start of the function
5. **Keep it flat** - avoid unnecessary nesting or intermediate variables

### Examples

#### ✅ Good: Explicit Field Listing with Transformations

```typescript
const choiceArguments: Fairmint.OpenCapTable.Issuer.CreateStockCancellation = {
  cancellation_data: {
    id: d.id,
    object_type: d.object_type,
    date: dateStringToDAMLTime(d.date),
    security_id: d.security_id,
    reason_text: d.reason_text,
    quantity: normalizeNumericString(d.quantity),
    balance_security_id: d.balance_security_id ?? null,
    comments: cleanComments(d.comments),
  },
};
```

#### ❌ Bad: Using Spread Operator

```typescript
// Don't do this - it may include extra fields or wrong types
const choiceArguments = {
  cancellation_data: {
    ...d, // ❌ Spread is not allowed
    date: dateStringToDAMLTime(d.date),
  },
};
```

#### ❌ Bad: Unnecessary Helper Function

```typescript
// Don't do this if it's only used once
function cancellationDataToDaml(d: CancellationData) {
  return {
    id: d.id,
    date: dateStringToDAMLTime(d.date),
    // ... many fields manually listed
  };
}

const choiceArguments = {
  cancellation_data: cancellationDataToDaml(d),
};
```

#### ❌ Bad: Manual Type Conversions

```typescript
// Don't do this
quantity: typeof d.quantity === 'number' ? d.quantity.toString() : d.quantity,
optional_text: d.optional_text === '' ? null : (d.optional_text ?? null),

// Use utilities instead
quantity: normalizeNumericString(d.quantity),
optional_text: optionalString(d.optional_text),
```

### Null vs Undefined

- **Use `null`** for DAML optional fields (DAML doesn't have undefined)
- **Use `undefined`** for TypeScript optional parameters
- **Use `??` (nullish coalescing)** instead of `||` for default values

```typescript
// ✅ Good
const value = d.optional_field ?? null;

// ❌ Bad - treats 0, false, '' as falsy
const value = d.optional_field || null;
```

### Array Handling

```typescript
// ✅ Good - explicit handling
comments: cleanComments(d.comments),
items: (d.items ?? []).map(transform),

// ❌ Bad - implicit coercion
comments: d.comments || [],
```

### Naming Conventions

- **Functions**: `camelCase`, descriptive verb phrases (`buildCreateStockCommand`)
- **Types/Interfaces**: `PascalCase` (`CreateStockParams`)
- **Constants**: `UPPER_SNAKE_CASE` for true constants, `camelCase` for readonly maps
- **Parameters**: Single letter `d` for data within transformation functions
- **Destructuring**: Extract with meaningful aliases (`const { cancellationData: d } = params`)

### Import Organization

Group imports by category with blank lines between:

```typescript
// 1. External dependencies
import { Fairmint } from '@fairmint/open-captable-protocol-daml-js';

// 2. Internal utilities
import {
  dateStringToDAMLTime,
  monetaryToDaml,
  cleanComments,
  normalizeNumericString,
  optionalString,
} from '../../utils/typeConversions';

// 3. Type imports
import type { OcfStockIssuanceData, CommandWithDisclosedContracts } from '../../types';
import type {
  Command,
  DisclosedContract,
} from '@fairmint/canton-node-sdk/build/src/clients/ledger-json-api/schemas/api/commands';
```

### Error Messages

- Be specific about what's missing: `'stockIssuance.id is required'`
- Include context in error messages: `Unknown stock issuance type: ${t}`
- Fail fast - validate at the start of functions

### Error Handling Philosophy

**Prefer failing over silently ignoring problems.**

```typescript
// ❌ Bad - silently swallows errors, hides real problems
try {
  await riskyOperation();
} catch {
  // assume it's fine
}

// ❌ Bad - makes test "pass" when it didn't actually run
test('does something', async () => {
  if (!isInfrastructureAvailable()) return; // silent skip = misleading pass
  // ...actual test
});

// ✅ Good - fails visibly with context
try {
  await riskyOperation();
} catch (error) {
  throw new Error(`Failed to do X because: ${error.message}`);
}

// ✅ Good - test fails clearly if infrastructure is missing
test('does something', async () => {
  const ctx = getContext(); // throws if not available
  // ...actual test
});
```

**Rules:**

- No empty catch blocks
- No early returns that make tests appear to pass
- If something can fail, it should fail visibly
- Include actionable context in error messages

### Comments

- Avoid obvious comments - code should be self-documenting
- Use comments for:
  - Complex business logic
  - Non-obvious workarounds
  - Explaining "why" not "what"
- JSDoc for public APIs only

User-facing examples in JSDoc/TSDoc should prefer plain string IDs unless the change specifically demonstrates branded types.

```typescript
// ❌ Bad - obvious
// Convert date to DAML time
const date = dateStringToDAMLTime(d.date);

// ✅ Good - explains why
// Filter out placeholder ranges (0,0) that indicate no share numbers
.filter((range) => !(range.starting_share_number === '0' && range.ending_share_number === '0'))
```

### Testing Patterns

- Test files should be co-located or in `test/` directory
- Use descriptive test names: `'should throw error when id is missing'`
- Follow Arrange-Act-Assert pattern
- Mock external dependencies
- Avoid testing implementation details
- **Extract repeated logic into utilities** in `test/integration/utils/`
- **Use type-safe helpers** like `extractContractIdOrThrow()` instead of inline `as any` casts

**Transaction tree parsing:** Use `extractEventsFromTransaction` or `findCreatedEventByTemplateId` from `@fairmint/canton-node-sdk` for ledger tree responses. OCP's `findCreatedEventsByTemplateId` in `src/utils/transactionHelpers.ts` delegates to `extractEventsFromTransaction` and filters by template identity.

```typescript
// ❌ Bad - duplicated, type-unsafe
const tree = result.transactionTree as any;
const eventsById = tree.eventsById ?? {};
let contractId = '';
for (const event of Object.values(eventsById)) {
  const eventData = event as any;
  if (eventData.CreatedTreeEvent?.value?.templateId?.includes('MyTemplate')) {
    contractId = eventData.CreatedTreeEvent.value.contractId;
  }
}

// ✅ Good - reusable, type-safe
import { extractContractIdOrThrow } from '../utils';
const contractId = extractContractIdOrThrow(result, 'MyTemplate');
```

### Pre-PR Checklist

**All of the following checks must pass before opening a PR:**

```bash
npm run fix                   # ESLint + Prettier auto-fix (REQUIRED)
npm run test:ci               # Unit tests + typecheck (CI parity)
npm run test:integration      # LocalNet integration tests (when ledger/DAML changes apply)
```

`npm run test:ci` runs `typecheck` before Jest (same as CI). Run integration tests when your change touches DAML contracts, converters, or LocalNet harness code. CI runs integration tests separately in **`test-ocp-quickstart.yml`** (`localnet:smoke` + `localnet:test`).

**Integration prerequisite chain:** Transaction tests create real ledger entities before posting dependent events. Use `setupStockSecurity`, `setupWarrantSecurity`, `getCapTableDetails`, etc. from `test/integration/utils/setupTestData.ts` — see `issuer.integration.test.ts` or `capTableBatch.integration.test.ts`.

The CI pipeline will fail if any of these checks do not pass.

### Git Commit Messages

Automated npm releases from `main` are outlined on [[Home]] (NPM Publishing).

- Use conventional commits format: `type(scope): description`
- Types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`
- Keep first line under 72 characters
- Add detail in body if needed

Examples:

```
feat(stock-cancellation): add support for optional comments
fix(type-conversions): handle empty strings in optionalString
refactor(create-commands): extract shared field mapping helper
```

## Architecture

### File Organization

```
src/
├── functions/
│   ├── OpenCapTable/     # OCF entities, capTable batch, reads/writes
│   │   ├── capTable/
│   │   ├── factory/      # createFactory (custom-network OcpFactory deploy)
│   │   ├── stakeholder/
│   │   └── ...
├── types/
├── utils/
│   └── typeConversions.ts
└── OcpClient.ts          # Facade; inject ledger (+ optional validator) from canton-node-sdk
```

### Dependencies

- **Minimize dependencies** on external packages
- Use exact versions for critical dependencies
- Document why non-obvious dependencies are needed

### Adding new entity types

1. **Entity folder** — `{entityType}DataToDaml.ts`, `get{EntityType}AsOcf.ts`, `index.ts` under `src/functions/OpenCapTable/{entityType}/`.
2. **`ENTITY_REGISTRY` entry** (required) — add to `src/functions/OpenCapTable/capTable/batchTypes.ts`. Include `objectType`, `dataField`, `capTableField`, `batchName`, and flags like `supportsCreate` / `supportsDelete` when applicable. Derived maps (`ENTITY_TAG_MAP`, `ENTITY_DATA_FIELD_MAP`, `ENTITY_OBJECT_TYPE_MAP`, `FIELD_TO_ENTITY_TYPE`, etc.) are built from the registry — do not maintain them separately.
3. **`OCF_OBJECT_TYPE_TO_ENTITY_TYPE`** — add `[objectType]: '{entityType}'` in the same file (must mirror `ENTITY_REGISTRY`; skip `planSecurity*` aliases). Enables `OpenCapTable.getByObjectType()`.
4. **Dispatchers** — route `capTable/ocfToDaml.ts` and read dispatch to the new converters (dispatcher only; no implementations in `capTable/`).
5. **`OcpClient` read API** — if `getEntityAsOcf` already handles the type via `convertToOcf`, wire `genericEntity('yourType')` on `OpenCapTable`. Use a dedicated `get*AsOcf` wrapper only when the reader needs extra behavior beyond the generic path.
6. **Tests** — unit fixtures plus integration test under `test/integration/entities/`.

`OCF_METADATA` in `src/utils/ocfMetadata.ts` is a separate, partial registry for transaction helpers — extend it only when those helpers need the new type.

See [[ADR-002-OCF-Entity-Metadata-Registry|ADR-002]] for registry design.

## License

By contributing, you agree your contributions are licensed under the same terms as the project: **GPL-3.0-only** (see repository `LICENSE`).

## Questions?

If you're unsure about a pattern or have suggestions for improvements, open an issue for discussion.

_Last reviewed: 2026-06-17_
