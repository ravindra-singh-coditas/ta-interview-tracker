# Code style: TypeScript and React

Status: Draft
Enforced by: ESLint, Prettier, `tsc --noEmit` in CI

## TypeScript

- `strict: true`, plus `noUncheckedIndexedAccess` and `noImplicitOverride`.
- No `any`. Use `unknown` and narrow it. If `any` can't be avoided, add a comment with the reason.
- Model the domain with **union types**, not loose strings: `type Status = 'Scheduled' | 'Present' | …`.
- Use `switch` on unions with an exhaustive check (`const _: never = status`), so adding a status breaks the build in every place that has to handle it.
- Return results for expected failures (`{ ok: false, reason }`). Throw only for real bugs.
- Store dates as ISO strings. Format them only for display, in `lib/time.ts`.

## React

- Function components and hooks only.
- **Components show; the store decides.** No status rules inside components. They call store actions (module 02).
- Select only what you need from the store (`useStore(s => s.interviews)`), so components don't re-render when unrelated state changes.
- Keep state as low as possible. Local UI state (modal open, search text) stays in the component.
- Derive values instead of storing them (counts come from `selectCounts`, never kept as separate state).
- Effects are for syncing with the outside world (camera, `storage` event, timers). Always return a cleanup.
- Prefer one component per file. Split a file once it passes about 200 lines.

## Styling

- Every colour, size and spacing comes from `tokens.css`. No hex codes or pixel values in components.
- CSS Modules for component-specific styles. Global classes only from `tokens.css`.

## Naming

| Thing | Style | Example |
|---|---|---|
| Component + file | PascalCase | `CheckOutGuardModal.tsx` |
| Hook | `use` + camelCase | `useCamera.ts` |
| Function, variable | camelCase, domain words | `canCheckOut`, `effectiveEnd` |
| Constant | UPPER_SNAKE | `STORAGE_KEY` |
| Test file | next to the source | `transitions.test.ts` |
| Type | PascalCase, no `I` prefix | `Interview`, not `IInterview` |

Use the **same words as the spec**. If the spec says "check out", the code says `checkOut`, not `logout` or `exit`.

## Comments

- Explain **why**, not what. The code already says what.
- Link to the spec rule when the code implements one: `// spec 02: extend must be later than effectiveEnd`.
- No commented-out code. Git remembers it.

## Imports

- Absolute imports from `src/` (`@/store/selectors`), set up in `tsconfig` and `vite.config`.
- Features may import from `components/`, `store/` and `lib/`, but not from other features. If two features need something, move it to `components/` or `lib/`.
