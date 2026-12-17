# Task 05 review — output/screenshot_comparison.md

Fresh reviewer (did not see the drafting). Reviewed 2026-12-17 against `tasks/05-screenshot-comparison.md`, `docs/agents/quality-checklist.md`, `docs/agents/citation-standard.md` and the `screenwriting-ui-critique` skill (SKILL.md + references/screenwriter-workflows.md). Both screenshots were opened directly; colours and geometry of featured-ta.png were re-sampled with this reviewer's own PNG decoder (scratchpad script), and an enlarged crop of featured-bb.jpg's ruler was inspected. Line numbers (L) refer to `output/screenshot_comparison.md` as of this review (530 lines). The deliverable was not edited.

**Counts: 4 must-fix · 19 should-fix · 11 nits.** Verdict: **pass after fixes** — structure, coverage and citation hygiene are strong; the problems are one headline judgement that contradicts the deliverable's own scoring, two factual misstatements about Final Draft, an omitted rival precedent from a source the deliverable already cites, a number of over-generalised or flat absence claims, and the pending URL spot-check.

## Mechanical checks (all pass)

- Footnotes: 130 unique IDs referenced in the body; 130 definitions; 0 used-but-undefined; 0 defined-but-unused; 0 duplicate definitions. Prefix counts (ui 84, fd 16, fi 1, use 19, edge 10) match L365.
- All 130 IDs exist in `research/sources.csv` (all 144 ui- rows are merged).
- Footnote format: every definition has publisher, title, type, full URL, tier, access date and "applies to"; blocked pages are marked "not read".
- Quotes: 16 quoted strings, the longest 19 words (L189). All ≤25 words. No Reddit usernames or @handles.
- Tables: every table has a consistent column count (scripted check), so they render. Footnote definitions all sit at the end.
- Required headings: all present, in the task's order, with the exact side-by-side column names. A `## Method` section sits between Scale test and Limitations, which the checklist needs.

## Re-measurement log (screenshots)

- Image sizes (sips): featured-ta.png 1472×826, featured-bb.jpg 610×480. These match L16 and L40.
- Contrast colours, sampled from the PNG:
  - Values: subtitle, "Follow a character" and footer #676767 on #1F1F1F; ACT II #636363; rail #3F3E43 on #1E1E1E; meta about #9D9D9D on #242425; marker pink #EC637F.
  - Ratios recomputed: 16.48, 2.91, 2.74, 1.57, 5.72, 5.23, 6.72/6.27, 5.83/6.58 and 1.13. Thresholds: #868686 → 4.53, #A9A9A9 → 7.01, #696969 → 3.00.
  - All match L170–182 except the blue dot (N1).
- Marker geometry:
  - The amber block spans y = 475–603. The pink lines sit at y ≈ 512, 557 and 584, which is 29%, 64% and 85% of the block's height.
  - The gaps are 45 px and 27 px, a 5:3 ratio. That equals the gaps between 50%, 75% and 90% (see N2).
- Scene card height is about 165 px (y 472–637). The filter pills are about 140, 127 and 102 px wide with 11–12 px gaps. These match L318.
- In the FD ruler crop, a blue location line is at page 1 and the spacing is about 43 px per page. This matches L25 and L333.

## Findings

### Must-fix

**M1. The summary's headline verdict contradicts the scoring table and compares customapp with the wrong Final Draft view — L5 (also L105–112).**
- *Problem.* L5 says customapp "already fits the job writers spend most of their time on, rewriting a draft, better than Final Draft's Beat Board does". But the side-by-side table scores Rewrite speed FD 4 vs customapp 2 (L96) and Bidirectional editing FD 3 vs 2 (L93), and L101 tallies FD ahead on six criteria and customapp on one. The comparison also uses the wrong FD view. The Beat Board is FD's *breaking-story* tool. FD's script-derived rewriting views are Index Cards, Scene View (multi-select drag reorder), the Navigator and the Outline Editor's read-only Script lane, and all of them are built from the script (fd-101 pp.341, 391–405; Q-fd-visual.md L46, L69–75). L105–112 likewise sets customapp's derived Timeline against FD's "planning layer" only. Its list of derived precedents names Slugline, Beat and Scrite but not FD's own Script lane.
- *Over-claim.* "Most of their time" (L5) and "most of a professional's work" (L112) go beyond ui-239, which says *much* Hollywood work is rewriting. S-practice.md L110 records that no quantitative source was found and that a "90%" snippet was rejected.
- *Fix.* Restate along these lines: "customapp's Timeline is grounded in the script, so unlike FD's Beat Board and Outline goals it cannot drift from the draft. That makes it a promising base for rewriting. On visible evidence, though, it lacks the reorder and edit controls that FD's Index Cards and Scene View already give rewriters." Acknowledge FD's derived views (and the Script lane) in L105–112. Replace "most" with "much" (ui-239).

