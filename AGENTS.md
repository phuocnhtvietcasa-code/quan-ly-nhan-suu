# Project rules

## Architecture

- `src/worker.js` is the Cloudflare Workers entrypoint. It uses the D1 binding `DB` and Static Assets binding `ASSETS`.
- `src/phan-mem.html` is the `/quan-tri` administration app.
- `src/app.html` serves the employee/manager app at `/`, `/app`, `/q`, `/tram`, and `/quan-ly`.
- `wrangler.jsonc` sets `run_worker_first: true`.

## Critical traps and invariants

- Never import large `.html` files or `demo-*.js` directly into `src/worker.js`. The Free plan has a 10ms CPU limit; load them through `env.ASSETS`.
- Always pass `{ html: true }` when injecting or replacing `<script>` content with `HTMLRewriter`.
- `src/worker.js` has both demo and production D1 route blocks for `don-cap-nhat`, `xm-cap-nhat`, `cong`, and `cham`. Update both blocks consistently for any API fix.
- Preserve `suaTay` manual timesheet locks (`timesheetMerge`), ZKTeco sync (`/api/sync/cham`), and `canModifyOwnReq` employee edit/cancel rules.

## Editing rules

- Make minimal, surgical edits only. Never rewrite untouched sections of the large HTML files.
