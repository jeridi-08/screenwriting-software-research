# Progress Log

Update after every ~10 sources and at the end of each work session. A fresh session must be able to resume from this file alone.

## Status

| Task | Status | Sources (unique) | Reddit threads | Checklist | Notes |
|---|---|---|---|---|---|
| 01 features_fd | **complete** | 245 (T1 192, T2 32, T4 12, T3 9) | 0 (Reddit blocked) | ✓ | 199 feature rows, 210 footnotes |
| 02 features_fi | **complete** | 166 (T1 124, T2 21, T3 15, T4 6) | 0 (Reddit blocked) | ✓ | 141 feature rows, 183 footnotes, 11 parity rows |
| 03 features_use | **complete (with logged gap)** | 264 (T3 153, T1 74, T2 37) | 0 Reddit (blocked); 98 non-Reddit threads/sources + 465 reviews | ✓ except Reddit minimum (unmet, site blocked) | 24 useful / 14 useless / 22 bugs; 161 footnotes |
| 04 standout_features | in progress (research wave 1) | 0 | – | – | branch research/04-standout-and-edge |
| 05 screenshot_comparison | research started early (overlaps 04) | 0 | – | – | own screenshot notes done: research/notes/05-screens.md |
| 06 opportunities | not started | 0 | 0 | – | |

## Next step

**Session stopped at the usage limit (2026-12-16 ~19:45).** Resume here:
1. Task 04 slices N (edge-001..099), O (edge-100..199, owned the browser) and P (edge-200..299), and task 05 slices Q (ui-001..099), R (ui-100..199) and S (ui-200..299) were running and were stopped at the limit. Each saved partial work in research/notes/task04/{N-ecosystem,O-competitors,P-verdicts}.md + sources_{N,O,P}.csv and research/notes/task05/{Q-fd-visual,R-rival-visual,S-practice}.md + sources_{Q,R,S}.csv (some files may be missing or short). Check what exists, then re-launch each slice with the same prompt plus "continue from your existing notes/CSV; do not reuse IDs already in it" (prompts are reproducible from research/notes/task04-plan.md and task05-plan.md + research/notes/subagent-brief.md).
2. Then: merge fragments into research/sources.csv → writer drafts output/standout_features.md → fresh reviewer → checklist → merge research/04-standout-and-edge into main. Then task 05 (draft from 05-screens.md incl. measured contrast + slices Q/R/S), then task 06 (seed clusters in research/notes/06-hints-seed.md).

(Context for task 04: tasks 01–03 complete and merged to main; inputs are output/features_fd.md, output/features_fi.md, output/features_use.md and research/notes/for-tasks-4-6.md. Reddit was inaccessible on 2026-12-16 — re-test access first (task 06 depends on it); 8 candidate thread IDs in research/reddit/threads.csv. Create branch research/04-standout-and-edge from main.)

(Older:) Task 01 wave 1 running (official sources A/B/C, see research/notes/task01-plan.md). When they return: merge research/notes/task01/sources_*.csv into research/sources.csv, then launch wave 2 (D: T2/T4 reviews & competitor comparisons, ID fd-300..399; E: Reddit last, fd-400..449) targeted at gaps, then draft output/features_fd.md.

## Session setup (2026-12-16)

- **Project skills found** in `.claude/skills/`: screenwriting-feature-inventory (+ references/feature-taxonomy.md), reddit-user-research, screenwriting-ui-critique (+ references/screenwriter-workflows.md), unmet-needs-discovery. All four present.
- **deep-research**: available as `anthropic-skills:deep-research` (global plugin skill). Used for planning/fan-out.
  - Scope decision: the skill's default output folders (`research_notes/`, `reports/`) conflict with CLAUDE.md's layout. Chose: follow its coordinator → parallel researcher subagents → writer method, but save notes in `research/notes/` and deliverables in `output/`. Project rules (citation standard, sources.csv) take precedence over the skill's generic researcher instructions.
