# Novelty check V2 — group G2 (plotting, novel-writing, whiteboard, production tools)

Access date for all new sources: 2026-12-17. New source IDs opp-300 onward, rows in `research/notes/task06/sources_V2.csv`. Already-logged pages cited by their existing IDs. Reddit not accessed (by instruction). Read-only: no sign-ups, trials or logins; public template galleries and docs only.

Ideas (from `research/notes/task06/ideas.md`): I1 story-chronology view + continuity checks; I2 notes ledger across drafts; I3 planned-vs-actual page budget; I4 storyline interleave/balance view; I5 scene-level draft comparison; I6 who-knows-what/reveal tracker; I7 script-derived character interaction view.

Result legend: **absent** = not found in the queries/pages listed; **partial** = something related exists, what it does and lacks vs "what would make it NEW" stated; **exists** = the NEW part as described in ideas.md exists on that product (would make the idea "exists elsewhere, not in screenwriting apps" or kill it if the product is a screenwriting editor). WebSearch queries used `allowed_domains` restricted to the site's domains (written below as `site:`), so a query is a site-restricted search.

## 1. Aeon Timeline (aeontimeline.com, forum.aeontimeline.com) — timeline/plotting tool, not a screenwriting editor

Site queries (WebSearch, site:aeontimeline.com): "narrative order chronological order view"; "conflict warning character two places same time"; "screenplay Final Draft Fade In scenes import"; "clues reveals mystery who knows what"; "screenplay runtime template page numbers"; "compare versions revisions notes feedback tracking"; "subway view story arcs gaps balance plotlines". Search results also surfaced the "Importing Data" guide (CSV/text only) and release notes 3.5.124 (search snippet, 2026-11-16; not opened).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | narrative/chronological; conflict warning two places; screenplay import; runtime template | opp-300, opp-301, opp-302, opp-303, opp-304, opp-306, opp-308, ui-124 | **partial (strong)** | Separate Narrative order (cards, drag "regardless of dates") and chronological Timeline view; "Day 1, Day 2" template counts story days; writer-defined dependencies (Blocks/Blocked by) can "Highlight violations" with a red warning icon [opp-301]. Lacks: no automatic character-in-two-places or time-runs-backwards flag (the feature page only says per-character timelines help keep characters "never in two places at once" — a manual check [opp-302]); no Timeline view in narrative order ("Narrative timeline won't be part of 3.5" [opp-304]); a story-date + page-order view needs two projects synced to Scrivener, staff call it "more complex than we would typically recommend" [opp-306]; no import from FDX/Fountain/screenplays (Scrivener/Ulysses sync only [ui-124]); nothing pre-filled from sluglines. Not a screenwriting editor. |
| I2 | compare versions revisions notes feedback | (search only) | absent | Status/option-list fields per event (search snippet of "Organize, Categorize..." guide, not opened); no notes import, no note-to-draft tracking found. |
| I3 | screenplay runtime template page numbers | opp-304, opp-307, opp-308 | partial (weak) | "Screenplay Runtime" template plots events on timestamps (e.g. 01:15:00) the writer enters [opp-308]; a screenwriter uses page numbers as fake dates [opp-304]; request for a page/minute-based timeline got only workarounds [opp-307]. No targets per act, no measured actual length, no drift. |
| I4 | subway view story arcs gaps balance | opp-309, opp-303, opp-308 | partial | Story arcs assigned manually per event; Subway view: one track per arc, intersections at shared events [opp-309]; Subway can run in narrative order since 3.5 (2026-01-14) [opp-303]. Lacks: no page share, no longest-gap metric, no balance warning, no per-episode view; arcs not linked to script pages. |
| I5 | compare versions revisions | (search only) | absent | No version/draft comparison found; forum user relies on Dropbox version history (search snippet only). |
| I6 | clues reveals who knows what | opp-305 | partial (workaround only) | No native feature. Community workaround: custom "Questions" item type with Yes/No "answered" field, also used for clues; request was in the Wishlist, no staff reply [opp-305]. No per-character knowledge state, no act-before-learning flag. |
| I7 | (covered by known ui-123) | ui-123, opp-303 | partial (manual) | Characters linked manually to events; Relationship view grid events × characters; Subway view tracks intersect at shared events; Mindmap for relationships [ui-123]; Relationship view in narrative order since 3.5 [opp-303]. Not computed from script text. |

## 2. Scrivener (literatureandlatte.com, forum.literatureandlatte.com) — novel/script drafting tool with scriptwriting mode

Site queries (site:literatureandlatte.com): "compare snapshots revisions scene"; "project targets session target document target word count"; "document target Total Progress outliner column folder"; "corkboard arrange by label storylines POV threads view"; "timeline chronological order flashback story date continuity"; "track editor notes feedback addressed revision checklist"; "clues reveals what reader knows character knowledge tracking". Known pages reused: edge-121 (overview), ui-131, ui-135.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline chronological flashback continuity | opp-314 | partial (manual) | Writer adds a Date & Time custom metadata field and sorts the Outliner to see story-time order, clicks back for manuscript order [opp-314]; no timeline view (forum snippets say developers unlikely to add one), no checks, no slugline parsing; Aeon sync for timelines [ui-124]. |
| I2 | track editor notes feedback addressed revision checklist | (search only; snippets) | absent | Inline comments, document Notes pane, Revision mode colours, Status/labels, Export > Comments & Annotations (search snippets of L&L forum/blog, not opened). No notes-memo import, note status ledger, or "which linked scenes changed" view found. |
| I3 | project/document targets; Total Progress; overrun | opp-310, opp-313 | **partial (strong, prose units)** | Writer sets word targets per document and per folder (e.g. an act) with "target overrun"; Outliner Target / Total Target / Progress / Total Progress columns update with the text [opp-313, search snippet of manual]; footer bar blue below target, green at target [opp-310]. Lacks: word units only in sources checked (no screenplay-page targets), no over/under drift view per act. **Exists elsewhere in word units, not in screenplay page units.** |
| I4 | corkboard arrange by label storylines | opp-312, opp-314, ui-135 | partial | Arrange by Label: one lane per label (storyline/POV/timeline), manuscript order left→right, shows "when and how often" each appears [opp-312]. Lacks: no page share, no gap measure (judged by eye), labels manual. |
| I5 | compare snapshots | opp-311 | partial (text only) | Snapshot Compare highlights text changes in one document vs a snapshot (paragraph/clause/word) [opp-311]. No scene added/cut/moved, no per-scene length or structural comparison. |
| I6 | clues reveals reader knows | opp-315 | absent (workarounds only) | Users ask for setup/reveal tracking; replies are keywords, tags, comments and label swimlanes; no feature [opp-315]. |
| I7 | (prior evidence) | edge-121; known forum threads in _known_urls (visual character relationship, character relationships mapping) | absent | No character map or derived presence view in product pages checked; known forum threads are user requests. |

## 3. Plottr (plottr.com, docs.plottr.com, my.plottr.com) — outlining/story-bible tool (no manuscript editor, "No AI")

