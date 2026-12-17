# Task 04 — fresh review of output/standout_features.md

Reviewer: fresh subagent with no part in drafting · 2026-12-17 · reviewed at commit 0b8f48c (480 lines, 225 footnotes).
Checked against: tasks/04-standout-and-edge.md, docs/agents/quality-checklist.md, docs/agents/citation-standard.md, the `screenwriting-feature-inventory` skill (standout rule), research/notes/task04/{N,O,P}*.md, research/sources.csv, output/features_{fd,fi,use}.md, research/notes/for-tasks-4-6.md, research/reddit/coding.md.

## What was checked mechanically (all pass)

- Headings and table columns match the task file exactly (Summary, Method, Standout features [5 cols], Why FD stays dominant, Weak spots, Opportunities [7 cols], Recommended priorities, Limitations, Footnotes). Table column counts are consistent in all six tables (5/4/4/3/3/7).
- 225 footnote definitions = 225 distinct references; no orphans, no unused definitions; every ID is in sources.csv; footnote URLs and tiers match the csv rows exactly.
- Method counts are correct against the csv: 152 task-04 rows, 150 distinct URL strings, T1 69 / T2 33 / T3 41 / T4 9, 100 used / 52 not; 88 edge- / 49 fd- / 17 fi- / 71 use- cited. (See item 8 for the duplicate this misses.)
- Quotes are all ≤25 words. No Reddit usernames.

## Claims sampled against the evidence (35)

Verified **correct** (counts and facts match the notes / earlier deliverables): task 03 counts for revision mode 16, locked pages 12, FDX 11, scene numbering 7, formatting 11 threads/19 reviews, Beat Board 4/7, templates 3/4, TTS 4/1, alts 3, PRICE 30/115, push factors 7/8, 2/10, 4/16, missing features 1/3, FD Go 86 of 108 with 26/20/17/10, crashes 16/9, 16 of 19 FD13 builds, bloat 10/4, support 11 of 20, mobile 15/28, real-time collab 16, Fountain 12/13, web app 3/1, round-trip 11/2 and Fade In's 12 FDX fixes, pros-outline-outside 8, two-app pipeline 10, ~31 mobile/sync wishes, Fade In pull 11 (features_use.md l.13–27, 87–117, 154–182, 195–209; for-tasks-4-6.md l.269, 323, 325); FD13 $199.99 / upgrade $99.99 vs $79.99 / Suite $99.99 or $16.99 / 5-day trial / Vault 1 GB / Edu $99.99 / ~90 vs 93 languages / no RTL (features_fd.md l.8–9, 25, 142, 246, 323–329); Follows 59% and 93% vs 76% (use-214 row); WGA Registry quote (edge-011); FD10 support/activation dates (edge-221, fd-115); slice P stay/leave table (P-verdicts.md l.94–114); Starc relationship editor not linked to scenes (edge-131); OpenDraft 9 ratings / 122 stars (edge-142, edge-157).

Found **wrong, over-claimed or mis-contextualised**: items 1–7 and several should-fix items below.

---

## Findings

### Must-fix

1. **must-fix · line 7 (Summary) · over-claim that contradicts the deliverable's own table.** "Colour revisions with locked/A-pages now ship in WriterDuet, Arc Studio, Scripto and OpenDraft." Evidence: edge-110 csv note "A-page behaviour not described"; O-competitors.md l.29 (Arc: "A-page behaviour not described in the article") and l.117 (Scripto: "page locking that locks pages and numbering and flags missing pages", no A-pages); OpenDraft is vendor-only (O l.111). Line 53 itself says "A-pages and omitted scenes are not described for Arc or StudioBinder." **Fix:** "Colour revisions and locked pages now ship in WriterDuet, Arc Studio and Scripto; A-pages are documented by WriterDuet (and claimed by OpenDraft, vendor page only)."

