# Security policy

## Supported versions

| Version | Supported |
|---|---|
| Latest release on `main` | Yes |
| Anything older | No: please upgrade |

## Reporting a vulnerability

Please **don't open a public issue** for a security problem.

Report it privately through GitHub: **Security → Report a vulnerability** on this repo (private vulnerability reporting). Include:

- What the problem is and where (file, page, or steps)
- How to reproduce it
- What an attacker could do with it

We aim to reply within 3 working days and to fix confirmed issues within 14 days. We'll credit you in the release notes, unless you'd rather we didn't.

## Scope

This is a demo app that keeps all data in the browser's `localStorage`. It has no backend and no login. Reports about the lack of authentication are out of scope (see requirement §7). Everything else is in scope, for example XSS, unsafe file handling, leaked secrets, or vulnerable dependencies.

Our security practices are in [best-practices/security.md](best-practices/security.md).
