# Issue Log
<!-- Tracks bugs, errors, blockers with status -->
<!-- Format: ### [YYYY-MM-DD HH:MM] BUG/BLOCKER/ERROR — Title -->


### [2026-09-21] ERROR — CI red on main: security job cache post-step
- Status: RESOLVED in #3 (9d92f78); main green. Not a security finding.

### [2026-09-21] ERROR — CI red on main after #16: next/font/google fetch failed during build
- "An error occurred in next/font: Cannot read properties of null". Build depended on Google Fonts at build time: violates SDR-4/NFR-5 (build never touches the network). Fix: commit OFL font files, next/font/local. RESOLVED in #17 (883671e); main green 7/7.

### [2026-09-22] ISSUE — Story 3.3: perf below 0.95 locally (FR 0.93-0.94, AR 0.88-0.89); fonts on FCP path. Font preloads disabled (preload:false). User chose: subset + trim fonts.

### [2026-09-22] ISSUE — Story 3.5 first production deploy (dpl_5behGwsLFtcvZf77pBPVau53y1gB, 6eb0bf2): single-segment unknown URLs (/nope, /favicon.ico) answered 500 on Vercel (X-Matched-Path /500), 404 locally. Cause: [locale] lacked dynamicParams=false, so Vercel rendered unknown locales on demand. Fix PR: dynamicParams=false on [locale] layout + e2e for /nope, /favicon.ico, /en (116/116).

### [2026-09-22] ISSUE — Sprint 2 design check: with display optional and no preload, first visits rendered system fonts (prod /ar cold on a fast link, /fr cold on 4G); designed faces only from cache. User chose per-locale preload + optional.

### [2026-09-22] ISSUE — real-data-smoke CI job (DevOps §3, needed by runbook R1) was never implemented; added to Sprint 3 Batch A.

### [2026-09-22] ISSUE — Rebase of #37: a failed regex conflict fix did not stop the command chain, so a package.json with conflict markers was pushed to the PR branch (never main). Fixed within minutes by amend + force-push. Lesson: resolve conflicts with the Edit tool and run multi-step shell with set -e.

### [2026-09-22] ISSUE — Wayback Machine cannot fetch cg.gov.ma (save returns 523; likely bot/geo block). Programme PDF kept locally in .sources/ with SHA-256 9401e0c0359f5f786f43540ad9e23909411bcab0eff2502601e967dcbc143280 (downloaded 2026-09-22, 3 492 634 bytes, created 2022-10-06). Entries on cg.gov.ma carry no archiveUrl for now (worksheet flags them); retry later.

### [2026-09-22] ISSUE — Wayback save failed for all 14 non-cg sources (13 x HTTP 500, 1 x 429), incl. maroc.ma: anonymous SPN refused from this connection. archiveUrl left empty (optional; worksheet flags). Options: user saves via browser (list in .sources/archive-todo.txt) or one slow retry before launch.

### [2026-09-23] ISSUE — AR pages: French source titles and the citation URL are not bidi-isolated
- detail AR: source title parentheses and citation URL looked scrambled (see corrections.md: misdiagnosis). Mandate reads "2026-2021" (Story 2.8, open). Fix in components with <bdi>/dir=ltr, fixture tests.
### [2026-09-23] ISSUE — FR: guillemets with a normal space can wrap alone on a list row; the data files use « x » with normal spaces.

### [2026-09-26] OPEN: 2 cg.gov.ma sources without Wayback copy
- Save Page Now returns 520 for cg.gov.ma (3rd failure). Local SHA-256 of the programme PDF is logged. Options later: retry, or accept the SHA + local copy as provenance.

### [2026-10-02] ISSUE — Monthly review flags 7 cg.gov.ma links as 403 (false positive: runner IP blocked; origin 200 locally). Also 14 overdue in_progress commitments need end-of-mandate evidence/verdicts.

### [2026-10-02] ISSUE — CI red on #48: validate.test.ts hard-coded UTC+1 for 2026-09-21. Morocco moved to plain UTC on 2026-09-20 (IANA tzdata 2026c); runner Node 22.23.3 has it, local Node 22.23.1 (tz 2026a) does not. Fix: pre-switch date for the UTC+1 case + post-switch case gated on process.versions.tz >= 2026c. Code (Intl, Africa/Casablanca) was already correct.

### [2026-10-06] ISSUE (low) — GSC "Request indexing" returns Quota Exceeded on the first request of the day (2026-10-04 and 2026-10-06). Likely a reduced quota on a new property. Workaround: rely on sitemap (Success, 36 discovered) + internal links; retry manual requests at most once per day. Not a site bug.

