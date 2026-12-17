# Project Metrics
<!-- KPI snapshots over time -->
<!-- Format: ### [YYYY-MM-DD HH:MM] SPRINT_SNAPSHOT/DAILY_SNAPSHOT — Title -->


### [2026-09-21] SPRINT_SNAPSHOT — Sprint 1 (engine) shipped
- Commit on main: 1b533db. Stories: 0.1, 1.1-1.9, 3.1, 4.1 (12/12) in PRs #1-#13 (+#3 CI fix).
- Tests: 218 (13 files, unit + integration) · E2E 6/6 (desktop + mobile).
- Coverage (unit + integration, rule 6): statements 100%, lines 100%, functions 100%, branches 97.32%. 100% thresholds held on status, progress, validate, rules/**.
- Security: pnpm audit clean; CI Semgrep/Trivy/Gitleaks green; fitness gate incl. hidden-character scan.
- CI: every PR and every main run green except one red main run after #2 (cache config), fixed in #3.
- Build: all routes static; shared First Load JS 102 kB (NFR-1 budget risk logged).

### [2026-09-22] STORY_SNAPSHOT — Story 3.3 Lighthouse (CI run 35717489558)
- Perf/a11y (3 runs, mobile): FR list 0.95-0.99, AR list 0.97-0.99, FR detail 0.98, AR detail 0.98; a11y 1.0 everywhere; CLS <= 0.043; LCP 1.6-2.4 s.
- JS: list page 104.9 KB gzip (budget 130), filters island 2.8 KB (budget 15).
- Coverage: statements 100%, branches 97.2% (255 tests).

### [2026-09-22] SPRINT_SNAPSHOT — Sprint 2 (pages + CI + deploy) shipped
- Stories: 2.1-2.7, 3.2-3.5 in PRs #15-#23, #25, #26, #30 (+ fixes #17, #32, #33; logs #24, #29, #31).
- Tests: 262 unit + integration (22 files) · E2E 116 (FR/AR, desktop + mobile, axe) · embargo 10.
- Coverage (rule 6): statements 100%, lines 100%, functions 100%, branches 97.22%.
- Performance (CI Lighthouse, mobile, median of 3): perf 0.95-0.99, a11y 1.0 on list + detail FR/AR; list JS 104.9 KB (budget 130), island 2.8 KB (15).
- Security: CI Semgrep/Trivy/Gitleaks green; Dependabot 3 fixed, 2 dismissed not_used (extract-zip, dev-only); branch protection strict on main.
- Production: https://wa3d-ma.vercel.app live (archive dark), fonts preloaded per locale, designed faces on cold first visits.
- CI: red runs this sprint: #16 fonts (fixed #17), #25 run 1 CLS, #26 run 1 dependabot cooldown; all fixed before merge.

## 2026-09-24 (Sprint 3 close, v1.0 go-live)
- Coverage: 99.82% lines (unit + integration 275/275), gate 80%.
- Dataset live: 16 commitments + 2 indicators (2021-2026), 0 validation errors, 14 V-14 (agreed). Sources archived: 19/21.
- CI: all green on #41, #42, #43 and main; no red runs this session.
- Recording: .recordings/v1.0-2026-09-24.webm.

### [2026-09-26] SPRINT_SNAPSHOT (post-launch checks)
- Tests 275/275, coverage 99.82% stmts (>= 80%). Sitemap: 36 URLs, GSC Success. Indexing: pending (GSC processing). Wayback: 19/21.

### [2026-10-02] SPRINT_SNAPSHOT — fix/links-blocked-official: tests 280 (+5), coverage 99.83% statements, 96.87% branches, 100% lines.

### [2026-10-02] METRIC — Vercel 30-day transfer 1.74 GB (limit 100 GB, alert 70 GB). GSC: sitemap 36 discovered; indexed count not yet available.

### [2026-10-04] METRIC — GSC Page indexing report still "Processing data" (day 10). URL Inspection sample: /fr indexed, /ar indexed (both outside the sitemap; declare canonical -> /{locale}/2021-2026 per ADR-10, Google kept the home); /fr/2021-2026 "Crawled - currently not indexed"; /fr/2021-2026/generalisation-amo "URL is unknown to Google". G5 baseline (sitemap URLs indexed) still unknown; sample suggests low.

### [2026-10-04] SPRINT_SNAPSHOT — fix/home-hreflang: tests 281, coverage 99.83% statements, 96.87% branches, 100% lines; e2e 120/120.

### [2026-10-05] METRIC — GSC Page indexing report still "Processing data" (day 11). Sitemap last read 2026-10-04, Success, 36 discovered. URL Inspection: /fr/2021-2026 and /ar/2021-2026 now INDEXED (yesterday: crawled-not-indexed / not checked) -> 308 fallback dropped. Commitment sample (FR): medecine-famille-reseaux-hospitaliers indexed; activite-femmes-trente-pourcent, emploi-million-postes, protection-sociale-globale "URL is unknown to Google". Sitemap indexed so far: >= 3/36 confirmed (target 33/36 by 2026-10-24).

### [2026-10-06] METRIC — GSC Page indexing still "Processing data" (day 12). activite-femmes-trente-pourcent still unknown to Google. Sitemap indexed: >= 3/36 confirmed (target 33/36 by 2026-10-24).

### [2026-10-06] SPRINT_SNAPSHOT — feature/brand-assets: tests 283, coverage 99.83% statements, 96.87% branches, 100% lines; e2e 122/122.

### [2026-10-07] GSC Page indexing (G5 baseline; report data as of 2026-10-04)
- Sitemap filter (/sitemap.xml): indexed 11, not indexed 28 (Discovered - currently not indexed 27; Crawled - currently not indexed 1). Both reasons are Google-side (wait), no site-side reasons (no 404/redirect/noindex/canonical). Live sitemap 36 URLs; GSC counts 39 (stale snapshot). G5 target 33/36 by 2026-10-24: currently ~11/36 (31%).

### [2026-10-08] METRICS — fix/dependency-cves: tests 281, coverage 99.83% stmts / 96.87% branches / 100% lines; pnpm audit 5 (0 critical, 0 runtime).

### [2026-10-08] METRIC — GSC Page indexing (report data last update 2026-10-04, unchanged since baseline): indexed 11, not indexed 28 (Discovered - currently not indexed 27, Crawled - currently not indexed 1; both Google-side, validation Not Started). Sitemap /sitemap.xml Success, last read 2026-10-04, 36 discovered. G5 11/36 = 31% (target >= 33/36 by 2026-10-24). No new data -> recheck ~2026-10-14.

### [2026-10-14] G5 GSC Page indexing (data as of 2026-10-09)
- All known pages: 13 indexed / 28 not indexed (41). Not indexed: 3 Alternate w/ proper canonical (intended: /fr, /ar, query variant), 23 Discovered-not-indexed, 2 Crawled-not-indexed (Google-side).
- Sitemap estimate ~13/36 (baseline 11/36 on 2026-10-07). Target >= 33/36 by 2026-10-24 at risk. 308 fallback not needed (/fr|/ar/2021-2026 indexed since 2026-10-05).

- [2026-10-16] 2026-10-16 coverage 99.83% stmts / 96.87% branches / 100% lines, 283 tests (fix/mandate-end-2026-10-16).

### [2026-10-20] METRIC — GSC Page indexing (data 2026-10-12): 16 indexed / 31 not (21 Discovered, 5 Crawled, 3 canonical alternates, 2 noindex). G5 trend 11 (10-07) -> 13 (10-09) -> 16 (10-12); target 33/36 by 10-24 not reachable at this pace.

### [2026-10-21] METRICS — fix/vite-cve: tests 283/283, coverage 99.83% statements / 96.87% branches; pnpm audit 5 (1 moderate, 4 high, all dev-only).
### [2026-10-22] METRICS — fix/next-cve-2026-10-22 (#68): tests 283/283, coverage 99.83% statements / 96.87% branches; pnpm audit --prod 0; full audit 8 (4 high dev-only known, 4 moderate dev-only: sprintf-js, @vitest/mocker x2, ip-address).
### [2026-10-24] METRICS — fix/zod-cve-2026-10-24 (#69): tests 283/283, coverage 99.83% statements / 96.87% branches; pnpm audit --prod 0.
### [2026-10-24] METRICS — data/2026-2031-programme (#70): tests 283/283, coverage 99.83% statements / 96.87% branches; catalogue 31 commitments (16 + 15), 0 errors.
### [2026-10-25] METRICS — #72 deps, #73 page fix, #74 batch 2: tests 283/283, coverage 99.83% statements / 96.87% branches; pnpm audit --prod 0; full audit 5 high dev-only; Dependabot open alerts 0; catalogue 36 commitments (16 + 20), 0 errors; prod sitemap 78 URLs.
### [2026-10-26] METRICS — #76 batch 3, #77 Awrach: tests 283/283, coverage 99.83% statements / 96.87% branches; catalogue 45 commitments (16 + 29), 0 errors, 7 V-14 warnings (was 8); prod sitemap 96 URLs; Dependabot open alerts 0.

### [2026-10-27] SPRINT_SNAPSHOT
- PRs merged: #79 (PLF 2027 verdicts: Awrach 224 371, préscolaire partial 82,3%), #80 (2026-2031 batch 4, 7 commitments). Catalogue 52 commitments (16 in 2021-2026, 36 in 2026-2031), V-14 warnings 6. Tests 283, coverage 99.83%. Sitemap 110 URLs.

### [2026-10-27] SPRINT_SNAPSHOT (sprint 2)
- PR merged: #82 (2026-2031 batch 5, 6 commitments). Catalogue 58 commitments (16 in 2021-2026, 42 in 2026-2031), V-14 warnings 6. Tests 283, coverage 99.83%. Sitemap 122 URLs.

### [2026-10-28] METRIC — GSC Page indexing (last update 2026-10-23): 16 indexed / 31 not (21 Discovered, 5 Crawled, 3 canonical alternates, 2 stale noindex 2026-2031 hubs). Flat vs 2026-10-20 reading. Sitemap 122 discovered (resubmitted 10-28). Report lags sitemap (47 known vs 122).

### [2026-10-30] SPRINT_SNAPSHOT
- PRs merged: #89 (deps body-parser + qs), #90 (2026-2031 batch 7, 3 commitments). Catalogue 73 commitments (16 in 2021-2026, 57 in 2026-2031), V-14 warnings 6. Tests 283, coverage 99.83%. Sitemap 152 URLs. pnpm audit 4 high (dev-only, no fix in range).

### [2026-11-02] SPRINT_SNAPSHOT
- PRs merged: #93 (actions bump), #94 (PLF 2027 evidence). Catalogue 73 commitments (57 in 2026-2031: 8 in_progress, 49 not_started), V-14 warnings 6. Tests 283, coverage 99.83%. Sitemap 152.
- 2026-11-03: coverage 99.83 % (283 tests), data-only PR

### [2026-11-13] SPRINT_SNAPSHOT
- Tests 283 pass, coverage 99.83 % statements / 96.87 % branches. PRs opened: #100 data, #101 deps, logs. GSC 88 indexed / 80 not (was 16 / 31 on 10-28). Catalogue 73 commitments, 0 errors, 14 warnings.
- [2026-11-18] Coverage: 99.83% (594/595 statements, 283 tests) — fix/deps-basic-ftp-2
- [2026-11-18] Coverage: 99.83% (unchanged; CI config + .trivyignore only) — fix/deps-basic-ftp-2
- [2026-11-18] Coverage: n/a — logs-only branch chore/logs-2026-11-18
- [2026-11-18] Coverage: 99.83% (594/595, 283 tests; data-only change) — chore/data-2026-11-18
- [2026-11-18] Coverage: n/a — logs-only push chore/logs-2026-11-18
- [2026-11-18] Coverage: 99.83% (item 5 data PR, 283 tests)
- [2026-11-18] Coverage: n/a — logs-only session close
- [2026-11-24] Coverage: 99.83%
- [2026-11-26] Coverage: 99.83% (594/595, 283 tests) — fix/deps-minimatch-picomatch
- [2026-11-26] Coverage: n/a — logs-only session close
- [2026-11-26] Coverage: n/a — logs-only (archive fallback)
- [2026-12-02] Coverage: n/a — logs-only (session 2026-11-27 entries)
- [2026-12-05] Coverage: 99.83% (statements; branches 96.87%, functions 100%, lines 100%) — fix/deps-cross-spawn
- [2026-12-05] Coverage: n/a — logs-only branch (PR #115); suite on rebased tree still 99.83%
- [2026-12-15] Coverage: 99.83% (statements; branches 96.87%, functions 100%, lines 100%) — fix/deps-audit-2026-12-15
- [2026-12-16] Coverage: 99.83% (statements; branches 96.87%, functions 100%, lines 100%) — chore/data-2026-12-15 (data-only)
- [2026-12-16] Coverage: 99.83% (statements; branches 97.18%, functions 100%, lines 100%) — chore/data-2026-12-16 (data-only)
- [2026-12-17] Coverage: 99.83%
- [2026-12-17] Coverage: 99.83%
