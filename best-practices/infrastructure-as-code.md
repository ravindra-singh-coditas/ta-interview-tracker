# Infrastructure as Code (IaC)

Status: Draft
Tool: Terraform · Task: T-09.3

## What counts as infrastructure here

The app is a static site with no backend, so there are no servers or databases. There is still infrastructure, and it should be code, not clicks:

| Resource | Today | As code |
|---|---|---|
| GitHub repo settings (visibility, merge rules, topics) | Set by hand | Terraform `github` provider |
| Branch protection on `main` | Not set | Terraform |
| GitHub Pages | Not set | Terraform + the deploy workflow |
| `production` environment | Not set | Terraform |
| Labels for issues and PRs | Defaults | Terraform |
| CI/CD pipelines | Planned | GitHub Actions YAML (already code) |

If the app ever moves off Pages (for example to AWS S3 + CloudFront), the same layout and rules apply with the `aws` provider.

## Layout

```
infra/
  README.md              how to run it, who owns it
  versions.tf            required Terraform + provider versions (pinned)
  providers.tf
  variables.tf
  repo.tf                github_repository, github_branch_protection, github_repository_environment
  labels.tf
  outputs.tf
  terraform.tfvars.example
```

## Rules

1. **No ClickOps.** If a setting is managed by Terraform, change it in code, through a PR. A change made by hand gets overwritten at the next apply, and nobody reviewed it.
2. **Pin versions**: Terraform (`required_version`) and every provider (`~> 6.0`). Commit `.terraform.lock.hcl`.
3. **Remote state with locking.** Never commit `terraform.tfstate`; it can contain secrets. Use a remote backend (for example HCP Terraform, or S3 with locking).
4. **Plan in the PR, apply after merge.** CI runs `terraform fmt -check`, `terraform validate` and `terraform plan`, and posts the plan as a PR comment. `terraform apply` runs only from `main`, after approval.
5. **No secrets in code.** Provider auth comes from environment variables (`GITHUB_TOKEN`) or OIDC. Never put it in `.tf` or `.tfvars` files. Keep `*.tfvars` in `.gitignore`; commit only `terraform.tfvars.example`.
6. **Small, readable files.** One file per concern. Use variables for things that differ (repo name), not for everything.
7. **Protect against accidents.** `lifecycle { prevent_destroy = true }` on the repository resource.
8. **Check for drift** on a schedule: a weekly `terraform plan` that alerts if anything changed outside code.
9. **Scan IaC** in CI with `tflint`, and `checkov` or `trivy config`.

## Example: branch protection

```hcl
resource "github_branch_protection" "main" {
  repository_id           = github_repository.this.node_id
  pattern                 = "main"
  required_linear_history = true
  allows_force_pushes     = false
  allows_deletions        = false

  required_status_checks {
    strict   = true
    contexts = ["lint", "typecheck", "unit", "build", "e2e"]
  }

  required_pull_request_reviews {
    required_approving_review_count = 1
    dismiss_stale_reviews           = true
  }
}
```

## Importing what already exists

The repo was created by hand, so bring it under Terraform with an `import` block instead of recreating it:

```hcl
import {
  to = github_repository.this
  id = "ta-interview-tracker"
}
```

Run `terraform plan` and make the code match until the plan shows **no changes**. Only then start changing settings through code.

## Pipeline

```
PR touching infra/   →  fmt-check · validate · tflint · checkov · plan (posted as a comment)
merge to main        →  apply (environment: infra, needs approval)
weekly schedule      →  plan only; open an issue if there is drift
```