### [2026-10-06] ISSUE (high, CI RED) — PR #52 (logs only) Security scans fail: Trivy SCA flags source-map-js 1.2.1 CVE-2026-93749 (HIGH, DoS via malformed indexed source maps), fixed in 1.2.2 (published 2026-09-30). Transitive prod dep: next 15.5.25 -> postcss 8.5.28 -> source-map-js ^1.2.1. New advisory, not caused by #52; main will fail too on next run. Brand work paused per rule 11.

### [2026-10-06] BLOCKER — option A blocked by our own supply-chain policy: .npmrc minimum-release-age=10080 (7 days); source-map-js 1.2.2 published 2026-09-30 14:08 UTC -> resolvable from 2026-10-07 14:08 UTC. `pnpm update` kept 1.2.1 and drifted unrelated deps (rolldown 1.2.8->1.2.11, oxc types); lockfile reverted, nothing committed.

### [2026-10-07] ISSUE — pnpm audit: new HIGH sharp <0.35.5 (GHSA-wq5f-xc86-pv6w, librsvg CVE-2026-96889) via next 15.5.25 (prod, optional dep). Fix 0.35.5 published 2026-09-27 (past release-age). basic-ftp 6.2.1 (dev, 2026-08-27) also installable now.

### [2026-10-16] ISSUE — Vercel production deploy not triggered for main c5b899d (#59) after 20+ min; no Vercel status on the commit; prod still shows 23/09/2026. Preview deploys work.

### [2026-10-17] ISSUE — PR 2 sources: finances.gov.ma unreachable from this machine (connection fails); cg.gov.ma refuses automated requests (guide §5). GST, amazighe and Awrach official sources need a manual download.

### [2026-10-17] ISSUE — A (manual source download): finances.gov.ma also fails to load in Chrome (user network); hcp.ma loads fine. Budget-execution reports (PLF 2026, loi de règlement 2024 n° 04.26) only hosted there. Paused, asked user.
### [2026-10-24] ISSUE — Wayback snapshot from user (web/20261024063233, URL with __cf_chl_rt_tk) = Cloudflare "Just a moment..." challenge page (id_ raw 403, 3720 B gzip HTML), not the PDF. Not usable as archiveUrl; origin.archiveUrl omitted (optional), follow-up. Local SHA-256 copy kept in .verification/sources/official/.

### [2026-10-25] ISSUE — Wayback SPN for cg.gov.ma PG-2026-2031.pdf returns 520; CDX empty. archiveUrl stays empty on 15 (soon 20) 2026-2031 entries. Awaiting user choice (wait / second archive + V-7 change / user-side SPN).

### [2026-10-25] BUG — 2026-2031 batch-1 origin.page = printed page number, but withPage() (lib/detail.ts:53) and worksheet link #page=N open PDF index N; printed = index - 6 in PG-2026-2031.pdf -> all 15 prod "open at page" links land 6 pages early. 2021-2026 uses PDF index (correct). Fix proposed: +6 on 15 entries; awaiting user decision.
### [2026-10-26] ISSUE — Awrach (2021-2026, deadline 2026-10-16 passed): no official final tally on V-7 domains; last evidence in_progress 2023-03-06. Decision needed: keep searching (chambredesrepresentants Q&A, ANAPEC) vs. not_achieved per guide §4 rule ("no official source shows it met").
### [2026-10-26] ISSUE — git stash -u failed mid-way (OneDrive lock on tests/unit/, Permission denied); working tree intact, duplicate stash dropped. Avoid stash -u on this repo; branch with uncommitted logs instead.
### [2026-10-26] ISSUE — #77 BEHIND main after #76 merge (strict checks + linear history); rebased via gh pr update-branch --rebase, CI re-running.

### [2026-10-30] ISSUE (process) — auto mode denies `gh pr merge` (Merge Without Review): user must merge PRs or add a Bash permission rule.

### [2026-11-02] ISSUE — web.archive.org unreachable from local machine (429 on availability API, fetch failed in catalogue:links, Chrome error page, WebFetch refused). Retry later; not link rot evidence.

### [2026-11-18 10:00] [VERIFY] — basic-ftp override (fix/deps-basic-ftp-2)
- Tests: 283 passed / 0 failed (23 files); lint OK; tsc --noEmit OK; pnpm install --frozen-lockfile OK
- Security: basic-ftp GHSA-5pm8-86m8-9m6r gone from pnpm audit; remaining extract-zip, zod, minimatch (accepted, dev-only) + new picomatch (see below)
- Status: pass

