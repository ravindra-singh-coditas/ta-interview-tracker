# AIDLC: how we work in this repo

AIDLC (AI Development Lifecycle) puts most of the effort into requirements, review and planning, so that the code step is short and predictable. AI agents write most of the documents and the code. People review every step.

For how this compares with the AWS AI-DLC engine, and the ideas worth borrowing from it, see [docs/aidlc-comparison.md](docs/aidlc-comparison.md).

## Profile: MVP-like

This project follows an **MVP-like** profile (the name AWS AI-DLC uses for the same amount of ceremony). See [ADR 0001](docs/adr/0001-aidlc-structure.md).

| Included | Skipped on purpose (demo, no real users or data) |
|---|---|
| Requirements, open questions with `[Answer]:` tags | Market research, feasibility study |
| Modules (units of work), each with spec, test cases, design, plan and tasks | Separate per-module NFR documents (NFRs stay in `requirement.md` §6) |
| Design system and screen designs | User stories with personas (users are described in `requirement.md` §3) |
| Traceability ([traceability.md](traceability.md)) and decisions ([docs/adr/](docs/adr/README.md)) | Operation phase: observability, incident response, performance validation |
| Build and test, CI, deploy to GitHub Pages | Formal compliance evidence |

If the app moves towards production, add the skipped items back, starting with per-module NFRs and the Operation phase.

## The steps

| # | Step | Output | Who writes it | Who approves it |
|---|---|---|---|---|
| 1 | Requirements | `requirement.md` | BA (helped by AI) | Product owner |
| 2 | Split into modules | `modules/NN-name/` folders | FDE / tech lead | Tech lead |
| 3 | Module spec | `modules/*/spec.md` | AI, then a person reviews | Tech lead + BA |
| 4 | Test cases | `modules/*/test-cases.md` | AI, then QA reviews | QA |
| 5 | Design | `design-system/*`, `modules/*/design.html` | AI, then the designer reviews | Designer |
| 6 | Module plan | `modules/*/plan.md` | AI, then the tech lead reviews | Tech lead |
| 7 | Module tasks | `modules/*/tasks.md` | AI, then the tech lead reviews | Tech lead |
| 7b | Overall plan and tasks | `plan.md`, `tasks.md` (phases, cross-module tasks, index) | AI, then the tech lead reviews | Tech lead |
| 8 | Code | `src/` | AI (Sonnet 5.5, medium effort), one task at a time | Code review on the PR |
| 9 | Review and "unslop" | PR comments and fixes | Reviewer + AI | Reviewer |
| 10 | Deploy | Released build | FDE | Product owner |

## Review gates

Every document starts with a status line:

```
Status: Draft | In Review | Approved
```

- A step can start only once everything it depends on is **Approved**.
- Code for a task starts only once that module's `spec.md`, `test-cases.md`, `design.html`, `plan.md` and `tasks.md`, plus the overall `plan.md`, are all Approved.
- If code shows that a spec is wrong, fix the spec first, get it approved again, then change the code. The documents stay the source of truth.
- Any change to a requirement, acceptance criterion, test case or task updates [traceability.md](traceability.md) in the same PR.

## Keeping the agent's context small

The two biggest risks when an AI writes code are a **polluted context** (old or wrong information it keeps acting on) and a **bloated context** (too much loaded at once).

1. **Load only what the task needs.** For a task, load `CLAUDE.md`, that module's `spec.md`, `test-cases.md`, `design.html`, `plan.md` and `tasks.md`, the design system, and the files the task touches. Do not load other modules' docs unless the task lists them as a dependency.
2. **Stay under half the context window.** Even with a 1M-token window, start a fresh session once a session passes about 50%.
3. **One task, one session.** Start each task from a clean session. Handoff happens through the repo (docs, code, the module's `tasks.md` status), not through chat history.
4. **Use subagents with care.** They use a lot of tokens. Use them for wide, read-only searches or independent reviews, not for normal coding.
5. **Model choice.** Code tasks run on Sonnet 5.5 at medium effort. Use a larger model only for planning or a hard review.

## Unslop: the review checklist for AI output

Before a PR is merged, check for:

- Code or text that the task did not ask for (extra features, extra abstraction layers, dead code)
- Comments that only repeat the code
- Names, colours or spacing that don't come from the design system
- Tests missing for a case listed in `test-cases.md`
- Behaviour that differs from `spec.md`
