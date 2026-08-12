# Contributing

Use Node.js 22 or newer. Then run the repository baseline:

```bash
git submodule update --init --recursive libs/Open-Cap-Format-OCF
npm install
npm run fix
npm run test:ci
npm run test:declarations
npm run build
```

Run `npm run localnet:verify` when ledger, DAML, conversion, or integration behavior changes.

Before editing a public type or converter, read [[Architecture]] and the relevant accepted ADR. Keep
narrative here; keep exact signatures, invariants, and examples close to current source and tests.
