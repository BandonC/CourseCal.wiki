# Data Model

Source of truth: [`apps/coursecal/lib/db/schema.ts`](https://github.com/BandonC/CourseCal/blob/main/apps/coursecal/lib/db/schema.ts) and [`COURSECAL.md` §7](https://github.com/BandonC/CourseCal/blob/main/COURSECAL.md#7-data-model). Neon Postgres, accessed through Drizzle ([ADR-003](https://github.com/BandonC/CourseCal/blob/main/docs/adr/ADR-003-drizzle-over-prisma.md)).

```
users ──< semesters ──< courses ──< deliverables
  └──< parse_events
```

All foreign keys cascade on delete.

| Table | Key columns |
| --- | --- |
| `users` | `google_id` (unique), `email`, `name`, `image_url`, `timezone` (default `America/Toronto`), `encrypted_refresh_token` |
| `semesters` | `user_id`, `name`, `start_date`, `end_date` |
| `courses` | `semester_id`, `name`, `code`, `instructor`, `color` (a `var(--chart-N)` token), `original_syllabus_text` (kept for re-parsing) |
| `deliverables` | `course_id`, `title`, `type`, `due_date` (nullable), `due_time`, `weight_percent`, `notes`, `confidence`, `ambiguity_reason`, `google_event_id`, `series_id` |
| `parse_events` | Rows that back the per-user parse rate limit |

Enums:

- **`type`**: assignment, exam, quiz, project, reading, presentation, participation, other
- **`confidence`**: high, medium, low. A `medium` or `low` item shows as "to check" in the UI. The "Looks good" action marks it `high` without a Calendar round-trip.

Every query helper in `lib/db/queries/` takes a `userId` and filters by it. No helper returns rows across users. IDs are branded types (`lib/db/ids.ts`).

## Dateless deliverables

`due_date` can be null, for example a participation grade with a known weight but no date. These rows count toward a course's weight total but are left out of Calendar export and weekly workload sums.

## Recurring deliverables

The parser returns one item with a `recurrence` descriptor. When the semester is saved, the app expands it into one row per occurrence ([ADR-005](https://github.com/BandonC/CourseCal/blob/main/docs/adr/ADR-005-recurring-deliverables-as-expanded-rows.md)):

- Each row keeps the item's natural `type`. A weekly quiz becomes rows of type `quiz`; there are no "recurring" type variants.
- The total weight is split evenly across the occurrences, so weekly workload sums stay correct.
- All rows from one series share a newly generated `series_id`. It's used to group them in the UI ("Weekly quiz, 7 of 12"), to delete the whole series, and to replace rows on re-parse.

Code: [`lib/recurrence/`](https://github.com/BandonC/CourseCal/tree/main/apps/coursecal/lib/recurrence).

## Deletion

All deletes are hard deletes: no soft-delete columns and no undo. Deleting a row also deletes its Calendar events. The confirmation gets stricter as more data is at stake:

| Deleting | Guard |
| --- | --- |
| Semester, course | Type the name to confirm |
| Series | Confirm dialog that states the number of rows |
| Single deliverable | Simple confirm |

Calendar events are deleted first, then the database rows. If Calendar can't be reached, the delete is **blocked** and the user is sent to reconnect, so no events are left orphaned in the calendar. Account deletion is the one exception. It always goes through: it deletes whichever events it can reach, tells the user how many it couldn't, and revokes the app's Google access.
