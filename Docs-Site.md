# Docs site

Public documentation for this package is published from the **Fairmint web** monorepo:

- **Site:** [ocp-canton-sdk.fairmint.com](https://ocp-canton-sdk.fairmint.com/)
- **Source:** [github.com/fairmint/web](https://github.com/fairmint/web) — Astro app under `apps/ocp-canton-sdk`

## Local exploration

- **Node 22+** (align with CI; publish workflow pins 22.14).
- After `npm install` and `npm run build`, use your editor against `dist/index.d.ts`, or read JSDoc on `OcpClient` and under `src/functions/`.

## Publishing

The npm publish workflow in this repository **does not** generate or deploy documentation. Coordinate doc and marketing updates in **fairmint/web**.

## Historical note

Older releases published TypeDoc HTML to GitHub Pages at `ocp.canton.fairmint.com`; that pipeline was removed in favor of the unified web docs app.
