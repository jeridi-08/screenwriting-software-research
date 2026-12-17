# Task 06 spot-check: `output/opportunities.md`

Fresh-verifier spot-check. Every sampled source was re-opened live on 2026-12-17. The deliverable was not edited.

**Sample:** 20 of 195 footnotes (≈10.3%), seeded random, stratified across the deliverable: opp-021, opp-023, opp-027, opp-031, opp-039, opp-119, opp-164, opp-205, opp-212, opp-236, opp-238, opp-245, opp-247, opp-313, opp-327, opp-367, ui-029, ui-139, ui-233, use-137.

**How each source was re-opened:**

| Method | Sources |
|---|---|
| `curl` with a polite UA | Moviegalaxies; L&L Discourse `/t/<id>.json`; the Celtx Zendesk search API; the YouTube watch page (description transcript and metadata) |
| `gh api` | GitHub issues and issue searches; the BeatPlugins contents API for the readme and its commit history |
| WebFetch | Kanka; Obsidian; WriterDuet search; starc.app (blog and help); Filmustage; LivingWriter; networkisa.org |

No logins, mirrors or caches were used. Nothing was blocked.

Line numbers refer to `output/opportunities.md` at commit 8b2b1cb.

## Results

| ID | Claim(s) in deliverable (line) | Verdict | What the source actually says (≤25-word quote or paraphrase) | Suggested fix |
|---|---|---|---|---|
| opp-021 | L87: Moviegalaxies parses 857 titles scene by scene into speaking networks. L90: splits at INT./EXT., cue plus dialogue = speaking character, linked when they speak in the same scene. L94: quote "do not show friendship, moral alignment or importance to the plot". L152: cue parsing misses present-but-silent characters. L180: computed from scene headings and cues. | SUPPORTED (all 5) | Footer: "847 movies and 10 series" (= 857). "Characters are connected when they speak in the same scene." The colours quote is verbatim. A name counts only when "followed by dialogue", so silent characters are excluded (L152 is a direct implication, not stated outright). | None |
| opp-023 | L85: Kanka's relations web (manual links plus automatic @mention links). | SUPPORTED | Dated April 10, 2026. Relations are "Permanent, labeled, bidirectional"; @mentions are "automatic links created whenever you type @". Image of a "relational web"; solid lines are designed, dotted lines emerge. | None |
| opp-027 | L86: Character Relation Helper derives relationship types from a rule-based word list (61 downloads); a prose-writer plugin. | SUPPORTED | v1.6.5, 61 downloads. "Reader extraction is rule-based and runs locally." Matches "a fixed set of relationship patterns"; lexicon of 218 Chinese and 11 English relationship terms; no pronoun resolution. | None |
| opp-031 | L103: one of the 5 L&L forum relationship-map threads (2013–2023, mostly novelists). L163: development-stage workaround with "Milanote or Scapple maps". | SUPPORTED | 2022-04-28, 3 posts, 510 views. Feature request for a "Visually Characters Relationship Map" in Scrivener. Staff reply: Scapple "does pretty much exactly what you're displaying"; drop .scap files into the binder. | None. The aggregate counts (14 / 5) cannot be checked from one thread. |
| opp-039 | L155: Scrite's only relationship-graph issue has 0 comments and 0 reactions. | SUPPORTED | #186, open, created 2020-10-17, comments 0, reactions 0, empty body. My own `repo:teriflix/scrite relationship` search returns only #186; `graph` adds only #6 (structure-graph connectors). | None |
| opp-119 | L439: counted as "Alternate versions of one scene (1)". | PARTLY | Issue #151 (2020-07-18): "reference the same Scene, but make changes in one instance of the Scene specifically", i.e. one scene reused twice in the Timeline with instance-specific edits. It is not a request for alternate drafts or takes to choose between. | Reword: "A scene reused at two points in the timeline with instance-specific changes (1)". |
| opp-164 | L380: 2021 Scrivener forum thread, keyword lines for subplots. L435: one of 3 who-knows-what/reveal hint threads. | SUPPORTED | 2021-02-06, 10 posts. Wants character "lines" showing each character's path; also for side plots and "a twist with hints sprinkled… string them together"; later post: "clues, places". Staff: keywords exist, but no lines view. | None. As a reveal hint it concerns tracking twist clues, not character knowledge; the row already calls the evidence weak. |
| opp-205 | L242: help-centre search of the screenwriting vendors (WriterDuet). | SUPPORTED | Live HelpScout search. `timeline` returns 3 articles: Timeline (Premium), Time Machine & Snapshots, Locally Saved & Cloud Backups. This matches the log. | None. The "12 queries" count is NOT CHECKABLE from one URL. |
| opp-212 | L53: help-centre search APIs, e.g. 15 Celtx queries. L242: same. | SUPPORTED | Live Zendesk API. `timeline` gives count 1 (Adobe Premiere Panel). `relationship` gives count 1 (Three & Five Act Story Structures, unrelated). Both match the log. | None. The query count is NOT CHECKABLE from one URL. |
| opp-236 | L256: Beat Review Manager: reviews anchored to text, with hashtags and CSV import/export; no status model; no check across drafts. | SUPPORTED | Readme: "manage and organize reviews using hashtag-based tagging"; add a review by selecting text. V0.98a: import/export "write/read csv-files". No status field and no draft comparison described. Commits 2026-03-17 to 2026-11-25. | None |
| opp-238 | L55, L243: GitHub issue/PR searches of Beat. | SUPPORTED | Re-ran `repo:lmparppei/Beat timeline`: 2 (#101 FCP export, #152 Fountain X-Header). `relationship`: 0. Both match the log. | Log fix only: `research/sources.csv` has `used_in_deliverable=no` for opp-238, but the deliverable cites it twice. Set it to `yes`. |
| opp-245 | L320: Story Architect has a story-day field. | SUPPORTED | "Story Architect 0.4.3": "a possibility to specify story days for scenes is added". | None. The page shows no date; 2023-02-28 comes from the URL slug. |
| opp-247 | L55: GitHub issue/PR searches of KIT Scenarist. | SUPPORTED | Re-ran: `timeline` 2 (#962 Statistics by Act, #960 Character Arc vs Order of Reveal). `relationship` 0. `reveal` 1 (#960). All match the log. | None |
| opp-313 | L433: Scrivener sets word targets per document and per folder, with live progress and overrun, in words rather than pages. | SUPPORTED | Staff: a folder "can have its own goals and target overrun set to it". Another reply: set a "target word count" on a folder, then "see the word count bar". Only word targets are discussed. | None. ("Rather than pages" is consistent with the thread, but the thread never mentions pages.) |
| opp-327 | L476: LivingWriter's version-history guide contains a block addressed to AI agents; it was ignored. | SUPPORTED | Page has a section headed "Agent Instructions" (GitBook boilerplate). Not followed. Body: versions can be reverted, deleted, edited or copied, kept "up to six months". | Cosmetic: the footnote's "applies to: dated undated" should read "applies to: undated". |
| opp-367 | L434: crew tools (Filmustage, Scriptation) report scene changes. | SUPPORTED | Scene Changes tab: "scene-by-scene comparison" filtered by All/Added/Modified/Removed. Impact tab: "characters and locations added or removed". dateModified 2026-12-09. No moved scenes or eighths. | None |
| ui-029 | L433: "Final Draft 10/11's Story Map showed overruns in red." | PARTLY | 2018-09-05 tutorial (official channel; 85,222 views). "If your script goes over the target script length the additional page numbers turn red." This is a whole-script overrun; beats are "not directly connected to the actual script page". No version is named. | Say it was the whole script's overrun past its target length, not per scene or beat, in a row about per-scene budgets. Source "10/11" to fd-137/fd-204/fd-277 (already in sources.csv), or write "Story Map (2018 tutorial)". |
| ui-139 | L79: Story Architect has a separate derived Characters Activity report. | SUPPORTED | Reports include Scene, Location, Cast, Dialogues, Gender analysis, Story structure analysis and "Characters Activity", which "shows which characters appear at what moment in a scene". | None |
| ui-233 | L107: craft/vendor advice to chart relationships. **L120: ISA lists a TV-room whiteboard of "main relationships and the incidents that change them".** L164: a "Character Arcs" whiteboard (TV room / series bible). L175, L415: frequency scoring. L213: character-arcs board as a model for typed labels. L377: separate boards for A/B/C episode beats and season arcs. L420: A/B/C as a TV convention. | PARTLY (L120); the rest SUPPORTED | Dec 12, 2022; orig. Creative Screenwriting. Character Arcs: "contain the main relationships and critical incidents that define the main characters". Episode Outlines hold "A and B stories", sometimes C; Season Arcs cover "the entire season". The article does not say boards are "updated as episodes are broken" (L164 timing must rest on co-cites opp-037/opp-041). | L120: "…a 'Character Arcs' whiteboard holding the main relationships and the critical incidents that define the main characters." Confirm the L164 timing against opp-037/opp-041. |
| use-137 | L77: Beat's appearances plugin builds on one made after a 2021 user request for a character-appearance map. L106: one of 6 task-03 presence/absence threads. L109: appearance-focused, not relationship graphs. L166: presence check. | SUPPORTED | 2021-01-13: wants "a map of the script showing where characters come in and out", to see whether a character "disappears". The owner built and posted "Map Character Appearances.beatPlugin" (2021-01-24); closed 2021-01-25. | None |

## Totals

| Verdict | By footnote ID (n = 20) | By claim instance (n = 38) |
|---|---|---|
| SUPPORTED | 17 | 35 |
| PARTLY | 3 (opp-119, ui-029, ui-233) | 3 (L439, L433, L120) |
| UNSUPPORTED | 0 | 0 |
| NOT CHECKABLE | 0 | 0 (the query counts in opp-205/212/238/247 cannot be checked from one URL, but the endpoints and spot-check queries match the log) |

- **Partial-support rate:** 3/20 = **15%** of sampled footnotes, or 3/38 = **7.9%** of claim instances.
- **Unsupported rate:** 0%.
- All three PARTLY items are wording over-reach, not invented facts. Every number, date, version and quote checked matched the source exactly:
  - 857 = 847 + 10
  - 61 downloads
  - 0 comments / 0 reactions
  - 2018-09-05
  - 2026-12-09
  - v0.98a
  - the Moviegalaxies quote

**Log issues (not deliverable errors):**
- opp-238: `used_in_deliverable` is `no` in sources.csv, but the source is cited at L55 and L243.
- opp-327: the footnote reads "dated undated".

## Text addressed to AI agents (not acted on)

- **opp-327:** `https://guides.livingwriter.com/desktop-app-+-web-version/version-history-1` has a section headed "Agent Instructions" ("This documentation is published with GitBook…"). This was already known and logged.
- **opp-367:** `https://help.filmustage.com/en/articles/15330085-compare-script-versions` has an `agent` block in the page header telling agents to "Use this search API to find relevant content across this site". It is **not mentioned in the sources.csv notes for opp-367**; the coordinator may want to add it to `tasks/progress.md`.
- No other sampled page had agent-directed text.

---

## Coordinator resolution (fixer, 2026-12-17)

- opp-119 (L439, PARTLY) — fixed: the "Below the 3-thread bar" row now reads "A scene reused at two points in the timeline with instance-specific changes (1)".
- ui-029 (L433, PARTLY) — fixed: the I3 row now says the Story Map "turned page numbers red when the whole script ran past its target length … not per scene or beat". The version is sourced to fd-204 (Story Map introduced in Final Draft 10) and fd-277 (FD11-era tip with red overflow), alongside ui-029 (2018 tutorial).
- ui-233 (L120, PARTLY) — fixed: the bullet now reads "…a TV room 'Character Arcs' whiteboard holding the main relationships and the critical incidents that define the main characters."
- ui-233 (L164 timing) — fixed: opp-037 and opp-041 do not say boards are updated as episodes are broken. The Frequency cell now reads "Once per season or series (judgement; the sources describe the boards, not how often they change)".
- opp-327 "dated undated" — fixed: the footnote reads "applies to: undated", as do all other footnotes that had this pattern.
- opp-238 used flag — already fixed by the coordinator in sources.csv; no further change.
- opp-367 agent block — recorded in the deliverable's Limitations ("Instruction-like web content") and in the 06-novelty.md coverage gaps. tasks/progress.md was not edited, because that is outside the fixer's permissions; the coordinator may log it there.

Totals: 3/3 PARTLY items fixed (plus the L164 timing follow-up); 2 log issues resolved (opp-238 by the coordinator, opp-327 by the fixer).
