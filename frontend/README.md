# Live SWOT frontend

Next.js / React dashboard, Clerk invitation-based sign-in and TanStack Query. See the [developer guide](../DEVELOPERS.md) for full-stack setup, environment variables, tests and deployments.

From the repository root, run `./setup.sh`, then `cd frontend && npm run dev`. For UI-only fixtures, copy `.env.example` to `.env.local`, explicitly set `NEXT_PUBLIC_USE_MOCKS=true`, install with `npm ci` and run `npm run dev`. Fixtures are off by default. Real research needs configured Clerk and backend credentials. If Clerk keys are set, mock add/delete/rerun still require a real sign-in (the bypass is read-only); leave the Clerk keys blank for a fully open mock walkthrough.

Checks: `npm run lint`, `npm test`, `npm run typecheck`. `npm test` runs the Node/TypeScript logic and API-client contract tests (`tests/*.test.mjs`) and the Vitest + React Testing Library component tests (`tests/components/`); run only the component tests with `npm run test:components`. None make external requests. Vercel root directory is `frontend`; configure each environment's API URLs and server-only variables separately. Use reviewed feature-branch PRs targeting course `main`.

## Auth (Clerk)

- App: **LIVE SWOT**, **Development** instance (`pk_test_` / `sk_test_`) — not Production
- Invite-only sign-up; invite people from Clerk Dashboard → **Users → Invitations**
- Details: [auth access](docs/auth-access.md)
- Optional TA bypass: **Go to dashboard** shows when `ALLOW_DEV_DASHBOARD_BYPASS=true` (also on local `next dev`). Bypass sessions are **read-only**: Add/Delete/Rerun/Cancel and GitHub/settings changes stay visible but need a real Clerk sign-in. Partner handoff: leave that env unset/false on Vercel

See the [main README](../README.md) for workflows. Earlier [frontend plan](docs/Live-SWOT-Frontend-Plan.md) is historical design context, not current setup.
