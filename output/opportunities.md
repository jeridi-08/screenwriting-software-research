# Opportunities: Character Graphs and Workflows Nobody Offers

## Summary

- **Part A: build the character graph as part of something else, not as a headline feature.** Hand-drawn relationship graphs already ship in Story Architect, Scrite and OpenDraft.[^edge-131][^ui-120][^opp-258] Views derived from the script ("who shares scenes with whom") ship in OpenDraft v2.19.0, the new Offscreen editor and a Beat plugin.[^opp-259][^opp-427][^opp-234]
- On the skill rubric a manual graph scores **17/35** and a script-derived view **22/35**. Frequency, severity and workaround cost score 2/2/2 and 3/3/3, so **neither reaches the "massive impact" bar**.
- *Recommendation:* grow customapp's "Follow a character" filter into a presence-and-pairing view computed from the script, with long-absence flags and optional relationship labels the writer types in. Do not build a stand-alone relationship canvas.
- **Part B keeps three non-AI workflows; none scores "massive".**
  - (1) A **notes ledger that survives rewrites** (26/35, the best bet): 10 independent threads, 3 from working writers. The full workflow was not found in 214 sites / 119 pages checked as of 2026-12-17.
  - (2) A **story clock seeded from scene headings, with same-time checks** (23/35): 14 threads. Similar checks exist only in novel-writing tools; none was found in a screenplay editor (214 sites / 139 pages).
  - (3) A **storyline gap check** (22/35, narrow): 9 threads. It adds a "pages since last seen" metric to storyline lanes that already exist (214 sites / 116 pages).
