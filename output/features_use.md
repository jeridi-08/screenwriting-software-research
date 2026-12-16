# What Screenwriters Find Useful, Useless and Broken

## Summary

- **r/Screenwriting could not be read this session.** Every permitted route was blocked, so the task's minimum of 30 Reddit threads is **not met**. The evidence below comes from a substitute sample instead:
  - 73 forum threads (Stage 32, Hacker News, Scrivener forum, GitHub trackers, British Comedy Guide, DVinfo);
  - 25 professional and editorial sources (mostly Scriptnotes);
  - 465 app-store and review-site reviews;
  - 70 official (T1) bug and fix sources.

  See Limitations.
- **The most-praised features are about handing a script to production, not about writing it.** Counts are distinct threads:
  - revision mode/colours (16 threads), locked pages/A-pages (12), FDX import/export (11) and scene numbering (7)[^use-219][^use-203][^use-200];
  - real-time collaboration (16), valued for rooms and teams rather than solo writers[^use-208][^use-200].

  *Recommendation:* customapp needs clean FDX export that keeps locked pages, A-pages and fixed scene numbers. Owning Final Draft is not required (see the FDX section).
- **Mobile is among the most-praised areas and is the most broken.** Mobile writing is praised in 15 threads and 28 reviews. Yet 86 of 108 Final Draft Go reviews report a bug: sign-in loops (26 reviews), black or garbled desktop files (20) and crashes (17)[^use-002][^use-004][^use-006]. Desktop↔mobile sync failures appear in reviews of at least 7 apps[^use-021][^use-030][^use-036][^use-053].
  - *Recommendation:* conflict-safe sync that never overwrites a newer draft is a selling point. Highland Pro only shipped this in 2026[^use-339].
- **Bloat is the top "least useful" complaint** (10 threads, 4 reviews), aimed mostly at Final Draft[^use-102][^use-109][^use-201].
- **Built-in visual planning splits opinion.**
  - For: Beat Board and beat sheets are praised in 4 threads and 7 reviews[^use-119][^use-042].
  - Against: working writers mostly outline on cards, whiteboards, Word or Workflowy outside the app[^use-237][^use-240]. They criticise tools that impose structure, such as a Story Map that "assumes" 120 pages[^use-201].
  - *Recommendation:* keep customapp's Story Board → Timeline optional and length-agnostic, and keep it **in two-way sync with the script**. One FD13 review calls one-way "Send Outline to Script" duplication a dealbreaker (single source)[^use-013].
- **Writers leave apps over money and bugs far more than over missing features** (missing features: 1 thread / 3 reviews).
  - Push factors: price, paid upgrades or paywalls (7 threads / 8 reviews), one-time apps converted to subscriptions (2 / 10), and bugs (4 / 16).
  - Fade In gains most of the switchers, in 11 threads[^use-103][^use-203][^use-222].
- **Trust is a differentiator.** Fade In and Highland publish dated, itemised fix logs[^use-312][^use-339]. 16 of 19 Final Draft 13 builds list only an undescribed "Minor bug fixes", so the fix status of most FD13 bugs is unknown[^use-306].

## Method

- **Primary source unavailable.** r/Screenwriting was inaccessible to every permitted tool (see Limitations). The task therefore ran on the secondary community sources the research protocol allows, using the coding scheme and counting rules of the `reddit-user-research` skill.
- **Sample.** All sources were accessed 2026-12-16. 264 task-03 sources are logged in `research/sources.csv` (T1 74, T2 37, T3 153). They fall into four slices:

| Slice | What | Units | Read |
|---|---|---|---|
| K — forums | Stage 32 Screenwriting Lounge 25, Hacker News 11, Literature & Latte (Scrivener) forum 10, GitHub issues (Beat 13, Trelby 4, KIT Scenarist 4), British Comedy Guide 6, DVinfo 1 | 73 threads (use-100…177) | 64 in full, comments included; 9 partial (long threads read by keyword window or page 1 only) |
| L — professional and editorial voices | Scriptnotes transcripts and johnaugust.com (19), blogs, a market survey, a job posting, vendor manuals of production software | 25 coded sources (use-200…241) | Full-page extracts (podcast transcripts have no comments) |
| J — reviews | Apple App Store and Mac App Store review pages for 13 apps (US, GB, CA, AU; plus IN, IE, NZ, SG, ZA for Final Draft Go, Final Draft 13 and Fade In), one RSS page with versions, Trustpilot, MacUpdate | 465 reviews (444 coded, 21 too short to code) from 74 source pages (use-001…074) | All |
| M — official bug record | Final Draft KB and release notes FD10–FD13, Fade In version notes and KB, Highland Pro change log, Celtx release notes, WriterDuet and Arc Studio help pages | 70 T1 sources (use-280…349) | Used only for the "Fixed?" column |

- **Date range.** Threads run from 2003 to 2026 (most from 2013–2026). Reviews run from 2012-04-18 to 2026-12-11, and 256 of the 465 are dated 2024 or later.
- **Queries.** The skill's query bank, adapted to each forum's own search and to WebSearch. The query behind each thread is recorded in `research/reddit/threads.csv`.
- **Coding.** Each thread or review was coded `USEFUL:<feature>`, `USELESS:<feature>`, `BUG:<app>:<symptom>`, `SWITCH-TO/FROM:<app>:<reason>`, `PRICE`, `WISH`, `WORKAROUND` or `PRO`. Code justifications (post numbers, permalinks or quotes of 25 words or fewer) are in `research/reddit/coding.md`.
- **Counting (computed by script, not copied from slice notes).**
  - **Inputs:** the `codes` columns of `research/reddit/threads.csv` (the 98 `use-` rows) and `research/community/reviews.csv` (465 rows).
  - **Unit:** distinct threads per theme and, separately, distinct reviews per theme. A thread counts once per theme. Comments are never counted.
  - **Ranking:** by thread count, then by review count.
  - **Thread split:** the "Threads" cells show the split between forum threads (K) and professional or editorial sources (L).
  - **Excluded:** the 8 unopened Reddit candidate rows in `threads.csv`.
- **Normalising feature names to the canonical list** in `research/notes/task03/brief-addendum.md`:
  - **Trailing qualifiers dropped**, e.g. "Real-time collaboration (teams only)" → Real-time collaboration.
  - **Keyboard flow (Tab/Enter)** ← "Keyboard flow", "Keyboard flow/element model", "plain-text editing view".
  - **Notes/ScriptNotes/comments** ← "Notes/ScriptNotes".
  - **Feature bloat/UI clutter** (a new theme, because no canonical name fits) ← "feature bloat", "FD UI", "FD desktop clutter", "UI clutter/toolbars", "story-management features", "FD for first drafts".
  - **Cloud sync/backup** ← "cloud trust", "accounts/cloud/subscription".
  - **Index cards/corkboard** ← "scene-header-bound cards".
  - **Scene numbering** ← "StudioBinder scene numbers".
  - **SmartType/autocomplete** ← "Script Smart macros".
  - **Formatting/pagination** ← "auto-formatting settings".
  - **Left uncounted:** three one-off codes with no fitting theme ("preferences", "scene character button", "in-app review prompt"), and "FD no collaboration (2015)", which complains that a feature is missing rather than calling it useless.
- **Grouping bugs.** Bugs were grouped into app + symptom clusters by matching patterns in the `BUG:` code text (for example, every `BUG:FDGo:` code containing sign-in, password, login or subscription). Each switching code was assigned one or more reason categories by hand, from its code text and its `coding.md` entry. A source can count under several reasons.
- **Where my counts differ from the slice notes (I used mine):**

| Theme | Slice note | My count | Why they differ |
|---|---|---|---|
| Final Draft crashes | 14 threads (K) | 12 K threads, or 16 with L | Different grouping |
| Cross-app FDX/pagination errors | 16 threads (K) | 11 threads + 2 reviews | Only threads carrying an explicit `BUG:` interop code were counted; K's figure included threads coded only as workarounds |
| FD Go black/garbled files | 19 reviews (J) | 20 | — |
| FD Go crashes | 18 reviews (J) | 17 | — |
| FD Go scroll + selection | 12 + 14 reviews (J) | 26, as one wider "editing/navigation" cluster | Merged into a single cluster |
| Push away from Final Draft desktop | 13 reviews (J) | 20 | Includes reviews posted on competitors' pages |
| Push away from FD Go/Mobile | 12 reviews (J) | 15 | — |
| Switches to Fade In | 8 threads (K) | 11 threads (9 K, 2 L) | — |

- **"Fixed?" status.** This column uses slice M's coding rule:
  - **fixed:** only when a vendor line matches the symptom and names a version later than the report;
  - **open-known:** when the vendor calls it a known issue;
  - **workaround only:** when the vendor offers only a workaround;
  - **unknown:** everything else.

## Most useful features

The ranking is by threads, then by reviews. A theme can rank high on reviews alone, because app-store reviews over-represent mobile and planning apps.

