# Task 06 — Novelty check, group G1 (vendor sites) — V1

Access date: 2026-12-17. Ideas I1–I7 as defined in `research/notes/task06/ideas.md`. Result scale: **absent** = not found after the queries and pages listed; **partial** = something overlaps (what it does vs what it lacks against "what would make it NEW"); **exists** = the site shows the new part.

Method per site: WebSearch with `site:` (first attempts) and then the `allowed_domains` filter (more reliable — the `site:` + OR syntax often returned off-site results); vendor help-centre/KB search where one exists; the vendor's feature list / manual / changelog (re-read from local copies where an earlier task saved them: FD13 manual text `research/raw/fd/manuals/fd13-mac.txt` = fd-101; Fade In KB article texts and title list `research/raw/fi/kb_articles.txt`, `kb_article_list.txt` = fi-102..fi-199; Fade In older change log `research/raw/fi/changelog_old.txt` = fi-101). WebSearch queries are listed per site (WS-n); they are not sources.

---

## 1. Final Draft (finaldraft.com, kb.finaldraft.com, update.finaldraft.com, store.finaldraft.com)

Queries run:
- WS1 `site:finaldraft.com "story timeline" OR chronology OR "story day" OR "nonlinear"` — only blog craft posts (nonlinear storytelling, Scene View tip), no feature.
- WS2 `site:finaldraft.com notes tracker OR "track notes" OR "studio notes" OR "page goals" OR "page count goal"` — writing-productivity Goals & Stats; ScriptNotes Navigator posts.
- WS3 `site:finaldraft.com "character map" OR "relationship map" OR "who knows what" OR "reveals" tool` — no FD feature; off-site relationship-map tools.
- WS4 `site:update.finaldraft.com OR site:store.finaldraft.com … timeline storyline notes compare` — no hits on those hosts (operator ignored).
- WS5 [allowed: finaldraft.com, kb., blog.] `Final Draft story timeline chronological order flashback scenes` — Scene View, Outline Editor "chronological story" (= lanes of beats in screen order), flashback craft posts. No story-time feature.
- WS6 [allowed: same] `Final Draft track producer notes rewrite notes addressed` — ScriptNotes labelling/report, Track Changes, Revision Mode; workaround posts (opp-201, opp-202).
- KB search API, 17 queries [opp-200]: timeline 0, chronological 0, flashback 0, clue 0; others unrelated or pointing to tagging / Script Compare / Story Map page-goal articles.
- Local grep of FD13 Mac manual [fd-101]: timeline 0, chronolog 0, story day 0, flashback 0, "Story Map" 0; storyline 6, Compare 8, relationship 7, goal 26 (read in context).
- Release notes: latest known 13.5.1 [fd-139]; 13/6 and 14/0 paths 403 [opp-203].

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 chronology + continuity | WS1, WS5, KB (timeline, chronological, story day, flashback, continuity), manual grep | opp-200, fd-101, fd-272 (Scene View tip, search snippet only), fd-139, opp-203 | **absent** | No story-time field, story-day view or chronology check. "Chronological" in FD copy means beats ordered in screen order in the Outline Editor (WS5 snippet; ui-007). Scene/Navigator columns show "time of day" text from the slugline only [fd-101 §Navigator]. |
| I2 notes ledger | WS2, WS6, KB (notes) | fd-101 (ScriptNotes §1.8.14/§1.19.3; Track Changes accept/reject §1.7.9), fd-212, fd-038, opp-201, opp-202 | **partial** (known) | ScriptNotes: typed, colour-coded notes anchored in the script, listed/sorted in the Navigator, reportable by type (e.g. only producer notes) [fd-212][fd-101]; Track Changes accept/reject per writer [fd-101]. Lacks: importing a notes memo, note status (done/declined + reason), carrying notes across drafts and showing which linked scenes changed, notes-response export. FD's own blog advises a Word list crossed off by hand [opp-201] and a checkbox list [opp-202]. |
| I3 page budget drift | WS2, KB (goals, page count) | fd-101 §1.18.1.3 Outline Goal, ui-007, ui-010, fd-137/ui-029 (FD10 Story Map) | **partial** (known) | Outline Goal = page range the writer expects a beat to occupy; moves with the marker; plan-only, no live comparison against linked scenes in FD13 [fd-101][ui-007][ui-010]. FD10 Story Map showed overrunning goals in red [fd-137][ui-029] (older version). Writing Goals are productivity goals (pages/day) [fd-101 "Set Goals"]. |
| I4 storyline balance | KB (storyline, plot thread), manual grep "storyline" | opp-200, fd-101 §1.21.4 "Tagging in the Navigator", fd-145 (Tags Navigator KB) | **partial** | Writer tags scenes in the Tags Navigator with a STORYLINE category (A/B/C STORY) and shows a Storyline column in the scene table [fd-101 §1.21.4, pp. 432–433]; manual lists "Tagging scenes by storyline: A-Story / B-Story / C-Story" as a writer use [fd-101 p. 414]. Lacks: lane view across the script, page share per storyline, gap since last seen, per-episode balance. |
| I5 scene-level compare | KB (compare), manual grep | opp-200 (hit "How can I compare two drafts of my script?"), fd-101 §1.12.10 | **partial** (known) | Script Compare produces a third script with first-draft text in red and second in blue [fd-101 §1.12.10]. Text-level only: no added/cut/moved scene list, per-scene length change or act-break movement. |
| I6 who-knows-what | WS3, KB (reveal, clue) | opp-200, fd-101 | **absent** | Nothing beyond generic tagging (a writer could create a custom tag category, but there is no knowledge state, per-character learning point or order check). "reveal" hits in manual/KB are unrelated (invisibles, revert). |
| I7 script-derived character view | WS3, KB (relationship, character map, character report, scene report) | fd-101 §1.19.4.3 Inclusivity Analysis, §1.21.3.6 Tagging Character Attributes, fd-101 Navigator, fd-235, fd-248 | **partial** (known + one detail) | Navigator: per-scene character presence in tables [fd-101]; Inclusivity charts (characters/dialogue/scenes by trait) [fd-101 §1.19.4.3]; manual example tags characters ENEMY/FRIEND/NEUTRAL and shows per-scene columns for the protagonist's "relationship" in that scene — manual tags in a table, not computed edges, no graph [fd-101 §1.21.3.6, pp. 430–431]. No co-occurrence network or interaction view. |

## 2. Fade In (fadeinpro.com)

