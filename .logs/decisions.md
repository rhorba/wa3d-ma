# Decision Log
<!-- Tracks architecture decisions, approach selections, tool choices -->
<!-- Format: ### [YYYY-MM-DD HH:MM] ARCHITECTURE/APPROACH/TOOL — Title -->

### [2026-09-18] APPROACH — Foundation docs: BRAINSTORM presented
- 🟢 lean 10-doc chain, single review · 🟡 3 grouped review rounds · 🔴 per-doc gates + design loop. Recommended 🟢 (6 days to embargo lift).
- Awaiting user pick (gate).

### [2026-09-18] APPROACH — Foundation docs: 🔴 COMPREHENSIVE chosen
- Per-doc approval gate for all 10 docs + design-loop critic pass on UX/UI (rendered wireframes).
- Domain not owned yet → NEXT_PUBLIC_SITE_URL placeholder https://wa3d-ma.vercel.app until a domain is bought.


### [2026-09-21] APPROACH — PRD §9 open questions resolved
- Status defs kept as drafted · Méthodologie page kept · own translation allowed, labelled "traduction Wa3d" · corrections via GitHub issues (no email; new env NEXT_PUBLIC_REPO_URL). PRD → v1.1, awaiting final approval.

### [2026-09-21] ARCHITECTURE — Embargo: dataset on branch data/2021-2026 (SDR-3 option b)
- Merge only after user verification AND >= 2026-09-24. main carries engine + fictional fixtures.
### [2026-09-21] ARCHITECTURE — Data model additions proposed (ADR-9)
- quote.{fr,ar}.provenance (original|official_translation|wa3d_translation) + commitment.lastVerified. DBA to finalise.
### [2026-09-21] ARCHITECTURE — Home = newest published mandate (ADR-10); next-intl static, no middleware (ADR-5)

### [2026-09-21] SECURITY — CSP script-src unsafe-inline (SEC-D1)
- SSG forbids nonces; compensating controls: no input, text-only rendering, no 3rd-party scripts, connect-src self, form-action none.

### [2026-09-21] APPROACH — Sprint 1 delivery: 🔴 PR per story (user choice)
- 12 branches/PRs, each CI-gated and squash-merged. Options offered: 🟢 one PR, 🟡 PR per epic with CI first (recommended), 🔴 PR per story.

### [2026-09-21] SECURITY — archiveUrl restricted to web.archive.org (within V-7 / SEC-3 intent)
- Otherwise a "Copie archivée" link could point anywhere. Flagged to user.

### [2026-09-21] APPROACH — V-16 enforced only for the real catalogue (data/)
- Fixtures are fictional and include a 2021-2026 mandate; CI E2E builds them. CatalogueInput.enforceEmbargo=true only when dataDir is data/. Invalid-rule catalogues are generated in a temp dir by the integration test instead of committed invalid/<rule>/ folders (same coverage, cannot drift from the valid base).

### [2026-09-21] APPROACH — Reference lists v1 approved by user (Story 4.1)
- official-domains: v0 + anapec.org, cnss.ma, one.org.ma, ondh.ma, cese.ma. banned-words: v0 + FR décevant, encourageant, ambitieux, remarquable, insuffisant / AR مخيب، مشجع، طموح، ملحوظ، غير كاف, plus their feminine/plural forms (whole-word matching needs them; "غير كافية" slipped through in the test). Archives: web.archive.org only (confirmed).

### [2026-09-21] APPROACH — Sprint 2: 🔴 PR per story (user choice); NFR-1 budget = total <= 130 KB, island <= 15 KB (user choice)
- PRD NFR-1 to be updated in the Lighthouse story (3.3).

### [2026-09-21] AUDIT — setup for 3.4/3.5 (user asked to audit, "all permissions")
- OK: all commits noreply; secret scanning + push protection on. Unknown: 2FA + email privacy (gh token lacks user scope; user can run gh auth refresh -s user). To do in 3.4: dependabot security updates, private vuln reporting, branch protection, squash-only + delete branch on merge. Vercel CLI not logged in: user runs vercel login at 3.5.

### [2026-09-22] APPROACH — List markup grouped by theme, flattened by CSS when the island is active
- One DOM: theme sections (no-JS fallback, UX) become display:contents with row order = programme index once the filter island marks the list enhanced (2.3), giving the approved flat programme-order list. Themes ordered by first appearance in the programme.