- **Rejected:** per-scene page budgets (merged into OpenDraft on 2026-12-15, not yet released), scene-level draft comparison (Inkwell's free Screenplay Diff already does it) and who-knows-what tracking (claimed by AI-branded ScreenWeaver; only one screenwriter hint).
- Evidence base: 346 task-06 source rows and a novelty check across 248 domains. r/Screenwriting could not be read.

## Method

**Evidence base.** Task 06 logged **346 rows** in `research/sources.csv` (task column 06): 150 T1, 64 T2, 117 T3 and 15 T4.
- **17 rows are site-search logs.** Each records one batch of queries run against a help centre, a forum API or GitHub. They are queries, not pages.
- **21 rows could not be read** (HTTP 403, 404, 410 or 429, or a DNS failure).
- **308 rows are pages that were read.** 277 rows are marked as used.

The task's hard minimum of 15 unique sources and its target of 50+ are both met. Sources from tasks 01–05 are re-cited by their existing IDs and are not counted in the 346.

**Research passes.**
- Slice T studied the character graph: who offers one, craft practice, whether a graph can be derived from the script, demand and counter-evidence (opp-001…opp-062).
- Slice U mined hints of unmet needs (opp-100…opp-168).
- Four novelty passes covered screenwriting vendors (V1, opp-200…), plotting, novel and production tools (V2, opp-300…), other visited domains plus broad web searches (V3, opp-400…), and the last 28 low-relevance domains (V4, opp-500…).

Raw notes are in `research/notes/task06/`. The per-idea novelty log, with every query and page, is `research/notes/06-novelty.md`.

**Hint mining without Reddit.** r/Screenwriting could not be read at any point in the project. A login wall was re-confirmed on 2026-12-16 (`tasks/progress.md`). Hints come from these sources instead:
- Writers Stack Exchange, through its public API (19 queries).[^opp-109]
- Hacker News, through the Algolia API (8 queries).[^opp-110]
- The GitHub issue trackers of open-source screenwriting apps.[^opp-122][^opp-156]
- The Literature & Latte (Scrivener) forum.[^opp-143]
- Stage 32's screenwriting lounge.
- Working writers' newsletters and guild columns.
- Interviews with script coordinators and script supervisors.
- Task 03's WISH and WORKAROUND codes from forum threads and app-store reviews (`research/reddit/coding.md`; seed list in `research/notes/06-hints-seed.md`).

**Counting rules for hints.**
- One thread counts as one independent voice, and the same poster counts once.
- A need qualifies when it has at least 3 distinct threads.
- "PRO" means the writer states professional credits. The claim is recorded; identity was not verified.

**Novelty check.** It covered every domain visited in tasks 01–05 plus the protocol's competitor list: **248 domains** in three groups.
- **G1:** 20 screenwriting-vendor sites (40 domains).
- **G2:** 35 sites for plotting, novel-writing, whiteboard and production tools (41 domains).
- **G3:** 167 other domains: review sites, press, forums, educators, guilds, standards bodies, job boards and academic sites.

**214 site units were checked:** 19 in G1, 33 in G2 and 162 in G3. Roughly 40 unrestricted web searches were added. The checks used four methods:
- site-restricted web searches;
- vendor help-centre search APIs, such as 17 Final Draft queries and 15 Celtx queries;[^opp-200][^opp-212]
- manuals and change logs, searched in full;[^fd-101][^fi-101]
- GitHub issue and pull-request searches of Beat, Trelby, KIT Scenarist, Scrite and OpenDraft.[^opp-238][^opp-239][^opp-247][^opp-251][^opp-263]

Each idea's result is phrased "not found in N sites / M pages":
- **N** counts the site units checked where the idea's new part was not found.
- **M** counts the readable pages cited for that idea in the novelty tables. Search logs and unreadable pages are excluded.

**Scoring.** Every idea is scored 1–5 on the seven dimensions of the `unmet-needs-discovery` rubric. "Massive workflow impact" is read as a score of at least 4 on frequency, severity and workaround cost together. The scores are judgements tied to the cited evidence.

**Non-AI rule.** Every Part B design uses only scene headings, character cues, page positions and the writer's own input. Ideas whose best solution needs a model are rejected.

## Part A — Character-relationship graph

The question splits in two. A **manual relationship map** is one where the writer draws characters and labels the links between them. A **script-derived view** computes the links from shared scenes or dialogue exchanges, and recomputes them on every rewrite. The evidence treats the two very differently.

### Does it already exist? (who offers what, cited)

Both kinds already exist, including inside screenplay editors.

| Product | Manual or derived | What it does | Status | Sources |
|---|---|---|---|---|
| **OpenDraft** (open-source screenplay editor) | **Both** | **Derived:** a Character Presence Map (characters × scenes; square size = amount spoken). A Character Interactions grid for the top 12 speakers shows, for each pair: "Scenes together", "Exchanges" (one speaks straight after the other) and "First together", plus a "Never in a scene together" list. **Manual:** a Relationship Map with typed, colour-coded links (Allies, Rivals, Family and others) and a Stable/Tense/Complex state. | Shipping in v2.19.0 | [^opp-259] [^opp-258] [^opp-059] |
| **Offscreen** (Fountain editor for iOS, iPadOS and macOS) | Derived | Its listing says it reads the script and works out, for each scene, who is present and who has met whom. A who-knows-whom map runs scene by scene. No AI is mentioned. | v1.1, Nov 2026; vendor listing, not verified in the app | [^opp-427] |
| **Beat** (open-source, macOS) | Derived, via plugins | The official Character Connections plugin computes which characters share scenes and draws a network graph with line counts. It computes the graph once each time it is run, and its links carry no weights or types. Map Appearances by Scene plots each character's appearances in rows sized by page length; it builds on a plugin made after a 2021 user request for a character-appearance map. | Plugins dated 2024 and 2026 | [^opp-234] [^opp-237] [^opp-235] [^use-137] |
| **Scrite** | Manual graph plus derived matrix | The writer types relationships in free text, and a force-directed graph displays them. Its Scene tab shows only the characters present in a scene. Since v0.7 the graphs have their own tab. Derived: a Scene-Character Matrix (PDF/CSV) and presence charts. Presence is tagged automatically from dialogue; silent characters are added by hand or by a scan. | Graph documented at v0.5.0 beta (2020) | [^ui-120] [^opp-030] [^opp-249] [^opp-250] |
| **Story Architect (Starc)** | Manual, plus a derived report | A relations editor with hand-arranged characters, Alt-drag to connect, a viewpoint for each side, line styles, a focus mode and image export. It has no link to scenes. A separate derived Characters Activity report exists. | Current help pages | [^edge-131] [^ui-139] |
| **Laper** (AI studio for screenwriters) | Contradictory claims | Its comparison page says the relationship map "redraws as co-appearances accumulate" and updates live. Its feature page says "Relationship data is explicit" and that bonds are not inferred from co-occurrence. | Vendor pages, 2026 | [^opp-360] [^opp-358] |
| **ScreenWeaver** (AI-first screenplay app) | Claimed | A comparison table lists "relationship maps" without detail. The timeline shows each character's screen time and can report that a character has not spoken in 15 pages. | Vendor blog, 2026; vendor claim | [^opp-353] |
| **Final Draft 13** | Neither (tables only) | The Navigator shows presence columns and counts for each scene. An official video says it shows "how often characters interact". The knowledge base suggests a workaround: tag characters ENEMY/FRIEND/NEUTRAL to see relationships scene by scene. There is no graph. | FD13 | [^fd-101] [^fd-264] [^fd-145] |
| **Fade In** | Neither | A character report (speaking and non-speaking appearances) and a dialogue report only. | Change log to 4.2.0 | [^fi-101] |
| Other screenwriting editors | Derived lists and charts | WriterDuet: an Any/All character filter with text output. Trelby: a static PDF dialogue chart. Highland: an Overview that highlights one character across the script. Arc Studio: a Cast report. Celtx: Characters by Scene. Movie Magic Screenwriter 6.8: scene character lists, including non-speaking characters. | Various | [^ui-134] [^ui-137] [^opp-224] [^opp-210] [^opp-215] [^opp-254] |
| Novel-writing, worldbuilding and canvas tools | Manual | Campfire's relationship web; Aeon Timeline's mind map and events × characters grid; Kanka's relations web (manual links plus automatic @mention links); a Milanote template; Plottr's Family Tree (2025); WriteO's map drawn from character profiles. | Various | [^ui-111] [^ui-123] [^opp-022] [^opp-023] [^opp-029] [^opp-316] [^opp-057] |
| Plugins for prose writers | Derived from the text | Obsidian StoryLine links scenes to characters using tags, wikilinks and plain-text name mentions. Character Relation Helper derives relationship *types* from a rule-based word list (61 downloads). | Various | [^opp-028] [^opp-027] |
| Research and earlier products | Derived | Moviegalaxies parses 857 titles scene by scene into networks of who speaks with whom. A Stanford project parsed 580 movie scripts with regular expressions. ScripThreads draws co-presence and absence graphs. Sophocles, discontinued around 2008, had a social graph. | Research / discontinued | [^opp-019] [^opp-021] [^opp-015] [^opp-419] [^opp-446] |

**Deriving the graph is cheap and deterministic.**
- Moviegalaxies splits scenes at INT./EXT. headings and counts a name as a speaking character when a cue is followed by dialogue. Two characters are linked when they speak in the same scene.[^opp-021]
- A hobbyist did the same from a Fountain file in 2014, in a few Python functions.[^opp-054]

**The script cannot supply what kind of relationship it is.**
- Moviegalaxies warns that its colour groupings "do not show friendship, moral alignment or importance to the plot".[^opp-021]
- Research that infers whether a relationship is positive or negative uses machine-learning models.[^opp-062]

So the type of each relationship must come from the writer, as it does in Starc, Scrite and OpenDraft.[^edge-131][^ui-120][^opp-258] **Neither half is new:** typed graphs drawn by hand and computed co-occurrence views both ship in screenplay editors today.

### Evidence of demand (threads, counts)

| Need | Distinct threads | Years | Who posts | Posters who say they write screenplays | Representative sources |
|---|---|---|---|---|---|
| Relationship map or character web, any form | **14**: 7 on Writers Stack Exchange, 5 on the Literature & Latte forum, 1 on Stage 32, 1 in Story Architect's GitHub | 2013–2023 | Mostly novelists, web-novel writers and worldbuilders | **2** | [^opp-005] [^opp-006] [^opp-008] [^opp-031] [^opp-034] [^opp-045] [^opp-040] |
| A map derived from the script of who talks to whom | **1** | 2017 | A writer of "fledgling scripts" | 1 | [^opp-034] |
| Relationship lists or family trees in app reviews (task 03) | 3 reviews, all of one novel planner (Story Planner) | — | Novel-planner users | 0 | [^use-047] [^use-048] |
| Character presence and absence, kept in sync with rewrites | **17**: 11 found in task 06 plus 6 from task 03 | 2008–2025 | 8 of the 11 new threads are about screenplays; 2 are from working writers | Most | [^opp-105] [^opp-123] [^opp-138] [^opp-151] [^ui-245] [^use-237] [^use-137] |
| Craft and vendor advice telling screenwriters to chart relationships or check presence | 8 sources | 2010–2026 | Educators, vendors, a screenwriters' association | n/a | [^opp-037] [^opp-061] [^opp-048] [^opp-060] [^opp-041] [^ui-233] [^opp-044] [^ui-236] |

**Presence and absence carry most of the screenwriter demand, as they did in task 03.** Task 03's coding found character-tooling threads asking about appearances and auto-updating maps, not relationship graphs.[^use-137][^use-237][^use-158] The task 06 evidence:
- A co-writer of the feature *Fido* found that scripts drop key characters for long stretches (a pet gone about 40 pages). He finds the gaps by searching a PDF of the script for the character's name.[^opp-105]
- John August gives a line of reintroduction to a character absent about fifty pages.[^opp-123] He has also tracked characters scene by scene in a spreadsheet,[^use-237] and puts a letter code for each character on his index cards to spot who is missing.[^ui-236]
- A TV and film writer colours his Excel outline rows by lead character, so a neglected character shows at a glance.[^ui-245]
- A Script Magazine column says a lead should be on about 90 of 105 pages, and that writers almost always overestimate presence.[^opp-048]
- Final Draft's blog tells writers to look for back-to-back scenes without the protagonist using the Navigator's counts.[^opp-061]
- Creative Screenwriting says a screen-time grid "will reveal disparities", and advises rotating which characters are paired.[^opp-060]

**Relationship mapping is a recognised craft idea, but mostly a one-off development exercise.**
- Truby's character web is a way of thinking, in which characters define one another. He does not recommend drawing a diagram.[^opp-002]
- Art Holcomb's relationship chart is a character × character grid recording how A sees B (+, − or =).[^opp-044]
- The International Screenwriters' Association lists a TV room whiteboard of main relationships and the incidents that change them.[^ui-233]
- Final Draft's blog tells TV-ensemble writers to chart the relationships, but names no tool.[^opp-037]
- StudioBinder says such maps are drawn while outlining, in writers' rooms and by script analysts.[^opp-041]

### Evidence against / reasons writers may not use it

**Writers argue against the tool itself.**
- In the top-voted 2019 answer to a request for relationship-map software, the respondent said pencil on paper has no limits and that hunting for the perfect tool is procrastination.[^opp-007]
- A novelist-programmer said he was "comfortable with having the map in my head".[^opp-011]
- Another answer advised keeping tools as simple as possible.[^opp-008]
- The asker of the 53k-view 2013 thread tested tools and settled on a spreadsheet.[^opp-005]
- When a writer asked Scrivener to map who talks to whom in their scripts, peers answered with jokes and a preference for notebook and pencil.[^opp-034]
- On Stage 32, one writer called relationship diagrams too micromanaging for a large story; another tracks nothing at all.[^opp-045]

**Screenwriting craft is wary of pre-writing paperwork.**
- Script Reader Pro warns that character bios lead into a "wormhole of backstory" and recommends one sentence per character.[^opp-050]
- On a British Comedy Guide thread, about 4 of 11 posters (some of them screen and pilot writers) called bios a waste. They noted that characters change as the story develops, so early documents go stale.[^opp-051]

Bios are not maps, but the same objection applies to a manual relationship map: busywork that drifts out of date.

**Manual maps are fiddly, and they drift.**
- A Campfire reviewer needed a YouTube tutorial to set up connections and could not mark two characters as a couple.[^opp-052]
- Another reviewer called the feature "a fun little toy" whose value will vary widely.[^opp-053]
- Scapple maps have no link to Scrivener's binder, so additions and deletions do not carry across.[^opp-035]
- Large casts bury a map under its connecting lines.[^opp-006][^opp-008]

**The demand comes mostly from novelists.**
- 12 of the 14 relationship-map threads come from novelists or worldbuilders (table above).
- Inference: a feature film's lead should be on about 90 of 105 pages,[^opp-048] and a feature cast is far smaller than a novelist's 300-person mystery town.[^opp-008] So the web is easier to hold in the head.

**Derived graphs have known limits.**
- Long scenes inflate co-occurrence. Researchers added a "closeness" rule that links two characters only when their lines are near each other.[^opp-015]
- Parsing character cues misses characters who are present but silent.[^opp-021] OpenDraft and Scrite fill the gap with names found in action lines and a scan for silent characters.[^opp-059][^opp-249]
- In TV, a network built over a whole episode or season misleads, because scenes cut between parallel storylines.[^opp-047]

**No usage data exists.** No usage or abandonment figures were found for any relationship feature. Scrite's only relationship-graph issue has 0 comments and 0 reactions.[^opp-039]

### Workflow impact assessment (rubric scores with reasoning)

**When would a writer use it?**

| Job | Frequency | What writers use today | Which version helps | Sources |
|---|---|---|---|---|
| Breaking story / development | Once per project, rarely revisited | Truby's web (in the head), Holcomb's grid, Milanote or Scapple maps | Manual graph with typed links | [^opp-002] [^opp-044] [^opp-029] [^opp-031] |
| TV room / series bible | Once per season, updated as episodes are broken | A "Character Arcs" whiteboard; relationship charts | Manual typed links, pinned to the episode or scene where they change | [^ui-233] [^opp-037] [^opp-041] |
| Ensemble balance and pairing variety | Every draft and every notes round | Screen-time grid; character × scene spreadsheet; cards coloured by character | Derived pair matrix plus presence | [^opp-060] [^use-237] [^ui-245] [^opp-045] |
| Protagonist and character presence check | Every draft; also script readers writing coverage | Counting pages; Navigator columns; letter codes on cards | Derived presence with gap flags | [^opp-048] [^opp-061] [^ui-236] [^use-137] |
| Rewriting after notes | Every notes round | A second outline written by hand to see ripple effects | A derived view that recomputes (manual maps drift) | [^ui-246] [^opp-035] |

The jobs that recur every draft are served by derived data. The jobs that need relationship *types* happen once per project or season, and whiteboards, grids and existing manual graphs already serve them.

**Rubric scores** (A = manual relationship graph; B = script-derived presence and interaction view, with optional labels typed by the writer):

| Dimension | A | B | Reasoning | Sources |
|---|---|---|---|---|
| Frequency of need | 2 | 3 | A is a development or series-bible task, done once per project or season. B serves every draft and notes pass, but not daily. | [^opp-002] [^opp-044] [^ui-233] [^opp-048] [^opp-061] [^opp-060] |
| Pain severity | 2 | 3 | No draft error was traced to a missing relationship map; the only complaints are clutter, from novelists with big casts. Presence problems are real: writers overestimate presence, and ensembles drift into imbalance. | [^opp-006] [^opp-008] [^opp-048] [^opp-060] |
| Workaround cost | 2 | 3 | A pencil sketch or a free template takes minutes to redraw. Presence spreadsheets and card codes must be rebuilt after every rewrite. | [^opp-007] [^opp-029] [^use-237] [^ui-236] [^ui-245] [^opp-035] |
| Evidence strength | 2 | 3 | 14 relationship-map threads, but only 2 from screenwriters. 17 presence threads from 2008–2025, including working writers, but only 1 explicit ask for a derived who-talks-to-whom map. | [^opp-034] [^opp-045] [^opp-105] [^ui-245] |
| Novelty | 1 | **1** (slice T scored 4; lowered after the novelty check) | Manual graphs ship in Starc, Scrite and OpenDraft. Derived interaction views ship in OpenDraft v2.19.0, Offscreen v1.1 and a Beat plugin. Only a single live view combining them was not found. | [^edge-131] [^ui-120] [^opp-258] [^opp-259] [^opp-427] [^opp-234] |
| Fit with screenwriting conventions | 3 | 5 | A sits outside the script and drifts. B is computed from scene headings and character cues, the format's own structure. | [^opp-035] [^opp-021] [^opp-054] |
| Build feasibility (non-AI) | 5 | 4 | A is a simple node-and-link editor. B is a short deterministic parse that needs guards for long scenes, silent presence, per-episode slicing and relationship types entered by the writer. | [^opp-054] [^opp-015] [^opp-059] [^opp-047] [^opp-062] |
| **Total /35** | **17** | **22** | | |

**Massive-impact test:** A scores 2/2/2 and B scores 3/3/3 on frequency, severity and workaround cost. **Neither reaches the bar**, and the evidence does not support calling a character-relationship graph a massive change to screenwriters' workflows. Slice T's draft score for B (25/35) came before the novelty check found OpenDraft's pair grid, Offscreen and Beat's plugin. Lowering novelty from 4 to 1 brings B to 22/35.

### Verdict: build / build as part of something else / don't build

**Build as part of something else.**

*Recommendation:* do not build a stand-alone relationship graph as a headline feature.
- The manual version is commonplace: three screenplay editors already ship one.
- A derived version already ships in two editors and as a plugin.
- Screenwriters show little demand for either as a "graph".[^edge-131][^ui-120][^opp-258][^opp-259][^opp-427][^opp-234]

Instead, build the derived presence-and-pairing data into the Story Board. The recurring jobs (presence checks, ensemble balance, ripple effects of a rewrite) happen every draft. Derived data serves them and stays in sync; manual maps do not.[^opp-048][^opp-060][^opp-035] Market it as an ensemble and presence check, not as a "relationship web".

This agrees with two earlier recommendations: task 05's Rec 3 (grow "Follow a character" into a presence view derived from the script) and task 04's opportunity row 10 (`output/screenshot_comparison.md`, `output/standout_features.md`).

### If building: minimum useful version for customapp (non-AI, derived from the script where possible)

*Recommendation:* ship these seven parts, in this order:

1. **Put it inside the Story Board, not on a separate canvas.** Extend "Follow a character" to select several characters with Any/All logic, and dim the other scenes rather than hiding them. WriterDuet's Any/All filter shows the query is useful, but it only returns text.[^ui-134]
2. **Presence lanes.** One row per character, across scenes sized by page length, marking speaking versus present-but-silent. Compute it from character cues. Add silent presence from names found in action lines, plus the writer's own additions. OpenDraft lists names "Referred in Script"; Scrite scans for silent characters; Beat's plugin sizes cells by page length.[^opp-059][^opp-249][^opp-235]
3. **Absence flags with thresholds the writer sets.** Craft sources suggest two defaults:
   - flag a lead missing for more than two consecutive scenes or five pages;[^opp-048]
   - remind the writer to reintroduce any named character gone for about 50 pages.[^opp-123]
4. **A pair matrix first, then a graph.**
   - For each pair: scenes together, exchanges (one speaks straight after the other), first scene together, and a "never together" list. OpenDraft's grid is the precedent.[^opp-259]
   - Weight pairs by adjacent dialogue so long scenes do not inflate them.[^opp-015]
   - Offer a graph view drawn from the matrix, with filter and focus, because large maps get buried under their lines.[^opp-006]
5. **Slice by act and by episode.** Recompute for each act or episode and let the writer scrub through the story. A network built over a whole season misleads for TV.[^opp-047]
6. **Optional relationship labels typed by the writer.** Each label holds a type, a direction (A's view of B can differ from B's view of A) and the scene where the relationship changes. Holcomb's chart and the room's character-arcs board are the models.[^opp-044][^ui-233] Labels are always entered by the writer, never inferred; inference would need machine learning.[^opp-062]
7. **Recompute on every edit.** This is the advantage over manual maps that writers ask for.[^opp-035][^use-158]

Effort is about M (medium) by task 04's estimate. The view is deterministic from cues and cast lists; the hard parts are character aliases and silent presence.

## Part B — Unmet non-AI workflows

Seven candidate ideas (I1–I7) were formed from need clusters with at least 3 independent threads. Each was checked against all 248 domains; the full log is `research/notes/06-novelty.md`. **Three survive**, each cut down to the part that was not found anywhere. Four are rejected (see "Ideas rejected"). The survivors are ranked by rubric total. None reaches the "massive" bar.

### 1. Notes ledger that survives rewrites (I2)

- **The hint: what users say (≥3 independent threads, cited).** Slice U found **10 distinct threads (2015–2025), 3 of them from working writers**. The novelty check added an eleventh. Four sources describe the whole manual routine:

  | Year | Who | What they do today | Sources |
  |---|---|---|---|
  | 2025 | Writer of commissioned TV movies (PRO) | Keeps Final Draft on the left half of the screen and a Word notes document on the right. Greys out each note once it is addressed, and copies rejected notes into an email with her reasons. Turns on scene numbers so notes point to scenes rather than shifting pages. | [^opp-127] |
  | 2025 | Writer in a series writers' room (PRO) | Sorts notes into Definitely / Maybe / No Way, then writes a "Work Order" document to cross items off. | [^opp-126] |
  | 2022 | Guild column (WGA West member; PRO) | A "Rewrite Map": numbers every scene with its purpose and marks which scenes answer which note (keep, plan, struck through when done). Saves the map each draft and relabels it before the next round of notes. | [^opp-145] |
  | 2024 | Writer described in a Scriptation review | Turns a manager's PDF notes into a checklist by hand. | [^opp-407] |
  | 2025 | Script coordinator on a large TV series (podcast letter) | Script-supervisor software ties notes to locked pages, so pages have to stay locked. | [^use-207] |
  | 2015–16 | Ex-Celtx screenwriter and others, Scrivener forum | Adds placeholder scene numbers so readers' comments can cite scenes; another keeps scene numbers by hand in a metadata column. | [^opp-135] |
  | 2020 | Scrite users (2 GitHub issues) | Asked to attach notes to each scene and to see which scenes carry notes; both requests were shipped. | [^opp-118] [^opp-120] |
  | 2020–21 | Task 03 seeds (3 threads) | Extra notes to track shifting timelines in a remote room; notes printed with the script; outline notes linked to the script. | [^use-225] [^use-141] [^use-122] |

  The vendor side confirms the practice:
  - Final Draft's own blog prescribes the manual routine: gather notes in one Word document and cross them off, or tick a box for each note.[^opp-201][^opp-202]
  - In 2018 Plot Devices published a free Airtable template that organises screenplay readers' notes by draft and by reader.[^opp-345]
- **The underlying need.** For every note on every draft, the writer needs to know three things: whether it was addressed, where, and if not, why not. The writer also needs to show this to whoever gave the note, without retyping the notes each round and without losing their anchors when pages shift.
- **Novelty check.** Queries included "notes tracker", "track studio/producer/network notes", "note status", "rewrite map", "work order", "resolve comments" and "notes memo". They ran on all 214 site units:
  - help-centre APIs and manuals of the screenwriting vendors;[^opp-200][^opp-204][^opp-205][^opp-212][^opp-252][^fd-101]
  - GitHub issue searches of the open-source editors;[^opp-238][^opp-251][^opp-263]
  - the G2 tool sites and the G3 domains;
  - 5 broad web searches.

  **The full workflow was not found in 214 sites / 119 pages checked as of 2026-12-17.** That workflow runs: memo split into notes → notes linked to scenes → a status that requires a reason when a note is declined → a flag on each note showing whether its linked scenes changed in the next draft → a notes-response document. No screenplay editor checked offers the declined-with-reason status, the change flag or the response document. One possible notes product, ScriptNoted, could not be reached and remains unassessed.[^opp-504]
- **Closest existing thing and why it falls short.**

  | Product | What it does | What is missing | Sources |
  |---|---|---|---|
  | Editorialist (Obsidian plugin for prose, v3.7.0, non-AI) | Imports an editor's Word comments and tracked changes as separate items anchored to scenes. Statuses are accept, reject, rewrite, defer and archive. Tracks rounds across drafts and writes responses back as comment replies. | Prose only. Memos need AI pre-formatting. No flag for whether the linked scenes changed. | [^opp-406] |
  | Scriptation (PDF annotation app for cast, crew and executives) | Carries notes into the new draft "in the right places". Shows yellow alerts where annotated text changed, and lists notes on deleted material. | Works on PDFs. No status, no links to scenes, no response document. | [^opp-364] |
  | OpenDraft | Anchored note threads with Resolve (who and when), Reopen and Assign, plus a list of unresolved notes. Import of notes from a marked-up PDF was merged on 2026-12-13 but is not yet released. | No import of memo text, no declined-with-reason status, no change check across drafts, no response document. | [^opp-261] [^opp-265] |
  | Final Draft 13 | ScriptNotes: typed and colour-coded, with a report by type. Track Changes accept/reject. | No status across drafts; its own blog prescribes Word lists. | [^fd-212] [^fd-101] [^opp-201] |
  | Beat Review Manager plugin | Reviews anchored to text, with hashtags and CSV import/export. | No status model and no check across drafts. | [^opp-236] |
  | Dabble (novel app) | Comment history of resolved, accepted and rejected comments; comments persist through edits. | Prose. No ledger of notes against scenes, no change flag. | [^opp-328] [^opp-329] |
  | Airtable "Story Notes Manager" (2018) | Sorts notes by category, story element, draft and reader. | Outside the editor. No status, no links to scenes, no change detection. | [^opp-345] |
  | Script Analysis (AI coverage app) | Shows which of its own AI-generated notes the new draft fixed. | AI notes only; no ingestion of human memos. | [^opp-428] |

- **How it would work (non-AI).**
  1. **Capture.** Paste a notes memo, or import PDF annotations or FDX ScriptNotes. The memo is split deterministically at numbering, bullets and paragraph breaks, and the writer can merge or split the results. Each note keeps who gave it, the date and the draft.
  2. **Anchor.** Link each note to one or more scenes, by selecting scenes or by exact-text search for a quoted phrase. Anchors are stable scene IDs, not page numbers; writers already switch on scene numbers for this reason.[^opp-127] A note can also apply to the whole script.
  3. **Triage and status.** Sort notes into the room writer's Definitely / Maybe / No Way buckets.[^opp-126] Each note then has a status: Open, Planned, Done, Declined (reason required) or Parked.
  4. **Rewrite map.** Scenes down one side, notes across the top, with status in each cell. This is the guild column's Rewrite Map, kept live.[^opp-145]
  5. **Next-draft check.** When the writer saves a new draft, each linked scene's text is compared with its text when the note was logged. The note is marked "linked scenes changed", "unchanged", "cut" or "moved". The app warns on "Done, but no linked scene changed" and on "Open, but its scene was cut". Scriptation's alerts show the value of change flags on notes carried into a new draft.[^opp-364]
  6. **Response document.** Export, for each note: who gave it, the note, its status and reason, and its current scene numbers and pages, grouped by who gave the notes. This replaces the greyed-out Word file and the email of rejected notes.[^opp-127]

  Every step is splitting by rule, matching by exact text or scene ID, and comparing text. Nothing is summarised, suggested or judged by a model.
- **Rubric score and risks.**

  | Dimension | Score | Reasoning | Sources |
  |---|---|---|---|
  | Frequency | 3 | Every notes round, so once per draft; not daily. | [^opp-145] [^opp-127] |
  | Severity | 3 | Missed or forgotten notes cost credibility. No source puts hours on it, but the vendor writes posts about untangling the notes process. | [^opp-201] [^opp-202] |
  | Workaround cost | 4 | A parallel Word file, greying out, an email of declined notes, a Work Order, and a rewrite map relabelled every draft. | [^opp-127] [^opp-126] [^opp-145] [^opp-345] |
  | Evidence strength | 4 | 10 threads from 2015–2025: working writers, forum users and GitHub users. The vendor's blog confirms the practice. | [^opp-127] [^opp-145] [^opp-135] [^opp-201] |
  | Novelty | 3 | Every link exists somewhere on its own (Editorialist, Scriptation, OpenDraft); the chain inside a screenplay editor was not found. | [^opp-406] [^opp-364] [^opp-265] |
  | Fit with conventions | 5 | Scene numbers are the industry's anchor for notes, and rounds of notes are standard. | [^opp-127] [^use-207] [^fd-212] |
  | Feasibility (non-AI) | 4 | Deterministic, and PDF-notes import has a precedent. Splitting a memo by rule will be imperfect. | [^opp-265] |
  | **Total** | **26/35** | Frequency, severity and workaround cost score 3/3/4: below the "massive" bar. | |

  Risks:
  - Memos are free prose, so splitting by rule will need hand clean-up.
  - Many notes are global (tone, pace) and cannot be anchored to scenes.
  - OpenDraft already has half the chain (resolve, assign and an unreleased PDF import), so customapp's lead could be short.[^opp-265]
  - Notes must survive an FDX ScriptNotes round trip, or they are trapped in customapp.[^fd-212]
  - ScriptNoted could not be assessed.[^opp-504]

### 2. Story clock seeded from scene headings, with same-time checks (I1)

**Label: partly exists elsewhere (novel-writing tools); not found in any screenplay editor.**

- **The hint: what users say (≥3 independent threads, cited).** There are **14 distinct threads (2003–2025): 10 about screenplays, 4 of them from script coordinators or supervisors, plus 4 from novelists**.

  | Year | Who | What they do today | Sources |
  |---|---|---|---|
  | c.2022 | Stage 32 writer: 84 scenes across three overlapping timelines | Keeps a spreadsheet with the timeline next to each scene, plus a tab per timeline. | [^opp-124] |
  | 2021–22 | Script coordinator on *Lost*, *Grimm* and *The Event* (PRO TV; one voice in two articles) | Keeps an Excel timeline of the years and days the show has used. Checks whether a character could have been somewhere on a date in a flashback. Spends 2–3 hours on a continuity read of each script. | [^opp-166] [^opp-128] |
  | 2017 | Script supervisor and script coordinator (PRO TV) | Builds the story timeline from time cues in the dialogue and tracks how injuries heal across episodes. The coordinator tracks the show's timeline. | [^opp-129] |
  | 2019 | Script supervisor (PRO production) | Makes a day/night chronological breakdown because films are shot out of order; flashbacks are a common mismatch. | [^opp-168] |
  | 2003/2007 | John August | Writes in screen order but keeps a second outline of events in real time to check the logic. | [^opp-161] |
  | 2022–23 | KIT Scenarist / Story Architect user (2 issues, one voice) | Wants to view scenes in each character's chronological order as well as in audience order. | [^opp-150] [^opp-152] |
  | c.2024 | Stage 32 thread on nonlinear scripts | Writes a chronological outline first and uses index cards. | [^opp-162] |
  | c.2025 | Stage 32 rewriter | Is simplifying flashbacks into chronological order. | [^opp-125] |
  | 2025, 2020 | Task 03 seeds | Puzzle-box TV storytelling; a remote room that lost its whiteboard for mapping shifting timelines. | [^use-207] [^use-225] |
  | 2011–2025 | Novelists (4 threads) | Spreadsheets by year, month and day; character timelines kept in event order; chronological folders plus a reading-order collection; a wish for a timeline in Scrivener. | [^opp-102] [^opp-104] [^opp-134] [^opp-141] |

- **The underlying need.** Writers draft in screen order but must keep the story's own chronology straight. They want to catch impossible timing (a character in two places at once, time running backwards) before a coordinator or script supervisor finds it.
- **Novelty check.** Queries included "story timeline", "chronological order", "story day", "screen order vs story order", "flashback tracker", "continuity check" and "fabula/syuzhet". They ran across all 214 site units and 6 broad searches. Help-centre search APIs found 0 hits for "timeline" at Final Draft and Fade In, and 0 for "chronological" at Final Draft,[^opp-200][^opp-204] and the Final Draft 13 manual has no story-day or chronology feature.[^fd-101]

  **Partial matches exist:**
  - **Novel-writing tools:**
    - StoryOS, an offline novel studio, flags "a character in two places at once".[^opp-436]
    - Aeon Timeline separates narrative order from chronological order and highlights violations of dependencies the writer sets.[^opp-301] A sponsored 2014 post says its conflict checks prevent characters being in two places at once,[^opp-403] but Aeon's current feature page describes per-character timelines as a manual check.[^opp-302] The two Aeon sources disagree, and the conflict is unresolved.
    - NovelGPT (AI) flags characters who appear after they left.[^opp-435]
    - Novelium's listing claims conflict detection for impossible sequences.[^opp-401]
  - **Screenwriting:**
    - OpenDraft v2.19.0 has a Story Day field and flags costume changes within one story day.[^opp-262][^opp-259] A story-order toggle sits in an open pull request.[^opp-264]
    - Story Architect has a story-day field.[^opp-243][^opp-245]
    - Celtx has Dramatic Days, and a production option that toggles scenes whose heading says "(FLASHBACK)".[^opp-213][^opp-214]
    - Offscreen works out a story day for each scene.[^opp-427]
    - ScreenWeaver claims to flag "timeline problems" (AI-branded, mechanism unstated).[^opp-351]
    - Sophocles, discontinued around 2008, kept presentation order and chronological order.[^opp-446]

  **Result:**
  - A story clock pre-filled from the time markers in scene headings was **not found in 214 sites / 139 pages checked as of 2026-12-17**.
  - Same-time and time-backwards checks were found only in novel-writing tools (3 G3 domains), not in any screenplay editor checked.
- **Closest existing thing and why it falls short.**
  - **OpenDraft:** the writer types each story day or uses "Same as before"/"Next". It flags only costume changes within a day, and its chronological view is still an unmerged pull request.[^opp-262][^opp-264]
  - **Aeon Timeline:** its integrations are Scrivener and Ulysses only, so there is no screenplay import.[^opp-302][^ui-124] Its staff call a combined story-date and page-order setup "more complex than we would typically recommend".[^opp-306]
- **How it would work (non-AI).**
  1. **Seed from scene headings.** Parse the time element of each scene heading:
     - DAY, NIGHT, MORNING, DUSK and similar set the time of day.
     - CONTINUOUS and SAME keep the previous scene's story time; LATER and MOMENTS LATER advance it a step.
     - Explicit markers jump the story day: "DAY 3", "THREE WEEKS LATER", or a dated super.
     - FLASHBACK, FLASH FORWARD, DREAM and PRESENT DAY mark a jump out of the main line and back.
     - Anything unrecognised inherits the previous value and is marked "unconfirmed".
  2. **The writer confirms.** Each scene gets a story day and, optionally, a date and time. Shortcuts offer "same as previous" and "next day"; OpenDraft's buttons are the precedent.[^opp-262] Values the writer confirms are never overwritten by the parser.
  3. **Two orders side by side.** The Story Board timeline in screen order sits next to a lane in story order, and selecting a scene highlights it in both. The story days can be exported as a list in the day-1, day-2 and X-day shape production uses for script days.[^opp-369][^opp-370]
  4. **Checks**, shown as warnings the writer can dismiss:
     - **Same time, two places:** the same character in two scenes with overlapping story time at different locations. This uses presence from cues plus the writer's silent-presence marks (the Part A engine).
     - **Time running backwards:** story time goes back between consecutive scenes with no flashback marker.
     - **Continuity items:** items the writer tags (costume, injury) that change within one story day. This matches OpenDraft's costume flag; it is parity, not new.[^opp-262]

  This is text parsing of headings plus arithmetic on values the writer has confirmed. Nothing is inferred by a model.
- **Rubric score and risks.**

  | Dimension | Score | Reasoning | Sources |
  |---|---|---|---|
  | Frequency | 2 | The hints come from nonlinear, multi-timeline or flashback-heavy work; linear features need little of it. | [^opp-124] [^opp-161] [^opp-162] [^opp-166] |
  | Severity | 4 | Errors reach production: coordinators spend hours on continuity reads, and flashbacks are a common day/night mismatch. | [^opp-166] [^opp-168] [^opp-129] |
  | Workaround cost | 4 | Excel timelines, a second real-time outline, and a timeline rebuilt from dialogue cues. | [^opp-166] [^opp-124] [^opp-161] [^opp-129] |
  | Evidence strength | 4 | 14 threads from 2003–2025, from writers, coordinators, supervisors and novelists. | [^opp-128] [^opp-161] [^opp-102] |
  | Novelty | 2 | Chronology views and same-time checks exist in novel-writing tools; story days exist in four screenplay editors; a story-order toggle is in an open pull request. | [^opp-436] [^opp-301] [^opp-262] [^opp-264] [^opp-427] |
  | Fit with conventions | 4 | Scene headings carry a time of day that scheduling software already reads; story days are an established production concept; Celtx already detects "(FLASHBACK)" in headings. | [^opp-369] [^opp-370] [^opp-214] |
  | Feasibility (non-AI) | 3 | Headings give only relative cues and are written inconsistently, so the writer must confirm values. The checks are simple once they do. | [^opp-262] [^opp-369] |
  | **Total** | **23/35** | Frequency, severity and workaround cost score 2/4/4: below the "massive" bar, because frequency is low. | |

  Risks:
  - Scene headings are inconsistent, and CONTINUOUS is ambiguous.
  - Production assigns script days, with the director, as "an important interpretive step".[^opp-369] customapp should keep the writer's story days separate from production's.
  - The checks depend on reliable presence data, including silent characters.
  - OpenDraft's pull request may ship a story-order view soon.[^opp-264]
  - Writers of linear features will rarely open it.

### 3. Storyline gap check (I4) — a narrow extension of existing storyline lanes

- **The hint: what users say (≥3 independent threads, cited).** There are **9 distinct threads (2008–2023): 7 found by slice U, plus 2 found elsewhere in the project**. Six are about screenplays or TV.

  | Year | Who | What they do today | Sources |
  |---|---|---|---|
  | 2008 | TV writer working on index cards | Colour-marks each card by storyline to see whether one storyline is running too long. | [^ui-235] |
  | 2013 | TV and film writer (PRO; Excel outline) | Colours rows by lead character to spot neglected characters and threads that move too slowly. | [^ui-245] |
  | 2015 | Ex-Celtx screenwriter, Scrivener forum | Wants cards grouped in one row per storyline; uses colour columns and Excel meanwhile. | [^opp-135] |
  | 2011–2023 | Writers Stack Exchange (7 answers) | Whiteboard cards with a thread per storyline; a month × character grid; a colour per storyline in a 2023 teen-TV treatment. | [^opp-103] |
  | 2022 | TV writers' rooms (screenwriters' association) | Separate boards for A/B/C episode beats and for season arcs. | [^ui-233] |
  | 2022 | TV writers' assistant (Miro) | A grid of characters × episodes in sticky notes, used to "see where the gaps are". | [^opp-339] |
  | c.2023 | Stage 32 screenwriter | Wants a colour-coded landscape of plot strands on one screen. Replies suggest Excel (strands × scenes), Milanote and Airtable. | [^opp-045] |
  | 2011/2023, 2021 | Novelists, Scrivener forum (2 threads) | Corkboard lanes by label; keyword lines for subplots. | [^opp-141] [^opp-164] |

