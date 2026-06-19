# Environment Configuration

The SDK accepts explicit runtime clients and also includes opt-in helpers for common Canton environments.

## Explicit Clients

Use the constructor when your application already owns the Canton SDK client lifecycle.

```ts
import { OcpClient } from '@open-captable-protocol/canton';

// Assume `canton` is an initialized `@fairmint/canton-node-sdk` client instance.
const ocp = new OcpClient({ ledger: canton.ledger, validator: canton.validator });
```

The constructor does not build hidden clients. The same instances passed in are exposed as `ocp.ledger` and `ocp.validator`.

## Preset Helpers

Use preset helpers when the OCP SDK should create the underlying Canton clients from an environment configuration.

```ts
import { OcpClient } from '@open-captable-protocol/canton';

const local = OcpClient.forLocalNet({ party: 'app_provider::party' });

const devnet = OcpClient.forDevNet({
  ledgerApiUrl: process.env.CANTON_LEDGER_API_URL!,
  validatorApiUrl: process.env.CANTON_VALIDATOR_API_URL,
  authUrl: process.env.CANTON_AUTH_URL!,
  clientId: process.env.CANTON_CLIENT_ID!,
  clientSecret: process.env.CANTON_CLIENT_SECRET!,
  provider: '5n',
  partyId: process.env.CANTON_PARTY_ID,
});

const fromEnv = OcpClient.fromEnv({
  // optional per-call overrides, e.g. factory or productionSafetyChecks
});
```

Available helpers:

* `OcpClient.create(options)` — explicit environment config (e.g. `scratchnet`; no `forScratchNet` helper).
* `OcpClient.forLocalNet(options)` — cn-quickstart defaults.
* `OcpClient.forDevNet(options)`, `OcpClient.forTestNet(options)`, `OcpClient.forMainNet(options)` — hosted OAuth2; require explicit API URLs and credentials.
* `OcpClient.fromEnv(options)` — reads `CANTON_*` variables; optional per-call overrides.

### `fromEnv()` example

```ts
import { OcpClient } from '@open-captable-protocol/canton';

const ocp = OcpClient.fromEnv({
  factory: { contractId: '...', templateId: '...' }, // required for localnet / testnet / scratchnet / custom
  productionSafetyChecks: true,
});
```

### Scratchnet

No dedicated `forScratchNet` helper. Pass explicit URLs and auth, plus a factory override:

```ts
const ocp = OcpClient.create({
  environment: 'scratchnet',
  ledgerApiUrl: process.env.CANTON_LEDGER_API_URL!,
  authUrl: process.env.CANTON_AUTH_URL!,
  clientId: process.env.CANTON_CLIENT_ID!,
  clientSecret: process.env.CANTON_CLIENT_SECRET!,
  factory: { contractId: '...', templateId: '...' },
});
```

## Presets

`localnet` defaults to cn-quickstart endpoints:

* Ledger JSON API: `http://localhost:3975`
* Validator API: `http://localhost:3903`
* Scan API: `http://localhost:4000/api/scan`
* Auth mode: `shared-secret`
* Shared secret: `unsafe`
* Provider: `app-provider`

`devnet`, `testnet`, and `mainnet` use OAuth2 and require `ledgerApiUrl`, `authUrl`, `clientId`, and `clientSecret`. `validatorApiUrl` is optional, but validator-backed helpers need a validator API client.

`scratchnet` and `custom` do not provide fixed endpoints. Pass explicit API URLs and auth settings.

## Factory Override Scope

Bundled OCP Factory coordinates (`ocp-factory-contract-id.json` in `@fairmint/open-captable-protocol-daml-js`) apply only to **mainnet** and **devnet**.

**testnet**, **scratchnet**, **custom**, and **localnet** require an explicit client-level `factory: { contractId, templateId }` (or per-call `factoryContractId` / `factoryTemplateId` on `authorize()`). Deploy with `createFactory()` when needed. See [[Home#ocpfactory-and-createfactory-custom-networks|OcpFactory and createFactory (custom networks)]].

## Auto-Detection

When `CANTON_ENVIRONMENT` (or `CANTON_CURRENT_NETWORK`) is omitted:

* If `CANTON_LEDGER_API_URL` is set → `detectEnvironment(ledgerApiUrl)` infers the preset from URL tokens (`devnet`, `testnet`, `mainnet`, `scratchnet` / `scratch`, localhost → `localnet`; otherwise `custom`).
* If no env vars are set → defaults to the **localnet** preset.

## Environment Variables

`loadEnvironmentConfigFromEnv()` supports:

* `CANTON_ENVIRONMENT` or `CANTON_CURRENT_NETWORK`
* `CANTON_LEDGER_API_URL` or `CANTON_LEDGER_JSON_API_URL`
* `CANTON_VALIDATOR_API_URL` or `CANTON_VALIDATOR_API_URI`
* `CANTON_SCAN_API_URL` or `CANTON_SCAN_API_URI`
* `CANTON_AUTH_MODE`
* `CANTON_AUTH_URL`
* `CANTON_CLIENT_ID`
* `CANTON_CLIENT_SECRET`
* `CANTON_SHARED_SECRET`
* `CANTON_PROVIDER` or `CANTON_CURRENT_PROVIDER`
* `CANTON_PARTY_ID` or `CANTON_PARTY` (`party` is an alias for `partyId` in config objects)
* `CANTON_USER_ID`
* `CANTON_MANAGED_PARTIES`
* `CANTON_AUDIENCE`
* `CANTON_SCOPE`
* `CANTON_DEBUG`

`CANTON_MANAGED_PARTIES` is comma-separated. `CANTON_DEBUG` accepts `1`, `true`, `yes`, or `on`.

## Client Metadata

Environment helpers set `ocp.environment` (`OcpEnvironment`). Helpers:

* `ocp.isLocalNet()` — `true` only when `environment === 'localnet'`
* `ocp.isProduction()` — `true` only for **mainnet**

### Production safety checks

`productionSafetyChecks` on `fromEnv()` / `create()` / preset helpers, plus `setProductionSafetyChecks()` and `areProductionSafetyChecksEnabled()`, track intent only today — no enforcement is wired yet.

## Canton Network Mapping

`toCantonNetwork()` maps OCP environments to Canton SDK `network` values when building clients:

* `scratchnet` and `custom` → Canton `network: 'localnet'`
* All other presets pass through (`localnet`, `devnet`, `testnet`, `mainnet`)

Injected clients with an `environment` label must match the underlying ledger network after this mapping.

## Config API (exported)

From `src/environment.ts` (re-exported at package root):

* `resolveEnvironmentConfig`, `validateConfig`, `loadEnvironmentConfigFromEnv`
* `detectEnvironment`, `toCantonConfig`, `toCantonNetwork`
* `ENVIRONMENT_PRESETS`, `createSharedSecretTokenGenerator`

## Validation Behavior

Use `validateConfig(input)` to inspect errors and warnings before constructing a client, or `resolveEnvironmentConfig(input)` to throw on invalid config.

Important checks:

* Unknown `CANTON_ENVIRONMENT` values are rejected instead of silently becoming `custom`.
* Known environment URLs must match the configured environment. For example, a `devnet` ledger URL with `environment: 'mainnet'` is invalid.
* OAuth2 configs require `authUrl`, `clientId`, and `clientSecret`.
* `shared-secret` auth is not allowed for `mainnet`.
* Direct string inputs are trimmed before the resolved config is returned.

_Last reviewed: 2026-06-19_