### [2026-09-22] DECISION — Story 3.3 BRAINSTORM: 🔴 separate lighthouse job + island size script (user choice)

### [2026-09-22] DECISION — Story 3.3: fonts subset (scripts/subset-fonts.sh, ~-50% Arabic), not preloaded, wordmark-only Naskh face, AR H1 Naskh 700 -> 400 and 700 file dropped (user choice; UI §2 updated). Perf decided by CI numbers.

### [2026-09-22] DECISION — Story 3.3: font-display optional instead of swap (no layout shift; slow first visits may show system fonts) (user choice)

### [2026-09-22] DECISION — Story 3.4 BRAINSTORM: branch protection strict + up-to-date, admins included, 0 reviews (user choice)

### [2026-09-22] DECISION — Story 3.5 BRAINSTORM: Vercel project via dashboard import by user (user choice); PLAN shared: user imports + env vars, I verify URL/headers/embargo, docs via PR.

### [2026-09-22] DECISION — Fonts: plain @font-face from public/fonts (versioned .v1, Cache-Control immutable), React preload() per locale (FR 4 files ~55 KB, AR 6 files ~105 KB), display optional kept (user choice)

### [2026-09-22] DECISION — Sprint 3 BRAINSTORM (user choices): I find the Oct 2021 programme (official FR+AR, archived); pilot ~15 flagship commitments across 9 themes, then grow; I draft entries + evidence, user verifies (4.4); mandate end stays placeholder 2026-09-23 until the next government is appointed (later data PR).

### [2026-09-22] DECISION — Sprint 3 pilot approved by user: 16 commitments from the official AR programme (cg.gov.ma PDF, 86 p.): p.24 ten flagship (#1-#10), p.50 AMO, Madkhoul al-Karama, family allowances, RSU, family medicine/hospital networks, p.68 Awrach 250,000 jobs, p.79 water. Housing: no commitment in the programme (theme stays empty). Quotes: AR original, FR wa3d_translation (no official FR version found).

### [2026-09-22] DECISION — Mandate-end commitments show their latest official status at launch (e.g. En cours with the latest official figures); they are settled (Réalisé / Partiellement / Non réalisé) only when official full-period data is published; V-14 flags them monthly until then (user choice).

### [2026-09-22] DECISION — Launch timing: user asked to "launch now"; after the embargo (ADR-3/SEC-8, election 2026-09-23) and missing 4.4 verification were laid out, user chose: launch on 2026-09-24 after their worksheet check. Embargo kept.

### [2026-09-23] DECISION — Batch C BRAINSTORM: 🔴 C (user choice): AR bidi isolation of source titles + citation, FR guillemet no-break, Story 2.8 mandate range shown LTR 2021-2026 on AR pages. User asks Claude to re-check and sign off .verification/.
- [2026-09-24] BRAINSTORM: user chose "go live today" (R1 now; 6 unarchived sources keep live URLs, retry later).
- [2026-09-24] Search Console verification = HTML file in public/ (no code, no env var; meta-tag or DNS not possible/needed on vercel.app). Keep the file permanently.

### [2026-09-26] DECISION
- Approach: Claude drives Chrome (user session) for Search Console + correction form; Wayback retry from shell.

### [2026-10-02] DECISION — BRAINSTORM (user choices): (1) keep the 2026-09-23 placeholder until the full cabinet is appointed by dahir, then one data PR; (2) monthly review: 403 from official domains goes to a separate "blocked, check by hand" list (unit-tested); (3) end-of-mandate verdicts for the 14 overdue commitments start after the end date is set; close #47 with a note.

### [2026-10-04] DECISION — Session scope: batch checks 1-3 (GSC G5 baseline, Wayback retry cg.gov.ma x2, cabinet/2026-2031 programme watch). BRAINSTORM: single option (read-only checks); any data change goes to its own PLAN gate.

### [2026-10-04] DECISION — Indexing: option B (keep ADR-10; home hreflang alternates point to the mandate page; Request indexing on /fr|ar/2021-2026). Fallback: if still not indexed ~2026-10-14, 308 home -> mandate (option A).

