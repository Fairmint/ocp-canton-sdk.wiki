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
import { OcpClient, loadEnvironmentConfigFromEnv, validateConfig } from '@open-captable-protocol/canton';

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

const fromEnv = loadEnvironmentConfigFromEnv();
const validation = validateConfig(fromEnv);
for (const warning of validation.warnings) console.warn(warning);
```

Available helpers:

* `OcpClient.create(options)` creates a client from an explicit environment config.
* `OcpClient.forLocalNet(options)` uses cn-quickstart defaults.
* `OcpClient.forDevNet(options)`, `OcpClient.forTestNet(options)`, and `OcpClient.forMainNet(options)` require explicit hosted ledger URL and OAuth2 credentials.
* `OcpClient.fromEnv(options)` reads `CANTON_*` variables and accepts per-call overrides.

## Presets

`localnet` defaults to cn-quickstart endpoints:

* Ledger JSON API: `http://localhost:3975`
* Validator API: `http://localhost:3903`
* Scan API: `http://localhost:4000/api/scan`
* Auth mode: `shared-secret`
* Shared secret: `unsafe`
* Provider: `app-provider`

`devnet`, `testnet`, and `mainnet` use OAuth2 and require `ledgerApiUrl`, `authUrl`, `clientId`, and `clientSecret`. `validatorApiUrl` is optional, but validator-backed helpers need a validator API client.

`scratchnet` and `custom` do not provide fixed endpoints. Pass explicit API URLs and auth settings, then provide a factory override when the network does not have bundled OCP Factory coordinates.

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
* `CANTON_PARTY_ID` or `CANTON_PARTY`
* `CANTON_USER_ID`
* `CANTON_MANAGED_PARTIES`
* `CANTON_AUDIENCE`
* `CANTON_SCOPE`
* `CANTON_DEBUG`

`CANTON_MANAGED_PARTIES` is comma-separated. `CANTON_DEBUG` accepts `1`, `true`, `yes`, or `on`.

## Validation Behavior

Use `validateConfig(input)` to inspect errors and warnings before constructing a client, or `resolveEnvironmentConfig(input)` to throw on invalid config.

Important checks:

* Unknown `CANTON_ENVIRONMENT` values are rejected instead of silently becoming `custom`.
* Known environment URLs must match the configured environment. For example, a `devnet` ledger URL with `environment: 'mainnet'` is invalid.
* OAuth2 configs require `authUrl`, `clientId`, and `clientSecret`.
* `shared-secret` auth is not allowed for `mainnet`.
* Direct string inputs are trimmed before the resolved config is returned.
* `isProduction()` is true only for `mainnet`.
* Injected clients with an environment label must match the underlying ledger network.
