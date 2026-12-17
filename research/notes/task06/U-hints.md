# Slice U — Hint mining for unmet non-AI workflows (non-Reddit communities + working-writer sources)

Status: COMPLETE (2026-12-17). New sources logged: opp-100..opp-168 (69 rows: 51 used, 18 dead ends / search logs / blocked). Threads log: threads_U.csv.

**Method.** Reddit not attempted (inaccessible by rule). Writers Stack Exchange via its public API (19 queries, full Q+A read); Hacker News via Algolia API (8 queries); GitHub issue trackers via the public API (afterwriting, BetterFountain, Beat, Scrite, KIT Scenarist, Story Architect/Starc: 22 repo × keyword searches, 17 issues read with comments); Literature & Latte forum via Discourse JSON (14 queries, 15 threads read in full); Stage 32 Lounge, working-writer newsletters and blogs, script-coordinator/supervisor interviews, template galleries via WebSearch + WebFetch. Every URL was checked against `_known_urls.txt` and the other CSVs before logging.

**Counting rules.** One thread = one independent voice. Same-poster issues opp-150/151/152/153 count once per cluster; opp-128 and opp-166 are the same interview (count once). Five pages were already logged elsewhere and are cited by their existing ID, not logged again: opp-009, opp-040, opp-045 (logged in parallel by slice T; coded here), ui-245 (Jeffrey Scott spreadsheet), ui-233 (TV writers' room whiteboards). "PRO" means the writer states professional or working credits (claim recorded, identity not verified). "Prose" means a novelist or fiction writer: adjacent evidence that is weaker for screenwriters. "Seed" counts come from `06-hints-seed.md` (task-03 Reddit threads, `use-` IDs).

---

## C. Notes that survive rewrites (anchored to scenes; track which notes are addressed)
- 2025, writer of commissioned TV movies: FD open on the left half of the screen, a Word notes document on the right. She greys out each note once it is addressed, copies rejected notes into an email with her reasons, and turns on FD scene numbers so notes point to scenes rather than shifting pages. PRO. [opp-127]
- 2025, writer in a series writers' room: sorts notes into Definitely / Maybe / No Way, then writes a "Work Order" document "so that you can start crossing things off". PRO. [opp-126]
- 2022, WGA column (Rewrite Map): after notes, numbers every scene and labels its emotional or plot purpose, then marks which scenes address which note (stet in black / plan in blue / strikethrough when done). Saves the map each draft and relabels it before the next round. PRO. [opp-145]
- 2015–2016, ex-Celtx screenwriter in Scrivener wants running scene numbers "just for your own clarity" while writing. Another user adds placeholder scene numbers so readers' comments can cite scenes; a third keeps scene numbers by hand in a metadata column. [opp-135]
- 2020, Scrite users ask to attach notes to each scene and to see which scenes carry notes (both shipped by the developer). [opp-118][opp-120]
- **Distinct threads:** 6 new + 4 seed (use-207, use-225, use-141, use-122) = **10**, 2015–2025; 3 new PRO.
- **Closest existing tools posters mention:** Word or email beside Final Draft, FD scene numbers, FD ScriptNotes (seed), Scrite scene notes. No poster mentions a tool that tracks note status across drafts.

## D. See what changed between drafts
- 2012, FD user revising someone else's script wants Word-style visible deletions. Workarounds: export to Word, a plain-text diff, or a Fountain round-trip through Google Docs (2016 answer). [opp-100]
- 2015, co-writer saves the FD7 script daily under a new date and wants the partner to see the changes in colour; answer: ScriptCompare or locked pages. [opp-101]
- 2014/2016, Fountain users want a draft compare exported as a PDF like FD ScriptCompare; one says code-style diffs "speaks to developers" but not film or TV crew. [opp-111]
- 2021, Fountain writer: "producers ask for additional drafts with revision marks"; wants a two-file compare that outputs a revision-marked PDF. [opp-112]
- 2022, BetterFountain proposal: locked pages plus a revision PDF made by comparing git commits. 2024: a user-contributed pull request that highlights lines changed since a chosen commit was merged. [opp-113][opp-114]
- c.2025, Stage 32 rewriter keeps deletions in red strikethrough "so I can see what was replaced". [opp-125]
- 2016, feature writer wants a revised FDX re-imported onto the act/sequence structure in Scrivener, to keep a **scene-by-scene checklist** for comparing drafts. [opp-136]
- 2017, the How to Get Away with Murder script coordinator's job includes "tracking changes to the script drafts". PRO TV. [opp-129]
- Adjacent: a comics writer built Fountain + GitHub diff + auto-PDF so collaborators no longer get emails telling them to ignore the previous version [opp-159]; a solo novelist uses git to see "what you changed in a particular scene, when, and why" [opp-165]; fiction writers use git or numbered save-as copies [opp-106].
- **Distinct threads:** 12 new (9 screenwriting, 3 prose/comics) + 4 seed = **16**, 2012–2025.
- **Closest existing tools posters mention:** FD ScriptCompare, FD revision mode and locked pages, Word Track Changes, git, Slugline (seed). Most requests are for **text-level** revision marks that FD already offers; they come from Fountain users. Only 2–3 hints ask for **scene-level** change views (opp-136, opp-165, opp-129).

## E. In-world chronology vs screen order (flashbacks, overlapping timelines, story days)
- c.2022, Stage 32: 84 scenes across three overlapping timelines. The writer keeps a spreadsheet "with the timeline next to each scene", plus a tab per timeline, and wishes WriterDuet had text colour. [opp-124]
- 2022–2023, one KIT Scenarist / Story Architect user wants scenes viewable in each character's chronological arc order as well as audience order (flashbacks). The developer plans a chronological timeline view "inside a huge script data model". [opp-150][opp-152] (one voice)
- 2021–2022, script coordinator (Lost, Grimm, The Event): "I created an Excel spreadsheet timeline of the years that we used, the days that we used". Checks whether a character could have been somewhere on a date in a flashback. PRO TV. [opp-166][opp-128] (one voice)
- 2017, script supervisor builds the story timeline from dialogue time cues, tracks how injuries heal across episodes, and sets calendar props from the story date. The HTGAWM coordinator tracks the show's timeline. PRO TV. [opp-129]
- 2019, script supervisor makes a day/night chronological breakdown because films are shot out of order (flashbacks are a common mismatch); the article does not say writers receive it. PRO production. [opp-168]
- 2003/2007, John August: write in screen order, but keep a second outline of events in "real time" to check the logic. [opp-161]
- c.2024, Stage 32 nonlinear thread: write a chronological outline first, use index cards, study the chronological re-edit of Memento. [opp-162]
- c.2025, Stage 32 rewriter simplifying flashbacks into chronological order. [opp-125]
- Prose: timeline-software thread 2011–2025 (spreadsheet year/month/day/event; Aeon tracks which events each character attends; Storybook chronological scene view) [opp-102]; character timelines kept "in the order in which events unfold for the characters" [opp-104]; three-period novel kept as chronological folders plus a reading-order collection [opp-134]; Scrivener timeline wish, Aeon cost refused (2011/2023) [opp-141].
- **Distinct threads:** 12 new (8 screenwriting incl. 4 PRO/production, 4 prose) + 2 seed (use-207, use-225) = **14**, 2003–2025.
- **Closest existing tools posters mention:** Excel or spreadsheets, Aeon Timeline, Storybook, Scrivener collections, index cards, Story Architect's planned timeline. Production breakdown tools hold story days, but on the production side.

## K. (new) Who knows what, when: knowledge, reveals and items over in-world time
- 2023, Story Architect: mark when a character learns or forgets a fact, or gains or loses an item, on the in-world timeline. Show it as a Gantt-style chart and flag any use outside that window as a continuity error ("What Did the President Know, and When Did He Know It?"). [opp-153]
- 2025, novelist must find which earlier scenes revealed what a character said, to stay consistent. Workarounds: keywords plus custom metadata for turning points; character cards updated with the scene and act of each new fact; comments pinned at each reveal. [opp-163]
- 2021, Scrivener: wants keyword "lines" to follow characters, subplots, "clues, places", character states. [opp-164]
- Not countable: a Substack PDF by a screenwriter (search snippet "WHO KNOWS WHAT, WHEN?", charting knowledge against a crime timeline) could not be fetched [opp-158]. Scriptnotes ep. 269 "Mystery vs. Confusion" describes no tracking method [opp-147].
- **Distinct threads:** **3** (1 screenwriting, 2 prose), 2021–2025; no seed. Meets ≥3 only with prose writers, so it is weak for screenwriters.
- **Closest existing tools posters mention:** Scrivener keywords, metadata and comments; Story Architect's planned timeline.

## A. Where each character appears or disappears, kept in sync with rewrites
- 2009, screenwriter wants an automatic folder per character listing every scene they appear in, "to check the development of this specific character". Workaround: keywords plus saved searches. [opp-138]
- 2008, co-writer of the feature Fido: scripts drop key characters for long stretches (a pet gone ~40 pages). He finds the gaps by searching a character's name in a searchable PDF. PRO. [opp-105]
- 2009, John August: no cast list, but a character absent for ~fifty pages gets a reminder line. When reading, he jots names on the title page. [opp-123]
- 2013, Jeffrey Scott (TV and film, 700+ scripts): Excel rows coloured by lead character, so a neglected character shows at a glance. PRO. [ui-245]
- 2022, wants script statistics by act to see if a character's participation is "winding down (or ramping up)". [opp-151]
- c.2023, Stage 32: colour-code cards by character for larger casts; a spreadsheet of plot strands and characters × scenes. [opp-045]
- 2019, a screenwriter filters pages where two characters both appear (Scrivener collections). [opp-132]
- 2020, BetterFountain user stores character bios and tags as structured notes inside the script file. [opp-116]
- Prose: automatic character detection [opp-139]; characters listed in the synopsis's first line, Aeon keywords [opp-133]; keyword lines for "who appears when" [opp-164].
- **Distinct threads:** 11 new (8 screenwriting, 3 prose) + 6 seed = **17**, 2008–2025.
- **Closest existing tools posters mention:** searchable PDF, Scrivener keywords and collections, Excel, FD Navigator (seed), Trelby graph (seed), Highland character info [opp-116]. **Likely exists in part** (check novelty in Wave 2).

## B. Plan and script as one live object (no two-app pipeline)
- 2016, re-import a revised FDX onto the Scrivener structure. [opp-136]
- 2009, Scrivener screenwriters could not see page length while drafting; one drafted each scene in an FD scratch file. [opp-137]
- 2021, brainstorm on Scrivener cards, then flesh out in the manuscript; wants card text to flow into the editor and a corkboard on multiple monitors. [opp-142]
- 2021, a Slugline-2-style structure strip requested for BetterFountain. [opp-115]
- Miro template "Episode White Board for TV Writers' Rooms", made by a TV writers' assistant: 822 uses, 6.1K views at access (T4 workaround evidence). [opp-130]
- **Distinct threads:** 5 new + 12 seed = **17**.
- **Closest existing tools posters mention:** Scrivener → FD, Miro, Slugline 2 timeline.

## J. (new) Weaving parallel storylines (A/B/C plots, multiple strands) across scenes
- c.2023, Stage 32 (OP: writer/director/producer profile): wants "a colour-coded landscape of plot elements" that fits on one screen. Replies: Excel with cities × elements; a spreadsheet of strands and characters × scenes; Milanote or corkboard; Airtable. [opp-045]
- 2015, ex-Celtx screenwriter wants cards grouped in one row per storyline. Workarounds: colour metadata columns, an Excel sheet. [opp-135]
- 2013, Jeffrey Scott Excel grid to check that plot threads keep advancing. PRO. [ui-245]
- TV rooms keep separate boards for episode A/B/C beats and season arcs (practice description). PRO. [ui-233]
- 2011–2023, Writers SE: whiteboard; cards with coloured thread; J.K. Rowling's month × character grid; a 2023 answer colours each storyline in a treatment for a teen TV show. [opp-103]
- Prose: corkboard lanes by label [opp-141]; keyword lines [opp-164].
- **Distinct threads:** **7** (4 screenwriting/TV, 3 mixed or prose), 2011–2023.
- **Closest existing tools posters mention:** Excel, Milanote, Airtable, Scrivener label view, Plottr (opp-102).

## L. (new) Length and page budget while planning and rewriting
- 2009, screenwriters in Scrivener: "whether a particular scene I'm writing is four Final Draft script pages or 2.5 means a world of difference". Workarounds: an FD scratch file per scene, a words-per-page estimate. [opp-137]
- 2023, wants the Story Architect timeline shown in pages and eighths, not h:m:s, "like Final Draft". [opp-154]
- 2022, wants statistics per act (talk-heavy vs action-heavy acts). [opp-151]
- 2013, Excel act page subtotals. PRO. [ui-245]
- c.2025, Stage 32: trimming a 122-page ensemble script by 5–10 pages. [opp-125]
- Craft-cutting articles found (Writers Store, John August ?p=1044, a paywalled Substack [opp-160]) give advice, not tool workarounds.
- **Distinct threads:** **5** (incl. one existing ID), 2009–2025.
- **Closest existing tools posters mention:** FD page count and page timeline, Excel.

## G. Continuity of props, wardrobe, injuries, locations
- 2017, script supervisor tracks injury healing, gunshot counts and calendar props. PRO. [opp-129]
- 2021–2022, Grimm coordinator keeps spreadsheets of monster types and invented languages, and catches prop changes between episodes. PRO. [opp-166][opp-128]
- 2019, script supervisor logs props and characters per scene. PRO production. [opp-168]
- c.2025, Stage 32 rewrite pass "Track (character behavior, relationships, items)". [opp-125]
- 2019, fiction writer types location tags into scene notes. [opp-133]
- **Distinct threads:** 5 new + 0 seed (1 review) = **5**, almost all production-side roles rather than writers drafting.
- **Closest existing tools posters mention:** Excel, script breakdowns (production software).

## I. Relationships between characters (detail in slice T)
- 2023, Story Architect: wants a mind map able to model character relations and overlapping factions, to "move away from paper notes". [opp-040]
- c.2023, Stage 32: one writer keeps a relationships diagram. The OP calls such sheets "too micromanaging of the narrative" (counter-evidence). [opp-045]
- TV rooms keep a character-arcs board covering "main relationships". [ui-233]
- 2019, novelist uses Scapple lines between related characters; Campfire, Charahub. [opp-009]
- **Distinct threads:** **4** (2 screenwriting, 1 TV practice, 1 prose).

## Below threshold (<3 independent threads in this slice)
- **M. Character voice consistency:** 2008, screenwriter wants a list of one character's dialogue, and two characters side by side; Scrivener staff declined. [opp-140] (1 thread)
- **N. Story bible linked to the script:** 2012, reader outlines a screenplay in a private wiki linking the synopsis to character, event and tech pages; John August's team used MediaWiki as the production bible for 15+ months [opp-144]. 2022, TV writers joining a show read all prior scripts and outlines and keep a notebook [opp-167]. (2 threads)
- **H. Series/episode hierarchy:** only indirect evidence [opp-167][ui-233]. (≤2)
- **Alternates (two versions of one scene):** 2020 Scrite request [opp-119]. (1)

## Counter-evidence and caveats
- Some writers say tracking is overhead: the Stage 32 OP calls tracking sheets "too micromanaging" and another reply says "not keeping track of anything can lead to pleasant surprises" [opp-045]. John August warns a writer "can spend so much time getting the wiki just right" [opp-144]. In 2009 a Scrivener user dismissed page-count targets in early drafts [opp-137].
- Much of the strongest E/G evidence describes **script coordinators and supervisors**, not writers drafting. The need is real but sits downstream (TV and production) [opp-128][opp-129][opp-166][opp-168].
- Prose writers are over-represented in L&L and Writers SE; their hints are labelled.
- **AI-only flag:** opp-139's follow-up wants prose pronouns ("she", "the girl") resolved to characters, which needs NLP/AI for prose. In screenplays, character cues make presence deterministic, so no AI is needed there. No other hint needed AI.

---

## Saturation log
- **Writers Stack Exchange (API):** 19 queries (screenwriting tag + general tracking phrasings). After the first 9 threads, the remaining results were off-topic or novel-only, and no query added a new screenwriting thread. **Saturated** [opp-109].
- **Hacker News (Algolia):** 8 queries. Every relevant hit was already logged in task 03; 0 new; one dead item. **Saturated** [opp-110].
- **GitHub issue trackers:** 22 repo × keyword searches, 17 issues read; productive for D, E, K and L; not saturated. Story Architect's old repo name failed (422) [opp-122][opp-156].
- **Literature & Latte forum:** 14 queries, 15 threads read. Queries "who knows what", "what the audience knows", "story days" and "track clues" returned mostly irrelevant topics (10+ consecutive non-hits). **Saturated for those phrasings** [opp-143].
- **Stage 32 Lounge:** 6 web searches, 4 new threads (plus known ones). Limited by search-engine coverage (no direct lounge search used). Not saturated, but discovery-limited.
- **Notes line (C), working-writer newsletters and blogs:** 6 sources, 4 productive (opp-126, 127, 145, plus seed). Still producing; **not saturated**.
- **Chronology/continuity line (E/G), coordinator and supervisor interviews:** 6 sources; the last two repeated the Excel-timeline pattern. **Near saturation**.
- **Length/cut pages:** 3 searches; craft advice only after the first hints. **Saturated for tool hints**.
- **Knowledge/reveals (K):** 4 searches + L&L; 1 screenwriting voice; key PDF blocked. **Saturated on the open web for screenwriters** (the evidence is thin, not missing a source we could reach).
- **Template galleries:** Miro, Notion, Airtable; low information (no field lists or usage counts except Miro).

## Clusters with ≥3 independent threads (ranked by distinct threads, new + seed)
| Rank | Cluster | Threads (new + seed) | Years | PRO voices (new) | Note |
|---|---|---|---|---|---|
| 1 | A. Character presence / absence | 11 + 6 = 17 | 2008–2025 | 2 (+ui-245) | partly exists (FD Navigator, Trelby, Highland) |
| 1 | B. Plan + script as one object | 5 + 12 = 17 | 2009–2025 | 1 (Miro WA) | mostly seed evidence |
| 3 | D. What changed between drafts | 12 + 4 = 16 | 2012–2025 | 1 | text compare exists (FD ScriptCompare); scene-level only 2–3 hints |
| 4 | E. Chronology vs screen order | 12 + 2 = 14 | 2003–2025 | 4 | strongest PRO/TV workaround evidence (Excel timelines) |
| 5 | C. Notes that survive rewrites / status | 6 + 4 = 10 | 2015–2025 | 3 | strong PRO workarounds (grey-out, Work Order, rewrite map) |
| 6 | J. Parallel storylines across scenes | 7 + 0 = 7 | 2011–2023 | 2 (ui-245, ui-233) | new cluster |
| 7 | G. Props/wardrobe/injury continuity | 5 + 0 = 5 | 2017–2025 | 4 | production-side roles |
| 7 | L. Length / page budget | 5 + 0 = 5 | 2009–2025 | 1 (ui-245) | new cluster |
| 9 | I. Relationships | 4 + 0 = 4 | 2019–2023 | 1 (ui-233) | see slice T; counter-evidence in opp-045 |
| 10 | K. Who knows what, when | 3 + 0 = 3 | 2021–2025 | 0 | only 1 screenwriting voice; borderline |

## For tasks 4–6
- Strongest **novel, non-AI** candidates by PRO evidence: **C notes ledger** (scene-anchored notes with status, rejected-note reasons, per-draft map; opp-127, opp-126, opp-145) and **E story-chronology view** (Excel timelines per scene, real-time outline; opp-124, opp-166, opp-161, opp-129). Both rest on manual workarounds that professionals describe step by step.
- **D**: frame as scene-level structural diff, not text diff; text diff is met by FD ScriptCompare, which even Fountain users cite as the model (opp-111).
- **K**: an explicit, well-specified wish (opp-153) that maps onto plan idea 4, but with thin screenwriter demand; present it as exploratory.
- **L**: page budget per scene and act during planning (opp-137, opp-154, ui-245) supports plan idea 6.
- **J**: storyline lanes across scenes (opp-045, opp-135) is a new candidate. Check novelty against Plottr, Scrivener label view, FD Beat Board/Structure, Arc Studio plot board.