### [2026-10-04] DECISION — Wayback: stop retrying the 2 cg.gov.ma URLs; accept local SHA-256 copies as provenance (programme PDF 9401e0c0...143280 already in the 2026-09-22 verification report; node/10717 to be captured).

### [2026-10-06] DECISION — Brand assets: option B (favicon set + static per-locale OG image), mark = "و" (Noto Naskh, ink #1B1B18 on paper #F7F5F0). Chosen by user. Rationale: no favicon/preview card today; share previews matter for a civic site; per-commitment dynamic cards deferred (YAGNI, no share traffic yet).

### [2026-10-06] DECISION — CVE-2026-93749 fix: option A (lockfile-only `pnpm update source-map-js` to 1.2.2, branch fix/source-map-js-cve), chosen by user. Plan: update -> verify (lint/types/tests/coverage/build/trivy-equivalent audit) -> PR -> CI green -> merge -> rebase #52.

### [2026-10-06] DECISION — CVE-2026-93749: option A (wait for the 7-day release-age window; bump source-map-js to 1.2.2 after 2026-10-07 14:08 UTC on fix/source-map-js-cve). Security scans job stays red until then; no merges. Risk accepted: build-time-only DoS on our own CSS source maps. Brand assets proceed on their branch meanwhile.

### [2026-10-14] DECISION
- Session order A -> B -> C: GSC indexing recheck, news check, logs PR. No code planned; PLAN = checks only.

### [2026-10-16] DECISION — Cabinet appointed 2026-10-16 (El Mansouri, oath at Royal Palace). BRAINSTORM: user chose B = (A) end-date data PR: 14 placeholder deadlines 2026-09-23 -> 2026-10-16 with official source, then (B) end-of-mandate verdicts batch per commitment (settle only where official full-period data exists; rest stay V-14 flagged). R4 programme takes priority if published.

### [2026-10-16] DECISION — Batch 2 verdict policy (user): Q1 wait (AMO, protection sociale, préscolaire stay En cours until CdC 2025-2026 / rentrée 2026 data); Q2 allocations = partial; Q3 eau = partial (CdC end-2024 data); Q4 default: entry dated on the day of the finding, the note cites the source and its date; Q5 Gini/pauvreté/PISA wait, yearly review.

### [2026-10-16] DECISION — Q1/Q3 alignment (user chose b): AMO, protection sociale and eau all settled now as partial on Cour des comptes RA 2024-2025 (end-2024 data). Préscolaire (maroc.ma source) keeps waiting for rentrée 2026 figure.

### [2026-10-16] DECISION — Vercel missed prod deploy for #59: user chose C (wait; next merge to main deploys it). Verify prod shows 16/10/2026 after the verdicts PR merges.

### [2026-10-17] DECISION — User approved AR notes for the 4 entries and the split (PR 1 = 4 verdicts now; PR 2 = GST, amazighe, Awrach when official sources are found).

### [2026-10-17] DECISION — PR 2 scope: user chose C (ship GST entry now; amazighe + Awrach stay En cours until an official source is reachable; yearly review). GST AR note shipped on user go-ahead.

### [2026-10-19] DECISION — Awrach (user): A park; stays En cours with V-14 warning, yearly review (ministry performance report / CdC). R4 prep (user): Q1 batch 1 = ~15 flagship commitments; Q2 deadline placeholder 2031-10-16 until next government; Q3 if only an official FR text exists: FR original, AR wa3d_translation.

### [2026-10-20] DECISION — User chose C: logs PR + R4 prep worksheet (press placeholders, nothing on main until official text) + GSC Page indexing recheck today.

### [2026-10-20] DECISION — R4 prep (user): list of 15 approved; deadline 2031-10-16 placeholder for all (explicit years kept in target text); yearly targets #6 #7 #9 = one entry on the full mandate + note "cible annuelle".

### [2026-10-20] DECISION — G5 (user chose A): keep target 33/36 sitemap URLs indexed (>= 90%), move date from 2026-10-24 to 2026-11-21 (pace ~+1/day, Google-side). No code change; next recheck ~2026-10-28.

