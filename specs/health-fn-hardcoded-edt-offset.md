# health edge function hardcodes EDT (-04:00) — false OVERDUE / false P0 since DST ended

Found by `ugh-charter-review-3x-daily`, 2026-11-01 16:38Z (11:38am EST). Owner: Producer
(pipeline code). Not applied from the review: Content Hub edge functions deploy only through
Lovable `send_message` on `f42abd5c` (memory `edge-function-deploy-route`), which a scheduled run
may not call.

## What is wrong, with evidence

`ugh-content-hub/supabase/functions/health/index.ts`

- line 163: `Date.parse(\`${d0}T${t0}-04:00\`)` (partial-publish age)
- line 190–191: comment "-04:00 is Eastern Daylight" and `Date.parse(\`${d}T${t}-04:00\`)` (overdue)

DST ended 2026-11-01 02:00 ET. From then on, every slot reads one hour earlier than it really is.

Live reading, `node health/channels.mjs --json`, checkedAt 2026-11-01T16:38:40Z:

- `p0: true`, raised solely by `overdue`:
  `UGH Tails EP 012 — episode announcement`, 2026-11-01 12:00, `lateHours: 1`,
  "GHL accepted it but it has not reported published".
- GHL (`ugh/ghl-post-status.mjs --hours 6`) has that post `6adf2f23f4da8d10f9f3929f` scheduled
  for **2026-11-01T17:00:00Z** = 12:00 EST. It was not late; it was 22 minutes early.

Effect until March: every slot on every brand flags OVERDUE and trips P0 an hour before it is
due, and a slot that is really 1h late reads 2h late (the 2-hour dead-slot rule).

## Fix

The helper already exists and is correct: `supabase/functions/_shared/schedule.ts:18`
`easternOffset(postDate)` returns `-04:00` or `-05:00` for that date via Intl. Health just never
imported it.

- `import { easternOffset } from "../_shared/schedule.ts";`
- line 163 → `Date.parse(\`${d0}T${t0}${easternOffset(d0)}\`)`
- line 191 → `Date.parse(\`${d}T${t}${easternOffset(d)}\`)`, and drop the "-04:00 is Eastern Daylight"
  comment.

A grep of `supabase/functions` for `-04:00` (2026-11-01) finds only `health/index.ts` and the
fallback string inside `easternOffset` itself, so the booking path is not affected.

## What it must prove (charter §4)

1. Outcome that can fail: a 12:00 ET slot on 2026-11-02 reads due at 17:00Z, not 16:00Z; a
   12:00 ET slot on 2026-10-30 still reads 16:00Z.
2. Deploy through Lovable `send_message` on `f42abd5c`; a git push alone does not deploy it.
3. Proof: `node health/channels.mjs --json` at ~11:30 EST with a 12:00 slot pending shows it NOT
   in `overdue`.
4. Can fail: the old `-04:00` line, given the same row after DST, does put it in `overdue`
   (the 2026-11-01 16:38Z reading above is that failure, already captured).

Post a Process Alert with the Lovable deploy evidence.

## Addendum 2026-11-04 (charter review, 16:40Z) — a second copy outside `supabase/functions`

The grep above was scoped to `supabase/functions` and missed the app routes:

- `ugh-content-hub/src/routes/api/public/hooks/daily-driver-v2.ts:234`
  `const dueMs = Date.parse(\`${runDate}T${time}-04:00\`);`

That is the Automation driver's 2-hour rescue check. Since 1 Nov it computes every slot as due an
hour early, so a slot is marked MISSED once it is really **60 minutes** late, not 120 — the
driver's rescue window is cut in half through March. It does not double-book (the line only
decides MISSED vs attempt).

Same fix, same deploy: import `easternOffset` (copy or share it into the app side if
`supabase/functions/_shared` is not importable from `src/`) and use `${easternOffset(runDate)}`.
This file is an app route, so it ships with the Lovable publish of `f42abd5c`, not the edge-function
deploy — prove it with one driver pass on a slot between 60 and 120 minutes late (attempted, not
MISSED). Ship both in one change and one Process Alert.

## Addendum 2026-12-19 11:40am ET (charter review): local sweep fixed, health still not deployed

**Process Alert:** content-kit `health/sweep.mjs` now recomputes each slot's lateness at the date's
real Eastern offset (`health/eastern.mjs`), so it no longer reposts a slot before it is due.
Commit `d02b3b0`, pushed.

- Before, 11:38am dry run: `REPOST 2026-12-19 12:00 pixfix - Comment poll - Paper or screen? (1h late)`.
- After, same slot: `1 slot(s) health called overdue are not due yet`, 0 missed. 5 of 5 tests pass, and
  one of them shows the old -04:00 calling the same slot 53 minutes late.
- First scheduled run on the new code: the 11:53am sweep, 19 Dec. Its result was not seen by this review.
- Doubles check (GHL `list`, all three brands, 6 Dec to 19 Dec): no caption has two published records
  on the same account (ugh 27, pixfix 24, rva 34 published records). GHL's records only; the live
  pages were not looked at.

Still open: deploy `ad73eb3` (health) and fix `daily-driver-v2.ts:234`, both through Lovable.
Until then `channels.mjs` still reports on-the-hour slots as overdue, with a false `p0`, before they are due.
