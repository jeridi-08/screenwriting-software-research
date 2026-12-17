# Slice T — Character-relationship graph: existence, craft, derivability, demand, counter-evidence (task 06)

Access date for new sources: 2026-12-17. New IDs opp-001 onward; rows in `research/notes/task06/sources_T.csv`. Already-logged sources are cited by their existing IDs (ui-, edge-, use-, fd-, fi-). Reddit not accessed (inaccessible by instruction).
Legend: MANUAL = writer draws/enters edges; DERIVED = computed from the script text, updates on rewrite; HYBRID = derived scope/filter + manual edges.

## Existence (tool × manual/derived × screenwriting?)

### Already established by tasks 04–05 (re-cited, not re-logged)
- **Story Architect (Starc) "Characters relations editor"** (PRO): characters as nodes on a hand-arranged field, Alt-drag to connect, per-side viewpoint/"main emotion", line type/colour, focus mode, group frames, export image — MANUAL, no link to script scenes [edge-131][edge-129]. Separate DERIVED read-only reports incl. **Characters Activity** ("which characters appear at which moment in a scene") [ui-139].
- **Scrite relationship graph** (Notebook, v0.5.0 beta 2020): MANUAL free-text relationships, force-directed layout; Story / Character / **Scene** tabs — scene tab shows relationships only among characters present in the scene (HYBRID: derived scope, manual edges) [ui-120]. From v0.7 beta (2021-07-24) the graphs sit in their own "Relationship Graphs" tab, captured "exactly the same way" as before [opp-030].
- **Final Draft**: no relationship graph; Navigator marketed as showing "how often different characters interact" but manual documents only presence columns/counts [fd-034][fd-101]; KB workaround tags characters ENEMY/FRIEND/NEUTRAL "to see … relationships by scene" [fd-145]; FD webinar calls the Beat Board a "relationship web" [fd-039]. **Fade In**: none [fi-011][fi-101].
- **Campfire** Relationships module ("relationship web", family trees) — creation method not on T1 pages [ui-111][edge-138]. Only third-party AI-labelled StudyRaid pages describe drawing lines manually (not logged, not citable).
- **Aeon Timeline**: Mindmap of custom character↔character relationships, Relationship grid (events × characters), Subway view — all MANUAL links [ui-123].
- **WriterDuet** Mind Map: generic, untyped card links [ui-106]; **Character Scenes Filter** (Any/All) = derived co-occurrence *query*, text output [ui-134].
- **Save the Cat! Story Suite** "Character and Relationship Trackers": form not described on product page [ui-132][edge-140]; the 2026 getting-started page only says users add "Characters. Locations. Relationships. Notes." and track "how everything connects" — entry method and visual still undocumented [opp-026].
- **OpenDraft** analysis shows "which characters share scenes" (format not described) [edge-156]; **LivingWriter** element "Relations List" (list, not graph) [edge-158]; **Trelby** dialogue chart pages × characters (DERIVED, static PDF) [ui-137]; **Highland/Starc** Bechdel-style derived pairwise counts (gender only) [ui-112][ui-139]; **Dramatica** Relationship throughline is theory, not a graph [ui-138].

### New this slice
- **Kanka** (worldbuilding/RPG): relations created MANUALLY; "View web" shows the whole world's relations; edit a relation by clicking its line; export PNG/PDF [opp-022]. Its "living web" guide combines explicit labelled Relations with **@mentions that accumulate automatically**, and recommends a quarterly check for **orphan entries (no connections)** — i.e. a HYBRID graph where markup mentions are derived [opp-023] (2026-04-10; GM audience).
- **World Anvil**: family-tree and diplomacy-web pages blocked (Cloudflare 403) [opp-024][opp-025]; search snippets say family trees are parent-based and character "relationship webs" were only planned — UNVERIFIED.
- **Obsidian plugins (prose):**
  - **StoryLine** (~65k downloads, v1.11.21): story graph of scenes ↔ characters/locations/props derived from `#tags`, `[[wikilinks]]` and a Link Scanner that detects **plain-text name mentions** in scene text (DERIVED presence links); separate force-directed relationship map with six colour-coded types (entry method not stated) [opp-028].
  - **Character Relation Helper** (v1.6.5, 61 downloads, Chinese UI): "Reader extraction is rule-based and runs locally" — name detection plus a lexicon of 218 Chinese / 11 English relationship terms → editable Canvas graph with labelled edges; no pronoun resolution [opp-027]. **This is the only tool found that derives relationship *type* deterministically**, and it works on prose, not screenplays.