Queries run:
- WS7 `site:fadeinpro.com timeline OR storyline OR "plot thread" OR relationship OR "compare to previous" OR target` — zero fadeinpro.com results.
- WS8 [allowed: fadeinpro.com] `Fade In screenwriting timeline storyline plot colour code scenes` — features page (colour-coding story elements), KB formatting pages, changelog. No timeline.
- KB search, 8 queries [opp-204]: timeline 0, storyline 0, plot 0, notes 0, goal 0; compare → "Does Fade In have a Track Changes feature?", "Methods of collaborating".
- Local grep of 98 KB article texts + 160 KB titles (fi-102..fi-199), older change log [fi-101], features page [fi-011]: timeline, chronolog, story day, flashback, time of day, goal, storyline, clue, relationship = 0 everywhere.
- Version notes re-read 2026-12-17 [fi-100]: newest 5.0.15 (2026-09-25); relevant 5.0.x lines only: notes and bookmarks in the Navigator, word-count target in This Session, Text Report (5.0.0); Element Report numbers (5.0.2).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | WS7, WS8, KB timeline | opp-204, fi-011, fi-100, fi-101, fi-102..199 | **absent** | No timeline/story-day/chronology feature in features, KB or either change log. Inventory (task 02) found no story map or timeline [output/features_fi.md]. |
| I2 | KB notes | opp-204, fi-100, fi-101, fi-011 | **absent** (only generic notes) | Sticky non-printing notes, listed in the Navigator from 5.0.0, optionally in PDF [fi-100][fi-101]. No note status, notes-to-scene ledger or cross-draft tracking. Counted absent because the notes are general annotations, not a ledger; at most a weak partial. |
| I3 | KB goal | opp-204, fi-100 | **absent** | Only a session word-count target (5.0.0) [fi-100] and a statistics report with longest/shortest scenes [fi-101]; no per-act/sequence page targets. |
| I4 | WS8, KB storyline/plot | fi-011, opp-204 | **partial** (weak) | Colour-coding to mark "sequences, plot points, themes, characters" [fi-011]; Navigator nested sequences. Lacks storyline lanes, page share, gap since last seen. |
| I5 | KB compare | opp-204, fi-101, fi-139/fi-141 (KB, task 02) | **partial** (known) | Document > Compare to Previous: separate document highlighting additions/deletions, or shown as revisions (4.0.9) [fi-101][fi-102..199]. Text-level only. |
| I6 | WS7, KB | opp-204, fi-101, fi-102..199 | **absent** | No hits for reveal/clue/knowledge tracking ("Reveals formatting…" in changelog is the Show Invisibles feature [fi-101]). |
| I7 | WS7, KB character | opp-204, fi-101, fi-011 | **partial** (weak) | Character report (speaking/non-speaking appearances per character, 4.0.8), dialogue report, Gender Inclusivity report [fi-101]. Lists only; no co-occurrence or interaction view. |

_(sites 3+ follow)_

## 3. WriterDuet (writerduet.com, writerduet.helpscoutdocs.com)

Queries run:
- HelpScout KB search, 12 queries [opp-205]: timeline, chronological (0), story day, notes, page goal, page count, storyline, plot, compare, reveal, relationship, character.
- WS9 [allowed: writerduet.com, helpscoutdocs] `WriterDuet storylines color code scenes compare versions story timeline` — Timeline (edit history), Tagger, Locations & Scenes report, v5 blog (cards with multiple colours, acts, sequences, character tags).
- WS10 [allowed: same] `WriterDuet character relationships who knows what reveals track notes from producers` — Reports, revisions, Notes Overview, Mind Map, Character Scenes Filter, blog craft posts. No reveal/knowledge or producer-notes feature.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | KB timeline/chronological/story day, WS9 | opp-205, edge-114 | **absent** | "Timeline" (Premium) is the document's full edit history for stepping back/reverting [edge-114]; no story-time chronology, story days or continuity flags. |
| I2 | KB notes, WS10 | opp-206, edge-101 | **partial** (known) | Line-anchored comments, colour-coded, "track resolved and unresolved comments", filter by collaborator [opp-206]; revision tracking by date/writer [edge-101]. Lacks notes-memo import, statuses beyond resolved (declined + reason), scene-change check on next draft, notes-response export. |
| I3 | KB page goal/page count | opp-207, opp-208 | **absent** | Writing Goals are words/pages per day/week/month [opp-207]; stats give average pages per scene only [opp-208]. No per-act/beat target vs actual. |
| I4 | KB storyline/plot, WS9 | opp-209, edge-113 | **partial** (weak) | Tagger: colour-coded tags on lines or whole cards (Cards View/Mind Map), filter by tag [opp-209]. Lacks storyline lanes, page share, longest gap. |
| I5 | KB compare, WS9 | edge-101, edge-114, opp-208 | **partial** (known) | View and Track Revisions filters changes by date/writer/line; Timeline reverts to prior versions [edge-101][edge-114]. Text/line level; no scene-level added/cut/moved summary [opp-208 has no draft comparison]. |
| I6 | KB reveal, WS10 | opp-205 | **absent** | No knowledge/reveal tracking found; "reveal" hits unrelated (ReadAloud, spellcheck). |
| I7 | KB relationship/character, WS10 | ui-134, edge-113, opp-208 | **partial** (known) | Character Scenes Filter isolates scenes with chosen characters (Any/All) [ui-134]; Mind Map with untyped drag-links between cards [edge-113]; Bechdel/reverse-Bechdel scene checks [opp-208]. No computed co-occurrence/interaction view. |

## 4. Arc Studio (arcstudiopro.com, help.arcstudiopro.com, feedback.arcstudiopro.com)

Queries run:
- WS11 [allowed: arcstudiopro.com, help., feedback.] `Arc Studio story timeline chronological order flashback story day` — Plot Board Arc view ("beats laid out in chronological order" = beat order), flashback/plot-vs-story blog craft posts, Intro to Script Elements (headings can say MOMENTS LATER / flashback: formatting only).
- WS12 [same] `Arc Studio notes resolve comments compare drafts page count goal storyline` — resolve comments, Notes app, compare old draft article, storyline/character element notes; no page-count goal.
- WS13 [same] `Arc Studio character relationships map character scenes reveal tracking` — Script Reports, Plot Board filters, craft posts. Search summary attributed a "tracks character relationships" claim to a blog post; fetched page does not contain it [opp-211].
- feedback.arcstudiopro.com (use-172): Cloudflare challenge on 2026-12-17 — **blocked**, request board could not be searched.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | WS11 | ui-100/edge-108 (Plot Board), opp-210 | **absent** | Arc view = beats in outline order on beat markers [ui-100]; reports have no time-of-day/chronology [opp-210]. No story time field, story days or continuity flags. |
| I2 | WS12 | edge-105, (resolve-comments how-to: search snippet only, not opened) | **partial** (known) | Comments resolved with a check mark, "Show resolved" toggle, unresolve; beat comments on Plot Board (WS12 snippets); draft snapshots [edge-105]. Lacks notes-memo import, declined/reason status, cross-draft scene-change check, notes-response export. |
| I3 | WS12 | opp-210 | **absent** | No page-target setting found; Scenes report lists each scene's length only [opp-210]. |
| I4 | WS12, WS13 | ui-100, ui-101, ui-102, edge-109, opp-210 | **partial** (known) | Colour-coded storylines on beats, filter beats by story element, Story Arcs line per storyline with hand-set heights [ui-100][ui-101][ui-102][edge-109]. Lacks computed page share per storyline, longest gap, script-wide lanes. |
| I5 | WS12 | edge-105 | **partial** (known) | Open an old snapshot → Changes → highlight changes since it, additions/deletions by type [edge-105]; text level; no scene-level added/cut/moved or per-scene length change. |
| I6 | WS13 | opp-210, opp-211 | **absent** | No reveal/knowledge tracking found. |
| I7 | WS13 | opp-210, ui-102, opp-211 | **partial** (weak) | Cast report: total scenes per character; Scenes report: speaking characters per scene; Characters breakdown chart [opp-210]; character tags on beats + filter [ui-102]. No co-occurrence or relationship view; relationship-tracking marketing claim not found on the page [opp-211]. |

