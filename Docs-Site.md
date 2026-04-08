# OCP Canton SDK — Documentation Site

This package publishes API docs to GitHub Pages using TypeDoc.

Published at: [ocp.canton.fairmint.com](https://ocp.canton.fairmint.com/)

## Local setup

- Node 22+ (align with CI; publish workflow pins 22.14)
- Install deps:

```bash
npm i
```

- Generate docs locally:

```bash
npm run docs
open docs/index.html
```

## CI publishing

There is **no** `docs.yml`. **`.github/workflows/publish.yml`** runs `npm run docs` and deploys **`docs/`** to GitHub Pages on pushes to **`main`** (and on **`workflow_dispatch`**). **`ci.yml`** also runs `npm run docs` as a check on pushes (build only, no deploy).

### One-time repo setup

- In repository Settings → Pages, set:
  - Build and deployment: "GitHub Actions"
- Ensure Actions permissions allow GitHub Pages deployments.

Uses `GITHUB_TOKEN` (e.g. `pages:write` on the publish job); no extra secrets for Pages deploy.

## Customizing

- Edit `typedoc.json` to change entry points, output dir, and visibility filters.
- By default, `src/index.ts` is the entry point and output goes to `docs/`.

## Troubleshooting

- If docs are empty, ensure `src/index.ts` re-exports public symbols.
- If CI fails on `npm ci`, ensure `package-lock.json` is up to date.