**M2. Factual error about Final Draft and time of day — L119 (it contradicts L289).**
- *Problem.* L119 says "In Final Draft, time of day shows only if the writer colours scenes by hand.[^fd-101]". The FD13 Mac manual has a Navigator **Time** column, with a worked example of a tab "set to show only night scenes" (fd-101; `research/raw/fd/manuals/fd13-mac.txt` L4703). Its **Scene Report** lists each scene's "time of day" (same file, L2508). L289 itself says "FD has time-of-day columns and reports".
- *Fix.* "In Final Draft, time of day appears in a Navigator column (filterable, e.g. night scenes only) and in the Scene Report. In its visual planning views (Beat Board, outline lanes) it shows only if the writer colours scenes by hand.[^fd-101]"

**M3. A rival character-presence map is omitted, although the deliverable cites the source that records it — L130, L240–246 (Rec 3) and the novelty framing of Rec 3.**
- *Problem.* L130 cites use-137 only as "A Beat user asked for a map of where characters appear". Task 03's coding of that same source (`research/reddit/coding.md` L983–984) records that the Beat developer **implemented it as a plugin, "Map Character Appearances"** (issue closed 2021-01-25). Task 04 states this explicitly (standout_features.md L226 "Beat already has a character-appearance plugin"; L265). The deliverable then lists Rec 3's precedents without it and concludes "No interactive per-scene presence heatmap was found inside any of the screenwriting editors compared" (L246). That is a contrary data point from the deliverable's own evidence base, silently left out. It also creates an inconsistency with task 04.
- *Fix.* Add Beat's "Map Character Appearances" plugin to the Rec 3 precedent list (form and interactivity unverified; plugin, not core). Correct L130 to say the request was implemented as a plugin. Qualify L246 to "no built-in interactive per-scene presence view was found in the 21 tools' pages checked; Beat offers a plugin (use-137)". In "How it beats Final Draft", note that the edge is integrating presence into the structure views, which is task 04's own conclusion.

**M4. The URL spot-check has not been done — L373.**
- *Problem.* The checklist requires re-opening at least 10% of cited URLs (≥13 of 130) and confirming they support the claims. L373 says the writer re-opened none and defers to a review that is not yet recorded.
- *Fix.* Run a seeded random spot-check of ≥13 cited URLs, weighted to load-bearing claims (suggested: ui-029, ui-007, ui-013, ui-134, ui-139, ui-142, ui-146, ui-121, ui-230, ui-216, use-013, use-233, fd-264). Record the result in L373 and in `tasks/progress.md`.

### Should-fix

**S1. Absence claims are stated as facts instead of "not found in N sources checked" — L8, L91, L92, L94, L161, L213, L343.**
- *Final Draft absences.* "Final Draft has no drift indicator and no presence chart" (L8). "TV act breaks are not connected to the lanes" (L91). "FD never compares a beat's Goal…" (L92). "The board has zoom and pan but no search, filter or minimap" (L94). "Final Draft has none either" (L343). Q-fd-visual.md treats all of these as inferences from absence in fd-101 pp.312–352 and in KB searches (Q L18 "Inference … Still to confirm"; L86; L111–113; L123).
- *Rival absence.* "None of the rival tools compared places structure points automatically" (L161, also L213) over-reaches. R-rival-visual.md shows that for several tools placement is "not stated": Save the Cat! Story Suite (ui-132), Causality (ui-122), Movie Magic Screenwriter templates (ui-143). Plottr's Structure button "auto-populates" headings (ui-109).
- *Fix.* Rephrase each as "not documented in the FD13 manual chapters and KB searches checked (IDs)" or "not found in the 45 rival pages checked as of 2026-12-16". For L161/L213, say "none of the tools whose documentation describes placement places structure points automatically".

