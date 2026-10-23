# Auth and Security

Source of truth: [`COURSECAL.md` §9](https://github.com/BandonC/CourseCal/blob/main/COURSECAL.md#9-authentication-and-security), [ADR-006](https://github.com/BandonC/CourseCal/blob/main/docs/adr/ADR-006-aes-gcm-refresh-token-encryption.md), [ADR-008](https://github.com/BandonC/CourseCal/blob/main/docs/adr/ADR-008-jwt-sessions-and-token-persistence.md).

## Sign-in

- Auth.js v5 with Google. The scopes are `openid`, `userinfo.email`, `userinfo.profile`, and `calendar.events`, all requested at sign-in.
- Sessions are JWTs with no Auth.js database adapter. They last 7 days, and the expiry resets with activity.
- The `users` row is created or updated in the `jwt` callback, matched on `google_id`. That callback is the only place the refresh token is available, so it's encrypted and saved there.
- Every sign-in requests `access_type=offline`. Only `/reconnect` forces the consent screen.

## Refresh tokens

Refresh tokens are encrypted with AES-256-GCM using `TOKEN_ENCRYPTION_KEY` before they're stored ([`lib/auth/crypto.ts`](https://github.com/BandonC/CourseCal/blob/main/apps/coursecal/lib/auth/crypto.ts)). They never appear in logs or error messages and are never sent to the client.

## Data isolation

- Every server action calls `auth()` first and returns an error if there's no session. The middleware check alone isn't relied on.
- Every query that touches user data filters by the `userId` from the session. No endpoint takes a user ID from the client.

## Cost and abuse controls

- Anthropic calls happen only on the server; the API key never reaches the browser.
- Parse input is checked on the server: at most 200k characters, and at most 10 parses per user per rolling 24 hours (a Postgres counter that includes failed attempts). Spend is also capped on the Anthropic account.
- The server only ever receives text. PDFs and DOCX files are extracted in the browser.
- Syllabus text is treated as a prompt-injection vector. See [Syllabus Parser](Syllabus-Parser#prompts).

## Headers

- `next.config.ts` sets `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, and HSTS.
- `proxy.ts` sets an **enforcing CSP** with a new nonce on every request: `script-src 'self' 'nonce-…' 'strict-dynamic'`. A header-only CSP would have needed `'unsafe-inline'`, because Next emits inline scripts that can't be hashed. Zod runs in jitless mode so the policy doesn't have to allow `eval`.
- PostHog and Sentry traffic is proxied through the app's own origin (`/ingest`, `/monitoring`), so `connect-src` stays `'self'` and ad blockers don't drop events.

## Privacy

- Analytics only sends events from a fixed, typed list (autocapture is off because it would collect syllabus text from the page). The PostHog `distinct_id` is the internal user UUID.
- Sentry runs with `sendDefaultPii: false`. Syllabus text, emails, and names are never logged.
- `/account` has a JSON export of the user's data (it leaves out `google_id`, tokens, and internal IDs) and hard account deletion.