## 5. Celtx (celtx.com, support.celtx.com, blog.celtx.com)

Queries run:
- Zendesk help-centre search API, 15 queries [opp-212]: timeline, chronological, story day, flashback, notes, page count, goal, storyline, plot, compare, revision, reveal, relationship, character report, character.
- WS14 [allowed: celtx.com, support., blog.] `Celtx character relationships story timeline storylines compare drafts notes tracking` — craft blog posts, Beat Sheet update post, "7 Celtx features" post (catalog character tagging; Beat Sheet colour-coding); no relationship map or timeline view.
- WS15 [same] `Celtx who knows what reveal tracker clues dramatic irony feature` — dramatic-irony craft posts only; Dramatic Days, Manage Flashbacks.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | API story day/flashback/timeline/chronological, WS15 | opp-213, opp-214, opp-212 | **partial** (new finding) | Production side: a Dramatic Day (story day) number can be entered per scene in the Breakdown; flashbacks can get their own day (e.g. 99); the Schedule can be sorted by Dramatic Day [opp-213]; "Manage Flashbacks" toggles visibility of scenes whose heading contains "(FLASHBACK)", "for continuity purposes" [opp-214]. Lacks: writer-side chronology view beside screen order, prefill from sluglines (not described), continuity flags (character in two places at once, time running backwards). |
| I2 | API notes, WS14 | opp-217 | **partial** (known pattern) | Comments with colours, replies, @mentions; Comments Feed filtered active/resolved; resolve/reopen; daily summary emails [opp-217]. Lacks notes-memo import, declined/reason, cross-draft scene-change check, notes-response export. |
| I3 | API page count/goal | ui-128 (re-read 2026-12-17), opp-215 | **partial** (known) | Beat Sheet: columns are script pages inside writer-defined Acts; beats get Page Start/End; "sync" offered when the script outgrows the columns [ui-128]. Goals are word-count goals [opp-215]. No live per-act planned-vs-actual drift. |
| I4 | API storyline/plot, WS14 | ui-128, opp-218 | **partial** (weak) | Beat node colours "to highlight themes, characters, or storylines" [ui-128]. No scene-level storyline lanes, page share or gap. |
| I5 | API compare/revision, WS14 | opp-216 | **absent** beyond history | Named Drafts with their own history [opp-216]; Revision Mode/History Restore (titles only, opp-212). No comparison of two drafts described (WS14 snippet from a blog says drafts let you "track and compare" — not documented in help). Counted **absent** for scene-level; text-level compare not documented. |
| I6 | API reveal, WS15 | opp-212 | **absent** | Only craft posts on dramatic irony; no feature. |
| I7 | API character/relationship, WS14 | opp-215 | **partial** (weak) | Script Insights "Characters by Scene" counts scenes per speaking character; dialogue distribution chart [opp-215]. No co-occurrence/relationship view. |

## 6. StudioBinder (studiobinder.com, app.studiobinder.com, support.studiobinder.com / intercom.help)

Queries run:
- WS16 [allowed: intercom.help, studiobinder.com, app.] `StudioBinder story day script breakdown scene timeline continuity` — story-days blog (ui-221), "How to enable script days" (support), breakdown posts.
- WS17 [allowed: intercom.help, studiobinder.com] `StudioBinder screenwriting software comments notes revisions compare drafts character report` — swap revisions, revision history, commenter role; no character report.
- WS18 [allowed: support., intercom.help] `StudioBinder support story days stripboard column breakdown element` — Script Day column under Customize Columns > Advanced; "add story days" listed under Advanced Breakdowns (paid tiers).
- WS19 [same] `StudioBinder screenplay editor comments resolve notes script revisions compare storyline color scenes` — complete-a-comment, revision history, import revised script via breakdowns (comparison before update). No storyline/colour scenes.
- Help-centre search: **blocked** (bot page) [opp-219]; three support articles **blocked/404** to WebFetch [opp-220]. A further attempt with a browser-like user agent was refused by the session's permission policy and not retried. StudioBinder support findings below that rely on search snippets are marked "(snippet, not opened)".

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | WS16, WS18 | ui-221, opp-220 (blocked), edge-119 | **partial** (production side) | Story days are tagged as breakdown elements with a number per scene; Elements List filter and stripboard column for continuity [ui-221]; Script Day stripboard column (snippet, not opened). Production module, after the script is final; no writer-side chronology view or continuity flags. Screenwriting page lists no timeline/character tools [edge-119]. |
| I2 | WS17, WS19 | edge-119, opp-220 (blocked) | **partial** (weak) | Commenter role and comments on the script; comments can be marked complete with a check (snippet, not opened). No notes ledger. |
| I3 | WS17 | edge-119 | **absent** | No page targets on the screenwriting page or in snippets; page counts/eighths are production stripboard data. |
| I4 | WS19 | edge-119 | **absent** | No storyline tagging or colour-by-storyline found in the screenwriter (Script Outline/index cards) [edge-119][ui-136]. |
| I5 | WS17, WS19 | opp-220 (blocked), edge-119 | **partial** (unverified, production side) | Revision history per revision with WGA colours [edge-119]; importing a revised script into Breakdowns reportedly shows current-vs-new comparison before update (snippet, page blocked — scope scene vs text unknown). Mark **[UNVERIFIED]**. |
| I6 | — (WS16–19 returned nothing) | — | **absent** | Not found. |
| I7 | WS17 | edge-119, ui-136 | **absent** (writer side) | Breakdown tags cast per scene (production); "no character tools/views" in the screenwriter [edge-119][ui-136]. StudioBinder blog "Character Map" is craft advice [opp-041]. |

## 7. Highland Pro / Highland 2 (quoteunquoteapps.com, highland-kb., support., blog.)