**S2. Goal mechanics are misstated — L98, L308, and L34 (incomplete).**
- *Problem.* L98 says "Goals appear only on beats created through the Outline Editor". L308 says "FD board beats get no Goal unless they are made through the lanes". Per fd-101 pp.316, 339, 346 (Q L14), **dragging a board-made beat into a lane also gives it a Goal**.
- *Fix.* "…only on beats that have a marker in the Outline Editor (created there or dragged into a lane)". At L34 add "until it is dragged into a lane".

**S3. The screenshot description is inaccurate: "body text overflowing the fixed card size" — L36.**
- *Problem.* In featured-bb.jpg, the body text of "The Creature!" and "T & M grow closer" is cut off by the window's bottom edge. No card visibly overflows within its own frame. FD beats are also resizable and their body text scrolls inside the beat (fd-101 pp.315, 318; Q L22–23).
- *Fix.* "body text cut off by the bottom of the window".

**S4. The source-count headline contradicts the evidence log and progress.md — L358–365.**
- *Problem.* `research/sources.csv` (and the fragment rows) mark ui-100, ui-101 and ui-146 as "SAME PAGE as edge-108/edge-109/edge-149 … not counted as new for task 05". `tasks/progress.md` L71 records "119 new unique pages". The deliverable calls these "may be" duplicates and leads with 122 pages / 105 usable. Recomputed from sources.csv: **119 distinct new pages (85 T1, 29 T2, 5 T3; Q 32, R 37, S 50), 102 usable (74 T1, 24 T2, 4 T3).** In addition, L360 says duplicates "are cited by their edge- IDs", but ui-100 and ui-146 are cited by their ui- IDs (L161, L188, L213, L268, L307, L343).
- *Fix.* Lead with 119/102 and drop the "conservative count" sentence. Either cite edge-108 and edge-149 in place of ui-100 and ui-146, or add a note to L360 explaining the exception.

**S5. "FDX is … the one scheduling and script-supervisor software imports" over-claims — L97.**
- *Problem.* ScriptE imports PDF, FDX or .mmx (use-233). Movie Magic Scheduling imports .fdx, .sex or Movie Magic Screenwriter files (use-234).
- *Fix.* "…a format that Movie Magic Scheduling and ScriptE both import (alongside PDF or Movie Magic files)".

**S6. The day/night novelty claim ignores production stripboards in rival suites — L119, L289.**
- *Problem.* "No rival timeline with per-scene day/night markers was found" holds only for writer-facing structure views. Stripboards encode D/N per scene by convention (ui-220), and rivals ship them: StudioBinder, one of the 21 tools, syncs scripts into stripboards (ui-136 = edge-119); so does OpenDraft (edge-155) and Arc's production beta (standout_features.md L157).
- *Fix.* Scope the claim: "no rival *writing/structure* timeline with per-scene D/N was found; production suites (StudioBinder, OpenDraft) show D/N on stripboards after handoff". Keep the opportunity framed as "D/N in the writer's own structure view, before handoff".

**S7. The setups/payoffs claim "only Causality" sits beside a contrary source that is not reconciled — L80, L278 (vs L136).**
- *Problem.* L136 cites a 2020 App Store review saying Save the Cat!'s app has "setups and payoffs … tightly integrated" (raw review: `appstore_web_stc_us.json`, 2020-05-08). L80 and L278 still say only Causality has such a feature, and L80 calls it "a potential differentiator". Causality's evidence is also a tutorial title only, with mechanics not explained (R L69).
- *Fix.* At L80 and L278 add: "a 2020 user review says the Save the Cat! app integrates setups and payoffs (use-042, single source); Causality's is known only from a tutorial title". Soften "differentiator" to "under-served; at least two rivals touch it". This applies the checklist item "contradictions surfaced, not silently resolved".

**S8. Single sources are presented as patterns or plurals.**
- L192 "Writers praise Arc Studio because dragging beats moves the script" and L252 "Arc Studio users praise…". This is one review (use-025, 2025-03-17).
- L119 "Writers already note D/N in their own outlines". This is one writer (ui-245).
- L190 "Writers use boards to 'see the whole episode at a glance'". This is one TV writer (ui-235).
- L301 "blind writers using VoiceOver with FD11…". This is one forum thread, 2018–2020 (edge-152). Date it.
- L341 "A teaser-plus-five hour can run 50–90 scenes in 43–51 pages". This is **one show**, Hulu's *Wu-Tang: An American Saga* (ui-230; S-practice.md L60). Name it, and treat the 10–18-screen figure as one example.
- L306 "The Beat Board is FD's most praised planning tool". Task 03 counts "Beat Board / beat sheet" at 4 threads and 7 reviews across FD, Save the Cat! and Arc (features_use.md L21, L105; rank 19). That is not a ranking of FD's planning tools. Say "praised in 4 threads and 7 reviews (task 03)".
- L198 "Prescriptive style rules irritate experienced writers, as Final Draft's font warning did". This is one hedged forum post ("or it used to"; features_use.md L145 flags it single-source), and "experienced" is unsupported. ui-247 is about page prescriptions, not style rules.

