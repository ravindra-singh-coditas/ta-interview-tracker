# Best practices: topic guides

Status: Draft

[BEST-PRACTICES.md](../BEST-PRACTICES.md) at the repo root covers the AIDLC steps: requirements, specs, tests, design, plans, tasks, and working with AI agents. This folder holds **one file per engineering topic**. Each file has rules, the reason for each rule, and how the rule applies to this project.

| File | Topic | Read it when | Used by tasks |
|---|---|---|---|
| [git-workflow.md](git-workflow.md) | Branches, Conventional Commits, PRs, branch protection | Before your first commit | All |
| [code-style.md](code-style.md) | TypeScript, React, folder and naming rules | Before writing code | All code tasks |
| [testing-unit.md](testing-unit.md) | Vitest + React Testing Library | Writing unit tests | All code tasks |
| [testing-e2e-playwright.md](testing-e2e-playwright.md) | Playwright E2E, two-tab sync, fake camera, visual tests | Writing E2E tests | T-01.2, T-02.6, T-05.3, T-08.1, T-08.2 |
| [devops-ci-cd.md](devops-ci-cd.md) | GitHub Actions pipeline, environments, deploy, rollback | Changing CI or deploying | T-01.3, T-01.5, T-09.1 |
| [infrastructure-as-code.md](infrastructure-as-code.md) | Terraform for repo settings and hosting | Changing repo settings or hosting | T-09.3 |
| [versioning-and-releases.md](versioning-and-releases.md) | Semantic Versioning, CHANGELOG, tags, release automation | Cutting a release | T-01.5, T-09.4 |
| [security.md](security.md) | Secrets, dependencies, supply chain, browser security | Always (the repo is public) | All |
| [accessibility.md](accessibility.md) | WCAG AA, keyboard, screen readers, modals | Building UI | 03–07, T-08.3 |
| [documentation.md](documentation.md) | Docs as code, ADRs, changelog, comments | Writing or changing docs | All |

## Standard files at the repo root

| File | Purpose |
|---|---|
| [README.md](../README.md) | What the project is, how it's organised |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | How to set up, pick a task, and open a PR |
| [CHANGELOG.md](../CHANGELOG.md) | What changed in each version (SemVer) |
| [SECURITY.md](../SECURITY.md) | How to report a vulnerability |
| [LICENSE](../LICENSE) | MIT licence |
| [.github/CODEOWNERS](../.github/CODEOWNERS) | Required reviewers per path |
| [CLAUDE.md](../CLAUDE.md) | Rules for AI agents |
| [.github/pull_request_template.md](../.github/pull_request_template.md) | Checklist every PR fills in |

## How to change a best practice

Best practices are docs, so they follow the same flow as everything else: open a PR, explain why, get it reviewed. If a rule keeps getting broken, either the rule is wrong (change it) or it needs automating (add a lint rule or a CI check).
