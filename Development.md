# Development

## Prerequisites

Node ≥ 20 and pnpm 10. Running the full app also needs a Neon Postgres database, a Google Cloud OAuth client with the Calendar API enabled, and an Anthropic API key.

## Setup

```bash
pnpm install
cp apps/coursecal/.env.example apps/coursecal/.env.local   # fill in
pnpm dev
```

The app checks its environment with Zod at startup and exits right away if anything required is missing.

| Variable | Notes |
| --- | --- |
| `DATABASE_URL` | Neon **pooled** connection, used at runtime |
| `DIRECT_URL` | Neon **direct** connection, **only for migrations** and never read by app code |
| `AUTH_SECRET` | `openssl rand -base64 32` |
| `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET` | Google OAuth client |
| `ANTHROPIC_API_KEY` | Used only on the server |
| `ANTHROPIC_MODEL` | Optional; defaults to `claude-sonnet-4-6` |
| `TOKEN_ENCRYPTION_KEY` | `openssl rand -hex 32` |
| `NEXT_PUBLIC_POSTHOG_KEY`, `NEXT_PUBLIC_POSTHOG_HOST`, `NEXT_PUBLIC_SENTRY_DSN` | Optional; analytics and error reporting are off when they're unset |
| `SENTRY_AUTH_TOKEN` | Optional and build-time only, for uploading source maps |

Add `http://localhost:3000/api/auth/callback/google` as a redirect URI on the OAuth client.

To work on the parser by itself, it reads its own `packages/syllabus-parser/.env` (see [`.env.example`](https://github.com/BandonC/CourseCal/blob/main/packages/syllabus-parser/.env.example)).

## Scripts

```bash
pnpm dev          # run the app
pnpm build
pnpm test         # Vitest in both packages
pnpm typecheck
pnpm lint
pnpm format       # Prettier
```

Eval scripts are listed on the [Syllabus Parser](Syllabus-Parser#evals) page.

## Migrations

The schema is in `apps/coursecal/lib/db/schema.ts`, and migrations go in `apps/coursecal/drizzle/`.

```bash
pnpm --filter @coursecal/app exec drizzle-kit generate   # review the SQL
pnpm --filter @coursecal/app exec drizzle-kit migrate    # uses DIRECT_URL
```

Migrations are run by hand and are never part of a deploy script.

## Deployment

- Vercel deploys `main` automatically. The project's root directory is `apps/coursecal`.
- Production is at `coursecal.bandonc.com` (a CNAME to Vercel). The old `*.vercel.app` URL redirects there.
- Env vars are set for Production only, so preview deploys don't touch production data.
- The OAuth app is in Testing mode: users have to be added as test users, and refresh tokens expire after 7 days.

## Conventions

- Plain, imperative commit subjects with no `feat:`-style prefixes. PRs are squashed when merged.
- Record non-obvious implementation choices in [`DECISIONS.md`](https://github.com/BandonC/CourseCal/blob/main/DECISIONS.md) and bigger ones as an ADR in [`docs/adr/`](https://github.com/BandonC/CourseCal/tree/main/docs/adr).
- The rules for working in each part of the repo, for people and for AI assistants, are in the `CLAUDE.md` files at the root, in the app, and in the library.