**S9. "Several reject page targets outright" — L212.**
- *Problem.* Only Truby rejects them outright (ui-217). Field treats page numbers as secondary to form (ui-216). Bork calls beat sheets useful "educational tools" but objects to page prescriptions (ui-247).
- *Fix.* "…give ranges, not fixed pages; one (Truby) rejects act breaks outright".

**S10. Arc Studio's TV sync is over-stated — L268 and L343.**
- *Problem.* "Arc Studio already syncs season outlines with episode scripts both ways". ui-146 (R L16–17) documents two-way sync of **beats and act names** between the season outline and each episode's Beats board, not of script text.
- *Fix.* "syncs beats and act names between the season outline and each episode's beat board both ways".

**S11. Precedents for an "unplaced beats" area are over-stated — L307.**
- *Problem.* "Arc Studio's Beat Inbox, Celtx's Unassigned View and Scrite's Unused Scenes do this" (this = dropping a beat onto the Timeline creates the scene). Only Scrite documents this: dragging onto the timeline adds the scene to the screenplay (ui-121). Arc's Beat Inbox holds disconnected beats, which are connected by dragging onto an existing script paragraph (ui-100). Celtx's Unassigned View is a free canvas whose beats anchor to page columns, not scenes (ui-128).
- *Fix.* "All three hold beats that are not yet placed; only Scrite turns a dropped card into a script scene."

**S12. Audit is said to name a job "Final Draft serves only indirectly" — L7.**
- *Problem.* FD's Format Assistant is a direct format check with an optional pre-print scan (L82; fd-057, fd-222; features_fd.md L129).
- *Fix.* "Setups & Payoffs names a job FD serves only indirectly (tags); Audit's closest FD equivalent is the Format Assistant."

**S13. Scores and descriptive text in the side-by-side table are inconsistent — L95, L98, L99, L101.**
- L95: Character insight is scored customapp 3 and marked a customapp advantage, yet it says "Behaviour beyond the filter is unverified". It is not marked *provisional*, while the other unverified rows are. Mark it provisional.
- L98: "clear tab names" conflicts with L81 ("the name is ambiguous") and Problem 11 (L198, "do not say what they check"). Change to "clear names for three tabs; Style Report and Audit are ambiguous".
- L99: "Names do accompany every colour" is untrue for the amber block, whose colour has no label or legend (L59, Problem 7). Fix it.
- L101: also give the tally on criteria judgeable from the screenshot: FD ahead on 3 (structure literacy, density, accessibility weakly), customapp on 1, 2 even, 1 split. The other 3 FD leads rest on provisional (unseen) customapp scores. Put this in the summary, so FD's lead is not over-read.

**S14. Style Report and Audit get no recommendation — L201–314 (objective 2: "graphing and options").**
- *Problem.* Both tabs are covered in the tab table and Problem 11, so the acceptance criterion is technically met. But they are the "options" most likely to beat FD, and the deliverable already holds the evidence: use-233 (ScriptE needs scene numbers and locked pages, and crashes on badly formatted scripts), use-234, Format Assistant (fd-057, fd-222), and the irritation at prescriptive rules (ui-247).
- *Fix.* Add a short Rec 11: a deterministic **Audit** for production readiness and FDX round-trip (scene numbering, locked/A-pages present, cues without dialogue, D/N missing from headings, unmatched setups), each finding linked to its scene on the Timeline. Make **Style Report** descriptive and opt-in (counts and distributions, not rules). Effort S–M. Beats FD because Format Assistant checks formatting only and is not tied to the structure views.