2. **must-fix · lines 211 (Rec 2 evidence), 56, 187 · internal contradiction on who syncs boards with the script, and on FD's sync direction.** Rec 2 says "only Arc and OpenDraft sync boards with the script", but row 4 (l.56) lists Starc's corkboard "synced with the script text" (edge-130) and row 8 (l.187) lists Scrivener (corkboard reorders the manuscript, edge-121), Slugline (Outline Navigator moves text, edge-128) and Causality (claims its whiteboard updates the script, edge-137). Also, Arc's board→script move rests on a user review (use-025; features_use.md l.109), while Arc's own help page does not state it (edge-108; O l.31 "Whether moving a beat moves script text is not stated") — an unsurfaced T1/T3 gap. Rec 2 also says "FD's planning sync is one-way", while row 4's feature name claims "two-way board ↔ outline-lane sync" (T1); what is one-way is outline→script ("Send Outline to Script"). **Fix:** "Several rivals move script text from a board or outline (Arc per a user review, OpenDraft per its manual, Starc, Scrivener, Slugline); FD's board↔outline sync is two-way but outline→script is one-way and duplicates content (single review, use-013)."

3. **must-fix · line 189 (Opportunity 10), lines 208–211 (Rec 2) · "Who already tries it" is incomplete, overstating novelty.** The demand source use-137 (Beat GitHub #40) was **implemented**: coding.md l.984 "Owner implemented as plugin ('Map Character Appearances')", and the csv note for use-137 reads "implemented as plugin". The same request cites Trelby's character-appearance graph as its model. Row 10 lists Beat only for "dialogue-distribution stats", and Rec 2's "character-presence lanes ... computed from the script" is presented as new. This breaks the acceptance criterion "states who already offers something similar" for this row and will mislead task 06's novelty check. **Fix:** add "Beat (Map Character Appearances plugin, 2021, built in response to this request); Trelby (character-appearance graph, per the requester; not on Trelby's home page, edge-132)" to row 10, and say in Rec 2 that the edge is integration with the planning views and drafts, not the map itself.

4. **must-fix · lines 143, 147, 149, 192, 221–223 · absence stated as fact.** Task 01 phrased these as "not found"; the deliverable hardens them:
   - l.149 "No VPAT exists for FD13, Cloud or Go" and l.192 "FD13 has none" — features_fd.md l.293: "None found for FD13, Cloud or Go."
   - l.147 "There is no plugin or scripting API" — features_fd.md l.372: "No plugin, scripting or automation API is documented in the FD13 manuals."
   - l.143 "There is no Android app" — features_fd.md l.6: "No Android … version was found."
   - l.221 Rec 5 "a gap FD has not closed" — no FD13 accessibility test was found (P l.79, l.188), and FD13 shipped JAWS/VoiceOver fixes (l.149 itself; fd-105, fd-139).
   **Fix:** rephrase as "none found / not documented in [sources] as of 2026-12-16"; Rec 5 → "a gap FD has not been shown to close (its only conformance report is FD12's)."

5. **must-fix · line 139 · a T1 quote is taken out of context.** "FD's own KB says authentication causes writers more confusion and stress than anything else" — use-284 csv note: "FD13 dropped Customer Numbers **because** authentication caused the most confusion and stress for writers"; fd-015 (footnote quote) "Customer Numbers and activation / deactivation are no longer part of the process". The KB statement explains a fix and is not a current admission. **Fix:** "FD's KB says it dropped Customer Numbers in FD13 because authentication caused writers the most confusion and stress; sign-in workaround articles still continue into 2025–26 [use-284][use-281][use-285]."

6. **must-fix · lines 6, 81, 95 · "no hard requirement" contradicts the deliverable's own job evidence.** l.6 says "no guild, contest or studio page checked requires FD", and l.81 and l.95 say none of the factors is a hard requirement. But a studio posting lists "Screenwriting: Final Draft (essential)" (edge-020, N l.39), and task 03 describes the DreamWorks TV posting as one that "requires working knowledge of Final Draft" (features_use.md l.275, use-220). **Fix:** "No submission, registration or delivery rule requires FD (WGA Registry, contests, FD's own blog), but coordinator and assistant postings do list it as essential or required."

