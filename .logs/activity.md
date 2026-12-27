# Activity Log
<!-- Tracks completed tasks, milestones, and deliverables -->
<!-- Format: ### [YYYY-MM-DD HH:MM] COMPLETED/MILESTONE — Title -->

### [2026-09-18] PLAN — Foundation docs (🔴), awaiting confirmation
- B1 PRD · B2 System Design, Architecture · B3 Security, Database · B4 UX, UI (+ design loop) · B5 Test Strategy, DevOps, Stories · B6 .env.example, commit, GitHub repo, push. Each doc = own approval gate.

### [2026-09-18] COMPLETED — Task 1.1 PRD draft
- docs/prd-wa3d-ma.md v1.0 Draft: 9 user stories, FR-1..12, NFR-1..6, status definitions, 4 open questions. Awaiting user approval (gate).


### [2026-09-21] COMPLETED — PRD v1.1 approved by user

### [2026-09-21] COMPLETED — Task 2.1 System Design draft
- docs/system-design-wa3d-ma.md v1.0 Draft: SSG only, client filter island, build-time embargo flag, committed indicator snapshots, Vercel Hobby + Cloudflare Pages fallback, build-time freshness report. Awaiting approval (gate).

### [2026-09-21] COMPLETED — System Design v1.0 approved by user

### [2026-09-21] COMPLETED — Task 2.2 Architecture draft
- docs/architecture-wa3d-ma.md v1.0 Draft: 10 ADRs, layered lib/ (pure domain + load.ts), single client island, routes table, fitness functions. Awaiting approval (gate).

### [2026-09-21] COMPLETED — Architecture v1.0 approved by user

### [2026-09-21] COMPLETED — Task 3.1 Security Baseline draft
- docs/security-wa3d-ma.md v1.0 Draft: STRIDE, SEC-1..9 (headers, CSP unsafe-inline decision, official-domain allowlist, supply chain, repo settings, noreply email, embargo check). Found ADR-3 flaw: pushed branches are public. Awaiting approval (gate).

### [2026-09-21] COMPLETED — Security Baseline v1.0 approved; ADR-3 amended (local-only data branch)

### [2026-09-21] COMPLETED — Task 3.2 Database Design draft
- docs/database-wa3d-ma.md v1.0 Draft: zod schema (Commitment/Evidence/Source/Indicator), V-1..V-16 rules (V-9 enforces status defs vs deadline), in-memory lookups, schemaVersion migrations. Open: title field, Source.accessed rename, 2021-2026 mandate end date TBC. Awaiting approval (gate).

### [2026-09-21] COMPLETED — Database Design v1.0 approved by user

### [2026-09-21] COMPLETED — Task 4.1 UX Foundation draft
- docs/ux-wa3d-ma.md v1.0 Draft: 3 personas, IA (4-item nav), 5 flows, lo-fi wireframes (list, detail, empty mandate, 404, méthodologie), states, 11 interaction rules (counts not scores, programme order, Western digits in AR, no-JS fallback). Awaiting approval (gate).

### [2026-09-21] COMPLETED — UX Foundation v1.0 approved by user

### [2026-09-21] MILESTONE — Task 4.2 UI draft + design loop round 1 started
- docs/ui-wa3d-ma.md (aesthetic "the public record": ink/paper/sepia, Plex Sans + Source Serif 4 / Plex Arabic + Noto Naskh, ink-only status shapes). Mockups docs/design/mockups (list FR, detail FR/AR), renders shots/r1, brief docs/design/brief.md. 3 fresh-context critics (sonnet) launched.

### [2026-09-21] MILESTONE — Design loop round 1 complete (3/3 FAIL)
- Brief: 4 findings, System: 1, Craft: 9. Accepted 8 fixes (desktop reset, sourced baseline/target, press labelled secondary, cite block open, counts restructured, tick removed, help link demoted, mobile active tag). Rejected: Craft 2 (conflicts neutrality), 3 (not in render), 7-9 (RTL already correct, verified by zoomed crops). Round 2 launched.

### [2026-09-21] MILESTONE — Design loop round 2 complete (Brief PASS, Craft PASS, System FAIL)
- Fixed: AR breadcrumb glyph (bidi-mirrored ‹ → ›), target year, footer gap, desktop facets as ruled list, bar/label proximity; System: cite box off white surface, secondary-link variant documented in UI §3. Rejected again: AR fill/rail claims (verified by crop; System critic pixel-confirmed mirroring correct). Round 3 launched on shots/r3.

### [2026-09-21] COMPLETED — Design loop closed after round 3 (Brief PASS, System PASS, Craft FAIL: false positive + taste)
- Final fixes: status-line flex, per-number source lines, regular-weight mobile filter buttons. Renders shots/final. UI doc §7 logs all rounds, accepted/rejected findings, residual risks (AR copy review, unrendered screens, critics misread RTL on downscaled renders). Awaiting user approval of UI v1.0 + DB v1.1.

### [2026-09-21] COMPLETED — UI Foundation v1.0 + Database v1.1 approved by user

### [2026-09-21] COMPLETED — Task 5.1 Test Strategy draft
- docs/test-strategy-wa3d-ma.md v1.0 Draft: risk table (status/validator/allowlist/embargo = Maximum), pyramid + 80% gate + 100% branches on status/progress/validate, decision tables + V-9 boundaries + Casablanca-timezone "today", property tests, Gherkin for US-1..9, adversarial URL/Unicode table, release gates, e2e:record. Proposes V-17 (bidi/zero-width chars). Awaiting approval (gate).

### [2026-09-21] COMPLETED — Test Strategy v1.0 approved; DB v1.2 (V-17) approved

### [2026-09-21] COMPLETED — Task 5.2 DevOps Foundation draft
- docs/devops-wa3d-ma.md v1.0 Draft: local/preview/prod, 8 CI jobs (quality, catalogue, test, security, e2e+route check, embargo-smoke, lighthouse, real-data-smoke), monthly-review workflow, dependabot, repo hardening checklist, runbooks R1-R5. New env WA3D_DATA_DIR (CI-only). Branch master→main rename needed. Awaiting approval (gate).

### [2026-09-21] COMPLETED — DevOps Foundation v1.0 approved (env values confirmed)

### [2026-09-21] COMPLETED — Task 5.3 Stories draft
- docs/stories-wa3d-ma.md v1.0 Draft: 6 epics, 31 stories (max L; dataset split 4.3a-c), Gherkin per story, 4 sprints (engine ~4d, pages+CI ~4.5d, dataset+launch ~5d, 2026-2031 triggered), traceability FR/NFR/US. Archive realistic go-live early Oct. Awaiting approval (gate), then .env.example + docs commit + push.

### [2026-09-21] MILESTONE — All 10 foundation docs approved (Stories v1.0 approved)

### [2026-09-21] PUSH — Foundation pushed to github.com/rhorba/wa3d-ma (public, main)
- Commits bf328ca (docs: foundation documents) + e92133e (chore: CTS framework, handoff, logs). Branch master→main renamed; repo-local email set to GitHub noreply (SEC-7). Pre-push scan: no personal email/secrets.
- CI status: no workflows yet (arrive with Story 3.1), nothing to monitor.

### [2026-09-21] PLAN — Sprint 1 confirmed by user
- Batches: A (PR1 scaffold, PR2 CI) · B (PR3-5 schema/status/progress) · C (PR6-9 validator) · D (PR10 loader, PR11 CLI + catalogue job, PR12 guide, SHIP). Checkpoint after each batch.

### [2026-09-21] COMPLETED — Story 0.1 scaffold (PR 1)
- Next 15.5.25/React 19.1/next-intl 4/zod 4.6.5/Tailwind 4/Vitest 5/Playwright 1.63, lockfile seeded from da3m-ma (7-day release-age guard blocked prettier 3.9.8). ESLint fitness rules (pure domain imports, react/no-danger, process.env only in lib/env.ts). lib/env.ts validated at next.config load (prerender errors are redacted, so config-time check gives readable failures). Local: lint/types/format OK, 17 tests, coverage 100%, build all static, e2e 6/6. No CI yet (arrives PR 2).

### [2026-09-21] CI — PR #2 run 35636081083 GREEN (4/4 jobs)
### [2026-09-21] CI — main after #2 RED: security job
- Cause: setup-node cache: pnpm in a job that never installs; no cache on main → post-step "Path Validation Error". Fix: drop cache from security job (fix/ci-security-cache).

### [2026-09-21] CI — main after #3 GREEN (4/4). Issue closed.

### [2026-09-21] MILESTONE — Batch A complete (PR #1 scaffold, #2 CI, #3 CI fix)
- Note: python edits on Windows write CRLF; use newline="" from now on (.gitattributes keeps the index LF).

### [2026-09-21] COMPLETED — Story 1.1 schema (PR feature/1.1-schema)
- lib/catalogue/schema.ts (DB v1.2: strict objects, https URLs, NFC text, titles <= 90, baseline.source) + tests/builders.ts (fictional). 34 schema tests. Note: tools turned a \u0301 escape into an invisible literal; test now builds it with String.fromCodePoint (V-17 relevance).

### [2026-09-21] COMPLETED — Story 1.2 status derivation
- lib/catalogue/status.ts: currentStatus (latest entry or not_started), statusCounts (fixed order, zeros kept). Decision table + 2 fast-check properties. 100% threshold on status.ts added to vitest config. Coverage total 100%.

### [2026-09-21] COMPLETED — Story 1.3 progress
- lib/catalogue/progress.ts: ratio baseline→latest→target, both directions, clamped [0,1], null when no post-baseline value (FR-8) or zero distance. 6 examples + 2 properties (bounds, monotonic). 100% threshold added.

### [2026-09-21] CI — PRs #4, #5, #6 and main after each: GREEN

### [2026-09-21] MILESTONE — Batch B complete (schema #4, status #5, progress #6); coverage 100%