Queries run:
- KB index re-read [ui-113]: all 45 article slugs listed; none on timeline, chronology, storylines, compare, relationships or reveals. Read: goals-slash-stats [opp-221], markers [opp-222], timestamp [opp-223]; known: navigator [ui-114], series [ui-115], character highlighting [ui-116], gender analysis [ui-112].
- Highland Pro product page re-read [edge-102]: Navigator (sections, scenes, synopses, notes), Comments, Goals (page/word/character milestones), To Do checklist, Gender Analysis, Revision Mode (changes in colours + margin stars). No timeline/compare/storyline/relationship terms.
- Change log [use-339]: renders client-side; curl returned no text (not re-verified this session).
- WS20 [allowed: quoteunquoteapps.com, highland-kb., support.] `Highland Pro screenwriting storylines timeline compare drafts character relationships notes` — Overview feature post [opp-224], reverse-outlining and layered-narrative posts [opp-225], Highland 2 vs Pro post; [[notes]] suggested to label "which throughline a scene… connects to" (search snippet from a reverse-outlining post — a workaround, not a feature).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | KB index scan, WS20 | ui-113, opp-223, opp-225, edge-102 | **absent** | No story-time features; TIMESTAMP prints the export date [opp-223]. |
| I2 | KB index scan, WS20 | edge-102, opp-222 | **absent** (generic notes only) | [[Notes]], Comments, a To Do checklist [edge-102]. No notes-to-scene ledger or status across drafts. |
| I3 | KB goals | opp-221, edge-102 | **absent** | Goals are writing milestones (words/pages/characters) [opp-221][edge-102]. No per-act page targets. |
| I4 | WS20 | opp-224, ui-114 | **absent** (workaround only) | No storyline tagging; vendor blog suggests labelling throughlines with [[notes]] (search snippet). Overview highlights elements, not storylines [opp-224]. |
| I5 | KB index scan, WS20 | edge-102 | **absent** beyond revision marks | Revision Mode colours changes and stars margins [edge-102]; no compare of two drafts found. |
| I6 | KB index scan | ui-113 | **absent** | Not found. |
| I7 | WS20 | opp-224, ui-116, ui-112 | **partial** (weak) | Overview: whole-document view highlighting "specific Characters" to spot a main character who disappears for pages [opp-224]; Character Highlighting [ui-116]; Gender Analysis counts [ui-112]. No co-occurrence/interaction view. |

## 8. Slugline (slugline.co, sluglineapp.squarespace.com)

Queries run:
- Homepage re-read [edge-128] and How To re-read [ui-118], text-grepped for all idea terms: "timeline" 5 (structure Timeline), compare 2 (Live Compare), note 2; storyline/plot thread/chronolog/story day/flashback/goal/target/relationship/reveal 0; "character" 0 on homepage.
- WS21 [allowed: slugline.co, sluglineapp.squarespace.com] `Slugline screenwriting app live compare outline sections storylines character timeline` — Using Slugline, outlining posts/FAQ, features FAQ [opp-226]; no storyline or character view.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | grep, WS21 | edge-128, ui-117, opp-226 | **absent** | Slugline's Timeline shows Sections, Scene Headings and Notes spaced by page count (structure/pacing), "descriptive, not prescriptive" [ui-117][opp-226]. Screen order only; no story time. |
| I2 | grep, WS21 | edge-128, opp-226 | **absent** (generic notes) | Colour-tagged [[notes]] [opp-226]; FDX notes round-trip [edge-128]. No ledger/status. |
| I3 | grep | edge-128, ui-117 | **absent** | Hover page-count stats on Timeline [ui-117]; no targets. |
| I4 | WS21 | ui-117, opp-226 | **partial** (weak, workaround) | Colour-coded Note Tags [opp-226] and notes plotted on the page-spaced Timeline [ui-117] would let a writer mark storylines by hand and see them along the script. No storyline concept, page share or gap computation. |
| I5 | grep | edge-128, use-033 | **partial** (known) | Live Compare tracks changes by comparing the current text with an earlier version [edge-128][use-033]. Text level. |
| I6 | grep, WS21 | edge-128, ui-118 | **absent** | Not found. |
| I7 | grep, WS21 | edge-128 | **absent** | No character tools [edge-128]. |

## 9. Beat (kapitan.fi/beat → www.beat-app.fi; github.com/lmparppei/Beat; plugin library github.com/lmparppei/BeatPlugins)

