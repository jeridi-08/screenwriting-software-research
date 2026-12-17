# Final Draft Beat Board vs customapp Story Board

## Summary verdict

**Not yet suitable as a writer's main planning view, though its base is promising.** On this report's scores (judgements) Final Draft leads on six criteria and customapp on one (character insight); two are even, one is split, and four customapp scores are provisional.
The Timeline appears to be built from the script, so unlike FD's hand-set beat "Goal" ranges it cannot drift from the draft. That suits rewriting, but no edit control is visible, while FD's Index Cards and Scene View already drag scenes.[^fd-101][^ui-007][^ui-239]
At feature or TV scale it would struggle: no whole-script overview, film-only markers that look auto-placed, and grey text that fails WCAG contrast.[^ui-209][^ui-216][^ui-231][^ui-201]
The other four tabs are unseen; Setups & Payoffs names a job FD serves only through tags, and Audit's nearest FD equivalent is the Format Assistant.[^fd-280][^fd-057]
To beat FD's graphing: writer-placed markers that report drift, a page-proportional overview strip and a script-derived presence view. No FD drift indicator or presence chart was found in the sources checked as of 2026-12-16.[^fd-101][^ui-016]

## What each screenshot shows

Both descriptions come from first-hand readings of the image files, including zoomed crops. They were recorded in `research/notes/05-screens.md` before the brief's descriptions were read. Statements about what is on screen are observations and carry no web footnote. Statements about how a feature behaves are footnoted.

### Final Draft (featured-bb.jpg)

The image is a 610 × 480 px JPEG of a macOS window in the light theme. It is one of the gallery images on Final Draft 13's product page.[^fd-011] It shows FD's own shipped *Tangle & Mossy* sample: FD's knowledge-base outlining walkthrough uses the same beats ("T & M on the Road", "The Creature!").[^ui-035] So it is a short demo, not a working feature draft; the ACT TWO beat's Goal ends at page 21.

**Toolbar.** Collaboration, Split, Views, Beat Board, a greyed-out Title Page button, and an Elements pop-up showing "Summary".

**Outline Editor (top band).** Three lanes are labelled Outline 1 (Acts), Outline 2 (Sequences) and Outline 3 (Scenes). Each holds coloured segments placed by page:
- Acts: ACT ONE (pages 1–7) and ACT TWO.
- Sequences: Meet Tangle, Tangle sees Mossy/, T & M begin quest, T & M on the road, The Creature!, and more.
- Scenes: labels truncated to a word or two ("Set", "Mai", "Hint", "The").

Under the lanes are a page ruler (pages 1–12 visible, each tick ⅛ page[^fd-101]) and the **Script** lane. The Script lane shows the first words of each written scene heading and cannot be edited.[^fd-101][^ui-007] A blue location line marks the cursor's page, and a horizontal scroll bar shows the lanes run past the window.

**Beat Board (main area).** A gridded free-form canvas holds:
- a title-only "Major beats" header beat;
- two act cards: ACT ONE (Goal 1–7) and ACT TWO (Goal 7–21);
- six beat cards, each with a title, body text and a Goal range: Meet Tangle (1–3), Tangle sees Mossy/BOOM (3–5), T & M begin quest (5–7), T & M on the road (7–9), The Creature! (9–12) and T & M grow closer (12–14).

One green Flow Line joins "T & M begin quest" to "The Creature!". Card colours match lane colours because the board and the lanes are the same data, synced both ways.[^fd-101][^fd-054]

The **Goal** is a plan, not a measurement. FD's manual says it "indicates the script page range on which the user expects to write the content contained in the Beat" (FD13 Mac manual p. 316). It is set only by placing or resizing the beat's marker in the Outline Editor. Beats created on the board itself have no Goal (p. 314) until they are dragged into a lane (pp. 316, 339, 346).[^fd-101]

**Details the brief's description missed:** the ruler and location line, the coloured slivers in the Script lane, the truncated lane labels, the header beat, an emoji in one beat's body, body text cut off by the bottom of the window (FD beats are resizable and their body text scrolls[^fd-101]), and the disabled Title Page button.

### customapp (featured-ta.png)

The image is a 1472 × 826 px PNG in a dark theme.

**Header.** A **Story Board** title with the subtitle "Your script at a glance, scene by scene from FADE IN to FADE OUT."

**Tabs.** Five rounded-rectangle tabs with icons: **Timeline** (selected), **Scene Cards**, **Setups & Payoffs**, **Style Report** (a sparkle/wand icon) and **Audit**.

**Filter.** A "Follow a character" row with **Everyone** (selected), **Ayden** (coral dot) and **Ziqi** (blue dot).

**Timeline.**
- A vertical grey rail has a sun in a circle at the top and a moon in a circle at the bottom.
- On the rail sits one rounded amber block with a moon glyph.
- To its left is a large grey **ACT II** label and three pink labels: **Midpoint**, **Act II turn** and **Climax**.
- Each pink label's line crosses the block and ends in a pink dot beside the scene card; the grey ACT II label has no line. Measured from the screenshot (method in `research/notes/05-screens.md`), the lines cross the block at about 30%, 65% and 87% of its height (a fresh reviewer's re-measurement: 29%, 64% and 85%).
- There is no ACT I or ACT III label.

**Scene card.** **INT. KITCHEN - NIGHT**; "Scene 1 · page 1 · 1/8 page"; cast chips Ayden (brown-red) and Ziqi (blue), whose colours match the filter dots.

**Footer.** "End of script: 1 scene · 1 page".

**Not visible:** a page or minute axis, zoom, any add/drag/edit control, and a legend for the block colour or the sun and moon.

The test script has one scene and one page, as the brief warns.

**Details the brief's description missed or framed differently:**
- The markers keep their order and spacing inside the single block.
- The ACT II label is grey, not pink.
- ACT I is absent.
- The sun/moon pair can be read three ways (see Problem 6).
- The marker pink is almost the same colour as Ayden's coral.
- Several grey texts are low-contrast.
- Scene length is given in eighths of a page.

#### The five tabs: what each name implies (behaviour unverified)

Only Timeline is visible. For the other four, the "implies" and "job" columns are inferences from the tab names, not observations.

| Tab | What the name implies | Screenwriting job it would serve | Closest Final Draft equivalent (task 01) | Status | Sources |
|---|---|---|---|---|---|
| Timeline | A scene-by-scene map of the script, FADE IN to FADE OUT, with time of day, structure markers and cast | Rewriting: seeing structure, pacing and cast across a draft; navigating by scene | Outline Editor lanes over a read-only Script lane (FD12+). FD10–11's Story Map timeline was later removed, with no announcement found. | Visible; one-scene sample only | [^fd-101] [^fd-208] [^fd-137] [^fd-277] [^ui-239] |
| Scene Cards | One card per scene, like index cards | Breaking story and rewriting: reorder, colour, compare | Index Cards view: a fixed grid, one card per scene, script side not editable. Also Scene View; the free-form Beat Board covers units other than scenes. | Not visible. Unverified whether cards are scene-bound or free-form, and whether moving one edits the script. Free-form cards are what some writers ask for. | [^fd-101] [^ui-022] [^fd-274] [^use-177] |
| Setups & Payoffs | Linking planted story elements to their payoffs | Rewriting: checking that setups still pay off after cuts and moves | No dedicated view. FD suggests custom tags for clues and payoffs, shown as Navigator columns, and Flow Lines can link beats by hand. | Not visible. Under-served, but at least two rivals touch it: of the 21 rival tools compared, only Causality documents a setups/payoffs feature (a tutorial title; mechanics not explained), and one 2020 App Store review says the Save the Cat! app integrates setups and payoffs (single source). | [^fd-280] [^fd-101] [^ui-142] [^use-042] [^ui-246] |
| Style Report | An analysis of the writing. The scope (formatting, element balance, dialogue, action density) cannot be told from the name. | Polish passes, such as a dialogue pass | Statistics Report (element percentages, profanity count) and Character Report (flags monologues over 100 words) | Not visible; the name is ambiguous | [^fd-101] [^ui-239] |
| Audit | A check for errors or readiness | Production handoff: catching format problems before FDX/PDF delivery to software that needs scene numbers and locked pages | Format Assistant: flags cues without dialogue, empty elements and similar, with an optional scan before printing | Not visible | [^fd-101] [^fd-057] [^fd-222] [^use-233] |

## Side-by-side evaluation

Scores are this writer's judgements, from 1 (poor) to 5 (strong), on the `screenwriting-ui-critique` skill's criteria. customapp is judged by how its visible design would behave on a 90–120-page feature and a TV episode, not by the one-scene sample. Where a criterion depends on behaviour the screenshot cannot show, the customapp score is marked *provisional* and the behaviour is unverified.

| Criterion (from the skill) | Final Draft | customapp | Advantage | Evidence |
|---|---|---|---|---|
| Workflow fit | **4.** The Beat Board serves breaking story and the Outline Editor serves page-budgeted outlining, and FD teaches a board → lanes → page path. But many pros outline outside the app, and an educator says the tools have "a ways to go". | **3.** The Timeline clearly serves reviewing a drafted script ("your script at a glance"). Nothing visible serves breaking story before scenes exist. | Split: FD for breaking story, customapp for reviewing a draft | [^fd-101] [^ui-039] [^use-237] [^use-240] [^ui-044] |
| Structure literacy | **4.** Lanes for acts, sequences and scenes, unlimited custom lanes, a 4-act template and a percentage mode, all placed by the writer. No link between TV act breaks and the lanes was found in the FD sources checked as of 2026-12-16. | **2.** It uses act, midpoint and climax vocabulary, but shows one film model with apparently automatic placement (four markers on page 1, no ACT I) and no visible model choice. | Final Draft | [^fd-101] [^fd-103] [^ui-031] [^ui-034] [^ui-214] [^ui-216] |
| Page/time awareness | **3.** A ⅛-page ruler, Goal ranges and a target length with red overflow. But Goals are a plan: no comparison of a beat's Goal with where its scene really falls was found in the FD13 manual chapters or KB articles checked as of 2026-12-16. | **3.** Shows measured facts: page, length in eighths and the script total. The rail has no page axis and there are no targets to compare against. | Even (FD plans, customapp measures) | [^fd-101] [^ui-007] [^ui-029] [^ui-225] |
| Bidirectional editing | **3.** The board and lanes sync both ways, and beats drag onto pages. But the Script lane is read-only and Send to Script is a one-way copy that a reviewer found duplicates content. | **2 (provisional).** Appears derived from the script, so it cannot drift from it, but no edit, drag or add control is visible. Unverified. | Final Draft (on visible evidence) | [^fd-054] [^fd-101] [^ui-009] [^use-013] [^use-025] |
| Density and scale | **3.** Zooms from ⅛ page to the whole script, but lane labels truncate (already visible in a roughly 21-page demo). The board has zoom and pan; no search, filter or minimap for it was found in the FD sources checked as of 2026-12-16. | **2.** About 165 px of card per scene on a vertical rail. A 60-scene feature is about 12 screen heights, with no overview, zoom or page axis visible. | Final Draft | [^fd-101] [^ui-007] [^ui-045] [^ui-209] |
| Character insight | **2.** Tables only: per-scene presence icons, counts, free-text arc notes and aggregate inclusivity charts. "How often characters interact" is delivered as filtered tables. | **3 (provisional).** Cast chips on every scene plus a one-click "Follow a character" filter put presence inside the structure view. What the filter does (hide or dim, one character or several) is unverified. | customapp (provisional) | [^fd-101] [^fd-264] [^ui-037] [^ui-236] [^ui-245] |
| Rewrite speed | **4.** Multi-select drag in Scene View and Index Cards, and scene colours shared across every view. The Navigator moves one scene at a time with no undo. | **2 (provisional).** Only a character filter is visible: no reorder, colour or compare controls. | Final Draft | [^fd-101] |
| Convention safety | **5.** FDX is FD's native format, and Movie Magic Scheduling and ScriptE both import it (alongside PDF or Movie Magic files). FD has a full production toolkit. | **3 (provisional).** The standard scene heading and eighths show production literacy. FDX/PDF fidelity cannot be judged from a screenshot. | Final Draft | [^use-234] [^use-233] [^use-200] [^fd-101] [^ui-225] |
| Discoverability and clarity | **3.** Lanes and cards are labelled, but the window is dense, Goals appear only on beats that have a marker in the Outline Editor (created there or dragged into a lane), and labels truncate. FD is often called cluttered. | **3.** A plain-English subtitle, clear names for three tabs and a self-explanatory filter. But Style Report and Audit are ambiguous names, the sun and moon are unlabelled, the block colour is unexplained and four markers sit on one scene. | Even | [^fd-101] [^use-102] [^use-201] |
| Accessibility | **3.** Day/Night/Midnight appearance modes and recent JAWS/VoiceOver work, but past VoiceOver gaps and untagged PDF exports. The Beat Board's accessibility is undocumented, and FD's contrast was not measured (JPEG). | **2.** Measured failures: grey secondary text 2.9:1, the ACT II label 2.7:1 and the rail 1.6:1. The marker pink is nearly identical to a character colour. Names accompany the character colours, but the amber block colour has no label or legend. | Final Draft (weakly) | [^fd-101] [^fd-105] [^edge-152] [^edge-212] [^ui-200] [^ui-201] [^ui-202] |

