# ADR 0002: Keep all data in localStorage, with no backend

Status: Proposed · Date: 2026-12-16 · Deciders: tech lead

## Context

Both dashboards must share state, and changes must show on the other dashboard at once (FR-1.1, FR-1.2) and survive a refresh (FR-1.3). The requirements rule out a backend, a database and external APIs (requirement §7). The demo runs with Security and TA side by side, usually in two tabs of the same browser.

## Options considered

1. **localStorage + the `storage` event.** Built into every browser; the `storage` event tells other tabs about changes.
2. **IndexedDB + BroadcastChannel.** More space (hundreds of MB), but more code, and a second API for sync.
3. **A small backend** (for example a serverless function and a database). Real multi-device sync, but out of scope, and needs hosting, auth and cost.

## Decision

Option 1. One JSON document under the key `ta-tracker:v1`, saved after every action. Other tabs reload state when they get the `storage` event. See spec 02.

## Consequences

+ No server: deploys as static files and works offline.
+ Very little code, and easy to test.
- Data is per browser. Security and TA must use the **same browser** (two tabs or windows), not two devices. The demo script must say so.
- About 5 MB of space, which drives ADR 0005 (photo compression).
- Anyone with the browser can see and edit the data. Acceptable for a demo with made-up data only.

## Revisit when

The app needs to work across two devices (a front-desk tablet and a TA laptop), or with real data. Then a backend with authentication is needed, as a new ADR.
