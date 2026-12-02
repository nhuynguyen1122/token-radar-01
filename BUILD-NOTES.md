# Token Radar — build notes (local, not submitted yet)

- Bounty: token-radar-01, $1,325 USDC, deadline 2026-12-14T10:00:00Z, entry fee none.
- Model: radar-2 in lib/model.ts. Implied value = TVL x 0.30 x growth (clamped
  -50..+150%, weight 0.60) x maturity (0.55..1.00 over 3y) x chain breadth
  (1 + 2% per extra chain, cap +20%). No protocol name is special-cased.
- Board: 198 rows — all 40 watchlist protocols plus 158 other clean pre-token
  protocols (wrapped / staked / bridged / CEX / versioned products excluded).
  Each row has 7 farm steps, each with a cost and a time.
- Dashboard: dark theme, top-5 spotlight, search, category / chain / min-TVL /
  watchlist-only filters, pre-token vs live-token tabs, sortable columns,
  detail dialog with model breakdown, model sandbox sliders (page-only).
  No network: no http/https references in dashboard files.
- Screenshots: 1440x900 PNGs taken with headless Chromium (Playwright) from
  the built dashboard — 1-board, 2-detail (Steakhouse Financial), 3-filtered
  (Lending, 16 rows).
- Local checks (2026-12-02): main.ts run twice, byte-identical outputs;
  all 7 gate rows verified locally (board, sorting, 40/40 coverage,
  farm steps, screenshots, dossier byte-match); kit check: 4 passed,
  1 failed (transcripts_present — no bundle yet, by design), 5 deferred
  to submission (public GitHub repo + commit).
- Kit is at ~/workspace/makefun/kit-token-radar-01 (moved out of this repo
  so it is not committed). Run: mkdir -p /tmp/out && MAKEFUN_OUTPUT_DIR=/tmp/out
  node main.ts --input ~/workspace/makefun/kit-token-radar-01/input/snapshot.json

## Still needed before submission (parent / user)
1. Create a public GitHub repo (created after 2026-11-14T10:00:00Z), commit
   these files only, push. Update README badges to the real owner/repo
   (currently mc/token-radar placeholders) and confirm the referral code.
2. Bundle transcripts from the top-level agent (bundle --repo ...), run
   kit check again with --transcripts, then submit with the kit CLI.
3. Do NOT submit the kit/, out/, or any node_modules — this folder is the repo.
