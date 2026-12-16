# Task 03 plan — usefulness, uselessness and bugs (community)

## Constraint discovered 2026-12-16: Reddit is inaccessible
Every permitted path to reddit.com failed (see tasks/progress.md → Blocked): old.reddit .json redirects to login, www.reddit.com serves a bot challenge (not bypassed), WebFetch and WebSearch refuse the domain, and the built-in browser refuses it ("don't try this site another way"). No mirrors/caches (playbook). Claude in Chrome not used as a workaround.

**Decision:** run task 03 on the secondary community sources the protocol allows, keep the same coding scheme and counting method, and state plainly in the deliverable that r/Screenwriting could not be read, so the 30-Reddit-thread minimum is unmet and the "100+ threads" target is replaced by the community items below. A later session can add Reddit if access changes (8 candidate thread IDs in research/notes/task01/threads_E.csv).

## Unit of analysis and logs
- Discussion threads (forums, HN, Stage 32, vendor communities): one row each in `research/reddit/threads.csv` (the existing thread log; the URL shows the platform). Count = distinct threads per theme.
- App-store and review-site reviews: one row per review in `research/community/reviews.csv` with columns
  `review_id,platform,app,app_version,date,rating,title,codes,url,notes` (no review text beyond a ≤25-word paraphrase in notes; no reviewer names). Count = distinct reviews per theme, reported separately from threads.
- Coding: `research/reddit/coding.md` per the reddit-user-research skill (codes USEFUL/USELESS/BUG/SWITCH/PRICE/WISH/WORKAROUND/PRO).
- Raw data: `research/raw/community/` (fetch once).

## Slices (IDs use-…)
- J. App Store / Mac App Store customer reviews via Apple's public RSS feed (Final Draft Go, Final Draft 13 Mac, Fade In Mac, WriterDuet, Arc Studio, Highland Pro, Celtx, Slugline, Beat, others found) + review sites (Trustpilot, G2, Capterra, Software Advice, Product Hunt) for FD, Fade In, WriterDuet, Celtx, Arc Studio, Highland. use-001..099.
- K. Discussion forums: Done Deal Pro, Stage 32 lounge, Hacker News, Literature & Latte (Scrivener) forum screenwriting threads, vendor communities (WriterDuet, Celtx, Arc Studio, KIT Scenarist/Starc, Beat GitHub issues), Mastodon/Bluesky if reachable. use-100..199.
- L. Working-writer and expert voices (T2): Scriptnotes episodes/transcripts and johnaugust.com posts on software, Go Into The Story, writer interviews/essays naming tools they love or hate, screenwriting newsletters/blogs, YouTube video descriptions (not comments). use-200..279.
- M. Bug corroboration (T1): Final Draft KB troubleshooting + release-note fix lists (browser for kb HTML), Fade In version-notes fixes, other vendors' changelogs for bugs found in J/K/L. use-280..349.

Material for tasks 4–6 → each slice's "For tasks 4–6" section → merged into research/notes/for-tasks-4-6.md.