7. **must-fix · lines 85, 237 · job-posting count wrong.** "8 more postings could not be read." The csv has only 7 unread posting rows: edge-015, 016, 017, 018, 019, 023 and 025. Of these, edge-016 is the same Moonbug job as edge-024, which *was* read, and edge-017 is a Greenhouse board listing with "no script role text". That leaves about 5 distinct unread postings. N l.45 carries the same "8". **Fix:** "7 more posting URLs could not be read (about 5 distinct jobs: one duplicated a posting that was read, one was a board index)", and correct N l.45.

### Should-fix

8. **should-fix · line 26, 29 (Method) · undisclosed duplicate source.** edge-046 (`humanitasprize.org/blog/reinventingthetypewriter`) and edge-227 (`www.humanitasprize.org/blog/reinventingthetypewriter`) are the same Humanitas article. Both are cited, at l.57, 87, 89, 105 and 238. So the unique page count is 149, not 150, and there are 87 distinct cited edge- pages, not 88. Separately, fi-232 (T4) and use-228 (T2) are the same Scriptnotes ep. 129 transcript under two tiers. **Fix:** list three duplicates in Method, cite one ID per page, and fix the counts.

9. **should-fix · lines 53–57, 59 · standout rule not applied consistently.**
   - The **R/U line is blurred.** Rows 5 and 7 count the edge-200 *user* reviews (two users on an AU review site) as "R: independent reviewers". They are U.
   - **Row 5 (Navigator/Inclusivity) should be "Marginal", not "Standout".**
     - X is undercut by the row itself: "Highland … shipped an inclusivity feature a year before FD", and Fade In has a "Gender Inclusivity Report" (features_fi.md l.215).
     - V partly rests on marketing that outruns the manual (l.148).
     - Inclusivity Analysis dates from FD11 (11.0.2, features_fd.md l.309), not FD13.
   - **Row 2's U leans on non-users.** It uses production vendors (SetHero, Filmustage, MMS), which do not choose or stay with FD. Rebase U on the stay table's "room/production workflow and FDX delivery" sources (edge-220, edge-234; l.118).
   - **R for rows 1–3 rests on a single blogger** (edge-216, cited 12 times in the body). Mark it "R (single source)".

10. **should-fix · lines 186, 214, 187, 211 · single sources presented as patterns.**
    - "pros also call it 'overkill for the single writer'" (row 7, Rec 3) is one host (John August, who owns Highland). Task 03 marks it "**Single-source**" (features_use.md l.141).
    - Row 8's lead demand item, "An FD13 reviewer wants two-way sync", is one App Store review. Task 03 flags it as "(single source)" (features_use.md l.23).
    - "writers asked for appearance maps" (Rec 2) is one GitHub request.
    **Fix:** label each as single source.

11. **should-fix · lines 53, 54, 55, 180 · counter-evidence left out.**
    - Task 03 lists **locked pages and revision colours as contested**: "Least useful" #6 and #7, 3 L sources each. Mazin calls locked pages "ridiculous" (use-200 csv). Opportunity row 2 (l.181) touches this, but standout row 1 and opportunity row 1 do not.
    - The **Fade In pagination dispute** is shown only from FD's side ("FD's founder disputed…", l.54 and l.55). The same source (fi-232) records that Craig Mazin said Fade In's pagination worked for him (features_fi.md l.373). Label the founder's view as a vendor claim about a rival, and add Mazin's view.

12. **should-fix · lines 5–17 · the Summary runs to 13 lines.** The checklist asks for 5–10. Compress it: merge the recommendation sub-bullets into one line, and add "(small sample)" to the job-posting claim on l.6.

13. **should-fix · lines 61, 160 · Cloud launch date.** Both cite fd-255 for "about February 2026". Task 01's spot-check could not verify fd-255's date (research/notes/task01/spotcheck.md item 6) and fixed it by adding fd-254 (the official channel RSS feed: five Cloud videos published 2026-02-24). **Fix:** cite fd-254.