**S15. The Limitations section has gaps — L375–397.**
- (a) Reddit's inaccessibility appears only in Method (L371). Add it to Limitations, as the checklist and the brief require.
- (b) The checklist's sample-bias item is missing. Add: app-store reviews and forums skew to complaints and to single reviews; many user-evidence points here are single reviews (use-013, use-025, use-042).
- (c) The date range "Practice sources run from 2003 to 2026" (L397) is wrong. Cited sources go back to 1996 (ui-209 Shneiderman), 2002 (ui-242 Okabe & Ito), 2004 (ui-244) and 2005 (ui-211). Say "1996–2026", and give the user-evidence range (2011–2026 for the cited use- items).
- (d) Add that Scrite's structure-tab docs date from a 2021 beta (v0.2.15, ui-121), as already done for the 2020 relationship graph (L395).

**S16. Rec 8 is called "first" but ranked eighth — L291.**
- *Problem.* "Fix contrast and the colour system first (S)" is placed 8th of 10.
- *Fix.* Explain that it is a quick win to ship first despite its lower impact ranking, or re-order. Also consider a one-line priority table above the recommendations (rank · effort · workflow · evidence strength), so a developer can scan it.

**S17. The Gulino claim is misworded — L156.**
- *Problem.* "Gulino's sequences fit only 6 of the 11 films he analyses". Per ui-218 (S L37), it is the **eight-sequence count** that 5 of the 11 films do not fit (they have 16, 12, 9, 9 or 7 sequences). The sequence approach itself applies to all of them.
- *Fix.* "the eight-sequence count fits only 6 of the 11 films".

**S18. The `used_in_deliverable` flags in sources.csv do not match the deliverable (log hygiene, not the deliverable).**
- *Problem.* 49 ui- rows are flagged `yes` but are not cited in screenshot_comparison.md (e.g. ui-004, ui-008, ui-023, ui-025, ui-101, ui-102, ui-110, ui-123). The 13 blocked or dead rows that *are* cited (in Limitations) are flagged `no`.
- *Fix.* Re-flag `yes` = cited in output/screenshot_comparison.md, or define the flag in the Method.

**S19. Problem 2's label claims more than is verified — L189.**
- *Problem.* The label "Design issue (only film markers are visible; TV templates unverified)" asserts a design issue from a film test script, where film markers are expected.
- *Fix.* "Unverified — design risk: no TV markers visible on a film sample". Keep "High for TV writers" as conditional.

### Nits

- **N1.** The blue filter dot ratio recomputes to 6.58:1, so 6.6:1 rather than 6.5:1 (L177). All the other ratios and the #868686/#A9A9A9/#696969 thresholds reproduce exactly.
- **N2.** Marker positions re-measured at 29%, 64% and 85% of the block (L52, L142 say 30/65/87). That is within tolerance. Optional strengthening for L149: the gaps between the three lines are 45 px and 27 px, a 5:3 ratio. That matches fractions such as 50%, 75% and 90% of script length, and y ≈ 422 + 180·f reproduces all three lines to within 1 px. This is measured support for explanation 2 (still not proof). Save the Cat!'s 80% Break into Three would give a 3:1 ratio instead.
- **N3.** "Two markers inside one long scene would draw crossing lines on one block" (L326). The lines are parallel; say "stacked lines".
- **N4.** Date fi-215 at L197 (a 2013 review of Fade In).
- **N5.** L189: "teaser plus five or six acts" should read "six acts, or a teaser plus five" (ui-231).
- **N6.** L264 "find the act break first": the source says writers *may* (ui-227). L266: use-226 does not say rooms missed the whiteboard; it says a studio supplied a whiteboard-emulating tool. Cite use-225 alone for "missed".
- **N7.** L172 calls the ACT II label "large bold". Its cap height is about 18 px in what is probably a 2× capture, so about 12–13 pt at 1×, which may not count as large text. It fails at 4.5:1 or 3:1 either way; add that note.
- **N8.** L44 calls them "pill tabs", but they are rounded rectangles. Optional: Style Report's sparkle/wand icon is the glyph commonly used for AI features. Note it as unverified, because task 06's non-AI framing and writers' AI sentiment depend on it.
- **N9.** The summary (L5–8) is 4 lines but about 200 words. Trim it once M1 and S12 are applied.
- **N10.** L142: "ACT II, Midpoint, Act II turn and Climax all point at scene 1". Only the three pink markers have pointer lines; the grey ACT II label sits beside the block with no line.
- **N11.** L112 and L225 cite Scrite as precedent without noting that its docs are a 2021 beta (see S15d).

## Evidence-fidelity log (claims re-verified against notes, CSV rows or raw files)