### [2026-10-21] DECISION — R4 fallback (user, option C): if the official 2026-2031 programme text is not published by 2026-10-22 14:00 UTC, R4 is logged once as missed; the 72 h clock restarts at official-text publication (not the 2026-10-19 speech). No press wording in data/ (FR-5); /{fr,ar}/2026-2031 stay noindex (ADR-10). Checks twice daily (~08:00 and ~18:00 UTC): cg.gov.ma, chambredesrepresentants.ma ProgrammeGouv19102026, chambredesconseillers.ma, sgg.gov.ma.

### [2026-10-21] DECISION — vite GHSA-698v-4r3x-3vcv: declare vite ^8.3.4 as a direct devDependency (peer of vitest) instead of a pnpm override; the override only rewrote the peer range and Dependabot (direct-only) could not update it. PR #65.
### [2026-10-22] DECISION — User chose B: logs PR + pre-match R4 worksheet against the third-party full-text PDF (jarida-tarbawiya.com -> Google Drive). PDF kept in .verification/ only, labelled unofficial; nothing in data/ until official publication (FR-5).

### [2026-10-24] DECISION — Session scope B: housekeeping (#67 rebase) + R4 official-text check. User picked B.

### [2026-10-24] DECISION — R4 clock start = PG-2026-2031.pdf last-modified 2026-10-23 11:04 UTC (node/13059 has no own date; earliest official evidence). Deadline 2026-10-26 11:04 UTC.

### [2026-10-24] DECISION — R4 batch 1 vs official text (user): #4 -> neet-moins-50-pourcent (p.70/92); #6 -> apprentissage-150-200-mille (p.93, yearly note kept); #7 -> premiere-experience-500000-jeunes (~500 000 over 5 years, no yearly note); #1 wording "gradual minimum monthly support"; #12 -> 52% installed electrical capacity by 2030. Language: official text AR only -> AR original, FR wa3d_translation. Batch stays 15; deadline 2031-10-16 for all.

### [2026-10-25] DECISION — Session scope C: batch-2 commitments (2026-2031) + dev-only deps advisories (@vitest/mocker, ip-address) + archive retry for PG-2026-2031.pdf (Wayback first; second archive only with user-approved V-7 rule change).

### [2026-10-25] DECISION — Archive: user tries SPN from own browser, else wait (retry weekly), V-7 unchanged. Page bug: separate fix PR first (+6 on 15 batch-1 origin.page, curation guide states page = PDF index). Batch 2: all 5 approved (1M jobs, unemployment 7%, women activity 21.2%, learnings x2, 26M tourists).
### [2026-10-26] DECISION — Session scope D: news/data sweep (A) + batch-3 2026-2031 commitments (B). Archive workaround deferred to weekly retry ~11-01.
### [2026-10-26] DECISION — Batch 3 (2026-2031): user keeps all 9 candidates; #3 prescolaire-generalise-2028 deadline 2028-12-31 (own horizon, exception to batch-1 rule; others stay 2031-10-16); trimmed quotes (initial connectors dropped, #9 ends at comma) approved. Awrach: option A (one more official-source search: parliament Q&A, ANAPEC) before any verdict.
### [2026-10-26] DECISION — Awrach (2021-2026): user picked A: 2 in_progress entries (2023-02-13 maroc.ma 103 599 beneficiaries 2022; 2023-12-18 maroc.ma Awrach 2 > 60 000) + partial verdict 2026-10-26 (>= 163 599 / 250 000, no later official tally). Separate PR data/awrach-verdict.

### [2026-10-27] DECISION
- User picked C: D1 news sweep first, then batch 4 (2026-2031 alternates).

### [2026-10-27] DECISION
- D1 gate: user picked A: one data PR (Awrach note -> 224 371 official; préscolaire verdict partial 82,3%), archiveUrl empty (no Wayback copy), then batch 4.

### [2026-10-27] DECISION — Batch 4 (2026-2031): user keeps #1-#7 as proposed (separate CHU / ESSP entries; #5 auto title, aero 60% in quote; #6 yearly, one mandate entry); #8 motorways dropped. Deadline 2031-10-16 for all.

### [2026-10-27] DECISION — Batch 5 (2026-2031): user keeps all 6 as proposed (#1 governance; #2 alongside NEET). Deadline 2031-10-16.