14. **should-fix · lines 99–102 · "There is no technical lock-in"** clashes with the deliverable's own evidence: FDX round-trip errors in 11 threads in every app, undocumented pagination rules (row 1 difficulty), and Scriptation calibrating to FD's template. **Fix:** "No format lock-in (rivals read and write FDX), but a fidelity barrier: round-trips still drift."

15. **should-fix · lines 192, 221–223 (row 13, Rec 5) and 212 (Rec 3) · prioritisation logic.**
    - Row 13's impact says institutions "buy on compliance". That is unsourced and contradicted by edge-212: Emerson chose FD "for ubiquity" (l.192 itself).
    - Rec 5 has the thinnest demand evidence of the five: one FD12-era institutional note, one AppleVis thread from 2018–20, and one low-vision forum post. Mobile (row 5: 15 threads, 28 reviews, 86 of 108 Go reviews with a bug) is much better evidenced, but it is folded into Rec 3 as "rows 4–6 in the first release". That makes it unclear whether the mobile and web editors (both L) are meant for release one.
    **Fix:** state the ranking criterion (impact × evidence strength ÷ difficulty), say which of rows 4–6 belong in release one, and drop or cite the compliance claim.

16. **should-fix · lines 205–211, 187 (Rec 2 / row 8 impact "High … core differentiation (see task 05)") · a product bet presented as an evidence-led priority.**
    - Task 03 found that planning tools **split opinion**: pros outline outside the app (8 sources), "Story Map / timeline views" is least-useful #10, and writers rarely leave over missing features (1 thread / 3 reviews).
    - Task 05 is not written yet.
    **Fix:** label Rec 2 as a bet, name the counter-evidence, and rest "High" on the two-app pipeline (10 threads; Scrivener→FD workflows, edge-232/234) rather than on task 05.

17. **should-fix · line 44 (Method) · the quote audit is incomplete.**
    - Method lists four quotes re-checked from slice N/O. The body also quotes Slugline's "perfect pagination" (edge-128, l.55 and l.180) and the job posting's "essential" (edge-020, l.85).
    - Fix: re-check both and list them, or paraphrase them.

18. **should-fix · lines 45, 98, 141, 59, 181, 191, 192 · absence claims give no queries** (checklist: "Absence claims list the queries and sources checked").
    - The queries exist in the slice notes: Netflix (N l.29), rival job postings (N l.48), Cloud and Suite reviews (P l.24, l.181), Arc changelog (O l.207), rival VPAT (O l.132). They also cover writing streaks and stable scene IDs (O l.164, N l.91).
    - **Fix:** add a short "Absence claims and queries" list in Method, or footnote-style pointers to those note lines.

19. **should-fix · line 245 (Limitations) · the stated date range is wrong.** "Sources run from 2012" is true only of the edge- sources. The deliverable also cites use-170 (2007-11-17), use-166 (2011–16) and use-237 (2011-09-21). **Fix:** "New sources 2012–2026; reused sources from 2007."

20. **should-fix · lines 6, 85, 237 · job-posting sample bias is not disclosed.**
    - 4 of the 5 readable postings come from animation or kids' studios: Hooligan Animation, Sony Pictures Animation, DreamWorks TV and Moonbug.
    - The queries used to *find* the postings are not recorded. If they included "Final Draft", the 5 of 5 result is partly a selection effect.
    **Fix:** disclose both in Limitations. Record the queries in N if they are known; if not, say so.

21. **should-fix · lines 117, 119, 125 · stay/leave table sourcing.**
    - edge-208 is a Show HN post for a *rival* app whose builder says FD is the most popular. It is a second competitor concession in "Industry standard", and it is not flagged.
    - edge-215's footnote tier is T2 but the body calls it "T4". Explain that it is treated as T4 for claims about FD (as the csv note does).
    - edge-203, a magazine walkthrough, is counted as a reason "writers stay". It is not a writer staying.
    - edge-232 is a search-results listing read as blurbs only (csv note "used for pattern counts only") and counted as one source. Label it.

