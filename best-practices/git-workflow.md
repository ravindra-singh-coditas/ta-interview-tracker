# Git workflow

Status: Draft

## Branching: trunk-based

- `main` is always releasable. Nobody pushes to it directly.
- One short-lived branch per task, merged within 1–2 days:
  ```
  <type>/<task-id>-<short-name>
  feat/t-04.3-checkout-guard
  test/t-08.1-journey-e2e
  docs/t-00.1-answer-open-questions
  ```
- Rebase on `main` before opening the PR. Don't keep long-running feature branches.

## Commit messages: Conventional Commits

Format: `<type>(<scope>): <summary> (<task-id>)`

```
feat(security): add check-out guard modal (T-04.3)
fix(store): reject extend when new end equals current end (T-02.3)
test(e2e): add two-tab sync test (T-02.6)
docs(spec): answer Q1, block check-out for Present (T-00.1)
ci: cache Playwright browsers (T-01.3)
```

| Type | Use for | Version bump (see [versioning](versioning-and-releases.md)) |
|---|---|---|
| `feat` | New behaviour for users | Minor |
| `fix` | Bug fix | Patch |
| `perf` | Faster, same behaviour | Patch |
| `refactor` | Code change, same behaviour | None |
| `test` | Tests only | None |
| `docs` | Docs only | None |
| `style` | Formatting only | None |
| `build` / `ci` | Build tooling, pipeline | None |
| `chore` | Anything else (deps, config) | None |

- A breaking change adds `!` after the type (`feat(store)!: …`), or a `BREAKING CHANGE:` footer. That means a major bump.
- Scopes match the modules: `setup`, `store`, `shell`, `security`, `photo`, `ta`, `extend`, plus `e2e`, `spec`, `design`.
- Summary: imperative ("add", not "added"), lowercase, no full stop, 72 characters at most.
- The body says **why**, when it isn't obvious.
- CI checks the format with `commitlint` (T-01.5).
- The repo's earlier commits use the same format: `docs: …`.

## Pull requests

- **One task per PR**, ideally under 400 changed lines (excluding lock files and snapshots).
- Title in the same format as a commit. It becomes the squash-merge commit.
- Fill in the [PR template](../.github/pull_request_template.md): task ID, TC IDs covered, screenshots, what's not done.
- Open as **Draft** until CI is green and you've reviewed it yourself.
- **Squash merge** only, so `main` has one commit per task and the history reads like the changelog.
- Delete the branch after merging.

## Branch protection on `main`

Set through [Terraform](infrastructure-as-code.md), not by hand:

- Require a PR with at least 1 approval
- Require the CI checks to pass: `lint`, `typecheck`, `unit`, `build`, `e2e`
- Require the branch to be up to date before merging
- Require review from code owners ([CODEOWNERS](../.github/CODEOWNERS))
- Require linear history (squash only)
- No force pushes; no deletions

## Don'ts

- Don't commit generated files (`dist/`, `coverage/`, `playwright-report/`, `test-results/`). Keep them in `.gitignore`.
- Don't commit secrets. See [security.md](security.md).
- Don't rewrite history on `main`.
- Don't mix a refactor and a feature in one PR.
