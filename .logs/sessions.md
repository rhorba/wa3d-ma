# Session Log
<!-- Tracks session starts and ends for resumption -->
<!-- Format: ### [YYYY-MM-DD HH:MM] SESSION_START/SESSION_END -->

### [2026-09-18] SESSION_START
- New project. CTS installed from Desktop/CTS (bccc620) into skills/, CLAUDE.md + QUICKSTART.md at root, .logs initialised, git init.
- Context source: HANDOFF.md (scoping session, same day). Workflow: 🚀 New Project → foundation docs first.

### [2026-09-18] SESSION_END
- Completed: CTS installed (skills/, CLAUDE.md, QUICKSTART.md, .logs/, git init); UNDERSTAND (stack = da3m-ma, Vercel + GitHub rhorba/wa3d-ma, env-flag embargo, placeholder URL https://wa3d-ma.vercel.app); morocco2030 staged scoping edits discarded; BRAINSTORM → 🔴 COMPREHENSIVE (per-doc gates + design loop); PLAN confirmed (6 batches); Task 1.1 PRD drafted.
- In progress: docs/prd-wa3d-ma.md v1.0 Draft, awaiting user approval.
- Blocked on user: PRD §9 open questions: (1) status definitions, esp. partial vs not_achieved; (2) keep Méthodologie page?; (3) "traduction Wa3d" allowed?; (4) correction email address.
- Next: apply answers → mark PRD Approved → Batch 2: System Design (2.1), then Architecture (2.2). Nothing committed yet; no remote. Domain wa3d.ma not owned (consider buying).


### [2026-09-21] SESSION_START
- Resumed: PRD §9 answers collected via wizard, applied to PRD v1.1.

### [2026-09-21] SESSION_END
- Completed: PRD v1.1 answers + approval; System Design, Architecture (ADR-3 amended), Security, Database v1.2 (baseline.source, V-17), UX, UI (3-round design loop, mockups in docs/design), Test Strategy, DevOps, Stories — all approved. .env.example, .gitignore, public repo rhorba/wa3d-ma created, pushed.
- Next: Sprint 1 (engine): Story 0.1 scaffold → 1.1-1.9 → 3.1 CI → 4.1 curation guide. Each story: UNDERSTAND→…→SHIP per CLAUDE.md.
- User actions pending: 2FA on GitHub/Vercel; GitHub email privacy settings ("Keep my email private" + block pushes exposing email); Vercel import + env vars (Sprint 2, Story 3.5); confirm 2021-2026 mandate end date during curation.

### [2026-09-21] SESSION_START
- Resumed after foundation push (1ca0e7e). Starting Sprint 1 (engine).

### [2026-09-21] SESSION_END
- Completed: Sprint 1 (engine) end to end, 13 PRs merged, CI green, reference lists v1 approved, curation guide written.
- Open decisions for later: NFR-1 JS budget (Story 2.3/3.3); 2021-2026 mandate end date and 2026-2031 start date (curation).
- User actions still pending: 2FA on GitHub/Vercel; GitHub email privacy settings; Vercel import (Story 3.5).
- Next: Sprint 2 (pages + CI E2E/Lighthouse + repo hardening + first deploy), starting with UNDERSTAND/BRAINSTORM/PLAN.

### [2026-09-21] SESSION_START
- Resumed after Sprint 1 ship (103f2a3). Starting Sprint 2 (pages + CI + deploy).

### [2026-09-22] SESSION_END
- Completed (Sprint 2, Batches A-D): #15 layout/tokens/headers, #16 CI e2e + route check + embargo smoke, #17 self-hosted fonts (CI fix), #18 list, #19 filters island, #20-#21 commitment page, #22 home/404/méthodologie, #23 SEO. main 5b2c7f3 GREEN (7 jobs). E2E 110/110, embargo 10/10, unit 250, JS 103-105 kB (budget 130).
- Next (Batch E): 3.3 Lighthouse CI (+ update PRD NFR-1 to 130 KB / island 15 KB), 3.4 repo hardening (branch protection, squash-only, delete-on-merge, dependabot, private vuln reporting, SECURITY.md, correction.yml with field ids commitment/page, monthly-review workflow), 3.5 Vercel deploy. Then SHIP: full verify, coverage → metrics, design check vs mockups, recording .recordings/v0.2-<date>.webm, push, CI green.
- User actions pending: `! vercel login` at 3.5; optional `! gh auth refresh -h github.com -s user` to verify 2FA/email privacy; consider excluding .next and node_modules from OneDrive sync.
- Open questions: AR rendering of mandate ranges (bdi vs natural bidi) for Story 2.8; 2021-2026 end / 2026-2031 start dates during curation.

### [2026-09-22] SESSION_START
- Resumed at Sprint 2 Batch E (e2ecc2e). Story 3.3 Lighthouse CI: UNDERSTAND.

### [2026-09-22] SESSION_END
- Completed: Sprint 2 Batch E + SHIP. 3.3 Lighthouse CI (#25), 3.4 repo hardening + settings (#26, #29), 3.5 Vercel project + first deploy (via user browser) with /nope 500 fix (#30, #31), dev-dep alerts (#32), per-locale font preload after design check (#33), recording v0.2 + e2e:record (this PR).
- Production: https://wa3d-ma.vercel.app (archive dark). main protected: PR + 8 green checks, strict.
- Next: Epic 4 (2021-2026 dataset, local branch data/2021-2026) and runbook R1 embargo lift on/after 2026-09-24 with user sign-off; Story 2.8 (AR mandate range bidi); favicon with brand work.
- User actions pending: 2FA on GitHub/Vercel (unverified); confirm 2021-2026 end / 2026-2031 start dates during curation; one manual check that the correction form opens prefilled.

### [2026-09-22] SESSION_START
- Resumed after Sprint 2 ship (5a97e16). CI main GREEN + Vercel deploy success for 5a97e16. Starting Sprint 3 (Epic 4) UNDERSTAND.

### [2026-09-22] SESSION_END
- Completed: Sprint 3 Batch A (#35 fetch:indicators, #36 real-data-smoke now a required check, #37 catalogue:worksheet; Dependabot #27 merged after SHA check). Batch B: official AR programme found (cg.gov.ma, SHA-256 logged), 16-commitment pilot approved, drafted with official sources on LOCAL branch data/2021-2026 (4d3b6f9, c387985; never pushed), validate as of 2026-09-24: 0 errors, 14 V-14 (agreed). Verification pass by Claude at user request: 1 error fixed; report + worksheet in .verification/ (git-ignored).
- Decisions: FR quotes = traduction Wa3d; latest official status until full-period data; launch on 2026-09-24 after user check (embargo kept).
- Next (on/after 2026-09-24): user signs the report (or asks changes: #13 RSU verdict, §4 choices) -> runbook R1: build on real data, visual FR/AR check of the 16 pages, push data/2021-2026, PR, 9 green checks incl. real-data-smoke, flag true in Vercel, merge, prod checks, v1.0 recording, Search Console (user). Update mandate end date once the next government is appointed.
- Open: Wayback archives failed (cg.gov.ma 523; others 500/429), list in .sources/archive-todo.txt. User actions still pending: 2FA confirm, correction-form manual check.

### [2026-09-23] SESSION_START
- Resumed at Sprint 3 Batch C (go-live prep). Data branch rebased on origin/main 972a0e3 (still local only). Embargo lift R1 not before 2026-09-24 + user sign-off.

### [2026-09-23] SESSION_END
- Completed: go-live dry run (private build from a copy of data/, real-data crawl 200 + axe, visual FR/AR); Story 4.4 second verification pass + sign-off (Claude on the user's written instruction, not independent human verification); 15/21 sources archived on the local data branch (9af086c); #39 (AR mandate range LTR, Story 2.8; FR guillemets no-break; real-date catalogue test) merged 4145647, main GREEN, production checked (archive dark).
- Next (2026-09-24, data PR only): rebase data/2021-2026 on main, push, PR, 9 green checks incl. real-data-smoke; user sets NEXT_PUBLIC_ARCHIVE_ENABLED=true (Production) before merge; merge; prod checks; v1.0 recording; Search Console (user).
- Open: 6 sources without archive (.sources/archive-todo.txt); user: 2FA confirm, correction-form manual check; favicon with brand work; mandate end date once the next government is appointed.

### [2026-09-24] SESSION_START
- Resumed for go-live (runbook R1). data/2021-2026 is 3 commits ahead of origin/main 9098a02, 0 behind (no rebase needed). main CI GREEN.

### [2026-09-24] SESSION_END
- Completed: runbook R1 end to end. #41 dataset (16 commitments + 2 indicators) pushed, CI green, sign-off comment (Claude on user instruction), Vercel NEXT_PUBLIC_ARCHIVE_ENABLED=true (Config, Production only; Preview unset = embargoed), merged 1e66bdc, prod checks OK: ARCHIVE LIVE. #42 v1.0 recording + Search Console HTML verification file; property verified; sitemap submitted. #43 Wayback links for 4 more sources (19/21).
- Open: Search Console sitemap showed "Couldn't fetch" at submit (new property; sitemap valid): recheck on/after 2026-09-26. 2 cg.gov.ma sources without Wayback copy (.sources/archive-todo.txt). Monitor PRD G5 (>= 90% of pages indexed by 2026-10-24).
- Next: R4 2026-2031 ingestion within 72 h of the new programme; update 2021-2026 end date once the next government is appointed; favicon/brand work.
- Notes: merges need the user (auto-mode blocks gh pr merge). User actions still pending: 2FA confirm, correction-form manual check.

### [2026-09-26] SESSION_START
- Resumed after v1.0 go-live (47b5691). Checking main CI and open items (Search Console sitemap recheck due today).

### [2026-09-26] SESSION_END
- Completed: post-launch checks. GSC sitemap Success (36 pages); Page indexing still processing; correction form prefill verified in browser (user manual check closed); Wayback cg.gov.ma still 520 (19/21). Tests 275, coverage 99.82%.
- Next: recheck GSC Page indexing on/after 2026-10-01 and track G5 (>= 90% indexed by 2026-10-24); R4 2026-2031 ingestion within 72 h of the new programme; update 2021-2026 end date; favicon/brand work.
- User actions pending: 2FA confirm. (Logs PR #45 merged.)
- TODO 2026-10-01 (next session start; no code planned):
  1. GSC Page indexing (https://search.google.com/search-console/index?resource_id=https%3A%2F%2Fwa3d-ma.vercel.app%2F): record indexed / not-indexed counts vs 36 sitemap URLs -> .logs/metrics.md (G5 baseline; target >= 33/36 = 90% by 2026-10-24).
  2. If "not indexed" reasons appear: triage per reason (Discovered/Crawled not indexed = wait; 404/redirect/noindex/canonical = bug -> fix via bug-fix workflow). Use URL Inspection + "Request indexing" on the FR/AR home and 2021-2026 list pages if they are not indexed.
  3. GSC Sitemaps: confirm still Success, 36 discovered.
  4. Wayback: one more Save Page Now retry for the 2 cg.gov.ma URLs (.sources/archive-todo.txt); if still 520, decide: keep retrying vs accept local SHA-256 copy as provenance.
  5. Check whether the 2026-2031 government programme is published (triggers R4 ingestion within 72 h + 2021-2026 end date update).
  6. main CI + prod smoke (/fr, /ar, /sitemap.xml 200).

### [2026-10-02] SESSION_START
- Resumed for the 2026-10-01 post-launch checks (one day late). Plan branch chore/logs-2026-10-01-plan (c8c880e). No code planned.

### [2026-10-02] SESSION_END
- Completed: post-launch checks (CI green, prod 200, Wayback 520 x3 -> 19/21); #48 monthly review lists bot-blocked official links apart (401/403/429 on official domains), 280 tests, coverage 99.83%; #47 closed with triage note. Head of government appointed 2026-09-29 (Fatima Ezzahra El Mansouri); cabinet + 2026-2031 programme pending.
- Decisions: keep 2026-09-23 placeholder until the full cabinet dahir; end-of-mandate verdicts for 14 overdue commitments after that, in one data PR.
- Next: (1) GSC Page indexing counts -> metrics (Chrome extension was not connected; G5 >= 33/36 by 2026-10-24); (2) watch for the cabinet appointment -> set 2021-2026 end date + verdicts batch; (3) 2026-2031 programme -> R4 within 72 h; (4) Wayback retry for 2 cg.gov.ma URLs, else decide on SHA-256 local copy as provenance.
- User actions: merge #48; Vercel Usage (bandwidth) check from #47; optional `! git stash drop` (stale duplicate of today's logs); 2FA confirm.
- Config: .claude/settings.local.json allows `git switch` / `git checkout -b` (auto mode blocked branch creation).

### [2026-10-04] SESSION_START
- Resumed. main ee947d9 in sync, CI GREEN, prod /fr /ar /sitemap.xml 200, no open PRs. Uncommitted 2026-10-02 log tail (CI + tz risk) carried over. UNDERSTAND: awaiting user pick of work item.

### [2026-10-04] SESSION_END
- Completed: checks 1-3. GSC sample: /fr /ar indexed, /fr/2021-2026 crawled-not-indexed, commitment pages unknown -> #50 home hreflang follows canonical (ADR-10 amendment), merged ea040ac, CI green, prod verified. Wayback closed: SHA-256 local copies accepted (programme PDF 9401e0c0...143280 unchanged; node/10717 d718038a...fd472a). Cabinet not formed (PAM council 2026-10-03 mandated El Mansouri to negotiate); 2026-2031 programme not published. Tests 281, coverage 99.83%.
- Next: (1) GSC Request indexing /fr/2021-2026 + /ar/2021-2026 (approved; quota hit today); (2) Page indexing counts -> G5 baseline; recheck ~2026-10-14, fallback 308 if still not indexed; (3) cabinet dahir -> 2021-2026 end date + 14 verdicts batch; (4) programme -> R4 within 72 h; (5) favicon/brand.
- User actions: optional `! git stash drop`; 2FA confirm.

### [2026-10-05] SESSION_START
- Resumed. main 24d0fc9 in sync (#51 logs merged), CI GREEN, prod /fr /ar /sitemap.xml 200, no open PRs. UNDERSTAND: awaiting user pick of work item.

### [2026-10-05] SESSION_END (written 2026-10-06; session closed without one)
- Completed: news check (cabinet not formed, programme not published) + GSC inspection (/fr and /ar 2021-2026 indexed; >= 3/36 sitemap URLs confirmed). Logs left uncommitted on chore/logs-2026-10-05.

### [2026-10-06] SESSION_START
- Resumed. main 24d0fc9 in sync, CI GREEN, prod /fr /ar /sitemap.xml 200, no open PRs. 2026-10-05 logs still uncommitted on chore/logs-2026-10-05. UNDERSTAND: awaiting user pick of work item.

### [2026-10-06] SESSION_END
- Completed: checks (cabinet not formed, PAM + Koutla talks, PPS committee 2026-10-06, parliament opens 2026-10-09; programme not published; GSC indexing still processing, Request indexing quota exceeded again). PR #52 logs. PR #53 feat(brand): و favicon set + per-locale share cards, 283 tests, coverage 99.83%, e2e 122/122.
- CI RED (not from our changes): Trivy flags source-map-js 1.2.1 CVE-2026-93749; 1.2.2 held by the 7-day minimum-release-age until 2026-10-07 14:08 UTC. User chose to wait (option A).
- TODO next session (on/after 2026-10-07 15:08 Morocco):
  1. Branch fix/source-map-js-cve from main; `pnpm update source-map-js` (check lockfile diff is only source-map-js; revert unrelated drift; consider basic-ftp 6.2.1 dev-only bump); verify; PR; CI green; merge.
  2. Rebase + merge #52 (logs), then rebase #53 -> confirm Gitleaks/pnpm audit green -> merge -> prod check /icon.svg, /favicon.ico, /og/fr.png 200 + share debugger.
  3. News: cabinet dahir -> 2021-2026 end date + 14 verdicts; programme -> R4 within 72 h.
  4. GSC: one Request indexing attempt; G5 counts when report finishes processing (target 33/36 by 2026-10-24).
- User actions: merge PRs after CI green (auto mode blocks gh pr merge); 2FA confirm; optional `! git stash drop`.

### [2026-10-07] SESSION_START
- Resumed 09:01 UTC. main 24d0fc9, last main CI GREEN. PR #53 open (BLOCKED on Trivy source-map-js CVE). source-map-js 1.2.2 clears the 7-day release-age at 14:08 UTC today (~5 h). UNDERSTAND: awaiting user pick.

### [2026-10-07] SESSION_END (paused until 14:08 UTC)
- Completed: news (cabinet not formed, programme not published); GSC G5 baseline 11/36 indexed (27 Discovered, 1 Crawled; Google-side), Request indexing Quota Exceeded (3rd) -> risk logged, manual requests stopped; fix/dependency-cves: sharp 0.35.5 override, verified, committed locally (not pushed). Logs committed on chore/logs-2026-10-05 (not pushed).
- Next (on/after 14:08 UTC): on fix/dependency-cves add "source-map-js@<1.2.2": "^1.2.2" override (or pnpm update source-map-js; check diff = only source-map-js), verify, push, PR, CI green -> user merges -> push logs branch + PR -> rebase #53, CI green, merge -> prod check /icon.svg /favicon.ico /og/fr.png.
- Recheck GSC counts ~2026-10-14. Watch cabinet dahir / 2026-2031 programme.

### [2026-10-08] SESSION_END
- Completed: #54 CVE fixes (sharp 0.35.5, source-map-js 1.2.2, next 15.5.27; audit 8 -> 5, all dev-only no-fix, in risks); #55 logs 10-05..10-08 (replaced closed #52); #53 brand assets (favicon set + per-locale OG) shipped, prod verified; v1.1 recording. Tests 283, coverage 99.83%. main CI GREEN.
- Next: recheck GSC Page indexing ~2026-10-14 (G5 >= 33/36 by 2026-10-24; baseline 11/36); watch cabinet dahir -> 2021-2026 end date + 14 verdicts batch; 2026-2031 programme -> R4 within 72 h; monthly recheck of dev-only advisories (extract-zip, basic-ftp, braces, sprintf-js).
- User actions: optional `! git stash drop` (stash@{0}, stale 2026-10-01 duplicate); 2FA confirm.

### [2026-10-10] SESSION_START
- Resumed. main dbed78c, CI GREEN, prod /fr /ar /sitemap.xml 200. PR #56 (logs 2026-10-08) open on chore/logs-2026-10-08. UNDERSTAND: awaiting user pick of work item.

### [2026-10-10] SESSION_END
- Completed: #56 merged (logs + v1.1 recording); news check: cabinet not formed (coalition talks ongoing), 2026-2031 programme not published -> no data change.
- Next: GSC Page indexing recheck ~2026-10-14 (G5 >= 33/36 by 2026-10-24; baseline 11/36); watch cabinet dahir -> 2021-2026 end date + 14 verdicts batch; programme -> R4 within 72 h (2021 precedent: programme 4 days after cabinet).
- User actions: merge this logs PR; optional `! git stash drop` (stale stash); 2FA confirm.

### [2026-10-13] SESSION_START
- Resumed on chore/logs-2026-10-10. UNDERSTAND: user asked to review a Search Console email.
- Finding: GSC email 2026-10-12 "New reason: Alternate page with proper canonical tag". Audit: all 36 sitemap URLs have self-referencing canonicals; /fr and /ar (200, not in sitemap) canonicalize to /{locale}/2021-2026, query-string variants likewise. Intended behaviour, no fix needed.

### [2026-10-14] SESSION_START
- Resumed. main da6ea05 (#57 merged), CI GREEN, prod /fr /ar /sitemap.xml 200, no open PRs. 2026-10-13 GSC canonical audit note uncommitted. Today = planned GSC Page indexing recheck. UNDERSTAND: awaiting user pick.

### [2026-10-14] SESSION_END
- Completed: A) GSC G5 recheck 13 indexed / 28 not (data 10-09; 23 Discovered, 2 Crawled, 3 intended canonical alternates) -> 33/36 by 10-24 at risk, Google-side; B) news: 4-party coalition (PAM, Istiqlal, USFP, PPS) announced 10-12, cabinet appointment reported for today but unconfirmed; C) PR #58 logs, CI GREEN.
- Next: confirm cabinet dahir -> 2021-2026 end date + 14 verdicts batch (one data PR); programme -> R4 within 72 h; GSC recheck ~2026-10-21, decide on G5 target revision if still < 20/36.
- User actions: merge #58; optional `! git stash drop`; 2FA confirm.

### [2026-10-16] SESSION_START
- Resumed. main 35f0f3d (#58 merged), CI GREEN, prod /fr /ar /sitemap.xml 200, no open PRs. UNDERSTAND: news check first (cabinet dahir is the top pending trigger).

### [2026-10-17] SESSION_END
- Completed: cabinet appointed 2026-10-16 (maroc.ma) -> #59 mandate end 2026-10-16 (14 deadlines, MANDATE_START 2026-2031) merged; #60 verdicts partial x4 (allocations ANSS; AMO, protection sociale, eau CdC RA 2024-2025) merged, prod verified (Vercel missed #59 deploy, #60 deploy carried it); #61 GST partial (cg.gov.ma node/12667, local SHA-256, no Wayback) CI GREEN awaiting merge. Tests 283, coverage 99.83%.
- Waiting on data: préscolaire (rentrée 2026), croissance/emploi/activité femmes (HCP 2027), Gini/pauvreté/PISA (yearly review).
- Blocked: amazighe + Awrach (finances.gov.ma unreachable from user network, also in Chrome); retry later.
- Next: merge #61 -> prod check; watch 2026-2031 programme (R4 within 72 h; investiture pending); GSC recheck ~2026-10-21; logs PR for these entries.

### [2026-10-19] SESSION_START
- Resumed. main 5816470 (#61 merged), CI GREEN; prod /fr /ar /sitemap.xml 200, GST "Partiellement réalisé" + cg.gov.ma node/12667 live on /fr/2021-2026/medecine-famille-reseaux-hospitaliers. News: El Mansouri government programme to be presented to both chambers today 2026-10-19 15:00 (Art. 88), followed by debate + confidence vote -> R4 72 h window opens. UNDERSTAND: awaiting user pick.

### [2026-10-19] SESSION_START
- Resumed 19:59 UTC on main 07dfd8b, CI GREEN, no open PRs; logs from earlier today uncommitted. R4 check: programme presented 14:00 UTC; cg.gov.ma node/13050 (news, no PDF); chambredesrepresentants.ma Seance19102026 has only a 1-page communiqué PDF (balagh), not the programme text. R4 clock: 2026-10-22 14:00 UTC. UNDERSTAND: awaiting user pick.

### [2026-10-20] SESSION_START
- Resumed 09:12 UTC on main 07dfd8b, CI GREEN, no open PRs, prod /fr /ar /sitemap.xml 200; 2026-10-19 logs still uncommitted. R4: no programme text yet. UNDERSTAND: awaiting user pick.

### [2026-10-20] SESSION_END (pause; R4 recheck ~18:00 UTC)
- Completed: PR #64 logs (CI 11/11 GREEN, awaiting user merge); R4 prep worksheet .verification/r4-prep-2026-10-20.md (15 flagships approved, deadline 2031-10-16 for all, yearly note on #6 #7 #9); GSC 16 indexed (data 10-12), 2 noindex = /{fr,ar}/2026-2031 intended; G5 date moved to 2026-11-21.
- Next: recheck programme text (cg.gov.ma, chambredesrepresentants.ma/ProgrammeGouv19102026) ~18:00 UTC; on publication -> data/2026-2031-programme branch per worksheet checklist, merged before 2026-10-22 14:00 UTC. GSC recheck ~10-28.
- User actions: merge #64; optional `! git stash drop`.

### [2026-10-21] SESSION_START
- Resumed. origin/main 2742607 (#64 merged), main CI GREEN, no open PRs; 10-20 post-merge logs uncommitted on chore/logs-2026-10-20. Dependabot vite update job failed 10-20 23:39 (updater job, not CI). R4 check: programme text still unpublished (cg.gov.ma newest node 13055 = 20 Oct government council; chambredesrepresentants.ma ProgrammeGouv19102026 = YouTube embed only, no PDF). R4 clock: 2026-10-22 14:00 UTC. UNDERSTAND: awaiting user pick.

### [2026-10-21] SESSION_END (pause; R4 recheck ~18:00 UTC)
- Completed: R4 checks on 4 official sources (no text; Councillors debate today); R4 fallback decision + risk; #65 vite CVE fix (vite ^8.3.4 devDependency) CI GREEN; #66 logs CI GREEN. Tests 283, coverage 99.83%.
- Next: R4 recheck ~18:00 UTC and 2026-10-22 ~08:00 UTC; on publication -> data/2026-2031-programme per worksheet; if none by 2026-10-22 14:00 UTC log R4 missed (clock restarts at publication). GSC recheck ~10-28.
- User actions: merge #65 then #66; optional `! git stash drop`.

### [2026-10-22] SESSION_START
- Resumed 20:17 UTC on main 0f1ef3d (#65 + #66 merged), main CI GREEN, no open PRs; 10-21 post-merge SHIP log uncommitted. R4 clock ended 14:00 UTC today. UNDERSTAND: R4 check first.

### [2026-10-24] SESSION_START
- Resumed on chore/logs-2026-10-22. origin/main 7e3cca9 (#68 next 15.5.28 merged 10-22), main CI GREEN. Open: #67 logs (red on Security scans until rebased on main). Dependabot @vitest/mocker update job failed 10-22 20:45 (updater, not CI). metrics.md 10-22 line reformatted, uncommitted. R4: official programme text unknown since 10-22 20:20 UTC check. UNDERSTAND: awaiting user pick.

### [2026-10-24] SESSION_END
- Completed: R4 official text found (cg.gov.ma node/13059, PG-2026-2031.pdf, published 2026-10-23 11:04 UTC, byte-identical to 10-22 unofficial copy); batch-1 decisions (NEET for #4, 150-200k vocational for #6, 500k/5 yrs for #7, AR original); #69 zod CVE fix; #67 logs; #70 15 commitments 2026-2031 merged + live on prod; v1.2 recording. Tests 283, coverage 99.83%.
- Open: Wayback copy of PG-2026-2031.pdf (Cloudflare blocks archive crawler; options A wait / B other archive + rule change / C retry SPN) -> origin.archiveUrl empty on 15 entries. Batch-2 candidate: p.70 "doubling pupils mastering foundational learnings by 2031" (+ 1M jobs, unemployment 7%, women activity 21.2%, alternates). Targets/indicators for 2026-2031 not set (YAGNI).
- Next: GSC recheck ~2026-10-28 (new 2026-2031 URLs: submit sitemap); 45-day re-verification of 2026-2031 entries by 2026-12-08; Dependabot @vitest/mocker + ip-address dev-only advisories; 2021-2026 V-14 warnings (8) as HCP/CSEFRS data arrives.
- User actions: merge logs PR; delete repo-root PG-2026-2031.pdf (duplicate of .verification copy); optional `! git stash drop` (stale 2026-10-01 stash).

### [2026-10-25] SESSION_START
- Resumed on chore/logs-2026-10-24 (merged as #71, a32b24c). origin/main a32b24c, main CI GREEN, no open PRs. Dependabot @vitest/mocker updater job failed again 10-24 10:41 (updater, not CI). Repo-root PG-2026-2031.pdf untracked, SHA-256 identical to .verification copy. UNDERSTAND: awaiting user pick.

### [2026-10-25] SESSION_END
- Completed: #72 deps (vitest 5.0.5 -> @vitest/mocker fixed, ip-address 10.7.4 override; Dependabot open 0); #73 page-link fix (2026-2031 origin.page = PDF index, +6 on 15; curation guide rule); #74 batch 2 (5 commitments: 1M jobs, unemployment 7%, women activity 21.2%, learnings x2, 26M tourists) live on prod (20 per locale, sitemap 78); v1.3 recording. Tests 283, coverage 99.83%.
- Archive: Wayback SPN fails for cg.gov.ma (HTTP 520 from here, "Job failed" from user browser) -> wait, retry weekly (next ~2026-11-01); archiveUrl empty on 20 entries; V-7 unchanged.
- Next: GSC recheck ~2026-10-28 (resubmit sitemap, 78 URLs); body-parser 1.20.9 override once past pnpm minimumReleaseAge; Wayback retry ~11-01; 45-day re-verification of 2026-2031 entries by 2026-12-08; 2021-2026 V-14 warnings (8) as HCP/CSEFRS data arrives.
- User actions: merge logs PR; delete repo-root PG-2026-2031.pdf (duplicate); optional `! git stash drop`.

### [2026-10-26] SESSION_START
- Resumed. origin/main ed7f7a2 (#75 logs merged), main CI GREEN, no open PRs, Dependabot open 0, prod /fr 200; repo-root PG-2026-2031.pdf gone. Branch chore/logs-2026-10-26. UNDERSTAND: awaiting user pick.

### [2026-10-26] SESSION_END
- Completed: D1 sweep (no new official facts except Awrach); #76 batch 3 (9 commitments: AMO public share 50 %, 35 health workers/10k, préscolaire 2028 [deadline 2028-12-31], class overcrowding, school water/sanitation, slums 2030, housing aid 300k, IR exemption 60k DH, fibre 80 %) live on prod (29 per locale, sitemap 96); #77 Awrach partial (maroc.ma 2023-02-13 + 2023-12-18, Wayback copies pre-existing) live; v1.4 recording. Tests 283, coverage 99.83%.
- Notes: Wayback SPN is blocked by auto-mode permission (outward publish) -> user runs it or allows it; git stash -u fails on OneDrive (tests/unit lock), avoid.
- Next: GSC recheck ~2026-10-28 (resubmit sitemap, 96 URLs); body-parser 1.20.9 override from 2026-10-29; Wayback retry for PG-2026-2031.pdf ~11-01 (archiveUrl empty on 29 entries); 7 V-14 warnings (HCP annual 2026 ~Feb 2027, CSEFRS); 45-day re-verification of 2026-2031 entries by 2026-12-08; batch-4 alternates in worksheet (1 600 primary care, youth housing 100k, school transport 730k, motorways, local integration).
- User actions: merge logs PR.

### [2026-10-27] SESSION_START
- Resumed. origin/main d7806e1 (#78 logs merged), main CI GREEN, no open PRs, Dependabot open 0. Branch chore/logs-2026-10-27. UNDERSTAND: awaiting user pick.

### [2026-10-27] SESSION_END
- Completed: D1 sweep (PLF 2027 docs on finances.gov.ma: REF + Note de présentation, SHA-256 logged); #79 Awrach evidence 224 371 official (~90 %, partial) + préscolaire verdict partial 82,3 % live on prod; #80 batch 4 (CHU x4, 1 600 ESSP, school transport 730k, youth housing 100k, local integration 80 % auto 2031, digital 100k/yr, airports 80M 2030) live (36 per locale, sitemap 110); motorways dropped; v1.5 recording. Tests 283, coverage 99.83 %.
- Archive: no Wayback copy of PLF 2027 Note/REF nor PG-2026-2031.pdf; archiveUrl empty on #79 evidence (2) and 36 2026-2031 entries.
- Next: GSC recheck 2026-10-28 (resubmit sitemap, 110 URLs); body-parser 1.20.9 override from 2026-10-29; Wayback retry ~11-01 (PG-2026-2031 + 2 PLF 2027 PDFs); 6 V-14 warnings (HCP annual 2026 ~Feb 2027: growth, jobs, women activity; Gini/poverty; education ranking); 45-day re-verification of 2026-2031 entries by 2026-12-08.
- User actions: merge logs PR.

### [2026-10-27] SESSION_START (sprint 2)
- main 178de03 (#81 merged), no open PRs. User request: batch 5 (2026-2031). UNDERSTAND: no alternates left; scan PG-2026-2031.pdf for uncovered measurable commitments.

### [2026-10-27] SESSION_END (sprint 2)
- Completed: batch 5 from a scan of 11 unused numeric pages (#82: public procurement 30 % SMEs [governance], youth programme 2M 2027-2031, caesareans ~25 %, direct seeding 1M ha 2030, livestock vaccination 85 %, Jorf Lasfar 90 Mt) live (42 per locale, sitemap 122); v1.6 recording.
- Remaining programme pages with figures are diagnostics or unquantified projects (rail p.115); further batches would need qualitative commitments (governance chapters pp. 10-36) -> decide rule first.
- Next: GSC recheck 2026-10-28 (resubmit sitemap, 122 URLs); body-parser 1.20.9 override from 2026-10-29; Wayback retry ~11-01 (PG-2026-2031 + 2 PLF 2027 PDFs); 6 V-14 warnings; 45-day re-verification of 2026-2031 entries by 2026-12-08.
- User actions: merge logs PR.

### [2026-10-28] SESSION_START
- Resumed. origin/main fecacfa (#83 logs merged), main CI GREEN, no open PRs, Dependabot open 0. Branch chore/logs-2026-10-28. UNDERSTAND: awaiting user pick.

### [2026-10-28] SESSION_END
- Completed: D = F1 GSC (sitemap resubmitted, 122 discovered; indexing 16/31 flat, report last update 10-23; 2 noindex = /fr|/ar/2026-2031 stale from 10-13 crawl, live clean) + F2 sweep (nothing new since 10-27) + logs PR.
- Next: GSC noindex validation started 10-28, recheck ~2026-11-04; body-parser 1.20.9 override from 2026-10-29; Wayback retry ~11-01 (PG-2026-2031 + 2 PLF 2027 PDFs); 6 V-14 warnings; 45-day re-verification of 2026-2031 entries by 2026-12-08; batch 6 qualitative needs a rule decision.
- User actions: merge logs PR; delete repo-root PG-2026-2031.pdf (duplicate, same SHA-256).

### [2026-10-28] SESSION_START (sprint 2)
- main 82051b9 (#85 merged). User request: batch 6 (qualitative commitments, 2026-2031). UNDERSTAND: rule needed before worksheet.

### [2026-10-28] SESSION_END (sprint 2)
- Completed: rule A for qualitative commitments (curation guide 2.8); #86 batch 6 (12: 4 integrity laws, penal code art. 245, interests platform, silence = consent, digital investment window, data-exchange framework, deconcentration decrees 2028, framework law elderly, marriage aid 5 000 DH) live (54 per locale, sitemap 146); GSC noindex validation started (#85); v1.7 recording.
- Notes: #7 silence = consent partly exists in law 55-19 (regulation-listed decisions) -> evidence must separate extension from 55-19 regime. Worksheets in .verification are untracked (local only).
- Next: body-parser 1.20.9 override from 2026-10-29; Wayback retry ~11-01 (PG-2026-2031 + 2 PLF 2027 PDFs); GSC recheck ~11-04 (noindex validation, 146 URLs); 6 V-14 warnings; 45-day re-verification of 2026-2031 entries by 2026-12-08; watch BO for integrity laws.
- User actions: merge logs PR; delete repo-root PG-2026-2031.pdf.

### [2026-10-29] SESSION_START
- Resumed. origin/main 42999cb (#87 logs merged), main CI GREEN (run 40676561673), no open PRs. Branch chore/logs-2026-10-29. body-parser 1.20.9 published 2026-10-22 11:38 UTC -> past 7-day minimumReleaseAge from today 11:38 UTC. Repo-root PG-2026-2031.pdf still untracked. UNDERSTAND: awaiting user pick.

### [2026-10-29] SESSION_END
- Completed: H1 sweep since 10-28 (cg.gov.ma 13063-13067: Russia-Africa summit + Royal Cabinet NWM/Tanger Med 3 communique -> context only; HCP/finances/MEN/maroc.ma nothing new) -> no data edits; coverage gap found: Casablanca port waiting time -50% (p. idx 116) and agri GDP 200-250 bn DH + agri exports 50-60 bn DH 2030 (p. idx 119) not in catalogue; repo-root PG-2026-2031.pdf deleted; stale stash dropped.
- Deferred: H2 body-parser 1.20.9 override (eligible after 2026-10-29 11:38 UTC; add "body-parser@<1.20.9": "^1.20.9" to pnpm.overrides, dev-only via @lhci/cli > express).
- Next: H2 body-parser; batch 7 (Casablanca port -50%, agri GDP, agri exports); Wayback retry ~11-01 (PG-2026-2031 + 2 PLF 2027 PDFs); GSC recheck ~11-04 (noindex validation, 146 URLs); 6 V-14 warnings; 45-day re-verification of 2026-2031 entries by 2026-12-08; watch BO for integrity laws.
- User actions: merge logs PR.

### [2026-10-30] SESSION_START
- Resumed. origin/main baa8c92 (#88 logs merged), main CI GREEN (run 40861716321), no open PRs, Dependabot open 0. Branch chore/logs-2026-10-30. body-parser override not yet applied. Untracked CV .docx files in repo root (not project files). UNDERSTAND: awaiting user pick.

### [2026-10-30] SESSION_END
- Completed: repo-root CV .docx deleted; #89 deps (body-parser 1.20.9, qs 6.16.1; audit 6 -> 4 dev-only); #90 batch 7 (Casablanca port waiting -50 % p.117, agri GDP 200-250 bn DH 2030 + agri exports 50-60 bn DH 2030 p.120) live (57 per locale, sitemap 152); v1.8 recording. Tests 283, coverage 99.83 %.
- Notes: auto mode blocks `gh pr merge` unless the user explicitly asks in-session; PR merges need branch up to date (strict checks) -> `gh pr update-branch` first.
- Next: Wayback retry ~11-01 (PG-2026-2031 + 2 PLF 2027 PDFs); GSC recheck ~11-04 (noindex validation, 152 URLs, resubmit sitemap); 6 V-14 warnings (HCP annual 2026 ~Feb 2027); 45-day re-verification of 2026-2031 entries by 2026-12-08; watch BO for integrity laws; monthly recheck extract-zip/basic-ftp/zod.
- User actions: merge logs PR.

### [2026-11-02] SESSION_START
- Resumed. origin/main 2137fda (#91 logs merged), main CI GREEN (run 41023544301), prod /fr 200, sitemap 152. Dependabot alerts 0. Open: PR #93 (actions bump, all checks green, CLEAN), issue #92 Revue mensuelle 2026-11 (6 V-14 known; 2 Wayback links fetch failed, prescolaire + registre social; 7 cg.gov.ma bot-blocked). Wayback availability API returned 429 today, retry result unknown. Branch chore/logs-2026-11-02. UNDERSTAND: awaiting user pick.

### [2026-11-02] SESSION_END
- Completed: #93 reviewed and merged; sweep since 10-29 (nothing programme-related); re-verification of 57 2026-2031 entries against programme, PLF 2027 and ministry sites; #94 first PLF 2027 evidence (8 in_progress) + lastVerified on 44 entries, live; v1.9 recording. Tests 283, coverage 99.83 %.
- Limits: PLF searched by keywords, not read in full. 13 entries keep old lastVerified (agriculture, energy, employment, transport, industry, digital ministries unread). BO issue contents not opened. finances.gov.ma news unread. Arabic notes in #94 written by Claude, merged before a logged human review.
- Notes: never set a browser User-Agent on curl (auto mode denies it); web.archive.org unreachable locally today; PDF text needs pdftotext -enc UTF-8 and python -X utf8; source citations use "PDF p. N".
- Next: review #94 Arabic notes; recheck 13 partial entries by 2026-12-08; tier B after 45 vs 35 health-staff discrepancy explained; PLF 2027 adoption -> update notes; Wayback retry (3 PDFs, 4 failing links) then close #92; GSC recheck ~11-04 (noindex validation, 152 URLs); 6 V-14 warnings (HCP annual ~Feb 2027); monthly recheck extract-zip/basic-ftp/zod.
- User actions: merge logs PR.

### [2026-11-02] SESSION_END (update)
- Also completed: #96 minimatch alert accepted as dev-only; user reviewed the 8 Arabic notes, 3 fixed in #97. Supersedes "review #94 Arabic notes" in Next; a native reader pass is still advised.
- Open choice: alert #15 stays open unless dismissed by the user.
- User actions: merge logs PR.

### [2026-11-03] SESSION_START
- Resumed. origin/main 06e23dc (#98 logs merged), main CI GREEN (run 41438471572), no open PRs. Open: issue #92 (Revue mensuelle 2026-11), Dependabot alert #15 minimatch (dev-only, accepted, awaiting user dismiss choice). Branch chore/logs-2026-11-03. UNDERSTAND: awaiting user pick.

### [2026-11-03] SESSION_END
- Completed: recheck of 13 partial 2026-2031 entries; 4 read with no new act (transport, industry, energy, digital) -> lastVerified 2026-11-03. No status changes.
- Still partial (9): 5 agriculture (agriculture.gov.ma unreachable via curl and Chrome), 4 employment (emploi.gov.ma renders empty; anapec.ma not on allowlist, latest news April 2026). Due by 2026-12-08; user asked to test the two sites from their browser.
- Notes: mtnra.gov.ma is a dead cPanel page; digital ministry now "Intelligence artificielle, Transformation numérique et Réforme de l'Administration" (mmsp.gov.ma), new minister Ahmed Rahhou.
- Next: retry the 9; GSC recheck 2026-11-04; Wayback retry then close #92; alert #15 decision; PLF 2027 adoption.

### [2026-11-13] SESSION_START
- Resumed. origin/main 86013f8 (#99 merged), main CI GREEN (run 41597678812), no open PRs. Open: issue #92 (Revue mensuelle 2026-11). Branch chore/logs-2026-11-13. 10 days since last session: GSC recheck (due 11-04) and Wayback retry overdue; 9 partial entries due 2026-12-08. UNDERSTAND: awaiting user pick.

### [2026-11-13] SESSION_END
- Completed: sweep since 11-03 (decree 2.26.838 found; BO 7555-7559 contents read, nothing else); Wayback reachable, PG-2026-2031 + PLF note archived with matching hashes; GSC 88 indexed, noindex validation passed, sitemap 152 read 11-11; #100 data (evidence + 65 archive links) and #101 basic-ftp 6.2.6, both CI green, unmerged; #92 commented, left open (Vercel usage box).
- Notes: sgg.gov.ma BO list = DesktopModules/MVC/TableListBO/BO/AjaxMethod with headers ModuleId/TabId (FR 2873/775, AR 3111/847); Arabic edition is ahead of the French one. Wayback id_ responses need curl --compressed. HCP now publishes EMO not ENE (risk logged).
- Next: after #100 merge -> check prod + v1.10 recording; 8 V-13 on 2021-2026 entries (last verified 09-22) need re-verification; PLF 2027 vote 11-13/14 at Chambre des representants -> then Chambre des conseillers, update 8 notes on adoption; decree 2.26.838 BO publication -> new evidence; 9 partial entries (agriculture, employment) by 2026-12-08; EMO vs ENE series rule before Feb 2027; #92 Vercel usage.
- User actions: review and merge #100, #101, logs PR; check Vercel usage.

### [2026-11-14] SESSION_START
- Resumed. origin/main 5b30597 (#102 logs merged, #100 data merged). PR #101 basic-ftp CLOSED unmerged (user: "101 was failed"; fix not on main, Dependabot #16 still applies). Branch chore/logs-2026-11-13 (3 ahead, clean). PLF 2027 vote 11-13/14 Chambre des représentants status unknown. UNDERSTAND: awaiting user pick.

### [2026-11-14] SESSION_END
- Completed: A = prod check after #100 (FR/AR aide-sociale-directe-1000-dirhams 200 with decree 2.26.838 evidence + archive links, sitemap 152) + v1.10 recording. B = PLF 2027 (bill 60.26): Chambre des representants adopted part 1 on 2026-11-14 (179 for / 126 against / 0 abstention; committee 11-12: 23 / 17; 59 of 291 amendments accepted) and, per Hespress only, the whole bill in first reading that evening with the same count. No data change.
- Limits: vote known from press only (Le Matin, Hespress, SNRT); chambredesrepresentants.ma shows the agenda, no result yet. The 59 accepted amendments were not read, so whether they touch the 8 tracked measures is unknown. BO: latest issue still 7559 (2026-11-09), decree 2.26.838 not published.
- Next: official vote communique + adopted text (amendments vs the 8 PLF notes); Chambre des conseillers reading -> second reading -> BO, update 8 notes on final adoption; decree 2.26.838 BO publication; basic-ftp override redo (#101 closed, failure cause not diagnosed); 8 V-13 on 2021-2026; 9 partial entries by 2026-12-08; EMO vs ENE rule; #92 Vercel usage.
- User actions: merge logs PR; check Vercel usage.

### [2026-11-18] SESSION_START
- Resumed from 2026-11-14 SESSION_END. main f25c6a6 (#103 merged), CI green, no open PR. Branch chore/logs-2026-11-18.
- User pick: items 1 (PLF 2027 official vote + adopted text vs 8 notes) and 2 (decree 2.26.838 BO check), then continue.

### [2026-11-18] SESSION_END
- Completed: PLF 2027 adopted 1st reading 2026-11-14 (179/126/0), 287 amendments, 8 notes still accurate; decree 2.26.838 not in BO (newest 7559, 11-09). #104 basic-ftp override + .trivyignore picomatch (exp 2026-12-18) merged. #105 PISA 2025 verdict (education-top-60-mondial not_achieved), 8 V-13 re-verified, oecd.org allowlisted: merged (user had closed it on a stale red run; reopened, green). #106 9 entries re-verified, semis direct in_progress evidence (540 000 ha programmed 2026-2027) merged. Main CI green 9c1e4f8. Tests 283, coverage 99.83 %.
- Open decision: EMO vs ENE rule, options A/B/C in decisions.md (recommended A). HCP T3 2026 footnote: EMO not directly comparable with ENE.
- Next: user pick on EMO vs ENE, then #92 Vercel usage (user action). Wayback retry for agriculture.gov.ma campaign article (520/523) -> archiveUrl on semis direct evidence. picomatch review before 2026-12-18. Dependabot #18 minimatch (moderate, dev-only, fix 11.0.1). PLF 2027: Chambre des conseillers -> 2nd reading -> BO, update 8 notes on final adoption. Decree 2.26.838 BO publication -> evidence. 5 V-14 remain (HCP annual / EMO rule).
- User actions: merge logs PR.

### [2026-11-24] SESSION_START
- Resumed from 2026-11-18. main f0dedf8 (#107 merged). validate: 0 errors, 5 V-14. User picked EMO vs ENE option A.

### [2026-11-24] SESSION_END
- Completed: EMO vs ENE option A decided. PR #109: curation-guide series-break rule; activite-femmes-trente-pourcent not_achieved (19 % 2025 ENE), emploi-million-postes partial (94 000 / 1 M). Source HCP EMO T3 2026 note (footnote checked). validate 0 errors, V-14 5 -> 3. Tests 283, coverage 99.83 %, e2e 58. CI green.
- Next: user merges #109 and logs PR. #92 Vercel usage (user). Wayback retry agriculture.gov.ma article. picomatch review before 2026-12-18. Dependabot #18 minimatch. PLF 2027 final adoption -> 8 notes. Decree 2.26.838 BO. 3 V-14 (croissance, Gini, pauvrete: HCP annual ~Feb 2027).

### [2026-11-26] SESSION_START
- Resumed from 2026-11-24. #109 + #110 merged (main 300699f, CI green run 45368718108). User: "do them all" via authenticated browser (8 open items).

### [2026-11-26] SESSION_END
- Completed: #92 closed (Vercel 1.8 GB / 100 GB). PR #111: minimatch override -> 11.0.9 (Dependabot #18), picomatch CVE ignore removed (GHSA withdrawn 11-18), CI 11/11 green. Tests 283, coverage 99.83 %.
- Blocked: Wayback SPN for agriculture.gov.ma article -> 504 x2 (site does not answer the crawler).
- Waiting: PLF 2027 at Chambre des conseillers (deadline ~12-06); decree 2.26.838 not in BO (AR 7560 11-12, FR 7559-bis); 3 V-14 (HCP annual ~Feb 2027).
- Next: user merges #111 (Dependabot #18 auto-closes). PLF 2027 final vote after ~12-06 -> 8 notes. BO check. Wayback retry or alternate archive. 45-day re-verification of 2026-2031 entries by 12-08.
- Update 2026-11-26: #111 merged, main CI green. archive.today failed too; local PDF + SHA-256 in .sources (d8da2c84...). Next: retry public archive for the agriculture article; Dependabot #18 auto-close check.

### [2026-11-27] SESSION_END
- Completed: Dependabot #18 confirmed fixed (auto-closed 11-26). Wayback retry for agriculture.gov.ma article -> 523 (IA crawler cannot reach origin; site answers 200 locally); local PDF + SHA-256 remains provenance, no more retries. 45-day re-verification: 0 stale today (first expiry 12-17: 43 entries); user picked A = defer to ~12-08 and combine with PLF 2027 final-vote pass. Decree 2.26.838: not in BO 7561 (11-16) or 7562 (11-19).
- Uncommitted: today's .logs entries on chore/logs-2026-11-26 (branch pushed, no PR yet).
- Next (~2026-12-08): PLF 2027 final vote -> 8 notes + Batch 1 re-verification (47 entries due 12-17/18); Batch 2 (10 entries due 12-28 / 01-02). BO check for 2.26.838 (newest read: AR 7562). Commit logs + VERIFY (Coverage n/a, logs only) + PR. 3 V-14 (HCP annual ~Feb 2027).

### [2026-12-02] SESSION_END
- Completed: 11-27 logs committed on chore/logs-2026-12-02 (#112 already merged) -> PR #115. CI red: GHSA-ghv9-86vm-4v8m cross-spawn critical via eslint (dev only). Fix = pnpm override ^7.1.0, blocked by 7-day release-age gate; user picked wait.
- Next (>= 2026-12-05 18:48Z): branch fix/deps-cross-spawn from main, add "cross-spawn@>=7.0.0 <7.1.0": "^7.1.0", pnpm install, audit clean, VERIFY + coverage, PR, CI green, merge, then rebase/re-run #115. No merges before.
- Then (~2026-12-08): PLF 2027 final vote -> 8 notes + Batch 1 re-verification (47 due 12-17/18); Batch 2 (10 due 12-28/01-02). BO check 2.26.838 (newest read AR 7562). 3 V-14 (HCP ~Feb 2027).
- Reminder: Google Calendar event 2026-12-05 19:00 UTC (cross-spawn fix steps in description).

### [2026-12-05 20:30] SESSION_START
- Resumed from 2026-12-02 SESSION_END. Release-age gate for cross-spawn 7.1.0 cleared at 18:48Z. User: continue with cross-spawn fix.

### [2026-12-05] SESSION_END
- Completed: cross-spawn override ^7.1.0 -> PR #116 (CI green, merged 2e6ec06), clears critical GHSA-ghv9. #115 rebased on main (log conflicts kept both sides, chronological), pushed.
- Next (>= 2026-12-05 23:09Z): fix/deps-cross-spawn-7.1.1 from main: override "cross-spawn@>=7.0.0 <7.1.1": "^7.1.1" for high GHSA-w3gc-668g-rf8f; VERIFY + coverage, PR, CI green, merge.
- Then: separate deps PR for @lhci/cli dev chain highs (ws >=8.23.0 / >=7.5.14, zod >=4.6.6 check major, glob; extract-zip unpatched -> watch). Sooner if Trivy turns CI red.
- Then (~2026-12-08): PLF 2027 final vote -> 8 notes + Batch 1 re-verification (47 due 12-17/18); Batch 2 (10 due 12-28/01-02). BO check 2.26.838 (newest read AR 7562). 3 V-14 (HCP ~Feb 2027).

### [2026-12-05 21:15] SESSION_END (addendum)
- #115 closed by user; superseded by #117 (logs, merged 023b090). #116 merged 2e6ec06. main green.
- Uncommitted: .logs/activity.md + this addendum -> include in next logs PR.
- Merged branches fix/deps-cross-spawn, chore/logs-2026-12-02 still exist (local + remote); delete on user OK.
- Next: calendar reminder 2026-12-06 10:00 UTC -> cross-spawn ^7.1.1 (GHSA-w3gc), then @lhci/cli chain PR, then PLF 2027 (~12-08). Full list in SESSION_END above.

### [2026-12-15 10:20] SESSION_END
- Done: PR #118 (cross-spawn ^7.1.1, ws ^7.5.14/^8.23.0, minimatch ^11.0.10), audit 8 -> 4, CI 11/11 green, awaiting user merge. Deleted merged branches fix/deps-cross-spawn, chore/logs-2026-12-02 (local; remote already gone).
- Decided: @lhci/cli -> 0.17.0 in one PR once release-age gate clears (12-16 23:20Z); calendar reminder 2026-12-17 10:00 UTC.
- Issue: local `pnpm build` fails on Windows (React Client Manifest, CommitmentFilters) on main too; CI fine. Suspect OneDrive path. Unfixed.
- Uncommitted: .logs (activity SHIP #118, decisions, this entry) -> include in @lhci PR.
- Next: 1) merge #118 (user) 2) @lhci 0.17.0 PR 3) local build issue (optional) 4) PLF 2027 (overdue from ~12-08).

### [2026-12-15 14:30] SESSION_END (supersedes 10:20 entry)
- Shipped: PR #118 deps (cross-spawn ^7.1.1, ws ^7.5.14/^8.23.0, minimatch ^11.0.10), CI 11/11 green, OPEN awaiting user merge. Merged branches fix/deps-cross-spawn, chore/logs-2026-12-02 deleted.
- @lhci/cli: bump to 0.17.0 after gate clears 12-16 23:20Z (calendar 12-17 10:00 UTC) -> audit 0.
- PLF 2027: Loi de finances 60.26 published BO 7568 bis (2026-12-11, dahir 1.26.95). Decree 2.26.838 published BO 7567 (2026-12-07, 600 DH). Council 12-03: bills 067.26/069.26/070.26 (survivors 100 %, min pension raisable by decree). Worksheet .verification/reverification-2026-12-15.md (local, gitignored).
- UNCOMMITTED in working tree on branch fix/deps-audit-2026-12-15 (do NOT commit there): 41 data files (4 evidence: IR, amazighe, aide-sociale, pension-veuve; lastVerified 2026-12-15 on 41) + .logs (activity, decisions, corrections, issues, sessions). Script: scratchpad plf/apply.cjs (may be cleared).
- Next: 1) user merges #118 2) git stash -u; switch to main, pull; branch chore/data-2026-12-15; stash pop (resolve .logs append conflicts keeping both); re-run validate/test; PR, CI green 3) @lhci 0.17.0 PR (12-17) 4) remaining 10 re-verifications (due 12-28 / 01-02) + 7 partial (industry, transport, digital, energy, investment; V-13 from 12-17) 5) local Windows build issue (optional).

### [2026-12-16 12:40] SESSION_END
- Shipped: #118 deps (merged 08:44Z), #119 PLF 2027 re-verification (41 entries), #120 re-verification Batch 2 (lastVerified 2026-12-16 on 13). All CI green, all merged by user. Local branches + backup stash cleaned.
- Batch 2 worksheet .verification/reverification-2026-12-16.md (local). premiere-experience: minister 12-07, 100 000/yr "أول عقد شغل" — no evidence until decree/launch (user).
- Partial (dates unchanged): aeroports + energies-renouvelables (lastVerified 11-03, V-13 from 12-19; ONDA Cloudflare check, mem.gov.ma down), apprentissage (11-18, V-13 from 01-03; ofppt.ma down).
- UNCOMMITTED on main: .logs (activity SHIP #120, sessions) -> next logs PR.
- Next: 1) @lhci/cli 0.17.0 PR on 12-17 (clears Dependabot #26 glob 7.2.3, dev) 2) retry ONDA / mem.gov.ma / OFPPT before 12-19 3) 8 entries 2021-2026 (V-13) 4) 3 V-14 wait for HCP annual (~Feb 2027) 5) local Windows build issue (optional).

### [2026-12-17 09:00] SESSION_START
- Resumed from SESSION_END 2026-12-16 12:40. User: continue with next steps (lhci 0.17.0 PR first).

### [2026-12-17 11:55] SESSION_END
- Shipped: #122 deps (vite 8.4.2, @lhci/cli 0.17.0, semver override; merged 10:11Z; closes Dependabot #30 critical + #26), #123 data retry pass (energies-renouvelables + aeroports lastVerified 12-17), CI 11/11 green on both. #123 OPEN awaiting merge.
- ONDA Cloudflare check clears on its own after ~1 min (no interaction). mem.gov.ma articles: Pages/CommuniquesDePresse_DD_MM_YYYY.html (list cards have no working links).
- Still down: ofppt.ma (apprentissage, V-13 from 2027-01-03), mtl.gov.ma. Worksheet row "onda.ma" of 12-16 browser pass reconstructed after a sed slip (.verification/ untracked).
- UNCOMMITTED on main after merge: .logs (SHIP #123, this entry) -> next logs PR.
- Next: 1) retry OFPPT before 01-03 2) 8 entries 2021-2026 (V-13) 3) 3 V-14 wait for HCP annual (~Feb 2027) 4) local Windows build issue (optional).
