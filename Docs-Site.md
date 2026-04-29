# Docs site

Public documentation for this package is published from the **Fairmint web** monorepo:

- **Site:** [ocp.canton.fairmint.com](https://ocp.canton.fairmint.com/) (Cloudflare Pages with this project’s custom domain)
- **Source:** [github.com/fairmint/web](https://github.com/fairmint/web) — Astro app under `apps/ocp-canton-sdk`

## Local exploration

- **Node 22+** (align with CI; publish workflow pins 22.14).
- After `npm install` and `npm run build`, use your IDE on `dist/index.d.ts` or **`src/`** — public surfaces carry **TSDoc/JSDoc** (see `OcpClient`, `CapTableBatch`, extensions).

## Publishing

The npm publish workflow in this repository **does not** generate or deploy documentation. Build and release the public site from **fairmint/web**.

**History:** This repo used to ship API reference via TypeDoc to GitHub Pages; that pipeline was removed in [PR #367](https://github.com/fairmint/ocp-canton-sdk/pull/367) in favor of the unified Astro docs app above.
