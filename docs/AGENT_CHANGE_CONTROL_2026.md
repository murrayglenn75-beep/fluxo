# Agent-assisted change control and release evidence (December 2026)

**Product boundary:** Fluxo is a banking-style sandbox, not a financial institution. No real Pix settlement or production banking access.

## Mandatory per-change checks
1. Write acceptance cases for the exact user journey, including mobile width, touch targets, theme/color persistence, accessibility states and unauthenticated/expired-session recovery.
2. For balance, transfers, cards and requests, test negative amounts, malformed identifiers, stale balance, duplicate submission, concurrent commands, replay, ledger integrity and owner isolation. Never let a generated explanation create authoritative balance or settlement state.
3. Keep the existing Next.js-generated instructions in `AGENTS.md`; consult the installed Next.js documentation rather than model-memory APIs.
4. Run `npm run typecheck`, `npm test` and `npm run build` (or `npm run verify`) before claiming merge readiness. Add a regression test for every bug.
5. Validate pink/black and accessibility contrast in a browser on desktop/mobile, including full refresh and navigation. Unit tests alone are insufficient UI proof.
6. Capture evidence per environment: commit SHA, screenshots/URLs without customer data, test summary, any failing workflow, migration impact and rollback plan.

## Approval rules
No automatic deployment or production data/schema mutations based solely on model output. Human review required for auth, ledger, RLS, money, migration, and payment semantics. Any failures => status **NOT RELEASE READY**.

## Experiment policy
Optimize performance only against reproducible baseline and controlled fixtures; reject changes that regress security, correctness or accessibility even if benchmark speed improves.