### [2026-11-18] ISSUE — pnpm audit: picomatch GHSA-fc5q-39xc-vjpf (high, ReDoS), all versions <= 4.0.7, no patched release. Dev-only via eslint-config-next (fast-glob/micromatch, tinyglobby). No fix possible now; candidate for accepted-risk list, recheck when a patched version is published.

### [2026-11-18 10:45] [VERIFY] — Trivy ignore for picomatch CVE-2026-112366 (fix/deps-basic-ftp-2)
- Tests: 283 passed (unchanged, no app code touched); pnpm format:check OK
- Security: single-CVE ignore with expiry 2026-12-18; all other HIGH/CRITICAL still gate; Trivy result confirmed by CI after push
- Status: pass

### [2026-11-18 11:20] [VERIFY] — logs branch chore/logs-2026-11-18 (logs only)
- Tests: n/a, .logs/ markdown only; diff vs main reviewed (5 log files, append-only)
- Security: no secrets, no code
- Status: pass

### [2026-11-18 12:10] [VERIFY] — data PR chore/data-2026-11-18 (PISA verdict, 8 lastVerified, oecd.org allowlist)
- Tests: 283 passed / 0 failed; catalogue:validate 0 errors (5 known V-14); format:check OK; lint OK; e2e:real-data 1 passed
- Security: data-only; allowlist +1 domain (oecd.org, international publisher like worldbank.org / imf.org), archiveUrl on web.archive.org (V-7)
- Status: pass

### [2026-11-18 16:20] [VERIFY] — logs branch chore/logs-2026-11-18 (logs only, after #105 ship)
- Tests: n/a, .logs/ markdown only, append-only
- Security: no secrets, no code
- Status: pass