Queries run:
- Homepage re-read [edge-125] (now redirects to www.beat-app.fi): grep — statistics on "average scene length, longest scene, times of day and locations"; revisions; plugins. timeline/storyline/compare/relationship 0 on homepage.
- Docs index [opp-227]: all section slugs scanned; read Beats/Storylines [opp-228], Version Control [opp-229], Generating Markers [opp-230], Plugin Library [opp-231].
- Plugin library via GitHub API: listings [opp-232], manifest [opp-233], Character Connections source [opp-234], Map Appearances by Scene README [opp-235], Review Manager readme [opp-236], commit dates [opp-237].
- GitHub issue search, 12 queries [opp-238]: timeline, chronolog, story day, flashback, storyline, compare, diff, notes, goal, relationship, reveal, "who knows" — nothing relevant (known earlier: #40 Character Mapping Report request [use-137]).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | docs scan, issues (timeline, chronolog, story day, flashback) | edge-125, opp-227, opp-238 | **absent** | Statistics count times of day [edge-125]; Timeline View is screen order. No story time, chronology view or continuity flags; no issue requesting it. |
| I2 | issues (notes), plugin manifest | opp-236, opp-233 | **partial** (plugin, 2026) | Review Manager plugin: reviews anchored to text, hashtag tags (a writer could tag #done/#declined), filters, batch tagging, search, CSV import/export of reviews [opp-236]. Lacks a status model, cross-draft carry-over with "which linked scenes changed", notes-response document. |
| I3 | issues (goal), manifest | opp-233 | **absent** | Progress Tracker plugin = daily/project page or word goals with deadline [opp-233]. No per-act targets vs actual. |
| I4 | docs Beats/Storylines, issues (storyline), manifest | opp-228, opp-233, opp-235 | **partial** (closest so far) | `[[beat storyline]]` tags per scene, tracked in Timeline View (macOS) and shown as tags on cards — "experimental" [opp-228]; Gather Scenes by Storyline plugin (2021) makes a document of one storyline's scenes [opp-233]; Map Appearances by Scene can plot hashtag/regex entities as rows with page-length-sized scene cells and page-eighths totals [opp-235] (so storyline lanes and page share are achievable via tags). Lacks: explicit longest-gap metric, per-episode balance, built-in (non-experimental) view. |
| I5 | issues (compare, diff), docs | opp-229, opp-230, opp-233 | **partial** | Git-style version control: commits, compare versions (text highlighted), generate revision markers from an older commit [opp-229][opp-230]; plugin "Show Corresponding Scene in Another Screenplay" scrolls a second draft to the same scene number, "comparing different drafts" [opp-233]. No added/cut/moved scene summary or per-scene length delta. |
| I6 | issues (reveal, who knows) | opp-238, opp-227 | **absent** | Not found. |
| I7 | manifest, plugin code | opp-234, opp-235, opp-237, use-137 | **exists (core), as plugins — not live** | **Character Connections** (official, v1.1, 2024-11-07): computes which characters share scenes (via each scene's character list) and draws a network graph with line counts [opp-234][opp-237]. **Map Appearances by Scene** (third-party, 2026-07-11): rows per character/location/hashtag/regex, scene cells sized by page length, tooltip of everyone in a scene, CSV/JSON export [opp-235]. Both compute once when run (no live update on rewrite), edges unweighted/untyped, no absence flags or writer-labelled relationship types. Novelty for I7 must be reframed: script-derived co-occurrence graph + presence timeline already exist in Beat's plugin library. |

## 10. Trelby (trelby.org, github.com/trelby/trelby)

Queries run:
- Manual re-read [ui-137] and grepped: timeline/chronolog/story day/goal/target/storyline/plot/revision/reveal/relationship = 0; flashback 1 (sample script text); compare 6 (Tools/Compare scripts); Note element; reports: script, location, scene, character, dialogue chart. (Tools/Character map in Trelby is a glyph/character-set picker, not a relationship map.)
- GitHub issue search, 6 queries [opp-239]; read #24 Comment tags [opp-240], #11 Compare (dead end).
- Homepage [edge-132] known.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | manual grep, issues (timeline, chronolog) | ui-137, opp-239 | **absent** | Not found. |
| I2 | manual grep, issues (notes) | ui-137, opp-240 | **absent** | Only a Note script element [ui-137]; comment tags are an open request (2024) [opp-240]. |
| I3 | manual grep | ui-137 | **absent** | No goals or targets. |
| I4 | manual grep, issues (storyline) | ui-137, opp-239 | **absent** | Not found. |
| I5 | manual grep, issues (compare) | ui-137, opp-239 | **partial** (text level) | Tools/Compare scripts: older vs newer version, PDF of changed parts only, deleted lines red, added green, single-line changes yellow [ui-137]. No scene-level summary. |
| I6 | manual grep | ui-137 | **absent** | Not found. |
| I7 | manual grep, issues (relationship) | ui-137 | **partial** (known) | Dialogue chart (PDF): pages × characters, derived from the script; character report [ui-137]. Static PDF, no co-occurrence network. |

## 11. Story Architect / Starc (starc.app) + KIT Scenarist (github.com/dimkanovikov)

Queries run:
- Help index [opp-241] scanned (38 slugs). Read: review-mode [opp-242], beat-sheet [opp-243], writing-statistics [opp-244], navigation [opp-246]; re-read text-statistics [ui-139]; known characters-relations [edge-131].
- WS22 [allowed: starc.app] `Story Architect starc "story day" scenes timeline cards` — 0.4.3 post (story days) [opp-245], 0.3.0/0.3.2 posts (act columns; cards show timing, filter by tags — snippets, not opened), download/pricing (Corkboard & Timeline = paid).
- GitHub: dimkanovikov repo list + KIT Scenarist issue search, 9 queries [opp-247]; read #879 [opp-248]; known #960 [opp-150], #962 [opp-151].

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | WS22, issues (timeline, chronolog, story day) | opp-243, opp-245, opp-246, ui-139, opp-247 | **partial** (writer side, field only) | A story day can be set per scene in the scene parameters (added 0.4.3, 2023-02-28) [opp-243][opp-245]; scenes statistics count day/night/other [ui-139]; a Timeline view exists (paid) but its docs do not mention story days [opp-246]. Lacks chronological view beside screen order, prefill from sluglines, continuity flags. |
| I2 | — | opp-242 | **partial** (known pattern) | Review mode: coloured marks + comments listed in a panel; reply, mark resolved, delete [opp-242]. No notes ledger across drafts. |
| I3 | issues (goal) | opp-244, ui-139, opp-151 | **absent** | Productivity stats only [opp-244]; per-scene durations in Scene report [ui-139]. "Statistics by Act" is an open request [opp-151]. |
| I4 | issues (storyline), WS22 | opp-243, opp-248 | **partial** (weak) | Scene colours and tags; filter cards by tags (WS22 snippet, 0.3.2) [opp-243]. 2020 request for "a storyline (like in final draft)" closed [opp-248]. No lanes/share/gaps. |
| I5 | issues (compare) | opp-247 | **absent** | No draft comparison documented; KIT #66 (change history) closed (title only). |
| I6 | issues (reveal) | opp-247, opp-150 | **absent** (demand exists) | KIT #960 "Character Arc vs Order of Reveal to the Audience" (closed) is a request, not a feature [opp-150]. |
| I7 | — | edge-131, ui-139 | **partial** (known) | Characters relations editor (writer-drawn) [edge-131]; "Characters Activity" shows which characters appear at what moment "so you can track all their interactions throughout the story" [ui-139]; Bechdel check, cast report. Not a computed co-occurrence network. |

## 12. Scrite (scrite.io, github.com/teriflix/scrite)

Queries run:
- WS23 [allowed: scrite.io] `Scrite timeline story chronology tracks storylines notes compare versions` — user guide (Screenplay tab), Tag Your Index Cards, Annotations in Structure, Notebook Revamped [opp-030], v2.0, v0.6.2 (plans "visually tracing story threads across episodes" — snippet), Index Cards.
- User guide: Screenplay tab [opp-249], Reports [opp-250] (+ notebook, structure-advanced pages, no content).
- GitHub issue search, 12 queries [opp-251]; known: relationship graph manual [ui-120], structure tab [ui-121], README [ui-147], #186 export relationship graph [opp-039], #14 tag notes to scenes [opp-118], #163 [opp-120].

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | WS23, issues (chronolog, story day, flashback) | opp-249, opp-250, opp-251 | **absent** | Scene Metadata report takes time of day from the heading [opp-250]; timeline = screen order with cards sized by length (WS23 snippet). No story time/chronology. |
| I2 | issues (notes) | opp-030, opp-118, opp-120 | **partial** (weak) | Notebook notes organised by episode/act/scene/character, synced to the current scene [opp-030][opp-118]; icon shows scenes with notes [opp-120]. No status, cross-draft tracking or response export. |
| I3 | issues (page count, goal) | opp-249 | **absent** | Current/total page count and time on status bar [opp-249]; no per-act targets. |
| I4 | WS23 | opp-249, ui-121 | **partial** | Story Tracks: keywords/beats tagged against scenes, shown as tracks beside the scene list with a bar per sequence; multiple track lines on the structure timeline (WS23 snippet) [opp-249][ui-121]. Lacks page share per track, longest gap, per-episode balance. Tracing threads across episodes was a stated plan in 0.6.2 (snippet, not opened). |
| I5 | WS23, issues (compare) | opp-251 | **absent** | No version comparison found. |
| I6 | issues (reveal) | opp-251 | **absent** | Not found. |
| I7 | issues (relationship) | ui-120, opp-249, opp-250, opp-039 | **partial** (strong) | Writer-drawn relationship graph [ui-120] (export to PDF requested, #186 [opp-039]); script-derived: auto character presence per scene from dialogue + mute-character scan [opp-249], Scene-Character Matrix PDF/CSV and Statistics Report character-presence/timeline charts [opp-250]. Not a computed interaction network; graph edges are manual. |

## 13. Movie Magic Screenwriter (screenplay.com, techsupport.screenplay.com)

Queries run:
- Zendesk search API, 15 queries [opp-252]. "timeline" hits are all StoryView (a separate Write Brothers outliner) [opp-253]; "plot"/"relationship"/"story day" hits are Dramatica Story Expert.
- Read: What's New in MMS 6.8 (2026-12-09) [opp-254], Character and Dialogue statistics [opp-255]; re-read 6.5 release notes [ui-133] (compare = old vs new Outline Report layout; no draft compare). Product page [edge-124] known.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | API timeline/chronological/story day/flashback | opp-252, opp-253, opp-254 | **absent** (in MMS) | "Chronological" in 6.8 = NaviDoc time-of-day sort keeps script order [opp-254]. Vendor's separate StoryView outliner had no calendar timeline in 2017 (workaround hierarchy) [opp-253]. |
| I2 | API notes | opp-254, ui-133 | **partial** (weak) | Colour-coded Script Notes in categories; 6.8 Outline/Notes Report by category, grouped by page or facing pages, "Give collaborators a notes report" [opp-254]. No status, scene linkage beyond position, cross-draft tracking. |
| I3 | API goal/page count | opp-254 | **absent** (adjacent) | Streamline finds edits that would save a page and shows the resulting page count [opp-254] — length cutting, not per-act targets. Act Break chooser is formatting. |
| I4 | API storyline/plot | opp-252 | **absent** | No storyline feature (0 hits). |
| I5 | API compare/revision | opp-252, ui-133, opp-254 | **absent** | Revision colours/marks only; "compare" hits refer to PDF-import checking and report layouts. |
| I6 | API reveal | opp-252 | **absent** | Not found ("reveal" = hidden elements in Find). |
| I7 | API character/scene report | opp-254, opp-255 | **partial** (weak) | Scene Character Lists incl. non-speaking characters (6.8) [opp-254]; per-character dialogue statistics [opp-255]; breakdowns "where does a particular actor appear" [opp-254]. Lists only. |

**Note on method from site 14 onward:** the session-wide WebSearch budget was exhausted while checking Scripto (WS24 `Scripto writers room script notes tracking versions compare storylines` was refused). From here on, checks use only direct reads of the vendors' own pages (feature lists, manuals, help-centre/doc indexes, vendor-internal search) and GitHub API searches of the apps' own repositories.

## 14. Scripto (scripto.com)

Queries run: WS24 refused (budget). Homepage re-read [edge-147] and grepped (timeline/chronolog/story day/goal/storyline/plot/reveal/relationship/character = 0; Track Changes approve/reject; coloured revisions; versioned drafts; rundowns; "All scripts, drafts, and notes in one place"); vs-Final Draft page re-read [edge-148]; FAQs [opp-256].

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | page grep | edge-147, opp-256 | **absent** | Not found. |
| I2 | page grep | edge-147, edge-148, opp-256 | **absent** (generic) | Notes stored with scripts; change tracking with approve/reject [edge-147]. No notes ledger. |
| I3 | page grep | edge-147 | **absent** | Not found. |
| I4 | page grep | edge-147 | **absent** | Not found (variety-TV rundowns are production lists). |
| I5 | page grep | edge-147, opp-256 | **partial** (text level) | Granular track changes with review/approve/reject; every draft versioned and searchable [edge-147][edge-148][opp-256]. No scene-level comparison described. |
| I6 | page grep | edge-147 | **absent** | Not found. |
| I7 | page grep | edge-147 | **absent** | No character features. |

## 15. OpenDraft (open-draft.com, Proteus GitHub)

Queries run: manual overview re-read [edge-156] and grepped for every idea term; sub-pages read: Beat Board [opp-257], Characters [opp-258], Script Statistics [opp-259], Version History [opp-260], Script Notes [opp-261], Scene Details [opp-262] (all manual v2.19.0). Known: about page [edge-155], old project page [edge-154], [opp-059]. GitHub issue/PR search, 10 queries [opp-263]; read PRs #461 [opp-264], #429 [opp-265], #440 [opp-266], #400 [opp-267], #401 [opp-268]; releases + merge status [opp-269] (latest release v2.19.0, 2026-12-11; PRs merged after it are in `main` but not yet released).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | grep "story day", timeline, continuity, flashback (0), chronolog (0); GitHub | edge-156, opp-262, opp-259, opp-264 | **partial** (strongest found; chronology view in an open PR) | Per-scene Story Day field (DAY 1, NIGHT 1…) with "Same as before"/"Next" buttons; time of day read from the heading [opp-262]. Story Days report lists scenes day by day with characters and costumes and **flags a character's costume change between two scenes of the same day** as a possible continuity slip [opp-262][opp-259]. Lacks: a chronological view beside screen order (report follows "the order the script reaches" each day), automatic prefill from sluglines (LATER/CONTINUOUS/FLASHBACK), and flags for a character in two places at the same story time or time running backwards. **In development:** open PR #461 (2026-12-16, not merged) adds per-scene story position (after a given scene / before all), a Script order / Story order toggle on the Story Timeline, and cause→effect links with effects-before-causes drawn red [opp-264]. If merged, only the character-in-two-places and slugline-prefill parts of I1 would remain unclaimed. |
| I2 | grep notes/resolve; GitHub notes | opp-261, edge-156, opp-265 | **partial** (strong, unreleased part) | Anchored note threads; Resolve (records who/when), Reopen, Assign; Script Health lists unresolved notes [opp-261][edge-156]. Merged 2026-12-13 (unreleased): import a producer's marked-up PDF/FDF/XFDF — highlights and comments become Script Notes on the matched words, with a review list before adding [opp-265]. Still lacks: pasted text memo → individual notes, a declined-with-reason status, "which linked scenes changed since the note" on the next draft, and a notes-response document. |
| I3 | grep goal/target; GitHub page target | opp-259, opp-266, opp-267 | **exists** (merged 2026-12-15, unreleased) | Shipped v2.19: Draft target (whole script) [opp-259]. Merged to `main` 2026-12-15: per-scene Target box in the Outline; written pages shown against the target with a bar that turns amber when the scene runs over; acts and sections total their scenes' targets [opp-267][opp-266]. Remaining gap vs I3: act/sequence actual-vs-target drift summary (acts total targets; actual-at-act-level not described) and targets set before scenes exist (beats). |
| I4 | grep plotline/thread | opp-257 | **partial** (strong) | Story Timeline: one row per plotline, scene boxes as wide as estimated screen time, per-plotline scene count, screen time and beat count, "No plotline" row [opp-257]. Lacks a longest-gap / "last seen" metric and per-episode balance across a season. |
| I5 | grep compare/diff/version | opp-260 | **partial** (strong) | Compare with Version or File (FDX/PDF/Word): additions, deletions, rewritten and moved lines; moved lines remember their source scene; summary "lists the scenes and characters affected"; renamed scene listed once [opp-260]. Lacks explicit scene-level classification (scene added/cut/moved/merged), per-scene length deltas and act-break movement. |
| I6 | grep reveal (0); GitHub reveal, who knows | edge-156, opp-263, opp-268 | **partial** (weak, merged 2026-12-15) | Character Arcs grid: per scene × character free-text note on what the character "wants, feel or know", shaded where present, exportable report [opp-268]. Free text only: no fact/reveal objects, no audience-knowledge row, no flag when a character acts on information before learning it. |
| I7 | grep relationship/presence/share | opp-258, opp-259 | **exists** | Script-derived: Character Presence Map (characters × scenes, size = amount spoken; drop-outs stand out) and **Character Interactions** grid — per pair "Scenes together", "Exchanges" (one speaks straight after the other), "First together", plus "Never in a scene together" list [opp-259]. Writer-typed Relationship Map with labelled, colour-coded edges [opp-258]. Only gaps vs I7: grid limited to top 12 speaking characters, a grid rather than a network graph, no explicit long-absence flag (visual only), derived and typed views are separate. **I7 is not novel as a feature class.** |

## 16. Storyist (storyist.com)

Queries run (no WebSearch): guide index [opp-270] scanned; read story sheets [opp-271], writing goals [opp-272], outlines [opp-273]; known homepage [edge-159], storyboards [ui-144].

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | index scan, grep | opp-270, opp-271 | **absent** | No time/story-day fields or chronology view found. |
| I2 | index scan | opp-270 | **absent** | Notes areas on sheets only. |
| I3 | grep goal/target | opp-272 | **absent** | Daily/project word-count goals with calendar [opp-272]. |
| I4 | grep plot | opp-271 | **partial** (weak) | Plot sheets for plot points linked to sections; section sheets [opp-271]. No storyline lanes, share or gaps. |
| I5 | index scan | opp-270 | **absent** | Not found. |
| I6 | grep reveal | opp-271 | **absent** | Not found. |
| I7 | grep relationship/link | opp-271, ui-144 | **partial** (weak, manual) | Characters linked from section sheets; character arc points assigned to sections; wiki links between notes [opp-271][opp-270]. No derived presence or interaction view. |

## 17. Save the Cat! Story Suite (savethecat.com)

Queries run (no WebSearch): re-read Story Suite page [edge-140 = ui-132] and Getting Started post [opp-026], grepped for all idea terms: timeline/chronolog/story day/storyline/reveal = 0; "Character and Relationship Trackers" (plan feature list); "Track character arcs across beats and scenes"; "Real-Time Story Collaboration and Versioning"; "Franchise and Series Planning Boards"; Greenlight checklist "Identify structural gaps".

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | page grep | edge-140, opp-026 | **absent** | Not found. |
| I2 | page grep | edge-140, opp-026 | **absent** | Notes as story elements only [opp-026]. |
| I3 | page grep | edge-140 | **absent** | 15-beat map/checklist; no page targets vs actual described. |
| I4 | page grep | edge-140 | **absent** (series boards only) | Franchise and Series Planning Boards [edge-140]; no storyline lanes in the script. |
| I5 | page grep | edge-140 | **absent** | "Versioning" with collaboration; no comparison described. |
| I6 | page grep | edge-140 | **absent** | Not found. |
| I7 | page grep | edge-140, opp-026 | **partial** (manual) | "Character and Relationship Trackers"; profiles with goals/flaws; "track character arcs across beats and scenes" [edge-140][opp-026]. Writer-entered; no script-derived presence or interaction view described. |

## 18. Causality (hollywoodcamerawork.com; hollywoodcamera.com)

Queries run (no WebSearch): re-read product page [edge-137 = ui-122] and tutorial-videos page [ui-142] and grepped; hollywoodcamera.com/causality is the wrong domain [edge-133].

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | page grep | edge-137, ui-142 | **absent** | Timeline = the story sequence on lanes; no story-time vs screen-order view or story days described. |
| I2 | page grep | edge-137, ui-142 | **absent** | "Tracking changes" in the script (tutorial title) only. |
| I3 | page grep | edge-137 | **absent** | Not found. |
| I4 | page grep | ui-142, edge-137 | **partial** | "Lanes, Blocks & Groups… organize story into storylines on the whiteboard"; import a script and split it into storylines; "Script Filtering" by characters, lanes or tags [ui-142]. Lanes are writer-organised; no page share or gap metric described. |
| I5 | page grep | ui-142 | **absent** | Not found. |
| I6 | page grep | ui-142, edge-137 | **partial** (known) | Dependencies: setups/payoffs, "Plant things in the story before they're used", and the app "tells you when you break your own rules" [ui-142][edge-137]. Story-logic dependencies, not per-character knowledge state. |
| I7 | page grep | ui-142 | **partial** (weak) | Script filtering from a character's perspective; Subtext Beats for character arcs [ui-142]. No interaction view. |

## 19. WritersRoom Pro (writersroompro.com)

Queries run (no WebSearch): homepage re-read [edge-146], FAQs [opp-274], training page [opp-275].

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | page grep | edge-146, opp-274 | **absent** | "Continuity" is used only in marketing copy; no chronology feature. |
| I2 | page grep | edge-146, opp-274 | **absent** | Not found. |
| I3 | page grep | opp-274 | **absent** | Not found. |
| I4 | page grep | edge-146, opp-274 | **partial** (weak) | Four linked card boards incl. season overview, episode breakdowns and "character stories" [opp-274]; "character and story arcs in one place" [edge-146]. Cards, not script-derived lanes. |
| I5–I7 | page grep | edge-146, opp-274 | **absent** | Not a screenplay editor; no comparison, reveal or character-interaction features. |

## 20. Writers Store (writersstore.com)

Retailer, not an app vendor. Product search (timeline, story software, relationship, notes) **blocked** with HTTP 429 via curl and WebFetch [opp-276]. Known pages are craft articles: The Character Web [opp-002], story structure [ui-217]. **Result: not checkable** for I1–I7 in this pass (no product evidence either way).

**Not separately checked:** store.finaldraft.com (sales host); Final Draft features were checked through the FD13 manual [fd-101], KB [opp-200] and release notes [fd-139]. sluglineapp.squarespace.com only via ui-117/ui-118. generalcoffee.com, app.studiobinder.com, proteus-technologies-private-limited.github.io and raw.githubusercontent.com were covered through the same vendors' other pages, not opened separately.

---

## Summary matrix (G1, 20 sites × I1–I7, as of 2026-12-17)

Legend: A = absent; P = partial; P+ = strong partial; E = exists; B = blocked/not checkable. "(u)" = merged in the open-source repo but not yet in a release; "(pr)" = open, unmerged PR.

| Site | I1 chronology | I2 notes ledger | I3 page budget | I4 storylines | I5 scene compare | I6 who-knows | I7 char. interaction |
|---|---|---|---|---|---|---|---|
| Final Draft | A | P | P | P | P | A | P |
| Fade In | A | A | A | P | P | A | P |
| WriterDuet | A | P | A | P | P | A | P |
| Arc Studio | A | P | A | P | P | A | P |
| Celtx | P (production Dramatic Days) | P | P | P | A | A | P |
| StudioBinder | P (production story days) | P | A | A | P [UNVERIFIED] | A | A |
| Highland | A | A | A | A | A | A | P |
| Slugline | A | A | A | P | P | A | A |
| Beat (+plugins) | A | P | A | P+ | P | A | **E** (plugins, not live) |
| Trelby | A | A | A | A | P | A | P |
| Starc / KIT | P (story-day field) | P | A | P | A | A | P |
| Scrite | A | P | A | P+ | A | A | P+ |
| Movie Magic | A | P | A | A | A | A | P |
| Scripto | A | A | A | A | P | A | A |
| OpenDraft | P+ (story days + costume continuity; story order in (pr)) | P+ (PDF notes import (u)) | **E (u)** | P+ | P+ | P (u) | **E** |
| Storyist | A | A | A | P | A | A | P |
| Save the Cat! | A | A | A | A | A | A | P |
| Causality | A | A | A | P | A | P | P |
| WritersRoom Pro | A | A | A | P | A | A | A |
| Writers Store | B | B | B | B | B | B | B |

Counts (19 checkable sites): I1 absent 15, partial 4; I2 absent 9, partial 10; I3 absent 16, partial 2, exists 1 (unreleased); I4 absent 6, partial 13; I5 absent 9, partial 10; I6 absent 17, partial 2; I7 absent 4, partial 13, exists 2.

## Every partial / exists, with IDs

- **I1:** Celtx Dramatic Days in Breakdown + Manage Flashbacks [opp-213][opp-214]; StudioBinder story days as breakdown elements / stripboard column [ui-221][opp-220 blocked]; Starc story-day field per scene (0.4.3) [opp-243][opp-245]; **OpenDraft** Story Day field + Story Days report with same-day costume-change flags [opp-262][opp-259], and open PR #461 Script order / Story order + cause/effect (not merged) [opp-264].
- **I2:** FD ScriptNotes + Track Changes [fd-101][fd-212]; WriterDuet resolved/unresolved comments [opp-206]; Arc resolve comments [edge-105]; Celtx comments feed active/resolved [opp-217]; StudioBinder complete comment (snippet) [opp-220]; Beat Review Manager plugin (tags, CSV import/export) [opp-236]; Starc review mode resolve [opp-242]; Scrite notes per scene [opp-030][opp-118]; MMS Notes Report by category [opp-254]; **OpenDraft** resolve/assign/unresolved list [opp-261] + import notes from marked-up PDF (u) [opp-265]. FD's own blog advises manual tracking [opp-201][opp-202].
- **I3:** FD Outline Goal page ranges (plan-only) [fd-101][ui-007][ui-010] and FD10 Story Map red overruns [fd-137]; Celtx Beat Sheet page columns + sync [ui-128]; **OpenDraft per-scene page targets with amber overrun bar, acts/sections total targets — merged 2026-12-15, unreleased** [opp-267][opp-266]; OpenDraft whole-draft target [opp-259].
- **I4:** FD STORYLINE tag column [fd-101 §1.21.4]; Fade In colour-coding [fi-011]; WriterDuet Tagger [opp-209]; Arc storylines + Story Arcs [ui-100][ui-101][edge-109]; Celtx beat colours [ui-128]; Slugline note tags on Timeline [opp-226][ui-117]; **Beat** `[[beat storyline]]` in Timeline View + Map Appearances by Scene (hashtag/regex rows, page-length cells, eighths) [opp-228][opp-235]; Starc tags [opp-243]; **Scrite** Story Tracks [opp-249]; **OpenDraft** Story Timeline rows per plotline sized by screen time with per-plotline scenes/time/beats [opp-257]; Storyist plot sheets [opp-271]; Causality lanes [ui-142]; WritersRoom Pro boards [opp-274]. None found computing a longest-gap / "last seen" metric or per-episode balance.
- **I5:** FD Script Compare [fd-101]; Fade In Compare to Previous [fi-101]; WriterDuet revisions/Timeline [edge-101][edge-114]; Arc changes since snapshot [edge-105]; StudioBinder revised-script import comparison [opp-220, UNVERIFIED]; Slugline Live Compare [edge-128]; Beat version control + generate markers + corresponding-scene plugin [opp-229][opp-230][opp-233]; Trelby Compare scripts [ui-137]; Scripto track changes [edge-147]; **OpenDraft** compare with version/file, moved lines keep source scene, summary lists scenes and characters affected [opp-260]. None found with explicit scene added/cut/moved/merged classification, per-scene length deltas or act-break movement.
- **I6:** Causality Dependencies (plant before use, rule violations) [ui-142][edge-137]; OpenDraft Character Arcs grid (free-text "want, feel or know" per scene, merged (u)) [opp-268]. Requests only: KIT #960 [opp-150].
- **I7:** **Beat Character Connections (2024) — shared-scene network graph computed from the script** [opp-234][opp-237] and **Map Appearances by Scene** presence timeline [opp-235]; **OpenDraft Character Interactions grid (scenes together, exchanges, first together, never together) + Presence Map + typed Relationship Map** [opp-259][opp-258]; Scrite Scene-Character Matrix, presence charts, manual relationship graph [opp-250][opp-249][ui-120]; Starc Characters Activity + relations editor [ui-139][edge-131]; FD Navigator/tag columns/Inclusivity [fd-101]; Fade In character reports [fi-101]; WriterDuet Character Scenes Filter [ui-134]; Arc Cast report [opp-210]; Celtx Characters by Scene [opp-215]; Highland Overview [opp-224]; Trelby dialogue chart [ui-137]; MMS Scene Character Lists [opp-254]; Storyist links [opp-271]; Save the Cat relationship trackers [edge-140]; Causality character filtering [ui-142].

### Implications for task 06 (inferences)
- **I7 is not new as a feature class**: script-derived co-occurrence/exchange views ship in OpenDraft v2.19 and as Beat plugins. What remains open: a live-updating network that combines computed edges with writer-typed relationships, absence flags, and per-episode views.
- **I3 has just been implemented in OpenDraft `main`** (scene-level). What remains: act/sequence drift summaries, and targets set on beats before scenes exist.
- **I1 is converging in OpenDraft** (story days + costume continuity shipped; story order in an open PR). Character-in-two-places and slugline-prefilled story time were not found anywhere.
- **I6** (per-character and audience knowledge with out-of-order flags) remains the least covered: only Causality's generic dependencies and OpenDraft's free-text arc cells.
- **I2**: the full chain (memo → notes → scenes → status with declined + reason → changed-scene check on the next draft → response document) was not found; OpenDraft (PDF import, resolve/assign) and Beat Review Manager (CSV, tags) cover the first links.
- **I4/I5**: the remaining novel parts are narrow: a longest-gap metric and per-episode balance (I4), and scene-level added/cut/moved/length-delta/act-break summaries (I5). Other checkers' finds (Inkwell Screenplay Diff opp-416, ScreenWeaver opp-351/354, Offscreen opp-427) were not re-researched here.