| # | Line | Claim | Checked against | Result |
|---|---|---|---|---|
| 1 | L16, L40 | Image sizes 610×480 JPEG; 1472×826 PNG | sips | ✓ |
| 2 | L16 | featured-bb.jpg is an FD13 product-page gallery image | fd-011 notes | ✓ |
| 3 | L34 | Goal definition quote, p.316; board-made beats have no Goal, p.314 | Q L13–15 | ✓ quote; incomplete (S2) |
| 4 | L25 | ⅛-page ticks, blue location line, read-only Script lane | Q L45–51; own crop | ✓ |
| 5 | L170–182 | All 9 contrast rows and 3 thresholds | own re-sampling and recomputation | ✓ (N1 rounding) |
| 6 | L166 | WCAG 2.2: 4.5 / 3 / 3 | S L121–124 | ✓ |
| 7 | L180 | Apple: ≥4.5, aim for 7:1 in small text | S L128 | ✓ |
| 8 | L194 | ~8% of Caucasian men have red-green CVD | S L134 (ui-242) | ✓ |
| 9 | L154 | Save the Cat! 20/50/80% | S L33 | ✓ |
| 10 | L155 | Field quote (18 words) | S L36 | ✓ |
| 11 | L156 | Gulino 6 of 11 | S L37 | ✗ wording (S17) |
| 12 | L157–159 | Truby, Bork, one scene can hold several beats | S L35, L38–39 | ✓ |
| 13 | L161 | Scriptnotes: Story Map assumes 120 pp | use-201 notes | ✓ |
| 14 | L191 | 120-page ceiling, executives prefer ~110 | S L100–101 | ✓ |
| 15 | L93, L109 | FD13 reviewer: Send to Script duplicates; wants two-way sync | raw appstore_web_fd13mac_us.json, 2025-03-15 | ✓ (single review) |
| 16 | L192, L252 | Arc users praise beats that move the script | raw Arc review, 2025-03-17 | ✓ single review (S8) |
| 17 | L313 | Mobile users ask for movable cards | raw WriterDuet 2025-08-11; Beat 2024-07-18 | ✓ |
| 18 | L136 | STC app review praises setups/payoffs | raw STC review, 2020-05-08 | ✓; contradicts L80/L278 (S7) |
| 19 | L313 | FD Go has no card view; Cloud lacks Beat Board / Outline Editor | features_use L140; fd-112, ui-013 | ✓ |
| 20 | L126 | "see how often different characters interact" | fd-264; Q L87 | ✓ |
| 21 | L196, L243 | WriterDuet Any/All; "This is not an analytical report" | R L104 | ✓ |
| 22 | L241–242 | Trelby static PDF chart; Starc read-only reports | R L120–122, L91 | ✓ |
| 23 | L246 | No presence view in the editors compared | coding.md L983–984; standout L226, L265 | ✗ Beat plugin omitted (M3) |
| 24 | L341 | 50–90 scenes in 43–51 pp | S L60 | ✗ one show (S8) |
| 25 | L285 | Stripboard colours white/yellow/blue/green | S L78 | ✓ |
| 26 | L116–117 | Story days; D/N flip turnaround | S L81–82 | ✓ |
| 27 | L97 | FDX is "the one" format imported | use-233, use-234 notes | ✗ over-claim (S5) |
| 28 | L119 | FD shows time of day only via hand colouring | fd13-mac.txt L2508, L4703 | ✗ (M2) |
| 29 | L268 | Arc syncs season outline ⇄ episode scripts | R L16–17 | ✗ over-claim (S10) |
| 30 | L307 | Arc / Celtx / Scrite create a scene on drop | R L9, L62, L95–99 | ✗ only Scrite (S11) |
| 31 | L301 | FD11 VoiceOver gaps; untagged PDFs; recent fixes | edge-152, edge-212, fd-105 notes | ✓ (date it) |
| 32 | L224 | Story Map quote (2016); absent from the FD12 manual | Q L105; fd-135 notes | ✓ |
| 33 | L134 | Bloat is the top "least useful" complaint | features_use L19, L128 | ✓ |
| 34 | L306 | "most useful tool…" quote; "most praised planning tool" | features_use L105 | quote ✓; ranking ✗ (S8) |
| 35 | L318–333 | 165-px card, pill widths and gaps, 12 screens, ~43 px per FD page, 4.6 px when zoomed to fit | own measurement | ✓ |
| 36 | L358–365 | 122 new / 105 usable | sources.csv flags; progress.md L71 | ✗ log says 119 / 102 (S4) |