22. **should-fix · lines 11, 150 · claims are cited to only part of their sample.**
    - "86 of 108 Final Draft Go reviews" cites only use-002 (a 49-review RSS page). Task 03 cites use-002, use-004 and use-006 (l.17).
    - "11 of 20 negative-support reviews" cites only use-058 (8 Trustpilot reviews). Task 03 cites use-058, use-006, use-228 and use-222 (l.135).

23. **should-fix · lines 53, 62 · rival match details.**
    - Row 1's caveat should name Scripto, which describes neither A-pages nor omitted scenes (edge-147). It should also note that WriterDuet's articles do not mention omitted scenes (O l.11).
    - Row 10 (TTS) lists Movie Magic Screenwriter as matching per-character voices, but O l.58 says "per-character voices not specified" (edge-124).

24. **should-fix · line 176 · "vendor claim" is defined inconsistently.** It is defined as "shown only on the rival's own page". That fits nearly every rival capability (Arc, WriterDuet, Scripto…), yet only OpenDraft, MMS and Causality are labelled. **Fix:** redefine it, e.g. "vendor page only, with no independent or user corroboration, for a very new or small product", or label consistently.

25. **should-fix · csv hygiene behind line 28.**
    - "100 are marked used", but 12 edge rows marked used=yes are not cited: edge-008, 013, 101, 112, 114, 123, 134, 136, 138, 141, 158, 159.
    - fd-329 is cited (l.62) but marked used=no.
    **Fix:** align the csv, or reword Method as "100 used in slice notes; 88 cited here".

### Nits

