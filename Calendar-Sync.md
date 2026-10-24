# Calendar Sync

Code: [`apps/coursecal/lib/calendar/`](https://github.com/BandonC/CourseCal/tree/main/apps/coursecal/lib/calendar). This directory is the only code that calls `googleapis`.

## Auth

Calendar calls use only the stored refresh token. `client.ts` builds an OAuth2 client from the decrypted refresh token and lets `google-auth-library` get new access tokens as needed. The access token in the session isn't used. So a 401 that still comes back after the library has tried to refresh is final, and the user is sent to reconnect.

## Exporting

- **Chunked concurrent inserts**, 6 at a time (`SYNC_CONCURRENCY`). Google's HTTP batch endpoint isn't used: the Node client doesn't support it, and batched requests still count against quota individually.
- **Resumable.** Each `google_event_id` is saved right after its insert succeeds, so a retried export skips rows that are already synced.
- **Event shape.** Titles are `"<course code or name> · <title>"`. Times use the user's timezone, and reminders use the calendar's defaults.
- **Reminders are set only when an event is created.** Edits never send `reminders`. That keeps any notifications the user changed in Google, and avoids Google's `400 cannotUseDefaultRemindersAndSpecifyOverride`.
- One exporter, `syncDeliverablesToCalendar`, serves both the whole-semester export and the per-course "Sync N to Calendar" button.

## Error handling

`runWithBackoff` in `sync.ts` holds the retry policy (up to 3 retries):

| Response | Handling |
| --- | --- |
| 429, 5xx | Exponential backoff |
| 403 `rateLimitExceeded` / `userRateLimitExceeded` | Backoff (Google also uses 403 for quota errors) |
| 403 `insufficientPermissions`, `invalid_grant` | Consent was revoked: clear the stored token and send the user to `/reconnect` |
| 404 on patch | The event was deleted by hand in Google, so it's recreated |
| 404 / 410 on delete | Counted as success, which makes deletes safe to retry |

Any other failure is reported to Sentry as a warning named "Calendar call failed", tagged with the operation, HTTP status, and Google's reason code. No event content is sent.

## Reconnect

`/reconnect` calls `signIn("google", …, { prompt: "consent", access_type: "offline" })`. That forces a new consent screen and captures a fresh refresh token. Normal sign-ins never force consent. While the OAuth app is in Testing mode, refresh tokens expire after 7 days, so returning users will hit this page regularly.

## .ics fallback

[`lib/ics/build.ts`](https://github.com/BandonC/CourseCal/blob/main/apps/coursecal/lib/ics/build.ts) builds an `.ics` file in the browser with VALARM reminders for Apple Calendar, Outlook, and others. The semester page also has a print-only schedule view, which the browser can save as a PDF.