- **The underlying need.** Writers want to see at a glance whether a storyline has dropped out for too long or is taking too many pages, act by act and episode by episode, and to keep seeing it after each rewrite.
- **Novelty check.** Queries included "storyline(s)", "plotline(s)", "A-story/B-story", "subplot tracker", "plot threads" and "weave". They ran across all 214 site units and 4 broad searches. Storyline lanes are everywhere, and **screen time per plotline already exists**:
  - **Screenplay editors:**
    - OpenDraft's Story Timeline gives each plotline a row and shows its scene count, screen time and beats.[^opp-257]
    - Beat has storyline tags, and a plugin totals page-eighths for each hashtag.[^opp-228][^opp-235]
    - Scrite has Story Tracks.[^opp-249]
    - Final Draft has a STORYLINE tag column.[^fd-101]
    - Offscreen has a Threads grid the writer fills in.[^opp-427]
    - ScreenWeaver claims a per-*character* "hasn't spoken in 15 pages" signal.[^opp-353]
  - **Other tools:**
    - bibisco draws a narrative chart that is dotted where a storyline is absent; its features page says interpretation stays with the writer.[^opp-330][^opp-331]
    - Aeon Timeline has a Subway view.[^opp-309]
    - Scrivener can arrange cards by label.[^opp-312]
    - Plottr's plotlines carry no statistics.[^opp-319]
    - Storyflow, an AI workspace, has subplot lanes including TV A/B/C stories and runners, but gaps are found by eye.[^opp-410]

  **A computed "pages since last seen" for each storyline, with a threshold flag, per act and per episode, was not found in 214 sites / 116 pages checked as of 2026-12-17.** A search snippet for a bibisco marketing page (not opened) suggests it flags storylines that vanish. The features page that was opened leaves interpretation to the writer, so the snippet is treated as unverified.[^opp-331]
