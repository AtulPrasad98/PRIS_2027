# CI/CD and release guide

PRIS uses two repository workflows plus GitHub's Pages deployment service:

- **PRIS CI** (`.github/workflows/ci.yml`) validates source changes.
- **Validate portfolio source** (`.github/workflows/pages.yml`) validates the static portfolio entrypoint in `docs/`.
- **pages-build-deployment** is GitHub-managed and performs the current legacy branch-based Pages deployment.

The complete PRIS application is published through the Manus-managed runtime. GitHub Pages is not an alternative application host because it cannot run the Express server, database access, or server-side AI.

## When workflows run

| Workflow             | Trigger                                                         | Purpose                                                                                  |
| -------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| PRIS CI              | Pushes and pull requests targeting `main`, plus manual dispatch | Typecheck, tests, production build, static frontend build, and repository hygiene checks |
| Portfolio validation | Pushes to `main` and manual dispatch                            | Verify that `docs/index.html` exists and contains the PRIS entrypoint                    |
| GitHub-managed Pages | After a Pages source change or push                             | Publish the repository's configured Pages source                                         |

Superseded runs are cancelled through workflow concurrency so that an older commit does not consume CI time after a newer commit is pushed.

## Local quality gate

Run the same application checks locally before opening a pull request:

```bash
pnpm install --frozen-lockfile
pnpm check
pnpm test
pnpm build
pnpm build:static
```

`pnpm build:static` validates the Vite frontend bundle independently of the server bundle. The GitHub Pages workflow does not use that output; it uploads the committed `docs/` directory directly.

## Release checklist

1. Confirm the working tree contains only intended changes.
2. Run the local quality gate above.
3. Review migrations and environment changes separately from UI changes.
4. Confirm no `.env` files, credentials, API keys, private keys, dumps, or logs are tracked.
5. Push or merge to `main` and confirm the **PRIS CI** run succeeds.
6. Publish the application through the Manus deployment workflow when server, database, or AI behavior changed.
7. If the portfolio changed, confirm the portfolio validation workflow and GitHub-managed Pages deployment succeed, then inspect [the published site](https://atulprasad98.github.io/PRIS_2027/).
8. Run a read-only health check against the deployed application after release.

## Troubleshooting

### CI cannot install dependencies

Check that `pnpm-lock.yaml` is committed and that dependency changes were made with the repository's pinned pnpm version (`10.18.0`). CI uses `--frozen-lockfile`, so it intentionally fails when the manifest and lockfile disagree.

### The application build passes but Pages configuration is wrong

The application build and Pages deployment are separate. Inspect the repository's **Settings → Pages → Build and deployment** configuration. The current repository uses GitHub's legacy branch deployment. To deploy `docs/` directly, an administrator must either select `main` with the `/docs` folder or select **GitHub Actions**. The repository integration cannot change that administration setting automatically.

### Runtime health checks fail after deployment

Verify managed runtime environment values, database availability, and migration status. Do not copy production secrets into GitHub or local source files. The public workspace is shared, so validate that the shared-workspace notice remains visible after deployment.

## CI maintenance principles

- Keep action versions current and use least-privilege permissions.
- Keep install behavior deterministic with the committed lockfile.
- Prefer focused checks that fail with an actionable message.
- Do not add credentials to workflow YAML; use repository or managed-runtime secrets only when a workflow genuinely requires them.