Site queries (site:plottr.com/docs/my): "timeline dates chronological order flashback"; "character relationships map family tree"; "plotline filter subplot balance word count goal"; "clues red herrings mystery reveal tracking what reader knows"; "screenplay screenwriting template acts page count"; "beta reader feedback comments revision notes versions". Known pages reused: edge-135/ui-107 (features), ui-109 (timeline overview), edge-134 (pricing), opp-046 (community relationship template, blocked).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline dates chronological flashback | ui-109, opp-316 | absent (workaround) | Timeline order is manual card order; dates only as tags; vendor blog advice = a "Flashbacks" plotline or colour-coding past/present (search snippets of plottr.com/timeline-creation and color-coding posts, not opened). Changelog has chronological sort for Notes only (2021) [opp-316]. No chronological view, no checks. |
| I2 | beta reader feedback comments revision notes | opp-316 | absent | Notes can hold critique feedback (blog snippet); collaborator "Commenting (Coming)" on a sales page (snippet); no comments or version entries in changelog to v2026-10-08 [opp-316]. |
| I3 | plotline … word count goal; screenplay template page count | opp-316, edge-135 | absent | Word count added 2024 [opp-316]; three-act template states act proportions (25/50/25%) as guidance (snippet); no targets per act, no measured script length (no manuscript/script editor). |
| I4 | plotline filter subplot balance | opp-319, ui-109, edge-135 | partial | Unlimited coloured plotline lanes, filter Outline/Timeline by plotline [opp-319][ui-109]; vendor advice to keep dual-POV "page time balanced" via tags + filter (snippet). No share/gap statistics ("None mentioned" in plotlines doc [opp-319]); plan-only, not linked to script pages. |
| I5 | revision notes versions | opp-316 | absent | Backup search by date only (changelog v2025-08-07) [opp-316]. |
| I6 | clues red herrings reveal what reader knows | opp-318 | partial (template lane) | Spy/Espionage template's "Deception" lane "tracks who knows what and who is lying about it" — a manual plotline in a paid template [opp-318]; blog advice = Notes category per clue (snippets). No per-character knowledge state or flags. |
| I7 | character relationships map family tree | opp-316, opp-317, opp-046 | partial (manual) | Family Tree (v2025-08-28) maps character relationships manually on a canvas [opp-316][opp-317]. Not derived from any text; Plottr has no script. |

## 4. Campfire (campfirewriting.com) — modular novel/worldbuilding suite with Manuscript module

Site queries (site:campfirewriting.com): "timeline module calendar dates chronological manuscript order"; "manuscript word count goals version history comments"; "arcs module plotlines secrets knowledge characters know". Known pages reused: edge-136 (home), edge-138/ui-111 (character builder, Relationships module), ui-110 (timeline maker), opp-052, opp-053 (reviews of the Relationships module).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline calendar dates chronological manuscript order | ui-110, opp-321 | partial (weak) | Timeline module: rows per character/plotline, Gantt view, event cards [ui-110]; can be tied to a custom world calendar (search snippets of calendar-creator / World Anvil comparison pages, not opened). Timeline events are separate from manuscript chapters; no chronology-vs-manuscript-order view or continuity flags found [opp-321 had none]. |
| I2 | manuscript … comments | opp-320, opp-322 | partial (weak) | Manuscript comments can be resolved / "Move to Closed" and a comment-only collaborator role exist per search snippets of the tutorial (page text did not confirm) [opp-320]. No notes-memo import, note status ledger or cross-draft tracking. |
| I3 | manuscript word count goals | opp-322, opp-320 | partial (prose units) | Index Card View to "set word count goals" [opp-322]; snippet says chapter goals with radial progress bars [opp-320, unverified on page]. Words, not screenplay pages; no act-level drift view. |
| I4 | arcs module plotlines | ui-110 | partial | Timeline rows per character path/plotline, Gantt view [ui-110]; Arcs module linked to timeline events (snippet). No page share or gap metric. |
| I5 | version history | opp-320 | absent (restore only) | Per-chapter version recovery ("recover old versions") [opp-320]; no draft comparison of any kind described. |
| I6 | secrets knowledge characters know | (search only) | absent | No secrets/knowledge tracker found. |
| I7 | (known) | edge-138, opp-052, opp-053 | partial (manual) | Relationships module: manual relationship web and family trees [edge-138][opp-052][opp-053]. Not derived from manuscript text. |

## 5. Dramatica (platform.dramatica.com, dramatica.com) — story-theory platform; Narrova = AI assistant

Site queries (site:platform.dramatica.com / dramatica.com): "platform docs timeline scenes storyform throughlines"; "Story Guide relationships characters reveal compare drafts notes"; "Narrova upload screenplay analysis scenes characters timeline". Known: edge-141 (pricing: Narrova AI plans $20–$200/mo; AI off by default on Starter/Essentials), ui-138 (Dramatica Story Expert, write-bros.com).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline scenes storyform; Narrova … timeline | opp-325, opp-324 | absent | Signposts/Progressions are theory-order slots, not story-time; use-cases page has "No direct match" for timeline [opp-325]. Changelog unreadable [opp-324]. |
| I2 | compare drafts notes | opp-325 | absent (non-AI) | No notes/coverage tracker; a guide produces an ordered list of scene changes for conflicting producer notes via Story Guide (AI-assisted per platform docs snippets) [opp-325]. |
| I3 | (covered by above queries) | opp-325 | absent | No page budgets found. |
| I4 | storyform throughlines | opp-323 | partial (AI-driven) | Plot Progression workspace: four Throughlines as rows across Signposts; empty rows reveal undeveloped throughlines [opp-323]; populated from Narrova's analysis of an uploaded screenplay (AI) or writer-recorded Storybeats. Throughlines are Dramatica's four theory perspectives, not writer-tagged A/B/C storylines; no page share or page-gap measure. |
| I5 | compare drafts | opp-325 | absent | "No direct match" for draft comparison [opp-325]. |
| I6 | reveal | (search only) | absent | Nothing found. |
| I7 | relationships characters | opp-325, ui-138 | partial (AI / theory) | Player Map worksheet via Narrova (AI) [opp-325]; Relationship Story throughline is a theory perspective, not a character graph [ui-138]. Nothing derived deterministically from script co-occurrence. |

## 6. LivingWriter (livingwriter.com, guides.livingwriter.com) — novel + screenplay writing app with AI tools

Site queries (site:livingwriter.com): "timeline story elements relations goals word count"; "screenplay version history comments collaboration compare". Known: edge-158 (home: screenplay formatting, AI 'Convert to Screenplay', Relations List), ui-141 (Plot Board: freeform + Standard Grid plot-line columns, no timeline).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline … | opp-326, ui-141 | absent | No timeline on product page [opp-326]; Plot Board has "no timeline" [ui-141]. |
| I2 | comments collaboration | opp-326 | partial (weak) | "leave focused comments"; snippet of a vendor page says co-authors can "view, resolve, and track every decision" [opp-326 + search snippet]. No notes memo import, note-to-scene ledger, or cross-draft status. |
| I3 | goals word count | opp-326 | partial (prose units) | Manuscript (and, per blog snippet, chapter) word-count goals with deadline and daily pace [opp-326]. No act targets vs measured script length. |
| I4 | (plot board) | ui-141 | partial | Standard Grid with plot-line columns [ui-141]; no share/gap metrics. |
| I5 | version history compare | opp-327, opp-326 | partial (weak) / conflict | Help guide: chapter/manuscript versions can be reverted, copied, edited, deleted (6-month retention), no comparison described [opp-327]; a search snippet of a vendor page claims "compare changes" — not seen on the pages opened. No structural/scene comparison. |
| I6 | — | (search only) | absent | Nothing found. |
| I7 | relations | edge-158, opp-326 | partial (manual) | Element cards linked into a Relations List; relationships added in a character's entry (manual) [edge-158][opp-326]. AI tools exist but no derived character view described. |

## 7. Dabble (dabblewriter.com, help.dabblewriter.com) — novel-writing app ("AI-free" per its nav)