- **Milanote** "Character Relationship Map" template: free canvas for novels, movies, TV, plays; MANUAL lines (solid = positive, red = conflict), labels, adaptable into a family tree or a timeline of changing relationships [opp-029].
- **WriteO** (free novel app): "Every relationship you define inside a character profile appears instantly on the map" — MANUAL profile data auto-drawn, not derived from manuscript text [opp-057]. **bibisco** home page lists characters, storylines, scenes, psychology interview, life events but no relationship graph (absence on the one page checked; third-party claim of a network view not verified) [opp-058]. **HartChart** (James V. Hart story-mapping app, 2016) can import a script, but no character or relationship view is described; current availability unconfirmed [opp-055].
- **Airtable** community "Screenwriting story planner" base (characters, world, beat sheet) [opp-043]; **Plottr** community "Character Relationships" template exists by title but the page was blocked (526) [opp-046] — Plottr itself has no relationship graph on its features page [edge-135].
- **Writers' general-purpose substitutes named in demand threads:** Scapple (L&L's own answer to relationship-map requests) [opp-031][opp-033][opp-035][opp-006][opp-009]; MindMeister [opp-006][opp-010]; Tinderbox [opp-006]; Realm Works, Archivos (RPG/worldbuilding storywebs) [opp-006][opp-010][opp-011]; MacFamilyTree genealogy app [opp-005]; wikis (MediaWiki, TiddlyWiki) [opp-008][opp-012]; Excel/Sheets [opp-005][opp-008][opp-009][opp-012]; Lucidchart [opp-008].

### Net existence verdict
- MANUAL relationship graphs are common and cheap to copy: Starc, Scrite (screenwriting), Campfire, Kanka, Aeon, Milanote, Scapple, mind-mappers (prose/worldbuilding/general) [edge-131][ui-120][ui-111][opp-022][ui-123][opp-029][opp-031].
- DERIVED character–scene presence exists in fragments: Trelby (static dialogue chart), Starc Characters Activity, WriterDuet All-filter, OpenDraft "share scenes", Obsidian StoryLine (prose) [ui-137][ui-139][ui-134][edge-156][opp-028].
- **A screenplay editor that draws a live graph whose edges are derived from the script (shared scenes / dialogue exchanges) was not found** in any page checked in tasks 04–06 (IDs above); it exists only as research/data projects (Moviegalaxies, academic parsers) [opp-021][opp-015]. Derived relationship *type* exists only in one 61-download Chinese prose plugin [opp-027].

## Craft basis

- **Truby's "character web"** is a relational way of thinking, not a diagram: "think of all your characters as part of a web, in which each helps define the others"; a character "is often defined by who he is not". Film examples (Knocked Up, Bourne, Little Miss Sunshine), addressed to the reader's "script". The article does not recommend drawing a map [opp-002] (2020-11-24).
- **Relationship Chart as a grid (Art Holcomb, screenwriter/comics writer, 2013):** character × character matrix; each cell = how A sees B (asymmetric), labelled + (complementary), − (adversarial), = (neither); a pre-writing tool to find conflict, subplots and twists [opp-044]. Note: a *matrix*, not a node-link diagram — and asymmetric/valenced, which a derived graph cannot fill in.
- **Sitcom/ensemble craft:** British Comedy Guide's "Spinning a character web" (2024) draws the web literally — protagonist in the centre, others arranged around — for writers struggling with character relationships [opp-038]. Final Draft's own blog (2026) tells TV-ensemble writers to "Chart the relationships between characters — friendships, rivalries, romances, mentorships" but names no tool [opp-037].
- **StudioBinder (2026):** relationship, arc and ensemble maps; maps expose missing roles (antagonist but no foil; goal but no mentor) and track "who knows what"; made while outlining a feature, by showrunners in rooms, and by script analysts after reading [opp-041] (vendor blog).
- **Writers' rooms:** ISA lists a "Character Arcs" whiteboard that tracks main relationships and the critical incidents that change them [ui-233]; storyline/"movie narrative" charts are a visual precedent [ui-237][ui-238].
- **Soap/continuing drama:** only search snippets (relationship grids, family trees for decades-long continuity); the GL Coverage soap article 404'd [opp-042]. No primary storyliner source found — gap.
- **Inference:** mapping relationships is an established *craft idea* for screenwriters (Truby, Holcomb, FD blog, BCG, StudioBinder, room boards), but the sources present it as a pre-writing / development exercise done once on paper, whiteboard or grid; none describes it as a recurring drafting task. The *tool* demand (threads below) comes overwhelmingly from novelists and worldbuilders with large casts.