- **Closest existing thing and why it falls short.**
  - **OpenDraft's Story Timeline** gives screen time per plotline but no gap metric and no season view.[^opp-257]
  - **bibisco** marks absence visually for prose chapters but leaves the judgement to the writer.[^opp-331]
- **How it would work (non-AI).**
  - The writer tags scenes with one or more storylines (A, B, C, runner or named).
  - For each storyline, customapp computes:
    - total pages (in eighths) and share per act and per episode;
    - "pages since last seen" at every scene;
    - the longest gap;
    - a flag when a gap exceeds a threshold the writer sets.
  - For TV, a season grid of storylines × episodes shows page share. This is the writers' assistant's Miro board, computed.[^opp-339]
  - It reuses Part A's absence engine with a storyline in place of a character. It is arithmetic on tags and page positions.
- **Rubric score and risks.**

  | Dimension | Score | Reasoning | Sources |
  |---|---|---|---|
  | Frequency | 3 | Every outline and draft pass for TV episodes and ensemble features. | [^ui-235] [^ui-233] |
  | Severity | 2 | No draft errors reported; writers judge balance by eye. | [^ui-235] [^opp-045] |
  | Workaround cost | 3 | Coloured cards, Excel grids and Miro boards, redone after each rewrite. | [^ui-235] [^ui-245] [^opp-339] |
  | Evidence strength | 3 | 9 threads from 2008–2023, 6 about screenplays or TV. | [^opp-135] [^opp-103] [^opp-045] |
  | Novelty | 2 | Lanes and per-plotline screen time exist; only the computed gap and the season balance view are unfound. | [^opp-257] [^opp-235] [^opp-331] |
  | Fit with conventions | 4 | A/B/C storylines are a TV convention, but tagging needs the writer's input. | [^ui-233] [^opp-103] |
  | Feasibility (non-AI) | 5 | Tags plus arithmetic, with a precedent in OpenDraft. | [^opp-257] |
  | **Total** | **22/35** | Frequency, severity and workaround cost score 3/2/3: below the "massive" bar. | |

  Risks:
  - It depends on manual tagging, which a Stage 32 writer called micromanaging.[^opp-045]
  - It is a metric, not a workflow.
  - OpenDraft or Beat could add it on top of their existing lanes within days.

## Ideas rejected

| Idea | Verdict | Evidence | Sources |
|---|---|---|---|
| **I3 Page budget: planned vs actual** | **Exists (merged, unreleased) or imminent** | OpenDraft merged per-scene page targets on 2026-12-15. Each scene gets a target in pages (to the nearest eighth); written pages show against it with a bar that turns amber when the scene runs over; acts and sections total their scenes' targets. A whole-draft target already shipped in v2.19.0. Scrivener sets word targets per document and per folder, with live progress and overrun, in words rather than pages. Final Draft's Outline Goals are a plan only; Final Draft 10/11's Story Map showed overruns in red. What remains unclaimed (act-level drift, and beat targets set before scenes exist) is too narrow. Hints: 5 threads. | [^opp-267] [^opp-266] [^opp-259] [^opp-313] [^opp-310] [^fd-101] [^ui-029] |
| **I5 Scene-level draft comparison** | **Exists** | Inkwell's free Screenplay Diff compares two Fountain or FDX drafts scene by scene. It reports added, removed, moved and changed scenes, with scene-number shifts, the change in words per scene, speaking characters, locations and day/night. ScreenWeaver's free Script Draft Compare splits drafts at scene headings and keeps a moved scene as one scene. OpenDraft's compare summary lists the scenes and characters affected. Crew tools (Filmustage, Scriptation) report scene changes. Only the per-scene page change, act-break movement and merge/split detection are unclaimed. Only 2–3 hints asked for scene-level comparison at all. | [^opp-416] [^opp-354] [^opp-260] [^opp-367] [^opp-363] [^opp-136] [^opp-165] [^opp-129] |
| **I6 Who-knows-what / reveal tracker** | **Claimed elsewhere, and the evidence is weak** | ScreenWeaver's AI-branded page (mechanism unstated) claims to track "who knows which secret": "Move a reveal earlier and three scenes still assume the characters do not know yet". Jenova's AI agent remembers what each character knows. Offscreen tracks what has been revealed so far. The novel-writing tools Novelium, Storello and NovelGPT (AI) claim it. OpenDraft's unreleased grid has a free-text "knows" note for each scene × character. Only 3 hint threads exist, and only 1 is from a screenwriter. | [^opp-351] [^opp-505] [^opp-427] [^opp-401] [^opp-437] [^opp-435] [^opp-268] [^opp-153] [^opp-163] [^opp-164] |
| **I7 Script-derived interaction view, as a stand-alone idea** | **Exists** | Ships in OpenDraft, Offscreen and a Beat plugin; see Part A. | [^opp-259] [^opp-427] [^opp-234] |
| **Plan and script as one live object** (cluster B, 17 threads, mostly from task 03) | **Not formed into an idea: it exists** | Arc Studio's Plot Board syncs with its Outline view. Story Architect's corkboard is synced with the script text. Causality's whiteboard updates the script. | [^edge-108] [^edge-130] [^ui-122] |
| **Continuity of props, wardrobe and injuries** (cluster G, 5 threads, mostly production roles) | **Partly exists; folded into idea 2** | OpenDraft flags costume changes within a story day. ScreenWeaver claims states for props and injuries (AI-branded). The hints come from coordinators and supervisors, who work downstream of the writer. | [^opp-262] [^opp-351] [^opp-129] [^opp-166] [^opp-168] |
| **Below the 3-thread bar** | **Not enough evidence** | Listing one character's dialogue, or two side by side, to keep a voice consistent (1 thread). A story bible linked to the script (2). A series/episode hierarchy (2 or fewer). Alternate versions of one scene (1). | [^opp-140] [^opp-144] [^opp-167] [^opp-119] |
| **Needs AI** | **Out of scope** | Resolving prose pronouns ("she", "the girl") to characters needs language processing. In screenplays, character cues make presence deterministic, so Part A does not need it. | [^opp-139] |

## Limitations

- **No Reddit.** r/Screenwriting could not be read: a login wall was re-confirmed on 2026-12-16. Demand there is unmeasured. Hints come instead from:
  - Writers Stack Exchange;
  - the Scrivener forum;
  - Stage 32;
  - Hacker News;
  - GitHub issue trackers;
  - task 03's app-store reviews;
  - professional newsletters, guild columns and interviews.