- **Browsing tools**: WebSearch ✓; built-in browser pane (`mcp__Claude_Browser__*`, interactive: click, menus, accordions, JS pages) ✓ — default; Claude in Chrome ✓ available but not used (user's real browser, unnecessary); WebFetch ✓ via subagents / web-fetch agent; curl ✓ (Reddit .json only, per playbook).
- Session scope: tasks 01–03 only. Tasks 04–06 later; material for them goes to `research/notes/for-tasks-4-6.md`.

## Git workflow (user request, 2026-12-16)

Repo initialised 2026-12-16. `main` = original scaffold (commit 8de701e). One branch per task: `research/01-final-draft-features`, `research/02-fade-in-features`, `research/03-community-usefulness-bugs` (later `research/04-…` etc.). Commit at research milestones; merge to `main` with --no-ff when the deliverable is done. Overlapping tasks: stage only that task's files; `research/sources.csv` staged as a filtered copy containing only that task's ID prefix. Manual PDFs and cached YouTube pages are gitignored (URLs in sources.csv). Remote `origin` (github.com/jeridi-08/screenwriting-software-research) was added and main/research/01/research/02 pushed outside this agent session, plus commit 828533b "docs: record Fade In spot checks and initial community research" (12:29, while agents were paused at the usage limit) which put early task 03 files on research/02. Left as is (pushed history not rewritten). Agent commits locally only; pushes only on user request.

## Blocked or inaccessible sources

(url · tool tried · what happened · date)

- **reddit.com (all of it) — BLOCKED for this session** · 2026-12-16
  - old.reddit.com .json (search/thread/top) · curl · HTTP 302 → /login/?reason=lor2 (login now required) (fd-400..405)
  - www.reddit.com search .json · curl · 403; thread HTML 200 but JS bot-challenge page (not bypassed — prohibited)
  - api.reddit.com · curl · 403
  - WebFetch · refuses reddit.com and old.reddit.com
  - WebSearch with allowed_domains reddit.com · API error (reddit not accessible to search); unfiltered results only surface third-party Reddit mirrors (redlib-style) — not opened (mirrors banned by playbook)
  - Built-in browser · www.reddit.com/r/Screenwriting/comments/192ex2m/ · "Claude cannot access this site. Don't retry it or try this site another way." → not retried; Claude in Chrome NOT used as a workaround.
  - 8 candidate thread IDs from search-result URLs kept (unverified) in research/notes/task01/threads_E.csv for a future session if access changes.

- kb.finaldraft.com/hc/... HTML · WebFetch · HTTP 403 (fd-107, fd-108) · Zendesk Help Center JSON API on same host worked; also loads fine in the built-in browser · 2026-12-16
- Done Deal Pro forums · WebSearch/curl · all domains NXDOMAIN (use-131) · 2026-12-16
- itunes.apple.com customer-review RSS · curl · returned empty feeds for every app after ~09:30 (use-003) · used public apps.apple.com review pages · 2026-12-16
- Capterra / G2 / GetApp / Software Advice · WebFetch · 403 · 2026-12-16
- Arc Studio feedback board (Cloudflare 403, use-172), IndieTalk (403, use-176), Shooting People Q&A (404) · 2026-12-16
- apps.apple.com listing pages · WebFetch · HTTP 429 every attempt (fd-242) · used Apple iTunes lookup API instead · 2026-12-16

## Suspicious content seen (possible prompt injection)

(url · what it said · ignored)

- None with AI-directed instructions so far. Spam/scraper domains copying FD content seen in search results (old.fbpe.org, irc.pcper.com, backup.hollywoodcamerawork.com, web.kartcsainz.com) — not opened or cited (slice C).

## Log

(newest first: date/time · task · what was done · counts · next)

- 2026-12-16 ~19:45 · 04/05 · **Usage limit reached.** Done this session: setup + Reddit re-test (still blocked); task 04 plan + 3 slices launched; task 05 plan + 3 slices launched early; research/notes/05-screens.md (own screenshot reading + measured WCAG contrast: grey secondary text 2.9:1, ACT II label 2.7:1, rail 1.6:1 fail; Ayden coral vs marker pink 1.13:1 apart); research/notes/06-hints-seed.md. All six slices stopped at the limit with partial notes only; no deliverable drafted. Sources merged into sources.csv this session: 0.
- 2026-12-16 19:35 · 05/06 · Prep while 04 slices run: wrote research/notes/05-screens.md (own reading of both screenshots, zoomed crops) and research/notes/06-hints-seed.md (9 need clusters from task-03 WISH/WORKAROUND codes). **Sequencing decision:** launched task 05 research slices Q/R/S now (plan research/notes/task05-plan.md); task 05 deliverable waits for output/standout_features.md.
- 2026-12-16 19:20 · 04 · New session (tasks 04–06). Read CLAUDE.md, brief, protocol, citation standard, playbook, checklist, task specs 04–06, skills, progress, outputs 01–03, for-tasks-4-6.md. **Skills:** all four project skills present in .claude/skills/; deep-research available as anthropic-skills:deep-research (used; notes kept in research/notes/taskNN/ per project layout). **Tools:** WebSearch (deferred, loadable) ✓; WebFetch via web-fetch/general-purpose subagents ✓; built-in browser ✓ (default); Claude in Chrome available, not used; curl ✓. **Reddit re-test:** old.reddit.com search.json → HTTP 302 to /login/?reason=lor2 (19:12) — still blocked; browser not retried (it said not to in the earlier session). Branch research/04-standout-and-edge created from main. Plan: research/notes/task04-plan.md. Launching slices N/O/P.
- 2026-12-16 ~20:15 · 03 · **Task 03 complete as far as possible. Checklist passed: 03 ✓ except the "≥30 Reddit threads" acceptance criterion, which is unmet because reddit.com is inaccessible (logged in Blocked + deliverable Limitations).** output/features_use.md: 24 most-useful, 14 least-useful, 7 push / 7 pull, 22 bug rows, 161 footnotes; counts computed from threads.csv/reviews.csv and independently re-checked by coordinator. Spot-check: fresh verifier re-opened stratified random 17/161 (≈10.6%): 11 supported, 6 partly, 0 unsupported — all fixed, one push row removed; rate disclosed in Limitations. Merged research/03-community-usefulness-bugs → main. STOPPED before task 04 per user instruction.
- 2026-12-16 ~19:45 · 03 · All task 03 slices done and committed on research/03-community-usefulness-bugs: M (70 T1 bug/fix sources), L (42 pro/editorial, 25 coded), J (74 sources, 465 reviews; Apple review RSS stopped returning data mid-run → public App Store pages, 10 most-helpful per storefront), K (78 sources, 73 forum threads coded, 64 in full; Done Deal Pro NXDOMAIN; Arc Studio board 403; IndieTalk 403). Merged: sources.csv +264, threads.csv 106 rows (incl. 8 unverified Reddit leads, read_in_full=no), reviews.csv 465, coding.md (J/K/L blocks). Saturation: K stopped forums after 10 consecutive no-new threads; L line saturated on Scriptnotes. Writer drafting output/features_use.md.
- 2026-12-16 ~19:00 · 02 · **Task 02 complete. Checklist passed: 02 ✓.** Fresh verifier re-requested a stratified random 19/183 footnotes live (10%): 17 supported, 1 partly (fi-149), 1 not checkable (fi-200 count) — fixed, plus 3 precision edits (research/notes/task02/spotcheck.md). Mechanical checks pass; developer/version/platforms/pricing confirmed from T1. Merged research/02-fade-in-features → main (merge commit built with commit-tree so task 03 files being written were not touched).
- 2026-12-16 18:36 · all · Weekly usage limit hit ~09:40 (reset 18:00). Interrupted: task 02 spot-check verifier (no verdicts saved), task 03 slices J (nothing saved), K (20 sources/threads + coding), L (35 sources), M (32 sources + notes). All five resumed 18:36. Note: log times marked ~09:45–~10:35 above were estimates; file timestamps show that work happened ~09:25–09:40. features_fi.md draft committed (f7cf8ea) on research/02-fade-in-features: 141 rows, 183 footnotes, mechanical checks pass.
- 2026-12-16 ~10:35 · 02/03 · research/02-fade-in-features branch created from main (2 research commits). Status check-in sent to user. Task 03 launched per research/notes/task03-plan.md + research/notes/task03/brief-addendum.md: J app-store/review sites (use-001..099), K forums incl. Done Deal Pro/Stage 32/HN/vendor forums (use-100..199), L working-writer voices/Scriptnotes (use-200..279), M T1 bug/fix record FD KB + release notes + Fade In version notes (use-280..349, owns browser). Logs created: research/community/reviews.csv, research/reddit/coding.md.
- 2026-12-16 ~10:20 · 01 · **Task 01 complete. Checklist passed: 01 ✓.** Spot-check: fresh verifier re-opened stratified random 21/210 footnotes (10%) — 17 supported, 3 partly, 1 partly re-opened, 0 unsupported, no wrong numbers/versions/quotes; all 4 issues fixed (research/notes/task01/spotcheck.md → Coordinator resolution). Absence claims phrased as 'not found in N sources'. Mechanical checks: 210 defs = 210 uses, all IDs in sources.csv task 01, URLs match, quotes ≤25 words, no usernames. Merged research/01-final-draft-features → main.
- 2026-12-16 ~10:00 · 02/03 · Slice H done (fi-200..240, 41: 21 T2, 14 T3, 6 T4; review aggregators blocked). Task 02 research complete: 166 sources (T1 124, T2 21, T3 15, T4 6). Writer drafting output/features_fi.md. Task 03 plan written (research/notes/task03-plan.md) for non-Reddit community sources. Git: task 02 files stay uncommitted until task 01 merges to main (branch switch would remove features_fd.md mid-read).
- 2026-12-16 ~09:45 · 01/02 · features_fd.md drafted (199 rows, 210 footnotes; mechanical citation checks pass) and committed on research/01-final-draft-features; fresh verifier re-opening a stratified random 21/210 sample (research/notes/task01/spotcheck.md). Slice G done (fi-100..199, 99 T1; mobile apps retired; v5 Access subscription; no beat board/timeline/relationship features in change log or 97 KB articles). H still running.
- 2026-12-16 09:20 · all · Session hit usage limit ~06:00 (writer for features_fd.md, slice G, slice H interrupted; partial work saved: research/notes/task01/_draft_body.md, task02/G notes, task02/sources_H.csv). Limit reset; all three resumed. Git repo initialised (see Git workflow); research/01-final-draft-features has 2 commits.
- 2026-12-16 ~05:40 · 01 · Slice D done (fd-300..344, 45: 31 T2, 12 T4, 2 T1). Task 01 research complete: 245 sources (T1 192, T2 32, T4 12, T3 9). Report writer drafting output/features_fd.md and research/notes/for-tasks-4-6.md. Task 03 access test: Apple customer-review RSS feed works (itunes.apple.com/us/rss/customerreviews/...json); Stage 32 reachable (200); messageboard.done-deal-pro.com unreachable. Next: verify features_fd.md (spot-check ≥10% citations), checklist, then task 02 wave 2.
- 2026-12-16 ~05:20 · 01/03 · Slice E (Reddit) blocked — see Blocked. **Scope decision (affects task 03 and 06):** Reddit cannot be read by any permitted tool. Chosen path: task 01 lists 0 Reddit-only features (tier unavailable, documented). Task 03 proceeds with the other T3 community sources the protocol allows as secondary (Done Deal Pro forums, Stage 32, vendor/community forums, App Store / Mac App Store customer reviews via Apple's public RSS feed, review sites such as G2/Capterra/Trustpilot, podcasts/blogs by working writers), corroborated by T1 bug/fix sources (FD KB troubleshooting + release notes, Fade In version notes). Deliverable will state clearly that r/Screenwriting could not be accessed and the 30-thread Reddit minimum is unmet. User informed.
- 2026-12-16 ~05:10 · 02 · Scope/sequence decision: started task 02 official-source research (slices F browser walk fi-010..099, G version notes/KB/app stores fi-100..199) while task 01's D and E slices finish, to use idle time. Task 01 deliverable still completed and reported before task 02's. fadeinpro.com Crawl-delay 10 respected. Logged fi-001..004 (coordinator link discovery). Plan: research/notes/task02-plan.md
- 2026-12-16 ~05:00 · 01 · Slice B done (fd-100..148, 49 T1; KB HTML 403 for WebFetch → used Zendesk JSON API; manuals FD10/12/13 PDFs read). Merged A+B+C into sources.csv: 194 rows (190 T1). Coordinator checks in research/notes/task01/verification.md (Suite price conflict resolved; Story Map discontinued after FD10/11, inferred). Launched slice E (Reddit last, fd-400..449). D (T2/T4) still running.
- 2026-12-16 ~04:30 · 01 · Slice A done (fd-010..068, 59 T1 pages; corrected fd-001 counter values). Slice C done (fd-200..282, 83 sources; App Store web pages HTTP 429 → used Apple lookup API; blog display dates unreliable — re-platformed 2025-09-05). Launched slice D (T2/T4, fd-300..399). Waiting on B, D; Reddit (E) last.
- 2026-12-16 03:55 · 01 · Browser walk of finaldraft.com homepage + full nav menus (Products, Big Break, Learn, Support) + robots.txt + sitemaps (fd-001..003). robots.txt notice: no automated scraping except search/AI retrieval → pages read one at a time, no crawling. Launched wave 1 subagents: A official site walk (browser, fd-010..099), B KB/manual/release notes (fd-100..199), C blog/app stores/YouTube/press (fd-200..299). Shared brief: research/notes/subagent-brief.md · 3 sources · next: merge wave 1
- 2026-12-16 03:40 · setup · Read CLAUDE.md, brief, protocol, citation standard, playbook, task specs 01–03, checklist, skills. Logged tools/skills. · 0 sources · next: task 01 browser walk of finaldraft.com
