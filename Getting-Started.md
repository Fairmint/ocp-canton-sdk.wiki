# Getting started

The SDK provides OCF-shaped reads and atomic Open Cap Table writes over the low-level Canton client.

```bash
npm install @open-captable-protocol/canton \
  @fairmint/canton-node-sdk \
  @fairmint/open-captable-protocol-daml-js
```

Prefer explicit client ownership:

```ts
import { Canton } from '@fairmint/canton-node-sdk';
import { OcpClient } from '@open-captable-protocol/canton';

const canton = new Canton({ network: 'localnet' });
const ocp = new OcpClient({
  ledger: canton.ledger,
  validator: canton.validator,
  factory: {
    contractId: process.env.OCP_FACTORY_CONTRACT_ID!,
    templateId: process.env.OCP_FACTORY_TEMPLATE_ID!,
  },
  environment: 'localnet',
});
```

`ledger` is required. `validator` is optional for cap-table-only behavior. Networks without bundled
OCP Factory metadata require the coordinates of an existing deployment; deploying the factory is an
environment bootstrap concern.

Static environment helpers can build the low-level clients from explicit configuration. Read
[[Environment and observability]] before using them. For the exact constructor and exported types,
inspect [`OcpClient.ts`](https://github.com/Fairmint/ocp-canton-sdk/blob/main/src/OcpClient.ts) and
[`src/index.ts`](https://github.com/Fairmint/ocp-canton-sdk/blob/main/src/index.ts).