### [2026-10-30] DECISION — sprint scope
- User picked D: H2 body-parser override (PR 1) then batch 7 2026-2031 (PR 2: Casablanca port waiting time -50 %, agri GDP 200-250 bn DH 2030, agri exports 50-60 bn DH 2030). Repo-root CV .docx files deleted at user request.

### [2026-11-02] DECISION — scope C: housekeeping + D1 sweep since 2026-10-29 + early re-verification of all 57 2026-2031 entries (ahead of 2026-12-08 deadline).

### [2026-11-13] DECISION
- User picked recommendation: D (sweep since 11-03 + PLF 2027 status) then A (GSC recheck) then B (Wayback retry, close #92). Plan: 3 batches, data edits only if sweep finds programme-related acts, shown to user before PR.
### [2026-11-13] DECISION
- User approved ("yes for all"): (1) evidence entry 2026-11-12 on aide-sociale-directe-1000-dirhams with FR/AR notes as drafted; (2) archiveUrl on 57 origins + 8 PLF sources in the same data PR; (3) basic-ftp bump now in a separate deps PR.

### [2026-11-14] DECISION
- User picked A then B. PLF first-reading vote at the Chambre des representants does not change the 8 PLF notes: update on final adoption, from official sources only.

### [2026-11-18] DECISION — item 4 (8 V-13 entries): user pick B = bump lastVerified on all 8 + settle education-top-60-mondial as not_achieved on PISA 2025 (supersedes 2026-10-16 Q5 "PISA wait" for this entry: PISA 2025 published 2026-09-08 is the last cycle in the mandate; next 2029). User approved adding oecd.org to the V-7 allowlist and the FR/AR notes as drafted.

### [2026-11-18] DECISION — Item 5: re-verify the 9 partially checked 2026-2031 entries
- Options: A ministry sites only / B A + anapec.ma on allowlist / C B + HCP and PLF 2027 programme reports
- Chosen: B (user). anapec.ma allowlist addition to be confirmed at PLAN with the justification text.
- Scope: numerique-100000-jeunes-par-an, apprentissage-150-200-mille, premiere-experience-500000-jeunes, programme-jeunes-deux-millions-2027-2031 (employment); exportations-agricoles-50-60-milliards-2030, pib-agricole-200-250-milliards-2030, semences-nationales-50-pourcent, semis-direct-un-million-hectares-2030, cheptel-vaccination-85-pourcent (agriculture). "Partial" = partially verified on 2026-11-03, not a status value.

### [2026-11-18] PENDING — EMO vs ENE rule: options A (no cross-series comparison; 2021-2026 verdicts on last annual ENE figure; 2026-2031 EMO-to-EMO) / B (A but no figures until bridge or annual EMO ~Feb 2027) / C (A + series field and validator rule). Recommended A. User to pick next session.

### [2026-11-24] DECIDED — EMO vs ENE rule: option A (user)
- Never compare EMO and ENE figures. 2021-2026 verdicts use the last annual ENE figure (2025, HCP 2026-02-03). 2026-2031 compares EMO to EMO. Settles the 2 employment V-14 (activite-femmes-trente-pourcent, emploi-million-postes). The other 3 V-14 (croissance, Gini, pauvrete) are unrelated and stay open.

### [2026-11-27] DECISION — 45-day re-verification timing: A (defer, combine with PLF 2027 pass)
- Options: A defer to ~12-08 and combine with PLF 2027 final-vote update; B 43 entries now; C all 57 now + again after vote.
- Picked: A (user). Rationale: 0 stale today, first expiry 12-17; one source read covers both PLF notes and lastVerified.

### [2026-12-02] DECISION — cross-spawn GHSA-ghv9-86vm-4v8m fix: A (pnpm override)
- Options: A override >=7.0.0 <7.1.0 -> ^7.1.0; B bump eslint; C ignore as dev-only.
- Picked: A (user). Rationale: same pattern as minimatch (#111), smallest change, stays in 7.x.

### [2026-12-02] DECISION — cross-spawn: A (wait for 7-day release-age window)
- pnpm minimum-release-age=10080 blocks 7.1.0 (pub 2026-11-28 18:48Z) / 7.1.1 / 7.1.2. Burst of 5 releases 11-28/29 (incl. 6.0.9, 6.0.10, 8.0.0) argues for keeping the gate.
- Options: A wait until 12-05 18:48Z; B minimumReleaseAgeExclude cross-spawn; C temporary ignore.
- Picked: A (user), same as source-map-js 2026-10-06. Security scans stays red; no merges until fixed. Risk accepted: Windows-only, dev-only path (eslint), no batch spawns, no runtime impact.
### [2026-12-05] DECISION — ship cross-spawn 7.1.0 now; follow-ups
- Picked (user): ship ^7.1.0 now (clears critical GHSA-ghv9); follow-up PR to ^7.1.1 for high GHSA-w3gc after release-age gate (12-05 23:09Z).
- Picked (user): @lhci/cli chain highs (ws, zod, extract-zip unpatched, glob) tracked; separate deps PR next session unless Trivy turns CI red.
### [2026-12-15] DECISION — deps audit 12-15: Balanced (safe overrides now, @lhci chain next PR)
- Audit 12-15: cross-spawn high GHSA-w3gc, ws high GHSA-37g9 (7.x+8.x), minimatch low GHSA-3924 = patchable in-major; zod 3 high, glob 7 moderate, extract-zip high x2 = @lhci/cli dev chain, major jump or no patch.
- Options: Simple (3 in-major overrides) / Balanced (Simple now + @lhci PR next) / Comprehensive (force zod 4, glob 14 under @lhci; likely breaks LHCI).
- Picked (user): Balanced. Release-age gate (7d) means ws resolves 8.23.1 / 7.5.14, not 8.23.2 / 7.5.15.
### [2026-12-15] DECISION — @lhci/cli chain: Balanced (wait for 0.17.0)
- Dry-resolve: 0.16.1 (gate-ok) clears extract-zip x2 + zod 3, leaves glob 7 moderate; 0.17.0 (gate clears 12-16 23:20Z) -> audit 0. Both: Lighthouse 12 -> 13 (score risk vs 0.95 gate, CI decides).
- Options: Simple 0.16.1 now + 0.17 later / Balanced wait, one PR to 0.17.0 / Now: minimumReleaseAgeExclude.
- Picked (user): Balanced. Calendar reminder 2026-12-17 10:00 UTC. Risk accepted until then: dev-only chain, 0 critical, CI green.
### [2026-12-15] DECISION — PLF 2027 adopted (2nd reading 12-07): Balanced
- Options: Simple (reword 8 notes + lastVerified 47) / Balanced (check 8 measures vs adopted 2nd-reading text + report, worksheet, one data PR) / Wait for BO (~12-31).
- Picked (user): Balanced. BO citation added later as a one-line source update.
### [2026-12-15] DECISION — re-verification 12-15 data scope (user)
- Old "pas encore adopté" notes: leave as dated; new facts as new entries (IR, amazighe, decree 2.26.838, pension veuve).
- pension-minimale: no entry until an amount is set by decree/law.
- 7 partial entries: lastVerified stays 2026-11-02 (V-13 from 12-17). 40 + aide-sociale -> 2026-12-15.

### [2026-12-16 10:10] DECISION — re-verification Batch 2 scope: option B
- 9 entries due 2027-01-02 + 7 partial entries (V-13 from 2026-12-17) = 16, all 2026-2031. 8 entries from 2021-2026 deferred.

### [2026-12-16 11:50] DECISION — Batch 2 data edits approved by user
- lastVerified 2026-12-16 on 13 checked entries; 3 partial (aeroports, energies-renouvelables, apprentissage) keep their dates. premiere-experience: no evidence until a decree or formal launch.

### [2026-12-17 09:10] [BRAINSTORM] — dev dependency security bump
- Options: A one PR (vite ^8.3.8 + @lhci/cli 0.17.0), B two PRs, C wider devDep refresh. User picked A.

### [2026-12-17 10:40] [DECISION] — aeroports left partial (option C)
- ONDA Cloudflare / mtl.gov.ma down: aeroports keeps lastVerified 2026-11-03 and goes V-13 stale on 12-19, like the 8 entries from 2021-2026. energies-renouvelables -> lastVerified 2026-12-17 in a small data PR.

### [2026-12-17 11:25] [DECISION] — aeroports checked after ONDA read (replaces option C)
- User approved lastVerified 2026-12-17 on energies-renouvelables and aeroports. apprentissage keeps 2026-11-18.
