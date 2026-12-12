# Fluxo — security, UX and release gate (2026-12-12)

Status: proposed acceptance contract; NOT evidence of a fixed app, passing tests or deployment.

## Security and transactions
1. All account, transfer, card, goals and statement records are owner-scoped in database RLS; direct unauthorized API/database mutations fail.
2. Ledger changes are server-authorized only; client-provided balances, roles, owner IDs and transfer statuses are untrusted.
3. Pix/transfer requests use idempotency keys and transactional integrity; double taps, retries, concurrent requests and crashed workers never debit twice.
4. Fake/demo mode is isolated from live accounts and cannot escape to an unintended login redirect or write real ledger effects.
5. API credentials and secrets never reach browser bundles or analytics; approval/receipt audit logs redact PII.

## Frontend and accessibility
1. Establish original DESIGN.md color/typography/spacing tokens and named light/dark/pink-black variants as actually supported; don't claim a theme exists without testing persistence and routes.
2. Test mobile from login -> demo -> dashboard -> activity -> transfers -> logout with no unexpected redirect loops.
3. Keyboard navigation, labelled controls, touch sizes, focus visibility, semantic errors and contrast verified across viewports.
4. Prefer browser-native APIs with documented supported browsers/fallbacks; verify rather than blindly adding dependencies.

## Release evidence
E2E and RLS-negative tests, concurrent idempotency tests, screenshot visual regressions, test commands, CI links, and rollback notes. Every release claim must reference the actual tested commit. This is a specification, not a code fix.