26. **nit · line 38.** "Re-confirmed on 2026-12-16" cites fd-400 (task 01's row). The task-04 re-test (19:12) is recorded only in tasks/progress.md l.75; point there.
27. **nit · line 243.** AppleVis is listed as "not reached (slice P)", yet edge-152 (the same URL) was read in the browser by slice O and is cited at l.149 and l.192. Clarify.
28. **nit · line 89.** "59% of 2016–18 contest scripts" should read "59% of ScreenCraft contest scripts whose software could be identified" (use-214; features_use.md l.277 "identified").
29. **nit · line 90.** "downstream script data drove the acquisition" should read "was 'a driving force' in it" (edge-043).
30. **nit · line 214.** "Highland Pro only shipped its conflict fix in 2026": the use-339 csv note says the 3.4.0/3.4.1 entries are undated. Verify the dates of 3.3.6 and 3.4.0, or say "2025–26".
31. **nit · line 98.** "The only Netflix evidence is…" leaves out FD's vendor claim "used by Netflix" (fd-018; features_fd.md l.30).
32. **nit · line 165.** "Cloud is asynchronous only" should read "simultaneous Cloud co-editing not documented" (features_fd.md l.260 says "not confirmed").
33. **nit · line 54.** Row 2's "X: see the next columns": state the finding ("rivals round-trip FDX; none claims to be the reference").
34. **nit · lines 187, 189.** The customapp references ("Story Board → Timeline", "Follow a character") should point to docs/project-brief.md l.30–33.
35. **nit · line 189.** "Arc's character-arc timeline is praised": Arc's Story Arcs are per *storyline*, with heights set by hand (edge-109). The user's wording should be marked as such.
36. **nit · line 88.** Date the Television Academy session (2012) and the "$100k+" Big Break figure (2022 release reprint).

---

## Overall verdict

**Pass after fixes. No rework needed.** The structure, citation mechanics and most numbers are solid, and the dominance analysis is careful. The must-fix items are local wording and count corrections plus one missing competitor (the Beat appearance-map plugin), not structural problems.

### Against the acceptance criteria

| Criterion | Verdict |
|---|---|
| ≥10 new unique sources (target 25+) | **Pass.** 149 unique new pages, 87 distinct cited (after the item 8 correction); stated in Method. |
| Every opportunity cites demand evidence and names who already offers something similar | **Pass after fixes.** All 15 rows do both, but row 10 leaves out the Beat plugin and the Trelby graph (item 3), and row 8's "who" conflicts with Rec 2 (item 2). |
| Recommendations clearly separated from findings | **Pass.** A labelled section, each recommendation pointing to rows. Rec 2 should be labelled a bet (item 16), and Rec 3's row scope clarified (item 15). |
| Fresh-subagent review | This file. |
| Passes the quality checklist | After fixes; see below. |

### Against the quality checklist

| Item | Verdict |
|---|---|
| Every factual sentence or row footnoted | Pass, except unsourced judgements: row 13 "buy on compliance" (item 15) and row 8 "core differentiation (see task 05)" (item 16). |
| IDs in csv; no orphans or unused definitions | Pass. Fix the duplicate disclosure (item 8) and used= flags (item 25). |
| No invented URLs, versions, dates or quotes; ≥10% URL spot-check | No invention found in this review. The live URL spot-check (24/225, launched per progress.md l.68) is **pending**; record its result in Method. Cloud date citation per item 13. |
| Quotes ≤25 words, no usernames | Pass. Quote audit statement incomplete (item 17). |
| Hard minimum stated in Method | Pass. |
| Absence claims list queries and sources | **Fail.** Items 4 and 18. |
| Contradictions surfaced | **Partial.** Six are listed. Missing: Arc T1 vs user review (item 2), FD board↔outline two-way vs "one-way" (item 2), Mazin vs FD founder on pagination (item 11), locked pages contested (item 11), studio requirement vs "no hard requirement" (item 6). |
| Meets acceptance criteria | After fixes. |
| Publicly mentioned vs confirmed current | Pass. FD items carry versions; rival pages are dated "undated current, read 2026-12-16"; old rival claims (WriterDuet RTL 2018, Fade In RTL 2014) are dated. |
| Opinions and recommendations labelled | Mostly pass; see items 15 and 16. |
| Limitations: inaccessible sources, sample biases, date range | **Partial.** Reddit and blocked sites are covered. Date range is wrong (item 19); job-posting bias is missing (item 20). |
| 5–10 line summary | **Fail.** 13 lines (item 12). |
| Headings and tables follow the task structure | Pass. |
| Markdown renders cleanly | Pass. Column counts consistent; footnotes at the end. |
| Saved as output/standout_features.md | Pass. |
| Fresh reviewer for tasks 04–06 | Done (this file). Findings still to be fixed or answered in tasks/progress.md. |

## Coordinator resolution (fixer, 2026-12-17)

Applied to `output/standout_features.md` (the edited file was committed as WIP in ecca93a; final self-check below). Result: **36 of 36 items fixed, 0 answered without a text change.** Two side-corrections the reviewer asked for sit outside the files this pass may edit, so they are flagged for the coordinator: N-ecosystem.md l.45 (item 7) and the csv `used_in_deliverable` flags (item 25).

**Recommendation numbering changed** (item 15). Old Rec 4 (trust) is now Rec 2. Old Rec 2 (planning views) is now Rec 4. Recs 1, 3 and 5 keep their numbers. Update any task 05/06 text that cites "task 04 Rec N".

### Must-fix (7/7 fixed)

1. **Fixed.**
   - The Summary now reads: colour revisions and locked pages ship in WriterDuet, Arc and Scripto; A-pages are documented by WriterDuet and claimed by OpenDraft (vendor page only).
   - Arc's colour revisions are cited to edge-105, WriterDuet's to edge-100.
2. **Fixed.**
   - Rec 4 (formerly Rec 2) and row 8 state that FD's board ↔ outline sync is two-way but outline → script is one-way, citing a single review.
   - They list the rivals that link a board or outline to the script: Starc, Slugline and Scrivener; OpenDraft and Causality as vendor claims; Arc per one user review.
   - The gap between Arc's T1 help page and the user review is stated in row 8 and in the Limitations contradictions.
3. **Fixed.**
   - Row 10's "Who already tries it" adds Beat's "Map Character Appearances" plugin, built in response to use-137 (coding.md l.984). It also adds Trelby's character-appearance graph, per the requester, noting it is not on Trelby's home page (edge-132).
   - Row 10's impact and Rec 4 say the edge is integration with the planning views and across drafts, not the map itself.
   - The conflict with O l.226 is surfaced as a contradiction.
4. **Fixed.** These now read as "not found / not documented":
   - Android (l.143), the plugin API (l.147), the FD13/Cloud/Go VPAT (l.149) and row 13.
   - Rec 5 now reads "a gap FD has not been shown to close (its only conformance report found is FD12's)".
   - The same treatment was applied to the stripboard/call sheet, Fountain import, character profiles, WriterDuet's changelog and the Fade In comparison row.
5. **Fixed.** The Trust row now says FD dropped Customer Numbers *because* authentication caused writers the most confusion and stress.
6. **Fixed.** Summary, dominance intro and "What does not hold": no registration, contest or submission rule requires FD, but postings list it as essential (edge-020) or required (use-220).
7. **Fixed** in the deliverable (hiring row and Limitations): 7 more URLs could not be read, about 5 distinct jobs. N l.45 still says "8" and was not edited, because it is outside this pass's files.

### Should-fix (18/18 fixed)

8. **Fixed.**
   - Method states 152 rows and 149 unique pages, with tiers counted by unique page (T1 69, T2 31, T3 40, T4 9).
   - It lists three duplicates: edge-201=152, edge-211=039, edge-227=046. edge-227 is replaced by edge-046 at every citation.
   - fi-232 and use-228 (the same page) are cited once, as use-228, with the founders' statements labelled as vendor claims; this is disclosed in Method.
   - The cited count is now 87 distinct edge- pages.
9. **Fixed.**
   - R is marked single-source in rows 1–2; row 3 has two R sources.
   - Row 5 is now **Marginal**: the user review counts as U, X is partial (Highland and Fade In), and Inclusivity Analysis is dated to FD 11.0.2 (2019).
   - Row 7 splits R (fd-300) from U (edge-200).
   - Row 2's U is rebased on edge-220, edge-234 and use-200. Production vendors move to an "Ecosystem (not a criterion)" note.
   - Method now defines R vs U.
10. **Fixed.** Single-source labels added to:
    - "overkill" (row 7, Rec 3);
    - the two-way sync wish (row 8, Planning-tool friction, Rec 4);
    - the appearance-map request (row 10, Rec 4).
11. **Fixed.**
    - Locked pages and colour revisions are flagged as contested in standout row 1 and opportunity row 1 (use-200/207/208/209).
    - Rows 2 and 3 label the founder's pagination view a vendor claim about a rival and add Mazin's view.
    - Both disputes are added to the contradictions list.
12. **Fixed.** The Summary is now 6 lines, with "(a small sample; see Limitations)" on the job-posting claim.
13. **Fixed.** fd-254 is cited for the Cloud date in standout row 9 and in the rival-claims table. fd-255 is kept as a co-cite, as in features_fd.md.
14. **Fixed.** "No format lock-in, but a fidelity barrier", with round-trip drift evidence (use-105/113/312/339, edge-001).
15. **Fixed.**
    - The "buy on compliance" claim is dropped. Row 13's impact now cites Emerson choosing FD for ubiquity.
    - The ranking criterion is stated (impact × evidence ÷ difficulty; row 1 first as gating), and the recs are reordered to match.
    - Rec 3 sets the build order: row 4 in release one, row 5 next, rows 6–7 later.
    - Rec 5 is labelled as having the thinnest evidence.
16. **Fixed.**
    - Rec 4 is labelled a product bet.
    - Row 8 lists the counter-evidence: pros outline outside the app (8 sources), timeline views are least-useful #10, and missing features rarely drive switching (1/3).
    - Row 8's impact is "High if it works, but a bet". It rests on the two-app pipeline, and the task 05 reference is removed.
17. **Fixed.**
    - Method's quote audit adds Slugline "perfect pagination", Hooligan "essential" and Cast & Crew "a driving force", all re-checked live by the spot-check.
    - OpenDraft's "which characters share scenes" is now paraphrased.
18. **Fixed.** Method has a new "Absence claims and the searches behind them" list, pointing to N l.29 and l.48, P l.24 and l.181, O l.132, l.136–165, l.207 and l.226, N l.91, and features_fd.md.
19. **Fixed.** Limitations: new sources 2012–2026-12-15; reused sources back to 2007 (use-170); a note on the edge-215 recording date.
20. **Fixed.** Limitations discloses that 4 of 5 readable postings come from animation or children's-content companies. The posting-search queries were not recorded in N; only the rival-app query was (N l.48), so a selection effect is possible.
21. **Fixed.** In the stay/leave table:
    - edge-208 is flagged as a second competitor concession;
    - edge-232 is labelled as a blurbs-only search listing, in both rows;
    - edge-203 is labelled as a magazine verdict.
    Method explains that edge-215 is logged T2 but treated as T4 for claims about FD.
22. **Fixed.**
    - "86 of 108" now cites use-002, use-004 and use-006 in the Summary, opportunity row 5 and Rec 3.
    - The Support row cites use-058, use-006, use-222 and use-228, adding the historical paid-support note.
23. **Fixed.** Row 1 names Scripto (no A-pages or omitted scenes) and notes that WriterDuet's articles do not mention omitted scenes. The TTS row moves Movie Magic Screenwriter to "Partly", with per-character voices not specified.
24. **Fixed.** "Vendor claim" is redefined: shown only on a very new or small rival's pages (OpenDraft, Causality) or in marketing superlatives (MMS), with no corroboration. The note adds that other rival pages are T1 for the rival's own features but unverified.
25. **Fixed by rewording**, the reviewer's second option. Method now says "100 rows marked used in the slice notes (99 unique pages); 87 edge- cited", and discloses fd-329 and fd-400 as rows marked unused that are cited here. The csv flags were not changed (outside this pass).

### Nits (11/11 fixed)

26. **Fixed.** Method points to tasks/progress.md (re-test at 19:12, entry 2026-12-16 19:20).
27. **Fixed.** Limitations explains that AppleVis was blocked for slice P's fetch tool but read by slice O in the browser (edge-152).
28. **Fixed.** Now "59% of the 2016–18 ScreenCraft contest scripts whose software could be identified".
29. **Fixed.** Now "was 'a driving force' in the acquisition".
30. **Fixed (verified).** 3.3.6 is dated 2026-07-28 (research/notes/task03/M-bugs-official.md l.202; use-339 date). Rec 3 now says "came in 3.3.6 (2026-07-28) and the later 3.4.0", without "only".
31. **Fixed.** fd-018's "used by Netflix" vendor claim is added to the Netflix bullet.
32. **Fixed.** Now "simultaneous Cloud co-editing is not documented", in the rival-claims table and standout row 9.
33. **Fixed.** Row 2's X states the finding: rivals treat FDX as an import/export target, and none claims to be the reference.
34. **Fixed.** Rows 8 and 10 point to docs/project-brief.md l.30–33 and l.33.
35. **Fixed.** Now "what one Arc user review calls a character-arc timeline (Arc's Story Arcs are per storyline, heights set by hand)".
36. **Fixed.** The TV Academy session is dated 2012, and the Big Break figure is attributed "per a 2022 awards report".

### Self-check after fixes (2026-12-17)

- **Footnotes:** 226 distinct IDs, 226 definitions. No duplicates, no undefined or unused footnotes.
- **Sources:** every ID is in sources.csv, and definition URLs and tiers match the csv.
- **Quotes:** 293 quoted strings, none over 25 words.
- **Tables:** column counts are consistent (5/4/4/3/3/7).
- **Summary:** 6 lines.
- **Cited:** 87 edge-, 51 fd-, 16 fi-, 72 use-. edge-227 and fi-232 are no longer cited.