Site queries (site:dabblewriter.com): "plot grid plot lines word count goals chapter targets"; "timeline story notes characters relationships version history comments". Known: ui-140 (Plot Grid: plot-line columns, linked grids follow manuscript scene order).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline … | opp-328, opp-329 | absent | No timeline/chronology in 3.0 notes or release notes to 3.0.189 (2026-12-16) [opp-328][opp-329]. |
| I2 | comments | opp-328, opp-329 | partial | Threaded comments that persist when text changes; Comment History lists resolved/accepted/rejected, filterable by open/resolved/commenter (3.0.68–3.0.166, Sept–Dec 2026) [opp-328][opp-329]. This is an in-document comment status log, not an imported notes memo linked to scenes, and no "did the linked scene change in the next draft" view. |
| I3 | word count goals chapter targets | opp-329 | partial (prose units) | Word goals with deadline linkable to a document (chapter/book) (3.0.80) [opp-329]; docs snippet: goals scoped to chapter/book/project. No per-act targets vs measured actual drift; words not pages. |
| I4 | plot grid plot lines | ui-140, opp-329 | partial | Plot Grid with one column per plot line, linked to manuscript scene order [ui-140]; grids per book (3.0.151) [opp-329]. No share/gap metrics. |
| I5 | version history | opp-328, opp-329 | partial (text only) | Version History "Time Machine" with a Difference view that strikes through deleted text (3.0.96, 2026-10-14) and word count per change (3.0.117) [opp-329]. Text-level only; no scene added/cut/moved summary. |
| I6 | — | (search only) | absent | Blog snippets only (mystery guide); no feature. |
| I7 | characters relationships | opp-328 | absent / workaround | No relationship map in 3.0 or release notes; vendor blog snippet suggests using the Plot Grid to map relationships (manual). |

## 8. bibisco (bibisco.com) — novel-writing software (Community free / Supporters paid); no screenplay support, no AI

Site queries (site:bibisco.com): "timeline scenes chronological characters relations analysis"; "analysis storyline disappears chapters character takes up more room"; "compare revisions scene tags changes merged view". Known: opp-058 (home). **bibisco 6 is the closest non-screenwriting match found for I1, I4, I5 and I7 in G2 so far.**

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline scenes chronological | opp-330, opp-331 | **partial (strong)** | Timeline arranges scenes and events chronologically "grouped by day", shows gap separators (e.g. "8 days") and "highlights longer gaps"; filter by character/storyline "to check for time jumps, overlaps" — manually [opp-330][opp-331]. Lacks: no automatic character-in-two-places or time-backwards flag (gap highlighting is the only automated check [opp-331]); dates entered by writer, not pre-filled from sluglines; prose chapters, not screenplay. |
| I2 | (revision queries) | opp-331 | absent | Per-scene notes panel; no notes ledger or note status across drafts [opp-330]. |
| I3 | (goals) | opp-331 | partial (weak) | Overall word goal, daily target, deadline; Analysis "compares chapter and part lengths" [opp-331]. No per-act targets vs actual drift. |
| I4 | analysis storyline disappears | opp-330, opp-331 | **partial (strong)** | Writer tags storylines/POV per scene; Analysis shows how storylines, characters, POV "are distributed throughout your manuscript" by chapter, narrative chart (≤12 lines, dotted when absent) [opp-330][opp-331]; marketing copy says this "can flag a storyline that disappears for ten chapters" but notes the screenshot label "is not shown by the app" (search snippet of bibisco.com/novel-writing-software, not opened) and the features page says interpretation "remain[s] yours" [opp-331]. Lacks: no computed longest-gap or page-share number found, no per-episode TV view, not screenplay pages. |
| I5 | compare revisions scene tags | opp-330, opp-331 | **partial (strong, per scene)** | Each scene keeps named revisions; compare two revisions merged or side by side, counts words added/removed and paragraphs changed, "lists scene-tag changes" (e.g. characters/storylines) [opp-330][opp-331]. Lacks: comparison is within one scene; no whole-draft view of scenes added/cut/moved/merged or act-break movement. |
| I6 | — | (search only) | absent | Nothing found. |
| I7 | characters relations analysis | opp-330, opp-331 | partial (writer-tagged presence + manual maps) | Character presence per chapter (tables + narrative chart) from writer-attached scene info [opp-331]; mind maps for relationships (manual, named) [opp-331]. Lacks: not computed from text; no co-occurrence/shared-scene edges. |

## 9. Squibler (squibler.io) — AI-first writing app with screenplay format