Overall, Final Draft leads on six criteria, customapp on one (character insight), two are even and one is split. The lead should not be over-read:
- **On the six criteria scored from visible evidence alone,** FD leads on three (structure literacy, density and scale, and accessibility weakly), two are even (page/time awareness, discoverability) and one is split (workflow fit).
- **The other four customapp scores are provisional** (bidirectional editing, character insight, rewrite speed, convention safety). FD leads on three of them and customapp on one. They reflect controls and behaviour that are not visible, not controls known to be missing.

## Where customapp is already strong

**It shows the script as written, not a parallel plan.** The Timeline's data all appears to come from the script itself: the scene heading, scene number, start page, length in eighths, cast, and the "End of script" totals. This is inference from one screen, but nothing on it looks hand-entered. Final Draft's planning layer works the other way:
- Goals live on beats and change only when a marker is moved.[^fd-101][^ui-007]
- FD's own Story Map tutorial (FD11 Story Map, since removed) says beats with page goals are "not directly connected to the actual script page".[^ui-029]
- Send to Script copies outline content into the script one way.[^ui-009]
- A Final Draft 13 reviewer called the resulting duplication a reason to want a two-way sync (single review).[^use-013]
- A rival vendor attacks the Beat Board as something that "exists in parallel to the script" (vendor bias).[^ui-129]

Final Draft does have views built from the script: Index Cards (one per scene), Scene View, the Navigator, and the read-only Script lane under the Outline Editor. Its Index Cards and Scene View already let rewriters multi-select and drag scenes.[^fd-101][^ui-022] In the Outline Editor the plan lanes sit above the derived Script lane, but no link or comparison between the two was found in the sources checked as of 2026-12-16. Script-derived timelines are not unique either: Slugline 2, Beat and Scrite (documented in a 2021 beta) space scenes by page count.[^ui-117][^edge-127][^ui-121] Still, a derived view is the right base for rewriting, which is much of a professional's work.[^ui-239][^ui-246] On visible evidence customapp has the base but not yet the editing controls (see Problem 5).

**It speaks production's language.** Scene length in eighths of a page is how production measures a script.[^ui-225][^ui-220] Final Draft also measures in eighths, but its Index Cards show only the start page, and length lives in a Navigator column.[^fd-101] Day/night on each scene matters well beyond the writer:
- Stripboards encode it.[^ui-220]
- Continuity departments count "story days" from it.[^ui-221]
- Flipping between day and night shoots costs turnaround time.[^ui-249]

One writer's outline spreadsheet notes D/N when it changes.[^ui-245] Among the 21 rival tools compared, no writing or structure timeline with per-scene day/night markers was found in the pages checked as of 2026-12-16; Story Architect shows day/night only as a statistic.[^ui-139] Production suites do show D/N per scene, on stripboards after handoff: StudioBinder syncs a finished script into its breakdown and scheduling tools, and OpenDraft claims a stripboard (vendor claim).[^ui-220][^edge-119][^edge-155] In Final Draft, time of day appears in a Navigator Time column, which can be filtered (the manual's example tab shows only night scenes), and in the Scene Report. In its visual planning views (Beat Board, outline lanes) it shows only if the writer colours scenes by hand.[^fd-101] customapp's opening is D/N in the writer's own structure view, before handoff.

**It puts character presence inside the structure view.** In Final Draft, presence lives in Navigator tables:
- per-scene icons in character columns;
- counts in the Characters tab;
- a free-text "Character Arcs" note per scene.[^fd-101]

FD's video promises you can "see how often different characters interact", but the documented mechanism is a filtered table.[^fd-264][^ui-037] Writers do this tracking by hand:
- John August puts a letter code per character on each index card to "spot who's missing".[^ui-236]
- Another writer colours spreadsheet rows by lead character to see who is neglected.[^ui-245]
- August has also described tracking characters by scene in a spreadsheet.[^use-237]
- A Beat user asked for a map of where characters appear, and Beat's developer built it as a plugin, "Map Character Appearances" (issue closed 2021-01-25).[^use-137]

customapp's chips and one-click filter automate the first step of that job inside the structure view, where Beat's answer is a separate plugin.

**It is low-chrome.** Bloat and clutter are the top "least useful" complaint about screenwriting apps, aimed mostly at Final Draft.[^use-102][^use-201] Working writers advise that "minimalism is going to be your friend" when choosing outlining tools.[^use-240] customapp's screen has one title, five tabs, one filter and the content. It also gathers structure, cards, setups/payoffs, style and audit under one Story Board. In Final Draft those jobs are spread across the Beat Board, Outline Editor, Navigator, Reports and Format Assistant.[^fd-101]

**Its tab names point at underserved jobs.** Re-outlining around "plant-and-payoff moments" is a documented rewrite practice.[^ui-246] Final Draft offers only tags for it.[^fd-280] Among the 21 rival tools compared, Causality alone documents a setups/payoffs feature, known only from a tutorial title.[^ui-142] One 2020 App Store review praises the Save the Cat! app for integrating setups and payoffs (single review).[^use-042] An Audit that checked production readiness would also serve a real handoff need: script-supervisor software needs scene numbers and locked pages, and crashes on badly formatted scripts.[^use-233] These tabs are unseen, so this is potential, not a finding.

## Problems and risks

### Are the stacked structure markers a sample artefact or a design issue?

**What the screenshot shows.** Midpoint, Act II turn and Climax each have a pointer line into scene 1 of a one-page script, and the grey ACT II label sits beside the same block with no line. The three pink markers keep their order and spacing inside the block, at about 30%, 65% and 87% of its height (measured from the screenshot; method in `research/notes/05-screens.md`). There is no ACT I label, and no ACT III label after "Act II turn".

**Three explanations fit:**
1. The writer placed all four markers on that scene. This is unlikely in a test file.
2. customapp computes markers at fixed fractions of script length, then draws each inside whichever scene spans that fraction. On a one-scene script, every fraction lands in scene 1, in order.
3. The markers come from data not visible here.

The preserved order and spacing fit explanation 2 best, but one screenshot cannot prove it. The fresh reviewer's re-measurement adds some support: the gaps between the three lines are about 45 px and 27 px, a 5:3 ratio, which is what markers at fixed fractions such as 50%, 75% and 90% of script length would produce (`research/notes/task05/review.md`, N2). Still not proof.

**Verdict.**
- **The stacking itself is a sample artefact.** Any proportional scheme collapses onto the only scene.
- **Automatic proportional placement, if that is what it is, is a design issue of High severity.** Structure models disagree on where beats fall:
  - Save the Cat! gives percentages (Break into Two 20%, Midpoint 50%, Break into Three 80%).[^ui-214] Its official 2010 teaching beat sheet lists the 15 beat names with no page numbers.[^ui-213]
  - Field's paradigm gives page ranges, but holds that "It is the form of the screenplay that is important, not the page numbers where Plot Points occur."[^ui-216]
  - Gulino's eight-sequence count fits only 6 of the 11 films he analyses.[^ui-218]
  - Truby rejects act breaks outright.[^ui-217]
  - Bork says page prescriptions are what irritate writers.[^ui-247]
  - Save the Cat!'s own guide says one scene can hold several beats.[^ui-215]

  Scriptnotes hosts have already criticised Final Draft's Story Map for assuming 120 pages.[^use-201] Among the rival tools whose documentation describes placement, none places structure points automatically by page or percentage: Arc Studio uses act columns, Celtx writer-set page ranges and Plottr writer-configured chapter headings.[^edge-108][^ui-128][^ui-109] Save the Cat! Story Suite, Causality and Movie Magic Screenwriter do not say how points are placed (pages checked as of 2026-12-16).[^edge-140][^edge-137][^ui-143]
- **The missing ACT I and ACT III labels are a smaller design issue.** Act labels seem to mark only some act starts. A writer cannot tell where Act I is, and the label set is inconsistent: ACT II is shown and ACT III is not. Collision-avoidance on a tiny sample could explain it, so the severity is Low until checked on a full script.

### Measured contrast in the dark theme

These measurements were taken from the screenshot by the project coordinator; the method is in `research/notes/05-screens.md`. They use the sRGB relative-luminance formula, with the most common background pixel and the glyph-core foreground pixel. The thresholds come from WCAG 2.2: 4.5:1 for normal text, 3:1 for large text and 3:1 for non-text graphics needed to understand content.[^ui-201][^ui-202]

