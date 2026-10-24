# Coursecal

Coursecal turns course syllabi into Google Calendar events and a semester timeline. You upload or paste each syllabus, Claude extracts every graded deliverable, you review the flagged items, and the deadlines land in your calendar with reminders. The timeline then marks heavy weeks and clustered deadlines.

**Live:** [coursecal.bandonc.com](https://coursecal.bandonc.com). Google OAuth is in Testing mode, so access is invite-only.

![Semester timeline](images/timeline.png)

![Dashboard with each semester's next deadline](images/dashboard.png)

## About this wiki

These pages summarize the project for readers. The canonical docs live in the repo, and each page links to them:

| Doc | Covers |
| --- | --- |
| [`COURSECAL.md`](https://github.com/BandonC/CourseCal/blob/main/COURSECAL.md) | Scope, architecture, data model, build phases |
| [`DECISIONS.md`](https://github.com/BandonC/CourseCal/blob/main/DECISIONS.md) | Dated log of smaller implementation choices |
| [`docs/adr/`](https://github.com/BandonC/CourseCal/tree/main/docs/adr) | Eight architectural decision records |
| [`syllabus-parser` README](https://github.com/BandonC/CourseCal/blob/main/packages/syllabus-parser/README.md) | Library API and eval results |

If a wiki page disagrees with the repo, the repo is right.

## Pages

- [Architecture](Architecture): the system diagram and the three request flows (parse, save and export, edit and sync)
- [Data Model](Data-Model): the tables, how recurring items expand into rows, and deletion rules
- [Syllabus Parser](Syllabus-Parser): the library's API, output schema, prompts, date resolver, and evals
- [Calendar Sync](Calendar-Sync): exporting, retries and backoff, and the reconnect flow
- [Conflict Detection](Conflict-Detection): how heavy weeks and deadline clusters are scored
- [Auth and Security](Auth-and-Security): OAuth, token storage, user scoping, rate limits, and CSP
- [Development](Development): local setup, env vars, scripts, migrations, and deployment

## At a glance

- **Monorepo** (pnpm workspace) with a pure parsing library, [`packages/syllabus-parser`](https://github.com/BandonC/CourseCal/tree/main/packages/syllabus-parser), and the Next.js app that uses it, [`apps/coursecal`](https://github.com/BandonC/CourseCal/tree/main/apps/coursecal)
- **Stack:** Next.js 16 (App Router, server actions), TypeScript strict, Tailwind + shadcn/ui, Auth.js v5, Neon Postgres + Drizzle, Anthropic Claude, `googleapis`, Vitest + fast-check, Sentry + PostHog, hosted on Vercel
- **Parser accuracy** (prompt v2, 10 real syllabi, 69 deliverables): 98.6% recall, 97.1% precision, 100% exact-day accuracy on explicit dates