## Derivability (non-AI) and what it reveals

- **The field exists and is mature:** a 2019 ACM Computing Surveys survey defines character networks as graphs where "vertices represent characters and edges correspond to interactions", extracted from novels, plays, movies and TV series, used for summarization, classification and role detection [opp-001].
- **Screenplays are the easiest medium to parse deterministically.** A Stanford project parsed 580 movie scripts and 173 plays with regular expressions plus a blacklist of non-verbal commands, because scripts' "structured format is well suited for systematically detecting interactions" [opp-015].
  - Four edge definitions tried: (1) number of shared scenes (Weng et al.'s RoleNet method); (2) shared scenes weighted by lines spoken; (3) "Closeness": interaction only when two characters speak nearby lines in a scene, weight falling with distance; (4) words exchanged [opp-015].
  - Known failure: long scenes gave "falsely high interaction scores" between characters in different parts of the same scene — why the Closeness rule was introduced [opp-015].
  - Measures and what they mean in story terms: single-character centrality (how much the work focuses on one character), single-relationship centrality (focus on one relationship), top-character weight variance (ensemble vs few leads), clustering (groups), edge percentage/relationship-strength stats as proxies for "number of storylines", betweenness [opp-015].
  - Findings: plays have one clear-cut lead with supporting characters interacting mainly with him (Hamlet); movies tend to have several main characters; horror tends to one simple storyline; romance and comedy networks are too similar to separate (a "dynamic duo" looks like love interests) [opp-015]. Their hope: scriptwriters could use the insights "to increase the breadth and diversity of character interactions" [opp-015].
- **Academic screenplay parsing for networks:** Agarwal et al., "Parsing Screenplays for Extracting Social Networks from Movies" (CLFL 2014) [opp-014] — page gave bibliographic record only; search summary (not verified in full text) says the parser was an SVM, i.e. ML, used because real-world screenplay text is messy.
- **Moviegalaxies** (Kaminski, Schober, Zastupailo; since 2012): 847 movies + 10 series "parsed scene by scene into the network of who speaks with whom" [opp-019][opp-020].
  - Method is fully deterministic and screenplay-native: scene headings (INT./EXT.) split scenes; a name counts as a character when it sits in the cue position and is followed by dialogue; two characters are connected when they speak in the same scene; line width grows with shared scenes [opp-021].
  - Per-character measures shown: scenes, degree ("how many other characters they meet"), betweenness ("whether they connect otherwise separate groups"), closeness, eigenvector/PageRank, triangles, eccentricity; community colours group characters who often share scenes [opp-021].
  - Explicit limit: community colours "do not show friendship, moral alignment or importance to the plot" [opp-021] — i.e. a derived graph shows *contact*, not relationship *type* or valence.
  - QA cut-offs reject titles with <4 speaking characters, <25 scenes, >12 connections per scene, or average scene >5,000 characters (missed scene breaks) [opp-021] — evidence that parsing is robust enough for 857 titles but needs guards.
  - Its "dynamic sentiment" arc is produced by a language model [opp-021] — the one AI part; not needed for the graph.
- **Scale of derived networks in research:** 15,540 movie social networks built from subtitles + IMDb showed a steady rise in the centrality of female characters and supported a proposed Bechdel-test alternative [opp-017] — the "who is central / who talks to whom" signal is the kind of balance check writers and studios discuss.
- **Structural regularities:** ~800 Moviegalaxies film networks plus three novels are small, skewed-degree, community-structured graphs with many repeated edges [opp-049] — i.e. a handful of leads + clusters = storylines, which a writer-facing view can show without heavy maths.
- **TV-specific limit:** cumulative or time-slice networks fit TV series badly because "scenes shown onscreen alternatively focus on parallel storylines" and break chronology; Bost et al.'s Narrative Smoothing follows each relationship along the plot instead (Breaking Bad, Game of Thrones, House of Cards) [opp-047]. Implication: for TV, a derived graph must be per-episode / per-storyline and time-scrubbable, not one cumulative hairball.
- **Practitioner proof that it is cheap:** a 2014 hobbyist blog builds a character graph from a Fountain file in a few Python functions (vertices = speaking characters; edge = both speak in the same scene; scene number as label), demoed on John August's *Big Fish* [opp-054]; a small GitHub toolkit does the same over 961 IMSDb scripts with networkx centrality [opp-056]. Weng et al.'s RoleNet co-occurrence approach is the classic baseline [opp-015].
- **What a derived graph reveals that writers care about (mapped to craft sources):**
  - *Lead dominance / ensemble balance* — single-character centrality, top-character weight variance [opp-015]; matches Script Mag's "lead on ~90 of 105 pages" check and the observation that writers "almost always overestimate" presence [opp-048], FD's advice to compare protagonist vs supporting scene/dialogue counts in Navigator [opp-061], and Creative Screenwriting's screen-time grid that "will reveal disparities" [opp-060].
  - *Pairing variety* — edge weights / triangles show which duos dominate; Creative Screenwriting advises rotating pairings and using trios/groups rather than fixed duos [opp-060][opp-021].
  - *Isolated or orphan characters* — degree 0/1 nodes; Kanka's GM guide prescribes a periodic orphan check [opp-023]; Moviegalaxies shows degree per character [opp-021].
  - *Storylines / communities* — community detection groups characters who share scenes [opp-021]; clustering/number-of-storylines measures [opp-015].
  - *Change over acts/episodes* — needs time-sliced or smoothed networks [opp-047]; storyline charts are the visual precedent [ui-237][ui-238].
- **What a derived graph misses:**
  - Relationship *type and valence* (friend/enemy, asymmetric views): Moviegalaxies' colours "do not show friendship, moral alignment or importance" [opp-021]; Holcomb's chart needs per-direction human judgement [opp-044]; automatic polarity inference is ML structured prediction on plot summaries [opp-062] → out of scope for non-AI; must be writer-entered (as OpenDraft/Starc/Scrite do manually [opp-059][edge-131][ui-120]).
  - Off-screen relationships and characters who are discussed but absent (mentions are a different signal; Kanka uses @mentions [opp-023], StoryLine plain-text name scanning [opp-028]).
  - Silent presence: cue-based parsing counts only speakers [opp-021]; OpenDraft adds "present without speaking" via Scene Details and "Referred in Script" names from action lines [opp-059]; Trelby's chart is dialogue-only [ui-137].
  - Long scenes and party scenes inflate co-occurrence [opp-015]; Moviegalaxies rejects titles with >12 connections per scene [opp-021] → use dialogue-adjacency ("Closeness") weighting as an option [opp-015].

## Demand evidence (thread list with year, poster type, counts)

Writers Stack Exchange, searched via the public SE API on 2026-12-17 with queries "relationship map", "character relationships software", "relationship chart", "character web", "mind map characters", "screenplay characters track", "screenwriting software characters", "ensemble cast track", "who knows what", "character screen time". **No screenwriter-authored question about relationship mapping found**; all hits below are prose/novel/web-novel writers.

| # | Thread | Year | Poster | Ask | Workaround named | ID |
|---|---|---|---|---|---|---|
| 1 | Software for developing and organizing characters (53k views) | 2013 | novelist | unlimited typed relations ("married to, boss of") alongside Scrivener/Aeon | spreadsheet (asker's final choice); genealogy app (answer 2018) | [opp-005] |
| 2 | Database for Characters? | 2015 | fiction (Hogwarts-style world) | connect characters with a described link | Google Sheets — "hard to keep track of the web"; wikis | [opp-012] |
| 3 | Character Relationship Mapping Software (24k views) | 2016 | prose, many characters | visual map **with filter/selective view**; mind maps get "buried under all the connective lines" | WriteItNow (rejected), MindMeister colour-coded lines, Scapple, Realm Works | [opp-006] |
| 4 | Searching for character relation map software | 2017 | fiction worldbuilder | nodes + relations + query + visual output | TiddlyWiki; asker began coding own tool | [opp-007] |
| 5 | organising complex networks | 2018 | mystery novelist, ~300-person town | who-knows-whom network | Excel tags + filters, A3 paper, MediaWiki ("almost impossible to lay out in a mindmap") | [opp-008] |
| 6 | Creating and keeping track of characters | 2019 | historical novelist | family units / genealogy | Excel; Scapple map with lines for "related to/interact with" | [opp-009] |
| 7 | What techniques authors use to keep track of their cast? | 2019 | web-novel reader/writer | large casts | MindMeister (red = family, blue = friendship), OneNote "mastermind map", Archivos | [opp-010] |
| 8 | Does IDE-like writers' software exist? | 2019 | novelist/programmer | fact lookup, explicitly *not* maps | — | [opp-011] |
| 9 | Software to track multiple protagonists, bios, and timelines | 2021 | novelist, 5 POVs | timeline + bios; relationship "advice" (AI-like) | several tools | [opp-013] |

Writers SE subtotal: **7 distinct threads asking for relationship mapping/linking (2013–2019), 0 from screenwriters**; workarounds = spreadsheet (4), mind-map/diagram apps (4), wiki (3), paper (2), genealogy app (1).

**Literature & Latte forum** (searched via `search.json` for "relationship map", "character map", "relationships between characters", "character web"; threads read via `/t/<id>.json`):

| # | Thread | Year | Poster | Ask | Vendor/peer answer | ID |
|---|---|---|---|---|---|---|
| 10 | Status line, character relationships mapping | 2014 | prose | chart of relationships for a large cast (+ continuity status line) | none | [opp-032] |
| 11 | 3D Character Dialogue Mapping (6,771 views) | 2017 | writer of "fledgling scripts" | **derived** map of "who is talking to who" in their scripts, after a USC/NYT screenplay-network study | jokes; "stick to my … notebook, pencils" | [opp-034] |
| 12 | Visual character relationship | 2019 | dyslexic "character writer" (prose) | relationship visual *inside* Scrivener; outside tools derail focus | keywords per character; Scapple | [opp-033] |
| 13 | Corkboard Relations | 2022 | prose | draw relations between cards; wants map ⇄ binder sync | staff: Scapple, but "no connection between notes in a Scapple document and items in Scrivener's Binder" | [opp-035] |
| 14 | Visually Characters Relationship Map | 2022 | prose | visual relationship map | staff: Scapple "does pretty much exactly" this | [opp-031] |
| (prior) | World building and character building tools | 2020 | ex-StoryMill novelist | character/location maps auto-updated from manuscript mentions | — | [use-158] |

**Stage 32 / GitHub / other:**

| # | Thread | Year | Poster | Signal | ID |
|---|---|---|---|---|---|
| 15 | Stage 32 "Tracking Multiple Plot Lines" | ~2023 ("3 years ago") | **screenwriter** OP | OP shares own relationship + event diagrams; others: Excel strands/characters × scenes, Milanote, cards colour-coded by character; one calls diagrams "too micromanaged" | [opp-045] |
| 16 | Starc #207 "Mindmap: circular connections, groups" | 2023 | Starc user (type unknown) | overlapping groups (main characters × factions) to "move away from paper notes"; comment wants nodes linked to character sheets | [opp-040] |
| 17 | Scrite #186 "Export character relationship graph to PDF" | 2020 | likely maintainer QA item (tracker-style title, empty body) | 0 comments / 0 reactions | [opp-039] |
| (prior) | Beat #40 Character mapping report based on appearances | 2021 | Beat (screenwriting) user | presence map (appear/"disappear"), not relationships | [use-137] |
| (prior) | Story Planner app reviews ×3 | — | novel-planner users | relationship kind, friends/enemies list, family tree | [use-048-r002][use-047-r007][use-048-r007] |

GitHub search (gh api, 2026-12-17) of teriflix/scrite, story-apps/starc, lmparppei/Beat, trelby/trelby for "relationship", "relations", "graph", "character map": only #186, #207 (and known Beat #40) relevant. Absolute Write, Done Deal Pro: no threads surfaced via web search (queries: "absolutewrite.com forum character relationship chart software map", "donedealpro forum character map relationships screenplay ensemble track characters software"); not fetched. Writing Codidact blocked (403) [opp-003][opp-004].

**Totals (relationship-map asks, non-Reddit, distinct threads):** 7 Writers SE + 5 L&L (incl. 1 derived ask) + 1 Stage 32 + 1 Starc GitHub = **14 threads across 2013–2023**; Scrite #186 excluded (no user signal). **Screenwriter-identified posters: 2** (Stage 32 OP [opp-045]; "fledgling scripts" [opp-034]); everyone else is a novelist, web-novelist or worldbuilder. Only **1** thread asks for a script-*derived* "who talks to whom" map [opp-034] (plus 1 novelist asking for auto-updating maps [use-158]).

**Presence/balance evidence from screenwriters (a different need the derived graph would serve):** John August's character × scene spreadsheet (2011) [use-237]; letter codes on cards "to spot who's missing" [ui-236]; Excel rows coloured by lead character to see neglect [ui-245]; Beat #40 appear/disappear map (2021) [use-137]; Script Mag presence rule (2014) [opp-048]; Stage 32 cards colour-coded by character (~2023) [opp-045]; FD blog Navigator counts (2025) [opp-061]; Creative Screenwriting screen-time grid and pairing rotation (2025) [opp-060]. → **8 independent screenwriter-side sources, 2011–2025.**

## Counter-evidence

- Top-voted answer on a relation-map request (2019): drawing relations "on paper" in pencil has "no limitations"; hunting for the perfect tool is procrastination [opp-007].
- A novelist-programmer: many writers want "an advanced map of characters", but "I'm comfortable with having the map in my head"; what he needs is fact lookup [opp-011].
- "Keep the tool as simple as you can … additional softwares always end up adding layers of complexity" (answer, 2018) [opp-008].
- The 2013 asker, after testing tools, concluded "a spreadsheet works best for me" [opp-005].
- Diagram scaling failure: big casts bury maps under lines [opp-006]; multi-affiliation characters made a mind map "almost impossible" [opp-008]. A graph must filter/focus to be usable.
- When a writer asked Scrivener to map "who is talking to who" in scripts, peers answered with jokes and "I'll stick to my … notebook, pencils and eraser" [opp-034].
- A screenwriter's relationship/event diagrams were called "too micromanaged" for a large story by another Stage 32 writer; one writer tracks nothing at all [opp-045].
- **Screenwriters push back on pre-writing character apparatus generally:** Script Reader Pro warns bios lead into a "wormhole of backstory" and recommends one sentence per character [opp-050]; on a British Comedy Guide thread ~4 of ~11 posters (some pilot/screen writers) called bios a waste or "just prevarication", noting characters change as the story develops so early documents go stale [opp-051]. (Bios ≠ maps, but the same "busywork that drifts" objection applies to a manual relationship map.)
- **Manual tools are fiddly and of variable value:** Campfire's reviewers needed "a YouTube tutorial" to set up connections and could not mark a couple (arrows only) [opp-052]; another called it "a fun little toy" whose value "will vary widely" [opp-053].
- **Drift is the recurring complaint about manual maps:** Scapple ⇄ Scrivener has no link between notes and binder items, so deletions/additions don't propagate [opp-035]; StoryMill refugee wanted maps that update from the manuscript [use-158].
- **Novelist vs screenwriter:** relationship-map tool requests are ~12 of 14 novelist/worldbuilder threads (table above); the craft sources aimed at screenwriters treat the web as a thinking exercise (Truby: no diagram) [opp-002] or a one-off grid [opp-044]. Inference: feature-film casts are smaller and a lead must be on ~90 of 105 pages [opp-048], so the relationship web is easier to hold in the head than in a 300-character mystery town [opp-008] or an epic fantasy [opp-006].
- **No usage/abandonment data** for Starc, Scrite, OpenDraft or Campfire relationship features was found (searched Campfire reviews; app docs carry no usage numbers). Scrite's only relationship-graph issue has 0 comments/reactions [opp-039] — weak, indirect signal of low engagement.

## Workflow moments

| Job | Who / when | Current artefact (what it would replace) | Frequency | Which graph helps | IDs |
|---|---|---|---|---|---|
| Breaking story / development | writer alone, before pages | Truby web (mental), Holcomb grid, BCG web diagram, Milanote/Scapple map | once per project, revisited rarely | MANUAL typed graph (asymmetric, valenced) | [opp-002][opp-044][opp-038][opp-029][opp-031] |
| TV room / series bible | showrunner + room, season planning | "Character Arcs" whiteboard of main relationships and changing incidents; bible relationship charts | per season, updated per episode break | MANUAL typed edges **anchored to episodes/scenes** where they change | [ui-233][opp-037][opp-041] |
| Ensemble balance & pairing variety | writer, outline and each draft | screen-time grid, character × scene spreadsheet, cards colour-coded by character | every draft / notes round | DERIVED pair matrix + presence timeline | [opp-060][use-237][ui-245][opp-045] |
| Protagonist / character presence check | writer after a draft; reader in coverage | page counting, Navigator columns, card letter codes | every draft | DERIVED presence (gaps, first/last appearance) | [opp-048][opp-061][ui-236][use-137] |
| Rewrite after notes (moving/cutting scenes) | writer | re-outline by hand to see ripple effects | per notes round | DERIVED view that re-computes on change (manual maps drift) | [ui-246][opp-035] |
| Script analysis / coverage | analyst after reading | relationship map drawn after reading | per script read | DERIVED graph as a quick read-out | [opp-041] |
| Continuing drama continuity | storyliners | family trees / relationship grids (unverified) | weekly in soaps (unverified) | MANUAL typed + DERIVED co-presence per episode | [opp-042] (dead), gap |

Inference: the moments that recur every draft (balance, presence, rewrite ripple) are served by DERIVED data; the moments that need relationship *types* (development, TV bible) are one-off or per-season and are already served by whiteboards, grids and manual graphs in Starc/Scrite/OpenDraft.

## Draft rubric scores (1–5 per skill rubric dimension, with reasoning and IDs)

Scored separately because the evidence splits cleanly: (A) a **manual character-relationship graph** (what Starc, Scrite, OpenDraft, Campfire already ship); (B) a **script-derived interaction graph** (shared scenes / dialogue adjacency) bundled with a presence timeline, with optional writer-entered relationship types layered on top.

| Dimension | A: manual relationship graph | B: derived interaction + presence view |
|---|---|---|
| Frequency of need | **2** — development/bible task done once per project or season [opp-002][opp-044][ui-233] | **3** — every draft/notes pass for balance and presence checks [opp-048][opp-061][opp-060]; not daily |
| Pain severity | **2** — no draft errors reported; only big-cast diagram clutter (novelists) [opp-006][opp-008] | **3** — writers "almost always overestimate" presence [opp-048]; ensemble "disparities" [opp-060]; absent characters sag Act II (coverage notes, search snippet only — unverified) |
| Workaround cost | **2** — pencil graph redrawn in minutes [opp-007]; free templates [opp-029] | **3** — hand-built character × scene spreadsheets/card codes that must be redone after every rewrite [use-237][ui-236][ui-245]; manual maps drift [opp-035] |
| Evidence strength | **2** — 14 threads 2013–2023 but only 2 screenwriter-identified; mostly novelists/worldbuilders (tables above) | **3** — 8 screenwriter-side sources 2011–2025 for presence/balance, but only 1 explicit ask for a derived "who talks to whom" map [opp-034] |
| Novelty | **1** — exists in 3 screenwriting editors (Starc, Scrite, OpenDraft) and many prose tools [edge-131][ui-120][opp-059][ui-111][opp-022] | **4** — derived fragments exist (Trelby static chart, Starc Characters Activity, OpenDraft presence matrix, WriterDuet All-filter, FD Navigator counts) [ui-137][ui-139][opp-059][ui-134][opp-061]; a live script-derived interaction graph in a screenplay editor not found; exists in research/data sites [opp-021][opp-015] |
| Fit with screenwriting conventions | **3** — craft concept fits (Truby, rooms) but sits outside the script and drifts [opp-002][ui-233][opp-035] | **5** — computed from scene headings + character cues, the format's own structure [opp-021][opp-054] |
| Build feasibility (non-AI) | **5** — simple node-link editor; competitors ship it | **4** — deterministic parse is ~a page of code [opp-054][opp-021]; caveats: long scenes inflate edges [opp-015], silent presence needs action-line names [opp-059], TV needs per-episode/storyline slicing [opp-047], types/valence need writer input (ML otherwise) [opp-062] |
| **Total /35** | **17** | **25** |

**Massive-workflow-impact test** (needs high frequency + severity + workaround cost together): A = 2/2/2, B = 3/3/3. **Neither reaches the bar on current evidence.** Say so plainly in the deliverable.

**Draft verdict:** *Build as part of something else.* Do not build a standalone manual relationship graph as a headline feature (no novelty, low screenwriter demand). Do build a **script-derived Characters view** — presence timeline (scene/page × character, speaking and non-speaking), pair/co-scene matrix, and an optional force-directed graph whose edges come from shared scenes or dialogue adjacency, filterable by act/episode/storyline — and let writers **optionally label edges** (type, direction, valence) and pin a label to the scene where a relationship changes. Its value is that it stays in sync with rewrites, which no manual map does [opp-035][use-158]; the label layer covers the TV-bible use [ui-233][opp-037]. Market it as an ensemble/presence check, not as a "relationship web".

## Gaps
- Campfire, Save the Cat! relationship tracker mechanics: no T1 doc found (Campfire marketing + two reviews only [opp-052][opp-053]; StC getting-started page silent [opp-026]).
- World Anvil (403) [opp-024][opp-025], Writing Codidact (403) [opp-003][opp-004], USC SAIL (TLS) [opp-036], DH abstracts (403) [opp-016], Plottr community template (526) [opp-046], GL Coverage soap article (404) [opp-042].
- No primary soap/continuing-drama storyliner source on relationship charts.
- No usage or abandonment metrics for any relationship-graph feature.
- Absolute Write, Done Deal Pro, NaNoWriMo forums: nothing surfaced by web search; not browsed directly.
- Reddit not accessed (by instruction); r/Screenwriting demand for relationship graphs therefore unmeasured.
- Agarwal et al. 2014 abstract not on the ACL page [opp-014]; the claim that its parser is ML-based is from a search summary only — UNVERIFIED.

## Suspicious content
- None found. (Graphy answers on Writers SE are vendor self-promotion, noted in [opp-006][opp-007]; not instructions.)

## For tasks 4–6
- **Novelty-check input (for 06-novelty.md):** manual relationship graphs exist in screenwriting editors Starc [edge-131], Scrite [ui-120][opp-030] and OpenDraft v2.19.0 (typed, bidirectional, with dynamic Stable/Tense/Complex) [opp-059]; derived presence exists as OpenDraft's scenes × characters "Character Arcs" matrix and per-character Scenes tab [opp-059], Trelby [ui-137], Starc Characters Activity [ui-139], FD Navigator counts [opp-061], WriterDuet All-filter [ui-134]. A live script-derived interaction graph (edges from shared scenes/dialogue) was not found in any screenplay editor checked; it exists in research/data projects [opp-021][opp-015][opp-054] and, for prose, Obsidian StoryLine (scene↔character links from tags/name mentions) [opp-028] and Character Relation Helper (rule-based relationship-type lexicon, 61 downloads) [opp-027]. Phrase customapp claims as "not found in a screenplay editor in N sources checked as of 2026-12-17".
- **Vendor positioning:** Final Draft's own blog tells TV writers to "Chart the relationships" [opp-037] and to use Navigator counts for protagonist presence [opp-061] — FD acknowledges both needs but offers only counts and tag workarounds [fd-145].
- **Candidate unmet need surfaced (for slice U):** presence/absence + pairing-balance check that recomputes on rewrite (8 screenwriter-side sources 2011–2025, see Demand). Also seen in passing: continuity "status line" (season/time of day; "ate lunch twice") [opp-032] and "who knows what" tracking named by StudioBinder [opp-041].
