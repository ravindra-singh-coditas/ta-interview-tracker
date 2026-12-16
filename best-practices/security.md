# Security

Status: Draft
This repo is **public**. Assume everything pushed is seen by everyone and kept forever, even after it's deleted.

## Secrets

- **Never commit secrets**: API keys, tokens, passwords, `.env` files, Terraform state, private keys.
- `.gitignore` includes `.env*`, `*.tfvars`, `*.tfstate*`, `*.pem`, `*.key`.
- Turn on **GitHub secret scanning and push protection** (free for public repos), so GitHub blocks a push that contains a known secret format.
- Add a pre-commit check (`gitleaks`) so secrets are caught before they leave the laptop.
- **If a secret is pushed**: revoke it at once, then clean the history. Deleting the file isn't enough, because the old commit still has it.
- This app needs no secrets. If one is ever needed, it goes in GitHub Secrets and is read only in CI.

## Dependencies (supply chain)

- **Commit the lock file** and install with `npm ci`.
- **Dependabot** for npm and GitHub Actions, weekly, grouped into one PR per ecosystem.
- `npm audit --audit-level=high` in CI. Fail on high or critical issues that have a fix.
- **Before adding a dependency**, check: is it maintained, how many weekly downloads, how many dependencies of its own? Prefer the platform (for example `Intl.DateTimeFormat` instead of a date library).
- **Pin GitHub Actions to commit SHAs** (see [devops-ci-cd.md](devops-ci-cd.md)).
- Turn on **Dependabot alerts** and **CodeQL** code scanning in the repo settings.

## Browser and app security

| Risk | What we do |
|---|---|
| XSS through names or the extension reason | Render everything through React (it escapes text). Never use `dangerouslySetInnerHTML` |
| A malicious uploaded file | Accept images only; check the type and size; re-encode through a canvas to JPEG, which strips scripts and metadata (EXIF, including GPS) |
| Photos of people kept longer than needed | Photos stay only in this browser's `localStorage` and are removed on Reset. Say so in the UI and the README |
| Camera left on | The stream always stops when the modal closes (module 05) |
| Injected scripts | Content Security Policy meta tag: `default-src 'self'; img-src 'self' data: blob:; media-src 'self' blob:; style-src 'self' 'unsafe-inline'` |
| Clickjacking | No embedding needed. Pages can't send `X-Frame-Options`, so if we move hosting, add `frame-ancestors 'none'` |

## Personal data

- The sample data uses **made-up names only**. Never put real employee or candidate data in the repo, tests, or screenshots.
- Real use would need consent for photos, a retention rule, and a backend with access control. That is out of scope for this demo, and the README should say so.

## Reporting a vulnerability

See [SECURITY.md](../SECURITY.md). Report privately; don't open a public issue.

## Checklist for every PR

- [ ] No secrets, tokens or real personal data in the diff
- [ ] No new dependency, or the new one has been checked
- [ ] No `dangerouslySetInnerHTML`, `eval`, or `new Function`
- [ ] User input is validated (type, length, range)
