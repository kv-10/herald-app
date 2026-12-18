# herald-app — engineering log

Newest entry on top. Format and rules: `kv-10/herald-runner/HANDOFF.md` §0. Engineers: Claude, Codex. Owner: Ketan.
The shared Forest Petal aesthetic is on main and beta. Send to Portal remains beta-only.

## 2026-12-18 18:15 ET — Claude — v3.2.1: clean order lists, live log past 400 lines, keypad haptics
- Branch / commit: beta (this commit)
- What:
  - `index.html` (identical on main and beta):
    - Past orders (`renderHistCloud`): new `orderFiles()` keeps only `<Operator>_<Store>_<YYYY-MM-DD>.json` with a real date. That skips sentinels like `__i245_sentinel.json`, `CATALOG_*` and junk. A filename uploaded twice shows once, the newest by the list's `date`.
    - `fmtDate()` never returns "Invalid Date". A non-ISO or bad value falls back to the raw text, which also fixes local history rows saved as "Wed, Dec 16, 2026".
    - `haptic()`: on every press in `#numpadMain` and `.overlay-numpad` (capture-phase click listener). It uses `navigator.vibrate(10)` where supported (Android). Elsewhere it clicks the label of a hidden off-screen `<input type="checkbox" switch>`, which gives the system haptic on iOS 18+ and does nothing on older iOS. Wrapped in try/catch, with no effect on typing.
  - `beta/portal-module.html`:
    - Send to Portal list uses the same filename filter and newest-duplicate rule (`hrOrderFiles`, self-contained).
    - Live log: `hrLogCount` replaced by `hrLogLast` (last rendered entry's `t|msg`). Each render finds that entry in the feed (searching from the end) and appends only what follows. If it has dropped out of the feed, the log is rebuilt from the current feed. The DOM is capped at 600 rows. Auto-scroll is unchanged (`atBottom || live`).
    - The "already sent on …" and "Sent ✓" dates are skipped when `finishedAt` is missing or bad.
  - `version.json`: v3.2.1.
- Why: Drive now lists up to 200 files, including a sentinel and re-uploads, so lists showed junk, duplicates and "Invalid Date". The runner caps `status.log` at 400 (`run.mjs .slice(-400)`), so `log.slice(hrLogCount)` stopped appending once the length plateaued, and the live log froze at ~400 lines. Haptics were requested by Ketan.
- Effect: Local Playwright test (Edge, 390×844, production build, all network faked, no real runs, portal not touched): both lists show only valid, deduped files with no "Invalid Date". A 600-entry feed capped at 400 renders all 600 lines in order, with no gaps or duplicates, and stays scrolled to the bottom. Beyond 600 rows the oldest rows are dropped. A feed gap triggers a rebuild. vibrate(10) fires on both keypads. The iOS fallback toggles the hidden switch, the key still types, and 200 presses take ~2 ms. No page errors. The same test on the old module freezes at 400 rows and lists the sentinel and duplicates.
- Risks / follow-ups: The iOS switch haptic is an undocumented WebKit behaviour. If Apple changes it, the effect is just no haptic. The Apps Script was not touched.

## 2026-09-25 21:59 ET — Codex — Clean up colon replacement copy
- Branch / commit: beta (this commit)
- What: `index.html`: missing catalog prices/brand/size fallback to n/a, sentence punctuation in entry/catalog/startup, cleaner email subject separators. `version.json` and APP_VERSION prepared as v3.1.2. Beta also updates `beta/portal-module.html` status, confirmation, issue and error copy and `beta/build.mjs` asset version.
- Why: Ketan reported bare colons in catalog fields and awkward colon-separated sentences.
- Effect: Cosmetic strings only. Existing missing-size card visibility, price formatting conditions and all order/portal logic retained. Beta build and diff checks passed; inspected mocked missing-field popup and completion text.
- Risks / follow-ups: Ready for deployment approval. No live portal, email or order data touched.

## 2026-09-25 20:11 ET — Codex — Separate parent selection from store selection
- Branch / commit: beta (this commit)
- What: `index.html`: identity-only opening screen, separate personalized store screen and corrected Back destinations. `herald-ui.js`: parent choice navigates to store selection, with greeting and contextual blurb there. `herald-theme.css`: two-screen layouts. `version.json` and APP_VERSION: v3.1.1. Beta also updates `beta/build.mjs` asset version and `beta/portal-module.html` Back destination.
- Why: Ketan clarified that parent selection must precede the greeting and store choice.
- Effect: Checked Papa and Mumma flows, underlying Nipun/Shruti identities, entry Back, store Back, and reload opening screen on main and beta using mocked services. Beta build and syntax checks pass.
- Risks / follow-ups: Cross-lane navigation change for Claude's awareness; order data and portal behavior unchanged. No live portal run.

## 2026-09-25 18:28 ET — Codex — Forest Petal app-wide aesthetic
- Branch / commit: beta (this commit)
- What: `index.html`: new home, Mumma/Papa choices, four store cards, shared theme/message hooks, refreshed typography and v3.1.0. `herald-theme.css`: mint gradients and emerald surfaces across all screens and dialogs. `herald-ui.js`: local SVG icons, display-only parent names, contextual message shuffle bags. `herald-messages.js`: 160 Hindi/Punjabi-English messages in ten contexts. `herald-logo.svg`, `icon192.png`, `icon512.png`, `apple-touch-icon.png`: custom H mark. `manifest.json`: updated brand/colors. `version.json`: v3.1.0. `LOG.md`: this entry. `beta/portal-module.html`: portal selection, PIN, progress and completion styling, contextual messages, plain English email status. `beta/build.mjs`: stable home insertion anchor, shared asset copying and final theme cascade. `.gitignore`: excludes generated dist.
- Why: Ketan approved Forest Petal and explicitly requested deployment to every screen; email-report notices stay plain English.
- Effect: 68 UI states captured in isolated Chromium, including 390px, 360px and desktop layouts. Checked entry, cases, edits, draft reload, JSON export, underlying Shruti identity, mocked wrong PIN, scrollable small-phone sheet, message cycles and stale-run copy. Beta build and JS syntax checks passed. No real portal run, Drive write or email was performed.
- Risks / follow-ups: Cross-lane presentation hooks touch navigation/operator selection and beta message rendering. Existing payload identities, order logic and portal controls retained; Claude can review these hooks. The portal feature remains beta-only and still needs its first supervised real order. Main and beta share identical index/theme/message/brand assets. Installed PWA icons may refresh later than the page. Release authorized by Ketan's request to deploy this aesthetic.

## 2026-09-25 15:50 ET — Claude — Added this log
- Branch / commit: beta (this commit)
- What: `LOG.md` (this file).
- Why: two-engineer logging rule from Ketan.
- Effect: documentation only. The beta preview rebuilds with no change to the app.

## 2026-09-25 15:20 ET — Claude — Send to Portal (beta)
- Branch / commit: beta @ 9b53d92 (branch created from main @ 1c96d7e)
- What:
  - `vercel.json` (beta only): build = `node beta/build.mjs`, output `dist`.
  - `beta/build.mjs`: copies main's `index.html` and applies 5 exact-text patches:
    - Send to Portal button on the home screen
    - more bottom padding on the home screen
    - preview URLs don't auto-reload to the live version
    - "BETA" badge
    - the module inserted before `</body>`
    It fails the build if any patch target is missing, then copies the png/json assets into `dist/`.
  - `beta/portal-module.html`: the whole feature:
    - Send to Portal screen, grouping Drive orders like the extension's "Load Both Together" (per store, within 2 days; both parents' orders ticked by default)
    - PIN confirm with a duplicate-send warning
    - live bar at the top of every screen, and a full progress panel styled like the extension sidebar (step, bar, 4 counts, colour-coded log, email status, Stop with PIN)
    - finished notice, also shown if the run finished while the app was closed (acknowledged run ids kept in localStorage `herald_portal_ack`)
    - Send disabled while any run is live
  - Polling: 4 s with the panel open, 6 s minimized, 30 s idle. Refreshes on app foreground.
- Why: Ketan's spec: live tracking that isn't tied to the app session, a minimizable top bar showing e.g. 22/403, an in-app notice when done, and no second send while one is running.
- Effect:
  - Tested at 390×844 in headless Chromium against a fake backend: send, wrong PIN, panel, minimize, reopen mid-run, finished-while-closed, details, stop.
  - Preview: petvalu-order-git-beta-kv-10s-projects.vercel.app (Vercel login required).
- Risks / follow-ups:
  - Not yet used for a real order.
  - Visual restyle is open (edit only `beta/portal-module.html` and keep the JS hooks listed in HANDOFF §4).
  - Going live means merging into main's `index.html` and bumping `APP_VERSION` and `version.json` together (Ketan's OK).
