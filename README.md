# channingway.ai

Static landing page for [channingway.ai](https://channingway.ai). Channing Way is a specialized AI systems practice based in Berkeley, focused on frontier-model orchestration for high-variance work.

This repository contains the public website source only. Product architecture, client work, and private operating materials are not included. Public discovery files include JSON-LD identity and POC receipts.

Deployed via Cloudflare Workers Static Assets. Changes are reviewed through pull requests.

## Wrangler version

The [Deploy workflow](.github/workflows/cloudflare-deployment.yml) and the [build image](Dockerfile) install the same exact Wrangler version from [package.json](package.json) and [package-lock.json](package-lock.json). A floating `latest` could change the CLI between two deployments of the same commit. Keep the pin in one place so [Dependabot](.github/dependabot.yml) can propose updates monthly alongside its separate Docker and GitHub Actions checks.

To upgrade, run `npm install --save-exact wrangler@X.Y.Z` with the reviewed version and commit both npm files. Pull requests changing the tooling run these checks without Cloudflare credentials.

```sh
npm ci --omit=dev --ignore-scripts
./node_modules/.bin/wrangler deploy --env="" --dry-run
./node_modules/.bin/wrangler deploy --env=staging --dry-run
```

## Cloudflare Environments

A push to `main` deploys production and checks `https://channingway.ai/`. To rerun production manually, select `main` in the Deploy workflow and choose `production`. Both paths share the production queue.

A push to `staging` deploys the `channingway-ai-staging` Worker and checks `https://staging.channingway.ai/`. Cloudflare Access can redirect the unauthenticated check to sign-in. If verification reports HTTP 302, review the Wrangler upload step and verify the site in an authenticated browser before promoting the change.

Staging secrets are separate from production secrets. Set them per Cloudflare environment by name only, never in source:

```sh
./node_modules/.bin/wrangler secret put DISCORD_WEBHOOK_URL --env staging
./node_modules/.bin/wrangler secret put VEL_USER_ID --env staging
```

Commits may include agent attribution as provenance for the work performed.
