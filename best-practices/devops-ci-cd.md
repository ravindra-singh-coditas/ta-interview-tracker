# DevOps: CI/CD

Status: Draft
Tasks: T-01.3 (CI), T-01.5 (repo hygiene), T-09.1 (deploy), T-09.4 (release)

## Principles

1. **Everything through the pipeline.** No manual builds, no deploys from a laptop.
2. **Same steps locally and in CI.** CI runs the same `npm run …` scripts a developer runs.
3. **Fail fast.** Cheap checks first (lint, types), expensive ones last (E2E).
4. **Build once, deploy that artifact.** The file that was tested is the file that ships.
5. **Main is always deployable.** A red `main` is fixed first, before any new work.

## Pipeline

```
PR opened / updated
  ├─ install (npm ci, cached)
  ├─ lint ─ typecheck ─ commitlint ─ tokens-diff      (parallel, ~1 min)
  ├─ unit tests + coverage                            (~1 min)
  ├─ build → upload dist/ artifact                    (~1 min)
  └─ e2e (Playwright against the built app)           (~3 min)

Merge to main
  ├─ same checks
  ├─ deploy dist/ to GitHub Pages (environment: production)
  └─ release-please updates the release PR (see versioning)

Release PR merged
  └─ tag vX.Y.Z + GitHub Release with changelog
```

## Workflow files

| File | Trigger | Does |
|---|---|---|
| `.github/workflows/ci.yml` | `pull_request`, `push` to `main` | Lint, types, unit, build, e2e |
| `.github/workflows/deploy.yml` | `push` to `main` (after CI passes) | Deploy to Pages |
| `.github/workflows/release.yml` | `push` to `main` | release-please (versioning + changelog) |
| `.github/dependabot.yml` | Weekly | Dependency and Actions update PRs |

## GitHub Actions rules

- **Pin actions to a full commit SHA**, with the version in a comment: `uses: actions/checkout@<sha> # v4`. Dependabot keeps them updated. Tags can be moved by the action's owner; SHAs can't.
- **Least privilege**: put `permissions: contents: read` at the top of each workflow, and give extra permissions only to the job that needs them (`pages: write`, `id-token: write` for deploy).
- **Cache** npm (`actions/setup-node` with `cache: npm`) and Playwright browsers.
- **Use `npm ci`**, not `npm install`. It installs exactly what the lock file says.
- **Pin the Node version** in `.nvmrc` and read it in CI (`node-version-file: .nvmrc`).
- **Use `concurrency`** to cancel older runs on the same PR: `group: ci-${{ github.ref }}`, `cancel-in-progress: true`.
- **Set a timeout** on every job (`timeout-minutes: 15`), so a stuck job doesn't burn minutes.
- **Upload reports** (coverage, Playwright HTML) as artifacts, especially on failure.
- **Never print secrets.** There are none in this project. If one is added, it lives in GitHub Secrets, never in the YAML.

## Environments

| Environment | URL | Deployed from | Protection |
|---|---|---|---|
| Local | `localhost:5173` | your branch | – |
| PR preview (optional) | Pages preview, or Netlify / Vercel preview | each PR | – |
| Production | `https://ravindra-singh-coditas.github.io/ta-interview-tracker/` | `main` | `production` environment, deploys only from `main` |

Set `base: '/ta-interview-tracker/'` in `vite.config.ts` for Pages, because the app is served from a sub-path.

## Rollback

- The app is a static build with no database, so rollback = deploy the previous build.
- Option 1: `git revert` the bad commit on `main`, and the pipeline redeploys.
- Option 2: re-run the deploy job of the last good commit from the Actions tab.
- Target: a rollback takes under 10 minutes.

## Measures (DORA, lightweight)

| Measure | Target for this project |
|---|---|
| Lead time (PR opened → deployed) | < 1 day |
| Deploy frequency | Every merge to `main` |
| Change failure rate | < 15% |
| Time to restore | < 10 min (revert + redeploy) |

## Monitoring

For a static demo with no backend, keep it simple:
- The deploy job runs a smoke check after deploying: fetch the URL and check that the page title is "TA Interview Tracker".
- If the project grows, add error reporting in the browser (for example Sentry) before adding anything else.
