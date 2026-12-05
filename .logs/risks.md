# Risk Log
<!-- Tracks risks identified and their mitigations -->
<!-- Format: ### [YYYY-MM-DD HH:MM] SECURITY/PERFORMANCE/DEPENDENCY — Title -->

### [2026-09-18] SCHEDULE — Archive may miss 24 Sept embargo lift
- 🔴 doc chain leaves little build time before 2026-09-24. Accepted by user. Mitigation: archive can go live any day after 24 Sept; embargo is a floor, not a deadline. Primary 2026-2031 mandate (~Oct 2026) unaffected.
### [2026-09-18] SEO — No domain owned
- wa3d.ma not owned; risk it gets taken. Mitigation: build on *.vercel.app, all URLs from NEXT_PUBLIC_SITE_URL so a swap is one env change.

### [2026-09-21] NEUTRALITY — Public repo exposes 2021-2026 dataset before embargo
- Site stays dark via flag, but JSON on main is readable on GitHub. Recommended: dataset on a branch until 2026-09-24 (doubles as user-verification gate).
### [2026-09-21] PERFORMANCE — Vercel Hobby 100 GB/month transfer
- ~24 GB typical; 3+ viral days/month approach limit. Fallback: Cloudflare Pages (needs own domain).
### [2026-09-21] SECURITY — ADR-3 flaw: branches in a public repo are public
- Fix: 2021-2026 dataset on a LOCAL-only branch until 2026-09-24; push/PR after verification. SEC-8 CI guard.
### [2026-09-21] SECURITY — Admin-plane accounts are the crown jewels
- 2FA on GitHub/Vercel/registrar + noreply commit email required before first push (user action).
### [2026-09-21] PERFORMANCE — NFR-1 list-page JS < 100 KB likely infeasible as written
- Empty Next 15 + React 19 page already ships ~102 kB shared First Load JS. Decide at Story 2.3/3.3 with a real list page: raise budget (e.g. <= 130 KB total, island <= 15 KB) or keep and trim. User decision.
### [2026-09-22] DEPENDENCY — OneDrive sync interferes with .next build cache (local only)
- EINVAL readlink on .next/diagnostics; fixed by rm -rf .next. CI/prod unaffected. Option for the user: exclude .next and node_modules from OneDrive sync, or move the repo outside OneDrive.

### [2026-09-22] RISK — Branch protection includes admins: an urgent content correction now needs a PR + ~4 min of green CI (accepted, user choice). Vercel Instant Rollback (R2) stays available for emergencies.

### [2026-09-22] RISK — No favicon: browsers get a 404 for /favicon.ico on every first visit (harmless, adds a log line). Add one with the brand work, not now (YAGNI).

### [2026-09-22] RISK — extract-zip (GHSA-7pqw-9j4j-h8q3, GHSA-jmr9-qjv8-65gv) dismissed as not_used in @lhci/cli chain; no upstream fix. Recheck monthly; if a fix ships, reopen and override.

### [2026-10-02] RISK — Stale tzdata gives Casablanca dates 1 h off (23:00-00:00 UTC) on runtimes older than tzdata 2026c: local dev Node 22.23.1, possibly the Vercel build image (BUILT_ON in footer/commitment pages, V-6 "today"). Impact low (date label only near midnight). Mitigation: update local Node to >= 22.23.3; check Vercel build Node at next deploy.

### [2026-10-02] UPDATE — tz risk: local Node now 22.23.3 (tz 2026c). Vercel build Node still to check.

### [2026-10-02] UPDATE — tz risk: Vercel project Node setting is "22.x" (patch chosen by Vercel, not visible). Worst case: BUILT_ON label 1 day off for builds 23:00-00:00 UTC. Accepted (low); recheck if a date label looks wrong.

### [2026-10-04] RISK — G5 (>= 90% of 36 sitemap URLs indexed by 2026-10-24) at risk. Home /{locale} and mandate page /{locale}/2021-2026 serve the same content; home declares canonical -> mandate page (ADR-10) but its hreflang alternates point to the home itself, and internal links / Referring page favour the home. Google indexed the home and left the mandate page "Crawled - currently not indexed". Commitment pages not yet known to Google despite the sitemap.

### [2026-10-04] UPDATE — G5: hreflang fix live (#50). GSC Request indexing hit the daily quota; retry next session. If /fr|ar/2021-2026 still not indexed ~2026-10-14 -> option A (308 home -> mandate).

### [2026-10-06] RISK (low) — pnpm audit: 5 high + 1 moderate in dev-only tooling (extract-zip, basic-ftp via @lhci/cli; braces via eslint-config-next; sprintf-js via @lhci) plus source-map-js (prod, tracked in issues). Not in CI gate (critical only; Trivy skips dev deps). Revisit with the source-map-js bump (basic-ftp 6.2.1 available).