## Verdict against acceptance criteria and checklist

| Item | Verdict |
|---|---|
| AC: ≥10 unique sources (target 20+), stated in Method | **Pass.** Restate as 119 distinct new, 102 usable (S4). |
| AC: every recommendation tied to cited user evidence or documented practice | **Pass.** Recs 1–10 each cite practice and/or user evidence. Fix the single-source plurals (S8). |
| AC: addresses all five tabs, "Follow a character", day/night timeline and structure markers | **Pass.** Tab table L76–82; filter in Problem 9, Rec 3 and the Scale test; D/N in L114–119, Problem 6 and Rec 7; markers in L140–162, Problem 1 and Rec 1. Style Report and Audit lack a recommendation (S14). |
| AC: reviewed by a fresh subagent | **Done** (this file). |
| Required headings and table columns | **Pass.** |
| Fairness: customapp judged at scale, unverified behaviour labelled, artefact vs design calls reasoned | **Mostly pass.** The scale test and the provisional labels are good. The headline verdict is unfair and inconsistent (M1). Fix the Character-insight provisional label (S13) and Problem 2's label (S19). |
| FD capabilities stated accurately | **Partial.** Goals plan-only ✓; board↔outline two-way ✓; outline→script one-way ✓; no presence chart ✓ (but phrase it as not found, S1). Time of day ✗ (M2). Goal-on-drag ✗ (S2). Beat cards are resizable, not fixed (S3). |
| Evidence: every factual sentence footnoted; IDs in sources.csv; no orphans | **Pass.** Screenshot observations are explicitly declared uncited (L12), which is acceptable. |
| Evidence: spot-check ≥10% of cited URLs | **Fail until done** (M4). |
| Evidence: quotes ≤25 words; no usernames | **Pass.** |
| Evidence: absence claims list queries and sources | **Partial.** Method L367–369 lists them, but several body claims are flat (S1, S6, S7). |
| Evidence: contradictions surfaced | **Partial.** STC setups/payoffs (S7); Beat plugin (M3). |
| Content: publicly mentioned vs confirmed current, with versions/dates | **Mostly pass.** Date the Scrite structure docs, fi-215 and edge-152 (S15d, N4, S8). |
| Content: opinions labelled | **Pass.** Recommendations are marked *Recommendation:*; scores are labelled as judgements. |
| Content: Limitations (one screen, other tabs, FD sample, low-res JPEG, no user testing, Reddit, sample bias, date range) | **Partial.** Reddit is missing from Limitations, sample bias is missing, and the date range is wrong (S15). |
| Form: summary 3–5 lines (task) / 5–10 (checklist), actionable | **Pass on length.** The content needs M1 and S12. |
| Form: markdown renders; footnotes at the end, each used and defined | **Pass.** |
| Form: file in output/ with the exact name | **Pass.** |

**Overall: pass after fixes.** Apply M1–M4. S1–S17 and S19 are quick text edits; S18 is log hygiene. Then mark Task 05 done in `tasks/progress.md`, with the spot-check result.

## Coordinator resolution (fixer, 2026-12-17)

Applied to `output/screenshot_comparison.md`. Totals: must-fix 4/4 fixed; should-fix 18 fixed + 1 answered (S18); nits 11/11 applied. Self-check after edits: 134 distinct footnote IDs used = 134 defined (0 undefined, 0 unused, 0 duplicate), all in sources.csv, every definition URL and tier equal to the CSV row, longest quote 19 words, all tables consistent, Summary verdict 5 lines.