### [2026-09-21] COMPLETED — Story 1.4 validator core (V-1..V-6)
- validate.ts (pipeline, issues sorted, hasErrors, todayInCasablanca) + rules/types.ts + rules/structure.ts. 23 tests incl. 23:30 UTC = next day in Casablanca, fuzz 200 runs. 100% thresholds on validate.ts + rules/**. Total 94 tests, 100% coverage.

### [2026-09-21] COMPLETED — Story 1.5 V-7 allowlist + V-17 hidden characters
- rules/sources.ts: dot-boundary host match via WHATWG URL (userinfo/IDN/trailing-dot/look-alike table), archiveUrl only web.archive.org, pointers exempt; V-17 via numeric code-point ranges. data/official-domains.json v0.
- Tooling hazard hit twice: escapes written as \u202A turned into literal invisible chars (in the V-17 regex itself, then in a comment). Fix: numeric ranges + scripts/check-hidden.ts in the fitness gate (reuses firstHiddenCodePoint); verified it fails on a planted U+202E. 119 tests, 100% coverage.

### [2026-09-21] COMPLETED — Story 1.6 V-8, V-9, V-11, V-12
- rules/consistency.ts + MANDATE_START (2021-10-07; 2026-2031 placeholder 2026-09-24). Full V-9 boundary table (14 cases). V-3 test isolated (V-8 correctly flagged builder evidence predating 2026-2031). 147 tests, 100%.

### [2026-09-21] COMPLETED — Story 1.7 V-10 + V-13..V-16
- rules/neutrality.ts (FR accent/case, AR tashkeel/letter variants/proclitics, whole-word + phrases), freshness.ts (daysBetween, staleCommitments), rules/lifecycle.ts (V-13/14/15 warnings, V-16 embargo error incl. invalid files). data/banned-words.json v0 (23 FR, 16 AR). Builders: today 2026-09-30, evidence default achieved; earlier error tests filter warnings. 176 tests, 100%.

### [2026-09-21] CI — PRs #7-#10 and main after each: GREEN

### [2026-09-21] MILESTONE — Batch C complete (validator V-1..V-17: #7 core, #8 security, #9 consistency, #10 neutrality/lifecycle); 176 tests, 100% coverage

### [2026-09-21] COMPLETED — Story 1.8 loader, mandates, fixtures
- lib/catalogue/load.ts (readCatalogue/buildCatalogue/loadCatalogue memo, CatalogueError, programme order, V-1 on unparsable JSON, reference lists always from data/, embargo only for data/), lib/mandates.ts (enabledMandates, defaultMandate ADR-10), server-only (+ vitest stub; CLI must use tsx --conditions=react-server). Fictional fixture: 10 commitments (all themes/statuses/provenances), 2 indicators, 2 intended warnings. Integration: 13 broken-catalogue scenarios generated in temp dirs. 205 tests; total branches 97.6%.

### [2026-09-21] COMPLETED — Story 1.9 catalogue CLI + CI catalogue job
- scripts/catalogue.ts (validate exit 1 on errors; freshness; links HEAD→GET fallback, warnings only), lib/catalogue/report.ts (formatting, markdown summary, sourceLinks, checkLinks with injectable fetch). CI job validates data/ and the fixtures, writes the job summary. 217 tests.

### [2026-09-21] COMPLETED — Story 4.1 curation guide + reference lists v1
- docs/curation-guide.md (10 sections: layout, adding a commitment, statuses table, neutral notes, sources/archives, freshness, PR checks, embargo branch, correction issues, checklist). Lists v1 approved by user; inflected forms added. 218 tests.

### [2026-09-21] MILESTONE — Sprint 1 SHIP
- VERIFY on main 1b533db: lint/types/format/fitness ok, 218 tests, coverage 100% lines / 97.3% branches (>= 80%), catalogue:validate data/ clean, pnpm audit clean, build static, e2e 6/6, CI green.
- Recording (rule 9): not applicable, Sprint 1 has no user-facing pages (first recording at v1.0, Story 4.5).
- Retro: ✅ PR-per-story kept every change CI-gated and reviewable; property + adversarial tests caught real edge cases (V-3/V-8 interplay, AR feminine forms, phrase at end of text). ❌ Tooling silently turned \u escapes into invisible characters (twice) and bash heredocs with apostrophes failed; one red main run from a CI cache setting. 💡 Keep numeric code points + the fitness hidden-char scan; use the Write tool for multi-line files; watch main after every merge (did).

### [2026-09-21] PLAN — Sprint 2 confirmed by user
- A: 2.1 layout, 3.2 CI e2e (moved up) · B: 2.2 list, 2.3 filters · C: 2.4, 2.5 detail · D: 2.6 home/404/méthodologie, 2.7 SEO · E: 3.3 Lighthouse (+NFR-1), 3.4 hardening, 3.5 Vercel (needs vercel login) · SHIP incl. design check + recording v0.2.

### [2026-09-21] COMPLETED — Story 2.1 layout, i18n, tokens, headers
- UI tokens in Tailwind @theme, next/font self-hosted (Plex, Source Serif 4, Plex Arabic, Noto Naskh), SiteHeader (mandate menu, méthodologie, same-page language toggle), SiteFooter (neutrality, correction link, build date in bdi), StatusMark, ExternalLink (secondary variant), lib/format.ts, SEC-1 headers + CSP (no upgrade-insecure-requests: HSTS covers prod, breaks local e2e). No NextIntlClientProvider (JS budget). E2E 14/14; fonts verified by computed style.

### [2026-09-21] COMPLETED — Story 3.2 CI e2e, route check, embargo smoke
- CI jobs: e2e (fixture build, archive on, route-check, Playwright FR/AR desktop+mobile incl. axe) and embargo-smoke (archive off, @embargo specs). scripts/route-check.sh verified both ways. Local: e2e 18/18, embargo 10/10.

### [2026-09-21] CI — PR #16 (3.2) 7/7 jobs GREEN; main GREEN

### [2026-09-21] MILESTONE — Sprint 2 Batch A complete (#15 layout, #16 CI e2e/route/embargo)

### [2026-09-22] CI — main RED after #16 (next/font/google fetch), fixed by #17 self-hosted fonts; main GREEN 7/7 jobs

### [2026-09-22] MILESTONE — Sprint 2 Batch A complete (#15 layout, #16 CI e2e/route/embargo, #17 local fonts)
- Lesson: my local font probe first hit a stale server on :3200 (cleanup failed silently); now verify ports are free after every local server run.

### [2026-09-22] COMPLETED — Story 2.2 list page
- /{locale}/{mandate}: counts (fixed order, equal cells, no score), programme-order rows (theme, title, status mark, mini progress floor %, noData/noTarget, verified date in bdi), pending-mandate state (noindex), theme-grouped no-JS markup flattened by CSS once the island marks it enhanced. lib/list.ts (100%). E2E 36/36 incl. axe on list FR/AR.

### [2026-09-22] COMPLETED — Story 2.3 filters island
- lib/filters.ts (parse/serialize/match/toggle, 100%, round-trip property), lib/catalogue/constants.ts (zod-free vocabularies for browser code), CommitmentFilters (only use client: URL sync via replaceState, rows hidden, aria-live count, zero results + reset, desktop ruled facets, mobile <dialog> sheet, hidden until hydrated). List page JS 105 kB total, island ~1.5 kB (budget 130/15). Fixed desktop grid gap (grid-template-rows: auto 1fr). E2E 48/48.

### [2026-09-22] CI — PR #19 (2.3) and main: GREEN

### [2026-09-22] MILESTONE — Sprint 2 Batch B complete (#18 list, #19 filters)

### [2026-09-22] COMPLETED — Story 2.4 detail page (header, quote, progress)
- /{locale}/{mandate}/{id} static per enabled mandate (dynamicParams=false, wrong mandate → 404): breadcrumb (theme link pre-filters list), title, status + definition link, deadline (passée at build), lastVerified, verbatim quote + provenance (wa3d label + original in details, official/original notes), source opens PDF at #page=N, progress panel metric/no-data/editorial with units. lib/detail.ts 100%. E2E 72/72, axe on 2 detail pages.

### [2026-09-22] COMPLETED — Story 2.5 timeline, citation, correction link
- EvidenceTimeline (newest first, current marker, notes split on blank lines as text, official source + archive, dotted secondary press pointers, empty state), CommitmentActions (Citer open with permalink from NEXT_PUBLIC_SITE_URL, correction.yml issue link prefilled with id/page, public note, back link to pre-filtered list). Fixture fictif-autre carries an escaping test note. E2E 84/84.

### [2026-09-22] CI — PRs #20, #21 and main: GREEN

### [2026-09-22] MILESTONE — Sprint 2 Batch C complete (#20 detail top, #21 timeline/cite/report)

### [2026-09-22] COMPLETED — Story 2.6 home, 404, Méthodologie
- Home = defaultMandate list (canonical → mandate URL) or intro when none (real data today); shared MandateList; passthrough root layout + bilingual root not-found for unknown URLs; localized [locale]/not-found; Méthodologie FR/AR (7 sections, sticky TOC, #statut-* anchors with definitions from PRD §5.3, links to domain list, correction form, git history); fonts moved to app/fonts.ts; @next/next/no-html-link-for-pages off (plain anchors by design). E2E 102/102; intro verified on real (empty) data build.

### [2026-09-22] COMPLETED — Story 2.7 SEO
- lib/seo.ts (alternates fr/ar/x-default, truncate, openGraph helper vs shallow metadata merge, sitemapEntries), app/sitemap.ts (enabled non-empty mandates + details + méthodologie, alternates, lastModified; never home or archive when embargoed), app/robots.ts; metadata on home/list/detail/méthodologie (canonical, hreflang, descriptions status-first, OG). Embargo spec now requires sitemap 200 without 2021-2026. E2E 110/110, embargo 10/10.

### [2026-09-22] CI — PR #23 (2.7) and main: GREEN

### [2026-09-22] MILESTONE — Sprint 2 Batch D complete (#22 home/404/méthodologie, #23 SEO): all pages built

### [2026-09-22] PHASE — Story 3.3 UNDERSTAND (DevOps + Test Architect)
- Scope: lhci on list + detail, FR + AR, mobile, median of 3; perf/a11y >= 0.95; list JS <= 130 KB (user decision 2026-09-21), island <= 15 KB; PRD NFR-1 wording update. No budget is enforced automatically today. No new env vars.

### [2026-09-22] PHASE — Story 3.3 PLAN confirmed (lhci config, bundle-budget script, lighthouse job, docs); EXECUTE
- HANDOFF DevOps -> Tech Lead: implement per plan; island = list-page chunks minus layout chunks.

### [2026-09-22] COMPLETED — Story 3.3 EXECUTE (Tech Lead) -> HANDOFF to Tester/DevOps for VERIFY
- lib/bundle-budget.ts (100%) + scripts/bundle-budget.ts (pnpm budget: list 104.3 KB, island 2.8 KB), lighthouserc.json (4 URLs x 3, median run), CI job lighthouse (artifact 7 d). Docs: PRD NFR-1, architecture, system design, stories, test strategy, devops, UI §2.
- Local lhci (Windows, noisy): FR 0.95-0.97, AR detail 0.95, AR list 0.94; a11y 1.0 everywhere. Before: FR 0.93-0.94, AR 0.88-0.89.
- VERIFY local: lint, types, format, fitness OK; unit+integration 255 passed (100% stmts, 97.2% branches); route check static; E2E 110/110; AR shaping checked by screenshot.

### [2026-09-22] CI — PR #25 run 1 RED: lighthouse list pages perf 0.85-0.86, CLS 0.23-0.26 from web font swap (fonts no longer preloaded); detail pages 0.97-0.98, budget OK. Fix: font-display optional (user choice).

### [2026-09-22] CI — PR #25 run 2: 8/8 GREEN; merged as 968dae8 (user said merge); main 8/8 GREEN

### [2026-09-22] MILESTONE — Story 3.3 shipped (#25)

### [2026-09-22] PHASE — Story 3.4 UNDERSTAND (DevOps + Security Engineer)
- Repo: public; secret scanning + push protection ON; OFF: branch protection, private vuln reporting, dependabot security updates, squash-only, delete-on-merge. Missing: ISSUE_TEMPLATE (correction.yml fields commitment/page used by CommitmentActions), config.yml, SECURITY.md, dependabot.yml, monthly-review.yml. No new env vars.

### [2026-09-22] PHASE — Story 3.4 PLAN confirmed; EXECUTE
- HANDOFF DevOps -> Tech Lead (files) -> DevOps (settings via gh api after merge). Security Engineer reviews SECURITY.md + form notice.

### [2026-09-22] COMPLETED — Story 3.4 files (EXECUTE) -> HANDOFF Tester for VERIFY
- correction.yml (bilingual, public notice first, required commitment/what/source, ids match CommitmentActions), config.yml (no blank issues, Méthodologie + private security links), SECURITY.md, dependabot.yml (npm security-only via limit 0, actions monthly grouped), monthly-review.yml (1st 08:00 UTC + dispatch, one issue per month, updates on re-run). tests/integration/repo-templates.test.ts.
- VERIFY local: actionlint 1.7.7 clean (checksum-verified binary; Docker down), lint/types/format/fitness OK, 259 tests, coverage 100% stmts / 97.2% branches.

### [2026-09-22] CI — PR #26 run 1 RED: Semgrep dependabot-missing-cooldown (2 blocking). Fix: cooldown default-days 7 on both ecosystems.

### [2026-09-22] CI — PR #26 run 2: 8/8 GREEN + dependabot check; merged as ce412f3; main 8/8 GREEN

### [2026-09-22] COMPLETED — Story 3.4 settings (DevOps via gh api)
- Squash-only (title/body), delete-on-merge; private vulnerability reporting ON; Dependabot alerts + security updates ON; label correction.
- Branch protection main: 8 required checks (app 15368), strict, enforce_admins, 0 reviews, linear history, no force-push/deletion. From now on every change to main goes through a PR.
- Smoke: monthly-review dispatched -> issue #28 created; re-run updated #28 (no duplicate); #28 closed as test.

### [2026-09-22] MILESTONE — Story 3.4 shipped (#26)

### [2026-09-22] PHASE — Story 3.5 UNDERSTAND (Deployment + DevOps)
- Vercel CLI 50.32.5 installed; no .vercel link; env vars known (.env.example), no secrets.

### [2026-09-22] COMPLETED — Story 3.5 first deploy (Deployment, via user browser session)
- Vercel project wa3d-ma imported from rhorba/wa3d-ma (Hobby), Next.js preset, env vars SITE_URL / ARCHIVE_ENABLED=false / REPO_URL for Production + Preview. First deploy dpl_5behGwsLFtcvZf77pBPVau53y1gB (6eb0bf2).
- Verified prod: / 308 -> /fr; /fr /ar /fr/methodologie /ar/methodologie 200; home intro FR/AR (no real data yet); /fr/2021-2026 and details 404 (embargo); sitemap = methodologie FR/AR only; robots OK; headers CSP (frame-ancestors none, base-uri none, form-action none), HSTS 2y, nosniff, Referrer-Policy, Permissions-Policy, COOP.
- Found + fixed: /nope 500 on Vercel -> PR #30 (dynamicParams=false on [locale]) merged 0b40ccd, CI 8/8 + Vercel green; prod /nope /en /favicon.ico 404 (bilingual page).
- Settings: Node.js 24.x -> 22.x (matches CI; applies from next deploy); Deployment Protection Standard (previews need Vercel login) confirmed.

### [2026-09-22] MILESTONE — Story 3.5 shipped: production live at https://wa3d-ma.vercel.app (archive dark)

### [2026-09-22] CI — PR #31 (logs) and #32 (dev-dep overrides) 8/8 + Vercel GREEN; main 3c39159 GREEN; production redeployed on Node 22.x, spot-checked (/ 308, /fr /ar 200, archive 404, /nope 404)

### [2026-09-22] COMPLETED — Dependabot alerts (5, all dev-only via @lhci/cli)
- #1-#3 tmp/uuid fixed by pnpm overrides (tmp 0.2.7, uuid 11.1.1; lhci verified). #4-#5 extract-zip dismissed not_used (only runs on puppeteer browser download, never in our lhci job; no patched version) - user choice.

### [2026-09-22] PHASE — Sprint 2 SHIP (Tester + Test Architect + DevOps): full verify, coverage, design check, recording v0.2

### [2026-09-22] COMPLETED — Sprint 2 SHIP verify
- Full verify on main 3c39159 then e0a7173: lint/types/format/fitness/catalogue OK; 262 tests, coverage 100% stmts / 97.22% branches; fixture build static; budget OK; E2E 116/116; embargo 10/10; pnpm audit high = 2 dismissed extract-zip only.
- Design check vs docs/design/mockups/shots/rfinal (list-fr desktop, detail-ar mobile): layout and anatomy match; deltas: fixture data, ↗ outside underline (cosmetic), AR mandate range order (Story 2.8 open question), system fonts on first visit (fixed #33, verified cold on prod AR + FR 4G).
- Recording: .recordings/v0.2-2026-09-22.webm (22 s: home, list, filters theme+status, detail FR, language toggle, detail AR, Méthodologie, 404). pnpm e2e:record added (playwright.record.config.ts, e2e/record, scripts/record.sh). Local next start serves root 404 unstyled; production 404 styled (checked).

### [2026-09-22] MILESTONE — Sprint 2 complete: site in FR + AR live at https://wa3d-ma.vercel.app with the archive dark

### [2026-09-22] CI — Dependabot PR #27 (actions group: checkout v7.0.1, setup-node v7.0.0, pnpm/action-setup v6.1.0, upload-artifact v7.0.1): 8/8 GREEN, all 4 pinned SHAs verified against official tags; branch updated for strict protection.

### [2026-09-22] PHASE — Sprint 3 PLAN confirmed (Batches A-D); EXECUTE Batch A (tooling)

### [2026-09-22] CI — PR #27 re-run after rebase 8/8 GREEN; merged

### [2026-09-22] COMPLETED — Story 4.2 tooling: pnpm fetch:indicators (lib/catalogue/world-bank.ts 100%, scripts/fetch-indicators.ts), curation guide "Indicator values". End-to-end on a scratch dir: SL.UEM.TOTL.ZS 7 values, catalogue 0 errors. Indicator data files come with the pilot on the local data branch.
### [2026-09-22] COMPLETED — real-data-smoke CI job (gap from DevOps §3): e2e/real-data.spec.ts @realdata (homes + every sitemap URL: 200 + axe), pnpm e2e:real-data, job on every PR with the archive on; default suite excludes @realdata (116). Local run on data/ passes.
### [2026-09-22] COMPLETED — Story 4.4 tooling: pnpm catalogue:worksheet (lib/catalogue/worksheet.ts 100% lines / 90% branches), output to git-ignored .verification/; refuses to run with validation errors. Fixture sheet: 9 commitments, 64 checks + sign-off.

### [2026-09-22] COMPLETED — Sprint 3 Batch B: 16 pilot commitments + 2 indicators drafted on LOCAL branch data/2021-2026 (4d3b6f9, no upstream); validate --today 2026-09-24: 0 errors, 14 V-14 (agreed). Worksheet .verification/worksheet-2021-2026-2026-09-24.md (118 checks) opened for the user (Story 4.4). HANDOFF Curator -> User (verification).

### [2026-09-22] COMPLETED — Story 4.4 verification pass by Claude at user request (not independent human verification): 16/16 AR quotes vs page images OK, 28 evidence entries + 8 indicator values re-checked against sources; 1 error fixed (AMO notes claimed "1er décembre 2022", not in the CESE source; c387985). Report .verification/verification-report-2021-2026-2026-09-22.md (git-ignored, embargoed content). Awaiting user written sign-off.

### [2026-09-23] PHASE — Sprint 3 Batch C UNDERSTAND (Deployment + Tester + UI): go-live dry run, nothing pushed
- Data branch rebased on origin/main 972a0e3. validate --today 2026-09-24: 0 errors, 14 V-14 (agreed). Unit/integration 272/273: tests/integration/load.test.ts pinned today=2026-09-21 on the real data/ folder -> would have made the data PR red; fixed locally to use the real date (as the build does).
- Private preview build from a scratchpad copy of data/ (embargo guard untouched): fully static, 32 detail pages, list JS 104.1 KB / island 2.8 KB, e2e:real-data 1/1 (all sitemap URLs 200 + axe). Screenshots of 38 pages x mobile + desktop.

### [2026-09-23] COMPLETED — Story 4.4 second verification pass + sign-off (Claude, on the user's written instruction; not independent human verification)
- Worksheet regenerated = identical; programme SHA-256 identical; 16/16 AR quotes vs page images; 21/21 sources 200, 35/35 cited figures found verbatim, 6 cg.gov.ma dates + BO 7147 bis confirmed.
- Wayback: 15/21 sources now archived, each snapshot opened and content-checked; 28 archiveUrl entries added (data branch, local). 6 remain in .sources/archive-todo.txt.
- §4 choices accepted as drafted (details in the git-ignored report). Report §6-7 + worksheet 119/119 ticked and signed "Claude on instruction of rhorba, 2026-09-23".
- The scanned law PDF (no text layer) re-read in the browser: the 3 evidence entries citing it confirmed; report §6 updated.

### [2026-09-23] COMPLETED — Batch C fix/ar-bidi-display (Frontend Dev -> HANDOFF Tester)
- Mandate range: messages nav.mandate / list.eyebrow / list.heading / cite.text mark values with <ltr>; t.rich renders <bdi dir="ltr">, t.markup strips it for the <title> (components/ui/ltr.tsx). FR guillemets: frenchSpacing/withFrenchSpacing applied in buildCatalogue after validation (files unchanged) + FR messages use  . Source names in <bdi>. Real-data test uses the real date.
- VERIFY local: lint/types OK, 275 unit/integration, fixture build, budget 104.1 KB / 2.8 KB, E2E 120/120 (+4). After-screenshots on a private data copy: AR mandate reads 2021-2026 in header, eyebrow, H1, breadcrumb.
### [2026-09-23] CI — PR #39 run 1: 9/9 + Vercel GREEN; squash-merged as 4145647 (user authorized). main 9/9 GREEN.
### [2026-09-23] COMPLETED — Production check after #39 (Deployment): Vercel deploy success; / 308, /fr /ar /methodologie 200; archive list/detail 404 and absent from sitemap (embargo holds); /nope 404; HSTS + CSP present; FR méthodologie serves « score ».

- [2026-09-24] UNDERSTAND (R1 go-live): R1 step 1 passes locally: catalogue:validate 0 errors / 14 V-14 (agreed), unit+integration 275/275, coverage 99.82% lines. 6 sources still without Wayback copy.
- [2026-09-24] PLAN confirmed: push data branch -> PR -> CI green -> user sets flag + signs off -> squash-merge -> prod checks -> v1.0 recording + logs PR -> Search Console (user).
- [2026-09-24] HANDOFF Orchestrator -> DevOps/Deployment: context R1 go-live, dataset verified locally; need push + PR + CI monitoring; constraint: no merge before user flag + sign-off.
- [2026-09-24] Pushed data/2021-2026 (4799db6), PR opened. CI monitoring started.
- [2026-09-24] CI PR #41: GREEN (all 9 CI jobs incl. real-data-smoke + Vercel preview). Waiting on user: flag in Vercel Production + sign-off in PR.
- [2026-09-24] R1 step 3: dataset sign-off comment on PR #41 (Claude on user instruction; data/ identical to 2026-09-23 signed version). R1 step 4: Vercel NEXT_PUBLIC_ARCHIVE_ENABLED recreated as Config, Production only, value true (old Secret-type var deleted: Vercel refuses Secret type for NEXT_PUBLIC_). Preview unset -> embargoed. No redeploy triggered.
- [2026-09-24] R1 step 5: PR #41 squash-merged (1e66bdc). CI main GREEN (run 35990058107), Vercel prod success. Prod checks: /fr/2021-2026, /ar/2021-2026, /sitemap.xml, /fr, /ar all 200; 16 detail links on FR list; sitemap has 32 archive detail URLs; AR detail page renders real data (status, baseline/latest/target, sources, archive links). ARCHIVE LIVE.
- [2026-09-24] Rule 9: v1.0 recording .recordings/v1.0-2026-09-24.webm (R5 fixture build, archive on, 1.5 MB).
- [2026-09-24] Search Console: URL-prefix property https://wa3d-ma.vercel.app/ added; HTML-file verification (public/googleb5242999b23fa791.html, excluded from prettier). Verify + sitemap submit after this PR deploys.
- [2026-09-24] CI PR #42 (recording + Search Console file + logs): GREEN. Merge blocked by auto-mode permission (merge without review): waiting for user.
- [2026-09-24] Wayback retry: 4 of 6 now archived (HCP a3816, a4059, a3890; maroc.ma dessalement), each snapshot opened and cited figure found. PR #43 (data/archive-links-4). Still missing: 2 cg.gov.ma (save endpoint 500).
- [2026-09-24] PR #42 merged by user (11:25Z); verification file live. Search Console: https://wa3d-ma.vercel.app/ ownership verified (HTML file). R1 step 6: sitemap.xml submitted; initial status "Couldn't fetch" (new property; sitemap checked: 200 application/xml, 36 URLs on host, robots Allow + Sitemap line). Recheck in 24-48 h. R1 COMPLETE.
- [2026-09-24] CI PR #43 (4 archive links) GREEN after update-branch. Waiting for user merge.
- [2026-09-24] PR #43 merged by user (11:34Z). main CI GREEN; prod shows new archive link (croissance-quatre-pourcent). VERIFY/SHIP: validate 0 errors, 275/275, CI green on #41 #42 #43 + main.

### [2026-09-26] PLAN (approved)
- 1 Wayback retry 2 cg.gov.ma URLs; 2 Search Console sitemap + Pages (G5); 3 correction form prefill check (no submit); 4 log, logs PR, push, CI.

### [2026-09-26] EXECUTE: post-launch checks
- Wayback retry (2 cg.gov.ma URLs): Save Page Now 520, origin 200, still no snapshot. Unchanged: 19/21 archived.
- Search Console: /sitemap.xml status Success, last read 2026-09-26, 36 pages discovered (the 2026-09-24 "Couldn't fetch" is resolved; no resubmit).
- Search Console Page indexing: "Processing data" (property 2 days old), no G5 baseline yet.
- Correction form: live link on /fr/2021-2026/generalisation-amo (FR + AR hrefs checked) opens correction.yml with title, commitment, page prefilled and label correction. Not submitted. Closes the pending user manual check.

### [2026-09-26] VERIFY
- No code/data change. npm test: 23 files, 275 tests pass; coverage 99.82 stmts / 96.78 branch / 100 funcs / 100 lines. Security: logs-only diff, no secrets.

### [2026-09-26] MILESTONE
- Post-launch checks done. Logs PR chore/logs-2026-09-26.
- [2026-09-26] CI check PR #45: GREEN (all checks incl. real-data-smoke).

### [2026-10-02] CHECKS — post-launch (2026-10-01 TODO, UNDERSTAND)
- main 35eae52 CI GREEN; prod /fr /ar /sitemap.xml /fr/2021-2026 /ar/2021-2026 all 200. No open PRs.
- Wayback: 2 cg.gov.ma URLs, save 520 again (3rd attempt), origin 200 locally. Still 19/21.
- Monthly review issue #47 (2026-10-01): 0 stale; 14 commitments past deadline still in_progress; 7 cg.gov.ma links 403 from GitHub runner (200 from a residential IP: bot/datacenter block, not dead links).
- News: 2026-09-29 the King appointed Fatima Ezzahra El Mansouri (PAM) head of government after the 2026-09-23 elections. The cabinet and the 2026-2031 programme are not published yet, so R4 is not triggered.
- GSC Page indexing NOT checked: Chrome extension not connected. Carried over.

### [2026-10-02] PLAN — fix/links-blocked-official: linksToMarkdown in lib/catalogue/report.ts (401/403/429 on official domains -> "bloqué" list, not "injoignable"), CLI uses it, unit tests, verify (lint/typecheck/coverage/live run), PR + CI green, close #47 with note. GSC carried over (Chrome not connected).

### [2026-10-02] EXECUTE — linksToMarkdown (report.ts) + CLI wiring + 5 unit tests (blocked vs broken, 401/429, network error, all-OK). Branch fix/links-blocked-official. HANDOFF Backend -> Tester: verify lint/typecheck/coverage/live run.

### [2026-10-02] VERIFY — lint 0, typecheck 0, unit+integration 280/280 (23 files), coverage 99.83% stmts / 100% lines (report.ts 100% lines), live catalogue:links from a residential IP: 40 checked, 0 injoignable, 0 bloqué. Security: no new input surface, output is validated data URLs only.

### [2026-10-02] CI — #48 c476237: 11/11 checks GREEN (281 tests, post-switch tz test ran on runner), mergeState CLEAN. Earlier run on 3ef284c RED (tz test), fixed. Waiting for user merge. (Entry left uncommitted: goes in the next logs PR.)

### [2026-10-02] FOLLOW-UP (user merged #48 as 89fe319, asked Claude to do the remaining user actions)
- Local Node 22.23.1 -> 22.23.3 (official MSI from nodejs.org, SHA-256 verified against SHASUMS256.txt): tz 2026c; validate.test.ts 24/24 locally incl. the post-switch case.
- Vercel Usage (last 30 days, Hobby): Fast Data Transfer 1.74 GB, origin 48.65 MB, 45K CDN requests. Far below the 70 GB SDR-5 threshold.
- GSC (Chrome reconnected): Sitemaps /sitemap.xml Success, 36 discovered, last read 2026-09-30. Page indexing still "Processing data". G5 baseline still pending.
- git stash drop: blocked by the auto-mode classifier twice; left to the user.

### [2026-10-02] CI — main ee947d9 (#49) CI GREEN, Vercel production deploy success, prod /fr /ar /sitemap.xml 200.

### [2026-10-04] CI — main ee947d9 still GREEN; prod 200 x3.

### [2026-10-04] PLAN — (1) GSC Page indexing counts -> metrics.md; (2) Wayback SPN retry for .sources/archive-todo.txt URLs; (3) web check cabinet dahir + 2026-2031 programme. Read-only; log results; commit logs via PR.

### [2026-10-04] CHECKS — Wayback SPN retry cg.gov.ma x2: origin 200, save 520 again (4th failure since 2026-09-24), still 19/21. Cabinet: not formed; PAM national council (2026-10-03) mandated El Mansouri to negotiate the coalition; 2026-2031 programme not published. GSC: see metrics.md 2026-10-04.

### [2026-10-04] PLAN — fix/home-hreflang: (1) app/[locale]/page.tsx metadata = alternates(locale, "/"+mandate) when a mandate exists; (2) e2e/pages.spec.ts home test asserts hreflang fr/ar/x-default -> mandate URLs; (3) ADR-10 note in docs/architecture; (4) lint, unit+coverage, e2e; PR, CI green, user merges; (5) after deploy: GSC Request indexing on /fr/2021-2026 and /ar/2021-2026 (needs user OK). Wayback: capture node/10717 + SHA-256 to .sources (gitignored), hashes logged; logs PR.

### [2026-10-04] DONE — Wayback provenance: programme PDF re-fetched 2026-10-04, SHA-256 9401e0c0359f5f786f43540ad9e23909411bcab0eff2502601e967dcbc143280 (identical to 2026-09-22). node/10717 saved 2026-10-04 (HTTP 200, 68,685 B, title matches Awrach 250,000 jobs), SHA-256 d718038a3f08798f3e0ff0c709b21fbee94f160ad826fe5ca507cf9382fd472a. .sources/archive-todo.txt updated (local, gitignored). Archive retries closed.

### [2026-10-04] EXECUTE+VERIFY — #50 fix/home-hreflang: lint+tsc OK; unit+integration 281/281, coverage 99.83% stmts / 96.87% branches / 100% lines; fixture build + e2e 120/120 (first run hit a stale build, rebuilt with CI env). Security: metadata-only change, no new input/deps.

### [2026-10-04] CI — PR #50 all 11 checks GREEN (incl. e2e, real-data smoke, Lighthouse, security). Awaiting user merge.

### [2026-10-04] CI — main ea040ac (#50 merged) CI GREEN; prod /fr and /ar: canonical + hreflang fr/ar/x-default -> /{locale}/2021-2026; /fr /ar /sitemap.xml 200.

### [2026-10-04] BLOCKED — GSC Request indexing /fr/2021-2026: "Quota Exceeded" (daily quota). Not retried; /ar/2021-2026 not attempted. Retry next session (user approved both requests 2026-10-04).

### [2026-10-04] SHIP — #50 merged (ea040ac), main CI GREEN, prod verified. No version recording: metadata-only change, no user-facing flow changed (rule 9 n/a). Logs PR pushed (this entry).

### [2026-10-05] UNDERSTAND/BRAINSTORM/PLAN — user picked items 1+2 (no-code checks). Single option (checks only); plan = news check + GSC inspection; no code, no gate decision beyond pick.

### [2026-10-05] EXECUTE — (2) Cabinet not formed: PAM council 2026-10-03 excluded RNI and mandated El Mansouri; Istiqlal mandated Baraka; formal negotiations "this week"; parliament opening 2026-10-09; dahir appointing El Mansouri published in BO 2026-10-02. 2026-2031 programme not published (presented after cabinet). Source: le360 live (fr.le360.ma). (1) GSC: both mandate list pages indexed, Request indexing for them no longer needed; 3/4 sampled commitment pages unknown to Google -> see metrics.

### [2026-10-06] UNDERSTAND/BRAINSTORM/PLAN — user picked 1+2+3: (2) news + GSC checks, then (1) commit 2026-10-05/06 logs in one PR, then (3) favicon/brand (separate feature branch; UX/UI brainstorm gate before any code). Order: checks first so the logs PR carries their results.

### [2026-10-06] EXECUTE — (2) news: cabinet not formed. El Mansouri favours PAM + Koutla (Istiqlal, USFP, PPS; ~207 seats), RNI sidelined but candidate; PPS central committee 2026-10-06; parliament opening 2026-10-09. 2026-2031 programme not published. Sources: ledesk.ma 2026-10-03, fr.le360.ma, moroccoworldnews.com 2026-10. GSC: Page indexing still processing; activite-femmes-trente-pourcent still "URL is unknown to Google"; Request indexing -> "Quota Exceeded" on the FIRST request of the day (2nd time, cf. 2026-10-04). Not retried; other 2 pages not attempted.

### [2026-10-06] VERIFY/SHIP — logs-only change (no code; tests/coverage/security n/a). Pushed chore/logs-2026-10-05 + PR.

### [2026-10-06] HANDOFF — Orchestrator → UI Designer. Context: no favicon/app icon/OG image exists (public/ has only fonts + GSC file). Need: brand mark options within docs/ui-wa3d-ma.md tokens (paper/ink/sepia, Naskh/Source Serif) and out-of-bounds (no illustrations, no party logos, no colour-coded status). Constraints: YAGNI, static assets via Next file conventions, NFR-1 perf budget.
### [2026-10-06] BRAINSTORM — favicon/brand: A) monogram favicon set only; B) A + static per-locale default OG image; C) B + dynamic per-commitment OG images + manifest. Awaiting user pick.

### [2026-10-06] PLAN — branch feature/brand-assets. B1: scripts/make-brand-assets (fontTools outline of "و" -> app/icon.svg; Playwright renders apple-icon.png 180, favicon.ico 32, public/og/{fr,ar}.png 1200x630 with the site's own subset fonts). B2: openGraph() adds the locale image, layout twitter summary_large_image, unit tests. B3: lint/typecheck/tests/coverage/e2e, security check, PR + CI. Awaiting user go.

### [2026-10-06] CI_CHECK — PR #52 RED (Security scans: Trivy source-map-js CVE-2026-93749). All other jobs green. Blocker presented to user.

### [2026-10-06] EXECUTE — B1 done on feature/brand-assets: scripts/make-icon-svg.py (fontTools outline of "و", Naskh wordmark subset) -> app/icon.svg 921 B; scripts/make-brand-assets.mjs (Playwright, site subset fonts) -> app/apple-icon.png 180 (3.8 KB), app/favicon.ico 32 (0.9 KB), public/og/fr.png 55 KB + ar.png 43 KB. Fix during render: unquoted family "Serif" resolved to the generic keyword -> renamed SourceSerif. Awaiting user review of the images.

### [2026-10-06] EXECUTE — B2 done: lib/seo.ts ogImage(locale) (alt = localized metadata.title) added to every openGraph(); layout twitter card summary_large_image; unit tests (283) + e2e brand-asset checks (og:image, twitter:card, icon links, 5 assets served with types). e2e pages.spec "/favicon.ico is a 404" example swapped to "/favicon.png" (the file now exists; intent unchanged). docs/ui-wa3d-ma.md §3 brand row.
### [2026-10-06] VERIFY — lint, typecheck, format, fitness OK; unit+integration 283/283, coverage 99.83% stmts / 96.87% branches / 100% lines; fixture build route-check all static; e2e 122/122. Security: no dependency change (package.json/lockfile untouched), static assets only, script escapes HTML; pnpm audit --audit-level=critical passes (5 high/1 moderate pre-existing on main, incl. source-map-js tracked separately).
### [2026-10-06] SHIP — feature/brand-assets pushed (0fdb4f9), PR #53 opened; CI watch running. Merge order: source-map-js fix PR (after 2026-10-07 14:08 UTC) -> #52 -> #53. Rule 9 recording: n/a per plan (headless video cannot show the tab icon; PR shows the card PNGs).

### [2026-10-06] CI_CHECK — PR #53: all jobs green except Security scans (Semgrep 0 findings; Trivy only source-map-js CVE-2026-93749, same as main). Gitleaks + pnpm audit steps skipped after the Trivy failure; local Gitleaks not run (Docker Desktop off) -> they run on the rebase after the CVE fix. Vercel preview deployed.

### [2026-10-07] UNDERSTAND/BRAINSTORM/PLAN — user picked 1+2+3: news check, GSC (1 Request indexing + G5 counts), prep fix/source-map-js-cve (update itself waits for 14:08 UTC release-age). No-code checks + branch prep; single option.

### [2026-10-07] EXECUTE — (1) news: cabinet not formed (as of 2026-10-06: El Mansouri negotiating with Koutla parties Istiqlal/PPS/USFP; leaner government <= 22 portfolios by poles planned). 2026-2031 programme not published. Sources: atalayar.com 2026-10-06, fr.le360.ma. (2) GSC: see metrics.md 2026-10-07; Request indexing /fr/2021-2026/activite-femmes-trente-pourcent (still "URL is unknown to Google") -> "Quota Exceeded" on the first request of the day (3rd time). Not retried. (3) Branch fix/source-map-js-cve created at origin/main 24d0fc9 (not checked out). All dependents (postcss 8.5.28, @tailwindcss/node 4.3.3, magicast 0.5.5) declare ^1.2.1, so `pnpm update source-map-js` resolves 1.2.2 without overrides once the release-age clears at 14:08 UTC.

### [2026-10-07] EXECUTE — fix/dependency-cves (renamed from fix/source-map-js-cve): override "sharp@<0.35.5": "^0.35.5" (existing CVE-override pattern). `pnpm update sharp` re-resolved rolldown 1.2.8->1.2.11 (unrelated drift) so it was reverted; override diff = sharp + @img/* only. basic-ftp not bumped: get-uri 6.0.5 pins ^5, no 5.x fix (6.x = major jump, dev-only via @lhci) -> stays in risks.

### [2026-10-07] VERIFY — fix/dependency-cves (sharp only so far): lint, typecheck, format, fitness OK; unit+integration 281/281, coverage 99.83% stmts / 96.87% branches / 100% lines; fixture build, route-check all static; e2e 120/120 (--workers=2; first default-worker run had 1 fail + 5 flaky on mobile-chromium from local CPU load, sharp unused at runtime). pnpm audit 7 -> 6 (sharp gone). Committed locally, NOT pushed (avoid red CI until source-map-js 1.2.2 clears at 14:08 UTC).

### [2026-10-08] PLAN — fix/dependency-cves (user picked option 1): audit had 8 advisories (next <15.5.27 x2 moderate published since 10-07). Add "source-map-js@<1.2.2": "^1.2.2" override + next / eslint-config-next 15.5.25 -> 15.5.27 (patch). Log braces + sprintf-js (no fix, dev-only) as risks.

### [2026-10-08] EXECUTE — lock diff limited to next, @next/*, eslint-config-next, next-intl peer string, source-map-js 1.2.1->1.2.2. pnpm audit 8 -> 5 (remaining: extract-zip x2, basic-ftp, braces, sprintf-js; all dev-only, no in-range fix).

### [2026-10-08] VERIFY — lint, typecheck, format, fitness OK; unit+integration 281/281, coverage 99.83% stmts / 96.87% branches / 100% lines; fixture build (Next 15.5.27, routes static/SSG), e2e 120/120 (--workers=2). Security: dependency-only change, no new input surface.

### [2026-10-08] CI — PR #54 all 11 checks GREEN (e2e, real-data smoke, Lighthouse, security). Awaiting user merge.

### [2026-10-08] CI — PR #54 re-run (logs commit f576066) 11/11 GREEN. Red runs seen by user = #53 + chore/logs-2026-10-05 from 2026-10-06: Trivy HIGH source-map-js 1.2.1 (CVE-2026-93749), fixed by #54; rebase both after merge.

### [2026-10-08] SHIP — #54 merged (ebb8753). chore/logs-2026-10-05: merged main (append-only logs resolved as base + branch 10-05..10-07 + main 10-07..10-08, no dups; no force-push). feature/brand-assets: main merged (no file overlap), rerun tests, push; CI watch on both + main.

### [2026-10-08] CI — #55 merged (abf6137) main GREEN. #53 BEHIND after #55 -> merged main (logs only), 11/11 GREEN, CLEAN.

### [2026-10-08] SHIP — #53 merged (dbed78c), main CI GREEN, Vercel production deploy success. Prod: /fr /ar /sitemap.xml /icon.svg /favicon.ico /apple-icon.png /og/fr.png /og/ar.png 200 with correct content types; og/fr.png, og/ar.png, favicon.ico SHA-256 match repo; og:image (1200x630, localized alt) + icon/apple-touch-icon links present on /fr/2021-2026 and /ar/2021-2026.

### [2026-10-08] RECORDING — rule 9: .recordings/v1.1-2026-10-08.webm (1.8 MB, fixture build Next 15.5.27, archive on; critical journeys 1/1 pass). v1.1 = brand assets (user-facing) + CVE fixes.

### [2026-10-10] CHECK — news triggers
- Cabinet: NOT formed. El Mansouri still in coalition talks (PAM + Koutla: Istiqlal, PPS, USFP; UC/MP possible; RNI unresolved). No appointment date announced as of 2026-10-09 (Morocco World News, Atalayar 2026-10-06). Agence Ecofin "0910-92223" page returned 403; other results show it as the 2021 Akhannouch list, so it does not count.
- 2026-2031 programme: NOT published (no government yet). Precedent: 2021 programme presented 3 days after cabinet (2021-10-07 -> 10-11). R4 72 h clock not started.
- No data change. 2026-09-23 placeholder end date kept.

### [2026-10-14] News check
- Coalition announced 2026-10-12: PAM + Istiqlal + USFP + PPS, 207/395 seats, RNI out. No minister list yet. Alyaoum24 reports royal audience to appoint the cabinet expected today 2026-10-14 (unconfirmed officially). 2026-2031 programme not published (due before investiture vote).
- Action: no data change today. Next check: confirm dahir -> 2021-2026 end date + 14 verdicts batch; programme -> R4 within 72 h.
- Sources: apanews.net, oeildafrique.com 2026-10-13, fr.alyaoum24.com/gouvernement/64519.html, moroccoworldnews.com 2026/10/341786.

### [2026-10-14] SHIP
- Logs PR from chore/logs-2026-10-14 (GSC canonical audit 10-13, G5 recheck, news check). Push logged; CI to monitor.
- CI check PR #58: GREEN (all 11 checks). Dependabot #8 = sprintf-js <=1.1.3, dev-only, no patch -> already in risks (monthly recheck).

### [2026-10-16] PLAN — Batch 1 (end-date PR, fix/mandate-end-2026-10-16): (1) official source URL for 2026-10-16 appointment (maroc.ma / cg.gov.ma; not indexed yet, retry at EXECUTE); (2) 14 data/promises/2021-2026 deadlines 2026-09-23 -> 2026-10-16, lastVerified untouched; (3) MANDATE_START 2026-2031 2026-09-24 -> 2026-10-16 + comment (lib/catalogue/schema.ts); (4) docs: curation-guide §31, database §3 mandate table; real-data tests touching these dates; (5) verify lint/types/tests/coverage/build/e2e/fitness + security note; PR, CI, merge, prod check. Batch 2 (verdicts): worksheet .verification/worksheet-2021-2026-verdicts-2026-10-XX.md, per commitment: full-period official data? -> settle (partial/not_achieved/achieved, evidence dated >= 2026-10-16) else leave V-14; user sign-off; one data PR. Awaiting user confirmation.

### [2026-10-16] HANDOFF — Orchestrator -> DBA + Backend Dev
- Context: cabinet appointed 2026-10-16; plan Batch 1 approved by user.
- Need: 14 deadlines 2026-09-23 -> 2026-10-16, MANDATE_START 2026-2031 -> 2026-10-16, docs mandate table + curation guide.
- Constraints: data-only semantics, keep lastVerified, V-1..V-17 must pass; official source URL in logs/docs only.

### [2026-10-16] EXECUTE — fix/mandate-end-2026-10-16: official source https://www.maroc.ma/fr/actualites/sm-le-roi-preside-la-ceremonie-de-nomination-des-membres-du-nouveau-gouvernement (ceremony 2026-10-16, Palais Royal Rabat). 14 deadlines 2026-09-23 -> 2026-10-16 (lastVerified unchanged); MANDATE_START 2026-2031 2026-09-24 -> 2026-10-16; docs database §3 mandate table + curation-guide §7 updated with source.

### [2026-10-16] VERIFY — lint, typecheck, format, fitness OK; unit+integration 283/283, coverage 99.83% stmts / 96.87% branches / 100% lines; catalogue:validate 0 errors, warnings 14 -> 1 (amazighe 2025-12-31, real; the 13 return from 2026-10-17 as intended); real-data build + e2e:real-data 1/1, FR/AR detail shows 16/10/2026; fixture build, route-check all static, e2e 122/122 (--workers=2). Security: data/doc/constant change only, no new input surface or dependency.

### [2026-10-16] SHIP — PR #59 pushed (cd8814a). CI check: all 11 GREEN. Awaiting user merge (auto mode blocks gh pr merge); then prod check deadline 16/10/2026.

### [2026-10-16] SHIP — #59 merged (c5b899d); main CI in progress, prod deploy pending (prod still 23/09 at 22:12 UTC) -> recheck.

### [2026-10-16] EXECUTE — Batch 2 started on feature/verdicts-2021-2026: research per overdue commitment (13 in_progress at 2026-10-16 + amazighe 2025-12-31; RSU already achieved; madkhoul deadline 2026-12-31 not due).

### [2026-10-16] EXECUTE — Batch 2 worksheet draft .verification/worksheet-2021-2026-verdicts-2026-10-16.md: official sources in hand for allocations (ANSS barème), AMO + protection sociale + eau (Cour des comptes RA 2024-2025, p.32/p.58); sources still to find for GST/médecine de famille, amazighe LF 2025, Awrach final tally; HCP-measured items wait for 2026 data (2027). 5 editorial questions Q1-Q5 for user.

### [2026-10-16] EXECUTE — Batch 2: 4 partial entries added (allocations: ANSS typologies-d-aides, archived 20261016222121; AMO, protection sociale, eau: CdC RA 2024-2025, archived 20261016222140), lastVerified 2026-10-16. catalogue:validate 0 errors / 1 warning (amazighe); tests 283/283, coverage 99.83%. Sources for GST (CG 2025-12-11), amazighe (LF/execution reports), Awrach (final tally) not found on official domains -> worksheet leads.

### [2026-10-17] VERIFY — feature/verdicts-2021-2026: lint, typecheck, format, fitness OK; tests 283/283, coverage 99.83%; catalogue:validate 0 errors; real-data build + e2e:real-data 1/1; FR/AR detail pages render Partiellement réalisé / منجز جزئيا. Security: data-only, official sources on V-7 allowlist, archived.

### [2026-10-17] SHIP — PR #60 pushed (ff24e56). CI check: all 11 GREEN. Awaiting user merge; then verify prod deploy (also carries #59) shows 16/10/2026 + Partiellement réalisé.

### [2026-10-17] SHIP — #60 merged (45384e9); Vercel prod deploy success (also carries #59). Prod verified: deadline 16/10/2026 FR/AR, generalisation-amo Partiellement réalisé / منجز جزئيا. Issue from 2026-10-16 (missed deploy) resolved by this deploy.

### [2026-10-17] EXECUTE — PR 2: GST entry (partial, dated 2026-10-16) from cg.gov.ma/fr/node/12667 (CG 2025-12-11, decrees 2.25.1044-1054). Wayback save 520 -> local copy .verification/sources/cg-node-12667-2026-10-17.html SHA-256 e96a07e2...289fa (2026-10-04 provenance decision). Amazighe/Awrach: no official figure on cg.gov.ma (search + 2021-2026 record speech node/12873 checked); finances.gov.ma unreachable from this machine.

### [2026-10-17] VERIFY — feature/verdicts-2021-2026-pr2: lint, typecheck, format, fitness OK; tests 283/283, coverage 99.83%; catalogue:validate 0 errors / 9 warnings (expected pending); real-data build + e2e:real-data 1/1. Security: data-only, cg.gov.ma on V-7 allowlist; no archiveUrl (Wayback 520), local SHA-256 copy kept.

### [2026-10-17] SHIP — PR #61 pushed. CI check: all 11 GREEN. Awaiting user merge.

### [2026-10-19] SHIP — #61 merged; main CI GREEN (run 39010565487); prod verified (GST verdict + source live).
### [2026-10-19] UNDERSTAND — R4 trigger: 2026-2031 programme presented to Parliament today 15:00 (lesiteinfo, laverite, le1, medi1news). Official text not yet published; target source cg.gov.ma / chambredesrepresentants.ma.
### [2026-10-19] BRAINSTORM — user picked B (R4 prep) incl. A (logs PR); C: user to download what this machine cannot reach.
### [2026-10-19] EXECUTE — C research: finances.gov.ma reachable again. Amazighe: PLF 2026 note de présentation p.116 ("enveloppe budgétaire globale d'un milliard de dirhams ... allouée, au titre des lois de finances des années 2022 à 2025"; amazighe folded into FOMAP, not a stand-alone fund), Rapport CST PLF 2026 p.95-96 (amazighe spending 60,25 MDH 2023, 70,90 MDH 2024). Local copies .verification/sources/ SHA-256 note f43a5cb4...99e0, CST 7040d520...4f04. Awrach: no mention in PLF 2025/2026 reports (PLF 2025 note is a scanned PDF); mies.gov.ma unreachable.
### [2026-10-19] SHIP — PR #62 (logs) pushed; CI 8/11 pass, 3 pending at check.
### [2026-10-19] PLAN — R4 prep: .verification/r4-2026-2031-prep.md (clock: deadline 2026-10-22 14:00 UTC; sources order; selection method; steps; Q1-Q3). Dry-run: catalogue:validate --data-dir with a fake 2026-2031 entry -> 17 commitments, 0 errors. Awrach sources (mies.gov.ma, emploi.gov.ma, awrach.ma) unreachable from this machine -> user to download.

### [2026-10-19] EXECUTE — feature/verdict-amazighe-2021-2026: amazighe partial entry dated 2026-10-19 (Q4 policy: day of finding), source PLF 2026 note de présentation p.116 (published 2025-10-20), Wayback 20261019103000 (200, 4,024,105 B = original). Reading: 1 bn MAD cumulative 2022-2025, not annual; no stand-alone fund (FOMAP). CST spending 60,25/70,90 MDH kept as worksheet context only.
### [2026-10-19] VERIFY — lint, typecheck, format, fitness OK; tests 283/283, coverage 99.83%; catalogue:validate 0 errors / 8 warnings (amazighe cleared); real-data build + e2e:real-data 1/1. Security: data-only, finances.gov.ma under gov.ma (V-7), archived.
### [2026-10-19] SHIP — PR #63 pushed; CI 11/11 GREEN. Awaiting user check of AR note + merge.
### [2026-10-19] SHIP — #63 merged; main 07dfd8b CI GREEN (run 39238894997); prod /fr/2021-2026/amazighe-fonds-un-milliard shows Partiellement réalisé + PLF 2026 note source.
### [2026-10-19] EXECUTE — Awrach: user found nothing on chambredesrepresentants.ma. AR web search: press only (kech24: minister "plus de 225 000 emplois", undated; industries.ma: >60 000 Awrach 2). No official final tally -> 225k < 250k would still mean partial, but press is not a source (FR-5).
### [2026-10-19] UNDERSTAND — 14:05 UTC: chambredesrepresentants.ma confirms joint plenary (art. 88) today (/fr/Seance19102026). cg.gov.ma (200) has no programme PDF yet. R4 clock: 2026-10-22 14:00 UTC.
### [2026-10-19] UNDERSTAND — 19:59 UTC: programme text not yet published (cg.gov.ma node/13050 news only; Chamber PDF = 1-page communiqué). ~66 h left on R4 clock.
### [2026-10-20] UNDERSTAND — 09:15 UTC R4 check: new official page chambredesrepresentants.ma/{ar,fr}/ProgrammeGouv19102026 (200) has only a YouTube embed (-MD9gaPKDXw), no text or PDF. cg.gov.ma homepage: no programme link. Press (20minutes.ma, aldar.ma, belpresse) reports 7 priorities, 5% growth 2027-2031, aid to 1000 MAD, min pension 3000 MAD; press is not a source (FR-5). ~53 h left on R4 clock (2026-10-22 14:00 UTC).
### [2026-10-20] PLAN — B1 logs PR; B2 R4 prep worksheet (.verification/, git-ignored, press placeholders); B3 GSC Page indexing recheck. User confirmed.
### [2026-10-20] EXECUTE — B1: PR #64 (logs 10-19..20) pushed on chore/logs-2026-10-20 (cd55673); Dependabot #8 = sprintf-js dev-only no-fix, already in risks. B2: .verification/r4-prep-2026-10-20.md (git-ignored): 15 proposed flagships + 9 alternates from 4 press reports (2026-10-19), 3 open questions (explicit-year deadlines, yearly targets, press wording differences). Awaiting user review.
### [2026-10-20] SHIP — PR #64 CI 11/11 GREEN. Awaiting user merge.
### [2026-10-20] EXECUTE — B3: GSC recheck 16 indexed (data 10-12). New reason "Excluded by noindex tag" (2) = /fr/2026-2031 + /ar/2026-2031, intended (ADR-10, empty mandate -> noindex; app/[locale]/[mandate]/page.tsx:43); clears when R4 ships. Shell scan: 0/36 sitemap URLs noindex. Report total 47 > 36 sitemap URLs: includes non-sitemap URLs (/fr, /ar, 2026-2031).
### [2026-10-21] UNDERSTAND — R4 check: official 2026-2031 programme text not yet published (cg.gov.ma + chambredesrepresentants.ma, no PDF). ~29 h left on R4 clock.
### [2026-10-21] BRAINSTORM — Options A wait+housekeeping / B +extra official sources / C +R4 fallback decision. User picked C.
### [2026-10-21] PLAN — proposed C1 logs PR, C2 Dependabot vite failure, C3 extra sources (chambredesconseillers.ma, sgg.gov.ma), C4 R4 fallback decision. Awaiting user confirmation.
### [2026-10-21] PLAN — confirmed by user (C1-C4).
### [2026-10-21] HANDOFF Orchestrator -> PM: C3 extra official sources for programme text; C4 R4 fallback decision (miss logged once, 72 h clock restarts at official-text publication, no press in data/, twice-daily checks).
### [2026-10-21] EXECUTE — C3: chambredesconseillers.ma (2 news items: 19 Oct joint session, 21 Oct debate; no PDF) and sgg.gov.ma (nothing): programme text still unpublished. C4: R4 fallback decision + risk logged. HANDOFF PM -> DevOps/DevSecOps: C2 Dependabot vite failure.
### [2026-10-21] EXECUTE — C2: cause = security_update_not_possible (vite only a peer of vitest, config allows direct updates). Override attempt rewrote peer range only -> reverted. Fix: vite ^8.3.4 devDependency; lint/typecheck/283 tests/build pass, coverage 99.83%, audit 6 -> 5 (known dev-only). PR #65 on fix/vite-cve. HANDOFF DevOps -> Project Monitor: C1 logs PR.
### [2026-10-21] VERIFY — #65 CI 11/11 GREEN (incl. Security scans, coverage gate); #66 CI 11/11 GREEN.
### [2026-10-21] SHIP — #65 + #66 pushed, CI GREEN, awaiting user merge (merge #65 first). Next R4 check ~18:00 UTC today.
### [2026-10-21] SHIP — user merged #65 (4d2497c) + #66 (0f1ef3d); main CI GREEN (both runs); Dependabot alert #9 state=fixed; prod /fr /ar /sitemap.xml checked.
### [2026-10-22] UNDERSTAND — R4 check 20:20 UTC: official 2026-2031 programme text still unpublished. cg.gov.ma newest node 13055 (20 Oct council), 13050 = presentation news only; chambredesrepresentants.ma {fr,ar}/ProgrammeGouv19102026 (node 467708) = metadata only, no PDF; sgg.gov.ma no programme, latest BO 7548 (2026-10-01). Only full-text copies are third-party (kech24.com article; jarida-tarbawiya.com -> Google Drive PDF) = not official (FR-5), not used.
### [2026-10-22] ISSUE — R4 MISSED (logged once, per fallback decision 2026-10-21): no official programme text by 2026-10-22 14:00 UTC. 72 h clock restarts at official-text publication. /{fr,ar}/2026-2031 stay empty + noindex.
### [2026-10-22] PLAN — B1 logs PR (chore/logs-2026-10-22); B2 download third-party PDF to .verification/sources/unofficial/ (SHA-256, metadata, pdftotext only); B3 add unofficial-text column + page refs to r4-prep worksheet, flag diffs vs press, add official-vs-copy diff step to checklist. User confirmed. HANDOFF Orchestrator -> Project Monitor: B1 logs PR.
### [2026-10-22] EXECUTE — B2: third-party full-text PDF downloaded to .verification/sources/unofficial/ (gitignored): SHA-256 7322ee0f…5254, 133 pp, AR, Word 2016, XMP created 2026-10-16T17:22Z, cover "طبقا لأحكام الفصل 88". pdftotext only. B3: R4 worksheet pre-match: 18/20 found; #4 80% learnings NOT in written text; #6 100k/yr = digital training (vocational = 150-200k/yr); #7 = 500 000 youth over 5 years ("أول عقد شغل"); #1 no end-of-mandate clause; #12 = 52% installed electrical capacity by 2030. New candidates: 1M jobs, unemployment 7% 2031, women activity 21.2%, NEET -50% 2031. Batch-1 changes pending user decision.
### [2026-10-22] ISSUE — CI RED on #67: Security scans (Trivy) next 15.5.27 = GHSA-2464-fhr4-w9xw (CRITICAL RCE image optimization via sharp < 0.35.5; sharp already 0.35.5) + GHSA-p3m5-59mp-jv5r / CVE-2026-94482 (HIGH DoS server actions), both published 2026-10-22 ~15:50 UTC, fixed 15.5.28. HANDOFF DevSecOps -> Tech Lead: patch bump.
### [2026-10-22] EXECUTE — fix/next-cve-2026-10-22: next + eslint-config-next 15.5.28; lint/typecheck/format/283 tests/build pass, audit --prod clean. PR #68. New moderate dev-only advisories noted for follow-up: @vitest/mocker < 5.0.3, ip-address <= 10.7.3 (@lhci/cli).
### [2026-10-22] VERIFY — #68 CI 11/11 GREEN (incl. Security scans, coverage gate). #67 stays red on Security scans until rebased on main after #68 merge.
### [2026-10-24] UNDERSTAND — state: main 7e3cca9 GREEN, #67 red (Security scans, needs rebase), Dependabot @vitest/mocker job failed, R4 unchecked since 10-22 20:20 UTC.
### [2026-10-24] BRAINSTORM — A housekeeping / B +R4 check / C +dev-only advisories. User picked B.
### [2026-10-24] PLAN — B1 commit metrics fix + this session logs on chore/logs-2026-10-22, rebase on origin/main, force-push-with-lease, CI GREEN; B2 R4 check (cg.gov.ma, chambredesrepresentants.ma ProgrammeGouv19102026, chambredesconseillers.ma, sgg.gov.ma BO) -> if published: data/2026-2031-programme per worksheet; else log + next check. Awaiting user confirmation.
### [2026-10-24] PLAN — confirmed by user (B1, B2). HANDOFF Orchestrator -> Project Monitor/DevOps: B1 update #67 with main (next 15.5.28) to clear Security scans; merge instead of rebase (force-push denied by permission policy).
### [2026-10-24] EXECUTE — B2 R4 check 06:16 UTC: OFFICIAL programme text PUBLISHED. cg.gov.ma node/13059 "Programme gouvernemental 2026-2031" -> /sites/default/files/documents_publications/PG-2026-2031.pdf (200, 1 560 218 B, last-modified 2026-10-23 11:04:25 GMT). Saved to .verification/sources/official/ (gitignored). SHA-256 7322ee0f…5254 = IDENTICAL to unofficial copy (10-22) -> pre-match valid as-is. node/13056: Chamber of Representatives adopted programme 2026-10-22 (absolute majority). R4 72 h clock restarted: deadline 2026-10-26 11:04 UTC. Wayback: no snapshot yet (CDX empty); Save Page Now denied by permission policy -> user action.
### [2026-10-24] ISSUE — CI RED on #67 (run 40069500339, head 4aeeea5): next CVEs cleared by main merge, but new Trivy HIGH: zod 4.6.5 CVE-2023-54404 (DoS unbounded array validation), fixed 4.6.6. HANDOFF DevSecOps -> Tech Lead: zod patch bump on fix/zod-cve-2026-10-24 from main.
### [2026-10-24] EXECUTE — fix/zod-cve-2026-10-24: zod ^4.6.7 (dev-only zod 3.25.76 via chromium-bidi not flagged). Lint/typecheck/format OK, 283/283 tests, coverage 99.83%, catalogue 0 errors, build OK, audit --prod clean. PR #69, CI running.
### [2026-10-24] VERIFY — #69 CI 11/11 GREEN (head 409e50a, incl. Security scans + coverage gate). Awaiting user merge; then merge main into #67.
### [2026-10-24] SHIP — #69 merged by user. User confirmed B3 (data/2026-2031-programme); user saved PG-2026-2031.pdf to repo root (untracked, SHA-256 identical); Wayback snapshot still not provided -> origin.archiveUrl omitted for now (optional in schema), follow-up.
### [2026-10-24] PLAN — B3 confirmed by user. HANDOFF Orchestrator -> DBA/curation: 15 commitments in data/promises/2026-2031/ per worksheet decisions 10-20 + 10-24; AR original, FR wa3d_translation, origin PG-2026-2031.pdf + printed page, deadline 2031-10-16, evidence [], no targets.
### [2026-10-24] EXECUTE — B3.2: 15 entries in data/promises/2026-2031/ on data/2026-2031-programme. AR quotes transcribed from rendered PDF pages (PyMuPDF; pdftotext drops hamza-below, final ya, splits lam-alef), FR wa3d_translation, origin PG-2026-2031.pdf + printed page, deadline 2031-10-16, evidence [], no targets, no archiveUrl. catalogue:validate 31 commitments, 0 errors, 8 known V-14 warnings (2021-2026). Found p.70: "مضاعفة نسبة التلاميذ المتحكمين في التعلمات والكفايات الأساسية في أفق 2031" (= press #4 without 80%) -> candidate for user.
### [2026-10-24] VERIFY — data/2026-2031-programme: catalogue 0 errors; format/lint/typecheck OK; 283/283 tests, coverage 99.83%; real-data build 78 pages (after rm -rf .next: OneDrive readlink EINVAL) + e2e:real-data 1/1; /{fr,ar}/2026-2031 noindex=0, 15 cards each. Security: data-only, cg.gov.ma official (V-7). #67 CI GREEN after main merge.
### [2026-10-24] SHIP — PR #70 pushed (2705ee8), CI running. Awaiting curator sign-off of quotes + merge before 2026-10-26 11:04 UTC.
### [2026-10-24] VERIFY — #70 CI 11/11 GREEN (Security scans, coverage gate, real-data smoke, catalogue V-1..V-17). Awaiting user quote sign-off + merge.
### [2026-10-24] SHIP — #67 + #70 merged by user (main e828a0f, CI GREEN). Vercel production deploy 7295329293 success. Prod (wa3d-ma.vercel.app): /fr /ar homes + /{fr,ar}/2026-2031 200, noindex=0, 15 commitments each; detail pages 200; sitemap 36 -> 68 URLs (32 for 2026-2031). R4 DONE within restarted clock (deadline 2026-10-26 11:04 UTC).
### [2026-10-24] VIDEO_RECORDED — .recordings/v1.2-2026-10-24.webm (1 502 230 B), fixture build of e828a0f, archive on; scenario e2e/record/journeys.record.ts (critical journeys incl. not-found). Version v1.2 = 2026-2031 mandate live.
### [2026-10-24] SHIP — logs PR on chore/logs-2026-10-24 (logs 10-24 B3 + v1.2 recording).
### [2026-10-25] UNDERSTAND — state: main a32b24c GREEN, no open PRs; open follow-ups: Wayback copy of PG-2026-2031.pdf (archiveUrl empty x15), batch-2 candidates (p.70 learnings x2, 1M jobs, unemployment 7%, women activity 21.2%, NEET), Dependabot @vitest/mocker + ip-address dev-only, GSC recheck ~10-28.
### [2026-10-25] BRAINSTORM — A deps hygiene / B batch-2 data / C B+A+archive retry. User picked C.
### [2026-10-25] PLAN — confirmed by user: B1 deps (@vitest/mocker, ip-address), B2 archive retry (V-7 change only with user approval), B3 batch-2 commitments (worksheet -> user sign-off -> data PR), B4 logs + v1.3 recording.
### [2026-10-25] HANDOFF Orchestrator -> DevSecOps/Tech Lead: B1 dev-only advisories @vitest/mocker <5.0.3 (alerts #10 #11), ip-address <=10.7.3 via @lhci/cli; branch fix/vitest-mocker-ip-address from main; full local gate + CI GREEN.
### [2026-10-25] EXECUTE — B1: vitest/coverage-v8 ^5.0.5 (@vitest/mocker 5.0.5), override ip-address ^10.7.4. body-parser 1.20.9 override reverted (blocked by pnpm minimumReleaseAge, published 2026-10-22). Format/lint/typecheck OK, 283/283 tests, coverage 99.83%, build OK, audit --prod clean; full audit 5 high dev-only (extract-zip x2 no fix, basic-ftp major, zod 3 via chromium-bidi, body-parser too new).
### [2026-10-25] HANDOFF DevSecOps -> Security/DBA: B2 archive retry for cg.gov.ma PG-2026-2031.pdf + node/13059 (Wayback CDX, then SPN); V-7 allows web.archive.org only.
### [2026-10-25] EXECUTE — B2: Wayback CDX empty for PDF + node/13059; SPN /save/ PDF -> HTTP 520 (origin Cloudflare blocks archive crawler, same as 10-24). No archive copy. BLOCKER raised to user.
### [2026-10-25] VERIFY — #72 CI 11/11 GREEN (Security scans, coverage gate, Lighthouse, e2e). Awaiting user merge.
### [2026-10-25] HANDOFF Security -> PM/DBA: B3 batch-2 worksheet (archive blocked, no archiveUrl).
### [2026-10-25] EXECUTE — B3.1: .verification/worksheet-2026-2031-batch2-2026-10-25.md: 5 candidates (1M jobs, unemployment 7%, women activity 21.2%, double foundational learnings 2031, 26M tourists 2030); NEET dropped (already batch 1). AR from rendered pages; source typo "مضاعفه" kept verbatim. Awaiting user sign-off.
### [2026-10-25] SHIP — #72 merged by user (main 5c313b4); Dependabot open alerts 0. Main CI run 40177239563 in progress.
### [2026-10-25] HANDOFF PM -> DBA: page fix on fix/2026-2031-pdf-page (15 files origin.page += 6, curation-guide rule), then batch 2 on data/2026-2031-batch2.
### [2026-10-25] EXECUTE — page fix: 15 origin.page += 6 (verified against PDF text), curation guide rule; catalogue 0 errors, format OK, 283/283 tests, coverage 99.83%. PR on fix/2026-2031-pdf-page.
### [2026-10-25] VERIFY — #73 CI 11/11 GREEN.
### [2026-10-25] EXECUTE — B3.3: 5 batch-2 entries on data/2026-2031-batch2 (stacked on #73): emplois-un-million, chomage-sept-pourcent-2031, activite-femmes-21-pourcent (p.130), apprentissages-fondamentaux-doubler-2031 (p.76), tourisme-26-millions-2030 (p.124).
### [2026-10-25] VERIFY — batch 2: catalogue 36 commitments 0 errors (8 known V-14 warnings 2021-2026); format OK; 283/283 tests, coverage 99.83%; real-data build 88 pages + e2e:real-data 1/1; #page links 130/76 checked in build output. Security: data-only, cg.gov.ma official (V-7).
### [2026-10-25] SHIP — #73 (fix/2026-2031-pdf-page) and #74 (data/2026-2031-batch2, stacked) pushed, CI 11/11 GREEN on both. Awaiting user merge: #73 first, then #74 (auto-retargets to main).
### [2026-10-25] SHIP — #73 + #74 merged by user (main 4b32550). Main CI for #73 (40180129994) cancelled by concurrency (superseded by #74 push), not a failure.
### [2026-10-25] EXECUTE — B2: user SPN attempt from own browser -> "Sorry / Job failed" (Wayback). Fallback per decision: wait, retry weekly; archiveUrl empty on 20 entries.
### [2026-10-25] SHIP — main 4b32550 CI GREEN (run 40180157245). Prod wa3d-ma.vercel.app: /{fr,ar}/2026-2031 200, noindex=0, 20 commitments each; new detail pages 200; source links #page=130/124 (batch 2), #page=61 (aide sociale, fixed); sitemap 68 -> 78 URLs.
### [2026-10-25] VIDEO_RECORDED — .recordings/v1.3-2026-10-25.webm (1 549 731 B), fixture build of 4b32550, archive on; scenario e2e/record/journeys.record.ts (critical journeys incl. not-found). Version v1.3 = 2026-2031 batch 2 + page-link fix.
### [2026-10-25] SHIP — logs PR on chore/logs-2026-10-25 (logs 10-25 + v1.3 recording).
### [2026-10-26] UNDERSTAND — state clean (main ed7f7a2 GREEN, 0 PRs, 0 alerts). Pending: body-parser 1.20.9 override (release-age gate), GSC recheck ~10-28, Wayback retry ~11-01, 45-day re-verification by 12-08, V-14 x8 awaiting HCP/CSEFRS.
### [2026-10-26] BRAINSTORM — A news/data sweep / B batch-3 2026-2031 / C archive workaround / D A+B. User picked D.
### [2026-10-26] PLAN — confirmed by user ("just start"): D1 news/data sweep, D2 batch-3 worksheet (gate), D3 batch-3 data PR, D4 logs/recording.
### [2026-10-26] HANDOFF Orchestrator -> Security/DBA curation: D1 sweep cg.gov.ma, HCP, CSEFRS/men.gov.ma, finances.gov.ma since 2026-10-25; report only, no data edits without user sign-off. Wayback SPN retry denied by auto-mode permission (outward publish) -> left to user.
### [2026-10-26] EXECUTE — D1 sweep: cg.gov.ma newest node still 13059 (no new decision); HCP homepage: Q2 2026 labour analysis, IPC Sept 2026, household survey Q3 (no annual 2026 employment/activity figure -> emploi-million, activite-femmes-30 unchanged); préscolaire: no official 2026-2027 rate (men.gov.ma unreachable, last official 70.4 % 2025); finances.gov.ma reachable again, PLF 2026 note has no Awrach figure (amazighe already resolved 10-19); Awrach: only press figures (103 599 beneficiaries 2022), no official final tally found. No data edits.
### [2026-10-26] HANDOFF Security/DBA -> PM/DBA: D2 batch-3 worksheet; gaps = health (0 entries), education infra, housing urban, tax, digital.
### [2026-10-26] EXECUTE — D2: .verification/worksheet-2026-2031-batch3-2026-10-26.md: 9 candidates (AMO public share 50 % 2031 p65, 35 health workers/10k 2031 p65, préscolaire 2028 p78, zero class overcrowding 2031 p83, school water/sanitation 2031 p83, slums 2030 p95, housing aid 300k p92, IR exemption 60k DH p58, fibre 80 % p38) + 6 alternates. AR from rendered pages (text layer is line-reversed). Gate: user sign-off.
### [2026-10-26] GATE — user sign-off on batch-3 worksheet: all 9, #3 deadline 2028-12-31, trimmed quotes OK; Awrach -> A.
### [2026-10-26] HANDOFF PM -> DBA -> Tester: D3 batch-3 entries on data/2026-2031-batch3 per signed-off worksheet.
### [2026-10-26] EXECUTE — D3: 9 entries in data/promises/2026-2031/ (title.ar of AMO entry shortened to 87 chars for V-1 <= 90).
### [2026-10-26] VERIFY — batch 3: catalogue 45 commitments 0 errors (8 known V-14); format/lint/typecheck OK; 283/283 tests, coverage 99.83 %; real-data build 106 pages + e2e:real-data 1/1; #page=78 / #page=65 and deadline 31/12/2028 checked in build output. Security: data-only, cg.gov.ma official (V-7).
### [2026-10-26] VERIFY — #76 CI GREEN (all checks pass). Awaiting user merge.
### [2026-10-26] EXECUTE — Awrach A: official maroc.ma articles found (now 404/redirect, Wayback copies exist): 2023-02-14 (strategic committee 2023-02-13, Awrach 1 = 103 599 beneficiaries in 2022, 30 % women; web.archive.org/web/20230214082337) and 2023-12-19 (Sekkouri, Chamber of Representatives 2023-12-18, Awrach 2 > 60 000 beneficiaries, target 250 000 in two years; web.archive.org/web/20231219105250). No later official tally. Proposal to user: 2 in_progress entries + partial verdict dated 2026-10-26 (>= 163 599 of 250 000).
### [2026-10-26] EXECUTE — Awrach: 3 evidence entries (2023-02-13, 2023-12-18 in_progress; 2026-10-26 partial) on data/awrach-verdict.
### [2026-10-26] VERIFY — Awrach: catalogue 36 commitments 0 errors, 7 V-14 warnings (was 8); 283/283 tests, coverage 99.83 %; real-data build 88 pages + e2e:real-data 1/1; page shows "Partiellement réalisé" + archive link. Security: data-only, maroc.ma official (V-7).
### [2026-10-26] VERIFY — #77 CI 11/11 GREEN. Awaiting user merge.
### [2026-10-26] SHIP — #76 merged by user; main CI run 40306916464 + Vercel deploy in progress.
### [2026-10-26] SHIP — main CI GREEN (run 40306916464). Prod wa3d-ma.vercel.app: /{fr,ar}/2026-2031 200, noindex=0, 29 commitments each; 9 new detail pages 200 x2 locales; sitemap 78 -> 96 URLs. #77 awaiting user merge.
### [2026-10-26] VERIFY — #77 rebased (471fbcf) CI 11/11 GREEN, mergeStateStatus CLEAN. Awaiting user merge.
### [2026-10-26] SHIP — #77 merged by user (main 4c50eba), main CI GREEN (run 40311190158). Prod /{fr,ar}/2021-2026/awrach-250000-emplois: "Partiellement réalisé" + Wayback link.
### [2026-10-26] VIDEO_RECORDED — .recordings/v1.4-2026-10-26.webm (1 616 048 B), fixture build of 4c50eba, archive on; scenario e2e/record/journeys.record.ts. Version v1.4 = 2026-2031 batch 3 (29 commitments) + Awrach verdict.
### [2026-10-26] SHIP — logs PR on chore/logs-2026-10-26 (logs 10-26 + v1.4 recording).

### [2026-10-27] PLAN — C: D1 news/data sweep since 2026-10-26, then D2 batch-4 worksheet (gate), D3 batch-4 data PR, D4 logs/recording.
### [2026-10-27] HANDOFF Orchestrator -> Security/DBA curation: D1 sweep cg.gov.ma, HCP, men.gov.ma, finances.gov.ma, maroc.ma since 2026-10-26; report only, no data edits without user sign-off.
### [2026-10-27] EXECUTE — D1 sweep: cg.gov.ma node/13060 (programme page), 13061 (infographic quote, Amazigh fund 2 bn DH = already amazighe-fonds-deux-milliards), 13062 (7 priorities infographic, no figures); HCP: no new annual figure; maroc.ma: nothing relevant; finances.gov.ma: PLF 2027 published. Downloaded Note de présentation (SHA-256 8b565393…2459) + REF (f4dd6fa7…26f2) to .verification/sources. Findings: REF p.idx56 Awrach 224 371 beneficiaries (~90% of 250 000, 32,4% women); Note p.idx64-65 préscolaire 82,3% in 2025-2026 (target 90% 2026-27); Note p.idx15 growth ~3,7% avg 2022-2025 (HCP-based entry already 3,6%, no change); REF jobs = HCP series (no change). Wayback: no snapshot of either PDF. Awaiting user sign-off on data edits.
### [2026-10-27] EXECUTE — D1 data: #79 data/plf2027-verdicts (Awrach evidence 224 371 official, partial; préscolaire verdict partial 82,3%). VERIFY: catalogue 0 errors / 6 warnings (V-14 7->6), prettier OK, tests 283 passed, coverage 99.83%, pnpm audit --prod clean.
### [2026-10-27] CI — #79 11/11 GREEN (Vercel preview OK). Awaiting user merge.
### [2026-10-27] HANDOFF Security/DBA curation -> Security/DBA curation (batch 4): D2 worksheet from PG-2026-2031.pdf alternates (pp. idx 69, 84, 101, 109, 116, 38); AR from rendered pages; rules batch 1-3; gate = user sign-off.
### [2026-10-27] EXECUTE — D2: .verification/worksheet-2026-2031-batch4-2026-10-27.md: 8 candidates (4 CHU, 1 600 ESSP, school transport 730k, youth housing 100k, local integration 80% auto 2031, digital 100k/yr, airports 80M 2030, motorways 1 000 km proposed out). AR from rendered pages. Awaiting user sign-off.
### [2026-10-27] SHIP — #79 merged (22133eb) by user; prod FR/AR show Awrach 224 371 and préscolaire 82,3%; main CI success.
### [2026-10-27] EXECUTE — D3: batch 4 (7 entries) on data/2026-2031-batch4. VERIFY: catalogue 52 commitments 0 errors, prettier OK, tests 283, coverage 99.83%, audit clean.
### [2026-10-27] CI — #80 GREEN (all jobs); Real data smoke took 11m27s (usual ~2m30s), passed.
### [2026-10-27] SHIP — #80 merged (4fe5b55) by user; prod /fr/2026-2031 and /ar/2026-2031 list 36 commitments, sitemap 110 URLs, new pages 200.
### [2026-10-27] VIDEO_RECORDED — .recordings/v1.5-2026-10-27.webm (1 604 955 B), fixture build of 4fe5b55, archive on; scenario e2e/record/journeys.record.ts. Version v1.5 = PLF 2027 verdicts (Awrach, préscolaire) + 2026-2031 batch 4 (36 commitments).
### [2026-10-27] SHIP — logs PR on chore/logs-2026-10-27 (logs 10-27 + v1.5 recording).
### [2026-10-27] PLAN — sprint 2: E1 scan unused pages, E2 batch-5 worksheet (gate), E3 batch-5 data PR, E4 logs.
### [2026-10-27] HANDOFF Orchestrator -> Security/DBA curation: batch 5 from PG-2026-2031.pdf, unused numeric pages; rules batch 1-4; gate = user sign-off.
### [2026-10-27] EXECUTE — E1/E2: 11 unused numeric pages scanned; .verification/worksheet-2026-2031-batch5-2026-10-27.md: 6 candidates (public procurement 30% SMEs, youth programme 2M 2027-2031, caesareans ~25%, direct seeding 1M ha 2030, livestock vaccination 85%, Jorf Lasfar 90 Mt). Rail p.115 skipped (no numeric target). Awaiting user sign-off.
### [2026-10-27] EXECUTE — E3: batch 5 (6 entries) on data/2026-2031-batch5. VERIFY: catalogue 58 commitments 0 errors, prettier OK, tests 283, coverage 99.83%, audit clean.
### [2026-10-27] CI — #82 GREEN (9/9 jobs + Vercel). Awaiting user merge.
### [2026-10-27] SHIP — #82 merged (f835924) by user; prod /fr/2026-2031 and /ar/2026-2031 list 42 commitments, sitemap 122 URLs, new pages 200; main CI GREEN. #81 main CI GREEN (checked before merge).
### [2026-10-27] VIDEO_RECORDED — .recordings/v1.6-2026-10-27.webm (1556373 B), fixture build of f835924, archive on; scenario e2e/record/journeys.record.ts. Version v1.6 = 2026-2031 batch 5 (42 commitments).
### [2026-10-27] SHIP — logs PR on chore/logs-2026-10-27b (sprint 2 logs + v1.6 recording).

### [2026-10-28] BRAINSTORM — options A GSC recheck / B D1 sweep / C batch 6 qualitative (rule first) / D A+B. User picked D.
### [2026-10-28] PLAN — F1 GSC: resubmit sitemap (122 URLs) + read indexing report via Chrome (user session), log; F2 D1 sweep since 2026-10-27 (cg.gov.ma, HCP, finances.gov.ma, men.gov.ma, maroc.ma), report only, data edits gated; F3 logs PR. Awaiting user confirmation.
### [2026-10-28] HANDOFF Orchestrator -> DevOps/Marketing (GSC): F1 resubmit sitemap 122 URLs + read indexing report via Chrome; only change = sitemap resubmit.
### [2026-10-28] EXECUTE — F1 GSC: sitemap resubmitted, read 2026-10-28, Success, 122 discovered (was 78 read 10-26). Page indexing (last update 2026-10-23): 16 indexed / 31 not indexed (21 discovered-not-indexed, 5 crawled-not-indexed, 3 alternate canonical, 2 noindex). Noindex = /fr/2026-2031 + /ar/2026-2031, last crawled 2026-10-13 (before noindex lift); live now 200, no meta noindex, no X-Robots-Tag -> stale. Validate fix not clicked (pending user).
### [2026-10-28] HANDOFF DevOps/Marketing (GSC) -> Security/DBA curation: F2 sweep since 2026-10-27 (cg.gov.ma, HCP, finances.gov.ma, men.gov.ma, maroc.ma); report only.
### [2026-10-28] EXECUTE — F2 sweep since 2026-10-27: cg.gov.ma fr/ar node 13063-13078 all 404, homepage newest 13056 -> nothing after 13062; HCP homepage newest 2026-10-23 (Q2 2026 EMO labour analysis, IPC Sept, tourism satellite account 2025, household survey Q3) -> already seen 10-27, no new annual figure; finances.gov.ma: PLF 2027 already captured, nothing new; men.gov.ma newest 2026-10-21; maroc.ma: no programme-relevant item. Result: no data edits proposed.
### [2026-10-28] VERIFY — logs-only change (no code/data): no tests needed beyond CI; security: no secrets, GSC numbers only.
### [2026-10-28] SHIP — logs PR on chore/logs-2026-10-28 (GSC recheck + sweep). No recording (no user-facing change).
### [2026-10-28] CI — #84 GREEN (all jobs + Vercel, run 40668245808). Awaiting user merge.
### [2026-10-28] SHIP — #84 merged by user (5968e00), main CI GREEN (run 40669378611).
### [2026-10-28] EXECUTE — GSC "Validate fix" on "Excluded by noindex tag" (/fr|/ar/2026-2031) clicked with user OK; Validation: Started 2026-10-28. Recheck ~2026-11-04.
### [2026-10-28] HANDOFF Orchestrator -> Security/DBA curation (batch 6): qualitative 2026-2031 commitments, governance pp. idx 28-40; editorial type per FR-7 (status only, no invented target); gate = rule + user sign-off.
### [2026-10-28] UNDERSTAND — batch 6: FR-7 editorial already supported (2021-2026 has editorial entries). Text-layer scan pp. idx 10-40 (ligature-garbled, quotes to come from rendered pages): ~13 candidates pp. 28-40; transferts-regions-12-milliards already covers p.30/33 figure.
### [2026-10-28] BRAINSTORM — rule options A strict deliverable (named law/decree/body/platform, verifiable in BO or official launch) / B A + recurring obligations / C any tilzam statement; integrity laws bundle vs separate. Awaiting user pick.
### [2026-10-28] BRAINSTORM — user picked rule A (strict deliverable: named law/decree/body/platform, verifiable in BO or official launch; deadline = stated date or mandate end) + integrity laws as 4 entries. Rule recorded for curation guide.
### [2026-10-28] PLAN — G1 render pp. idx 29, 34, 36, 38, 40 and transcribe AR; G2 batch-6 worksheet (gate = user sign-off per entry); G3 data PR (editorial entries, no target); G4 logs + v1.7 recording.
### [2026-10-28] EXECUTE — G1/G2: .verification/worksheet-2026-2031-batch6-2026-10-28.md: 11 rule-A candidates (4 integrity laws, penal code art. 245, interests platform, silence = consent, digital investment window, data-exchange framework + platform, deconcentration decrees 2026-2028, framework law elderly) + 1 numeric out-of-rule (marriage aid 5 000 DH); 5 proposed out. AR from rendered pages 29/34/36/38/40. Awaiting user sign-off.
### [2026-10-28] GATE — user sign-off batch 6: keep all 12 (1-5, 6 separate, 7, 8, 9, 10 deadline 2028-12-31, 11, 12 marriage aid numeric).
### [2026-10-28] EXECUTE — G3: batch 6 (12 entries: 11 editorial rule A + aide-mariage-5000-dirhams) on data/2026-2031-batch6; curation guide 2.8 rule A added. VERIFY: catalogue 70 commitments 0 errors / 6 warnings, prettier OK, tests 283, coverage 99.83%, audit --prod clean. Security: data-only, cg.gov.ma official (V-7); no secrets.
### [2026-10-28] CI — #86 GREEN (9/9 jobs + Vercel). Awaiting user merge.
### [2026-10-28] SHIP — #86 merged (8b77ac7) by user; main CI GREEN (run 40674776040). Prod /fr/2026-2031 and /ar/2026-2031 list 54 commitments, sitemap 146 URLs, new pages 200, editorial pages show "sans cible chiffrée".
### [2026-10-28] VIDEO_RECORDED — .recordings/v1.7-2026-10-28.webm (1610716 B), fixture build of 8b77ac7, archive on; scenario e2e/record/journeys.record.ts. Version v1.7 = 2026-2031 batch 6 (54 commitments, first editorial entries under rule A).
### [2026-10-28] SHIP — logs PR on chore/logs-2026-10-28c (sprint 2 logs + v1.7 recording).

### [2026-10-29] BRAINSTORM — options A body-parser 1.20.9 override / B D1 sweep / C batch 7 rule A / D A+B + logs PR. User picked D.
### [2026-10-29] PLAN — H1 D1 sweep since 2026-10-28 (cg.gov.ma, HCP, finances.gov.ma, men.gov.ma, maroc.ma), report only, data edits gated; H2 after 11:38 UTC: override "body-parser@<1.20.9": "^1.20.9" (dev-only via @lhci/cli > express), pnpm install, tests + coverage + audit, PR fix/deps-body-parser, CI watch; H3 logs PR. Awaiting user confirmation.
### [2026-10-29] CHORE — repo-root PG-2026-2031.pdf deleted with user OK (untracked; SHA-256 7322ee0f... identical to .verification/sources/official/PG-2026-2031.pdf).
### [2026-10-29] GATE — user confirmed plan D (H1-H3).
### [2026-10-29] HANDOFF Orchestrator -> Security/DBA curation: H1 D1 sweep since 2026-10-28 (cg.gov.ma, HCP, finances.gov.ma, men.gov.ma, maroc.ma); report only.
### [2026-10-29] EXECUTE — H1 sweep since 2026-10-28: cg.gov.ma fr node 13063-13067 (new, all 2026-10-28): Russia-Africa summit x4 (not programme) + 13065 Royal Cabinet communique on Nador West Med (first terminal "dans les prochains jours", 2nd terminal 1.8M TEU April 2027, 54 bn DH mobilised) and Tanger Med 3 launch -> royal projects, not a programme entry; context only for programme pp. idx 114/115/116/119 (NWM rail + road links, NWM ramp-up, NWM LNG) which are unquantified projects outside rule A. HCP newest 2026-10-23 (seen), finances.gov.ma PLF 2027 (seen), men.gov.ma 2026-10-27 robotics caravan (not programme), maroc.ma 10-27/28 nothing programme-relevant. No data edits proposed.
### [2026-10-29] RISK — coverage gap found in sweep: programme p. idx 116 (same bullet group as Jorf Lasfar) has numeric "Casablanca port anchorage waiting time -50%" (11-13 h -> 38 h 2023-2025, +5%/yr traffic) and p. idx 119 "agricultural GDP 200-250 bn DH and agri exports 50-60 bn DH by 2030" (Generation Green) -> neither in catalogue nor in batch 3-5 worksheets. Batch-7 candidates; not acted on (gated).
### [2026-10-29] CHORE — old stash from 2026-10-01 dropped by the user (`git stash drop`, eaeec58).
### [2026-10-29] SCOPE — H2 body-parser 1.20.9 override deferred to next session (user ended session before 11:38 UTC minimum-release-age window); install job stopped, branch fix/deps-body-parser deleted unpushed, package.json reverted.
### [2026-10-29] VERIFY — logs-only change: no code/data, no secrets.
### [2026-10-29] SHIP — logs PR on chore/logs-2026-10-29. No recording (no user-facing change).

### [2026-10-30] PLAN (approved)
- Batch 1: PR fix/deps-body-parser (override body-parser@<1.20.9 -> ^1.20.9, audit, lint, test+coverage, CI).
- Batch 2: PR data/2026-2031-batch7 (worksheet, 3 commitments FR/AR, validate, tests, CI, prod check 57/locale, sitemap 152).
- SHIP: v1.8 recording, logs PR, push.

### [2026-10-30] EXECUTE/VERIFY
- Batch 1: PR #89 fix(deps) body-parser 1.20.9 + qs 6.16.1 overrides (qs GHSA-6pq8-jhm2-2vcw moderate added: same dev chain, fix past release age). Audit 6 -> 4 (dev-only, known). Lint OK, 283 tests, 99.83 %. CI GREEN (run 41015889344).
- Batch 2: PR #90 batch 7 (port-casablanca-attente-moins-50-pourcent p.117, pib-agricole-200-250-milliards-2030 p.120, exportations-agricoles-50-60-milliards-2030 p.120). Page fix: 10-29 note "p. idx 116/119" was 0-based. catalogue:validate 73, 0 errors, 6 V-14. CI GREEN.
- Merge blocked by auto-mode classifier (Merge Without Review) -> user merges #89, #90.
- Merged #89 (222163b) and #90 (95f975d, after branch update) on user instruction. main CI GREEN (runs 41021298131, 41021713741). Prod: 3 new entries live FR/AR (pib-agricole AR page 200), sitemap 152.
### [2026-10-30] VIDEO_RECORDED — .recordings/v1.8-2026-10-30.webm (1817128 B), fixture build of 95f975d, archive on; scenario e2e/record/journeys.record.ts. Version v1.8 = deps overrides + 2026-2031 batch 7 (57 commitments).
### [2026-10-30] SHIP — logs PR on chore/logs-2026-10-30 (session logs + v1.8 recording).
- CI check: PR #91 GREEN (all 11 checks).

### [2026-11-02] BRAINSTORM — options A housekeeping / B A + sweep / C B + early re-verification of 57 2026-2031 entries. User picked C (over recommended B).

### [2026-11-02] PLAN — scope C. B1 housekeeping (#93 review, Wayback retry, 2 failed links, #92). B2 sweep since 2026-10-29, report only. B3 re-verification of 57 2026-2031 entries (programme PDF hash, per-theme official progress check, worksheet .verification/reverification-2026-11-02.md). B4 data PR after user review: lastVerified only for entries actually checked; evidence entries gated. SHIP: logs PR, recording only if status/evidence changes. Awaiting user confirmation.

### [2026-11-02] GATE — user confirmed plan C (B1-B4).
### [2026-11-02] HANDOFF Orchestrator -> DevOps/DevSecOps: B1 review #93 action bumps, Wayback retry, 2 failed links, #92; merge of #93 not authorised.
### [2026-11-02] EXECUTE — B1: #93 reviewed (setup-node 7.1.0 949feb24, upload-artifact 7.0.2 cf430e03, SHAs match upstream tags, CI green, not merged). Live PG-2026-2031.pdf SHA-256 7322ee0f... identical to snapshot, 1560218 B: no quote recheck needed. catalogue:links 54 ok, 4 Wayback unreachable (2 on issue #92 run; different set, host-level: 429 then fetch failed, Chrome error page). Wayback retry for 3 PDFs INCONCLUSIVE; #92 left open.
### [2026-11-02] HANDOFF DevOps -> Security/DBA curation: B2 sweep since 2026-10-29, report only.
### [2026-11-02] EXECUTE — B2 sweep since 2026-10-29: cg.gov.ma nodes 13070-13071 (not programme); no Conseil de gouvernement report listed after 10-20. HCP IPPI Sept 10-30 (not programme). men.gov.ma 10-29 items (not programme). maroc.ma PLF 2027 in finance committee 10-29. BO newest listed 7554-bis 2026-10-22, no integrity law found (issue contents not opened). finances.gov.ma could not check (no readable text). No data edits proposed.
### [2026-11-02] HANDOFF Security/DBA curation -> same, B3 re-verification of 57 entries.
### [2026-11-02] EXECUTE — B3: 57 entries reviewed against programme (hash unchanged), PLF 2027 Note + REF (hashes unchanged) and ministry sites. PLF n° 60.26 in committee since 10-23. Worksheet .verification/reverification-2026-11-02.md: 8 tier A (in_progress recommended), 13 tier B, 36 no change; 13 partial (ministry unreadable). Gap found: PLF 2027 was never assessed against 2026-2031 entries (10-27 used it for 2021-2026 verdicts only). Awaiting user decision, no data edits.
### [2026-11-02] GATE — user OK on B4 recommendations: 8 tier A evidence entries, lastVerified on 44 fully checked entries, tier B skipped, #93 not merged.
### [2026-11-02] HANDOFF Curation -> Backend/data: B4 data PR.
### [2026-11-02] EXECUTE/VERIFY — B4: PR #94, 8 in_progress evidence entries (PLF 2027 Note, 2026-10-20, PDF page citations) + lastVerified 2026-11-02 on 44 entries; 13 partial entries unchanged; tier B skipped. catalogue:validate 73, 0 errors, 6 V-14. Lint OK, 283 tests, 99.83 %. CI GREEN after branch update (#93 merged first).
### [2026-11-02] SHIP — #94 merged on user instruction (9f2f3b2); main CI GREEN (run 41428906715). Prod FR/AR IR page 200 with evidence, sitemap 152.
### [2026-11-02] VIDEO_RECORDED — .recordings/v1.9-2026-11-02.webm (1659859 B), fixture build of 9f2f3b2, archive on; scenario e2e/record/journeys.record.ts. Version v1.9 = first 2026-2031 statuses (8 in_progress). NoFallbackError in server log = expected 404 journey.
### [2026-11-02] SHIP — logs PR on chore/logs-2026-11-02 (session logs + v1.9 recording).
- CI check: PR #95 GREEN (all 11 checks).
### [2026-11-02] VERIFY — minimatch triage: dev-only, code path absent in 3.1.5, no change to package.json. Risk logged. CI status of main 5b8d9bb GREEN (run 41431395359); #95 was merged before the requested merge command ran.
### [2026-11-02] SHIP — #97 Arabic note fixes (3 entries) merged (fd6992a); main CI completed success fd6992a; prod checked. No recording: wording only.

### [2026-11-03] BRAINSTORM/PLAN (sprint 2)
- User picked C (13 partial entries). Read transport, industry, energy, digital ministry sites: no new act -> 4 entries eligible for lastVerified 2026-11-03. Agriculture (5) unreachable; employment ministry (3 + numerique) unreadable. Worksheet .verification/reverification-partial-2026-11-03.md. Awaiting plan approval.

### [2026-11-03] EXECUTE/VERIFY (sprint 2)
- lastVerified 2026-11-03 on 4 entries (aeroports, integration auto, energies renouvelables, fibre). catalogue:validate 0 errors / 6 known V-14; tests 283 passed; coverage 99.83 %. Security: data-only change (dates), no code or dependency change.
- 2026-11-03: PR #99 pushed, CI GREEN (run 41591580187), all checks pass.

### [2026-11-13] PLAN
- Batch 1: sweep cg.gov.ma / HCP / finances / MEN / maroc.ma / BO since 2026-11-03 + PLF 2027 parliamentary status. Batch 2: GSC recheck (noindex validation, indexing, sitemap). Batch 3: Wayback retry (3 PDFs, 4 links), close #92.
### [2026-11-13] HANDOFF Orchestrator -> Security/DBA curation: batch 1 sweep since 2026-11-03, report only, data edits gated.
### [2026-11-13] EXECUTE — batch 1 sweep since 2026-11-03: cg.gov.ma nodes 13072-13101 read (13102+ 404). Programme-related: 13095 (ar) Conseil de gouvernement 2026-11-12 adopts draft decree 2.26.838 amending decree 2.23.1067 (law 58.23): minimum direct social aid 500 -> 600 DH from 2027-01-01, further rises programmed toward 1 000 DH in 2031 -> evidence candidate for aide-sociale-directe-1000-dirhams (gated). Context only: 13095 bill 25.06 ONDA -> SA "Matarat Al Maghrib" (not the 80 M passenger target); 13073/13099 purchasing-power interministerial commission, road-transport support, temporary halt of new export licences for tomatoes/onions/potatoes; 13092 19.4 bn DH price support; 13076 council 11-05 (sworn translators decree, 3 borrowing delegations); 13075 Royal Cabinet 11-04 (Sahara/MINURSO). HCP 11-03: EMO Q3 2026 strict unemployment 10.5 %, quarterly, new EMO concepts -> no annual value; comparability with programme's 7 % target to check when annual 2026 is out. maroc.ma: Baraka oral answer 11-02 (desalination capacity 447 M m3 now, ~1.8 bn m3 by 2031) and Jebha station 864 m3/day 11-06 -> statements/local project, not an act; optional evidence, user to decide. men.gov.ma: sector budget in committee, oral questions on preschool 11-10 -> no act. finances.gov.ma: Budget Citoyen 2027 published 11-12. PLF 2027 (bill 60.26): Chambre des representants plenary examination and vote 2026-11-13/14 -> not adopted yet, 8 PLF notes stay accurate. BO Arabic edition 7555, 7555-bis, 7556, 7556-bis, 7559 (10-26 to 11-09) tables of contents read: no promulgated law, nothing catalogue-related (7557, 7558 not listed); French edition newest still 7554-bis.
### [2026-11-13] HANDOFF Security/DBA curation -> DevOps/DevSecOps: batch 3 Wayback retry (3 PDFs, failing links), then #92.
### [2026-11-13] EXECUTE — batch 3 Wayback: web.archive.org reachable. Saved PG-2026-2031.pdf -> web/20261113082614 (1560218 B, SHA-256 7322ee0f... = official snapshot); Note-presentation_Fr.pdf already archived web/20261109122214 (SHA-256 8b565393... = local copy); Rapport-economique-financier_Fr.pdf saved web/20261113082740 (hash not compared, not cited in data); cg.gov.ma/ar/node/13095 saved web/20261113082625 (contains decree 2.26.838). The 2 links failing on #92 (prescolaire, registre social) return 200. catalogue:links: 54 ok, 6 timeouts on web.archive.org, all 200 on individual retry -> host slowness, no broken link. archiveUrl not yet written to data (57 origins + 8 PLF evidence sources): gated.
### [2026-11-13] HANDOFF DevOps/DevSecOps -> DevOps/Marketing (GSC): batch 2 recheck via user's Chrome session, read only unless sitemap count is stale.
### [2026-11-13] EXECUTE — batch 2 GSC (last update 2026-11-09): 88 indexed / 80 not indexed (was 16 / 31 on 10-28). Not indexed: 63 discovered-not-indexed, 10 alternate canonical, 6 crawled-not-indexed, 1 redirect. "Excluded by noindex": validation PASSED, 0 pages. Sitemap /sitemap.xml last read 2026-11-11, Success, 152 discovered = live 152 -> no resubmit. Vercel usage (issue #92 checkbox) not checked: Chrome not signed in to Vercel.
### [2026-11-13] VERIFY — logs-only change so far (no code/data): no test run needed beyond CI; security: public URLs and GSC counts only, no secrets. Data edits (1 evidence entry, archiveUrl on 57 origins + 8 evidence sources) pending user review.
### [2026-11-13] EXECUTE — PR #100 (chore/data-2026-11-13): evidence 2026-11-12 in_progress (decree 2.26.838) + lastVerified 2026-11-13 on aide-sociale-directe-1000-dirhams; archiveUrl on 57 programme origins and 8 PLF 2027 evidence sources. catalogue:validate 0 errors, 14 warnings (6 V-14 known + 8 new V-13: 2021-2026 entries last verified 2026-09-22, 52 days).
### [2026-11-13] EXECUTE — PR #101 (fix/deps-basic-ftp): override basic-ftp@<6.2.4 -> ^6.2.4 (resolves 6.2.6; GHSA-5pm8-86m8-9m6r, Dependabot #16, dev-only via @lhci/cli; major over get-uri's ^5.3.1, no patched 5.x). Unrelated lockfile drift (legacy-javascript 0.0.4) reverted. Audit left: extract-zip, minimatch, zod (dev-only).
### [2026-11-13] VERIFY — both branches: lint clean, 283 tests pass, coverage 99.83 % statements. Security: public URLs only, no secrets; deps change dev-only.
### [2026-11-13] CI — #100 GREEN (run 43402651280), #101 GREEN (run 43402855623), all 8 checks incl. Lighthouse and real-data smoke.
### [2026-11-13] SHIP — pushed chore/data-2026-11-13 (#100), fix/deps-basic-ftp (#101), chore/logs-2026-11-13 (logs PR). Not merged (user merges). v1.10 recording due after #100 is live (user-facing evidence change).

### [2026-11-14] PLAN — user pick "A then B". A: prod check after #100, v1.10 recording. B: PLF 2027 vote status, update 8 notes only on adoption, BO check for decree 2.26.838; data PR only if something changed. E (#101) not picked.
### [2026-11-14] EXECUTE — A: prod wa3d-ma.vercel.app /fr and /ar 2026-2031/aide-sociale-directe-1000-dirhams 200, decree 2.26.838 present, archive links rendered, sitemap 152. main CI success (run 43405954453).
### [2026-11-14] VIDEO_RECORDED — .recordings/v1.10-2026-11-14.webm (1472905 B), fixture build of 5b30597, archive on; scenario e2e/record/journeys.record.ts, 1 passed. Version v1.10 = decree evidence + archive links. NoFallbackError in server log = expected 404 journey.
### [2026-11-14] EXECUTE — B: bill 60.26 part 1 adopted in plenary 2026-11-14, 179 / 126 / 0 (Le Matin 16:30, SNRT, Hespress FR); Hespress AR 22:13 reports whole bill adopted in first reading, same count, after part 2 session. Chamber site: agenda only. sgg.gov.ma AR list: latest BO 7559 (2026-11-09), no new issue -> decree 2.26.838 unpublished. No data edits: notes say "not yet adopted", still true until both chambers + BO; press is not an accepted source (FR-5).
### [2026-11-14] VERIFY — no code or data change; tests and coverage not re-run (last: 283 pass, 99.83 % on 2026-11-13). Security: logs + video only, no secrets.
### [2026-11-14] SHIP — logs PR on chore/logs-2026-11-14 (session logs + v1.10 recording).

### [2026-11-18] UNDERSTAND — Standard track: official-source check of PLF 2027 first reading + decree 2.26.838 BO; data edits only if a tracked measure changed (rule from 2026-11-14: update the 8 PLF notes on final adoption only).
### [2026-11-18] EXECUTE — PLF 2027 (bill 60.26) official: chambredesrepresentants.ma/fr/AdoptionPLF27L1 + text page: whole bill adopted in first reading 2026-11-14, 179 / 126 / 0, transmitted to Chambre des conseillers (second reading at the Chambre des representants if amended there). Deposited 2026-10-20, presented 2026-10-23. Committee report (1erepartieUP_0.pdf SHA-256 9b819b5d6d43c329…, p4): 287 amendments, 59 accepted, 116 rejected, 112 withdrawn; committee vote 23 / 17 / 0. No adopted-text PDF online; final wording of amended part-1 articles in report part 2 (2emepUP2_0.pdf f983ee219d6e9352…, p725-790), compared with deposited text (01- Projet loi de Finances 2027_Fr_0.pdf 5794a1cca7423fd0…).
- IR (impot-revenu-exoneration-60000-dirhams): CGI art. 73-I target barème (0-60 000 exempt, 10/20/30 %) and 247-XXXXVII transitional tables 2027-2030 identical to deposited text -> unchanged.
- Amazigh (amazighe-fonds-deux-milliards): art. 13 amended, purpose clause only (adds "effective and practical implementation of LO 26.16 and provide the necessary financial resources"); account name, ordonnateur, credit/debit unchanged, no amount in the article (2 bn DH figure comes from the Note de presentation) -> note still accurate.
- Other 6 notes (aide sociale directe, pension minimale, pension veuve, soins primaires, transferts regions, transport scolaire): not bill articles, no hit in amended-article list -> unchanged.
- Result: no data edits; notes saying "pas encore adopte" stay true (first reading only).
### [2026-11-18] EXECUTE — Decree 2.26.838: sgg.gov.ma/arabe/BulletinOfficiel.aspx (Chrome; direct AJAX call blocked by auto-mode classifier, not retried): newest 7559 (2026-11-09), then 7558 (11-05), 7557 (11-02), 7556-bis (10-30) -> no issue after the 11-12 council, decree unpublished. Web search: press only, no BO reference.
### [2026-11-18] BRAINSTORM/PLAN — item 3 basic-ftp: #101 had all 8 checks green and was closed manually by the user 2026-11-14 (no comment), not a CI failure. Upstream get-uri 8.0.2 (2026-11-16, < 7-day release age) depends on basic-ftp ^6.2.4; we are pinned to get-uri 6.0.5 via puppeteer > proxy-agent 6.5.0. User pick A: redo the override. Plan confirmed.
### [2026-11-18] EXECUTE — branch fix/deps-basic-ftp-2: pnpm.overrides basic-ftp@<6.2.4 -> ^6.2.4 (resolves 6.2.6). Same unrelated drift as #101 (legacy-javascript 0.0.3 -> 0.0.4) reverted; lockfile diff basic-ftp only; frozen install OK.
### [2026-11-18] SHIP — pushed fix/deps-basic-ftp-2, PR #104 (commit 7 basic-ftp override). Status: CI red on Security scans.
### [2026-11-18] CI — #104 run 44269333138 RED: Trivy (SCA) HIGH picomatch 4.0.7 CVE-2026-112366 (no fixed version; Trivy DB refreshed today, main has the same picomatch -> main would fail too). All other 10 checks green. Prod path per pnpm why --prod: next-intl > @parcel/watcher > picomatch.
### [2026-11-18] DECISION — blocker options A narrow .trivyignore / B wait / C lower gate; user pick A, on the same PR. Added .trivyignore (CVE-2026-112366 exp:2026-12-18, justification) + --ignorefile /src/.trivyignore in ci.yml Trivy step. Local Trivy run stopped (too slow on OneDrive mount); CI is the check.
### [2026-11-18] CI — #104 run 44272939205 GREEN (11/11 incl. Security scans with .trivyignore, Lighthouse, real-data smoke). PR body updated. User merges.
### [2026-11-18] [SHIP] — fix/deps-basic-ftp-2 (#104: c64fe3f basic-ftp override + 2be0be2 Trivy ignore), logs branch chore/logs-2026-11-18 pushed. Status: complete. Note: main will go red on Trivy until #104 is merged.
### [2026-11-18] EXECUTE — item 4 research: HCP since 09-15: tourism satellite account (10-20), IPC Sept (10-22), labour Q2 analysis (10-23), EMO Q3 2026 (11-03) -> no annual 2026 figure for activite-femmes / croissance / emploi; nothing on Gini or poverty. madkhoul: only draft decree 2.26.838 (post-mandate, unpublished). RSU unchanged (achieved). PISA 2025 (OECD, 2026-09-08): Morocco country note (below OECD avg in all 3, lower than 2022 in maths and reading, Level 2+: maths 16 %, reading 13 %, science 23 %); Volume I chapter 2 comparison table: science 358, 82 of 91 systems higher, 8 not significantly different. Gap: 2026-09-22 check missed PISA 2025.
### [2026-11-18] EXECUTE — branch chore/data-2026-11-18: evidence not_achieved on education-top-60-mondial (source OECD chapter, archive web/20261104162528; Wayback save returned 520, existing snapshot used), lastVerified 2026-11-18 on 8 entries, oecd.org on allowlist. catalogue:validate 0 errors, 5 warnings (V-13 8->0, V-14 6->5).
### [2026-11-18] [SHIP] — pushed chore/data-2026-11-18, PR #105 (6e1fdf2). Status: complete pending CI.
### [2026-11-18] CI — #105 run 44344043318: 10/11 green, Security scans RED on picomatch CVE-2026-112366 only (main lacks .trivyignore; fixed by #104). Action: user merges #104, then update #105 branch (gh pr update-branch 105) and re-check CI.

### [2026-11-18 18:10] [CI] — #105 green after #104 merge
- Summary: #104 merged 17:42; `gh pr update-branch 105` pulled the picomatch .trivyignore into #105. Run 44361773729: 11/11 green (Security scans now pass).
- Status: #105 ready for merge

### [2026-11-18] UNDERSTAND/BRAINSTORM — Item 5 (9 entries due 2026-12-08)
- agriculture.gov.ma, emploi.gov.ma, anapec.ma all HTTP 200 today (were unreachable/empty on 11-03). Standard track: data curation, one data PR. User picked B. PLAN pending confirmation.

### [2026-11-18] PLAN — Item 5 confirmed by user
- Batch 1: read emploi.gov.ma, anapec.ma, agriculture.gov.ma for the 9 entries -> worksheet .verification/reverification-2026-11-18.md, report only. Batch 2: data PR (anapec.ma allowlist, evidence or lastVerified), validate/test/e2e, CI.
### [2026-11-18] HANDOFF Orchestrator -> Security/DBA curation: batch 1 read-only sweep of 3 sites for 9 entries; data edits gated on user review.
### [2026-11-18] EXECUTE — Item 5 batch 1: 3 sites + ONSSA read for 9 entries. 1 evidence candidate (semis direct, 540 000 ha programmed 2026-2027, agriculture.gov.ma 2026-11-10); 8 lastVerified only. anapec.ma: nothing after 2026-04 -> allowlist addition not needed. Worksheet .verification/reverification-2026-11-18.md. No Wayback copy of the article. Awaiting user review.
### [2026-11-18] EXECUTE — Item 5 batch 2: user approved (1 evidence + 8 lastVerified, no anapec.ma). Wayback save of the agriculture article failed (520, 523) -> archiveUrl omitted (schema optional; empty string fails V-1). Evidence dated 2026-11-10 (publication), as other 2026-2031 in_progress evidence. Commit 8aca053.
### [2026-11-18] [SHIP] — Item 5: PR #106 (chore/data-2026-11-18-b) pushed
- Summary: semis direct in_progress evidence + lastVerified 2026-11-18 on 9 entries. CI 11/11 green.
- Status: complete, awaiting user merge
- Note: new Dependabot alert #18 (minimatch, moderate, development scope, fix 11.0.1) seen on push -> backlog.
### [2026-11-18] [CI] — #105 reopened
- User closed #105 after seeing the stale 16:10 failing run (latest run 17:43 was green). User merged #106 (main CI green, a5b1780). Reopened #105, update-branch onto main with #106: CI 11/11 green, mergeable.
### [2026-11-18] [CI] — main after #105 merge: CI green (9c1e4f8). #104, #105, #106 all on main.
### [2026-11-18] UNDERSTAND — EMO vs ENE series rule (Standard: data policy, no code)
- HCP note EMO T3 2026 (hcp.ma attachment 2928207, 2026-11-03), footnote 1: "Les résultats de l'EMO ne sont pas directement comparables à ceux de l'ENE". New concepts (emploi contre revenu, chômage strict, taux de participation), sampling frame RGPH 2024, 135 000 households/yr. No back-cast or bridge published. EMO T3 2026: chômage strict 10.5 %, women participation 18.1 %.
- Programme 2026-2031 p.130 states targets (women "نسبة النشاط الاقتصادي" 21.2 %, unemployment 7 % in 2031, ~1 M jobs) without naming the series; wording is ENE-era.
- Affected: 2026-2031 chomage-sept-pourcent-2031, activite-femmes-21-pourcent, emplois-un-million, neet-moins-50-pourcent; 2021-2026 activite-femmes-trente-pourcent, emploi-million-postes (V-14 waiting on "annual 2026", which will be EMO).

### [2026-11-24] BRAINSTORM — EMO vs ENE: user picked A (Standard track: data policy + 2 data entries)
### [2026-11-24] PLAN — EMO vs ENE confirmed by user; emploi-million-postes -> partial (user pick), activite-femmes-trente-pourcent -> not_achieved. Batch 1: curation-guide rule + 2 verdicts on chore/data-2026-11-24. Batch 2: verify + PR.
### [2026-11-24] HANDOFF Scrum Master -> DBA/curation: write the rule and 2 evidence entries (FR+AR), sources HCP 2025 annual + EMO T3 2026 footnote.
### [2026-11-24] EXECUTE — chore/data-2026-11-24 f3be03d: curation-guide series-break rule; activite-femmes-trente-pourcent not_achieved, emploi-million-postes partial. Source HCP EMO T3 2026 note (footnote 1 checked in attachment 2928207, archive web/20261111124349); HCP 2025 annual re-read (19 %, 193 000).
### [2026-11-24] [SHIP] — EMO vs ENE: PR #109 (chore/data-2026-11-24, f3be03d)
- Summary: series-break rule + activite-femmes not_achieved + emploi-million partial. CI run 45363943402 all green (11/11 + Vercel).
- Status: complete, awaiting user merge

### [2026-11-26] UNDERSTAND — backlog sweep, 8 items (Standard: deps + ops checks, no data change)
### [2026-11-26] BRAINSTORM — user asked to do all items; dependency fixes follow existing convention (pnpm override, .trivyignore review), no alternatives worth a gate.
### [2026-11-26] PLAN — 1 log #109 (already merged); 2 Vercel usage; 3 Wayback SPN; 4 picomatch; 5 minimatch override; 6-8 external-status checks. One PR fix/deps-minimatch-picomatch.
### [2026-11-26] HANDOFF Scrum Master -> DevSecOps: minimatch override + picomatch .trivyignore review; Deployment: Vercel usage.
### [2026-11-26] EXECUTE — results
- #109 merged earlier (5463b31), logs #110 merged (300699f).
- #92 Vercel usage Oct 27 - Nov 26: Fast Data Transfer 1.8 GB / 100 GB (threshold 70 GB, SDR-5 fallback not needed); origin 111 MB / 10 GB; 45K function invocations.
- Wayback SPN for agriculture.gov.ma campaign article: 2 tries, both HTTP 504 (target did not answer the crawler; page loads from Morocco). archiveUrl still empty on semis direct evidence.
- picomatch: GHSA-fc5q-39xc-vjpf withdrawn 2026-11-18 (GitHub + OSV); NVD CVE-2026-112366 still "Awaiting Analysis". Removed .trivyignore entry; CI Trivy confirms.
- Dependabot #18: pnpm override minimatch@>=7.0.0 <11.0.1 -> ^11.0.1 (10.2.6 -> 11.0.9, typescript-estree dev path; upstream 8.74 already uses ^11.0.1).
- PLF 2027: Chambre des conseillers still examining (22-day limit ~2026-12-06); no final adoption. 8 notes unchanged.
- Decree 2.26.838: BO AR newest 7560 (2026-11-12, has 2.26.806-808), FR newest 7559-bis; 2.26.838 not published.
- V-14 x3: waiting on HCP annual ~Feb 2027, no action.
### [2026-11-26] [CI] — PR #111 run 45791400560: 11/11 green (Security scans incl. Trivy pass without picomatch ignore).
### [2026-11-26] [SHIP] — deps: PR #111 (fix/deps-minimatch-picomatch)
- Summary: minimatch override (Dependabot #18), withdrawn picomatch CVE ignore removed, #92 closed (Vercel 1.8/100 GB).
- Status: complete, awaiting user merge

### [2026-11-26] UNDERSTAND — archive for agriculture.gov.ma campaign article (Standard, user picked archive.today)
### [2026-11-26] BRAINSTORM — A archive.today (user pick), fallback B local PDF + SHA-256 (user "yes"), C retry later.
### [2026-11-26] PLAN — A: archive.ph capture + V-7 allow archive.ph; if capture fails, B per .sources convention, drop rule change.
### [2026-11-26] HANDOFF Scrum Master -> DBA/curation: archive provenance for semis direct evidence.
### [2026-11-26] EXECUTE — A failed: archive.ph wip/y1SrS ended "Not Found (yet?)", search "No results" (crawler gets no answer, same as Wayback 504). V-7 archive.ph change written + tested (283 pass) then discarded, not committed. B: user saved PDF via Chrome print; .sources/agriculture-campagne-2026-2027-beni-mellal-2026-11-26.pdf 972 598 B, SHA-256 d8da2c84b252b5c731c107ba0f3ac587f9eefc600026ec845a6484168772dfd2; text matches evidence (540 000 ha 2026-2027, 1 M ha 2030, dated 10/11/2026). archiveUrl stays empty (V-7 accepts web.archive.org only). Main CI green after #111 merge (run 45792846741); Dependabot #18 still open pending rescan.
### [2026-11-26] [SHIP] — logs: archive fallback (chore/logs-2026-11-26)
- Status: complete, logs-only PR

### [2026-11-27 10:00] [QUICK] — Dependabot #18 check + Wayback retry agriculture article
- Specialist: devops-devsecops / curation
- Understand: confirm Dependabot #18 auto-closed; retry public archive for semis direct evidence URL.
- Approach: gh api alert 18; Wayback availability API + one SPN submit (site now answers 200 locally).
- Result: #18 state=fixed (2026-11-26T09:38Z). Wayback: no snapshots; SPN -> 523 (IA crawler cannot reach origin). Local PDF + SHA-256 remains provenance; archiveUrl stays empty. No further retries planned.
- Verify: API responses read directly; no code changed.

### [2026-11-27] UNDERSTAND — 45-day re-verification 2026-2031 (Standard)
- Finding: "due 12-08" deadline is stale. All 57 entries were re-verified early (43 on 11-02, 4 on 11-03, 1 on 11-13, 9 on 11-18). Freshness (V-13, > 45 d) first fires 2026-12-17 (43 entries), then 12-18 (4), 12-28 (1), 01-02 (9). Nothing is stale today.
- Awaiting user pick on timing.

### [2026-11-27] BRAINSTORM — re-verification timing: user picked A (defer + combine with PLF 2027).
### [2026-11-27] PLAN — re-verification: start ~2026-12-08 (after PLF final vote ~12-06). Batch 1 PLF 2027 8 notes + 47 entries due 12-17/18; Batch 2 remaining 10 (due 12-28 / 01-02). No work today; nothing to execute/verify/ship for this item.

### [2026-11-27] [QUICK] — BO check for decree 2.26.838
- Specialist: dba/curation
- Understand: has decree 2.26.838 (direct social aid 500 -> 600 DH, toward 1 000 DH 2031) been published in the BO?
- Approach: sgg.gov.ma/arabe/BulletinOfficiel.aspx via Chrome (list is JS-rendered; curl gets empty table); new issues since last check: 7561 (2026-11-16), 7562 (2026-11-19). PDFs fetched to scratchpad, pdftotext, grep act numbers.
- Result: 2.26.838 not in 7561 or 7562 (also no 2.23.1067 / law 58.23 reference). 2026 acts present: 2.26.815/821/822 (ministers' remits, cited), 1.26.91 (appointments), 3.60.26 (signature delegation) -> nothing catalogue-related. No data change; aide-sociale-directe-1000-dirhams stays as is.
- Verify: text extraction clean (issue headers + act numbers readable); advice only, no code changed.

### [2026-12-02 10:10] CI — PR #115 (logs only) RED: Security scans / pnpm audit critical
- GHSA-ghv9-86vm-4v8m cross-spawn >=7.0.0 <7.1.0 (command injection on Windows, batch files). Path: eslint 9.39.5 -> cross-spawn 7.0.6 (dev only). Patched 7.1.0+ (latest 7.x: 7.1.2). Not caused by this PR; new advisory affects main too. Awaiting user pick on fix.
### [2026-12-02] BRAINSTORM — cross-spawn fix: user picked A (override). Awaiting PLAN confirmation.
### [2026-12-02] PLAN — cross-spawn override: confirmed by user (branch fix/deps-cross-spawn, override ^7.1.0, verify, PR).
### [2026-12-02] PLAN — cross-spawn override: confirmed by user (branch fix/deps-cross-spawn, override ^7.1.0, verify, PR).
### [2026-12-02] EXECUTE — cross-spawn override attempted: pnpm kept 7.0.6 (release-age gate); package.json reverted, nothing committed on fix/deps-cross-spawn. Paused per decision A until 2026-12-05 18:48Z.

### [2026-12-05 20:30] [UNDERSTAND] — cross-spawn GHSA-ghv9-86vm-4v8m fix
- Track: Standard (security dependency fix, ends in a push). Lead: DevOps/DevSecOps. No new env vars.
- Scope: pnpm override only; PR #115 unblocks after merge.

### [2026-12-05 20:30] [BRAINSTORM] — cross-spawn fix
- Already decided 2026-12-02 (decisions.md): A pnpm override, waited for release-age window. No re-litigation.

### [2026-12-05 20:35] [PLAN] — cross-spawn fix
- 3 batches: fix (branch, override, install) / VERIFY (audit, lint, typecheck, tests+coverage) / SHIP (PR, CI green, user merges, rebase #115). User confirmed: "start".

### [2026-12-05 21:15] [SHIP] — cross-spawn override ^7.1.0 (GHSA-ghv9-86vm-4v8m)
- Summary: fix/deps-cross-spawn @ 8268bf5 pushed -> PR #116. Awaiting user merge.
- CI: PR #116 all 11 checks GREEN incl. Security scans (first push hit a transient DNS error, retry ok).
- Status: complete (merge pending)

### [2026-12-05 21:05] [SHIP] — logs PR #117 (supersedes closed #115)
- #115 closed by user 20:47Z; reopen refused after force-push, so new PR #117 from chore/logs-2026-12-02 @ 29d74f8.
- CI: PR #117 all 11 checks GREEN incl. Security scans. MERGEABLE. Awaiting user merge.
- Calendar reminder created: 2026-12-06 10:00 UTC, cross-spawn 7.1.1 follow-up steps.
- Status: complete (merge pending). Entry uncommitted, goes in next session's logs PR.
- [2026-12-05 21:10] PR #117 merged by user.

### [2026-12-15] SESSION_START — resume from 2026-12-05; Standard track, deps security
- [UNDERSTAND] pnpm audit shows 8 advisories (0 critical; CI gate is critical-only so main green). Decision -> decisions.md.

### [2026-12-15 12:30] [SHIP] — fix/deps-audit-2026-12-15 -> PR #118
- Overrides: cross-spawn ^7.1.1, ws ^7.5.14/^8.23.0, minimatch ^11.0.10. Audit 8 -> 4 (rest = @lhci chain).
- CI: PR #118 all 11 checks GREEN incl. Lighthouse (ws consumer) and Security scans (run 49513317166). Awaiting user merge.
- Housekeeping: merged branches fix/deps-cross-spawn, chore/logs-2026-12-02 deleted locally (remote already auto-deleted).
- Status: complete (merge pending). Entry uncommitted, goes in next PR.

### [2026-12-15] UNDERSTAND — PLF 2027 final adoption + re-verification Batch 1 (Standard, data)
- Official: chambredesrepresentants.ma bill page PLF n° 60.26: 1st reading adopted 2026-11-14 (179/126/0); 2nd reading (23 texts from Chambre des conseillers, transferred 12-04) adopted in plenary 2026-12-07 (191/128/8). Final parliamentary adoption done; promulgation / BO publication not yet checked.
- Sources: 2nd-reading text Projet_loi_Lec_2_60.26_0.pdf, report RapportL2-PLF2027_0.pdf (not yet read).
- Scope: 8 in_progress notes (2026-2031) saying "pas encore adopté" + 47 entries V-13 due 12-17/18. 2021-2026 verdicts (Awrach, préscolaire) cite PLF Note figures, not adoption status.
### [2026-12-15] PLAN — PLF 2027: B1 adopted-text check (8 measures, BO), B2 re-verify 47, checkpoint worksheet, B3 data PR. User confirmed.
### [2026-12-15] EXECUTE — PLF B1: adopted-text check
- 2nd-reading AR text (scanned, read as images): CGI 73-I unchanged (60 000 exempt, 10/20/30); 247-XXXXVII 60 000 exempt 2027-2030; art. 8-9 regions 5 % IS/IR; art. 13 amazighe fund from 2027-01-01. Loi de finances 2027 not in BO (newest 7568-bis 12-11).
- Found: decree 2.26.838 published BO 7567 (2026-12-07) p. 8986: minimum direct social aid 600 DH. Wayback 20261215140316.
- Worksheet .verification/reverification-2026-12-15.md (Batch 1). Wayback SPN 520 for chambredesrepresentants.ma.
### [2026-12-15] EXECUTE — PLF B1 (corrected): Loi de finances 2027 published BO 7568 bis (2026-12-11), dahir 1.26.95; art. 73-I p. 9544, 247-XXXXVII p. 9554-9555, art. 8-9 p. 9569, art. 13 p. 9570 confirmed. Wayback 20261215140447. Worksheet Batch 1 rewritten. Proposal: 3 new evidence entries (IR, amazighe fund, decree 2.26.838); decision A/B on 6 old notes pending user.
### [2026-12-15] EXECUTE — PLF B2: sweep 11-26 -> 12-15 for 47 entries
- BO 7563-7568 bis TOC; cg.gov.ma councils 11-26, 12-03, 12-10 + Conseil des ministres 12-14 (slug URLs; node ids stop at 13118); homepages HCP, MEN, santé, MHPV, équipement, maroc.ma, tourisme, emploi.
- A: pension-veuve (bills 067.26 CMR + 069.26 CNSS, 100 % survivors, council 12-03, Wayback 20261215140820). B: pension-minimale (067.26/070.26 minimum raisable by decree, no amount); tourisme 17.4 M end Oct. 7 partial (industry, transport, digital, energy, investment).
- Checkpoint: worksheet ready for user review; no data edits.

### [2026-12-16 09:25] [EXECUTE] — data moved to chore/data-2026-12-15
- PR #118 merged 2026-12-16 08:44Z. Branched from origin/main 8174aa7; stash applied cleanly (first `stash -u` failed on a locked empty tests/unit/, retried without -u; backup stash kept until merge).

### [2026-12-16 09:45] [SHIP] — PR #119 chore(data): PLF 2027 re-verification 2026-12-15
- Pushed chore/data-2026-12-15; CI 11/11 green (catalogue, e2e, real-data smoke, lighthouse, security, coverage gate, Vercel). OPEN awaiting user merge.

### [2026-12-16 10:00] [UNDERSTAND] — re-verification Batch 2
- "10 due 12-28/01-02" = aide-sociale (already re-verified 12-15) + 9 entries from 2026-11-18 (agriculture/employment, V-13 on 2027-01-02). Also pending: 7 partial (last verified 11-02/11-03, V-13 from 2026-12-17) and 8 entries from 2021-2026 (V-13 since 11-30/12-11). 3 V-14 on 2021-2026 wait for HCP annual data (~Feb 2027).
- BRAINSTORM: scope options A (9) / B (9+7) / C (9+7+8) presented; awaiting user pick.

### [2026-12-16 10:15] [PLAN] — re-verification Batch 2 (16 entries), awaiting user confirmation
- Window: BO and councils through 2026-12-16 (12-15 sweep covered up to BO 7568 bis / council 12-10 / ministers 12-14); ministry sites for the 16 entries, with no date limit since each entry was last verified.
- Steps: 1) read commitment text 2) read sources (web-fetch, Wayback for cg.gov.ma) 3) worksheet .verification/reverification-2026-12-16.md with A/B/no change 4) user approves edits -> apply, validate/test, VERIFY, PR, CI.
### [2026-12-16 10:20] [EXECUTE] — PLAN confirmed by user; start reading the 16 entries

### [2026-12-16 11:00] [EXECUTE] — Batch 2 sources read (6 web-fetch readers); worksheet .verification/reverification-2026-12-16.md
- 1 B (premiere-experience: minister 12-07, 100 000/yr under "أول عقد شغل", announcement), 0 A, rest no change. 5 still partial (apprentissage, guichet, renouvelables, aéroports, Jorf Lasfar).
- Unreadable by fetch: BO listing (JS), OFPPT (timeout), AMDIE (403), invest.gov.ma (TLS), ONDA (403), mtl.gov.ma (DNS), mem.gov.ma (timeout), anp.org.ma (JS).

### [2026-12-16 11:40] [EXECUTE] — Batch 2 browser pass (user's Chrome)
- BO: no issue after 7568-bis (gap closed). ANP and AMDIE read, nothing relevant. ONDA (Cloudflare bot check, not completed), mem.gov.ma and ofppt.ma (do not load) still unread.
- Result: 13 checked/no change, 3 partial (aeroports, energies-renouvelables, apprentissage). Proposed: lastVerified 2026-12-16 on 13; awaiting user approval.

### [2026-12-16 12:20] [SHIP] — PR #120 chore(data): re-verification batch 2, 2026-12-16
- Pushed chore/data-2026-12-16; CI 11/11 green. OPEN awaiting user merge. Dependabot #26 (glob <=14.0.5, medium, dev) open since 12-05.

### [2026-12-17 09:05] [UNDERSTAND] — dev dependency security bump
- Standard track (ship). Open Dependabot: #30 vite 8.3.4 critical (GHSA-p4f5-76q4-ffq7, dev server RCE, >=8.3.0 <8.3.7, direct devDep + vitest peer), #26 glob 7.2.3 medium (@lhci/cli 0.15.1 -> chrome-launcher 0.13 -> rimraf 3). Fixes: vite ^8.3.8, @lhci/cli 0.17.0. No env vars.

### [2026-12-17 09:15] [PLAN] — dev dependency security bump (option A), confirmed by user
- B1 branch fix/deps-vite-lhci, bump vite ^8.3.8 + @lhci/cli 0.17.0, pnpm install. B2 lint/typecheck/test+coverage/audit (Lighthouse via CI, local Windows build issue). B3 commit, push, PR, watch CI.

### [2026-12-17 09:30] [EXECUTE] — bumps applied
- vite 8.3.4 -> 8.4.2 (^8.3.8), @lhci/cli 0.15.1 -> 0.17.0 (glob 7.2.3 removed from tree), override semver@>=6.0.0 <6.3.2 -> ^6.3.2 (added with user approval).

### [2026-12-17 09:50] [SHIP] — PR #122 fix(deps): vite 8.4.2, @lhci/cli 0.17.0, semver override
- Pushed fix/deps-vite-lhci; CI 11/11 green (lighthouse passes on lhci 0.17.0). OPEN awaiting user merge. Closes Dependabot #30 (critical) + #26 on merge.
- Status: complete

### [2026-12-17 10:00] [UNDERSTAND] — retry 3 partial sources (Standard, continuation of Batch 2)
- aeroports (ONDA, mtl.gov.ma), energies-renouvelables (mem.gov.ma), apprentissage (ofppt.ma). Window: since each entry's lastVerified (11-03 / 11-18). BRAINSTORM/PLAN: same method as Batch 2 browser pass (user picked "yes"): read in user's Chrome, record in worksheet, propose edits for approval.

### [2026-12-17 10:30] [EXECUTE] — retry pass: mem.gov.ma read; ONDA, mtl.gov.ma, OFPPT still unreadable
- energies-renouvelables: mem.gov.ma 11-03 to 12-09 read (4 full, rest titles), no figure -> checked, no change. aeroports: ONDA Cloudflare check (not completed), mtl.gov.ma no page. apprentissage: ofppt.ma down. Worksheet section "Retry pass 2026-12-17".

### [2026-12-17 11:15] [EXECUTE] — ONDA read after Cloudflare check cleared on its own
- Communiqués de presse 2026: newest 10-23, nothing since aeroports lastVerified 11-03. mtl.gov.ma still down. Proposed to user: aeroports -> checked, no change (replaces option C).

### [2026-12-17 11:50] [SHIP] — PR #123 chore(data): re-verification retry pass, 2026-12-17
- Pushed chore/data-2026-12-17; CI 11/11 green. OPEN awaiting user merge. energies-renouvelables + aeroports lastVerified 2026-12-17.
- Status: complete
