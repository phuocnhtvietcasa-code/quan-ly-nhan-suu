# Project rules

## Architecture

- `src/worker.js` is the Cloudflare Workers entrypoint. It uses the D1 binding `DB` and Static Assets binding `ASSETS`.
- `src/phan-mem.html` is the `/quan-tri` administration app.
- `src/app.html` serves the employee/manager app at `/`, `/app`, `/q`, `/tram`, and `/quan-ly`.
- `wrangler.jsonc` sets `run_worker_first: true`.

## Critical traps and invariants

- Never import large `.html` files or `demo-*.js` directly into `src/worker.js`. The Free plan has a 10ms CPU limit; load them through `env.ASSETS`.
- Keep Worker request CPU below 10ms and exclude base64 images from bulk payloads; fetch images only for a single-record detail.
- Always pass `{ html: true }` when injecting or replacing `<script>` content with `HTMLRewriter`.
- `src/worker.js` has both demo and production D1 route blocks for `don-cap-nhat`, `xm-cap-nhat`, `cong`, and `cham`. Update both blocks consistently for any API fix.
- Preserve `suaTay` manual timesheet locks (`timesheetMerge`), ZKTeco sync (`/api/sync/cham`), and `canModifyOwnReq` employee edit/cancel rules.
- Background app sync merges the 14-day punch window with each existing monthly `wf.punches[k]` via `wfMergePunches` and mirrors the merged rows to `u.data.CHAM[k]`; only `wfCalcPull` may replace a month from its full-month `cham?tu=...&den=...` fetch.
- Approved `cong_sang`/`cong_chieu` uses the worked half-shift for late/early minutes; when a half-day trip is combined with punches, subtract late/early minutes from full shift hours and recalculate proportional `Ngày công`, without overriding `suaTay` cells.
- Approved `xin_muon` `muon`/`som` deducts `(phut / 60) / fullHours` from annual leave once via idempotent `phep_tru`/`phep_bu_phut` metadata, credits full 8h when compensated and leaves minutes unpaid when leave is zero; annual-leave balances display to 2 decimals.
- Preserve the mobile `100dvh` fixed shell in `src/app.html`: `.nvx-scr` is the isolated scroll owner, while `#sheet` keeps a flex header/body scroll layout and sticky safe-area action footer.

## Editing rules

- Make minimal, surgical edits only. Never rewrite untouched sections of the large HTML files.