| Rank | Feature | App(s) | Threads mentioning (n) | Reviews (n) | Typical reason | Representative sources |
|---|---|---|---|---|---|---|
| 1 | Real-time collaboration | WriterDuet, Final Draft (FD11+), Arc Studio, Scripto, Writers Room Pro | 16 (K 8 · L 8) | 6 | Co-writing and TV rooms want one shared, current script. Pros call it "overkill for the single writer". | [^use-102] [^use-208] [^use-200] [^use-225] [^use-024] |
| 2 | Revision mode/colours | Final Draft, Fade In, Movie Magic Screenwriter, Arc Studio | 16 (K 9 · L 7) | 0 | A production must-have, above all for TV script coordinators. Contested by some pros (see Least useful). | [^use-104] [^use-165] [^use-219] [^use-203] |
| 3 | Mobile app (iPad/phone writing) | Final Draft Mobile/Go, WriterDuet, Beat, Highland Pro, Slugline | 15 (K 15 · L 0) | 28 | Writing away from the desk. FD's iPad app was called better for composing than the cluttered desktop. Review praise is often conditional on the app working. | [^use-104] [^use-113] [^use-135] [^use-040] [^use-041] [^use-004] |
| 4 | Fountain / plain-text support | Highland, Beat, Slugline, Fade In, Trelby | 12 (K 10 · L 2) | 13 | Open files, no lock-in, version control with git, drafting free of formatting worries | [^use-120] [^use-121] [^use-212] [^use-040] [^use-033] |
| 5 | Index cards/corkboard | Scrivener (used beside a script app), Final Draft, Celtx, Causality, Save the Cat! | 12 (K 11 · L 1) | 8 | Plan and reorder scenes. Most forum praise is for Scrivener's corkboard used next to FD or Fade In. | [^use-132] [^use-101] [^use-177] [^use-042] |
| 6 | Locked pages/A-pages | Final Draft, Fade In, Movie Magic Screenwriter | 12 (K 7 · L 5) | 0 | Required by script-supervisor software once in production. Cited as what separates "production-level" apps. | [^use-112] [^use-207] [^use-211] [^use-219] |
| 7 | Formatting/pagination | All apps | 11 (K 8 · L 3) | 19 | Industry format without thinking about it, an accurate page count, (MORE)/(CONT'D) handled | [^use-107] [^use-132] [^use-228] [^use-013] [^use-024] |
| 8 | FDX import/export | Fade In, WriterDuet, Highland, Arc Studio, Beat | 11 (K 7 · L 4) | 5 | Exchange with Final Draft users and with production software | [^use-100] [^use-200] [^use-203] [^use-017] |
| 9 | Cloud sync/backup | WriterDuet, Highland Pro (iCloud), Fade In, Arc Studio, Story Planner | 7 (K 7 · L 0) | 22 | Work across devices with off-site copies. Sync is also the top cross-app bug (see Common bugs). | [^use-109] [^use-167] [^use-030] [^use-047] |
| 10 | Keyboard flow (Tab/Enter, shortcuts) | Final Draft, Fade In, WriterDuet, KIT Scenarist | 7 (K 7 · L 0) | 2 | Fast element switching without the mouse | [^use-105] [^use-116] [^use-154] |
| 11 | Word/other import | WriterDuet, Final Draft, Fade In | 7 (K 7 · L 0) | 2 | Bring in old drafts. WriterDuet reformats plain text typed on a tablet. | [^use-163] [^use-118] [^use-169] |
| 12 | Scene numbering | Final Draft, Fade In, Beat | 7 (K 2 · L 5) | 0 | Scene numbers are what editors and crew key on. Writers want to keep current numbers fixed. | [^use-208] [^use-219] [^use-139] |
| 13 | Focus/distraction-free | Highland, Fade In, Beat, Slugline | 5 (K 4 · L 1) | 18 | A UI that stays out of the way | [^use-111] [^use-222] [^use-029] [^use-017] |
| 14 | Version history/backups | Arc Studio, Highland, Trelby (plain text) | 5 (K 3 · L 2) | 4 | Snapshots and branching. A cloud service's shutdown deleted writers' scripts, so own backups matter. | [^use-120] [^use-223] [^use-025] |
| 15 | SmartType/autocomplete | Final Draft, Slugline, Movie Magic Screenwriter | 5 (K 5 · L 0) | 0 | Speeds up names and locations | [^use-126] [^use-170] [^use-160] |
| 16 | Tagging/breakdown | Final Draft, Celtx | 5 (K 5 · L 0) | 0 | Hand-off to scheduling and breakdown | [^use-113] [^use-165] [^use-100] |
| 17 | Customer support (positive) | Fade In, Arc Studio, Beat, Movie Magic Screenwriter | 4 (K 3 · L 1) | 21 | The developer replies fast and ships requests within days. This is Fade In's main 5-star theme. | [^use-167] [^use-126] [^use-017] [^use-061] |
| 18 | Character tools | Story Planner, Arc Studio, Save the Cat!, Final Draft | 4 (K 4 · L 0) | 10 | Character bios, Arc Studio's character-arc timeline. 6 of the 10 reviews are for Story Planner, a novel planner. | [^use-158] [^use-165] [^use-025] [^use-046] |
| 19 | Beat Board / beat sheet | Final Draft, Save the Cat!, Arc Studio | 4 (K 4 · L 0) | 7 | Visual planning. A long-time (10+ years) FD user calls it "just about the most useful tool I've seen in any screenwriting software". | [^use-119] [^use-102] [^use-042] [^use-025] |
| 20 | PDF export | Fade In, Final Draft, Scrivener | 4 (K 0 · L 4) | 4 | PDF is the reading and submission format. Fade In added watermarking. | [^use-201] [^use-204] [^use-219] |
| 21 | Text-to-speech/table read | Final Draft, Highland, WriterDuet | 4 (K 3 · L 1) | 1 | Hear the script read back | [^use-102] [^use-170] [^use-229] |
| 22 | PDF import | Highland, Fade In, Final Draft (v12+) | 4 (K 2 · L 2) | 0 | Recover scripts that exist only as PDF | [^use-204] [^use-205] [^use-106] |
| 23 | Outline Editor/structure lanes | Arc Studio, Save the Cat!, Scrivener, Story Planner | 1 (K 1 · L 0) | 16 | A beat sheet linked to the script. Dragging beats moves the script in Arc Studio. | [^use-025] [^use-042] [^use-164] |
| 24 | Notes/comments | Highland (Shelf), Slugline, Final Draft 13 | 1 (K 0 · L 1) | 13 | Flag spots to fix and keep cut material | [^use-032] [^use-033] [^use-219] |

**Smaller themes** (3 threads or fewer, ranked by threads then reviews):
- Templates: 3 threads / 4 reviews[^use-166][^use-017].
- Story Map/timeline: 3 / 3[^use-104][^use-033].
- Production reports: 3 / 1[^use-101][^use-126].
- Web app: 3 / 1[^use-107][^use-200].
- Alternates (alts): 3 / 0[^use-201][^use-205].
- Performance/stability: 2 / 8[^use-213][^use-074].
- Navigator/scene list: 2 / 1[^use-111][^use-104].
- Script compare: 1 / 1[^use-126][^use-033].

## Least useful features

These are features that are ignored, called bloat, disliked, or that get in the way. Several are **contested** rather than useless: the same feature appears in the Most useful table.

| Rank | Feature | App(s) | Threads mentioning (n) | Reviews (n) | Typical complaint | Representative sources |
|---|---|---|---|---|---|---|
| 1 | Feature bloat / UI clutter | Final Draft (most), Scrivener, Highland Pro (fear of bloat) | 10 (K 9 · L 1) | 4 | "bloated with features I don't use". FD10's ribbons left about half a page visible on a 13-inch laptop. FD called dated and clunky. | [^use-102] [^use-109] [^use-133] [^use-201] [^use-073] |
| 2 | Cloud-only and sync models | Celtx/Adobe Story (cloud-only), Scripped (shut down), Scrivener mobile (Dropbox-only) | 3 (K 2 · L 1) | 7 | Distrust of cloud-only drafting for solo work. Scrivener's mobile sync is tied to Dropbox. | [^use-166] [^use-223] [^use-052] [^use-053] |
| 3 | Keyboard flow / element model | Final Draft (2006–2018), Highland (no-Tab markup), Slugline | 3 (K 1 · L 2) | 3 | FD makes you manage elements and "keeps sending me to the dialogue tab". Highland's plain-text markup sent two reviewers back to FD. | [^use-216] [^use-212] [^use-107] [^use-029] [^use-031] |
| 4 | Index cards tied to scene headings | Final Draft, Fade In (2012–14) | 3 (K 1 · L 2) | 2 | Cards can't be free-form or colour-coded by character. A pro says "You just don't need cards anymore" (2025). | [^use-177] [^use-238] [^use-213] [^use-017] |
| 5 | Outline Editor / complex outliners | Final Draft 13, Scrivener, Causality | 3 (K 1 · L 2) | 1 | Outlining in FD felt "tedious" (Google Docs used instead). Complex outliners make you learn the app rather than structure the story. FD13 "Send Outline to Script" duplicates content. | [^use-103] [^use-240] [^use-222] [^use-013] |
| 6 | Locked pages/A-pages | Final Draft, Fade In | 3 (K 0 · L 3) | 0 | Contested. Both Scriptnotes hosts and one first AD would drop them. Other crew say supervisor software depends on them. | [^use-200] [^use-208] [^use-209] |
| 7 | Revision colours (as colour names) | Final Draft, Fade In | 3 (K 0 · L 3) | 0 | Proposal to use numbered, dated revision levels instead of colour names | [^use-207] [^use-208] [^use-209] |
| 8 | Customer support (negative) | Final Draft (11 of 20 reviews), Slugline, Arc Studio, Celtx | 2 (K 0 · L 2) | 20 | AI chatbot only, no phone line, slow email, missed deadlines. Historically, $25 per FD support call (2014). | [^use-058] [^use-006] [^use-228] [^use-222] |
| 9 | Dual dialogue (FD implementation) | Final Draft (2013 era) | 2 (K 2 · L 0) | 1 | Becomes a locked block that is hard to edit | [^use-101] [^use-105] |
| 10 | Story Map / timeline views | Final Draft 10 Story Map, Causality, Slugline 2 | 2 (K 0 · L 2) | 1 | Story Map "assumes that all scripts should be about 120 pages". Causality "tried to Avid a screenplay". Slugline's timeline was called "not essential". | [^use-201] [^use-240] [^use-033] |
| 11 | Formatting automation that gets in the way | Fade In; screenwriting apps generally (CONT'D) | 2 (K 1 · L 1) | 0 | Fade In's automatic settings have to be turned off in every script. A pro "never found it especially useful" to have CONT'D/continueds. | [^use-111] [^use-229] |
| 12 | Templates (limited) | Fade In (2014), Final Draft 6 | 2 (K 2 · L 0) | 0 | No UK sitcom or radio formats; FADE IN: alignment | [^use-167] [^use-173] |
| 13 | Mobile apps that are stripped down or awkward | Final Draft Go (7 of 9 reviews), Fade In iOS (retired), Save the Cat!, Scrivener iOS | 1 (K 1 · L 0) | 9 | FD Go is a stripped-down editor with no Beat Board, Navigator, writing goals or card view, and opens only FDX files. Fade In iOS's modal input boxes were called "Intolerable" by one forum user. | [^use-002] [^use-005] [^use-135] |
| 14 | Real-time collaboration (for solo writers) | WriterDuet, Celtx, Arc Studio | 1 (K 0 · L 1) | 0 | "can be overkill for the single writer". **Single-source.** | [^use-200] |

**Single-source complaints worth noting:**
- Paid dictation (Dragon) called "a hassle"[^use-109] (single-source).
- One forum writer, who types at 14–16pt to read comfortably, says FD warns (hedged "or it used to") about the font "not being acceptable for Hollywood"[^use-169] (single-source).
- Mobile SmartType pop-ups cover the page[^use-004] (single-source).

## Features people switch apps over

**Push factors** (why people leave an app). Counts are distinct threads / reviews that carry a `SWITCH` code. A source can count under several reasons.

| Push factor | Threads (n) | Reviews (n) | Apps left | Sources |
|---|---|---|---|---|
| Bugs, crashes, sign-in or activation failures | 4 | 16 | Final Draft Go (7 reviews), Final Draft desktop, Celtx, Beat, Scrivener mobile, Arc Studio (outage), Slugline | [^use-108] [^use-147] [^use-006] [^use-002] [^use-013] |
| One-time purchase replaced by a subscription | 2 | 10 | Final Draft Mobile → Go (6 reviews), Highland → Highland Pro (3 reviews + 1 thread), Celtx | [^use-110] [^use-165] [^use-005] [^use-006] [^use-030] |
| Price, paid upgrades, paywalls or free-tier caps | 7 | 8 | Final Draft desktop (most), Celtx, Arc Studio and WriterDuet free tiers | [^use-103] [^use-104] [^use-203] [^use-073] [^use-074] |
| Clutter, bloat, sluggish or dated UI | 2 | 4 | Final Draft | [^use-222] [^use-167] [^use-018] [^use-030] |
| Online-only or cloud move, or closed file format | 3 | 1 | Celtx (online-only), Final Draft (closed format, cloud changes) | [^use-112] [^use-117] [^use-200] [^use-040] |
| Missing or stripped-down features | 1 | 3 | Celtx, Final Draft Go (no structure view), Highland (double Return) | [^use-100] [^use-026] [^use-025] [^use-033] |
| Kept only by inertia or reputation | 0 | 2 | Final Draft | [^use-017] [^use-002] |

By app, the codes count these departures:
- **Final Draft desktop:** 2 threads coded `SWITCH-FROM` and 20 reviews. In addition, 10 threads are coded as a switch to Fade In (mostly from FD), 1 to Highland and 1 to Movie Magic Screenwriter.
- **Final Draft Go/Mobile:** 15 reviews.
- **Celtx:** 7 threads and 3 reviews.
- **Highland:** 1 thread and 4 reviews.

**Pull factors** (why people choose an app):

| Pull factor | Threads (n) | Reviews (n) | Sources |
|---|---|---|---|
| Fade In: lower price, free upgrades, speed and stability, responsive developer, runs on Linux | 11 (K 9 · L 2) | 5 | [^use-103] [^use-111] [^use-167] [^use-203] [^use-222] [^use-017] |
| Highland: focus, plain text, price | 2 | 5 | [^use-212] [^use-124] [^use-030] [^use-073] |
| WriterDuet: free features, collaboration | 1 | 3 | [^use-134] [^use-007] [^use-023] |
| Arc Studio: structure view beside the script, ecosystem | 0 | 4 | [^use-025] [^use-026] |
| Beat: free or one-off price, does what is needed on iPad/Mac | 0 | 4 | [^use-040] [^use-041] |
| Final Draft: industry standard, job or collaborator requirement | 1 | 3 | [^use-164] [^use-015] [^use-029] |
| Movie Magic Screenwriter: "less frustrating" (2006) | 1 | 0 | [^use-216] (single-source) |

The Final Draft pull count is low because few sources were coded as a switch *to* FD. Three more forum threads name FD's industry-standard status, collaborators, and FDX fidelity for breakdown software as their reason to buy without being coded `SWITCH-TO`[^use-102][^use-113][^use-168].

Pricing in general is the most common non-feature code: `PRICE` appears in **30 threads and 115 reviews**[^use-113][^use-002].

## Common bugs

Each row's Threads cell gives "n threads / m reviews". Rows are grouped by app.
- **Current** means reports dated 2024–2026 on current versions.
- **Historical** means old versions or behaviour that has since been fixed.
- **Fixed? labels:**
  - **FIXED vX:** the vendor names the fix and version.
  - **FIXED (unversioned):** the vendor says it was fixed but gives no version.
  - **open-known:** the vendor calls it a known issue.
  - **workaround only:** the vendor offers only a workaround.
  - **unknown:** no matching vendor statement.
- **Final Draft 13 caveat:** 16 of its 19 builds (13.0.0–13.5.1) report fixes only as undescribed "Minor bug fixes". Most FD13 rows are therefore **unknown**[^use-306].

| Bug | App & version(s) | Symptoms | Threads (n) | Date range | Workaround reported | Fixed? (T1 release note/support article if found) | Sources |
|---|---|---|---|---|---|---|---|
| Sign-in, account or subscription not recognised | Final Draft Go 7.3.2–7.5.0 (versions only in the RSS sample) | Login loops; password reset fails; forced re-login offline or on rotation; paid subscription not recognised; restore fails | 0 threads / 26 reviews | 2023-05 → 2026-11 (**current**) | Restore Purchase; sign in with the FD13 account; avoid backstage.com/mandy.com email addresses | **Workaround only** (KB). Developer replies posted in the reviews claim fixes in 7.2.4 and 7.3.1, but reports continue into 7.5.0. | [^use-005] [^use-006] [^use-002] [^use-289] |
| Desktop-made FDX opens black, invisible or garbled | Final Draft Go 7.3.2–7.4.0, with files from FD13; also legacy FD Mobile | Black pages, only scene headings shown, formatting lost | 0 threads / 20 reviews | 2026-02 → 2026-10 | Paste into a new file; one reviewer reinstalled an older desktop FD | **FIXED (unversioned):** KB (FD Go section, edited 2026-05-21) says update the app. No reports in the 7.5.x RSS sample. | [^use-002] [^use-006] [^use-008] [^use-289] |
| Crashes and freezes | Final Draft Go 7.3.2–7.5.1 | Crash on selecting text, on touching [brackets], after iPadOS 18; minimises with a hardware keyboard | 0 threads / 17 reviews | 2023-05 → 2026-12 (**current**) | None | **Unknown.** The developer acknowledged the iOS 18 crash (2024), but crashes are still reported in 7.5.1. | [^use-007] [^use-008] [^use-002] [^use-311] |
| Editing and navigation glitches | Final Draft Go 7.3.2–7.5.0 | Scroll snaps back or jumps on long scripts; trackpad cannot place the cursor; Tab cycling broken; SmartType list empty (7.5.0); Find & Replace off-screen | 0 threads / 26 reviews | 2023-05 → 2026-11 (**current**) | None | **Open-known** for the SmartType scene-heading defect documented for the predecessor app, Final Draft Mobile on iPad (2023 KB). The developer said scrolling was fixed (2024), yet it recurs in 2026. | [^use-004] [^use-010] [^use-002] [^use-296] [^use-311] |
| Sync overwrites a newer draft; scripts lost | Final Draft Go / Mobile 7.3.2–7.5.1 | Opening on iOS overwrote a newer desktop or cloud draft; scripts deleted; iPhone and iPad not syncing | 0 threads / 10 reviews | 2023-05 → 2026-11 (**current**) | Desktop autosave backup; frequent manual backups | **Workaround only:** close the script on one device before opening it on another. Google Drive files over 3 MB are **open-known**. | [^use-002] [^use-004] [^use-007] [^use-299] [^use-281] |
| Copy-paste and import limits | Final Draft Go 7.3.2–7.4.0 | Cannot paste from Notes or other documents; only FDX files open | 0 threads / 8 reviews | 2023-05 → 2026-10 | Use the desktop app | **Open-known:** paste between scripts drops ScriptNotes (KB 2023). A 7.3.1 paste fix was claimed in developer replies only. | [^use-007] [^use-005] [^use-295] |
| Crashes, freezes, lost work | Final Draft desktop FD7–FD13, Mac and Windows | Quits mid-sentence; crash on open after macOS updates; FD9 won't open on Windows 10; FD12 "random crashes", FD13 "regular crashes"; crash with the Navigator open (macOS 14.4) | 16 threads (K 12 · L 4) / 9 reviews | **Historical:** 2006–2020 (FD7–FD10). **Current:** 2023–2026 (FD12/FD13). | Autosave every 3–10 minutes; restore from the Backup folder | **Unknown** for FD13 (release notes). Sonoma breakage **FIXED** in 12.0.10, 11.1.7 and 10.1.1. Ventura+ crash on quit is **open-known** (vendor blames Apple). Windows high-DPI launch failure is **open-known**. | [^use-102] [^use-114] [^use-115] [^use-203] [^use-013] [^use-306] [^use-281] [^use-283] |
| Licence activation and sign-in | Final Draft desktop FD9–FD13 | FD13 login change "the worst experience"; trial key rejected; licence lost after a Windows upgrade or on a new laptop | 3 threads / 3 reviews | 2014 → 2026-10 (**current**) | Sign in via licensing.finaldraft.com first; sign out and restart | **FIXED 13.2.1** (macOS Sequoia sign-out). Other sign-in loops: **workaround only**. FD10 activation ended 2025-06-30. | [^use-115] [^use-116] [^use-058] [^use-306] [^use-281] [^use-285] |
| Formatting and element glitches | Final Draft desktop (various versions, FD10–FD13 where stated) | All-caps action pasted as a character; deleting text reformats the following text; dual dialogue "broken" (FD10); page count rose 112→124 after the FD10→FD12 upgrade; no Unicode (2016); FD13 "Send Outline to Script" duplicates | 6 threads / 3 reviews | 2013 → 2026-07 | Reformat tools; re-apply the template | **Unknown** for most. Blue highlight when opening older files in FD12/13 is **open-known**. | [^use-159] [^use-205] [^use-201] [^use-103] [^use-013] [^use-281] |
| Collaboration did not work | Final Draft 9 (CollaboWriter), FD10 | One editor at a time; chat lost on close | 2 threads / 0 reviews | 2014–2016 (**historical**) | Screen sharing | CollaboWriter was removed. 11.1.4 notes "Improved Collaboration". FD13 documents host-based real-time collaboration. | [^use-228] [^use-201] [^use-308] [^fd-101] |
| FDX and pagination round-trip errors between apps | Fade In, WriterDuet, Scrivener, Highland Pro, Movie Magic Screenwriter (Windows), Final Draft | Pages gained or lost; bold/italics dropped; 268 blank pages; WriterDuet FDX mismatched in Movie Magic Scheduling; Highland FDX corrupts apostrophes | 11 threads / 2 reviews | 2013 → 2026-11 (**current**) | Re-export through WriterSolo; Word/RTF conduit; manual fixes | **Ongoing area.** Fade In: 12 FDX fixes in v4–v5. Highland: FDX fixes **FIXED 3.4.0/3.4.1**. Fade In KB says length differences from FD are by design. | [^use-105] [^use-113] [^use-135] [^use-118] [^use-029] [^use-312] [^use-339] [^use-323] |
| Data loss and stale sync | WriterDuet iOS (and 2020 desktop) | Script vanished from the account; autosave/history lost work; stale mobile cache; cursor jumps pages; sign-in hangs; freezes after updates | 1 thread / 24 reviews | 2020 → 2026-08 (**current**) | Incognito window; refresh; "do not close while the indicator is red" | **Workaround only.** WriterDuet has no public changelog or known-issues list. | [^use-021] [^use-022] [^use-023] [^use-104] [^use-346] [^use-348] |
| Crashes and disappearing text | Slugline iOS (1.x and later), Slugline 2 Mac | Crashes every few minutes, some losing text; crash on new file; outline and lines disappear; Dropbox autosave error (2013) | 1 thread / 22 reviews | 2013 → 2026-10 (**current**) | None | **Unknown.** No vendor changelog checked; one review cites a developer fix in iOS 1.1.1. | [^use-036] [^use-037] [^use-038] [^use-160] |
| Data loss and iCloud conflicts | Highland Pro 3.x (2025–26) | Lost work; notes and Shelf items vanish; iCloud opens an older version; locked out as unpaid; lag on long scripts | 0 threads / 9 reviews | 2025-03 → 2026-07 | None | **FIXED 3.3.6** (sync conflicts that "could discard your edits") **and 3.4.0** (writing lost or replaced). | [^use-029] [^use-030] [^use-031] [^use-339] |
| Sync conflicts | Scrivener iOS/Mac (Dropbox) | Sync overwrote a newer file; conflicts; .fountain files sent to the trash (2012) | 1 thread / 11 reviews | 2012 → 2026-07 | Rename .fountain files to .txt (2012); sync discipline | **Unknown** (not checked in slice M) | [^use-161] [^use-053] [^use-054] |
| Script-mode formatting errors | Scrivener (script mode) | Dialogue breaks wrongly across pages; elements change by themselves (2020); freezes on certain words (iOS) | 5 threads / 1 review | 2013 → 2024 | Write in WriterSolo or FD and paste | **Unknown.** Staff logged a reproducible case (2020); no fix seen. | [^use-162] [^use-134] [^use-136] [^use-101] |
| Crashes and file location | Beat 1.974–2.0.x (Mac/iPad) | PDF export crash; iPad crash while typing; crash on save; files "gone" after an update; garbled text | 7 threads / 1 review | 2022 → 2026 | Delete backup files; look in the On My iPad folder | **FIXED per the maintainer in-thread** (not a T1 release note): PDF crash in 2 days; index cards in 1.996.4; iPad crash months later | [^use-143] [^use-144] [^use-145] [^use-146] [^use-147] [^use-149] |
| Not saving, glitchy, slow | Celtx (web/desktop) | Text not saved; PDF formatting off; copy-paste glitches; slow loading; charged after a cancelled trial (2026) | 5 threads / 2 reviews | **Historical:** 2013–2016. **Billing complaints:** 2026. | Switch apps | **Unknown.** Celtx's Jul–Sep 2025 notes say only "Various fixes"; a Safari pagination fix is dated 2025-06-30 in a separate release note. | [^use-163] [^use-102] [^use-060] [^use-340] [^use-342] [^use-343] |
| Crashes, outage, layout | Arc Studio iOS/web | Repeated crashes; page breaks hide text; UI bounces on iPhone; free tier rejects Safari/iPad; 17-hour outage (2025-12) | 0 threads / 11 reviews | 2022-02 → 2025-12 | Reset the offline cache | **Unknown.** No public changelog; App Store notes are generic. | [^use-025] [^use-027] [^use-061] [^use-349] [^use-310] |
| Sync and crash problems | Save the Cat!, Story Planner (planning apps) | Desktop↔iPad sync fails; old version opens; duplicated items; crashes; manual-save data loss | 0 threads / 17 reviews | 2015-08 → 2025-12 | Manual saves | **Unknown** (not checked) | [^use-043] [^use-044] [^use-048] |
| Minor bugs, mostly old | Fade In (Mac) 1.x–5.0 | Import dialog flicker on OS X 10.9; Tab stalls; title-page placement; a 2018 crash; "full screen" not native (2026) | 1 thread / 5 reviews | 2011 → 2026-02 (mostly **historical**) | None needed | **Mostly FIXED** per developer replies and the change log (no change-log entry found for the 2013 Tab stall). The 2026 "not true macOS full screen" review conflicts with the change log, which lists a native Mac full-screen mode from 4.0.4. | [^use-017] [^use-019] [^use-222] [^use-313] |
| Card corruption, collaboration loss, Linux freezes | KIT Scenarist, Trelby 2.4 | Cards lost after about 40; acts turn into cards; collaboration text disappears; keyboard freezes on Linux; large imports truncated | 5 threads / 0 reviews | 2020 → 2025 | Convert to folder | KIT discontinued (replaced by Story Architect). Trelby freeze unfixed in-thread. | [^use-154] [^use-155] [^use-153] [^use-152] |

**Cross-app pattern.** Desktop↔mobile handoff is the shared weak point. Sync or overwrite failures appear in reviews of Final Draft Go, WriterDuet, Highland Pro, Scrivener, Slugline, Story Planner and Save the Cat![^use-002][^use-021][^use-030][^use-053][^use-036][^use-048][^use-043]. Vendors handle conflicts differently:
- Highland Pro now keeps unsaved edits and saves the conflicting version to Backups[^use-339].
- Final Draft asks users to close a script on one device before opening it on another[^use-299].
- WriterDuet asks users to watch a red/yellow/green sync indicator[^use-348].

## Patterns by user type

- **Professionals vs aspiring writers.**
  - 33 threads carry a `PRO` code (10 forum, 23 professional/editorial) and 9 reviews do.
  - **What pros value:** the production toolkit. In the professional/editorial slice, revision mode appears in 7 sources, locked pages in 5, scene numbering in 5 and FDX in 4[^use-219][^use-203].
  - **How pros work:** they often draft elsewhere (Scrivener, Highland, Fade In, Word) and finish in a production-capable app[^use-132][^use-165][^use-205]. They use FD "begrudgingly" or only when required[^use-165][^use-111].
  - **What aspiring writers value:** choices driven by price (WriterDuet free tier, Celtx, Trelby, Fade In)[^use-102][^use-108][^use-117]. They dominate complaints about free-tier caps and praise auto-formatting[^use-025][^use-024].
  - **Survey data:** a 2019 survey of 2,128 writers (11% professional) found 93% of pros had used Final Draft, against 76% of aspiring writers[^use-214].
- **Film vs TV.**
  - TV rooms break story on physical boards. Remote rooms in 2020 missed the whiteboard and adopted shared tools[^use-236][^use-225][^use-226].
  - TV script-coordinator jobs ask for Final Draft[^use-220].
  - UK comedy and radio writers needed templates that US-centric apps lacked[^use-166][^use-170][^use-171].
  - No film-vs-TV difference appears in the reviews.
- **Mac vs Windows vs Linux.** The evidence is thin.
  - Two forum users found FD worse on Mac than on Windows (about 2023)[^use-115].
  - Movie Magic Screenwriter for Windows ran "several releases behind" the Mac version[^use-105].
  - Linux users turn to Fade In, KIT Scenarist and Trelby[^use-104][^use-108][^use-151].
  - Windows-specific bugs: activation after an OS upgrade and a ScriptNotes crash[^use-058][^use-004].
- **Mobile users.** This is the clearest segment.
  - iPad-first writers want desktop-class apps[^use-004][^use-008][^use-021].
  - Mobile apps carry far more bug reports than desktop apps. Share of reviews reporting a bug:

    | App | Reviews reporting a bug |
    |---|---|
    | Final Draft Go | 86 of 108 |
    | WriterDuet iOS | 24 of 40 |
    | Slugline iOS | 20 of 31 |
    | Scrivener iOS | 20 of 40 |
    | Fade In Mac | 5 of 15 |
    | Slugline 2 Mac | 2 of 16 |

    Sources: [^use-002][^use-021][^use-036][^use-050][^use-017][^use-033]

## Is Final Draft or FDX compatibility professionally required?

The project brief asked for this to be verified rather than assumed. The evidence supports this conclusion: **FDX export is effectively required to hand a script to production, but owning Final Draft is not, except where a job or room mandates it.**

- **FDX is needed downstream.**
  - Movie Magic Scheduling imports breakdowns from ".fdx, .sex, or Movie Magic Screenwriter" files[^use-234].
  - The ScriptE script-supervisor app imports PDF, FDX or .mmx. It needs scene numbers and locked pages/A-pages, and crashes on badly formatted scripts[^use-233].
  - On Craig Mazin's productions he writes in Fade In and an assistant converts the script to FDX for the script supervisor's software[^use-200].
  - A forum user found WriterDuet's FDX did not match Final Draft's in Movie Magic Scheduling and Gorilla breakdowns (about 2017)[^use-113].
  - Final Draft 13 itself documents a Movie Magic Scheduling export[^fd-101].
- **The app itself is not needed for writing or submitting.**
  - "The industry standard is PDF" for sending and reading scripts[^use-201]. The Nicholl Fellowship accepts PDF only[^use-227].
  - A podcast host who owns a competing app says production software matters to "maybe 100 people in all of Hollywood", and that good apps export FDX[^use-203].
  - Fade In opened and exported FDX cleanly enough for professional use (2011, 2024)[^use-222][^use-200].
- **Where FD is mandated.**
  - A DreamWorks TV script-coordinator posting (2023) requires working knowledge of Final Draft[^use-220].
  - Some rooms use FD's collaboration mode; the speaker disclosed an FD sponsorship[^use-215].
  - FD was found on 59% of identified contest scripts in 2016–18[^use-214].
- **The catch is fidelity.** FDX round-trips still gain or lose pages and formatting in every app (11 threads; see Common bugs). Both Fade In and Highland shipped FDX fixes in 2025–26[^use-312][^use-339].
  - *Recommendation:* customapp should treat FDX and pagination fidelity as a tested feature, not a checkbox.

## Limitations

- **r/Screenwriting, the task's named primary source, could not be accessed by any permitted tool this session.** Every route failed:
  - the old.reddit JSON endpoint redirected to a login wall;
  - www.reddit.com served a bot challenge, which was not bypassed;
  - WebFetch and WebSearch refuse the domain;
  - the built-in browser refused it.

  No mirrors or caches were used. **The acceptance criterion "at least 30 Reddit threads read in full" is therefore NOT met.** The substitute sample is 98 non-Reddit discussion sources (73 forum threads + 25 professional/editorial), 465 reviews and 70 T1 bug sources. Eight Reddit thread IDs found in task 01 are logged in `research/reddit/threads.csv` as unopened (`read_in_full=no`). They are not counted or cited, and a later session can open them if access changes.
- **Done Deal Pro, a major screenwriting forum, was offline** (NXDOMAIN on every domain)[^use-131]. Other blocked sources:
  - the Arc Studio feedback board (403)[^use-172];
  - IndieTalk (403)[^use-176];
  - Capterra, G2, GetApp and Software Advice (403)[^use-063][^use-064][^use-065][^use-066].
- **Apple's review RSS feed stopped mid-run**[^use-003]. Only one page with app versions was read (Final Draft Go, 49 reviews, versions 7.3.2–7.5.1)[^use-002]. The rest are Apple's default 10 "most helpful" reviews per storefront, which carry no app version and skew negative. For example, 67 of 108 Final Draft Go reviews are 1-star, while its US average is 4.0 from 1,806 ratings[^use-001].
- **The professional slice is narrow.** 19 of its 25 coded sources are Scriptnotes or johnaugust.com. John August owns Highland, a competitor, and Craig Mazin writes in Fade In and is openly critical of Final Draft. Counts there are pages, not independent people, and many complaints concern FD7–FD10[^use-200][^use-201].
- **Other skews:**
  - GitHub issue trackers (21 threads) are bug-heavy by design and cover small open-source apps.
  - Stage 32 dates are approximate, derived from "N years ago" labels.
  - Hacker News represents technologists.
  - The British Comedy Guide represents UK comedy and radio writers, 2007–2019.
- **Sample bias.** The sample skews toward aspiring writers, US/English-language users, mobile apps (most store reviews are iOS) and people with problems. Reviews include planning apps (Story Planner, Save the Cat!) and Scrivener, which inflate the character-tool, outline and sync counts.
- **Date range.** Threads run 2003–2026 and reviews 2012-04-18 to 2026-12-11. Many complaints are historical, and rows are marked as such.
- **Fix status is limited.** Final Draft's release notes rarely itemise fixes. Developer replies in the App Store were treated as claims, not confirmation. Slugline, Scrivener, Save the Cat! and Story Planner changelogs were not checked.
- **Reading method.** Some Scrivener-forum threads were read through WebFetch summaries after the forum's API rate-limited the session.
- **URL spot-check.** A fresh verifier re-opened a stratified random 17 of 161 footnotes (≈10.6%): 11 fully supported, 6 partly (over-attribution of detail, not fabrication), 0 unsupported. All six were corrected and one push-factor row removed (research/notes/task03/spotcheck.md). This partial-support rate (≈35%) is higher than in tasks 01–02, so treat single-source detail in this file with extra caution.

## Footnotes

[^fd-101]: Final Draft (Cast & Crew) — "Final Draft 13 User Guide (Mac)" (manual). https://www.finaldraft.com/downloads/manuals/fd13-user-guide-mac-exported.pdf · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 (Mac user guide; file dated 2026-07-10)
[^use-001]: Apple iTunes Search API — "iTunes Search/Lookup API: app IDs, current versions, US rating counts" (app-store). https://itunes.apple.com/lookup?id=1614876398,6450966627,488557039,1237820649,1502887007,6612007609,1483507254,6458740044,1495073895,860024390&country=us · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^use-002]: Apple App Store RSS — "Customer Reviews RSS: Final Draft Go (US, most recent, page 1)" (app-store). https://itunes.apple.com/us/rss/customerreviews/page=1/id=1614876398/sortby=mostrecent/json · Tier T3 · accessed 2026-12-16 · applies to: 49 reviews dated 2026-03-22 to 2026-12-11, app versions 7.3.2–7.5.1
[^use-003]: Apple App Store RSS — "Customer Reviews RSS: all other pages/apps/storefronts (dead end)" (app-store). https://itunes.apple.com/us/rss/customerreviews/page=2/id=1614876398/sortby=mostrecent/json · Tier T3 · accessed 2026-12-16 · applies to: date not stated
[^use-004]: Apple App Store (developer Cast & Crew Production Software) — "App Store customer reviews: Final Draft Go (iOS/iPadOS) (US storefront)" (app-store). https://apps.apple.com/us/app/id1614876398?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2023-05-15 to 2026-05-16, app versions 7.3.2–7.3.2
[^use-005]: Apple App Store (developer Cast & Crew Production Software) — "App Store customer reviews: Final Draft Go (iOS/iPadOS) (GB storefront)" (app-store). https://apps.apple.com/gb/app/id1614876398?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2023-05-17 to 2026-11-17, app version not shown
[^use-006]: Apple App Store (developer Cast & Crew Production Software) — "App Store customer reviews: Final Draft Go (iOS/iPadOS) (CA storefront)" (app-store). https://apps.apple.com/ca/app/id1614876398?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2025-03-23 to 2026-08-11, app version not shown
[^use-007]: Apple App Store (developer Cast & Crew Production Software) — "App Store customer reviews: Final Draft Go (iOS/iPadOS) (AU storefront)" (app-store). https://apps.apple.com/au/app/id1614876398?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2024-05-06 to 2026-10-23, app version not shown
[^use-008]: Apple App Store (developer Cast & Crew Production Software) — "App Store customer reviews: Final Draft Go (iOS/iPadOS) (IN storefront)" (app-store). https://apps.apple.com/in/app/id1614876398?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2023-06-10 to 2026-04-02, app version not shown
[^use-010]: Apple App Store (developer Cast & Crew Production Software) — "App Store customer reviews: Final Draft Go (iOS/iPadOS) (NZ storefront)" (app-store). https://apps.apple.com/nz/app/id1614876398?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 2 reviews dated 2024-01-30 to 2024-02-04, app version not shown
[^use-013]: Apple Mac App Store (developer Cast & Crew Production Software) — "App Store customer reviews: Final Draft 13 (Mac App Store) (US storefront)" (app-store). https://apps.apple.com/us/app/id6450966627?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 6 reviews dated 2024-03-14 to 2026-03-21, app version not shown
[^use-015]: Apple Mac App Store (developer Cast & Crew Production Software) — "App Store customer reviews: Final Draft 13 (Mac App Store) (CA storefront)" (app-store). https://apps.apple.com/ca/app/id6450966627?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 1 reviews dated 2025-05-08 to 2025-05-08, app version not shown
[^use-017]: Apple Mac App Store (developer Kent Tessman) — "App Store customer reviews: Fade In (Mac App Store) (US storefront)" (app-store). https://apps.apple.com/us/app/id488557039?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2012-04-18 to 2026-03-12, app version not shown
[^use-018]: Apple Mac App Store (developer Kent Tessman) — "App Store customer reviews: Fade In (Mac App Store) (GB storefront)" (app-store). https://apps.apple.com/gb/app/id488557039?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 2 reviews dated 2012-10-17 to 2014-09-27, app version not shown
[^use-019]: Apple Mac App Store (developer Kent Tessman) — "App Store customer reviews: Fade In (Mac App Store) (CA storefront)" (app-store). https://apps.apple.com/ca/app/id488557039?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 2 reviews dated 2013-01-29 to 2016-02-03, app version not shown
[^use-021]: Apple App Store (developer WriterDuet Inc.) — "App Store customer reviews: WriterDuet (iOS) (US storefront)" (app-store). https://apps.apple.com/us/app/id1237820649?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2024-09-26 to 2026-06-01, app version not shown
[^use-022]: Apple App Store (developer WriterDuet Inc.) — "App Store customer reviews: WriterDuet (iOS) (GB storefront)" (app-store). https://apps.apple.com/gb/app/id1237820649?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2017-08-10 to 2026-08-21, app version not shown
[^use-023]: Apple App Store (developer WriterDuet Inc.) — "App Store customer reviews: WriterDuet (iOS) (CA storefront)" (app-store). https://apps.apple.com/ca/app/id1237820649?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2022-02-26 to 2026-06-12, app version not shown
[^use-024]: Apple App Store (developer WriterDuet Inc.) — "App Store customer reviews: WriterDuet (iOS) (AU storefront)" (app-store). https://apps.apple.com/au/app/id1237820649?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2018-04-07 to 2025-03-22, app version not shown
[^use-025]: Apple App Store (developer Arc Studio Labs) — "App Store customer reviews: Arc Studio Screenwriting (iOS) (US storefront)" (app-store). https://apps.apple.com/us/app/id1502887007?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2022-02-13 to 2025-08-05, app version not shown
[^use-026]: Apple App Store (developer Arc Studio Labs) — "App Store customer reviews: Arc Studio Screenwriting (iOS) (GB storefront)" (app-store). https://apps.apple.com/gb/app/id1502887007?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 6 reviews dated 2021-01-26 to 2025-03-02, app version not shown
[^use-027]: Apple App Store (developer Arc Studio Labs) — "App Store customer reviews: Arc Studio Screenwriting (iOS) (CA storefront)" (app-store). https://apps.apple.com/ca/app/id1502887007?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 3 reviews dated 2022-04-20 to 2024-08-15, app version not shown
[^use-029]: Apple App Store (developer Quote-Unquote LLC) — "App Store customer reviews: Highland Pro (iOS/Mac) (US storefront)" (app-store). https://apps.apple.com/us/app/id6612007609?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2025-05-08 to 2026-07-03, app version not shown
[^use-030]: Apple App Store (developer Quote-Unquote LLC) — "App Store customer reviews: Highland Pro (iOS/Mac) (GB storefront)" (app-store). https://apps.apple.com/gb/app/id6612007609?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 8 reviews dated 2025-03-14 to 2026-11-07, app version not shown
[^use-031]: Apple App Store (developer Quote-Unquote LLC) — "App Store customer reviews: Highland Pro (iOS/Mac) (CA storefront)" (app-store). https://apps.apple.com/ca/app/id6612007609?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 7 reviews dated 2025-03-05 to 2026-11-25, app version not shown
[^use-032]: Apple App Store (developer Quote-Unquote LLC) — "App Store customer reviews: Highland Pro (iOS/Mac) (AU storefront)" (app-store). https://apps.apple.com/au/app/id6612007609?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 2 reviews dated 2025-09-09 to 2026-11-14, app version not shown
[^use-033]: Apple Mac App Store (developer Act Focused Media) — "App Store customer reviews: Slugline 2 (Mac App Store) (US storefront)" (app-store). https://apps.apple.com/us/app/id1483507254?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2020-05-07 to 2023-05-05, app version not shown
[^use-036]: Apple App Store (developer Act Focused Media) — "App Store customer reviews: Slugline: Simply Screenwriting (iOS) (US storefront)" (app-store). https://apps.apple.com/us/app/id1217359226?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2017-11-08 to 2025-11-05, app version not shown
[^use-037]: Apple App Store (developer Act Focused Media) — "App Store customer reviews: Slugline: Simply Screenwriting (iOS) (GB storefront)" (app-store). https://apps.apple.com/gb/app/id1217359226?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2018-05-07 to 2026-11-20, app version not shown
[^use-038]: Apple App Store (developer Act Focused Media) — "App Store customer reviews: Slugline: Simply Screenwriting (iOS) (CA storefront)" (app-store). https://apps.apple.com/ca/app/id1217359226?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 7 reviews dated 2019-10-26 to 2026-10-26, app version not shown
[^use-040]: Apple App Store (developer Kaikki on haurasta Oy) — "App Store customer reviews: (beat) for iOS (US storefront)" (app-store). https://apps.apple.com/us/app/id6458740044?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2024-05-17 to 2026-10-06, app version not shown
[^use-041]: Apple App Store (developer Kaikki on haurasta Oy) — "App Store customer reviews: (beat) for iOS (GB storefront)" (app-store). https://apps.apple.com/gb/app/id6458740044?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 9 reviews dated 2024-06-23 to 2025-12-22, app version not shown
[^use-042]: Apple App Store (developer Blake Snyder Enterprises) — "App Store customer reviews: Save the Cat! (iOS) (US storefront)" (app-store). https://apps.apple.com/us/app/id1495073895?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2020-05-08 to 2026-01-06, app version not shown
[^use-043]: Apple App Store (developer Blake Snyder Enterprises) — "App Store customer reviews: Save the Cat! (iOS) (GB storefront)" (app-store). https://apps.apple.com/gb/app/id1495073895?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 5 reviews dated 2020-08-11 to 2023-05-23, app version not shown
[^use-044]: Apple App Store (developer Blake Snyder Enterprises) — "App Store customer reviews: Save the Cat! (iOS) (CA storefront)" (app-store). https://apps.apple.com/ca/app/id1495073895?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 5 reviews dated 2020-06-26 to 2021-08-20, app version not shown
[^use-046]: Apple App Store (developer Bartolome Masco Lopez) — "App Store customer reviews: Story Planner for Writers (iOS) (US storefront)" (app-store). https://apps.apple.com/us/app/id860024390?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2019-03-05 to 2023-05-09, app version not shown
[^use-047]: Apple App Store (developer Bartolome Masco Lopez) — "App Store customer reviews: Story Planner for Writers (iOS) (GB storefront)" (app-store). https://apps.apple.com/gb/app/id860024390?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2017-10-07 to 2024-10-12, app version not shown
[^use-048]: Apple App Store (developer Bartolome Masco Lopez) — "App Store customer reviews: Story Planner for Writers (iOS) (CA storefront)" (app-store). https://apps.apple.com/ca/app/id860024390?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2020-05-26 to 2025-10-02, app version not shown
[^use-050]: Apple App Store (developer Literature & Latte) — "App Store customer reviews: Scrivener (iOS) (US storefront)" (app-store). https://apps.apple.com/us/app/id972387337?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2017-07-12 to 2024-10-04, app version not shown
[^use-052]: Apple App Store (developer Literature & Latte) — "App Store customer reviews: Scrivener (iOS) (CA storefront)" (app-store). https://apps.apple.com/ca/app/id972387337?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2018-10-20 to 2026-05-03, app version not shown
[^use-053]: Apple App Store (developer Literature & Latte) — "App Store customer reviews: Scrivener (iOS) (AU storefront)" (app-store). https://apps.apple.com/au/app/id972387337?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2018-01-19 to 2026-07-15, app version not shown
[^use-054]: Apple Mac App Store (developer Literature & Latte) — "App Store customer reviews: Scrivener 3 (Mac App Store) (US storefront)" (app-store). https://apps.apple.com/us/app/id1310686187?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2017-12-03 to 2026-07-19, app version not shown
[^use-058]: Trustpilot — "Final Draft (finaldraft.com) reviews" (review). https://www.trustpilot.com/review/finaldraft.com · Tier T3 · accessed 2026-12-16 · applies to: 8 reviews dated 2025-01-05 to 2026-10-20, app version not shown
[^use-060]: Trustpilot — "Celtx (celtx.com) reviews" (review). https://www.trustpilot.com/review/celtx.com · Tier T3 · accessed 2026-12-16 · applies to: 5 reviews dated 2022-09-16 to 2026-08-17, app version not shown
[^use-061]: Trustpilot — "Arc Studio (arcstudiopro.com) reviews" (review). https://www.trustpilot.com/review/arcstudiopro.com · Tier T3 · accessed 2026-12-16 · applies to: 9 reviews dated 2021-03-03 to 2025-12-05, app version not shown
[^use-063]: Capterra — "Capterra: Final Draft reviews (blocked)" (review). https://www.capterra.com/p/180262/Final-Draft/reviews/ · Tier T3 · accessed 2026-12-16 · applies to: date not stated
[^use-064]: G2 — "G2: Final Draft reviews (blocked)" (review). https://www.g2.com/products/final-draft/reviews · Tier T3 · accessed 2026-12-16 · applies to: date not stated
[^use-065]: GetApp — "GetApp: Final Draft reviews (blocked)" (review). https://www.getapp.com/media-communications-software/a/final-draft/reviews/ · Tier T3 · accessed 2026-12-16 · applies to: date not stated
[^use-066]: Software Advice — "Software Advice: Fade In Pro (blocked)" (review). https://www.softwareadvice.com/screenwriting/fade-in-pro-profile/ · Tier T3 · accessed 2026-12-16 · applies to: date not stated
[^use-073]: MacUpdate — "MacUpdate: Final Draft user reviews" (review). https://final-draft.macupdate.com/ · Tier T3 · accessed 2026-12-16 · applies to: 5 reviews dated 2016-10-17 to 2019-03-01, app versions 10.0.0–11.0.1
[^use-074]: MacUpdate — "MacUpdate: Fade In user reviews" (review). https://fade-in.macupdate.com/ · Tier T3 · accessed 2026-12-16 · applies to: 4 reviews dated 2014-01-10 to 2016-02-08, app versions 1.2.464–2.0.537
[^use-100]: Stage 32 — "Stage 32 Screenwriting Lounge: Celtx vs Fade In - Screenwriting Software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Celtx-vs-Fade-In-Screenwriting-Software · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2015 (11 years ago)
[^use-101]: Stage 32 — "Stage 32 Screenwriting Lounge: Final Draft only acceptable script format?" (forum-thread). https://www.stage32.com/lounge/screenwriting/Final-Draft-only-acceptable-script-format · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2013 (13 years ago)
[^use-102]: Stage 32 — "Stage 32 Screenwriting Lounge: Screenwriting software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Screenwriting-software-15 · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2020 (6 years ago)
[^use-103]: Stage 32 — "Stage 32 Screenwriting Lounge: Need info on final draft" (forum-thread). https://www.stage32.com/lounge/screenwriting/Need-info-on-final-draft · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2024 (2 years ago)
[^use-104]: Stage 32 — "Stage 32 Screenwriting Lounge: Software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Software-5 · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2020 (6 years ago)
[^use-105]: Stage 32 — "Stage 32 Screenwriting Lounge: Best Screenwriting Software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Best-Screenwriting-Software · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2013 (13 years ago; replies to ~2022)
[^use-106]: Stage 32 — "Stage 32 Screenwriting Lounge: Best software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Best-software · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2014 (12 years ago; replies to ~2020)
[^use-107]: Stage 32 — "Stage 32 Screenwriting Lounge: Best script writing software ?" (forum-thread). https://www.stage32.com/lounge/screenwriting/Best-script-writing-software · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2018 (8 years ago; replies ~2019)
[^use-108]: Stage 32 — "Stage 32 Screenwriting Lounge: Best Screenwriting Software?" (forum-thread). https://www.stage32.com/lounge/screenwriting/Best-Screenwriting-Software-2 · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2024 (2 years ago)
[^use-109]: Stage 32 — "Stage 32 Screenwriting Lounge: Advice For the Tech Challenged" (forum-thread). https://www.stage32.com/lounge/screenwriting/Advice-For-the-Tech-Challenged · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2019 (7 years ago)
[^use-110]: Stage 32 — "Stage 32 Screenwriting Lounge: Harder to find cheap writing software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Harder-to-find-cheap-writing-software · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2024 (2 years ago)
[^use-111]: Stage 32 — "Stage 32 Screenwriting Lounge: Screenwriting Software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Screenwriting-Software-24 · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2025 (1 year ago)
[^use-112]: Stage 32 — "Stage 32 Screenwriting Lounge: Screenwritng Software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Screenwritng-Software · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2014 (12 years ago)
[^use-113]: Stage 32 — "Stage 32 Screenwriting Lounge: Found a deal on Final Draft." (forum-thread). https://www.stage32.com/lounge/screenwriting/Found-a-deal-on-Final-Draft · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2017 (9 years ago)
[^use-114]: Stage 32 — "Stage 32 Screenwriting Lounge: Has Apple just pottied on Final Draft again or are they in cahoots??" (forum-thread). https://www.stage32.com/lounge/screenwriting/Has-Apple-just-pottied-on-Final-Draft-again-or-are-they-in-cahoots · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2020 (6 years ago)
[^use-115]: Stage 32 — "Stage 32 Screenwriting Lounge: A Final Draft 13 update question" (forum-thread). https://www.stage32.com/lounge/screenwriting/A-Final-Draft-13-update-question · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2023 (3 years ago; replies ~2025)
[^use-116]: Stage 32 — "Stage 32 Screenwriting Lounge: Script writing software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Script-writing-software · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2020 (6 years ago; replies ~2022)
[^use-117]: Stage 32 — "Stage 32 Screenwriting Lounge: Software Ideas??" (forum-thread). https://www.stage32.com/lounge/screenwriting/Software-Ideas · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2016 (10 years ago)
[^use-118]: Stage 32 — "Stage 32 Screenwriting Lounge: Moving from Final Draft- Recommendations needed" (forum-thread). https://www.stage32.com/lounge/screenwriting/Moving-from-Final-Draft-Recommendations-needed · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2019 (7 years ago)
[^use-119]: Stage 32 — "Stage 32 Screenwriting Lounge: Final Draft vs other software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Final-Draft-vs-other-software · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2023 (3 years ago)
[^use-120]: Hacker News (Y Combinator) — "Hacker News: Show HN: Arc Studio Pro – Collaborative Editing/Version Control for Screenplays" (forum-thread). https://news.ycombinator.com/item?id=18005172 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2018-09-17
[^use-121]: Hacker News (Y Combinator) — "Hacker News: Fountain – A markup language for screenwriting" (forum-thread). https://news.ycombinator.com/item?id=10482517 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2015-10-31
[^use-124]: Hacker News (Y Combinator) — "Hacker News: The Screenplay Format Reference" (forum-thread). https://news.ycombinator.com/item?id=26306809 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2021-03-01
[^use-126]: Hacker News (Y Combinator) — "Hacker News: How I Wrote the Screenplay for “Arrival” and What I Learned Doing It" (forum-thread). https://news.ycombinator.com/item?id=13097103 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2016-12-03
[^use-131]: Done Deal Pro — "Done Deal Pro discussion board (domain check)" (forum-thread). https://messageboard.done-deal-pro.com/ · Tier T3 · accessed 2026-12-16 · applies to: date not stated
[^use-132]: Literature & Latte forum — "L&L forum: Scrivener as the main screenwriting program" (forum-thread). https://forum.literatureandlatte.com/t/scrivener-as-the-main-screenwriting-program/150039 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2025-08-27
[^use-133]: Literature & Latte forum — "L&L forum: Will Scrivener substitute for Final Draft?" (forum-thread). https://forum.literatureandlatte.com/t/will-scrivener-substitute-for-final-draft/31985 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2015-11-23
[^use-134]: Literature & Latte forum — "L&L forum: Screenplay writing" (forum-thread). https://forum.literatureandlatte.com/t/screenplay-writing/137977 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2023-12-04
[^use-135]: Literature & Latte forum — "L&L forum: Scrivener 1 script settings, FDX format" (forum-thread). https://forum.literatureandlatte.com/t/scrivener-1-script-settings-fdx-format/152950 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2026-01-29
[^use-136]: Literature & Latte forum — "L&L forum: A-list Screenwriters call out Scrivener flaws at AFF 2017 event." (forum-thread). https://forum.literatureandlatte.com/t/a-list-screenwriters-call-out-scrivener-flaws-at-aff-2017-event/38486 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2017-11-24
[^use-139]: GitHub (project issue tracker) — "Beat GitHub issue #107: Two small suggestions re: revisions" (forum-thread). https://github.com/lmparppei/Beat/issues/107 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2022-02-14
[^use-143]: GitHub (project issue tracker) — "Beat GitHub issue #127: Bug: Export to PDF and print crashing app since updating to 1.97.4" (forum-thread). https://github.com/lmparppei/Beat/issues/127 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2022-11-15
[^use-144]: GitHub (project issue tracker) — "Beat GitHub issue #163: Bug: Crashing when typing after latest update" (forum-thread). https://github.com/lmparppei/Beat/issues/163 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2025-01-19
[^use-145]: GitHub (project issue tracker) — "Beat GitHub issue #180: Bug: Crashes whenever I try to save project" (forum-thread). https://github.com/lmparppei/Beat/issues/180 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2025-10-01
[^use-146]: GitHub (project issue tracker) — "Beat GitHub issue #209: Bug: Files gone after update" (forum-thread). https://github.com/lmparppei/Beat/issues/209 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2026-09-27
[^use-147]: GitHub (project issue tracker) — "Beat GitHub issue #162: So many problems now" (forum-thread). https://github.com/lmparppei/Beat/issues/162 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2024-08-31
[^use-149]: GitHub (project issue tracker) — "Beat GitHub issue #134: Bug: Index Card view error" (forum-thread). https://github.com/lmparppei/Beat/issues/134 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2023-08-10
[^use-151]: GitHub (project issue tracker) — "Trelby #36: Meta thread for any potential future for trelby" (forum-thread). https://github.com/trelby/trelby/issues/36 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2024-09-23
[^use-152]: GitHub (project issue tracker) — "Trelby #51: A few issues with 2.4" (forum-thread). https://github.com/trelby/trelby/issues/51 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2024-12-27
[^use-153]: GitHub (project issue tracker) — "Trelby #19: Strange freezing up every 5-10 minutes." (forum-thread). https://github.com/trelby/trelby/issues/19 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2024-01-23
[^use-154]: GitHub (project issue tracker) — "KIT Scenarist #957: Cards / Acts issues" (forum-thread). https://github.com/dimkanovikov/KITScenarist/issues/957 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2021-11-16
[^use-155]: GitHub (project issue tracker) — "KIT Scenarist #880: collaborating Problems" (forum-thread). https://github.com/dimkanovikov/KITScenarist/issues/880 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2020-04-26
[^use-158]: Literature & Latte forum — "L&L forum: World building and character building tools" (forum-thread). https://forum.literatureandlatte.com/t/world-building-and-character-building-tools/51328 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2020-09-07
[^use-159]: Literature & Latte forum — "L&L forum: Potential Scrivener buyer/user - moving text between Scrivener and Movie Magic" (forum-thread). https://forum.literatureandlatte.com/t/potential-scrivener-buyer-user-moving-text-between-scrivener-and-movie/95027 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2021-03-20
[^use-160]: Literature & Latte forum — "L&L forum: Slugline screenwriting app" (forum-thread). https://forum.literatureandlatte.com/t/slugline-screenwriting-app/22100 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2013-04-19
[^use-161]: Literature & Latte forum — "L&L forum: Scrivener, the iPad & a lost screenwriter" (forum-thread). https://forum.literatureandlatte.com/t/scrivener-the-ipad-a-lost-screenwriter/17266 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2012-03-15
[^use-162]: Literature & Latte forum — "L&L forum: Screenwriting elements change on their own" (forum-thread). https://forum.literatureandlatte.com/t/screenwriting-elements-change-on-their-own/49283 · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2020-03-19
[^use-163]: Stage 32 — "Stage 32: Celtx took a dump: can you recommend a free scriptwriting software?" (forum-thread). https://www.stage32.com/lounge/screenwriting/Celtx-took-a-dump-can-you-recommend-a-free-scriptwriting-software · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2016 (10 years ago)
[^use-164]: Stage 32 — "Stage 32: Screenwriting Programs" (forum-thread). https://www.stage32.com/lounge/screenwriting/Screenwriting-Programs-4 · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2021 (5 years ago)
[^use-165]: Stage 32 — "Stage 32: Scriptwriting Software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Scriptwriting-Software · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2020 (6 years ago)
[^use-166]: British Comedy Guide forums — "British Comedy Guide forums: Script writing software (3 pages)" (forum-thread). https://www.comedy.co.uk/forums/thread/19893/ · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2011-01-19 to 2016-03
[^use-167]: British Comedy Guide forums — "British Comedy Guide forums: Fade In Pro" (forum-thread). https://www.comedy.co.uk/forums/thread/30349/ · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2014-06-05
[^use-168]: British Comedy Guide forums — "British Comedy Guide forums: Writing software or manual? (2 pages)" (forum-thread). https://www.comedy.co.uk/forums/thread/30554/ · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2014-07-16
[^use-169]: British Comedy Guide forums — "British Comedy Guide forums: Final Draft on offer" (forum-thread). https://www.comedy.co.uk/forums/thread/35399/ · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2019-12-08
[^use-170]: British Comedy Guide forums — "British Comedy Guide forums: What is the best software for writing Sitcoms? (2 pages)" (forum-thread). https://www.comedy.co.uk/forums/thread/3838/ · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2007-11-17
[^use-171]: British Comedy Guide forums — "British Comedy Guide forums: Final Draft etc. (3 pages)" (forum-thread). https://www.comedy.co.uk/forums/thread/9564/ · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2008-10-04
[^use-172]: Arc Studio — "Arc Studio Pro feedback board" (other). https://feedback.arcstudiopro.com/ · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^use-173]: DVinfo.net — "DVinfo.net forum: Final Draft - FADE IN:" (forum-thread). https://www.dvinfo.net/forum/totem-poll-totally-off-topic-everything-media/6979-final-draft-fade.html · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2003-02-16
[^use-176]: IndieTalk — "IndieTalk: new screenwriting software" (forum-thread). https://indietalk.com/threads/new-screenwriting-software.17959 · Tier T3 · accessed 2026-12-16 · applies to: date not stated
[^use-177]: Stage 32 — "Stage 32: "Note Card" Apps" (forum-thread). https://www.stage32.com/lounge/screenwriting/Note-Card-Apps · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2023 (3 years ago)
[^use-200]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes, Episode 646: Industry Software, Transcript" (blog). https://johnaugust.com/2024/scriptnotes-episode-646-industry-software-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2024-07-15
[^use-201]: johnaugust.com (Scriptnotes podcast) — "Transcript of Scriptnotes, 268 (Sometimes You Need a Montage)" (blog). https://johnaugust.com/2016/scriptnotes-ep-268-sometimes-you-need-a-montage-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2016-09-27
[^use-203]: johnaugust.com (Scriptnotes podcast) — "Transcript of Scriptnotes, 236 (Franchises and Final Draft)" (blog). https://johnaugust.com/2016/scriptnotes-ep-236-franchises-and-final-draft-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2016-02-14
[^use-204]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes, Episode 497: When You're the Boss, Transcript" (blog). https://johnaugust.com/2021/scriptnotes-episode-497-when-youre-the-boss-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2021-05-21
[^use-205]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes, Ep 349: Putting Words on the Page — Transcript" (blog). https://johnaugust.com/2018/scriptnotes-ep-349-putting-words-on-the-page-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2018-05-15
[^use-207]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes, Episode 677: Puzzle Box Storytelling, Transcript" (blog). https://johnaugust.com/2025/scriptnotes-episode-677-puzzle-box-storytelling-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2025-03-17
[^use-208]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes, Episode 652: Rituals, Transcript" (blog). https://johnaugust.com/2024/scriptnotes-episode-652-rituals-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2024-10-07
[^use-209]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes, Episode 651: The Live Edit, Transcript" (blog). https://johnaugust.com/2024/scriptnotes-episode-651-the-live-edit-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2024-09-10
[^use-211]: johnaugust.com (Scriptnotes podcast) — "Using Avoidance as Character Motivation (Scriptnotes Ep. 731 full transcript page)" (blog). https://johnaugust.com/2026/avoidance-and-other-anti-quests · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2026-04-14
[^use-212]: johnaugust.com — "Switching from Final Draft to Highland" (blog). https://johnaugust.com/2015/switching-from-final-draft-to-highland · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2015-10-08
[^use-213]: Kevin Frasure (Substack) — "No Need to Fear: Choosing the Right Screenwriting Software" (blog). https://kevinfrasure.substack.com/p/no-need-to-fear-choosing-the-right · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2025-12-27
[^use-214]: Stephen Follows — "Who dominates the screenwriting software market?" (other). https://stephenfollows.com/p/screenwriting-software-market · Tier T2 · accessed 2026-12-16 · applies to: dated 2019-03-11
[^use-215]: Michael Jamin (podcast transcript) — "Ep 118 - October 28th Webinar Q&A" (video). https://michaeljamin.com/ep-118-october-28th-webinar-qa/ · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2024-01-31
[^use-216]: Ken Levine (blog) — "By Ken Levine: Final Draft revenge" (blog). http://kenlevine.blogspot.com/2006/04/final-draft-revenge.html · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2006-04-25
[^use-219]: johnaugust.com (Scriptnotes podcast) — "Transcript of Scriptnotes, Ep. 30 (How to be the script department)" (blog). https://johnaugust.com/2012/scriptnotes-ep-30-how-to-be-the-script-department-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2012-03-28
[^use-220]: NBCUniversal via career.com — "DreamWorks TV - Script Coordinator (NBCUniversal job posting)" (other). https://www.career.com/job/nbcuniversal/dreamworks-tv-script-coordinator/4552ca10-05eb-45b5-9a37-e2627d8d9b97 · Tier T2 · accessed 2026-12-16 · applies to: dated 2023-05-15
[^use-222]: johnaugust.com (Scriptnotes podcast) — "Transcript of Scriptnotes, Ep. 7 (Firing a manager and trying new software)" (blog). https://johnaugust.com/2011/scriptnotes-ep-7-firing-a-manager-and-trying-new-software-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2011-10-19
[^use-223]: johnaugust.com (Scriptnotes podcast) — "Transcript of Scriptnotes, 191 (The Deal with Scripped.com)" (blog). https://johnaugust.com/2015/scriptnotes-ep-191-the-deal-with-scripped-com-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2015-04-08
[^use-225]: Film Companion — "Writers Rooms Are Moving To Zoom Calls. Is It A Good Thing?" (blog). https://www.filmcompanion.in/features/bollywood-features/writers-rooms-are-turning-virtual-moving-to-zoom-calls-is-it-a-good-thing · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2020-04-03
[^use-226]: Television Academy (emmys.com redirect) — "The Zooming of Hollywood" (blog). https://www.televisionacademy.com/news/online-originals/zooming-hollywood · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2020-06-03
[^use-227]: Academy of Motion Picture Arts and Sciences — "Academy Nicholl Fellowships in Screenwriting - About/Rules" (other). https://www.oscars.org/nicholl/about · Tier T2 · accessed 2026-12-16 · applies to: dated 2024 rules
[^use-228]: johnaugust.com (Scriptnotes podcast) — "Transcript of Scriptnotes, Ep. 129 (The One with the Guys from Final Draft)" (blog). https://johnaugust.com/2014/scriptnotes-ep-129-the-one-with-the-guys-from-final-draft-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2014-02-06
[^use-229]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes, Episode 533: We See and We Hear, Transcript" (blog). https://johnaugust.com/2022/scriptnotes-episode-533-we-see-and-we-hear-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2022-02-02
[^use-233]: ScriptE Systems — "ScriptE for iPad: Importing Scripts From Files" (manual). https://scriptesystems.squarespace.com/scripte-s-for-ipad-manual/import-script-from-files · Tier T1 · accessed 2026-12-16 · applies to: dated 2024 (page copyright; 'Aug 24')
[^use-234]: Entertainment Partners — "Importing Breakdown Sheets (Movie Magic Scheduling docs)" (manual). https://mms-docs.ep.com/Breakdown/ImportingBreakdownSheets.html · Tier T1 · accessed 2026-12-16 · applies to: dated n/a (footer 2026)
[^use-236]: Slate (Kate Powers) — "How do TV writers develop episode plots?" (blog). https://slate.com/human-interest/2015/03/how-do-tv-writers-develop-episode-plots.html · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2015-03-20
[^use-237]: johnaugust.com (Scriptnotes podcast) — "Transcript of Scriptnotes, Ep. 3 (Kids, cards, whiteboards and outlines)" (blog). https://johnaugust.com/2011/scriptnotes-ep-3-kids-cards-whiteboards-and-outlines-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2011-09-21
[^use-238]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes 673: Structure and How to Enjoy a Movie (transcript)" (blog). https://johnaugust.com/2025/scriptnotes-episode-673-structure-and-how-to-enjoy-a-movie-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2025-02-04
[^use-240]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes, Ep 353: Bad Behavior — Transcript" (blog). https://johnaugust.com/2018/scriptnotes-ep-353-bad-behavior-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2018-06-13
[^use-281]: Final Draft — "KB section 'Troubleshooting' (49 articles with bodies)" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15877242853780/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-09-21
[^use-283]: Final Draft — "KB section 'Program Management' (59 articles)" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15996731283348/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-10-16
[^use-285]: Final Draft — "KB section 'Activation Errors' (13 articles)" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/50085673836820/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-08-14
[^use-289]: Final Draft — "KB section 'FD Go' (50 articles)" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15996878905620/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-05-21
[^use-295]: Final Draft — "In FD Go / FD Mobile for iPad, copying text between scripts lost ScriptNotes markers" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15575035312276.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2023-05-19
[^use-296]: Final Draft — "In the Mobile app, new scene headings automatically revert to older scene headings" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15574828104340.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2023-06-14
[^use-299]: Final Draft — "The Final Draft Mobile app is not syncing files correctly" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15574982911764.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2023-06-14
[^use-306]: Final Draft — "Final Draft 13 release notes (cumulative 13.0.0-13.5.1)" (release-notes). https://update.finaldraft.com/13/5/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^use-308]: Final Draft — "Final Draft 11 release notes (11.0.0-11.1.7)" (release-notes). https://update.finaldraft.com/11/1/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^use-310]: Apple / Final Draft — "iTunes lookup: Final Draft 13 (Mac App Store) and Final Draft Go (id1614876398)" (app-store). https://itunes.apple.com/lookup?id=6450966627 · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-11-16
[^use-311]: Apple / Cast & Crew Production Software — "Final Draft Go (App Store listing)" (app-store). https://apps.apple.com/us/app/final-draft-go/id1614876398 · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-12-07
[^use-312]: GCC Productions Inc. (Fade In) — "Fade In Version Notes (5.0.0-5.0.15)" (release-notes). https://www.fadeinpro.com/page.pl?content=version_notes · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-09-25
[^use-313]: GCC Productions Inc. (Fade In) — "Fade In Older Changes (1.1.x-4.2.0)" (release-notes). https://www.fadeinpro.com/page.pl?content=changelog_old · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-04-08
[^use-323]: GCC Productions Inc. (Fade In) — "KB: Why is my script a different length than in Final Draft?" (support-article). https://www.fadeinpro.com/kb/content/3/29/en/why-is-my-script-a-different-length-than-in-final-draft&quest.html · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^use-339]: Quote-Unquote Apps — "Highland Pro Change Log" (release-notes). https://support.quoteunquoteapps.com/change-log · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-07-28
[^use-340]: Celtx — "Celtx Releases and Updates (April 2024 to June 2024)" (release-notes). https://support.celtx.com/hc/en-us/articles/28102601133079-Releases-and-Updates-April-2024-to-June-2024 · Tier T1 · accessed 2026-12-16 · applies to: dated 2024-11-29
[^use-342]: Celtx — "Celtx Releases and Updates (July 2025 - September 2025)" (release-notes). https://support.celtx.com/hc/en-us/articles/35593761859479-Releases-and-Updates-July-2025-September-2025 · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-10-24
[^use-343]: Celtx — "Celtx Releases and Updates (April 2025 - June 2025)" (release-notes). https://support.celtx.com/hc/en-us/articles/35593719981079 · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-10-24
[^use-346]: WriterDuet — "WriterDuet Troubleshooting Tips" (support-article). https://www.writerduet.com/article/242-troubleshooting-tips · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-01-28
[^use-348]: WriterDuet — "WriterDuet Connection & Performance" (support-article). https://www.writerduet.com/article/244-connection-performance · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-06-23
[^use-349]: Arc Studio — "Arc Studio: How do I reset my cache?" (support-article). https://help.arcstudiopro.com/all-how-tos/how-do-i-reset-my-cache · Tier T1 · accessed 2026-12-16 · applies to: date not stated