### [2026-11-18 19:00] [VERIFY] — item 5 data PR (chore/data-2026-11-18-b, 8aca053)
- Tests: 283 passed / 0 failed; catalogue:validate 0 errors (14 warnings, all 2021-2026, cleared by #105); lint + format clean; build + e2e:real-data 1 passed
- Security: data-only change (1 evidence entry on an allowlisted .gov.ma source, 9 dates), no code or dependency change
- Status: pass

### [2026-11-18 19:30] [ISSUE] — Dependabot #18 minimatch (moderate, dev-only)
- Globparts amplification DoS; patched 11.0.1. Development scope only. Not fixed this session; review with the monthly deps recheck.

### [2026-11-18 20:00] [VERIFY] — logs-only session close (chore/logs-2026-11-18)
- Tests: n/a, logs only; main CI green 9c1e4f8 (last code/data run 283 passed)
- Security: no code, data or dependency change; public URLs only
- Status: pass

### [2026-11-24 09:18] [VERIFY] — EMO vs ENE rule + 2 employment verdicts (f3be03d)
- Tests: 283 passed / 0 failed; e2e 58 passed; lint, typecheck, format clean
- Security: pass (data + docs only, no dependency change; sources on allowlist, archived)
- catalogue:validate: 0 errors, 3 warnings (V-14 5 -> 3)
- Status: pass

### [2026-11-26 10:00] [VERIFY] — minimatch override + picomatch ignore removal (fix/deps-minimatch-picomatch)
- Tests: 283 passed / 0 failed; lint, typecheck clean
- Security: Dependabot #18 fixed via override (11.0.9); withdrawn picomatch CVE ignore removed, Trivy in CI decides
- Status: pass

### [2026-11-26 10:40] [VERIFY] — session close logs (fix/deps-minimatch-picomatch)
- Tests: n/a, logs only; PR #111 CI 11/11 green
- Security: no further code or dependency change
- Status: pass

### [2026-11-26 10:55] [VERIFY] — archive fallback logs (chore/logs-2026-11-26)
- Tests: n/a, logs only (no data or code change); main CI green 98ac014
- Security: PDF kept in gitignored .sources/, hash logged; no new hosts
- Status: pass

### [2026-12-02 10:00] [VERIFY] — session 2026-11-27 logs (chore/logs-2026-12-02)
- Tests: n/a, logs only (no data or code change); main CI green fb98a40 (run 46815721596)
- Security: no code, data or dependency change; public URLs only
### [2026-12-05 20:55] [VERIFY] — cross-spawn override ^7.1.0 (GHSA-ghv9-86vm-4v8m)
- Tests: 283 passed / 0 failed (23 files). Lint 0, typecheck 0.
- Security: pnpm audit --audit-level=critical exit 0 (critical cleared). Lockfile diff: only cross-spawn 7.0.6 -> 7.1.0.
- Remaining (not critical, pre-existing on main): new cross-spawn high GHSA-w3gc-668g-rf8f (needs >=7.1.1, release-age gate clears 2026-12-05 23:09Z); @lhci/cli dev chain highs: ws GHSA-37g9-w4hg-h9qr, zod GHSA-mrhx-c7xc-m3w5, extract-zip GHSA-jmr9-qjv8-65gv + GHSA-7pqw-9j4j-h8q3 (no patch); glob moderate; minimatch low.
- Status: pass

### [2026-12-05 21:35] [VERIFY] — PR #115 logs branch rebased on main after #116
- Tests: 283 passed / 0 failed. Lint 0. Diff vs main: .logs only.
- Security: pnpm audit --audit-level=critical exit 0 (cross-spawn 7.1.0 from main).
- Status: pass

### [2026-12-15] ISSUE — local `pnpm build` fails on Windows (pre-existing)
- "Could not find the module ...components/filters/CommitmentFilters.tsx#CommitmentFilters in the React Client Manifest" during prerender.
- Reproduced on main (stash + frozen install), so not caused by deps change. CI (Linux) builds fine. Suspect OneDrive/space path on Windows. Not fixed; local lhci smoke blocked, relying on CI lighthouse job.

### [2026-12-15 12:00] [VERIFY] — overrides cross-spawn ^7.1.1, ws ^7.5.14/^8.23.0, minimatch ^11.0.10
- Tests: 283 passed / 0 failed (23 files). Lint 0, typecheck 0.
- Security: pnpm audit 8 -> 4 advisories; cleared cross-spawn GHSA-w3gc, ws GHSA-37g9 (x2), minimatch GHSA-3924. Critical: 0. Lockfile diff: only cross-spawn 7.1.2, minimatch 11.0.11, ws 7.5.14 / 8.23.1.
- Remaining (@lhci/cli dev chain, next PR): extract-zip x2 (no patch), zod 3 GHSA-mrhx, glob 7 GHSA-c6wh.
- lhci smoke: local build blocked by pre-existing Windows issue above; covered by CI lighthouse job.
- Status: pass

### [2026-12-15] [VERIFY] — data re-verification 2026-12-15 (uncommitted, not shipped)
- Tests: 283 passed / 0 failed; lint 0; prettier 0; catalogue:validate 0 errors, 11 warnings (all pre-existing, 2021-2026 V-13/V-14); catalogue:links OK except known OECD 403.
- Security: data only; sources on gov.ma allowlist (sgg.gov.ma, cg.gov.ma).
- Status: pass (re-run after rebase on main before shipping)

### [2026-12-16 09:30] [VERIFY] — data re-verification 2026-12-15, rebased on main (chore/data-2026-12-15)
- Tests: 283 passed / 0 failed (coverage 99.83%); prettier 0; catalogue:validate 0 errors, 11 warnings (pre-existing).
- Security: data only; sources on gov.ma allowlist (sgg.gov.ma, cg.gov.ma).
- Status: pass

### [2026-12-16 12:00] [VERIFY] — re-verification Batch 2, lastVerified 2026-12-16 on 13 entries (chore/data-2026-12-16)
- Tests: 283 passed / 0 failed (coverage 99.83%); prettier 0; catalogue:validate 0 errors, 11 warnings (pre-existing 2021-2026).
- Security: data only (date field); no new sources or URLs.
- Status: pass

### [2026-12-17 09:35] [VERIFY] — vite 8.4.2, @lhci/cli 0.17.0, semver override
- Tests: 283 passed / 0 failed (23 files); lint 0 issues; typecheck clean
- Security: pnpm audit "No known vulnerabilities found"; closes Dependabot #30 (critical) and #26 (medium)
- Lighthouse: not run locally (Windows build issue), CI lighthouse job is the check
- Status: pass

### [2026-12-17 11:35] [VERIFY] — lastVerified 2026-12-17 on energies-renouvelables + aeroports
- Tests: 283 passed / 0 failed; lint clean; catalogue:validate 0 errors, 11 known warnings (8 V-13 2021-2026, 3 V-14), none on edited entries
- Security: data-only change (2 date fields), no code or dependencies touched
- Status: pass
