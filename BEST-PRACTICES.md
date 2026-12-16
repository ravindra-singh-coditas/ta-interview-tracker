# Best practices

Status: Draft

Best practices for each step of AIDLC, and for working with AI agents. [AIDLC.md](AIDLC.md) says **what** the steps are. This file says **how to do each one well**.

Engineering topics each have their own guide in [best-practices/](best-practices/README.md):

| Guide | Topic |
|---|---|
| [git-workflow.md](best-practices/git-workflow.md) | Branches, Conventional Commits, PRs, branch protection |
| [code-style.md](best-practices/code-style.md) | TypeScript and React rules |
| [testing-unit.md](best-practices/testing-unit.md) | Vitest + React Testing Library |
| [testing-e2e-playwright.md](best-practices/testing-e2e-playwright.md) | Playwright: two-tab sync, fake camera, visual tests |
| [devops-ci-cd.md](best-practices/devops-ci-cd.md) | GitHub Actions, environments, deploy, rollback |
| [infrastructure-as-code.md](best-practices/infrastructure-as-code.md) | Terraform for repo settings, branch protection, Pages |
| [versioning-and-releases.md](best-practices/versioning-and-releases.md) | Semantic Versioning, CHANGELOG, tags, release-please |
| [security.md](best-practices/security.md) | Secrets, dependencies, browser security, personal data |
| [accessibility.md](best-practices/accessibility.md) | WCAG 2.2 AA, keyboard, modals, testing |
| [documentation.md](best-practices/documentation.md) | Docs as code, ADRs, writing style |

---

## 1. Requirements (`requirement.md`)

| Do | Don't |
|---|---|
| Write who the users are and what problem they have before listing features | Start from a list of screens |
| Give every requirement an ID (`FR-3.2`) so specs and tests can refer to it | Write requirements as long paragraphs |
| Write what is **out of scope** | Leave scope open ("and other features as needed") |
| Make each requirement testable ("records the current time") | Use vague words ("fast", "user-friendly", "etc.") |
| List open questions with a proposed answer, and get them answered | Guess and hide the guess in a spec |
| Write a success criterion (for us, the 3-minute demo journey) | Leave "done" undefined |

## 2. Splitting into modules

- **One module = one clear responsibility.** If you can't describe it in one line, split it.
- **Draw the dependency graph** before writing specs. Foundation modules (setup, state) come first.
- **Keep business rules in one module** (for us, module 02). Screens show state and call actions; they don't decide rules.
- **Aim for modules that take 0.25–1 day each.** Bigger is hard to review; smaller adds overhead.
- **Number the folders** (`01-`, `02-`…) so the build order is visible.

## 3. Specs (`spec.md`)

- Start with **Depends on** and **Covers** (the requirement IDs). Every FR should be covered by at least one spec.
- Use **tables** for rules (status transitions, which buttons are enabled). Tables are easier to review and to test than prose.
- Write the **exact text** shown to users (toasts, errors, warnings). It saves a guess at code time.
- Cover **edge and error states**: empty, invalid input, permission denied, storage full, offline.
- End with **acceptance criteria** (`AC-04.3`) that a tester can say pass or fail to.
- Write what the module does **not** do.

## 4. Test cases (`test-cases.md`)

- Write them **before the code**, straight from the acceptance criteria. Every AC needs at least one TC.
- Use **Given / When / Then**, with concrete data ("int-1 InProgress, end 10:30"), not "some interview".
- Test the **unhappy paths** as much as the happy one: rejected transitions, bad input, missing permissions.
- Mark the **type** of each test: Unit, E2E, Visual, Manual. Use unit tests where you can; they are fast and stable.
- **Fix the clock** in tests (`vi.setSystemTime`). Time-based logic without a fake clock gives flaky tests.
- Keep **one E2E test for the whole journey** (TC-06.17). It's the test that proves the demo works.

## 5. Design (`design-system/` and `design.html`)

- **Design system first, screens second.** Colours, spacing, type and components are decided once in `tokens.css`.
- **Never hard-code** a colour or size in a screen. Use a token. If a token is missing, add it to the design system first.
- **Use realistic data** in mockups (real-looking names and times), and show **every state**: empty, error, disabled, extended, and so on.
- **Disable, don't hide**, actions that aren't allowed, so the layout stays stable.
- Check **contrast** (WCAG AA, 4.5:1) and **mobile widths** (375 px) at design time, not after coding.
- Make the `design.html` files **static HTML that opens in a browser**, so anyone can review them without running the app.

## 6. Plans (`modules/*/plan.md` and `plan.md`)

