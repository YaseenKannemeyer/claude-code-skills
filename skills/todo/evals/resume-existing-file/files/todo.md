# Todo: sample-app

Updated: 2026-11-10 · Source: /todo "tidy up before beta"
Status key: [ ] todo · [~] in progress · [x] done · [-] skipped (reason) · [!] needs you

## Phase 1: Fix the build — skill: none
Goal: lint and typecheck pass
- [x] 1.1 Unused imports removed from src/app/(tabs)/index.tsx
- [x] 1.2 Type error in src/lib/money.ts fixed
Done when: `npx expo lint` and `npx tsc --noEmit` exit 0

## Phase 2: Polish the transactions list — skill: app-polish
Goal: list feels instant
- [x] 2.1 Skeleton rows while the first page loads
- [ ] 2.2 Optimistic toggle for "settled" with rollback
- [ ] 2.3 Tabular numbers on every amount
Done when: toggling settled on a throttled network updates in under 100 ms

## Blocked / needs you
- [!] 2.4 Confirm whether settled toggles should notify the partner (push)

## Log
- 2026-11-10 Created from /todo "tidy up before beta"; 2 phases, 5 tasks
- 2026-11-10 Phase 1 complete: lint and typecheck green
