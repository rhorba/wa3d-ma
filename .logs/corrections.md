# Corrections & Plan Changes
<!-- Tracks scope changes, pivots, plan adjustments -->
<!-- Format: ### [YYYY-MM-DD HH:MM] SCOPE_CHANGE/PIVOT/REPLAN — Title -->


### [2026-09-21] SCOPE_CHANGE — DB schema v1.1: target.baseline.source
- Found by Brief critic: baseline number had no source (FR-6). Added Source to baseline + V-7 coverage. Needs user re-approval.

### [2026-09-23] CORRECTION — AR "scrambled source title / citation URL" was a misdiagnosis
- Before/after crops: both lines follow correct RTL wrapping (the French name's end, then "، ص. 50"; the date right of the URL). Only real defects: mandate range "2026-2021" (AL + ES + AN bidi rule) and FR guillemets wrapping. <bdi> on source names + citation URL kept as a free safeguard; PR says so.

### [2026-10-16] CORRECTION — Batch 2 split proposed: PR 1 = 4 settled entries (after user AR review); PR 2 = GST, amazighe, Awrach once official sources are found (cg.gov.ma needs manual download).

### [2026-10-20] CORRECTION — PRD G5 "within 30 days of launch" (2026-10-24) -> 2026-11-21 for this launch; threshold unchanged (>= 90%, 33/36). Reason: 16/36 indexed on 10-12 data, crawl pace Google-side.

### [2026-11-18] CORRECTION — PLF 2027 amendment count
- 2026-11-14 SESSION_END said "59 of 291 amendments accepted" (press). Official committee report p4: 287 submitted, 59 accepted, 116 rejected, 112 withdrawn. Whole-bill first-reading adoption (Hespress only on 11-14) now confirmed by chambredesrepresentants.ma.

### [2026-12-15] CORRECTION — "Loi de finances 2027 not in BO" was wrong
- First pass searched BO text for "قانون المالية"; extracted text uses a different alef form ("املالية"), so 0 hits; 7 hits on "60.26" in 7568 bis were overlooked. Table of contents of 7568 bis shows dahir 1.26.95 (2026-12-10) promulgating loi de finances 60.26, p. 9530. Worksheet rewritten on BO basis before any user review or data edit. Lesson: search BO by act number and read the table of contents, not by phrase.

### [2026-12-17 09:25] [SCOPE] — semver override added to dependency PR
- pnpm audit found semver 6.3.1 moderate ReDoS (GHSA-rfgr-cjwv-66j6, published 12-15, dev via eslint-plugin-import, already on main, no Dependabot alert yet). User approved adding one override line to the same PR.