Site queries (site:squibler.io): "screenplay features timeline plot board goals version history"; "project management scene status target word count progress section goals". Known: fd-338 (Squibler's FD review).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline | opp-332, opp-333 | absent | No timeline on product page or changelog to 2026-12-04 [opp-332][opp-333]. |
| I2 | (comments) | opp-332, opp-333 | absent | Share/invite reviewers; no comments or notes tracking [opp-332][opp-333]. |
| I3 | scene status target word count | opp-334 (dead), opp-335 (dead) | [UNVERIFIED] partial | Search snippets claim per-scene status, "targeted dialogue length", achieved word count and act/scene targets; both pages failed (DNS / 410) — not counted. |
| I4 | — | opp-332 | absent | Outline sidebar only. |
| I5 | version history | opp-333 | absent (restore only) | Version History browse/preview/restore (2026-09-06); AI "Version Control" with branching/merging for AI suggestions (2026-04-11, AI) [opp-333]; no compare. |
| I6 | — | — | absent | Nothing found. |
| I7 | character tracking | opp-332, opp-333 | absent (AI profiles only) | AI-built character/location profiles remembered across episodes [opp-332]; no relationship map or presence view. |

## 10. World Anvil (worldanvil.com) — worldbuilding platform with Manuscripts

Site queries (site:worldanvil.com): "timeline chronicles manuscript Manuscripts feature relationships". Pages: opp-336 (Chronicles, **blocked 403**); known opp-024, opp-025 (also blocked). Search snippets (not evidence): Manuscripts = novel-writing/outlining tool; diplomacy webs, family trees, content trees attach to articles, not manuscripts; Chronicles combine timelines and maps for concurrent events.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline chronicles manuscript | opp-336 (blocked) | not verifiable (blocked) | Snippets describe world timelines/Chronicles (world history), not story-vs-screen order; no checks seen. |
| I2–I6 | same query (Manuscripts) | opp-336 (blocked) | not verifiable (blocked) | Nothing seen in snippets for notes ledger, page budget, storyline balance, draft comparison or reveals. |
| I7 | relationships | opp-024, opp-025, opp-336 (all blocked) | not verifiable; snippets indicate manual webs/family trees | Snippets: manual diplomacy webs/family trees for articles. |

**Gap:** World Anvil blocks automated fetches (Cloudflare 403); result recorded as "not verifiable", not "absent".

## 11. Kanka (kanka.io, docs.kanka.io) — worldbuilding / RPG campaign manager

Site queries (site:kanka.io / docs.kanka.io): "timeline calendar relations explorer character secrets". Known: opp-022 (Relations doc: manual relations, 'View web'), opp-023 (living web: manual relations + @mention links).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline calendar | opp-338, opp-337 | partial (weak) | Era-based timelines ("a chronological series of events") and calendars; "parallel timelines" [opp-338][opp-337]. No narrative-order view, no continuity checks [opp-338]. |
| I2 | — | opp-337 | absent | No revision tracking [opp-337]. |
| I3 | — | opp-337 | absent | — |
| I4 | (parallel timelines / arcs) | opp-337 | partial (weak) | Link characters/events to arcs; "parallel timelines" [opp-337]; no lanes vs manuscript, no share/gap. |
| I5 | — | opp-337 | absent | — |
| I6 | character secrets | opp-337 | partial (manual) | Secret notes, "track clues and foreshadowing", hold plot twists until reveal; character secrets field (snippet); permissions control what players see [opp-337]. No per-scene knowledge state or flags. |
| I7 | relations explorer | opp-022, opp-023 | partial (manual + mention links) | Manual labelled relations with visual web; @mentions accumulate links automatically [opp-022][opp-023]. Not script-derived co-occurrence. |

## 12. Milanote (milanote.com) — visual canvas boards (templates)

Site queries (site:milanote.com): "screenwriting template story timeline storyboard script notes"; (with Miro) "template mystery clue board timeline continuity tracker". Known: opp-029 (Character Relationship Map template, manual lines; timeline-of-changing-relationships variant).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | story timeline; continuity tracker | opp-340 | absent | Story Outline template: columns per scene/act, no date/time fields, no script link, nothing automatic [opp-340]. |
| I2 | script notes | opp-340 | absent | General sharing/feedback only. |
| I3 | — | opp-340 | absent | No page targets. |
| I4 | — | opp-340 | absent (manual canvas) | Columns are manual; no storyline lanes or metrics. |
| I5 | — | — | absent | — |
| I6 | mystery clue board | (search only) | absent | No clue/reveal template found. |
| I7 | (known) | opp-029 | partial (manual) | Manual relationship map template, incl. a timeline-of-changing-relationships style [opp-029]. |

## 13. Miro (miro.com, community.miro.com) — whiteboard (Miroverse templates)

Site queries (site:miro.com): "Miroverse screenwriting template writers room script notes timeline story structure"; "template mystery clue board timeline continuity tracker". Known: opp-130 (Episode White Board for TV writers' rooms: teaser + 4 acts).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline … continuity | (search only: Miro Timeline help snippet) | absent | Generic date timeline widget (snippet); no story-vs-screen order or checks. |
| I2 | writers room script notes | opp-339 | absent | Room notes kept by the assistant on a laptop, not in Miro [opp-339]. |
| I3 | — | — | absent | — |
| I4 | writers room story structure | opp-339, opp-130 | partial (manual workaround) | Season board: episode numbers across, character names down, stickies per character per episode, used to "see where the gaps are" [opp-339]; act-column episode board [opp-130]. Hand-maintained; no link to script; no measurement. Strong workaround evidence for I4/I7 in TV rooms. |
| I5 | — | — | absent | — |
| I6 | mystery clue board | (search only) | absent | "Detective Clue Board" is for a school simulation game (snippet), not fiction. |
| I7 | (season grid) | opp-339 | partial (manual) | Character × episode grid (manual presence matrix) [opp-339]. |

## 14. Notion (notion.com template marketplace)

Site queries (site:notion.com): "template screenwriting script notes tracker story timeline writers room". Known: opp-131 (Ultimate script writing template).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | story timeline | (search only) | [UNVERIFIED] partial | Snippet: "Story Planner and Worldbuilding Organizer" has a timeline tool (not opened). |
| I2 | script notes tracker; revision tracker | opp-341, opp-343 | [UNVERIFIED] partial | Snippet claims "Screenwriter OS" has a "revision tracker"; the template page shows no features [opp-341]; Screenplay Outline page has no description [opp-343]. Not counted. |
| I3 | beat sheet page targets | opp-346 | [UNVERIFIED] partial (plan only) | Snippet: beats converted to target pages for a ~110-page script; page does not confirm; no measured actual [opp-346]. |
| I4–I7 | (same queries) | opp-341, opp-343 | absent / unverified | Character/relationship "builder" (snippet, manual). Nothing derived. |

**Gap:** Notion template pages render almost no feature text to WebFetch; claims stay [UNVERIFIED].

## 15. Airtable (airtable.com templates / Universe)

Site queries (site:airtable.com): "template screenplay script breakdown writers room story planner timeline"; "\"Story Notes Manager\" Plot Devices Airtable screenplay feedback draft"; web: "airtable universe \"Story Notes Manager\"". Known: opp-043 (Screenwriting story planner template).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline | opp-043 | absent | Story planner: beats, world rules, locations, characters [opp-043]; no story-time fields described. |
| I2 | Story Notes Manager | opp-345, opp-342 (dead), opp-344 (dead) | **partial (external spreadsheet)** | Plot Devices' free Airtable "Story Notes Manager" (2018) organises screenplay readers' notes by category, story element, draft and reader, with a user rating per note [opp-345]. Lacks: no addressed/declined status, no scene/page links, no detection of which linked scenes changed in the next draft, no response export; vendor inactive. **Closest I2 match in G2; exists outside screenwriting apps as a manual spreadsheet.** |
| I3 | — | opp-043 | absent | 40-beat sheet tied to acts (blog snippet), no page targets. |
| I4 | — | opp-043 | absent | — |
| I5 | — | — | absent | — |
| I6 | — | — | absent | — |
| I7 | — | opp-043 | absent | Characters linked to beats (manual relational links). |

## 16. WriteO (writeo.app) — free novel-writing app

Site queries (site:writeo.app): "features timeline plot threads goals version history"; "chapter appearances character mentions detected automatically secret relationship". Known: opp-057 (relationship map from profile data, manual).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline plot threads | opp-347 | absent | No plot timeline; pricing page snippet lists "Plot Canvas & Timeline" as coming soon (not opened). |
| I2 | — | opp-348 | absent | No notes/feedback tracking described [opp-348]. |
| I3 | goals | opp-347 | absent (daily goals only) | Daily word/time goals and streaks [opp-347]. |
| I4 | plot threads | opp-347 | absent | No storyline lanes. |
| I5 | version history | opp-347, opp-348 | partial (text) | "compare versions side by side", snapshots, restore chapter drafts [opp-348]; no structural comparison. |
| I6 | secret relationship | opp-347 | partial (weak, manual) | Relationships can be marked secret (dashed lines; "tracked in the story's logic" — mechanism not described) [opp-347]. No per-scene knowledge state or acting-before-learning flag. |
| I7 | chapter appearances mentions | opp-349, opp-347, opp-057 | **partial (derived presence, prose)** | Automatically "tracks every chapter a character appears in, how many times they are mentioned" with name highlighting [opp-349]; relationship map + Relationship Evolution log are manual/profile-driven [opp-347][opp-057]. Lacks: no co-occurrence or interaction edges, no presence-over-time chart stated, novels only. |

## 17. SoCreate (socreate.it) — screenwriting app (Story Stream)

Site queries (site:socreate.it): "screenwriting features timeline story structure notes compare versions". Known: opp-166 (script coordinator interview, workaround evidence for I1).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | timeline | opp-350 | absent (weak related) | Character/location "variations" at stream positions (e.g. young vs older character) [opp-350]; "estimated story time" in stats is undefined. No story-day/chronology view or checks. |
| I2 | notes | opp-350 | absent | Private notes on items, no status/resolve [opp-350]. |
| I3 | story structure | opp-350 | partial (weak) | Stats count pages, scenes, sequences, acts [opp-350]; blog advises act % splits (snippet). No targets vs actual. |
| I4 | — | opp-350 | absent | No storyline tracking [opp-350]. |
| I5 | compare versions | opp-350 | absent | Only undo/redo described [opp-350]. |
| I6 | — | — | absent | — |
| I7 | — | opp-350 | partial (weak) | Character tags let you "see exactly where each character appears" [opp-350]; no graph or co-occurrence. |

## 18. ScreenWeaver (screenweaver.ai) — AI-first screenwriting app (Outerframe Studio) — **most significant G2 overlap**

Site queries (site:screenweaver.ai): "features story timeline character graph continuity revisions notes"; "version history map-aware diff compare drafts reader notes sequences addressed". Known: fd-333 (FD13 review). All claims below are vendor marketing; none verified in the app (no sign-up). Where AI is involved it is stated.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | story timeline continuity | opp-351, opp-352 | **partial (strong, claimed)** | Writer-defined states include "what day it is"; "Timeline and day-count awareness"; tags for "time jumps"; flags "timeline problems" when a beat is moved, with links to both scenes [opp-351]. Lacks (not described): no chronological story-order view beside screen order; no slugline DAY/NIGHT pre-fill; no explicit character-in-two-places check. Page is branded "AI Tool"; detection mechanism unstated ("compares states across the timeline"). |
| I2 | reader notes sequences addressed | opp-355, opp-353 | partial (AI-assisted) | "Use notes to mark sequences on the map"; AI then suggests fixes "aligned to the note" and tests whether the draft addresses them [opp-355]; threaded resolvable comments [opp-353]. Lacks: no memo import, no open/done/declined ledger with reasons, no response export described; core step is AI. |
| I3 | (timeline) | opp-352, opp-355 | partial (actuals, no targets) | Map blocks bound to script spans show "how long each section is"; timeline shows act lengths [opp-352][opp-355]. No writer-set targets or over/under drift described. |
| I4 | (timeline / screen time) | opp-353 | partial (character-level, claimed) | Timeline shows "character screen time"; can show a character "hasn't spoken in 15 pages" [opp-353]. Per character, not writer-tagged storylines; no storyline lanes/share/per-episode view described. |
| I5 | version history diff compare drafts | opp-354, opp-355 | **partial (strong) — free standalone tool, deterministic** | Script Draft Compare: two drafts (.fountain/.txt/paste) split on sluglines; reports added / omitted / changed scenes, a moved scene "stays one scene", line diffs, words added/removed, % changed; client-side, not AI [opp-354]. In-app "map-aware diffs" to see "what moved between exports" (claimed, no detail) [opp-355]. Lacks: merged/split scenes, per-scene length change, character-presence changes, act-break movement; not inside the editor; no FDX. **Reduces I5's novelty: scene-level added/cut/moved comparison exists in a screenwriting vendor's free web tool.** |
| I6 | continuity (secrets) | opp-351 | **EXISTS (claimed, AI-branded, mechanism unstated)** | "Elements persist across scenes with states you define: who holds what, who knows which secret, what day it is"; writer tags "secrets revealed"; "Move a reveal earlier and three scenes still assume the characters do not know yet"; flags link both scenes [opp-351]. This matches I6's NEW part (writer-marked reveals, knowledge state per scene, flag after reorder). Caveats: marketing page only; whether checks are deterministic or LLM-based is not stated (page title "Continuity AI Tool"; "AI continuity checks running in the background" on opp-355); audience-knowledge tracking not mentioned. **Would kill I6's "not in any screenwriting app" claim if it ships as described.** |
| I7 | character graph | opp-352, opp-353 | partial (claimed) | Comparison table lists "relationship maps" (no detail) [opp-353]; "the system knows" when a character appears in a scene; screen-time view [opp-352][opp-353]. No co-occurrence graph described. |

## 19. FinalBit (finalbitai.com) — AI screenwriting + pre-production suite

Site queries (site:finalbitai.com): "features character relationship timeline notes revision compare scenes"; "script days continuity breakdown story day page count act scene length". Known: fd-335 (FinalBit vs FD blog).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | script days continuity breakdown story day | (search only) | partial (production side, AI) | AI breakdown tags day/night, page eighths; re-running breakdown flags new/changed scenes (snippets of features/automatic-script-breakdown, not opened). Production scheduling, not a writer-facing story chronology; no continuity flags for story time found. |
| I2 | notes | opp-356 | partial (AI) | Snippet: AI "Script Doctor" notes addressed line by line; scene comments (not opened/verified). No memo ledger. |
| I3 | page count act scene length | (search only) | absent | Page eighths for scheduling (blog snippet); no writer targets. |
| I4 | — | — | absent | — |
| I5 | revision compare | opp-357 | partial (claimed, unspecified) | "Compare script revisions side-by-side" + multi-user audit trail (v3.17.0, 2026-07-22) [opp-357]; granularity not stated; breakdown re-run flags new/changed scenes (snippet). |
| I6 | — | opp-356 | absent | Nothing on knowledge. |
| I7 | character relationship | opp-356 | [UNVERIFIED] partial | Snippet: "Relationship Web" (manual-sounding: allies, adversaries…); feature page fetched shows no mechanism [opp-356]. |

## 20. Laper (laper.ai) — "AI creative studio" for screenwriters (deterministic structure layer + AI tools)

Site queries (site:laper.ai): "features story timeline character relationships revisions notes compare"; "co-appearance edges relationship graph shared scenes update as you write". Known: fd-310 (Laper AI tools comparison blog).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | story timeline | opp-359 | absent | Screenplay order is "the only authoritative scene order"; no chronology view [opp-359]. |
| I2 | notes | opp-360 | partial (weak) | Comments "attach to scenes" [opp-360]; AI Script Doctor notes (snippet). No ledger/status across drafts. |
| I3 | — | opp-359 | absent | No page targets [opp-359]. |
| I4 | — | opp-359 | absent | Storylines not mentioned [opp-359]. |
| I5 | revisions compare | opp-359, opp-360 | absent / [UNVERIFIED] | Snippet claims "visual diff" revision tracking; pages opened show none; "no colored revision pages or page locking yet" [opp-360]. |
| I6 | — | — | absent | — |
| I7 | co-appearance relationship graph | opp-358, opp-359, opp-360 | **EXISTS (claimed) / conflicting** | Comparison page: "the character relationship map redraws as co-appearances accumulate" and "updates live as you write", listed among "auto-derived" views [opp-360]. Feature page: characters derived from cues but "Relationship data is explicit" and Laper "does not infer every bond from co-occurrence and present it as fact" [opp-358]. Reading: likely a derived co-appearance layer plus writer-labelled relationships — i.e. close to I7's NEW part (edges from script co-occurrence, updating on rewrite, optional labels) in a screenwriting app. Mechanism for the co-appearance layer described as "auto-derived" (not AI) on opp-360. Not verified in app. **Reduces I7's novelty claim; add to the known-partials list with OpenDraft.** |

## 21. Screencore (screencore.pages.dev → screencore.app) — native macOS screenwriting app (no AI on page)

Queries: WebSearch site:screencore.pages.dev "screenplay editor features revisions timeline characters" → **no results**; home page read with curl and searched for timeline/chronolog/story day/relationship/compare/storyline/page count/target/analysis. Known: edge-143, edge-144 (old /features.html and /user-guide 404).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | (page keyword search) | opp-362 | absent | No timeline/story-day feature in the 76-item list [opp-362]. |
| I2 | (notes) | opp-362 | absent (notes without ledger) | "Script Notes: A note on any element, or the whole document, in twenty categories"; notes survive scene reorder; notes report export [opp-362]. No status, no cross-draft tracking. |
| I3 | (structure) | opp-362 | absent | Act breaks and beat frameworks; no page targets [opp-362]. |
| I4 | — | opp-362 | absent | — |
| I5 | (compare) | opp-362 | absent ("Not yet") | "Compare drafts — Side-by-side draft compare" listed under **Not yet** [opp-362]. |
| I6 | — | opp-362 | absent | Annotations for "Subtext, want, need and lie" per line (not knowledge tracking) [opp-362]. |
| I7 | — | opp-362 | absent | Character line highlighting only [opp-362]. |

## 22. Scriptation (scriptation.com, help.scriptation.com) — PDF script annotation app for cast/crew/execs (works on exported PDFs, not a writing editor)

Site queries (site:scriptation.com / help.scriptation.com): "transfer notes new draft compare revisions changed scenes"; "scene tags characters breakdown report continuity day story day". Known: edge-001 (scene detection from slug lines), edge-003 (replace scenes / Collate Pages), fi-152 (Fade In KB on Scriptation).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | story day continuity day | opp-365 | partial (weak, crew) | "Story Day" tag ("sometimes called a Continuity Day") shown beside the scene heading in the Breakdown Summary; tags flow to scheduling apps (snippets: Think Crew, Shamel, Cinapse); no chronological sort or continuity validation [opp-365]. |
| I2 | transfer notes new draft | opp-364, edge-003 | **partial (strong) — crew/exec PDF tool** | Note Transfer carries annotations from the previous draft into the new one "in the right places"; Changed Annotation alerts (yellow stickies) mark where annotated text changed; notes on cut material listed as Deleted Annotations [opp-364]. Lacks: no note status (open/done/declined), no memo import, notes not linked to scenes as items, no notes-response export; operates on PDFs, not in the writer's editor. **The "which annotated passages changed in the next draft" part exists here.** |
| I3 | — | — | absent | — |
| I4 | — | — | absent | — |
| I5 | compare revisions changed scenes | opp-363 | **partial (strong, text per scene)** | Compare Scripts (Industry Pro): scene-by-scene PDF report of insertions, deletions and changes [opp-363]; Analyze = AI plain-language summary. Not stated: added/cut/moved scene summary, per-scene length, character-presence or act changes. |
| I6 | — | — | absent | — |
| I7 | scene tags characters breakdown | (search only) | absent | Cast auto-tagging for breakdowns (snippet); no character view. |

## 23. SetHero (sethero.com, help.sethero.com) — call-sheet software (crew)

Site queries (site:sethero.com/help): "script revision import changed scenes story day continuity characters". Known: edge-006 (import scenes from .pdf/.fdx/.fountain).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1–I7 | as above | opp-366, edge-006 | absent (out of scope: call sheets) | Imports scenes; re-import of revised breakdown via Scriptation and spreadsheet "match field" update (snippets); no story-day logic, notes ledger, page budgets, storylines, draft comparison, reveals or character views [opp-366]. |

## 24. Filmustage (filmustage.com, help.filmustage.com) — AI script-breakdown and pre-production platform (crew, works on locked/near-locked script)

Site queries (site:filmustage.com/help): "script revisions compare changes story day timeline characters". Known: edge-002 (MMS export incl. script days), edge-005 (FD two-way sync).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | story day timeline | (search only), edge-002 | partial (weak, crew) | Exports "script days" to Movie Magic Scheduling [edge-002]; blog snippet mentions "story-day planning" (not opened). No writer chronology view or continuity flags found. |
| I2 | — | — | absent | — |
| I3 | — | — | absent | Pages/eighths for scheduling only. |
| I4 | — | — | absent | — |
| I5 | compare changes | opp-367 | **partial (strong) — crew tool** | Versions: Scene Changes filters Added/Modified/Removed with side-by-side text and "Uncertain match — review"; Tag Changes; Impact lists characters and locations added/removed and groups by shooting day with budget impact [opp-367]. Lacks for I5: writer-facing editor context, moved/merged scenes and per-scene length change not mentioned, act-break movement absent. **Scene-level added/removed/modified + character added/removed comparison exists on the production side.** |
| I6 | — | — | absent | — |
| I7 | characters | opp-367 | absent | Cast tags only (breakdown). |

## 25. Yamdu (yamdu.com, support.yamdu.com) — production management platform (crew)

Site queries (site:yamdu.com): "script version compare revisions changes breakdown story day continuity". Known: edge-008 (tagging tool; works "script version by script version"), fd-041 (FD + Yamdu educators webinar).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | story day continuity | opp-369 | partial (concept/crew data) | Script days numbered chronologically, flashbacks/dreams as X-days, assigned by the AD with the director ("an important interpretive step") [opp-369]. No automatic chronological view or continuity check described. |
| I2 | — | — | absent | — |
| I3 | — | — | absent | — |
| I4 | — | — | absent | — |
| I5 | version compare revisions | opp-368, edge-008 | partial (crew) | New script version compared with current: scenes comparison, sets and characters comparison, import summary (2023 article) [opp-368]; AI change summary per search snippet of the AI-capabilities page (not opened). Detection detail not stated. |
| I6 | — | — | absent | — |
| I7 | — | — | absent | Character lists for breakdown only. |

## 26. Movie Magic Scheduling docs (mms-docs.ep.com) — Entertainment Partners scheduling (crew)

Site queries (site:mms-docs.ep.com): "script day revised script import changes compare". Known: edge-009 (docs home), use-234 (Importing Breakdown Sheets: .fdx/.sex/MMSW import).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | script day | opp-370 | partial (crew data field) | Breakdown Sheet "Script Day" field ("the day or timeframe the scene occurs in"), TOD field (DAY/NIGHT/…), Screen Time; no sort-by-script-day or continuity checks described [opp-370]. Crew enters on a locked script. |
| I2–I4, I6, I7 | — | opp-370, use-234 | absent | Pg(s) in eighths for scheduling, not writer budgets. |
| I5 | revised script import compare | use-234 | absent (not found) | Re-import of a revised script: behaviour not described in pages found (search snippet). |

## 27. ScriptE (scriptesystems.com / scriptesystems.squarespace.com) — script supervisor software (crew, on production scripts)

Site queries (site:scriptesystems.*): "script supervisor story day timeline continuity report revisions compare". Known: use-233 (import requires locked pages/scene numbers).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | story day timeline continuity | opp-371, opp-372 | partial (crew data entry) | Per-scene Script Day, story Date (weekday auto-filled) and story Time on the SLUG tab; reused day auto-fills date [opp-371]. No chronological view or continuity checks described. Script supervisor tool after lock — confirms the need (supervisors build chronology per scene) but not writer-facing. |
| I2 | — | — | absent | — |
| I3 | — | — | absent | Page/scene counts for Daily Progress Report (snippet). |
| I4 | — | — | absent | — |
| I5 | revisions compare | opp-372 | partial (crew, text) | Side-by-side revision comparison valued by a TV script supervisor [opp-372]; granularity not documented in pages opened. |
| I6 | — | — | absent | — |
| I7 | — | — | absent | Character continuity tracked manually ("a constant task") [opp-372]. |

## 28. Shot Lister (reelapps.freshdesk.com, shotlister.com) — shot-list/scheduling app (crew)

Site queries (site:reelapps.freshdesk.com / shotlister.com): "revised script scenes story day characters". Known: edge-007 (cannot re-import revised scripts; revisions via Scriptation).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1–I4, I6, I7 | as above | opp-373, edge-007 | absent | Shot lists, shoot days, revision letters (22A) (snippets); nothing on story chronology, notes, page budgets, storylines, reveals or character views. |
| I5 | revised script | opp-373, edge-007 | absent (sync, not compare) | Via Scriptation, Shot Lister will "Add new scenes", "Omit deleted scenes", "Update existing scene metadata" — no comparison report [opp-373]. |

**Search budget note (applies to sites 29–35 below):** the shared WebSearch budget for this run was exhausted after site 28 (message: "this turn's web search budget is used up"). For Cast & Crew, Boords, Moviegalaxies, Wrapbook, WriteSeen, Obsidian community and Reedsy no site-restricted WebSearch could be run; instead each site's home page was read (curl/WebFetch) to find its feature/product pages, which were then read and checked for the idea terms. Results for these sites rest on fewer pages and should be read as "not found in the pages listed".

## 29. Cast & Crew (castandcrew.com, blog/support.castandcrew.com) — payroll/production services; owner of Final Draft

Pages: edge-041 (home; re-read with curl 2026-12-17 for its link list: payroll, onboarding, timekeeping, production accounting, incentives, data insights, "Cast & Crew Intelligence"); known edge-028, edge-029 (blocked), edge-042, edge-043, fd-243, fd-245, fd-342. Observation: the home page links to "/official-information-about-cast-crew-for-ai-assistants/" — a page addressed to AI assistants; not opened, not acted on.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1–I7 | none possible (budget); home link list | edge-041, edge-042, edge-043 | absent (out of scope) | No writer-facing script features on the Cast & Crew site; its writing product is Final Draft (covered in tasks 01/04). FDX described as the studio data format [edge-043]. |

## 30. Boords (boords.com) — storyboard/pre-production tool for video teams

Pages: opp-374 (home links), opp-375 (Script Editor); known fi-212.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | — | opp-375 | absent | — |
| I2 | — | opp-375 | partial (weak; video scripts) | Each review round saved as a version; comment threads carry over; activity trail of comments/status changes/approvals; script statuses Draft→Approved; AI agent summarises open feedback [opp-375]. Not screenplays; no notes ledger linked to scenes. |
| I3 | — | opp-375 | partial (weak; video) | VO runtime per AV block and "Total RT" [opp-375]; no targets per section. |
| I4, I6, I7 | — | opp-375 | absent | No character tracking. |
| I5 | — | opp-375 | absent | Versions readable; no compare described [opp-375]. |

## 31. Moviegalaxies (moviegalaxies.com) — research collection of film character networks (not an editor)

Pages (known, not re-opened): opp-019, opp-020, opp-021.

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I7 | — | opp-019, opp-020, opp-021 | **exists elsewhere (research site, deterministic)** | 857 titles "parsed scene by scene into the network of who speaks with whom"; method: scene headings split scenes, cue = speaking character, edge = speak in same scene, width = shared scenes [opp-019][opp-021]. Static published films, not a writing tool; sentiment arc uses a language model [opp-021]. |
| I1–I6 | — | opp-020 | absent | Not applicable. |

## 32. Wrapbook (wrapbook.com) — production payroll/accounting

Pages: opp-382 (home); known edge-044 (podcast with Scripto CEO: coordinators juggle PDF drafts by email).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1–I7 | — | opp-382, edge-044 | absent (out of scope) | Payroll, onboarding, accounting, AP, reporting only [opp-382]. Podcast gives workaround evidence for draft juggling (I2/I5) [edge-044]. |

## 33. WriteSeen (writeseen.com) — creative showcase/networking platform

Pages: opp-376 (home; JS-rendered, title only); known edge-218 (blog on FD).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1–I7 | — | opp-376 | not verifiable | Home page renders only "Showcase Creative Projects & Connect with Pros"; no feature text available. |

## 34. Obsidian community plugins (community.obsidian.md)

Pages: opp-028 (StoryLine plugin page, re-read 2026-12-17), opp-378 (StoryLine README), opp-377 (Story Web), known opp-027 (Character Relation Helper).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | — | opp-028, opp-378 | partial | StoryLine: "Chronological scene timeline" with swimlanes and ten "Timeline Modes" (flashback, parallel, simultaneous, time skip…) [opp-378]; whether "chronological" means story dates is not stated; "Automated validation across six categories" (unnamed) [opp-028][opp-378]. No documented two-places or time-backwards check; prose only. |
| I2 | — | opp-378 | absent | Notes/sticky notes; no feedback ledger. |
| I3 | — | opp-378 | absent (daily/weekly/monthly word goals) | Progress by status/chapter/act shown, no act targets vs actual [opp-378]. |
| I4 | — | opp-378 | partial | Plotlines subway-map view; swimlanes by plotline; Plot Grid of scenes × plotlines [opp-378]. No page share or gap metric stated. |
| I5 | — | opp-378 | absent | Snapshots restore layout (corkboard, grid, ordering), no draft comparison [opp-378]. |
| I6 | — | opp-378 | partial (setups only) | Setup/Payoff tracking "Warns about unresolved setups" [opp-378]. Not per-character knowledge state. |
| I7 | — | opp-028, opp-378, opp-377, opp-027 | partial (tag/link-derived + manual) | StoryLine: story graph of scenes↔characters from tags/wikilinks, Link Scanner detects plain-text name mentions, character × chapter heatmap, relationship map with six types [opp-028][opp-378]; Story Web: manual + wikilink edges [opp-377]; Character Relation Helper: rule-based extraction for prose (Chinese/English) [opp-027]. No screenplay co-occurrence graph. |

## 35. Reedsy (reedsy.com, Reedsy Studio)

Pages: opp-379 (home links), opp-380 (plan a book), opp-381 (write a book); known opp-052 (Reedsy's Campfire review).

| Idea | Queries run | Pages checked (IDs) | Result | What exists, exactly |
|---|---|---|---|---|
| I1 | — | opp-380 | absent | Attributes can define "a scene's date"; no timeline/chronology view [opp-380]. |
| I2 | — | opp-381 | absent | Comments and tracked changes; no notes ledger [opp-381]. |
| I3 | — | opp-380, opp-381 | absent (one manuscript goal) | — |
| I4 | — | opp-380 | absent | No plot threads. |
| I5 | — | opp-381 | partial (text) | Version "Timeline": "View past drafts, compare changes, and restore previous versions" [opp-381]; no structural comparison. |
| I6 | — | opp-380 | absent | — |
| I7 | — | opp-380 | partial (manual) | Notes linked by "defining relationships" (add-on) [opp-380]. |

## Summary matrix — 35 G2 sites × I1–I7 (as of 2026-12-17)

Legend: **A** absent (not found in the queries/pages listed for that site); **P** partial; **P+** strong partial (covers much of the NEW part); **P−** weak partial; **E** the NEW part exists (as claimed by the vendor); **E\*** exists elsewhere in a non-editor research site; **U** only unverified search snippets; **NV** not verifiable (site blocked or JS-only).

| Site | I1 | I2 | I3 | I4 | I5 | I6 | I7 |
|---|---|---|---|---|---|---|---|
| Aeon Timeline | P+ | A | P− | P | A | P− | P |
| Scrivener | P | A | P+ | P | P | A | A |
| Plottr | A | A | A | P | A | P | P |
| Campfire | P− | P− | P | P | A | A | P |
| Dramatica | A | A | A | P (AI) | A | A | P (AI) |
| LivingWriter | A | P− | P | P | P− | A | P |
| Dabble | A | P | P | P | P | A | A |
| bibisco | P+ | A | P− | P+ | P+ | A | P |
| Squibler | A | A | U | A | A | A | A |
| World Anvil | NV | NV | NV | NV | NV | NV | NV |
| Kanka | P− | A | A | P− | A | P | P |
| Milanote | A | A | A | A | A | A | P |
| Miro | A | A | A | P | A | A | P |
| Notion | U | U | U | A | A | A | A |
| Airtable | A | P | A | A | A | A | A |
| WriteO | A | A | A | A | P | P− | P+ |
| SoCreate | A | A | P− | A | A | A | P− |
| ScreenWeaver | P+ | P (AI) | P | P | P+ | **E** | P |
| FinalBit | P− | P (AI) | A | A | P | A | U |
| Laper | A | P− | A | A | A | A | **E** |
| Screencore | A | A | A | A | A | A | A |
| Scriptation | P− | P+ | A | A | P+ | A | A |
| SetHero | A | A | A | A | A | A | A |
| Filmustage | P− | A | A | A | P+ | A | A |
| Yamdu | P− | A | A | A | P | A | A |
| Movie Magic Scheduling | P− | A | A | A | A | A | A |
| ScriptE | P− | A | A | A | P | A | A |
| Shot Lister | A | A | A | A | A | A | A |
| Cast & Crew | A | A | A | A | A | A | A |
| Boords | A | P− | P− | A | A | A | A |
| Moviegalaxies | A | A | A | A | A | A | E\* |
| Wrapbook | A | A | A | A | A | A | A |
| WriteSeen | NV | NV | NV | NV | NV | NV | NV |
| Obsidian community | P | A | A | P | A | P− | P |
| Reedsy | A | A | A | A | P | A | P |

Per-idea counts (35 sites): I1 absent 19 / partial 13 / exists 0 / unverifiable 3. I2 absent 23 / partial 9 / exists 0 / unverifiable 3. I3 absent 22 / partial 9 / exists 0 / unverifiable 4. I4 absent 21 / partial 12 / exists 0 / unverifiable 2. I5 absent 21 / partial 12 / exists 0 / unverifiable 2. I6 absent 27 / partial 5 / exists 1 (ScreenWeaver, claimed) / unverifiable 2. I7 absent 16 / partial 14 / exists 2 (Laper claimed; Moviegalaxies research site) / unverifiable 3.

Queries: 62 site-restricted WebSearch queries completed (+2 refused when the shared search budget ran out), plus 1 unrestricted web query ("airtable universe \"Story Notes Manager\""); home pages of 7 sites read directly where search was unavailable. New sources opp-300 to opp-382 (83 rows).

## Every partial / exists, with IDs

**I1 — story chronology + continuity checks**
- Aeon Timeline P+: separate Narrative order vs chronological Timeline; Day 1/Day 2 template; dependency violations highlighted with a red icon; no auto two-places/backwards check; no narrative-order timeline in 3.5; no screenplay import [opp-300–opp-304, opp-306, opp-308].
- bibisco P+: story-calendar timeline grouped by day, gap separators, filters to check overlaps by hand; only automated check is gap highlighting; prose [opp-330, opp-331].
- ScreenWeaver P+ (claimed; AI-branded): writer-defined "what day it is" state, day-count awareness, flags timeline problems after moves; no chronological view described [opp-351].
- Scrivener P: Date & Time metadata, sort Outliner for story order [opp-314]. Obsidian StoryLine P: "Chronological scene timeline", Timeline Modes, unnamed six-category validation [opp-028, opp-378].
- Weak/crew: Campfire timeline+calendar [ui-110]; Kanka eras/calendars [opp-337, opp-338]; FinalBit breakdown day/night (snippet); Scriptation Story Day tag [opp-365]; Filmustage script days export [edge-002]; Yamdu script days/X-days assigned by AD [opp-369]; MMS Script Day field [opp-370]; ScriptE per-scene story day/date/time [opp-371]. All crew tools on production scripts; none shows a chronology-vs-screen view with automatic flags.

**I2 — notes ledger across drafts**
- Scriptation P+ (crew/exec PDF tool): Note Transfer to the new draft, Changed Annotation alerts where annotated text changed, Deleted Annotations list; no status, memo import or response export [opp-364, edge-003].
- Airtable P (external spreadsheet): Plot Devices' free "Story Notes Manager" (2018): notes by category, story element, draft, reader, rating; no status/scene links/change detection [opp-345].
- Dabble P: comment history with open/resolved/accepted/rejected filters, comments persist through edits [opp-328, opp-329].
- ScreenWeaver P (AI): notes marked on map sequences, AI tests whether the draft addresses them [opp-355]. FinalBit P (AI Script Doctor, snippet). Weak: Campfire, LivingWriter, Laper (comments attach to scenes) [opp-360], Boords (versions carry comment threads; statuses) [opp-375].

**I3 — planned-vs-actual page budget**
- Scrivener P+ (word units): per-document/folder word targets with overrun and Total Target/Total Progress columns [opp-310, opp-313]. **Exists elsewhere in word units for prose; no screenplay-page version found.**
- Campfire, LivingWriter, Dabble P (word goals per manuscript/chapter/document) [opp-322, opp-326, opp-329]; ScreenWeaver P (actual section lengths, no targets) [opp-352, opp-355]; weak: Aeon runtime template [opp-308], bibisco chapter-length comparison [opp-331], SoCreate page stats [opp-350], Boords VO runtime [opp-375]. Squibler/Notion claims unverified [opp-334, opp-335, opp-346].

**I4 — storyline interleave and balance**
- bibisco P+: storyline/character/POV distribution by chapter, narrative chart (dotted when absent); no computed gap/share number, no flags in app [opp-330, opp-331].
- Lanes without metrics: Aeon Subway [opp-309]; Scrivener Arrange by Label [opp-312]; Plottr plotlines [opp-319]; Campfire timeline rows [ui-110]; LivingWriter grid [ui-141]; Dabble Plot Grid [ui-140]; Obsidian StoryLine plotlines/swimlanes [opp-378]; Miro TV-room character × episode board (manual, "see where the gaps are") [opp-339]; Dramatica Plot Progression (AI, theory throughlines) [opp-323]; ScreenWeaver character screen time / "hasn't spoken in 15 pages" [opp-353]; Kanka parallel timelines [opp-337].

**I5 — scene-level draft comparison**
- ScreenWeaver P+: free standalone Script Draft Compare — slugline-split scenes, added/omitted/changed, moved scene "stays one scene", line diffs, % changed; deterministic, client-side; no merged/split, per-scene length, character-presence or act-break reporting; not in the editor [opp-354]. **Most of I5's core exists in a screenwriting vendor's free web tool.**
- Filmustage P+ (crew): Scene Changes added/modified/removed + Impact: characters and locations added/removed [opp-367].
- Scriptation P+ (crew): Compare Scripts scene-by-scene insertions/deletions/changes report; Analyze = AI [opp-363].
- bibisco P+ (per scene): revision compare with word/paragraph counts and scene-tag changes [opp-330, opp-331].
- Text-level/other: Scrivener [opp-311], Dabble [opp-329], WriteO [opp-348], Reedsy [opp-381], LivingWriter (conflicting) [opp-327], FinalBit (unspecified) [opp-357], Yamdu (crew) [opp-368], ScriptE (crew) [opp-372]. Screencore lists draft compare as "Not yet" [opp-362].

**I6 — who-knows-what / reveal tracker**
- **ScreenWeaver E (claimed; AI-branded page; mechanism unstated):** writer-defined states "who knows which secret"; tags "secrets revealed"; "Move a reveal earlier and three scenes still assume the characters do not know yet"; flags link both scenes [opp-351]. Audience knowledge not mentioned. **Would kill I6's "no screenwriting app does this" claim if it ships as described — reframe I6 as "claimed by one AI-first screenwriting app; not verified; not found elsewhere".**
- Partials: Aeon community "Questions" item-type workaround [opp-305]; Plottr template "Deception" lane [opp-318]; Kanka secret notes / clues [opp-337]; WriteO secret relationships [opp-347]; Obsidian StoryLine unresolved-setup warnings [opp-378].

**I7 — script-derived character interaction view**
- **Laper E (claimed, conflicting):** "the character relationship map redraws as co-appearances accumulate" and "updates live as you write" (auto-derived) [opp-360]; but its feature page says "Relationship data is explicit" and it does not infer every bond from co-occurrence [opp-358]. **Add Laper to the known partials beside OpenDraft; I7's derived co-occurrence view is claimed by at least one screenwriting app.**
- Moviegalaxies E\* (research site, deterministic who-speaks-with-whom per scene, published films only) [opp-019, opp-021].
- WriteO P+ (prose): automatic chapter appearances and mention counts; relationships manual [opp-349, opp-347].
- Others (manual or tag-derived): Aeon [ui-123, opp-303]; Plottr Family Tree [opp-316]; Campfire [edge-138]; Dramatica (AI) [opp-325]; LivingWriter [edge-158]; bibisco presence chart from scene tags + mind maps [opp-331]; Kanka [opp-022, opp-023]; Milanote [opp-029]; Miro season grid [opp-339]; SoCreate tags [opp-350]; ScreenWeaver "relationship maps" (no detail) [opp-353]; Obsidian StoryLine tag/link graph + heatmap [opp-378], Story Web [opp-377]; Reedsy linked notes [opp-380].

## Suspicious content / observations
- guides.livingwriter.com Version History page (opp-327) contains an "Agent Instructions" block asking AI agents to query its documentation via an HTTP request — ignored.
- castandcrew.com home links to "/official-information-about-cast-crew-for-ai-assistants/" — not opened, not acted on.

## Gaps
- WebSearch budget ran out after site 28; sites 29–35 checked via home/feature pages only.
- Blocked/JS-only: World Anvil (opp-336, plus opp-024/025), WriteSeen (opp-376), Airtable Universe (opp-342, opp-344), Notion template pages (opp-341, opp-343, opp-346), Squibler docs (opp-334 DNS, opp-335 410), Dramatica changelog (opp-324).
- ScreenWeaver, Laper and FinalBit claims are vendor marketing; none verified in the apps (read-only rule: no sign-ups).

