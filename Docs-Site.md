# Docs site

Public documentation for this package is published from the **Fairmint web** monorepo:

- **Site:** [ocp.canton.fairmint.com](https://ocp.canton.fairmint.com/)
- **Source:** [github.com/fairmint/web](https://github.com/fairmint/web) — Astro app under `apps/ocp-canton-sdk`

## Local exploration

- **Node 22+** (align with CI; publish workflow pins 22.14).
- After `npm install` and `npm run build`, use your editor against `dist/index.d.ts`, or read JSDoc on `OcpClient` and under `src/functions/`.

## Publishing

The npm publish workflow in this repository **does not** generate or deploy documentation. Coordinate doc and marketing updates in **fairmint/web**.

## Historical note

The public docs app is served at **`https://ocp.canton.fairmint.com`** (Cloudflare Pages custom domain on this site’s project). Legacy TypeDoc-on-GitHub-Pages publishing was removed in favor of the unified [fairmint/web](https://github.com/fairmint/web) Astro app (`apps/ocp-canton-sdk`).