### [2026-10-07] GSC Request indexing quota — 3rd "Quota Exceeded" on the first request of a day (2026-10-04, 2026-10-06, 2026-10-07). Likely a per-property limit on a new property, not daily usage. Impact: low (sitemap is Success; pages are "Discovered", Google will crawl on its own schedule). Mitigation: stop manual requests; let the sitemap + internal links drive discovery; recheck counts ~2026-10-14. G5 (90% by 2026-10-24) at risk: 11/36 today.

### [2026-10-08] RISK — braces (GHSA-vfj7-8cjw-p6xm, high) via eslint-config-next > fast-glob > micromatch and sprintf-js (GHSA-hp3w-g68c-fv3c, moderate) via @lhci/cli > js-yaml > argparse: no patched version published; dev/lint/CI tooling only, not in the deployed bundle. Recheck monthly with extract-zip/basic-ftp; override when a fix ships.

### [2026-10-20] RISK UPDATE — G5: 16/36 indexed (data 10-12); target date moved to 2026-11-21 (user). Remaining risk: low-medium, Google-side; mitigation = R4 adds new linked pages, recheck ~10-28.

### [2026-10-21] RISK — R4 at risk of missing its deadline: official programme text unpublished on all 4 official sources (checked 2026-10-21 ~10:00 UTC); House of Councillors debate 2026-10-21, confidence vote pending. Impact: /2026-2031 stays empty + noindex longer, delays G5 mitigation. Mitigation: fallback decision 2026-10-21 (clock restarts at publication), worksheet .verification/r4-prep-2026-10-20.md ready.

### [2026-10-21] RISK UPDATE — Dependabot #9 vite (GHSA-698v-4r3x-3vcv, medium, dev-only): fix in PR #65. basic-ftp now reports patched >=6.2.1 but only via a major bump inside @lhci/cli > lighthouse > puppeteer tree: still treated as no-fix-in-range, monthly recheck unchanged.
### [2026-10-22] RISK UPDATE — R4 missed at 14:00 UTC (no official text). Clock now runs from official publication. Lead: third-party Google Drive PDF (jarida-tarbawiya.com) suggests the text exists; official host still pending. Checks continue ~08:00/~18:00 UTC.
### [2026-10-22] RISK — Prod on next 15.5.27 (critical RCE advisory) until #68 merged + deployed. Likelihood low (sharp 0.35.5 = advisory workaround); impact critical. Mitigation: #68 green, awaiting user merge.

### [2026-10-25] RISK (low) — new dev-only high body-parser GHSA-27r3-jxmh-p828 via @lhci/cli > express (fix 1.20.9, published 2026-10-22, blocked by pnpm minimumReleaseAge): add override once past the release-age window. Remaining dev-only: extract-zip x2 (no fix), basic-ftp (fix = major 6.x vs get-uri ^5), zod 3 via chromium-bidi.

### [2026-10-30] RISK UPDATE — body-parser GHSA-27r3-jxmh-p828 and qs GHSA-6pq8-jhm2-2vcw closed by overrides (#89). Remaining dev-only: extract-zip x2 (no fix), basic-ftp (major-only), zod 3 via chromium-bidi. Batch 7 agri targets (#90) are Génération Green 2020-2030 objectives adopted by the programme: medium strength.

### [2026-11-02] RISK — all 57 entries show not_started while PLF 2027 (published 2026-10-20) already contains explicit acts toward at least 8. Public statuses understated until B4. Note also says 45 health professionals/10k by 2030 vs programme 35 by 2031: unexplained.

### [2026-11-02] RISK (low, accepted) — Dependabot #15 minimatch GHSA-g3hv-75wg-m249 (medium, DoS by glob pattern amplification, patched 11.0.1, dev-only). pnpm audit --prod clean. 3.1.5 (eslint, eslint plugins, glob 7) has no firstPhasePreProcess or optimizationLevel, so the described flaw is absent; 10.2.6 has it, via @typescript-eslint/typescript-estree only, and needs attacker-controlled patterns, while ours come from repo config. Override rejected: major jump in lint tooling. Dependabot job failure security_update_not_possible expected until upstream moves. Recheck monthly with extract-zip/basic-ftp/zod.

### [2026-11-13] RISK
- HCP replaced ENE with EMO ("chomage strict", "emploi contre revenu"). Programme targets (unemployment 7 %, female activity 21.2 %, 1 M jobs) were written against ENE-era series; annual 2026 figures (~Feb 2027) may not be comparable with baselines. Decide the series rule before entering 2026 values.

### [2026-12-05] RISK — new dev-only highs after cross-spawn fix
- cross-spawn GHSA-w3gc-668g-rf8f (high, Windows command injection, eslint path) needs 7.1.1 (gate clears 12-05 23:09Z).
- @lhci/cli chain: ws, zod, extract-zip (unpatched), glob. Dev/CI only, no runtime impact. CI gate is audit critical; Trivy reported 0 on 12-02 but may flag highs once its DB updates.
