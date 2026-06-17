# Docs site

Public documentation for this package is published from the **Fairmint web** monorepo:

- **Site:** [ocp.canton.fairmint.com](https://ocp.canton.fairmint.com/) (Cloudflare Pages with this project's custom domain)
- **Source:** [github.com/Fairmint/web](https://github.com/Fairmint/web) — Astro app under `apps/ocp-canton-sdk`

## Local exploration

- **Node 22+** (align with CI; publish workflow pins 22.14).
- After `npm install` and `npm run build`, use your IDE on `dist/index.d.ts` or **`src/`** — public surfaces carry **TSDoc/JSDoc** (see `OcpClient`, `CapTableBatch`, **`createFactory`**).
- **Examples & IDs:** TypeDoc, `.d.ts`, and IDE snippets use plain `string` IDs; link to branded helpers (`types/branded.ts`, e.g. `toPartyId` / `toContractId`) only when documenting optional strict typing (see architecture tree on [[Home]]).
- Wiki [[Home]] documents **`createFactory`** / **`OcpFactory`** for ledgers without bundled mainnet–devnet factory metadata.

## Publishing

The npm publish workflow in this repository **does not** generate or deploy documentation. Build and release the public site from **[Fairmint/web](https://github.com/Fairmint/web)**.

**History:** This repo used to ship API reference via TypeDoc to GitHub Pages; that pipeline was removed in [PR #367](https://github.com/Fairmint/ocp-canton-sdk/pull/367) in favor of the unified Astro docs app above.

_Last reviewed: 2026-06-17_