- **M1** fixed: Summary rewritten to match the scores (FD 6, customapp 1, 2 even, 1 split; 4 customapp scores provisional); "better than Final Draft" claim removed; FD's script-derived views (Index Cards, Scene View, Navigator, Script lane) acknowledged in "Where customapp is already strong"; "most" → "much" (ui-239).
- **M2** fixed: time of day now described as a filterable Navigator Time column plus the Scene Report (fd-101), hand-colouring only in the visual planning views; Rec 7 aligned.
- **M3** fixed: Beat's "Map Character Appearances" plugin added to the "already strong" bullet, Rec 3 precedents (plugin, form unverified) and the qualified absence line; "How it beats FD" now says the edge is integration, citing task 04's Rec 4.
- **M4** fixed: Method "Verification" records the review counts and the spot-check (14/130 ≈ 10.8%: 10 supported, 4 partly, 0 unsupported; all fixed). progress.md left to the coordinator (fixer may not edit it).
- **S1** fixed: L8, L91, L92, L94, L161, L213, L343 rephrased as "not found in the sources checked as of 2026-12-16"; rival placement claim scoped to tools whose docs describe placement, with STC Story Suite, Causality and MMS named as "not stated" (edge-140, edge-137, ui-143).
- **S2** fixed: L34, L98, L308 now say a Goal appears once a beat has an Outline Editor marker (created there or dragged into a lane).
- **S3** fixed: "body text cut off by the bottom of the window"; resizable/scrolling beats noted (fd-101).
- **S4** fixed: Method uses 144 rows → 14 search + 11 duplicates → 119 new unique pages (85/29/5; Q 32, R 37, S 50), 104 usable by used flags (75/24/5, after ui-210/ui-213 re-flag); conservative-count sentence dropped; ui-100 → edge-108 and ui-146 → edge-149 throughout.
- **S5** fixed: "Movie Magic Scheduling and ScriptE both import it (alongside PDF or Movie Magic files)".
- **S6** fixed: D/N claim scoped to writing/structure timelines; StudioBinder and OpenDraft stripboards after handoff added (ui-220, edge-119, edge-155); opportunity framed as D/N in the writer's own view.
- **S7** fixed: tab table and Rec 6 now cite the 2020 STC review (use-042, single source) and say Causality is known only from a tutorial title; "differentiator" → "under-served".
- **S8** fixed: Arc praise (one review, both places), D/N outlines (one writer), "whole episode at a glance" (one TV writer), VoiceOver thread dated 2018–2020, Wu-Tang named as one example, Beat Board praise stated as task 03's 4 threads/7 reviews, font-warning line reworded as single hedged source.
- **S9** fixed: "ranges or percentages, not fixed pages ... one, Truby, rejects act breaks outright".
- **S10** fixed: Arc syncs "beats and act names between its season outline and each episode's beat board" (Rec 5, Scale test).
- **S11** fixed: all three hold unplaced beats; only Scrite turns a dropped card into a scene.
- **S12** fixed in Summary: Setups & Payoffs served by tags only; Audit's nearest FD equivalent is the Format Assistant.
- **S13** fixed: Character insight marked provisional; "clear names for three tabs; Style Report and Audit ambiguous"; amber block has no label; tally split into visible-evidence vs provisional criteria (also in Summary).
- **S14** fixed: new Rec 11 (deterministic production-readiness Audit linked to Timeline scenes; descriptive opt-in Style Report), citing use-233, use-234, fd-057, fd-222, use-169, ui-247.
- **S15** fixed: Limitations now cover Reddit (fd-400), sample biases, date range 1996–2026 (user evidence 2011–2026), and Scrite's 2021 v0.2.15 beta docs.
- **S16** fixed: Rec 8 retitled "a quick win to ship first" with an explanation; priority table (rank · effort · workflow · evidence strength · sources) added above the recommendations.
- **S17** fixed: "Gulino's eight-sequence count fits only 6 of the 11 films".
- **S18** answered: rule allows only setting yes on newly cited ui- IDs, so the 49 uncited "yes" rows were not re-flagged; instead Method defines the flag (yes = usable content that fed the task 05 notes; this file cites a subset; blocked pages cited in Limitations stay no). ui-210 and ui-213 set to yes (now cited as content).
- **S19** fixed: Problem 2 label "Unverified; design risk (no TV markers are visible, but this is a film sample)", severity conditional.
- **N1** applied: blue dot 6.6:1.
- **N2** applied: reviewer's re-measurement (29/64/85%, 5:3 gap ratio) added as support for explanation 2, not proof.
- **N3** applied: "stacked lines".
- **N4** applied: "a 2013 review criticised Fade In".
- **N5** applied: "six acts, or a teaser plus five".
- **N6** applied: "writers may find the act break first"; use-225 (missing whiteboard) and use-226 (studio-supplied emulator) now stated separately.
- **N7** applied: ACT II row notes ~12–13 pt at 1×, fails at either threshold.
- **N8** applied: "rounded-rectangle tabs"; sparkle/wand icon noted, with a judgement-labelled icon suggestion in Rec 11.
- **N9** applied: Summary trimmed to 5 lines, ~167 words.
- **N10** applied: three pink markers have pointer lines; grey ACT II label has none (description and Problems).
- **N11** applied: Scrite cited as "documented in a 2021 beta" at both precedent sites.
