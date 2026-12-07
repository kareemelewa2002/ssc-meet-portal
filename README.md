# SSC Meet Portal

Web portal for running the Sprint Swimming Challenge (SSC), a team-based swim meet: registration, team and roster management, heat and relay handling, referee results entry and live leaderboards, with role-based access for everyone involved.

Live: https://ssc-meet-portal.vercel.app

## Overview

The portal replaces spreadsheets and chat threads for a multi-event, 6-lane meet. Swimmers register and enter events, team captains manage their rosters and invitations, referees record results, and admins seed heats and publish. Spectators and parents follow results on public leaderboards once an admin publishes them.

## Key features

- **Role-based workflows:** admin, team captain, referee, swimmer, parent and spectator views, enforced at the database level with Supabase Row Level Security.
- **Team captain tools:** create and manage a team, invite swimmers, maintain the roster, remove members.
- **Meet management (6 lanes):** event registration, seeding and heat generation, relay heats, skins / knockout format, publish toggle for results.
- **Referee console:** result entry per heat feeding the leaderboards.
- **Leaderboards:** per-event placing, relay age-cumulative categories and team standings.
- **Admin:** seeding, audit logs, and a pricing and control-unit specification (`docs/CONTROL_UNIT_SPEC.md`).
- **Transactional email** via Resend (team invitations).

## Architecture and stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 15 (App Router), React 19, TypeScript |
| UI | Tailwind CSS v4, Base UI primitives, shadcn, Motion (Framer Motion) animations |
| Backend | Supabase: PostgreSQL, Auth, Realtime, Row Level Security |
| Email | Resend |
| Testing | Vitest (unit), Playwright (13 end-to-end specs), SQL-level RLS tests |
| Hosting | Vercel |

```
app/        routes: admin, captain, referee, athletes, parent, teams, meets, leaderboards, events
components/ UI components
lib/        domain logic and Supabase clients
supabase/   schema and SQL migrations
e2e/        Playwright specs (guest gating, registration, referee, admin, spectator, teams and captains, skins)
docs/       control unit spec, platform audit and roadmap
```

Architectural decisions and their reasoning are recorded in `TECH_STACK_DECISIONS.md`.

## Run locally

```bash
npm install
cp .env.local.example .env.local   # fill in your Supabase project keys and Resend key
npm run dev                        # http://localhost:3000
npm test                           # unit tests (Vitest)
npm run test:e2e                   # Playwright end-to-end tests (uses .env.test)
npm run test:rls                   # database Row Level Security tests
```

Apply the SQL in `supabase/` to your Supabase project before first run.