| Element | Background | Foreground | Ratio | WCAG 2.2 AA needs | Result |
|---|---|---|---|---|---|
| "Story Board" title | #1F1F1F | #FFFFFF | 16.5:1 | 3:1 (large) | Pass |
| Subtitle, "Follow a character" label, footer | #1F1F1F | #676767 | 2.9:1 | 4.5:1 | **Fail** |
| "ACT II" label (bold; cap height about 18 px, so about 12–13 pt if this is a 2× capture, which may not count as large text) | #1F1F1F | #636363 | 2.7:1 | 3:1 if large, 4.5:1 if not | **Fail** at either threshold |
| Timeline rail | #1E1E1E | #3F3E43 | 1.6:1 | 3:1 if the rail conveys information | **Fail** (if informative) |
| Scene meta line | #242425 | #9D9D9D | 5.7:1 | 4.5:1 | Pass |
| Structure-marker text (pink) | #1F1F1F | #EC637F | 5.2:1 | 4.5:1 | Pass (below Apple's 7:1 aim for small text) |
| Character chips (Ayden / Ziqi) | #6A423E / #3E526F | ≈#E9E3E2 | 6.7:1 / 6.3:1 | 4.5:1 | Pass |
| Filter dots (coral / blue) | #202021 | #E97B6C / #6FA6F8 | 5.8:1 / 6.6:1 | 3:1 | Pass |
| Ayden coral vs marker pink | — | #E97B6C vs #EC637F | 1.13:1 between them | (not a WCAG test) | Nearly the same colour |

Apple asks for at least 4.5:1, and suggests aiming for 7:1 for custom colours in small text.[^ui-204] W3C's contrast guidance adds an advisory against red text on black for people with protanopia.[^ui-201] Okabe and Ito likewise advise against red text on dark backgrounds.[^ui-242]

Computed with the same formula: on #1F1F1F, the lightest-needed greys are **#868686** for 4.5:1, **#A9A9A9** for 7:1 and **#696969** for 3:1.

### Problem register

| # | Observation | Why it matters to a screenwriter | Evidence | Severity | Sample artefact or design issue |
|---|---|---|---|---|---|
| 1 | Structure markers appear auto-placed by proportion, in one film model, with no visible way to move them or choose another model. | A Midpoint drawn wherever 50% falls tells the writer something false about their story, and nags those who don't use the model. | [^ui-216] [^ui-217] [^ui-247] [^ui-215] [^use-201] [^edge-108] [^ui-128] | High | Stacking: sample artefact. Placement: probable design issue, unverified (see above). |
| 2 | The markers are feature-film terms only. There is no teaser or cold open, act-out or tag. | TV formats vary by show: six acts, or a teaser plus five, for episodic drama; four acts plus a cold open for many single-camera comedies; no marked acts on many streaming shows. Yet "almost every TV show is broken into acts, even if those acts are not spelled out on the page". | [^ui-231] [^ui-232] [^ui-230] [^ui-228] | High for TV writers, if no TV templates exist | Unverified; design risk (no TV markers are visible, but this is a film sample) |
| 3 | No overview: one large card per scene on a vertical rail, with no page axis, minimap or zoom visible. | A TV writer uses cards to "see the whole episode at a glance", and other writers want the same overview from boards and spreadsheets. Visualisation guidance is "Overview first, zoom and filter, then details-on-demand". | [^ui-235] [^ui-219] [^ui-245] [^ui-209] [^ui-210] [^ui-243] | High | Design issue (the one-row-per-scene layout is the design; the sample hides its length) |
| 4 | Actual pages are shown, but there are no targets: no length goal and no marker target ranges. | Feature length is policed: 120 pages is the ceiling and most executives prefer about 110. Writers need to see where beats land against their own targets. | [^ui-240] [^ui-241] [^fd-101] | Medium | Design issue (unless targets live in another tab) |
| 5 | No visible editing: no drag, add, reorder or keyboard cues. | If the Timeline is a read-only picture, the rewrite loop stays elsewhere. One Arc Studio user review praises dragging beats to move the script, and two-way card editing is common among rivals (WriterDuet, Story Architect, Scrite). | [^use-013] [^use-025] [^ui-104] [^edge-130] [^ui-121] [^ui-203] | High if read-only | Unverified; a static screenshot cannot show interaction |
| 6 | The sun and moon at the ends of the rail are ambiguous: a legend, FADE IN/FADE OUT bookends, or a day-to-night axis? Only D/N is shown, with no INT/EXT or story days. | Production works with four strip classes (INT/EXT × day/night) and story-day numbers for continuity. A day-to-night axis would also conflict with script order, since story time loops. | [^ui-220] [^ui-221] [^ui-249] | Medium | Design issue (labelling does not depend on sample size) |
| 7 | Marker pink and Ayden's coral are nearly identical (1.13:1 apart). The amber block colour has no visible meaning. | One colour means two things. Character colours run out quickly. About 8% of Caucasian men have red-green colour-vision deficiency, and colour must never be the only cue. | [^ui-200] [^ui-205] [^ui-242] | Medium | Design issue |
| 8 | Secondary grey text (2.9:1), the ACT II label (2.7:1) and the rail (1.6:1) fail WCAG 2.2 AA contrast. | Writers spend hours in the app. Low-vision and older users, and anyone on a dim display, lose the labels that explain the view. | [^ui-201] [^ui-202] [^ui-204] | Medium (cheap fix) | Design issue (colour tokens do not depend on the sample) |
| 9 | "Follow a character" is a flat row of pills. Whether filtering hides or dims other scenes, and whether two characters can be followed together, is not visible. | At 25 characters the row runs to roughly two screen widths (see Scale test). Following a pair (where do X and Y share scenes?) is a core rewrite question. WriterDuet offers it as an Any/All filter. | [^ui-134] [^ui-243] | Medium | Design issue that the two-character sample hides |
| 10 | Nothing visible matches the Beat Board's free-form canvas, card body text, connectors, images or unplaced beats. | Story is broken before scenes exist, on cards that are rearranged freely. Writers have rejected cards bound to scene headings, and a 2013 review criticised Fade In for exactly that. | [^fd-101] [^fd-274] [^ui-236] [^use-177] [^fi-215] | Medium | Unverified (Scene Cards may cover it) |
| 11 | "Style Report" and "Audit" do not say what they check. "Story Board" is also a production term for shot drawings, which rival suites list as a separate feature. | Unclear names slow discovery. Prescriptive rules can irritate: one forum writer objected to Final Draft warning that their font was not acceptable for Hollywood (single, hedged source), and a craft writer says page prescriptions irritate people. | [^edge-119] [^edge-155] [^use-169] [^ui-247] | Low | Design issue (naming) |
| 12 | Only a dark theme is visible. | Android guidance recommends offering Light, Dark and System. Final Draft offers Day, Night and Midnight modes. | [^ui-208] [^fd-101] | Low | Unverified |

## Making customapp's graphing stronger than Final Draft's

The recommendations are ordered by impact on screenwriting jobs × strength of evidence. Effort is a rough size: S is a contained change to one view, M is a new view or data model shared by views, and L is cross-document or cross-platform work. Every item is a *Recommendation* (opinion), resting on the evidence cited. They complement task 04's Rec 4 (Story Board → Timeline as a planning-view bet, in two-way sync with the script; `output/standout_features.md`).

| Rank | Recommendation | Effort | Workflow served | Evidence strength (judgement) | Key sources |
|---|---|---|---|---|---|
| 1 | Writer-placed structure markers that report drift | M | Outlining, rewriting | Strong craft evidence; one professional complaint | [^ui-214] [^ui-216] [^use-201] |
| 2 | Page-proportional overview strip | M | Rewriting, navigation | Practice and design norms | [^ui-235] [^ui-209] [^ui-243] |
| 3 | Script-derived character-presence view | M | Character passes | Manual workarounds; one request (met by a Beat plugin) | [^ui-236] [^ui-245] [^use-137] |
| 4 | Two-way editing with keyboard parity | M | Rewrite speed | Single reviews; rival norm; WCAG | [^use-013] [^ui-104] [^ui-203] |
| 5 | TV mode | M (L for a season view) | TV breaking | Strong practice evidence | [^ui-231] [^ui-227] [^ui-233] |
| 6 | Setups & Payoffs as script-anchored links | M–L | Rewriting | Practice; thin user demand | [^ui-246] [^use-042] |
| 7 | Production-grade day/night track | S–M | Handoff, continuity | Production practice | [^ui-220] [^ui-221] [^ui-249] |
| 8 | Contrast and colour fixes (quick win: ship first) | S | All views | WCAG and Apple norms; measured failures | [^ui-201] [^ui-202] [^ui-204] |
| 9 | "Unplaced beats" area linked to the Timeline | M | Breaking story | Forum praise; free-form card wishes | [^use-119] [^use-177] |
| 10 | Planning on web and mobile; exportable planning data | M–L | Everywhere; switching apps | App-store reviews; forum posts | [^ui-013] [^use-041] [^edge-236] |
| 11 | Audit for production readiness; descriptive Style Report | S–M | Handoff, polish passes | Crew-software requirements | [^use-233] [^use-234] [^fd-101] |

**1. Writer-placed structure markers that travel with scenes and report drift (M).**
*Recommendation:*
- **What.**
  - Offer a structure-model picker: None (default), three-act, Save the Cat! percentages, eight sequences, a TV act template, or Custom.
  - Make markers objects the writer drops onto a scene, so they move when the scene moves.
  - Give each marker an optional soft target band, and a drift readout such as "Midpoint: p. 68, target 55–61".
  - Offer "suggest by percentage" only as a helper the writer confirms.