- **Sample bias.**
  - Novelists are over-represented on Writers Stack Exchange and the Scrivener forum: 12 of the 14 relationship-map threads come from novelists or worldbuilders.
  - Some Writers Stack Exchange answers are vendor self-promotion.[^opp-006][^opp-007]
  - GitHub posters are users of open-source apps.
  - Claims of professional credits were not verified.
  - Stage 32 dates are approximate (pages show "3 years ago").
  - The professional voices on chronology and continuity are coordinators and supervisors, who work downstream of the writer.[^opp-128][^opp-129][^opp-168]
- **Gaps in the novelty check.**
  - The shared web-search budget ran out twice. From Scripto onward in G1, and for the last seven G2 sites, sites were checked through their own feature pages, manuals, help indexes and GitHub only.
  - Some sites could not be read:
    - Writers Store's product search returned HTTP 429.[^opp-276]
    - StudioBinder's help centre was blocked.[^opp-219][^opp-220]
    - World Anvil was blocked.[^opp-024][^opp-025][^opp-336]
    - WriteSeen renders only with JavaScript.[^opp-376]
    - Arc Studio's request board sat behind a Cloudflare challenge.
    - Notion, Airtable and Squibler template pages showed no feature text.
  - For 14 low-relevance G3 sites the search tool returned only pages from other domains, so "no match" there is weak.
  - Two leads remain unassessed:
    - **ScriptNoted**, a possible notes-tracking product that matters for idea 1, was unreachable.[^opp-504]
    - PlotWeaver was blocked.[^opp-503]
- **Vendor claims were not verified in the apps.** The project's read-only rule (no sign-ups, trials or downloads) means the Offscreen, ScreenWeaver, Laper, Novelium, StoryOS, NovelGPT and Storello findings are store-listing or marketing claims.
- **The market is moving fast.** OpenDraft merged PDF-notes import, per-scene page targets and a character-arc grid after its latest release, and has a story-order pull request open.[^opp-269][^opp-264] All novelty verdicts are dated 2026-12-17.
- **Date range.** Hints span 2003–2025; craft sources span 2008–2026; the novelty check reflects 2026-12-17.
- **No usage data** was found for any relationship, presence or notes feature. All impact scores are judgements tied to the cited evidence.
- **Instruction-like web content.** LivingWriter's version-history guide contains a block addressed to AI agents.[^opp-327] It was ignored.

## Footnotes