- **Module plan = how**: build order inside the module, files to create or change, key decisions and why, risks, done-when.
- **Overall plan = when**: phases, module order, what can be built in parallel, cross-module risks, estimates.
- **Write down decisions and the reason for each** ("rules in pure functions, so they can be unit tested"). Reviewers can challenge a reason; they can't challenge a hidden choice.
- **List risks with what you'll do about them.** A risk with no action is just a worry.
- **Every phase ends with something you can demo**, plus green CI.

## 7. Tasks (`modules/*/tasks.md` and `tasks.md`)

- **One task = one agent session = one PR.** About 1–3 hours of work.
- Every task has an **ID**, **dependencies**, and the **test case IDs** that prove it's done.
- Write tasks so they can be **done in order without guessing**. If a task needs a decision, the decision belongs in the plan.
- **Update the status** (`Todo` → `In Progress` → `In Review` → `Done`) as work moves. `tasks.md` is the handoff between sessions.
- Keep **cross-module tasks** (approvals, full-journey tests, deploy) in the root `tasks.md`.

## 8. Code with an AI agent

### Context
- **One task per session.** Start fresh; don't carry a long chat from one task to the next.
- **Load only what the task needs** (listed in [CLAUDE.md](CLAUDE.md)). Extra files make the output worse, not better.
- **Stay under ~50% of the context window.** Past that, quality drops. Start a new session.
- **Don't paste whole old conversations** into a new session. The repo (docs + `tasks.md`) is the memory.

### Prompting
- **Name the task ID** and point to the files: "Do T-02.3. Read modules/02-shared-state/spec.md, test-cases.md and plan.md."
- **Ask for tests first**, then code, then a run of the tests.
- **Ask the agent to stop and ask** when the spec is unclear, instead of guessing.
- **Use the right model.** Sonnet at medium effort for normal tasks; a bigger model only for planning or a hard review.
- **Use subagents only when needed.** They use a lot of tokens. Good uses: wide read-only searches, independent reviews.

### Output
- **Read every line before merging.** The AI wrote it; you own it.
- **Run the tests yourself.** Don't accept "tests pass" without seeing the output.
- **Unslop**: remove what wasn't asked for, such as extra features, layers, comments that repeat the code, and unused code.

## 9. Code quality

- **Strict TypeScript.** No `any` unless it has a comment saying why.
- **Pure functions for rules** (transitions, validation, time maths). They are easy to test and reuse.
- **Small components.** If a file is over ~200 lines, split it.
- **Name things after the domain** (`checkIn`, `effectiveEnd`, `canCheckOut`), the same names as in the spec.
- **Handle errors where they happen** (camera denied, storage full) and show the user a clear message. Never fail silently.
- **Accessibility from the start**: labels on inputs, focus management in modals, keyboard support, `aria-*` where needed.

## 10. Git and pull requests

Full rules: [best-practices/git-workflow.md](best-practices/git-workflow.md).

- **Branch per task**: `feat/t-04.3-checkout-guard`.
- **Commit messages**: Conventional Commits with the task ID, for example `feat(security): add check-out guard modal (T-04.3)`. The type drives the [semantic version](best-practices/versioning-and-releases.md).
- **Small PRs** (one task). Big PRs get skimmed, not reviewed.
- **PR description**: the task ID, the TC IDs covered, screenshots for UI changes, and anything not done.
- **CI must be green** before review. No merging with failing tests.
- **Never commit secrets** (`.env`, API keys, tokens). This repo is **public**: assume anything pushed is seen by everyone, forever.
- **Docs change first.** If the behaviour changes, update the spec and get it approved, then change the code.

## 11. Review

- Review **against the spec and test cases**, not against personal taste.
- Use the **unslop checklist** in [AIDLC.md](AIDLC.md).
- Check that **every TC ID** the task lists has a test.
- Check the UI **against `design.html`** at desktop and mobile widths.
- Leave **specific comments** ("this should use `--status-extended-fg`"), not "looks off".

## 12. Deploy and demo

- Deploy from `main` only, through CI.
- Use **https**. The camera doesn't work on plain http, except on localhost.
- **Rehearse the demo** on the real URL and the real devices before presenting.
- Keep **Reset demo data** handy, so every demo starts from the same state.

---

## Quick checklist before moving to the next step

- [ ] The current document is `Status: Approved`
- [ ] Every requirement ID is covered by a spec, every AC by a test case, and every test case by a task
- [ ] Open questions are answered
- [ ] Nothing in the doc is out of scope
- [ ] The next step's inputs are listed and exist