- **Why.** It serves outlining and rewriting. Craft sources give ranges or percentages, not fixed pages (Save the Cat!'s official beat sheet gives no page numbers at all), and one, Truby, rejects act breaks outright.[^ui-214][^ui-213][^ui-216][^ui-218][^ui-217][^ui-247] Writers resent tools that assume a length.[^use-201]
- **How it beats Final Draft.** FD's Goals are set in the Outline Editor; no comparison with where the written scene falls was found in the FD sources checked as of 2026-12-16.[^fd-101][^ui-007][^ui-029] FD13 only turns the ruler red when the whole script overruns its target.[^fd-101] Among rivals whose documentation describes placement, none places structure points automatically, and none was found to report per-beat drift (pages checked as of 2026-12-16).[^edge-108][^ui-128][^ui-109]

**2. A page-proportional overview strip, with the card list as the detail pane (M).**
*Recommendation:*
- **What.** A compact strip of the whole script, with scenes sized by eighths. It would show:
  - act and sequence bands;
  - marker ticks with their target bands;
  - a D/N track;
  - the followed character's presence.

  Clicking the strip scrolls the card list. The strip zooms between the whole script and a page range.
- **Why.** A TV writer (cards) and another writer (a spreadsheet outline) each describe wanting the whole story at a glance.[^ui-235][^ui-245] Overview plus detail is the standard pattern for long data.[^ui-209][^ui-210][^ui-243] A 2016 reviewer called FD10's Story Map "an omnipresent, interactive view of your story".[^ui-027] It does not appear in the FD12 manual.[^fd-135]
- **Precedent.** Slugline 2, Beat and Scrite (2021 beta documentation) size scenes by pages,[^ui-117][^edge-127][^ui-121] and OpenDraft claims a Story Map strip sized by pages or screen time (vendor claim).[^edge-155]
- **How it beats Final Draft.** FD's lanes are a hand-made plan above a read-only Script lane whose labels shrink to slivers when zoomed out.[^fd-101][^ui-007] customapp's strip would come from the script and combine structure, time of day and cast in one glance. FD shows time of day or cast in its lanes only if the writer colours scenes by hand.[^fd-101]

**3. Grow "Follow a character" into a script-derived presence view (M).**
*Recommendation:*
- **What.**
  - Multi-select with Any/All logic, dimming the other scenes rather than hiding them.
  - A scenes × characters grid that distinguishes speaking from present-but-silent, sorted by first appearance or line count.
  - A per-character sparkline of dialogue share.
  - Flagged long absences, such as "Ziqi absent pp. 34–61".
  - A storyline-chart mode showing who shares scenes.

  Compute it from cues and cast lists, and let writers add non-speaking presence by hand.
- **Why.** It serves rewriting passes. Writers track presence by hand: card letter codes, coloured spreadsheet rows, a request for a character map in Beat, and free-form cards coloured by character.[^ui-236][^ui-245][^use-237][^use-137][^use-177]
- **Established visual forms.** Storyline charts, sparklines and small multiples.[^ui-237][^ui-238][^ui-244][^ui-211]
- **Precedent.** All partial:
  - Beat's developer built a "Map Character Appearances" plugin in answer to that request (a plugin, not core; its form and interactivity were not verified).[^use-137]
  - Trelby's dialogue chart is a static PDF.[^ui-137]
  - Story Architect's Characters Activity is a read-only report.[^ui-139]
  - WriterDuet's Any/All character filter returns text: "This is not an analytical report".[^ui-134]
  - OpenDraft claims a "which characters share scenes" analysis.[^edge-156]

  No built-in interactive per-scene presence view was found in the 45 rival pages checked as of 2026-12-16; Beat offers one as a plugin.[^use-137] So a presence map alone is not new.
- **How it beats Final Draft.** FD markets seeing "how often different characters interact" but delivers per-scene table columns and filtered tabs.[^fd-264][^fd-101][^ui-037] The edge is integrating script-derived presence into the structure views, not the map alone; task 04 reached the same conclusion (`output/standout_features.md`, Rec 4).[^use-137] A relationship graph is the next step; task 06 evaluates it.

**4. Two-way editing on the Timeline and Scene Cards, with keyboard parity and one undo history (M).**
*Recommendation:*
- **What.** Drag a block or card to move the scene's text, with multi-select, colour, split and merge. Add keyboard move-up/down and cut/paste. Use a single undo history across views.
- **Why.** It serves rewrite speed. A Final Draft 13 reviewer wants two-way sync,[^use-013] and one Arc Studio user review praises beats that move the script.[^use-025] Two-way card editing is table stakes in WriterDuet, Story Architect and Scrite.[^ui-104][^edge-130][^ui-121] Movie Magic Screenwriter moves script sections by dragging in its Outline tab and has an editable Index Card view, though sync between cards and script text is not stated.[^ui-143] WCAG requires a keyboard alternative to drag-and-drop.[^ui-203]
- **How it beats Final Draft.** FD's Navigator moves one scene at a time with no undo and no confirmation, and its Script lane cannot be edited.[^fd-101] Send to Script is a one-way copy.[^ui-009] FD's Index Cards and Scene View do drag scenes, so the edge is doing it on the structure view itself, with one undo history across views.[^fd-101]

**5. A TV mode: teaser/cold open, 2–6 acts, tag and A/B/C stories (M per episode; L for a season view).**
*Recommendation:*
- **What.**
  - A per-show act template with act-out page targets.
  - Act bands derived from the act-break elements in the script.
  - An A/B/C/runner story colour per scene.
  - Later, a season view across episode files.
- **Why.** It serves TV breaking and production.
  - Formats differ per show and outlet.[^ui-230][^ui-231][^ui-232][^ui-228]
  - Rooms break A, B and C stories on whiteboards; writers may find the act break first and work backward.[^ui-227]
  - Rooms keep season-arc boards separate from episode outlines.[^ui-233]
  - One showrunner whose room moved to Zoom found that, without the whiteboard, shifting timelines were hard to map;[^use-225] a studio gave another remote room a tool that emulates a whiteboard and index cards.[^use-226]
  - A TV writer colours cards by storyline to see whether one runs too long.[^ui-235]
- **How it beats Final Draft.** No FD knowledge-base article connecting act breaks or teasers to the Beat Board or Outline Editor was found as of 2026-12-16. In FD13 an act is a formatting element the writer creates.[^ui-031][^ui-032][^ui-034] FD's Series Bible template is a Beat Board inside one document.[^fd-227] No FD article describes a cross-episode season board linked to episode scripts (KB search re-checked 2026-12-17); FD's Beat Board article only says one board can hold "the arc of a show season".[^ui-015][^ui-004] Arc Studio already syncs beats and act names between its season outline and each episode's beat board, both ways, so TV parity with Arc is the bar.[^edge-149]

**6. Setups & Payoffs as script-anchored links with ordering warnings (M–L).**
*Recommendation:*
- **What.**
  - The writer links a setup span to a payoff span.
  - Arcs are drawn on the Timeline and overview.
  - Deterministic warnings flag a payoff that now precedes its setup after a reorder, a setup with no payoff, and a payoff with no setup.
  - Each link shows the page distance between setup and payoff.
- **Why.** It serves rewriting. Re-outlining around plants and payoffs is a documented rewrite step.[^ui-246] Focused rewrite passes are how professionals work.[^ui-239] Direct user demand is thin: one App Store review.[^use-042]
- **How it beats Final Draft.** FD offers only tags for clues and payoffs.[^fd-280][^fd-101] Among rivals, Causality documents a setups/payoffs feature only through a tutorial title, and a single 2020 review says the Save the Cat! app integrates setups and payoffs.[^ui-142][^use-042] Script-anchored links with ordering warnings were not found in the sources checked for this project as of 2026-12-16, so the space is under-served rather than empty.

**7. A production-grade day/night track (S–M).**
*Recommendation:*
- **What.**
  - Label the rail's meaning.
  - Show INT/EXT next to the D/N glyph.
  - Offer an optional stripboard-colour mode (white, yellow, blue, green) with text kept alongside the colour.
  - Count day/night flips and story days, which can be derived from night-to-day transitions, with a writer override for flashbacks.
  - DAWN, DUSK and CONTINUOUS need their own handling; no convention source for them was found in the sources checked as of 2026-12-16.
- **Why.** It serves production handoff and continuity.[^ui-220][^ui-221][^ui-225][^ui-249]
- **How it beats Final Draft.** FD has a Navigator Time column and a Scene Report with time of day, but no visual D/N track was found in its documentation checked as of 2026-12-16, short of colouring scenes by hand.[^fd-101] Among writing tools, only a day/night statistic was found (Story Architect); production suites put D/N on stripboards after handoff.[^ui-139][^edge-119][^edge-155]

**8. Fix contrast and the colour system (S): a quick win to ship first.**
*Recommendation:* This ranks eighth on impact × evidence, but it is the cheapest item and blocks nothing, so it can ship before the others.
- **What.**
  - Lift the secondary greys to at least #868686 on #1F1F1F, or about #A9A9A9 to meet Apple's 7:1 aim.
  - Raise the act label and the rail to at least 3:1.
  - Give structure markers a reserved, non-character hue plus a glyph or line style.
  - Add a legend.
  - Offer Light and System themes.
  - Test with Increase Contrast.
- **Evidence.** WCAG and Apple guidance,[^ui-200][^ui-201][^ui-202][^ui-204][^ui-205] Android's theme guidance[^ui-208] and Okabe and Ito.[^ui-242]
- **How it beats Final Draft.** FD's accessibility record is mixed: in one 2018–2020 forum thread, blind writers reported that VoiceOver could not reach many FD11 interface elements, and an institutional note says its PDFs lack complete tags.[^edge-152][^edge-212] FD has shipped recent screen-reader fixes.[^fd-105] An accessible, documented planning view would be a differentiator.

**9. An "unplaced beats" area linked to the Timeline (M).**
*Recommendation:*
- **What.** Free-form cards with body text and links, for beats that are not yet scenes. Dropping one onto the Timeline creates the scene. Allow more than one board per project.
- **Why.** It serves breaking story. In task 03's sample, Beat Board and beat sheets (across FD, Save the Cat! and Arc Studio) are praised in 4 threads and 7 reviews; one long-time FD user calls the Beat Board "just about the most useful tool I've seen in any screenwriting software".[^use-119][^use-102][^use-042] Writers want free-form cards.[^use-177][^fi-215]
- **Precedent.** Arc Studio's Beat Inbox, Celtx's Unassigned View and Scrite's Unused Scenes all hold beats that are not yet placed; only Scrite turns a dropped card into a script scene.[^edge-108][^ui-128][^ui-121]
- **How it beats Final Draft.** FD board beats get no Goal until they are given a marker in the Outline Editor (made there or dragged into a lane).[^fd-101] By all appearances FD allows one board per script, and a user asks for tabbed boards.[^ui-042][^edge-200]

**10. Planning everywhere, and planning data that travels (M–L).**
*Recommendation:*
- **What.** Ship the Story Board on web and mobile, with movable cards. Export planning data to CSV, and to Fountain sections or FDX outline elements, so that it survives round trips.
- **Why.** Final Draft's Beat Board and Outline Editor are absent from its Cloud editor (Final Draft Writer), and FD Go has no card view.[^ui-013][^fd-112][^use-002] Mobile users ask for movable cards.[^use-021][^use-041] FD's board exports only to PDF.[^ui-006] A writer could not get FD index cards into Scrivener,[^edge-236] and another wants custom scene metadata carried through FDX.[^edge-235]
- **How it beats Final Draft.** It closes the platform gap and the export gap above.

**11. Make Audit a production-readiness check and Style Report descriptive (S–M).**
*Recommendation:*
- **What.**
  - Audit: deterministic checks for production and FDX round-trip readiness, such as scene numbers present and unique, locked pages and A-pages intact, cues without dialogue, scene headings without DAY or NIGHT, and setups without payoffs. Link each finding to its scene on the Timeline.
  - Style Report: descriptive and opt-in, showing counts and distributions (dialogue share, action density, scene lengths) rather than rules.
  - If Style Report is not AI-driven, consider an icon other than the sparkle/wand glyph, which writers may read as AI (judgement; the tab's behaviour is unverified).
- **Why.** It serves production handoff and polish passes. Script-supervisor software needs scene numbers and locked pages and crashes on badly formatted scripts, and scheduling software imports FDX.[^use-233][^use-234] Prescriptive rules can irritate writers (one hedged forum post about FD's font warning; a craft writer on page prescriptions).[^use-169][^ui-247]
- **How it beats Final Draft.** FD's Format Assistant flags problems such as cues without dialogue and empty elements, and can run before printing.[^fd-101][^fd-057][^fd-222] A link from its findings to a structure view was not found in the FD sources checked as of 2026-12-16.

## Scale test

The estimates use the screenshot's own geometry: the scene card is about 165 px tall in an 826-px-high capture, and the filter pills are about 102–140 px wide with about 11 px gaps. Absolute sizes depend on window size and display scaling; the proportions are what matter.

### Feature: 110 pages, 60 scenes, 25 speaking characters

| Element | Likely behaviour at scale | Label | Evidence |
|---|---|---|---|
| Vertical rail of scene cards | 60 × about 165 px is about 9,900 px, or about 12 capture heights before any row gaps. About 2–3 scenes fit below the header at once, so no whole-act view exists. | Design issue | [^ui-209] [^ui-243] [^ui-235] |
| Block size | It is unknown whether block height follows scene length. If fixed, a ⅛-page scene and a 6-page scene look alike and pacing is invisible. If linear at the sample's scale (about 130 px for ⅛ page), 110 pages would be impossibly long, so a compressed scale is needed. | Unverified; design decision needed | [^ui-117] [^ui-121] |
| Structure markers | Proportional markers would land inside arbitrary scenes, including mid-scene. Two markers inside one long scene would draw stacked lines on one block. Writer-placed markers avoid both. | Stacking: sample artefact. Placement: design issue | [^ui-214] [^ui-216] |
| "Follow a character" pills | 25 pills of about 115 px plus gaps, plus "Everyone", come to about 3,300 px: about 2.2 capture widths. The row needs search, overflow and grouping (main, supporting, by line count). | Design issue hidden by the 2-character sample | [^ui-134] |
| Character colours | No palette of 25 hues stays distinguishable, least of all under colour-vision deficiency. Names on chips keep cards readable, but colour dots alone in an overview would not be. | Design issue | [^ui-242] [^ui-200] [^ui-205] |
| Crowd scenes | A 10–12-character scene wraps its chips onto several lines, so card heights vary and the rail's rhythm breaks. | Design issue (minor) | Observation from layout |
| Day/night | 60 glyphs stay readable. At this scale, D/N flips and story-day counts become genuinely informative for continuity and scheduling. | Opportunity, not a problem | [^ui-221] [^ui-249] |
| Totals footer | Scales fine, and could become a length check against a target. | — | [^ui-240] [^ui-241] |

**Final Draft at the same scale.** At the zoom shown in featured-bb.jpg, the ruler spends about 43 px per page across a lane area about 507 px wide. 110 pages would need about 9 lane-widths of horizontal scrolling. Zoomed to fit, a page gets about 4.6 px and an average scene (about 1.8 pages) about 8 px, so the Script lane's scene labels disappear.[^fd-101][^ui-007] The Beat Board would hold 40–60 cards (a typical feature has about 40, and under 50 per John August[^ui-219][^ui-236]) on a canvas with zoom and pan; no search, filter or minimap for the board was found in the FD sources checked as of 2026-12-16.[^fd-101][^ui-045] Neither product has a good overview today, which is why recommendation 2 is an opening.

### TV episode: teaser plus 4–6 acts

| Element | Likely behaviour | Label | Evidence |
|---|---|---|---|
| Structure markers | Film markers (Midpoint, Act II turn, Climax) mean little in a teaser-plus-five-act drama or a cold-open-plus-four-act comedy, and act-outs vary by show. | Design issue | [^ui-231] [^ui-232] [^ui-230] |
| Act bands | TV acts often start on a new page via a dedicated act element. customapp could derive bands from those elements, but nothing visible shows act bands at all. | Design issue (unverified) | [^ui-034] [^ui-228] |
| Scene count | One teaser-plus-five hour, Hulu's *Wu-Tang: An American Saga*, runs 50–90 scenes in 43–51 pages. For that show, at about 165 px per card, that is about 8,250–14,850 px, or about 10–18 capture heights (one example, not a norm). | Design issue | [^ui-230] |
| A/B/C stories | Rooms think in A, B and C stories plus runners. The amber block colour has no visible storyline meaning, so story balance cannot be read. | Design issue (unverified) | [^ui-227] [^ui-231] [^ui-235] |
| Season arcs | Rooms keep season-arc boards apart from episode outlines. No cross-episode view is visible in customapp. No FD cross-episode board linked to episode scripts was found in the sources checked as of 2026-12-17 (its Beat Board can hold a season's arc inside one document). Arc Studio syncs beats and act names between its season outline and each episode's beat board. | Design issue / opportunity | [^ui-233] [^ui-015] [^ui-004] [^edge-149] |
| Cast | Recurring, guest and day players inflate the filter. It needs grouping by recurring vs guest. | Design issue | [^ui-233] |

## Method

**Inputs.**
- First-hand readings of both images, with zoomed crops and the measured contrast table (`research/notes/05-screens.md`).
- Three research slices run on 2026-12-16 with the deep-research method:
  - Q: Final Draft's visual planning features (`research/notes/task05/Q-fd-visual.md`);
  - R: visual planning in 21 rival screenwriting and plotting tools (`R-rival-visual.md`);
  - S: screenwriting practice and interface-design norms (`S-practice.md`).
- Earlier evidence, cited by its existing IDs: task 01 (fd-), task 02 (fi-), task 03 (use-) and task 04 (edge-).

Scores, severities, effort sizes and recommendations are the writer's judgements and are labelled as such.

**New sources for this task.** Task 05 logged 144 ui- rows in `research/sources.csv` (slice files: `research/notes/task05/sources_{Q,R,S}.csv`):
- **14 are Final Draft knowledge-base search queries** (slice Q), cited only as evidence of absence.
- **11 are pages task 04 had already logged:** 7 marked "ALSO LOGGED" when the two tasks read them in parallel, and 4 found to be the same page under another URL form (ui-100 = edge-108, ui-101 = edge-109, ui-146 = edge-149, ui-125 = edge-130). Where cited, they are cited by their edge- IDs.
- **That leaves 119 new unique pages: 85 T1, 29 T2 and 5 T3** (by slice: Q 32, R 37, S 50), plus the 14 search rows.
- **104 of the 119 are usable** by the log's used flags (75 T1, 24 T2, 5 T3). That includes ui-210 and ui-213, which the spot-check re-read on 2026-12-17. The other 15 were blocked, dead, embed-only or held no usable content; see Limitations.
- **The used flag.** On a ui- row, `used_in_deliverable = yes` means the page's content was usable and fed the task 05 notes; this file cites a subset of those rows. Pages cited here only to record that they were blocked stay flagged no.

The task's hard minimum (10 unique sources) and target (20+) are both met. This deliverable cites 134 distinct source IDs. Of these, 83 are ui- IDs: 65 content pages, 7 KB search queries used only for absence claims, and 11 blocked or dead pages named in Limitations. The rest come from earlier tasks: 14 edge-, 17 fd-, 1 fi- and 19 use- IDs.

**Absence claims** ("not found") cover only the sources checked for this project as of 2026-12-16 (one, ui-015, re-checked 2026-12-17):
- Final Draft: the FD13 Mac manual's Beat Board, Outline Editor and Navigator chapters, plus knowledge-base searches for story map, series bible, character arcs, act break, teaser, multiple beat boards and beat board slow.[^ui-003][^ui-015][^ui-016][^ui-031][^ui-032][^ui-042][^ui-045]
- Rivals: 45 readable T1 pages (ui-100 to ui-147, excluding the dead ends ui-108, ui-126 and ui-133; 11 of the 45 are the task 04 duplicates above), with the 21 search queries listed in `research/notes/task05/R-rival-visual.md` under "What was NOT found".

**Reddit** could not be accessed by any permitted route in task 03 or on re-test, so no Reddit content is used. The user evidence is task 03's substitute sample of forums, professional podcasts and app-store reviews.

**Verification.**
- **Fresh review.** A reviewer who had not seen the drafting checked this file against the task spec, the quality checklist and the citation standard on 2026-12-17. It found 4 must-fix, 19 should-fix and 11 nit items; all are fixed or answered (`research/notes/task05/review.md`, "Coordinator resolution").
- **Spot-check.** A separate verifier re-opened a seeded random sample of 14 of the 130 cited footnote IDs live on 2026-12-17 (≈10.8% by ID): 10 supported, 4 partly supported, 0 unsupported. All four partial items (ui-015, ui-143, ui-210, ui-213) and a version caveat on ui-029 are fixed (`research/notes/task05/spotcheck.md`).

## Limitations

- **One screen of customapp.** Only the Timeline tab was seen, in one static state. Scene Cards, Setups & Payoffs, Style Report and Audit are judged by their names alone. No interaction (drag, edit, keyboard, filter behaviour, hover) could be observed. Every "unverified" label above means exactly that.
- **One-scene sample.** customapp's behaviour at feature and TV scale is inferred from its layout and geometry, not observed. The marker-placement explanation is the most likely of three, not proven.
- **Final Draft's screenshot is its own demo.** It shows the short *Tangle & Mossy* sample in a 610 × 480 JPEG.[^ui-035] It is low-resolution and compressed, so FD's contrast could not be measured, and its truncated labels may look worse than on a large display.
- **No user testing.** No screenwriter used either view for this report. "Why it matters" rests on documented practice and on task 03's user evidence, whose professional slice is narrow: mostly Scriptnotes, whose hosts are a competitor's owner and a Fade In user.[^use-200][^use-201]
- **Reddit was inaccessible.** r/Screenwriting could not be read by any permitted route (a login wall and a bot challenge), in task 03 or on re-test, so no Reddit thread is cited. User evidence comes from task 03's substitute sample of forums, podcasts and app-store reviews.[^fd-400]
- **Sample biases.** App-store reviews, forums and issue trackers skew towards complaints, bugs and whoever chooses to post, and Apple's public review pages show its default "most helpful" selection, not every review. Many user-evidence points here are single reviews or single posts (for example use-013, use-025, use-042, use-137, use-169), and they are labelled as such where used.[^use-013][^use-025][^use-042]
- **Contrast was measured from a PNG.** The colour values are exact as rendered, but display colour profiles, OS contrast settings and the app's other states (hover, focus, selected) were not tested.
- **Blocked or dead sources:**
  - two AWN reviews of Final Draft 10;[^ui-024][^ui-036]
  - the Material Design 2 dark-theme page;[^ui-206]
  - the UMD copy of Shneiderman (1996), a scanned PDF with no text layer;[^ui-207]
  - ScreenSkills script-supervisor pages;[^ui-222][^ui-223]
  - MasterClass's breakdown article;[^ui-224]
  - a showrunner book excerpt;[^ui-226]
  - Arc Studio's features page;[^ui-108]
  - Celtx's Beat Sheet product page;[^ui-126]
  - Movie Magic Screenwriter's release notes.[^ui-133]
- **Re-read after drafting.** Two PDFs that the drafting fetch tool could not extract on 2026-12-16 were re-opened and read on 2026-12-17 by the spot-check: the Utrecht course copy of Shneiderman (1996), now cited for overview-plus-detail, and the official Save the Cat! teaching beat sheet (2010), which lists the 15 beat names with no page numbers. So the popular 110-page beat page numbers are still not cited: no official source checked gives them.[^ui-210][^ui-213]
- **Unresolved points:**
  - Why Final Draft removed the Story Map was never stated in any source checked.[^ui-003]
  - Scrite's documentation is old: the structure-tab article shows a 2021 beta (v0.2.15) and the relationship-graph article a 2020 beta (v0.5.0); the current UI may differ.[^ui-121][^ui-120]
  - Several rival claims are vendor claims (OpenDraft, Causality, Story Architect).[^edge-155][^edge-137][^edge-130]
- **Date range.** Practice and design sources date from 1996 (Shneiderman) to 2026; the cited user evidence runs from 2011 to 2026. Final Draft documentation spans the FD10 to FD13 manuals. Product documentation was read on 2026-12-16, 14 cited pages were re-opened on 2026-12-17, and all of it may change.

## Footnotes

[^ui-003]: Final Draft (Zendesk KB) — "KB search API: 'story map' (36 results)" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?per_page=50&query=story%20map · Tier T1 · accessed 2026-12-16 · applies to: Final Draft KB search run 2026-12-16 (absence evidence only)
[^ui-004]: Final Draft (Zendesk KB) — "What is the Beat Board?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/27608580196244.json · Tier T1 · accessed 2026-12-16 · applies to: 2024-06-16 (updated 2026-09-20) · "the arc of a show season or even a series itself"
[^ui-006]: Final Draft (Zendesk KB) — "Can I print or export the Beat Board?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15575071103764.json · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13/12/11 (KB article 2023-05-11, updated 2026-10-02)
[^ui-007]: Final Draft (Zendesk KB) — "How do I use the Outline Editor?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/27613546469652.json · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 (KB article 2024-06-16, updated 2026-09-14)
[^ui-009]: Final Draft (Zendesk KB) — "How do I send outline elements to my script?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/27719333052436.json · Tier T1 · accessed 2026-12-16 · applies to: 2024-06-19 (updated 2026-10-15)
[^ui-013]: Final Draft (Zendesk KB) — "Can I use Beat Board/Outline Editor in Final Draft Writer?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/44647614981396.json · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 desktop vs Final Draft Writer (Cloud) (KB article 2025-12-24, updated 2026-08-28)
[^ui-015]: Final Draft (Zendesk KB) — "KB search API: 'series bible' (21 results)" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?per_page=30&query=series%20bible · Tier T1 · accessed 2026-12-16 · applies to: Final Draft KB search run 2026-12-16 (absence evidence only)
[^ui-016]: Final Draft (Zendesk KB) — "KB search API: 'character arcs' (126 results)" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?per_page=30&query=character%20arcs · Tier T1 · accessed 2026-12-16 · applies to: Final Draft KB search run 2026-12-16 (absence evidence only)
[^ui-022]: Final Draft (Zendesk KB) — "How does the Index Card view work?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/27943028146580.json · Tier T1 · accessed 2026-12-16 · applies to: 2024-06-26 (updated 2026-11-07)
[^ui-024]: Animation World Network — "Review: Final Draft 10" (review). https://www.awn.com/animationworld/review-final-draft-10 · Tier T2 · accessed 2026-12-16 · applies to: date not stated · not read: WebFetch HTTP 403
[^ui-027]: Final Draft (Cast & Crew) repost of Ian Hart / Story Department — "Story Department: Final Draft 10 Reviewed" (review). https://www.finaldraft.com/blog/story-department-final-draft-10-reviewed · Tier T2 · accessed 2026-12-16 · applies to: Final Draft 10 (review 2016-09-23; reposted 2025-09-05)
[^ui-029]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Story Map" (video). https://www.youtube.com/watch?v=qqfBune8np0 · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 11 Story Map (video 2018-09-05)
[^ui-031]: Final Draft (Zendesk KB) — "KB search API: 'act break' (78 results)" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?per_page=25&query=act%20break · Tier T1 · accessed 2026-12-16 · applies to: Final Draft KB search run 2026-12-16 (absence evidence only)
[^ui-032]: Final Draft (Zendesk KB) — "KB search API: 'teaser' (5 results)" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?per_page=25&query=teaser · Tier T1 · accessed 2026-12-16 · applies to: Final Draft KB search run 2026-12-16 (absence evidence only)
[^ui-034]: Final Draft (Zendesk KB) — "How can I have each scene or act begin on a new page?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15575341475988.json · Tier T1 · accessed 2026-12-16 · applies to: 2023-05-11 (updated 2026-09-07)
[^ui-035]: Final Draft (Zendesk KB) — "How can I outline a script in Final Draft?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15573792158996.json · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13/12 (KB article 2023-05-11, updated 2026-12-13)
[^ui-036]: Animation World Network — "Final Draft 10 Review" (review). https://awn.com/blog/final-draft-10-review · Tier T2 · accessed 2026-12-16 · applies to: date not stated · not read: WebFetch HTTP 403 (same host as ui-024)
[^ui-037]: Final Draft (Zendesk KB) — "How do I manage tabs and columns in the Navigator in Final Draft 13?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/27842744738964.json · Tier T1 · accessed 2026-12-16 · applies to: 2024-06-23 (updated 2026-10-24)
[^ui-039]: Final Draft (Zendesk KB) — "How to Use Final Draft to go from Idea to Outline to Pages -- the 1-2-3 Workflow (video and Tech Tip article)" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15573793319060.json · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 12 and 13 (KB article 2023-05-11, updated 2026-11-14)
[^ui-042]: Final Draft (Zendesk KB) — "KB search API: 'multiple beat boards' (42 results)" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?per_page=20&query=multiple%20beat%20boards · Tier T1 · accessed 2026-12-16 · applies to: Final Draft KB search run 2026-12-16 (absence evidence only)
[^ui-044]: The Moral Premise Blog (Stan Williams) — "Final Draft 12's Beat Board, Outline, and Script Insertion Function" (blog). https://moralpremise.blogspot.com/2021/05/final-draft-12s-beat-board-outline-and.html · Tier T2 · accessed 2026-12-16 · applies to: Final Draft 12 (post 2021-05-04)
[^ui-045]: Final Draft (Zendesk KB) — "KB search API: 'beat board slow' (42 results)" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?per_page=15&query=beat%20board%20slow · Tier T1 · accessed 2026-12-16 · applies to: Final Draft KB search run 2026-12-16 (absence evidence only)
[^ui-104]: WriterDuet — "Cards Widget & View" (support-article). https://writerduet.com/article/211-cards-mode · Tier T1 · accessed 2026-12-16 · applies to: 2025-01-15
[^ui-108]: Arc Studio — "(404 Not Found)" (product-page). https://www.arcstudiopro.com/features · Tier T1 · accessed 2026-12-16 · applies to: date not stated · not read: HTTP 404
[^ui-109]: Plottr — "Timeline - Overview" (support-article). https://docs.plottr.com/article/54-timeline-overview · Tier T1 · accessed 2026-12-16 · applies to: 2024-07-03
[^ui-117]: Slugline — "Slugline 2 for Mac" (blog). https://sluglineapp.squarespace.com/blog/slugline2 · Tier T1 · accessed 2026-12-16 · applies to: 2020-05-05
[^ui-120]: Scrite — "Capturing Relationships Between Characters" (blog). https://www.scrite.io/capturing-relationships-between-characters/ · Tier T1 · accessed 2026-12-16 · applies to: Scrite v0.5.0 beta (post 2020-10-10)
[^ui-121]: Scrite — "Using the Structure Tab" (blog). https://www.scrite.io/using-the-structure-tab/ · Tier T1 · accessed 2026-12-16 · applies to: Scrite v0.2.15 beta screenshots (post 2021-05-24)
[^ui-126]: Celtx — "Never miss a beat (Beat Sheet)" (product-page). https://www.celtx.com/product/story-development/beat-sheet · Tier T1 · accessed 2026-12-16 · applies to: date not stated · not read: 301 redirect to celtxmaindomain.zesty.dev (vendor CMS host)
[^ui-128]: Celtx — "Beat Sheet" (support-article). https://support.celtx.com/hc/en-us/articles/11546214906007-Beat-Sheet · Tier T1 · accessed 2026-12-16 · applies to: 2026-05-06
[^ui-129]: Celtx — "Celtx Beat Sheet vs. Final Draft Beat Board: Best Beat Tool" (blog). https://blog.celtx.com/celtx-beat-sheet-vs-final-draft-beat-board/ · Tier T1 · accessed 2026-12-16 · applies to: 2026-04-15
[^ui-133]: Write Brothers (screenplay.com) — "Movie Magic Screenwriter 6.5 release notes" (release-notes). https://techsupport.screenplay.com/hc/en-us/articles/115001043892 · Tier T1 · accessed 2026-12-16 · applies to: date not stated · not read: HTTP 403 to WebFetch
[^ui-134]: WriterDuet — "Character Scenes Filter - Pro Feature" (support-article). https://www.writerduet.com/article/96-character-scenes-report · Tier T1 · accessed 2026-12-16 · applies to: 2025-03-27
[^ui-137]: Trelby — "Trelby Manual (v2.2)" (manual). https://www.trelby.org/assets/manual.html · Tier T1 · accessed 2026-12-16 · applies to: Trelby manual v2.2
[^ui-139]: Story Architect — "Text statistics" (support-article). https://starc.app/help/text-statistics · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^ui-142]: Hollywood Camera Work — "Causality tutorial videos" (video). https://www.hollywoodcamerawork.com/causality-videos.html · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^ui-143]: Write Brothers — "Movie Magic Screenwriter" (product-page). https://write-bros.com/movie-magic-screenwriter.html · Tier T1 · accessed 2026-12-16 · applies to: Movie Magic Screenwriter 6.5 / 6.7 pre-release
[^ui-200]: W3C WAI — "Understanding SC 1.4.1: Use of Color (Level A)" (other). https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^ui-201]: W3C WAI — "Understanding SC 1.4.3: Contrast (Minimum) (Level AA)" (other). https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^ui-202]: W3C WAI — "Understanding SC 1.4.11: Non-text Contrast (Level AA)" (other). https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^ui-203]: W3C WAI — "Understanding SC 2.1.1: Keyboard (Level A)" (other). https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^ui-204]: Apple — "Dark Mode - Human Interface Guidelines" (other). https://developer.apple.com/design/human-interface-guidelines/dark-mode · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^ui-205]: Apple — "Color - Human Interface Guidelines" (other). https://developer.apple.com/design/human-interface-guidelines/color · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^ui-206]: Google — "Dark theme - Material Design 2" (other). https://m2.material.io/design/color/dark-theme.html · Tier T1 · accessed 2026-12-16 · applies to: date not stated · not read: page requires JavaScript (WebFetch and curl return only the shell)
[^ui-207]: University of Maryland (Ben Shneiderman) — "The Eyes Have It: A Task by Data Type Taxonomy for Information Visualizations (PDF)" (other). https://www.cs.umd.edu/~ben/papers/Shneiderman1996eyes.pdf · Tier T2 · accessed 2026-12-16 · applies to: 1996 · not read: scanned image PDF with no text layer
[^ui-208]: Android Developers (Google) — "Implement dark theme" (other). https://developer.android.com/develop/ui/views/theming/darktheme · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^ui-209]: Digital Repository at the University of Maryland (DRUM) — "The Eyes Have It: A Task by Data Type Taxonomy for Information Visualizations (ISR TR 1996-66 record)" (other). https://drum.lib.umd.edu/items/155a868e-fb83-4115-9899-9187ea8c0498/full · Tier T2 · accessed 2026-12-16 · applies to: 1996
[^ui-210]: Utrecht University course page — "Shneiderman96.pdf (course copy of The Eyes Have It)" (other). https://webspace.science.uu.nl/~telea001/uploads/VACourse/Shneiderman96.pdf · Tier T3 · accessed 2026-12-16 (not extractable by the drafting fetch tool; re-opened and read 2026-12-17) · applies to: 1996 (overview first, zoom and filter, details on demand; p. 4)
[^ui-211]: UXmatters (Luke Wroblewski) — "Small Multiples Within a User Interface" (blog). https://www.uxmatters.com/mt/archives/2005/12/small-multiples-within-a-user-interface.php · Tier T2 · accessed 2026-12-16 · applies to: 2005-12-19
[^ui-213]: Blake Snyder Enterprises — "Save the Cat! Teaching Materials - Beat Sheet (PDF)" (other). https://savethecat.com/wp-content/uploads/2019/08/INSERT-4-STC_BeatSheet.pdf · Tier T1 · accessed 2026-12-16 (not extractable by the drafting fetch tool; re-opened and read 2026-12-17) · applies to: 2010 (lists the 15 beat names; no page numbers)
[^ui-214]: Save the Cat! — "What Is the Save the Cat Method? 15 Beat Sheet Guide" (other). https://savethecat.com/get-started · Tier T1 · accessed 2026-12-16 · applies to: Save the Cat! 15-beat method (undated official page)
[^ui-215]: Save the Cat! (Jamie Nash) — "A Writer's Guide to Beats and Beat Sheets" (blog). https://savethecat.com/about-the-beats/a-writers-guide-to-beats-and-beat-sheets · Tier T1 · accessed 2026-12-16 · applies to: 2026-05-21
[^ui-216]: sydfield.com (guest post by Natalia Lazarus) — "Utilizing Syd Field's Screenwriting Paradigm to Understand Script Timeline Structure" (blog). https://sydfield.com/?p=1769 · Tier T2 · accessed 2026-12-16 · applies to: 2019-06-05
[^ui-217]: The Writers Store (John Truby) — "Why Story Structure is the Key to Success" (blog). https://writersstore.com/blogs/news/why-story-structure-is-the-key-to-success · Tier T2 · accessed 2026-12-16 · applies to: 2020-11-24
[^ui-218]: The Story Department (Jack Brislee) — "The Sequence Approach" (review). https://thestorydepartment.com/the-sequence-approach/ · Tier T2 · accessed 2026-12-16 · applies to: 2010-02-19
[^ui-219]: Save the Cat! (Blake Snyder) — "The Board Says Yes... Or Not Quite Yet" (blog). https://savethecat.com/tips-and-tactics/the-board-says-yes-or-not-quite-yet · Tier T1 · accessed 2026-12-16 · applies to: 2007-02-13
[^ui-220]: StudioBinder — "How to Make a Better Shooting Schedule with a Stripboard" (blog). https://www.studiobinder.com/blog/shooting-schedule-stripboard/ · Tier T2 · accessed 2026-12-16 · applies to: 2025-04-05
[^ui-221]: StudioBinder (Brandon Night) — "What are Story Days and How They Work in a Script Breakdown" (blog). https://www.studiobinder.com/blog/how-to-mark-story-days/ · Tier T2 · accessed 2026-12-16 · applies to: 2020-07-05
[^ui-222]: ScreenSkills — "Script supervisor skills" (other). https://www.screenskills.com/skills-checklists/scripted-film-and-tv/script-supervisor-department/script-supervisor-skills · Tier T1 · accessed 2026-12-16 · applies to: date not stated · not read: 403 to WebFetch and curl (no-www variant 404)
[^ui-223]: ScreenSkills — "Script supervisor job description (PDF)" (other). https://www.screenskills.com/media/7610/final-jd-script-supervisor-110523.pdf · Tier T1 · accessed 2026-12-16 · applies to: date not stated · not read: 403 to WebFetch
[^ui-224]: MasterClass — "How to Break Down a Script" (blog). https://www.masterclass.com/articles/how-to-break-down-a-script · Tier T2 · accessed 2026-12-16 · applies to: date not stated · not read: 403 to WebFetch
[^ui-225]: HowToFilmSchool.com (Courtney Fereira) — "Script Breakdown" (blog). https://howtofilmschool.com/script-breakdown · Tier T3 · accessed 2026-12-16 · applies to: date not stated
[^ui-226]: RogerEbert.com — "Book excerpt: Showrunners: The Art of Running a TV Show by Tara Bennett" (other). https://www.rogerebert.com/features/book-excerpt-showrunners-the-art-of-running-a-tv-show-by-tara-bennett · Tier T2 · accessed 2026-12-16 · applies to: date not stated · not read: 403 to WebFetch and curl
[^ui-227]: Script Magazine (Eric Haywood) — "Writers' Room 101: Beats, Breaking, and Blending" (blog). https://scriptmag.com/features/writers-room-101-beats-breaking-blending · Tier T2 · accessed 2026-12-16 · applies to: 2014-09-09
[^ui-228]: Writers Guild Foundation (Lauren O'Connor) — "TV Format Fundamentals: Serialized Drama" (blog). https://wgfoundation.org/blog/2021/11/17/serialized-drama · Tier T1 · accessed 2026-12-16 · applies to: 2021
[^ui-230]: Writers Guild Foundation (Lauren O'Connor) — "Formatting Your Spec Script While Social Distancing: A Primer, Part 19" (blog). https://wgfoundation.org/blog/2022/2/8/formatting-your-spec-script-while-social-distancing-a-primer-part-19 · Tier T1 · accessed 2026-12-16 · applies to: 2022
[^ui-231]: Writers Guild Foundation (Lauren O'Connor) — "TV Format Fundamentals: Episodic Drama" (blog). https://www.wgfoundation.org/blog/2021/10/18/episodic-drama · Tier T1 · accessed 2026-12-16 · applies to: 2021
[^ui-232]: Writers Guild Foundation (Lauren O'Connor) — "TV Format Fundamentals: Single-Cam Sitcoms" (blog). https://www.wgfoundation.org/blog/2021/11/1/single-cam-sitcoms · Tier T1 · accessed 2026-12-16 · applies to: 2021
[^ui-233]: International Screenwriters' Association (Jim Sarantinos; orig. Creative Screenwriting) — "13 Types Of TV Writers' Rooms Whiteboards" (blog). https://www.networkisa.org/screenwriting_articles/view/13-types-of-tv-writers-rooms-whiteboards · Tier T2 · accessed 2026-12-16 · applies to: 2022-12-12
[^ui-235]: Complications Ensue (Alex Epstein) — "Index Cards" (blog). https://complicationsensue.blogspot.com/2008/09/index-cards.html · Tier T3 · accessed 2026-12-16 · applies to: 2008-09-12
[^ui-236]: johnaugust.com (John August) — "10 hints for index cards" (blog). https://johnaugust.com/?p=3876 · Tier T2 · accessed 2026-12-16 · applies to: 2010-02-03
[^ui-237]: IEEE VIS (Tanahashi & Ma) — "Design Considerations for Optimizing Storyline Visualizations" (other). https://ieeevis.org/year/2012/paper/infovis/design-considerations-optimizing-storyline-visualizations · Tier T2 · accessed 2026-12-16 · applies to: 2012
[^ui-238]: xkcd (Randall Munroe) — "Movie Narrative Charts" (other). https://xkcd.com/657/ · Tier T3 · accessed 2026-12-16 · applies to: date not stated
[^ui-239]: USC Today (Ryan Gilmour) — "So you wanna be a screenwriter, eh?" (other). https://today.usc.edu/top-gun-screenwriter-provides-a-how-to-guide-for-rewrites/ · Tier T2 · accessed 2026-12-16 · applies to: 2016-02-23
[^ui-240]: johnaugust.com (John August) — "How many pages?" (blog). https://johnaugust.com/2003/how-many-pages · Tier T2 · accessed 2026-12-16 · applies to: 2003-09-10
[^ui-241]: Script Magazine (Ray Morton) — "Meet the Reader: Length Does Matter" (blog). https://scriptmag.com/columns/meet-the-reader-screenplay-length-does-matter · Tier T2 · accessed 2026-12-16 · applies to: 2013-07-05
[^ui-242]: Masataka Okabe & Kei Ito (J*Fly) — "Color Universal Design (CUD): How to make figures and presentations that are friendly to Colorblind people" (other). https://jfly.uni-koeln.de/color/ · Tier T2 · accessed 2026-12-16 · applies to: 2002-11-20
[^ui-243]: Microsoft Research (Cockburn; Karlson; Bederson; ACM Computing Surveys 41(1)) — "A Review of Overview+Detail, Zooming, and Focus+Context Interfaces (PDF)" (other). https://www.microsoft.com/en-us/research/wp-content/uploads/2008/01/cockburn-ComputingSurveys09.pdf · Tier T2 · accessed 2026-12-16 · applies to: 2008
[^ui-244]: Edward Tufte (edwardtufte.com) — "Sparkline theory and practice" (blog). https://www.edwardtufte.com/notebook/sparkline-theory-and-practice-edward-tufte/ · Tier T2 · accessed 2026-12-16 · applies to: 2004-05-27
[^ui-245]: The Story Department (Jeffrey Scott) — "Get a 'God's-Eye View' of Your Story" (blog). https://www.thestorydepartment.com/get-a-gods-eye-view-of-your-story/ · Tier T2 · accessed 2026-12-16 · applies to: 2013-01-08
[^ui-246]: No Film School (Jason Hellerman) — "Why Crafting a Second Outline Is the Secret to the Rewrite Process" (blog). https://nofilmschool.com/script-outlines-rewrite · Tier T2 · accessed 2026-12-16 · applies to: 2023-08-08
[^ui-247]: Script Magazine (Erik Bork) — "How to Structure a Screenplay - In Defense of 'Formula'" (blog). https://scriptmag.com/features/structure-screenplay-defense-formula · Tier T2 · accessed 2026-12-16 · applies to: 2014-05-22
[^ui-249]: StudioBinder (Jon Cvack) — "Stop Making These 6 Common Shooting Schedule Mistakes" (blog). https://www.studiobinder.com/blog/stop-making-these-6-shooting-schedule-mistakes/ · Tier T2 · accessed 2026-12-16 · applies to: 2026-01-01
[^fd-011]: Final Draft (Cast & Crew) — "Final Draft 13 - The Best Screenwriting Software" (product-page). https://www.finaldraft.com/products/final-draft-13 · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 (current page)
[^fd-054]: Final Draft (Cast & Crew) — "Building Screenplay Structure | Final Draft®" (support-article). https://www.finaldraft.com/learn/building-screenplay-structure/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-057]: Final Draft (Cast & Crew) — "Finishing Your Script | Final Draft®" (support-article). https://www.finaldraft.com/learn/finishing-your-script/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-101]: Final Draft (Cast & Crew) — "Final Draft 13 User Guide (Mac)" (manual). https://www.finaldraft.com/downloads/manuals/fd13-user-guide-mac-exported.pdf · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 (Mac user guide; file dated 2026-07-10)
[^fd-103]: Final Draft — "Final Draft 13 release notes (13.0.x)" (release-notes). https://update.finaldraft.com/13/0/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13.0.0–13.0.3
[^fd-105]: Final Draft — "Final Draft 13 release notes (to 13.2.5)" (release-notes). https://update.finaldraft.com/13/2/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13.2.0–13.2.5
[^fd-112]: Final Draft — "KB category 'Final Draft Cloud, Writer and Vault' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/categories/37915725584916/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: Final Draft Cloud (Writer + Vault), 2026
[^fd-135]: Final Draft — "Final Draft 12 User Guide (Mac)" (manual). https://www.finaldraft.com/downloads/manuals/final-draft-12-user-guide-mac-exported.pdf · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 12 (Mac user guide)
[^fd-137]: Final Draft — "Final Draft 10 User Guide (Mac)" (manual). https://www.finaldraft.com/downloads/manuals/fd10mac.pdf · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 10 (Mac user guide)
[^fd-208]: Final Draft (Cast & Crew) — "How To Use Final Draft: The Outline Editor" (blog). https://www.finaldraft.com/blog/how-to-use-final-draft-the-outline-editor · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-15 (displayed)
[^fd-222]: Final Draft (Cast & Crew) — "Tech Tip: Reformatting" (blog). https://www.finaldraft.com/blog/tech-tip-reformatting · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-227]: Final Draft (Cast & Crew) — "Building Your TV Series Bible in Final Draft" (blog). https://www.finaldraft.com/blog/building-your-tv-series-bible-in-final-draft · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-07-02 (displayed)
[^fd-264]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Navigator 2.0 (Characters) - Final Draft 13" (video). https://www.youtube.com/watch?v=TUIs7PsAudU · Tier T1 · accessed 2026-12-16 · applies to: dated 2024-01-09
[^fd-274]: Final Draft (Cast & Crew) — "Tech Tips: Beat Board vs Index Cards" (blog). https://www.finaldraft.com/blog/tech-tips-beat-board-vs-index-cards · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-277]: Final Draft (Cast & Crew) — "Tech Tip: Breakdown your Script with the Story Map and Beat Board" (blog). https://www.finaldraft.com/blog/breakdown-your-script-with-story-maps-and-beatboard · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD11)
[^fd-280]: Final Draft (Cast & Crew) — "The Screenwriter's Toolbox Part V: Using Final Draft's tagging functions" (blog). https://www.finaldraft.com/blog/the-screenwriters-toolbox-part-v-using-final-drafts-tagging-functions · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-400]: Reddit — "r/Screenwriting search JSON (final draft 13)" (reddit-thread). https://old.reddit.com/r/Screenwriting/search.json?q=final+draft+13&restrict_sr=on&sort=relevance&t=all&limit=100 · Tier T3 · accessed 2026-12-16 · applies to: absence check — blocked: HTTP 302 redirect to old.reddit.com login wall (reason=lor2); score/comments n/a
[^fi-215]: No Film School — "'Fade In' Offers a Clean and Inexpensive Alternative to Popular Screenwriting Programs" (review). https://nofilmschool.com/2013/06/fade-in-screenwriting-software-review · Tier T2 · accessed 2026-12-16 · applies to: published 2013-06-03; version not stated (tested on OS X 10.7.5)
[^use-002]: Apple App Store RSS — "Customer Reviews RSS: Final Draft Go (US, most recent, page 1)" (app-store). https://itunes.apple.com/us/rss/customerreviews/page=1/id=1614876398/sortby=mostrecent/json · Tier T3 · accessed 2026-12-16 · applies to: 49 reviews dated 2026-03-22 to 2026-12-11, app versions 7.3.2–7.5.1
[^use-013]: Apple Mac App Store (developer Cast & Crew Production Software) — "App Store customer reviews: Final Draft 13 (Mac App Store) (US storefront)" (app-store). https://apps.apple.com/us/app/id6450966627?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 6 reviews dated 2024-03-14 to 2026-03-21, app version not shown
[^use-021]: Apple App Store (developer WriterDuet Inc.) — "App Store customer reviews: WriterDuet (iOS) (US storefront)" (app-store). https://apps.apple.com/us/app/id1237820649?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2024-09-26 to 2026-06-01, app version not shown
[^use-025]: Apple App Store (developer Arc Studio Labs) — "App Store customer reviews: Arc Studio Screenwriting (iOS) (US storefront)" (app-store). https://apps.apple.com/us/app/id1502887007?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2022-02-13 to 2025-08-05, app version not shown
[^use-041]: Apple App Store (developer Kaikki on haurasta Oy) — "App Store customer reviews: (beat) for iOS (GB storefront)" (app-store). https://apps.apple.com/gb/app/id6458740044?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 9 reviews dated 2024-06-23 to 2025-12-22, app version not shown
[^use-042]: Apple App Store (developer Blake Snyder Enterprises) — "App Store customer reviews: Save the Cat! (iOS) (US storefront)" (app-store). https://apps.apple.com/us/app/id1495073895?see-all=reviews · Tier T3 · accessed 2026-12-16 · applies to: 10 reviews dated 2020-05-08 to 2026-01-06, app version not shown
[^use-102]: Stage 32 — "Stage 32 Screenwriting Lounge: Screenwriting software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Screenwriting-software-15 · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2020 (6 years ago)
[^use-119]: Stage 32 — "Stage 32 Screenwriting Lounge: Final Draft vs other software" (forum-thread). https://www.stage32.com/lounge/screenwriting/Final-Draft-vs-other-software · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2023 (3 years ago)
[^use-137]: GitHub (project issue tracker) — "Beat GitHub issue #40: [Feature Request] Character Mapping Report Based on Appearances" (forum-thread). https://github.com/lmparppei/Beat/issues/40 · Tier T3 · accessed 2026-12-16 · applies to: 2021-01-13
[^use-169]: British Comedy Guide forums — "British Comedy Guide forums: Final Draft on offer" (forum-thread). https://www.comedy.co.uk/forums/thread/35399/ · Tier T3 · accessed 2026-12-16 · applies to: thread dated 2019-12-08
[^use-177]: Stage 32 — "Stage 32: "Note Card" Apps" (forum-thread). https://www.stage32.com/lounge/screenwriting/Note-Card-Apps · Tier T3 · accessed 2026-12-16 · applies to: thread dated ~2023 (3 years ago)
[^use-200]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes, Episode 646: Industry Software, Transcript" (blog). https://johnaugust.com/2024/scriptnotes-episode-646-industry-software-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2024-07-15
[^use-201]: johnaugust.com (Scriptnotes podcast) — "Transcript of Scriptnotes, 268 (Sometimes You Need a Montage)" (blog). https://johnaugust.com/2016/scriptnotes-ep-268-sometimes-you-need-a-montage-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2016-09-27
[^use-225]: Film Companion — "Writers Rooms Are Moving To Zoom Calls. Is It A Good Thing?" (blog). https://www.filmcompanion.in/features/bollywood-features/writers-rooms-are-turning-virtual-moving-to-zoom-calls-is-it-a-good-thing · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2020-04-03
[^use-226]: Television Academy (emmys.com redirect) — "The Zooming of Hollywood" (blog). https://www.televisionacademy.com/news/online-originals/zooming-hollywood · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2020-06-03
[^use-233]: ScriptE Systems — "ScriptE for iPad: Importing Scripts From Files" (manual). https://scriptesystems.squarespace.com/scripte-s-for-ipad-manual/import-script-from-files · Tier T1 · accessed 2026-12-16 · applies to: dated 2024 (page copyright; 'Aug 24')
[^use-234]: Entertainment Partners — "Importing Breakdown Sheets (Movie Magic Scheduling docs)" (manual). https://mms-docs.ep.com/Breakdown/ImportingBreakdownSheets.html · Tier T1 · accessed 2026-12-16 · applies to: dated n/a (footer 2026)
[^use-237]: johnaugust.com (Scriptnotes podcast) — "Transcript of Scriptnotes, Ep. 3 (Kids, cards, whiteboards and outlines)" (blog). https://johnaugust.com/2011/scriptnotes-ep-3-kids-cards-whiteboards-and-outlines-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2011-09-21
[^use-240]: johnaugust.com (Scriptnotes podcast) — "Scriptnotes, Ep 353: Bad Behavior — Transcript" (blog). https://johnaugust.com/2018/scriptnotes-ep-353-bad-behavior-transcript · Tier T2 · accessed 2026-12-16 · applies to: thread dated 2018-06-13
[^edge-119]: StudioBinder — "Screenwriting Software | StudioBinder" (product-page). https://www.studiobinder.com/screenwriting-software/ · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^edge-127]: Kaikki on haurasta Oy — "Beat (Mac App Store listing)" (app-store). https://apps.apple.com/us/app/beat/id1549538329?mt=12 · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^edge-108]: Arc Studio Labs — "The Plot Board (outlining)" (support-article). https://help.arcstudiopro.com/guides/the-plot-board-outlining/ · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^edge-130]: Story Apps (STARC) — "Story Architect (STARC) home" (product-page). https://starc.app/ · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^edge-137]: Hollywood Camera Work — "Causality" (product-page). https://www.hollywoodcamerawork.com/causality.html · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^edge-140]: Save the Cat! (Save the Cat! Inc.) — "The Save the Cat! Story Suite (screenwriting)" (product-page). https://savethecat.com/story-suite-for-screenwriting · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^edge-149]: Arc Studio Labs — "Season Outlines and Bibles" (support-article). https://help.arcstudiopro.com/guides/season-outlines-and-bibles/ · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^edge-152]: AppleVis forum — "A good suggestion for scripting or screen writing?" (forum-thread). https://www.applevis.com/forum/macos-mac-apps/good-suggestion-scripting-or-screen-writing · Tier T3 · accessed 2026-12-16 · applies to: 2018-05-11
[^edge-155]: Proteus Technologies Private Limited — "OpenDraft — Free Screenwriting Software" (product-page). https://open-draft.com/about/ · Tier T1 · accessed 2026-12-16 · applies to: 2026-12-15
[^edge-156]: Proteus Technologies Private Limited — "OpenDraft User Manual" (manual). https://open-draft.com/user-manual/ · Tier T1 · accessed 2026-12-16 · applies to: date not stated
[^edge-200]: ProductReview.com.au — "Final Draft 13 reviews" (review). https://www.productreview.com.au/listings/final-draft-13 · Tier T3 · accessed 2026-12-16 · applies to: 2024-08-19
[^edge-212]: Emerson College Instructional Technology Group — "Some Digital Accessibility Notes on Final Draft" (blog). https://websites.emerson.edu/itg/some-digital-accessibility-notes-on-final-draft/ · Tier T2 · accessed 2026-12-16 · applies to: 2021-11-19 (updated 2023-02-02)
[^edge-235]: Literature & Latte (Scrivener) forum — "When Compiling to FDX, Maintain Custom Metadata" (forum-thread). https://forum.literatureandlatte.com/t/145294.json · Tier T3 · accessed 2026-12-16 · applies to: 2025-01-16
[^edge-236]: Literature & Latte (Scrivener) forum — "How to Import Final Draft index cards to Scrivener in 2025" (forum-thread). https://forum.literatureandlatte.com/t/149980.json · Tier T3 · accessed 2026-12-16 · applies to: 2025-08-23