[^opp-002]: The Writers Store (John Truby) — "The Character Web" (blog). https://www.writersstore.com/blogs/news/the-character-web · Tier T2 · accessed 2026-12-17 · applies to: dated 2020-11-24
[^opp-005]: Writers Stack Exchange — "Software for developing and organizing characters" (forum-thread). https://writing.stackexchange.com/questions/8938/software-for-developing-and-organizing-characters · Tier T3 · accessed 2026-12-17 · applies to: dated 2013-09-19
[^opp-006]: Writers Stack Exchange — "Character Relationship Mapping Software" (forum-thread). https://writing.stackexchange.com/questions/24296/character-relationship-mapping-software · Tier T3 · accessed 2026-12-17 · applies to: dated 2016-08-24
[^opp-007]: Writers Stack Exchange — "Searching for character relation map software" (forum-thread). https://writing.stackexchange.com/questions/31436/searching-for-character-relation-map-software · Tier T3 · accessed 2026-12-17 · applies to: dated 2017-11-13
[^opp-008]: Writers Stack Exchange — "organising complex networks" (forum-thread). https://writing.stackexchange.com/questions/38792/organising-complex-networks · Tier T3 · accessed 2026-12-17 · applies to: dated 2018-09-09
[^opp-011]: Writers Stack Exchange — "Does IDE-like writers' software exist?" (forum-thread). https://writing.stackexchange.com/questions/45094/does-ide-like-writers-software-exist · Tier T3 · accessed 2026-12-17 · applies to: dated 2019-05-10
[^opp-015]: Stanford CS (student project; author names not in PDF text) — "Extraction and Analysis of Character Interaction Networks From Plays and Movies" (other). https://cs.stanford.edu/~csuen/projects/Extraction%20and%20Analysis%20of%20Character%20Interaction%20Networks%20From%20Plays%20and%20Movies.pdf · Tier T2 · accessed 2026-12-17 · applies to: undated
[^opp-019]: Moviegalaxies (Kaminski; Schober; Zastupailo) — "Moviegalaxies — home" (other). https://moviegalaxies.com/ · Tier T2 · accessed 2026-12-17 · applies to: undated
[^opp-021]: Moviegalaxies — "How the networks are made (Method)" (other). https://moviegalaxies.com/method · Tier T2 · accessed 2026-12-17 · applies to: undated
[^opp-022]: Kanka (Owlchester) — "Relations (Kanka documentation)" (support-article). https://docs.kanka.io/en/latest/features/relations.html · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-023]: Kanka — "Living web (Kanka learn guide)" (blog). https://kanka.io/learn/living-web · Tier T1 · accessed 2026-12-17 · applies to: dated 2026-04-10
[^opp-024]: World Anvil — "Diplomacy Webs (World Anvil Codex)" (support-article). https://www.worldanvil.com/w/WorldAnvilCodex/a/diplomacy-webs · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-025]: World Anvil — "Make family trees (World Anvil feature page)" (product-page). https://www.worldanvil.com/features/family-trees · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-027]: Obsidian community (plugin author) — "Character Relation Helper (Obsidian community plugin)" (competitor-page). https://community.obsidian.md/plugins/character-relation-helper · Tier T3 · accessed 2026-12-17 · applies to: undated
[^opp-028]: Obsidian community (plugin author) — "StoryLine (Obsidian community plugin)" (competitor-page). https://community.obsidian.md/plugins/storyline · Tier T3 · accessed 2026-12-17 · applies to: undated
[^opp-029]: Milanote — "Character Relationship Map template" (product-page). https://milanote.com/templates/creative-writing/character-relationship-map · Tier T4 · accessed 2026-12-17 · applies to: undated
[^opp-030]: Scrite — "Notebook revamped" (blog). https://www.scrite.io/notebook-revamped · Tier T1 · accessed 2026-12-17 · applies to: Scrite v0.7 beta onward (post dated 2021-07-24)
[^opp-031]: Literature & Latte forum — "Visually Characters Relationship Map" (forum-thread). https://forum.literatureandlatte.com/t/visually-characters-relationship-map/127695 · Tier T3 · accessed 2026-12-17 · applies to: dated 2022-04-28
[^opp-034]: Literature & Latte forum — "3D Character Dialogue Mapping" (forum-thread). https://forum.literatureandlatte.com/t/3d-character-dialogue-mapping/37447 · Tier T3 · accessed 2026-12-17 · applies to: dated 2017-08-06
[^opp-035]: Literature & Latte forum — "Corkboard Relations" (forum-thread). https://forum.literatureandlatte.com/t/corkboard-relations/126318 · Tier T3 · accessed 2026-12-17 · applies to: dated 2022-02-16
[^opp-037]: Final Draft blog — "'Euphoria' and How to Write a TV Ensemble That Shines" (blog). https://www.finaldraft.com/blog/euphoria-and-how-to-write-a-tv-ensemble-that-shines · Tier T1 · accessed 2026-12-17 · applies to: dated 2026-04-10
[^opp-039]: GitHub (teriflix/scrite issue tracker) — "[0.5.0 All] Export character relationship graph to PDF" (forum-thread). https://github.com/teriflix/scrite/issues/186 · Tier T3 · accessed 2026-12-17 · applies to: dated 2020-10-17
[^opp-040]: GitHub (story-apps/starc issue tracker) — "Mindmap: Circular connections, groups inside/overlapping groups" (forum-thread). https://github.com/story-apps/starc/issues/207 · Tier T3 · accessed 2026-12-17 · applies to: dated 2023-12-27
[^opp-041]: StudioBinder (David Adam Ettedgui) — "Character Map (blog)" (blog). https://www.studiobinder.com/blog/character-map/ · Tier T2 · accessed 2026-12-17 · applies to: dated 2026-12-10
[^opp-044]: Goodreads (Larry Brooks blog mirror of storyfix.com) — "Improving Your Fiction: The Relationship Chart – Part 1 (Art Holcomb guest post; Storyfix mirror)" (blog). https://www.goodreads.com/author_blog_posts/4722144-improving-your-fiction-the-relationship-chart-part-1 · Tier T2 · accessed 2026-12-17 · applies to: dated 2013-08-19
[^opp-045]: Stage 32 — "Tracking Multiple Plot Lines (Stage 32 screenwriting lounge)" (forum-thread). https://stage32.com/lounge/screenwriting/Tracking-Multiple-Plot-Lines · Tier T3 · accessed 2026-12-17 · applies to: dated ~2023 (page shows '3 years ago')
[^opp-047]: arXiv (Bost; Labatut; Gueye; Linarès; Springer chapter 2018) — "Extraction and Analysis of Dynamic Conversational Networks from TV Series" (other). https://arxiv.org/abs/1805.06782 · Tier T2 · accessed 2026-12-17 · applies to: dated 2018-05-16
[^opp-048]: Script Magazine (Drew Yanno) — "Column D: Writing Your Main Character – Have You Seen This Man?" (blog). https://scriptmag.com/features/column-d-writing-main-character-seen-man · Tier T2 · accessed 2026-12-17 · applies to: dated 2014-12-10
[^opp-050]: Script Reader Pro — "Why Creating a Character Bio Isn't a Great Starting Point" (blog). https://www.scriptreaderpro.com/character-bio/ · Tier T2 · accessed 2026-12-17 · applies to: dated 2015-03-02 (updated 2019-12-21)
[^opp-051]: British Comedy Guide forum — "Character biographies (BCG forum thread)" (forum-thread). https://www.comedy.co.uk/forums/thread/31291/ · Tier T3 · accessed 2026-12-17 · applies to: dated 2015-01-01
[^opp-052]: Reedsy (Martin Cavannagh) — "Campfire Write review" (review). https://reedsy.com/blog/guide/book-writing-software/campfire-write-review/ · Tier T2 · accessed 2026-12-17 · applies to: dated 2026-06-02 (last updated)
[^opp-053]: Mythic Scribes (L. James Rice) — "Review of Campfire Pro Writing Software" (review). https://mythicscribes.com/reviews/campfire-pro/ · Tier T2 · accessed 2026-12-17 · applies to: undated
[^opp-054]: nerdymovie blog (David Joyner) — "Parsing fountain files (blog archive March 2014)" (blog). https://nerdymovie.blogspot.com/2014/03 · Tier T3 · accessed 2026-12-17 · applies to: dated 2014-03-11
[^opp-057]: WriteO — "Relationship map (WriteO feature page)" (competitor-page). https://www.writeo.app/features/relationship-map · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-059]: Proteus Technologies (OpenDraft) — "Characters (OpenDraft user manual)" (manual). https://proteus-technologies-private-limited.github.io/OpenDraft/user-manual/characters.html · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft v2.19.0
[^opp-060]: Creative Screenwriting (staff writer) — "Writing the Ensemble Cast: A Screenwriter's Guide to Balancing Multiple Characters" (blog). https://www.creativescreenwriting.com/cswcms/mastering-writing-the-ensemble-cast-a-screenwriters-guide-to-balancing-multiple-characters/ · Tier T2 · accessed 2026-12-17 · applies to: dated 2025-10-14
[^opp-061]: Final Draft blog (Edwin Cannistraci) — "4 Tips to Never Forget Your Protagonist" (blog). https://www.finaldraft.com/blog/4-tips-to-never-forget-your-protagonist · Tier T1 · accessed 2026-12-17 · applies to: dated 2025-09-05
[^opp-062]: arXiv (Srivastava; Chaturvedi; Mitchell; AAAI 2016) — "Inferring Interpersonal Relations in Narrative Summaries" (other). https://arxiv.org/abs/1512.00112 · Tier T2 · accessed 2026-12-17 · applies to: dated 2015-12-01
[^opp-102]: Writing Stack Exchange — "Is there any good time-line software out there?" (forum-thread). https://writing.stackexchange.com/questions/2082/is-there-any-good-time-line-software-out-there · Tier T3 · accessed 2026-12-17 · applies to: dated 2011-03-20
[^opp-103]: Writing Stack Exchange — "Keeping track of multiple plot lines" (forum-thread). https://writing.stackexchange.com/questions/1750/keeping-track-of-multiple-plot-lines · Tier T3 · accessed 2026-12-17 · applies to: dated 2011-02-24
[^opp-104]: Writing Stack Exchange — "How do you keep track of character timelines?" (forum-thread). https://writing.stackexchange.com/questions/56572/how-do-you-keep-track-of-character-timelines · Tier T3 · accessed 2026-12-17 · applies to: dated 2021-07-22
[^opp-105]: The Rouge Wave (blog) — "Do you neglect important people in your script? (guest post)" (blog). https://rougewave.blogspot.com/2008/07/do-you-neglect-important-people-in-your.html · Tier T2 · accessed 2026-12-17 · applies to: dated 2008-07-11
[^opp-109]: Stack Exchange — "Writing Stack Exchange API searches (screenwriting tag + general tracking queries)" (other). https://api.stackexchange.com/2.3/search/advanced?site=writing&tagged=screenwriting · Tier T3 · accessed 2026-12-17 · applies to: undated
[^opp-110]: Hacker News — "Hacker News Algolia searches (8 queries)" (other). https://hn.algolia.com/api/v1/search?query=screenplay%20git · Tier T3 · accessed 2026-12-17 · applies to: undated
[^opp-118]: GitHub (Scrite) — "[0.1.3] Tag notes against each scene (Scrite issue #14)" (forum-thread). https://github.com/teriflix/scrite/issues/14 · Tier T3 · accessed 2026-12-17 · applies to: dated 2020-04-02
[^opp-119]: GitHub (Scrite) — "Same Scene, Different content (Scrite issue #151)" (forum-thread). https://github.com/teriflix/scrite/issues/151 · Tier T3 · accessed 2026-12-17 · applies to: dated 2020-07-18
[^opp-120]: GitHub (Scrite) — "[0.4.16 All] Icon to highlight scenes with notes in the Notebook tab (Scrite issue #163)" (forum-thread). https://github.com/teriflix/scrite/issues/163 · Tier T3 · accessed 2026-12-17 · applies to: dated 2020-09-03
[^opp-122]: GitHub — "GitHub issue searches (Beat/Scrite/afterwriting/BetterFountain x timeline/notes/compare)" (other). https://api.github.com/search/issues?q=repo:ifrost/afterwriting-labs+compare · Tier T3 · accessed 2026-12-17 · applies to: undated
[^opp-123]: John August (johnaugust.com) — "Should I include a list of characters?" (blog). https://johnaugust.com/?p=3607 · Tier T2 · accessed 2026-12-17 · applies to: dated 2009-09-23
[^opp-124]: Stage 32 Screenwriting Lounge — "Screenwriting: Overlapping timelines in a script" (forum-thread). https://www.stage32.com/lounge/screenwriting/Overlapping-timelines-in-a-script · Tier T3 · accessed 2026-12-17 · applies to: dated c.2022 (page shows '4 years ago')
[^opp-125]: Stage 32 Screenwriting Lounge — "Screenwriting: In the Middle of a Script Rewrite" (forum-thread). https://www.stage32.com/post/3894808045158409429 · Tier T3 · accessed 2026-12-17 · applies to: dated c.2025 (page shows '1 year ago')
[^opp-126]: Hollyweird (Colby Day newsletter) — "How to take notes (and when to take them)" (blog). https://hollyweird.colbyday.com/p/how-to-take-notes-and-when-to-take · Tier T2 · accessed 2026-12-17 · applies to: dated 2025-09-05
[^opp-127]: Lauren Greenwood (Substack) — "Here We Go Again: Writing the 2nd Draft" (blog). https://lsgreenwood.substack.com/p/here-we-go-again-writing-the-2nd · Tier T2 · accessed 2026-12-17 · applies to: dated 2025-05-19
[^opp-128]: No Film School — "Why Script Coordinator Is the Most Important Job You've Never Heard Of" (blog). https://nofilmschool.com/why-script-coordinator-most-important-job · Tier T2 · accessed 2026-12-17 · applies to: dated 2021-12-30
[^opp-129]: Script Magazine — "STORY BROADS: Script Supervisor and Script Coordinator - Who is Keeping the Integrity of Your Script on Set?" (blog). https://scriptmag.com/features/story-broads-keeping-integrity-script-set · Tier T2 · accessed 2026-12-17 · applies to: dated 2017-01-18
[^opp-134]: Literature & Latte forum — "Organising Multiple Timelines" (forum-thread). https://forum.literatureandlatte.com/t/organising-multiple-timelines/94236 · Tier T3 · accessed 2026-12-17 · applies to: dated 2021-01-19
[^opp-135]: Literature & Latte forum — "Scene Numbering / Plot or Storyline View in Corkboard" (forum-thread). https://forum.literatureandlatte.com/t/scene-numbering-plot-or-storyline-view-in-corkboard/30912 · Tier T3 · accessed 2026-12-17 · applies to: dated 2015-08-04
[^opp-136]: Literature & Latte forum — "Workflow - overlaying changed FDX back into Scrivener" (forum-thread). https://forum.literatureandlatte.com/t/workflow-overlaying-changed-fdx-back-into-scrivener/32826 · Tier T3 · accessed 2026-12-17 · applies to: dated 2016-03-06
[^opp-138]: Literature & Latte forum — "Character Smartfolder" (forum-thread). https://forum.literatureandlatte.com/t/character-smartfolder/5174 · Tier T3 · accessed 2026-12-17 · applies to: dated 2009-01-25
[^opp-139]: Literature & Latte forum — "Auto Character Detection" (forum-thread). https://forum.literatureandlatte.com/t/auto-character-detection/37202 · Tier T3 · accessed 2026-12-17 · applies to: dated 2017-06-23
[^opp-140]: Literature & Latte forum — "Character Dialog List" (forum-thread). https://forum.literatureandlatte.com/t/character-dialog-list/3650 · Tier T3 · accessed 2026-12-17 · applies to: dated 2008-03-28
[^opp-141]: Literature & Latte forum — "Timeline Mode" (forum-thread). https://forum.literatureandlatte.com/t/timeline-mode/15873 · Tier T3 · accessed 2026-12-17 · applies to: dated 2011-11-28
[^opp-143]: Literature & Latte forum — "Literature & Latte forum searches (8 queries)" (other). https://forum.literatureandlatte.com/search.json?q=screenplay%20timeline · Tier T3 · accessed 2026-12-17 · applies to: undated
[^opp-144]: John August (johnaugust.com) — "Using a wiki to outline a screenplay" (blog). https://johnaugust.com/?p=7800 · Tier T2 · accessed 2026-12-17 · applies to: dated 2012-01-13
[^opp-145]: Writers Guild of America West — "Behind the Tweets: 'Rewrite Map'" (blog). https://www.wga.org/news-events/news/connect/3-11-22/behind-the-tweets-rewrite-map · Tier T2 · accessed 2026-12-17 · applies to: dated 2022-03-11
[^opp-150]: GitHub (KIT Scenarist) — "Character Arc vs Order of Reveal to the Audience (KIT Scenarist issue #960)" (forum-thread). https://github.com/dimkanovikov/KITScenarist/issues/960 · Tier T3 · accessed 2026-12-17 · applies to: dated 2022-01-01
[^opp-151]: GitHub (KIT Scenarist) — "Statistics by Act (KIT Scenarist issue #962)" (forum-thread). https://github.com/dimkanovikov/KITScenarist/issues/962 · Tier T3 · accessed 2026-12-17 · applies to: dated 2022-01-08
[^opp-152]: GitHub (Story Architect/Starc) — "Two corkboards - character arc and (the current) story presentation arc (Story Architect issue #109)" (forum-thread). https://github.com/story-apps/starc/issues/109 · Tier T3 · accessed 2026-12-17 · applies to: dated 2023-05-15
[^opp-153]: GitHub (Story Architect/Starc) — "Character Fact/Prop Timeline (Story Architect issue #111)" (forum-thread). https://github.com/story-apps/starc/issues/111 · Tier T3 · accessed 2026-12-17 · applies to: dated 2023-05-17
[^opp-156]: GitHub — "GitHub issue searches (Story Architect x timeline/notes/compare; KIT Scenarist x timeline/version)" (other). https://api.github.com/search/issues?q=repo:story-apps/starc+timeline · Tier T3 · accessed 2026-12-17 · applies to: undated
[^opp-161]: John August (johnaugust.com) — "Linear writing for non-linear films" (blog). https://johnaugust.com/?p=159 · Tier T2 · accessed 2026-12-17 · applies to: dated 2007-07-03 (originally 2003)
[^opp-162]: Stage 32 Screenwriting Lounge — "Screenwriting: Writing Nonlinear Scripts" (forum-thread). https://stage32.com/post/3700976540188683781 · Tier T3 · accessed 2026-12-17 · applies to: dated c.2024 (page shows '2 years ago')
[^opp-163]: Literature & Latte forum — "Keeping track of inline info dumps" (forum-thread). https://forum.literatureandlatte.com/t/keeping-track-of-inline-info-dumps/145245 · Tier T3 · accessed 2026-12-17 · applies to: dated 2025-01-13
[^opp-164]: Literature & Latte forum — "Multi-Labels/character lines" (forum-thread). https://forum.literatureandlatte.com/t/multi-labels-character-lines/94532 · Tier T3 · accessed 2026-12-17 · applies to: dated 2021-02-06
[^opp-165]: Literature & Latte forum — "Scrivener and git (or github)" (forum-thread). https://forum.literatureandlatte.com/t/scrivener-and-git-or-github/51085 · Tier T3 · accessed 2026-12-17 · applies to: dated 2020-08-14
[^opp-166]: SoCreate (blog) — "A Day in the Life of a Script Coordinator" (blog). https://www.socreate.it/en/blogs/screenwriting/a-day-in-the-life-of-a-script-coordinator · Tier T4 · accessed 2026-12-17 · applies to: dated 2022-03-22
[^opp-167]: Inneresting (Quote-Unquote Apps newsletter) — "Inneresting 96" (blog). https://inneresting.substack.com/p/2556936_inneresting-96?s=w · Tier T2 · accessed 2026-12-17 · applies to: dated 2022-04-08
[^opp-168]: Script Magazine — "IT DEPENDS: Screenwriters' Secret Friend, the Script Supervisor" (blog). https://scriptmag.com/filmmaking/it-depends-screenwriters-secret-friend-the-script-supervisor · Tier T2 · accessed 2026-12-17 · applies to: dated 2019-11-14
[^opp-200]: Final Draft (Cast & Crew) — "Final Draft Help Center article search (API) — 17 queries" (other). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?locale=en-us&per_page=25&query=timeline · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-201]: Final Draft (blog) — "3 Tweaks to Un-Muck Your Script Notes Process - Part 2" (blog). https://www.finaldraft.com/blog/3-tweaks-to-un-muck-your-script-notes-process-part-2 · Tier T1 · accessed 2026-12-17 · applies to: dated 2025-09-05
[^opp-202]: Final Draft (blog) — "How to Apply Script Notes without Losing Your Voice" (blog). https://www.finaldraft.com/blog/how-to-take-script-notes-without-losing-your-voice · Tier T1 · accessed 2026-12-17 · applies to: dated 2026-06-09
[^opp-204]: GCC Productions Inc. (Fade In) — "Fade In Knowledge Base search (8 queries)" (other). https://www.fadeinpro.com/kb/?action=search&search=timeline&submit=Search · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-205]: WriterDuet — "WriterDuet Knowledgebase search (12 queries)" (other). https://writerduet.helpscoutdocs.com/search?query=timeline · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-210]: Arc Studio — "Script Reports" (support-article). https://help.arcstudiopro.com/guides/script-reports · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-212]: Celtx — "Celtx Help Center article search (API) — 15 queries" (other). https://support.celtx.com/api/v2/help_center/articles/search.json?per_page=25&query=timeline · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-213]: Celtx — "Dramatic Days" (support-article). https://support.celtx.com/hc/en-us/articles/218880738-Dramatic-Days · Tier T1 · accessed 2026-12-17 · applies to: dated 2023-09-29
[^opp-214]: Celtx — "Manage Flashbacks" (support-article). https://support.celtx.com/hc/en-us/articles/219387027-Manage-Flashbacks · Tier T1 · accessed 2026-12-17 · applies to: dated 2024-03-26
[^opp-215]: Celtx — "Setting Goals and Using Script Insights to Help You Write" (support-article). https://support.celtx.com/hc/en-us/articles/219189747-Setting-Goals-and-Using-Script-Insights-to-Help-You-Write · Tier T1 · accessed 2026-12-17 · applies to: dated 2024-01-15
[^opp-219]: StudioBinder — "StudioBinder Help Center search (8 queries) — blocked" (other). https://support.studiobinder.com/en/?q=story+day · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-220]: StudioBinder — "How to import a revised script via breakdowns — blocked" (support-article). https://support.studiobinder.com/en/articles/11654856-how-to-import-a-revised-script-via-breakdowns · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-224]: Quote-Unquote Apps (blog) — "See Your Screenplay's Structure at a Glance" (blog). https://blog.quoteunquoteapps.com/see-the-bigger-picture-with-highland-pros-overview-feature/ · Tier T1 · accessed 2026-12-17 · applies to: dated 2025-05-15
[^opp-228]: Lauri-Matti Parppei (Beat) — "Beats/Storylines" (manual). https://www.beat-app.fi/docs/what-is-fountain/advanced-features/storylines/ · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-234]: Lauri-Matti Parppei (GitHub) — "Character Connections plugin.js (v1.1)" (other). https://api.github.com/repos/lmparppei/BeatPlugins/contents/Plugins/Character%20Connections.beatPlugin/plugin.js · Tier T1 · accessed 2026-12-17 · applies to: Beat plugin Character Connections v1.1 (single commit 2024-11-07)
[^opp-235]: Ray Crist (Beat plugin library on GitHub) — "Map Appearances by Scene README" (other). https://api.github.com/repos/lmparppei/BeatPlugins/contents/Plugins/Map%20Appearances%20by%20Scene.beatPlugin/README.md · Tier T2 · accessed 2026-12-17 · applies to: Beat plugin Map Appearances by Scene (commits 2026-07-11)
[^opp-236]: Jürgen Heimüller (Beat plugin library on GitHub) — "Review Manager readme (v0.98a)" (other). https://api.github.com/repos/lmparppei/BeatPlugins/contents/Plugins/Review%20Manager.beatPlugin/readme.txt · Tier T2 · accessed 2026-12-17 · applies to: Beat plugin Review Manager v0.98a (commits 2026-03-17 to 2026-11-25)
[^opp-237]: Lauri-Matti Parppei (GitHub) — "BeatPlugins commit history per plugin (GitHub API)" (other). https://api.github.com/repos/lmparppei/BeatPlugins/commits?path=Plugins/Character%20Connections.beatPlugin · Tier T1 · accessed 2026-12-17 · applies to: Beat plugin library commit history as of 2026-12-17
[^opp-238]: GitHub — "GitHub issue search lmparppei/Beat (12 queries)" (other). https://api.github.com/search/issues?q=repo:lmparppei/Beat+timeline · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-239]: GitHub — "GitHub issue search trelby/trelby (6 queries)" (other). https://api.github.com/search/issues?q=repo:trelby/trelby+timeline · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-243]: Story Apps / Nocodo — "How to make a story beat sheet" (support-article). https://starc.app/help/beat-sheet/ · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-245]: Story Apps (blog) — "Story Architect 0.4.3" (release-notes). https://starc.app/blog/2023-02-28/ · Tier T1 · accessed 2026-12-17 · applies to: Story Architect 0.4.3 (2023-02-28)
[^opp-247]: GitHub — "GitHub issue search dimkanovikov/KITScenarist (9 queries)" (other). https://api.github.com/search/issues?q=repo:dimkanovikov/KITScenarist+timeline · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-249]: TERIFLIX (Scrite) — "Screenplay Tab - Scrite User Guide" (manual). https://www.scrite.io/docs/userguide/screenplay/ · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-250]: TERIFLIX (Scrite) — "Reports - Scrite User Guide" (manual). https://www.scrite.io/docs/userguide/reports/ · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-251]: GitHub — "GitHub issue search teriflix/scrite (12 queries)" (other). https://api.github.com/search/issues?q=repo:teriflix/scrite+timeline · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-252]: Write Brothers (screenplay.com) — "Write Brothers tech support article search (API) — 15 queries" (other). https://techsupport.screenplay.com/api/v2/help_center/articles/search.json?per_page=25&query=timeline · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-254]: Write Brothers (screenplay.com) — "What's New in Movie Magic Screenwriter 6.8" (release-notes). https://techsupport.screenplay.com/hc/en-us/articles/47927672438029-What-s-New-in-Movie-Magic-Screenwriter-6-8 · Tier T1 · accessed 2026-12-17 · applies to: Movie Magic Screenwriter 6.8 (2026-12-09)
[^opp-257]: Proteus Technologies (OpenDraft) — "Beat Board - OpenDraft User Manual (v2.19.0)" (manual). https://open-draft.com/user-manual/beat-board.html · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft v2.19.0
[^opp-258]: Proteus Technologies (OpenDraft) — "Characters - OpenDraft User Manual (v2.19.0)" (manual). https://open-draft.com/user-manual/characters.html · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft v2.19.0
[^opp-259]: Proteus Technologies (OpenDraft) — "Script Statistics - OpenDraft User Manual (v2.19.0)" (manual). https://open-draft.com/user-manual/script-statistics.html · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft v2.19.0 (released 2026-12-11)
[^opp-260]: Proteus Technologies (OpenDraft) — "Version History - OpenDraft User Manual (v2.19.0)" (manual). https://open-draft.com/user-manual/version-history.html · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft v2.19.0
[^opp-261]: Proteus Technologies (OpenDraft) — "Script Notes - OpenDraft User Manual (v2.19.0)" (manual). https://open-draft.com/user-manual/script-notes.html · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft v2.19.0
[^opp-262]: Proteus Technologies (OpenDraft) — "Scene Details - OpenDraft User Manual (v2.19.0)" (manual). https://open-draft.com/user-manual/scene-details.html · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft v2.19.0
[^opp-263]: GitHub — "GitHub issue/PR search Proteus-Technologies-Private-Limited/OpenDraft (10 queries)" (other). https://api.github.com/search/issues?q=repo:Proteus-Technologies-Private-Limited/OpenDraft+chronolog · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-264]: Proteus Technologies (OpenDraft GitHub) — "Story Timeline: cause and effect, story order, its own window and a guide (OpenDraft PR #461)" (other). https://github.com/Proteus-Technologies-Private-Limited/OpenDraft/pull/461 · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft PR #461, open and not merged as of 2026-12-17
[^opp-265]: Proteus Technologies (OpenDraft GitHub) — "Import notes from a marked-up PDF (OpenDraft PR #429)" (other). https://github.com/Proteus-Technologies-Private-Limited/OpenDraft/pull/429 · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft PR #429, merged 2026-12-13, not in a release as of 2026-12-17
[^opp-266]: Proteus Technologies (OpenDraft GitHub) — "Focus Mode extras, Bechdel test report and per-scene page targets (OpenDraft PR #440)" (other). https://github.com/Proteus-Technologies-Private-Limited/OpenDraft/pull/440 · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft PR #440, merged 2026-12-15, not in a release as of 2026-12-17
[^opp-267]: softwaregames1 via OpenDraft GitHub — "Focus Mode extras, Bechdel test report and per-scene page targets (OpenDraft PR #400)" (other). https://github.com/Proteus-Technologies-Private-Limited/OpenDraft/pull/400 · Tier T2 · accessed 2026-12-17 · applies to: OpenDraft PR #400 (carried by #440), merged 2026-12-15, not in a release as of 2026-12-17
[^opp-268]: Proteus Technologies (OpenDraft GitHub) — "Add character arc tracker and story bible (OpenDraft PR #401)" (other). https://github.com/Proteus-Technologies-Private-Limited/OpenDraft/pull/401 · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft PR #401, merged 2026-12-15, not in a release as of 2026-12-17
[^opp-269]: Proteus Technologies (OpenDraft GitHub) — "OpenDraft releases + PR merge status (GitHub API)" (other). https://api.github.com/repos/Proteus-Technologies-Private-Limited/OpenDraft/releases · Tier T1 · accessed 2026-12-17 · applies to: OpenDraft releases to v2.19.0 (2026-12-11) and PR merge status as of 2026-12-17
[^opp-276]: The Writers Store — "Writers Store product search (4 queries) — blocked" (other). https://www.writersstore.com/search?q=timeline&type=product · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-301]: Aeon Timeline — "Work Out Dates, Ages, and 'Story Math' (guide)" (support-article). https://www.aeontimeline.com/guides/story/work-out-dates-ages-and-story-math · Tier T1 · accessed 2026-12-17 · applies to: dated undated (footer 2026)
[^opp-302]: Aeon Timeline — "Storytelling with Narrative View (feature page)" (product-page). https://www.aeontimeline.com/features/narrative-storytelling · Tier T1 · accessed 2026-12-17 · applies to: dated undated
[^opp-306]: Aeon Timeline forum — "Multiple Timelines: Story Date, Historical Date, Page Number (Feature Requests)" (forum-thread). https://forum.aeontimeline.com/t/multiple-timelines-story-date-historical-date-page-number-for-novels-screenplays-etc/3707 · Tier T3 · accessed 2026-12-17 · applies to: dated 2026-07-06 to 2026-07-23
[^opp-309]: Aeon Timeline — "Track Story Arcs or Plotlines (guide)" (support-article). https://www.aeontimeline.com/guides/story/track-story-arcs-or-plotlines · Tier T1 · accessed 2026-12-17 · applies to: dated undated
[^opp-310]: Literature & Latte (blog) — "7 Ways to View Word Counts in Scrivener Projects" (blog). https://www.literatureandlatte.com/blog/7-ways-to-view-word-counts-in-scrivener-projects · Tier T1 · accessed 2026-12-17 · applies to: dated 2025-08-13
[^opp-312]: Literature & Latte (blog; Kirk McElhearn) — "Keep Track of Point-of-View Characters and Timelines in Scrivener's Corkboard" (blog). https://www.literatureandlatte.com/blog/keep-track-of-point-of-view-characters-and-timelines-in-scriveners-corkboard · Tier T1 · accessed 2026-12-17 · applies to: dated 2025-10-29
[^opp-313]: Literature & Latte Forums — "Target goal and overrun on folders? (forum)" (forum-thread). https://forum.literatureandlatte.com/t/target-goal-and-overrun-on-folders/122996 · Tier T3 · accessed 2026-12-17 · applies to: dated 2021-09-24 to 2021-11-28
[^opp-316]: Plottr — "Changelog" (release-notes). https://plottr.com/changelog/ · Tier T1 · accessed 2026-12-17 · applies to: Plottr changelog to v2026-10-08
[^opp-319]: Plottr — "Timeline - Plotlines (Knowledge Base)" (support-article). https://docs.plottr.com/article/56-timeline-plotlines · Tier T1 · accessed 2026-12-17 · applies to: dated 2024-07-03 (updated)
[^opp-327]: LivingWriter — "Version History (LivingWriter guides)" (support-article). https://guides.livingwriter.com/desktop-app-+-web-version/version-history-1 · Tier T1 · accessed 2026-12-17 · applies to: dated undated
[^opp-328]: Dabble — "What's new in Dabble 3.0" (release-notes). https://www.dabblewriter.com/docs/reference/whats-new-in-3 · Tier T1 · accessed 2026-12-17 · applies to: dated undated (3.0)
[^opp-329]: Dabble — "Release notes" (release-notes). https://www.dabblewriter.com/docs/reference/release-notes · Tier T1 · accessed 2026-12-17 · applies to: Dabble release notes to 3.0.189 (2026-12-16)
[^opp-330]: bibisco — "bibisco Writing Software 6 (what's new)" (blog). https://bibisco.com/blog/bibisco-6-whats-new/ · Tier T1 · accessed 2026-12-17 · applies to: dated undated (bibisco 6)
[^opp-331]: bibisco — "bibisco Features" (product-page). https://bibisco.com/writer-software-bibisco-features/ · Tier T1 · accessed 2026-12-17 · applies to: dated undated
[^opp-336]: World Anvil — "Visually Interconnect your World throughout Time and Space (Chronicles feature page)" (product-page). https://www.worldanvil.com/features/chronicles · Tier T1 · accessed 2026-12-17 · applies to: undated
[^opp-339]: Miro Community — "Creator Spotlight: Amy Hartman on what teams can learn from TV writers" (blog). https://community.miro.com/inspiration-and-connection-67/creator-spotlight-amy-hartman-on-what-teams-can-learn-from-tv-writers-7878 · Tier T3 · accessed 2026-12-17 · applies to: dated 2022-03-25
[^opp-345]: Plot Devices (Seth Worley; archived) — "Story Notes Manager: a free tool for organizing script notes" (blog). https://plotdevices.co/story-notes-manager-for-airtable/ · Tier T3 · accessed 2026-12-17 · applies to: dated 2018-04-05
[^opp-351]: ScreenWeaver (Outerframe Studio) — "Screenplay Continuity AI Tool" (product-page). https://www.screenweaver.ai/screenplay-continuity-ai-tool · Tier T1 · accessed 2026-12-17 · applies to: undated vendor page (footer 2026); AI-branded; vendor claim
[^opp-353]: ScreenWeaver (blog) — "ScreenWeaver vs. Final Draft (2026)" (blog). https://www.screenweaver.ai/blog/screenweaver-vs-final-draft · Tier T1 · accessed 2026-12-17 · applies to: dated 2026-01-28 (updated 2026-10-11)
[^opp-354]: ScreenWeaver (Outerframe Studio) — "Script Draft Compare (free tool)" (product-page). https://www.screenweaver.ai/tools/script-draft-compare · Tier T1 · accessed 2026-12-17 · applies to: dated undated (footer 2026)
[^opp-358]: Laper — "Characters, Casting, and Relationship Mapping" (product-page). https://laper.ai/features/characters-casting-relationships/ · Tier T1 · accessed 2026-12-17 · applies to: vendor feature page dated 2026-07-09
[^opp-360]: Laper (comparison page) — "Laper vs Fade In (2026)" (competitor-page). https://laper.ai/alternatives/fade-in/ · Tier T1 · accessed 2026-12-17 · applies to: vendor comparison page dated 2026-07-05; vendor claim
[^opp-363]: Scriptation — "How do I use Compare Scripts?" (support-article). https://help.scriptation.com/en/article/how-do-i-use-compare-scripts-c6e3pc/ · Tier T1 · accessed 2026-12-17 · applies to: dated 2026-10-16 (updated)
[^opp-364]: Scriptation — "How do I transfer my notes?" (support-article). https://help.scriptation.com/en/article/how-do-i-transfer-my-notes-1khpcd8/ · Tier T1 · accessed 2026-12-17 · applies to: dated 2026-10-15 (updated)
[^opp-367]: Filmustage — "Compare script versions" (support-article). https://help.filmustage.com/en/articles/15330085-compare-script-versions · Tier T1 · accessed 2026-12-17 · applies to: dated 2026-12-09 (updated)
[^opp-369]: Yamdu (glossary) — "Script Days and Scene Days" (other). https://yamdu.com/en/learn/preproduction/script-days-and-scene-days/ · Tier T1 · accessed 2026-12-17 · applies to: dated undated (footer 2026)
[^opp-370]: Entertainment Partners — "Scene Header Information (Movie Magic Scheduling Manual)" (manual). https://mms-docs.ep.com/Breakdown/SceneHeaderInformation.html · Tier T1 · accessed 2026-12-17 · applies to: dated undated
[^opp-376]: WriteSeen — "WriteSeen (home)" (product-page). https://writeseen.com/ · Tier T3 · accessed 2026-12-17 · applies to: undated
[^opp-401]: AlternativeTo — "Novelium - AlternativeTo listing" (competitor-page). https://alternativeto.net/software/novelium/about · Tier T3 · accessed 2026-12-17 · applies to: dated 2025-10-01
[^opp-403]: Goodreads (Chris Baty blog; guest post) — "Completing Your Writing Toolkit with Aeon Timeline" (blog). https://www.goodreads.com/author_blog_posts/5941847-completing-your-writing-toolkit-with-aeon-timeline · Tier T3 · accessed 2026-12-17 · applies to: dated 2014-03-19
[^opp-406]: Obsidian Stats (plugin by Eric R Taylor) — "Editorialist (Obsidian plugin) - Obsidian Stats" (competitor-page). https://www.obsidianstats.com/plugins/editorialist · Tier T3 · accessed 2026-12-17 · applies to: Editorialist v3.7.0 (Obsidian plugin, 2026)
[^opp-407]: No Film School — "Unpack Scriptation 5.0's New Features For All Facets of Filmmaking" (review). https://nofilmschool.com/scriptation-5 · Tier T2 · accessed 2026-12-17 · applies to: dated 2024-11-12
[^opp-410]: Storyflow — "Subplot tracker" (competitor-page). https://storyflow.so/subplot-tracker · Tier T2 · accessed 2026-12-17 · applies to: undated
[^opp-416]: Inkwell — "Compare screenplay drafts — free script diff" (competitor-page). https://www.inkwell.software/tools/screenplay-diff · Tier T2 · accessed 2026-12-17 · applies to: undated
[^opp-419]: Digital Humanities Quarterly — "Visualizing and Analyzing the Hollywood Screenplay with ScripThreads" (other). https://dhq.digitalhumanities.org/vol/8/4/000190/000190.html · Tier T2 · accessed 2026-12-17 · applies to: dated 2014
[^opp-427]: Apple App Store (developer Ben Howdle) — "Offscreen (App Store)" (app-store). https://apps.apple.com/us/app/offscreen/id6831071714 · Tier T3 · accessed 2026-12-17 · applies to: Offscreen v1.1 (listing dated 2026-11-16); vendor listing, not verified in app
[^opp-428]: Apple App Store (developer Intelligence Limited) — "Script Analysis (App Store)" (app-store). https://apps.apple.com/bz/app/script-analysis/id6795462107 · Tier T3 · accessed 2026-12-17 · applies to: dated 2026-11-25
[^opp-435]: Google Play (developer New Version Limited) — "NovelGPT: AI Novel Book Writer (Google Play)" (app-store). https://play.google.com/store/apps/details?id=com.newversion.novelgpt&hl=en_AU · Tier T3 · accessed 2026-12-17 · applies to: dated 2026-12-14
[^opp-436]: Google Play (developer Irfanhabeeb.com) — "StoryOS - Writing Studio (Google Play)" (app-store). https://play.google.com/store/apps/details?id=com.storyos.studio&hl=en_GB · Tier T3 · accessed 2026-12-17 · applies to: dated 2026-12-02
[^opp-437]: Google Play (developer Super Mind) — "Storello: Book Writing App (Google Play)" (app-store). https://play.google.com/store/apps/details?id=ru.storello.app · Tier T3 · accessed 2026-12-17 · applies to: dated 2026-12-16
[^opp-446]: Wikipedia — "Sophocles (software)" (other). https://en.wikipedia.org/wiki/Sophocles_(software) · Tier T3 · accessed 2026-12-17 · applies to: Sophocles (discontinued about 2008)
[^opp-503]: MetaFilter — "PlotWeaver" (forum-thread). https://metafilter.com/89458/PlotWeaver · Tier T3 · accessed 2026-12-17 · applies to: undated
[^opp-504]: The Script Lab — "[title not retrieved]" (other). https://thescriptlab.com/?p=2744 · Tier T2 · accessed 2026-12-17 · applies to: undated
[^opp-505]: Jenova — "AI Story State Tracker: Keep Plot Beats and Character Arcs Aligned" (competitor-page). https://www.jenova.ai/en/resources/ai-story-state-tracker · Tier T4 · accessed 2026-12-17 · applies to: dated 2026-09-09
[^use-047]: Apple App Store (developer Bartolome Masco Lopez) — "App Store customer reviews: Story Planner for Writers (iOS) (GB storefront)" (app-store). https://apps.apple.com/gb/app/id860024390?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: undated
[^use-048]: Apple App Store (developer Bartolome Masco Lopez) — "App Store customer reviews: Story Planner for Writers (iOS) (CA storefront)" (app-store). https://apps.apple.com/ca/app/id860024390?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: undated
[^use-122]: Hacker News (Y Combinator) — "Hacker News: Emacs Tools for Screenplays (2014)" (forum-thread). https://news.ycombinator.com/item?id=22102252 · Tier T3 · accessed 2026-12-16 · applies to: dated 2020-01-20
[^use-137]: GitHub (project issue tracker) — "Beat GitHub issue #40: [Feature Request] Character Mapping Report Based on Appearances" (forum-thread). https://github.com/lmparppei/Beat/issues/40 · Tier T3 · accessed 2026-12-16 · applies to: dated 2021-01-13
[^use-141]: GitHub (project issue tracker) — "Beat GitHub issue #93: Suggestion to allow notes to print with script" (forum-thread). https://github.com/lmparppei/Beat/issues/93 · Tier T3 · accessed 2026-12-16 · applies to: dated 2021-12-29
[^use-158]: Literature & Latte forum — "L&L forum: World building and character building tools" (forum-thread). https://forum.literatureandlatte.com/t/world-building-and-character-building-tools/51328 · Tier T3 · accessed 2026-12-16 · applies to: dated 2020-09-07
[^use-207]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes, Episode 677: Puzzle Box Storytelling, Transcript" (blog). https://johnaugust.com/2025/scriptnotes-episode-677-puzzle-box-storytelling-transcript · Tier T2 · accessed 2026-12-16 · applies to: dated 2025-03-17
[^use-225]: Film Companion — "Writers Rooms Are Moving To Zoom Calls. Is It A Good Thing?" (blog). https://www.filmcompanion.in/features/bollywood-features/writers-rooms-are-turning-virtual-moving-to-zoom-calls-is-it-a-good-thing · Tier T2 · accessed 2026-12-16 · applies to: dated 2020-04-03
[^use-237]: johnaugust.com (Scriptnotes podcast) — "Transcript of Scriptnotes, Ep. 3 (Kids, cards, whiteboards and outlines)" (blog). https://johnaugust.com/2011/scriptnotes-ep-3-kids-cards-whiteboards-and-outlines-transcript · Tier T2 · accessed 2026-12-16 · applies to: dated 2011-09-21
[^fd-101]: Final Draft (Cast & Crew) — "Final Draft 13 User Guide (Mac)" (manual). https://www.finaldraft.com/downloads/manuals/fd13-user-guide-mac-exported.pdf · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 (Mac user guide; server date 2026-07-10)
[^fd-145]: Final Draft — "How do I use the Tags Navigator?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/27792465771156.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-02-19
[^fd-212]: Final Draft (Cast & Crew) — "Tech Tip: ScriptNotes in the Navigator" (blog). https://www.finaldraft.com/blog/tech-tip-script-notes-in-the-navigator · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed); FD11-era content
[^fd-264]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Navigator 2.0 (Characters) - Final Draft 13" (video). https://www.youtube.com/watch?v=TUIs7PsAudU · Tier T1 · accessed 2026-12-16 · applies to: dated 2024-01-09
[^fi-101]: GCC Productions Inc. (Fade In) — "Older Changes" (release-notes). https://www.fadeinpro.com/page.pl?content=changelog_old · Tier T1 · accessed 2026-12-16 · applies to: Fade In change log 1.1.294 to 4.2.0 (to 2025-04-08)
[^edge-108]: Arc Studio Labs — "The Plot Board (outlining)" (support-article). https://help.arcstudiopro.com/guides/the-plot-board-outlining/ · Tier T1 · accessed 2026-12-16 · applies to: undated
[^edge-130]: Story Apps (STARC) — "Story Architect (STARC) home" (product-page). https://starc.app/ · Tier T1 · accessed 2026-12-16 · applies to: undated
[^edge-131]: Story Apps (STARC) — "Characters relations (help)" (support-article). https://starc.app/help/characters-relations · Tier T1 · accessed 2026-12-16 · applies to: undated
[^ui-029]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Story Map" (video). https://www.youtube.com/watch?v=qqfBune8np0 · Tier T1 · accessed 2026-12-16 · applies to: dated 2018-09-05
[^ui-111]: Campfire — "The Only Character Builder You Need" (product-page). https://www.campfirewriting.com/character-builder · Tier T1 · accessed 2026-12-16 · applies to: undated
[^ui-120]: Scrite — "Capturing Relationships Between Characters" (blog). https://www.scrite.io/capturing-relationships-between-characters/ · Tier T1 · accessed 2026-12-16 · applies to: Scrite v0.5.0 beta (post dated 2020-10-10)
[^ui-122]: Hollywood Camera Work — "Causality Story Sequencer" (product-page). https://www.hollywoodcamerawork.com/causality.html · Tier T1 · accessed 2026-12-16 · applies to: undated
[^ui-123]: Aeon Timeline — "Story Timelines: Track characters" (support-article). https://www.aeontimeline.com/guides/story/track-characters · Tier T1 · accessed 2026-12-16 · applies to: undated
[^ui-124]: Aeon Timeline — "Sync with Scrivener" (support-article). https://www.aeontimeline.com/guides/sync-with-scrivener · Tier T1 · accessed 2026-12-16 · applies to: undated
[^ui-134]: WriterDuet — "Character Scenes Filter - Pro Feature" (support-article). https://www.writerduet.com/article/96-character-scenes-report · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-03-27
[^ui-137]: Trelby — "Trelby Manual (v2.2)" (manual). https://www.trelby.org/assets/manual.html · Tier T1 · accessed 2026-12-16 · applies to: undated
[^ui-139]: Story Architect — "Text statistics" (support-article). https://starc.app/help/text-statistics · Tier T1 · accessed 2026-12-16 · applies to: undated
[^ui-233]: International Screenwriters' Association (Jim Sarantinos; orig. Creative Screenwriting) — "13 Types Of TV Writers' Rooms Whiteboards" (blog). https://www.networkisa.org/screenwriting_articles/view/13-types-of-tv-writers-rooms-whiteboards · Tier T2 · accessed 2026-12-16 · applies to: dated 2022-12-12
[^ui-235]: Complications Ensue (Alex Epstein) — "Index Cards" (blog). https://complicationsensue.blogspot.com/2008/09/index-cards.html · Tier T3 · accessed 2026-12-16 · applies to: dated 2008-09-12
[^ui-236]: johnaugust.com (John August) — "10 hints for index cards" (blog). https://johnaugust.com/?p=3876 · Tier T2 · accessed 2026-12-16 · applies to: dated 2010-02-03
[^ui-245]: The Story Department (Jeffrey Scott) — "Get a 'God's-Eye View' of Your Story" (blog). https://www.thestorydepartment.com/get-a-gods-eye-view-of-your-story/ · Tier T2 · accessed 2026-12-16 · applies to: dated 2013-01-08
[^ui-246]: No Film School (Jason Hellerman) — "Why Crafting a Second Outline Is the Secret to the Rewrite Process" (blog). https://nofilmschool.com/script-outlines-rewrite · Tier T2 · accessed 2026-12-16 · applies to: dated 2023-08-08
