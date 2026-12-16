# Task 03 addendum to the subagent brief (read after research/notes/subagent-brief.md)

Task: `tasks/03-features-use.md`. Skill: `.claude/skills/reddit-user-research/SKILL.md` (coding scheme, counting). Plan: `research/notes/task03-plan.md`.

**Reddit is inaccessible this session. Do not try reddit.com, old.reddit.com, any Reddit API, or any Reddit mirror/cache/archive (redlib etc.).** If a search result points to Reddit, skip it.

## Unit of analysis
- **Thread** = one discussion page (forum thread, HN item, Stage 32 post, GitHub issue, blog post with comments). Read it in full, comments included.
- **Review** = one app-store or review-site review.
- Count themes by **distinct threads** and, separately, **distinct reviews**. Never count comments.

## Canonical feature names (use exactly these in codes so counts merge; add new ones only if none fits)
Formatting/pagination · SmartType/autocomplete · Keyboard flow (Tab/Enter) · Dual dialogue · Title page · Templates · Spellcheck · Focus/distraction-free · Dark mode · Beat Board · Outline Editor/structure lanes · Index cards/corkboard · Navigator/scene list · Story Map/timeline · Character tools · Scene summaries/synopses · Notes/ScriptNotes/comments · Revision mode/colours · Locked pages/A-pages · Scene numbering · Track Changes · Script compare · Alternates (alts) · Production reports · Tagging/breakdown · Real-time collaboration · Cloud sync/backup · Version history/backups · Mobile app · Web app · Text-to-speech/table read · Dictation · PDF import · FDX import/export · Fountain support · Word/other import · PDF export · Dialogue Tuner · Writing goals/stats · Images · Licensing/activation · Customer support · Updates/upgrade policy · Performance/stability
Apps: Final Draft (state FD version if known: FD10/11/12/13, Cloud, Go/Mobile), Fade In (version), WriterDuet, Highland, Celtx, Arc Studio, Movie Magic Screenwriter, Scrivener, Trelby, KIT Scenarist/Starc, Beat, Slugline, StudioBinder, Causality, others as named.

## Files you write (all under research/notes/task03/, no header rows unless stated)
1. `<slice>.md` notes with headings: **Most useful** · **Least useful** · **Switching (push/pull)** · **Price/licensing** · **Bugs** (app, version, symptom, date, workaround, fixed?) · **Patterns by user type** (pro vs aspiring, film vs TV, Mac vs Windows — only with evidence) · **For tasks 4–6** (WISH and WORKAROUND items, character-tracking/relationship mentions, visual-planning praise/complaints, standout features). Every bullet ends with source IDs, and thread counts where you have them.
2. `sources_<slice>.csv` — one row per source opened, per the brief (ID range in your prompt; task column `03`; tier T3 for community, T2 for working-writer/editorial, T1 for vendor). For an app-store review feed, one source row per app feed (not per review).
3. `threads_<slice>.csv` — columns `thread_id,url,title,date,score,num_comments,query,apps_mentioned,codes,read_in_full,notes` (thread_id = your source ID; score/num_comments as shown or blank; codes separated by `;`).
4. `reviews_<slice>.csv` (only if you code reviews) — columns `review_id,platform,app,app_version,date,rating,title,codes,url,notes` (review_id like `<sourceID>-r001`; url = the feed or review page; notes = ≤25-word paraphrase; NO reviewer names).
5. `coding_<slice>.md` — one block per thread/review group: ID, codes, and where in the page each code is justified (comment anchor/permalink or a ≤25-word quote).

Final message: counts (sources by tier, threads read in full, reviews coded), top 10 themes with thread/review counts and IDs, top bugs, gaps, blocked pages, suspicious content.
