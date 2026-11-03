# Architecture

Source of truth: [`COURSECAL.md` §5–6](https://github.com/BandonC/CourseCal/blob/main/COURSECAL.md#6-architecture), [ADR-001](https://github.com/BandonC/CourseCal/blob/main/docs/adr/ADR-001-monorepo-over-multi-repo.md), [ADR-002](https://github.com/BandonC/CourseCal/blob/main/docs/adr/ADR-002-server-actions-over-separate-backend.md).

## System overview

```
[Browser]
    ├── PDF / DOCX text extraction (unpdf, mammoth): files never leave the machine
    │ HTTPS (text only)
    ▼
[Next.js on Vercel]
    ├── React Server Components (pages)
    ├── Server actions (parse, save, sync, edit, delete)
    ├── Auth.js (Google OAuth, JWT session)
    └── Conflict detection (pure function)
    │
    ├── consumes ──► packages/syllabus-parser ──► Anthropic API
    ├──► Google Calendar API
    └──► Neon Postgres (Drizzle)

Observability: Sentry (errors), PostHog (typed events), client and server
```

There's no separate backend. Server actions do all server-side work, and each one checks the session and scopes its queries by `userId` (ADR-002).

## The library boundary

`syllabus-parser` is a pure function, `parseSyllabus(text, context) → Result<ParseResult, ParseError>`. It never reads files, persists data, or knows about Calendar. Its only network access is the injected `LLMClient`. The app consumes its TypeScript source through the workspace, so there's no build step and it isn't published to npm ([ADR-007](https://github.com/BandonC/CourseCal/blob/main/docs/adr/ADR-007-library-not-published-to-npm.md)). See [Syllabus Parser](Syllabus-Parser).

The app handles everything else: extraction, auth, persistence, Calendar sync, conflict detection, and the UI.

## Flow 1: parse

![New semester setup](images/new-semester.png)

1. The browser extracts text from the PDF or DOCX, or cleans up a paste.
2. A server action checks the session, the 200k-character cap, and the per-user rate limit (10 parses per rolling 24 hours, failed attempts included).
3. The action calls `parseSyllabus` with the semester context. The library uses Claude through structured tool use, validates the response against its Zod schema, and resolves relative dates.
4. The typed result goes back to the client for review.

**Nothing is saved at parse time.** Review and edits happen in memory, so abandoning the flow leaves nothing behind.

Multi-file uploads go through a sequential client-side queue with a status per file (queued, extracting, parsing, done, failed). A failed item can be retried without re-running the ones that succeeded. Parses never run in parallel.

## Flow 2: save and export

1. The user clicks "Add to Google Calendar".
2. The server re-validates every edited `ParseResult`, then saves the semester, all its courses, and the expanded deliverable rows in one atomic `db.batch`.
3. The deliverables are exported to Calendar in chunks. Dateless items are skipped. Each `google_event_id` is written back as soon as its insert succeeds, so a retried export skips rows that already synced.
4. Revoked consent sends the user to `/reconnect`. An `.ics` download (with alarms) is the fallback for other calendar apps.

## Flow 3: edit and sync

The database is updated first, then Calendar is brought in line based on how the date changed:

| Before → after | Calendar action |
| --- | --- |
| has date, has event | patch (if the event was deleted by hand, recreate it) |
| gained a date | create |
| lost a date | delete |

The toast shows the actual Calendar result; nothing is shown optimistically. Renaming a course re-patches the `"<label> · <title>"` summary on every synced event.

## Routes

| Route | Purpose |
| --- | --- |
| `/` | Public home: sign-in, a sample month calendar, and how it works |
| `/login` | Same screen as `/`, where signed-out sessions land; also shows the post-deletion notice |
| `/dashboard` | All semesters |
| `/upload` | New semester: setup, sources, parse queue, review, export |
| `/semester/[id]` | Timeline with conflict flags, `.ics` and printable schedule export |
| `/semester/[id]/add` | Add courses to an existing semester |
| `/course/[id]` | Course deliverables: inline edit, re-parse, sync, delete |
| `/account` | JSON data export and account deletion |
| `/reconnect` | Re-consent after a Calendar token is revoked |
| `/privacy`, `/terms` | Legal pages |

Signed-in routes are under `app/(app)/`, and the layout there enforces the session.
