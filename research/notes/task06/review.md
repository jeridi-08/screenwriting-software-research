# Task 06 — Fresh review of `output/opportunities.md` and `research/notes/06-novelty.md`

Reviewer: fresh subagent that did not see the drafting. Date: 2026-12-17. Read-only review; neither file was edited.

**Read:** CLAUDE.md; tasks/06-character-graph-and-unmet-needs.md; docs/agents/quality-checklist.md, citation-standard.md, research-protocol.md (competitor list); .claude/skills/unmet-needs-discovery/SKILL.md; research/notes/task06/{T-character-graph.md, U-hints.md, threads_U.csv, ideas.md, novelty_V1.md, novelty_V2.md, novelty_V3.md, _all_domains.txt, _domains_G1–G3.txt}; research/notes/06-hints-seed.md; research/sources.csv; research/reddit/threads.csv (use-207, use-225 coding); output/standout_features.md and screenshot_comparison.md (cross-references).

**Mechanical checks run (scripts, 2026-12-17):**
- Footnotes: 195 definitions, 195 distinct references, 0 orphans, 0 unused, 195/195 IDs present in `research/sources.csv`; URLs and tiers in footnotes match the CSV.
- Task-06 CSV rows: 346 (T1 150, T2 64, T3 117, T4 15; 277 `used=yes`), matching O l.17–20.
- Table column counts consistent in every table; no quote over 25 words (longest 15 words, l.435); no Reddit usernames.
- Domains: recomputed distinct hosts (www stripped) of all task 01–05 rows in `sources.csv` = **208**; all 208 are in `_all_domains.txt` (coverage of tasks 01–05 is complete). `_all_domains.txt` has **248** = 208 + **40 domains first visited in task 06 slices T/U** (e.g. writing.stackexchange.com, api.stackexchange.com, milanote.com, kanka.io, docs.kanka.io, wga.org, moviegalaxies.com, arxiv.org, api.github.com, worldanvil.com, writeo.app, bibisco.com, airtable.com, notion.com, miro.com, reedsy.com, socreate.it, goodreads.com). G1 40 + G2 41 + G3 167 = 248, no duplicates. All 14 protocol competitors are in G1/G2.
- M figures (pages per idea) re-derived approximately by parsing every V1–V3 table row for I1/I2/I4 and removing the 17 search-log IDs: I1 144, I2 124, I4 117 before removing unreadable rows → consistent with the stated 139 / 119 / 116.

**Live re-checks (read-only, 2026-12-17):** Offscreen App Store listing (2 fetches); bibisco blog "How to Analyze a Book" + a bibisco site search; GitHub API for Scrite issues #14 and #163; one web search for "ScriptNoted". Results are used in items M1, M4, S3, S7, N3 below.

Line references: **O** = `output/opportunities.md`, **N** = `research/notes/06-novelty.md`.

---

## Findings

### Must-fix (5)

**M1 — I1's surviving "new part" (story clock seeded from scene headings) is contradicted by Offscreen, which the deliverable itself says "works out a story day for each scene".**
- *Lines:* O l.10, l.292, l.322, l.327, l.329–331, l.355; N l.38, l.71, l.75.
- *Problem:* O l.322 states Offscreen "works out a story day for each scene", and O l.355 counts Offscreen among four screenplay editors with story days, yet O l.327 and the Summary say a story clock pre-filled from the script "was not found in 214 sites / 139 pages". Offscreen is a non-AI screenplay editor on a checked domain (apps.apple.com, G3). It is also missing from "Closest existing thing" (l.329–331), which lists only OpenDraft and Aeon.
- *Evidence:* sources.csv opp-427 notes: "'reads your script and works out the state of the story at every scene': who is in each scene, … story day". Live re-check 2026-12-17: the listing's "works out the state of the story at every scene" passage includes "Each scene's status, synopsis and story day"; it does not say how story day is determined (headings or writer entry). novelty_V3 l.139 also records "Offscreen has a per-scene story day".
- *Fix:* Re-read the listing and decide whether story day is derived or typed. If derived or unclear, state it precisely: "Offscreen (non-AI Fountain editor; store listing, not verified in the app) says it works out a story day for each scene from the script; the mechanism is not stated, so a heading-seeded story day may already exist there." Add Offscreen to "Closest existing thing", score Novelty 1–2 with that reason, and treat apps.apple.com as a partial or claimed match in N (see S1). Update Summary l.10 and N l.38/l.75 to match.

**M2 — "Same-time and time-backwards checks were found only in novel-writing tools (3 G3 domains), not in any screenplay editor checked" is contradicted by the deliverable's own evidence.**
- *Lines:* O l.10 ("none was found in a screenplay editor"), l.323, l.328; N l.38, l.64, l.67, l.75.
- *Problem:* ScreenWeaver is an AI-first *screenplay* app on a G2 site. The deliverable lists it at l.323 ("claims to flag 'timeline problems'"), then says at l.328 and in the Summary that no screenplay editor has such checks. Aeon Timeline's own G2 site ("Highlight violations" of writer-set dependencies) is also a partial for the time-order check, so "only 3 G3 domains" is wrong.
- *Evidence:* opp-351 CSV: writer tags "time jumps"; states "what day it is"; "compares states across the timeline"; flags link both scenes; AI-branded, mechanism unstated. novelty_V2 summary: "ScreenWeaver P+ (claimed; AI-branded): … flags timeline problems after moves". opp-301: Aeon "'Highlight violations' with red warning icon". OpenDraft PR #461 (open) draws effect-before-cause links red (opp-264): this is causal order, but it is a screenplay-editor check.
- *Fix:* Reword l.328, the Summary and N l.75 along these lines: "Same-time and backwards-time checks ship in novel tools (StoryOS; Aeon's dependency violations) and are claimed by one AI-branded screenplay app (ScreenWeaver, mechanism unstated). None was found in a non-AI screenplay editor." Correct the domain list (screenweaver.ai and aeontimeline.com are G2, not just 3 G3 domains). Add ScreenWeaver to "Closest existing thing".

**M3 — I2's novelty paragraph narrows the claim to "screenplay editor" and leaves out ScreenWeaver's notes-addressed check. This treats I2 differently from I6.**
- *Lines:* O l.247, l.250–259, l.278; N l.94, l.100.
- *Problem:* (a) l.247 says "No screenplay editor checked offers the declined-with-reason status, the change flag or the response document". The task's test is "does not exist in the screenwriting industry and does not appear on any website looked at". The change flag already exists in Scriptation, a screenwriting-industry tool whose help site was checked. Novelty_V2 l.307 says plainly: "The 'which annotated passages changed in the next draft' part exists here." (b) ScreenWeaver, a screenwriting app, lets writers "mark sequences on the map" with notes and then tests whether the draft addresses them (AI). The I2 table omits this, although it does list Script Analysis (AI). I6 was rejected partly on a ScreenWeaver AI-branded claim (O l.435), so leaving out a comparable ScreenWeaver claim for I2 is inconsistent.
- *Evidence:* opp-355 CSV: "'Use notes to mark sequences on the map' then AI suggests fixes and tests whether draft addresses them (AI)". novelty_V2 l.251 and its summary list it as I2 P (AI). opp-364 CSV: "Changed Annotation alerts (yellow stickies) where annotated text changed". opp-406: Editorialist statuses accept/reject/rewrite/defer/archive, rounds across drafts, replies written back.
- *Fix:* Add a ScreenWeaver row to the closest-existing table ("notes on map sequences; AI checks whether the new draft addresses them; no ledger, status, memo import or response export; vendor claim"). Rewrite l.247 as a precise component-by-component statement. Each link appears on a visited site: change alerts on notes carried into a new draft (Scriptation, PDF, screenwriting industry), reject/defer statuses with rounds and replies (Editorialist, prose), PDF-notes import (OpenDraft, unreleased) and an AI "addressed" check (ScreenWeaver, claimed). What was not found is the combination inside a non-AI screenplay editor, plus deterministic memo splitting, a declined-with-reason status and a notes-response document. Add one sentence explaining why ScreenWeaver's AI claim does not sink I2 but helped sink I6: I6 also had only one screenwriter hint, while I2's claim covers one link, not the ledger. Say "a combination of existing parts" in the Summary (l.9).

**M4 — I2's "10 independent threads" is inflated. Two are maintainer-filed tracker items and three seeds do not express the need.**
- *Lines:* O l.9, l.224, l.234–235, l.277 (Evidence strength 4).
- *Problem:* (a) Live GitHub API check, 2026-12-17: Scrite issue #14 (opp-118) was filed by an account with association **COLLABORATOR**. Issue #163 (opp-120) was filed by the **OWNER** account, and its body is only a link to a Scrite forum topic. These are developer to-do items, one of which relays one user's forum request; they are not "Scrite users (2 GitHub issues)". Slice T excluded Scrite #186 as a "likely maintainer QA item" (T l.110, l.116), so the treatment is inconsistent. (b) Seeds: use-225 is coded `WORKAROUND: extra notes to replace room whiteboard for shifting timelines` (research/reddit/threads.csv). That is a chronology hint, already counted under I1. use-141 asks for notes to *print* with the script. use-122 (HN Emacs tools) is about linking outline notes to the script, which belongs to cluster B. None describes tracking whether notes were addressed across drafts.
- *Evidence:* U-hints l.17 ("6 new + 4 seed = 10"); threads_U.csv rows opp-118, opp-120; research/reddit/threads.csv rows use-141, use-122, use-225.
- *Fix:* Recount I2 to the hints that express the need: opp-127, opp-126 and opp-145 (all PRO), opp-407, opp-135 (scene numbers so readers' notes can cite scenes), use-207 (a coordinator asking for notes keyed to scenes, not pages) and the one user forum request behind #163. That gives about 6–7 independent voices, so ≥3 still passes. Relabel the Scrite row "maintainer tracker items (one relays a user forum request)". Drop use-141, use-122 and use-225 or mark them as adjacent. Reconsider Evidence strength 4 → 3 (total 25/35) and update the Summary (l.9) and l.277. The ranking does not change.

**M5 — The coverage statement misattributes the 248 domains, and l.220 overclaims "all 248".**
- *Lines:* O l.46, l.49, l.220, l.13; N l.13.
- *Problem:* O l.46 says the check "covered every domain visited in tasks 01–05 plus the protocol's competitor list: **248 domains**". Tasks 01–05 account for only 208 of them. The other 40 were first visited in task 06 slices T/U, so "every other domain visited in tasks 01–05" (O l.49, N l.13) is not accurate for G3. O l.220 says each idea "was checked against all 248 domains". In fact 214 of 222 site units were checked: 8 could not be (3 Reddit hosts, World Anvil, WriteSeen, the Writers Store product search, lifehacker.com and bbc.co.uk).
- *Evidence:* the reviewer's recomputation (header above). N l.15 total row: 248 domains / 222 site units / 214 checked.
- *Fix:* Say "248 domains: the 208 visited in tasks 01–05, which covers every protocol competitor, plus 40 first visited in task 06 slices T/U. That is 222 site units, of which 214 could be checked." Use the same wording at l.220, l.13 and N l.13. The acceptance criterion is met (the list is a superset); the statement of it is not accurate.

### Should-fix (8)

**S1 — N for I1 and I2 should be 213, not 214.**
- *Lines:* O l.9–10, l.247, l.327; N l.38–39.
- *Problem/evidence:* novelty_V2 l.500 shows 3 G2 sites unverifiable for I1 and for I2 (World Anvil NV, WriteSeen NV, Notion U) but only 2 for I4. N l.38–39's own G2 cells add up to 32 (19+13 and 23+9), not 33. So N = 19 + 32 + 162 = **213** for I1 and I2. Under N's own rule ("minus those where the NEW part was found"), M1/M2 may also remove apps.apple.com and/or screenweaver.ai for I1.
- *Fix:* Use per-idea N (I1 213 or less after M1/M2; I2 213; I4 214) and state the rule once.

**S2 — Readers are not told how shallow most of the 214 checks were.**
- *Lines:* O l.51–59, l.459–468.
- *Problem:* 162 of the 214 site units are G3 domains. Most were checked with one or two combined site-restricted searches that covered all seven ideas at once, often a single query spanning 2–3 domains, with "search results only" (novelty_V3 table (a), e.g. l.83–92; V3 l.137: "many in shared multi-domain restricted searches"). For 14 V4 sites no on-site page came back at all. Limitations mentions the 14 and the search-budget gaps, but not the combined-query method. Without it, "not found in 214 sites" reads as stronger than it is.
- *Fix:* Add one sentence to Method or Limitations, for example: "Of the 214 site units, 162 (G3) were checked with 1–3 combined site-restricted searches covering all seven ideas, often shared across 2–3 domains; for 14 of them no on-site page surfaced." Alternatively, report an "effective" N of 200 alongside 214.

**S3 — I4 is kept on a sliver like the ones used to reject I3 and I5, and its novelty text leaves out Offscreen's quiet-thread display and Draftwell's computed gap.**
- *Lines:* O l.11, l.367–427 (esp. l.389, l.398–401, l.419, l.426), l.433–434.
- *Problem:* I3 is rejected because "what remains unclaimed … is too narrow". I5 is rejected because the remaining parts are "not a new workflow". I4 is kept, yet the deliverable calls it "a metric, not a workflow" (l.426), with novelty 2 and severity 2. Two partials are also missing. (a) Offscreen's listing: "An empty square shows where a thread goes quiet" (live re-check 2026-12-17). This is a storyline-gap display inside a non-AI screenplay editor, and O l.389 records only "a Threads grid the writer fills in". (b) Draftwell Pro (opp-404, novel app) computes "chapters where a character goes dark", a computed per-entity gap. N l.129 lists it; O does not.
- *Fix:* Either move I4 to "Ideas rejected" ("narrow increment: storyline gaps are already shown visually in Offscreen and bibisco, and computed per character in Draftwell and ScreenWeaver") or state plainly why I4's sliver passes when I3's and I5's did not. In both cases, add the Offscreen quote and Draftwell to l.389–401 and to the Summary (l.11).

**S4 — The Summary and verdict state a vendor listing as fact.**
- *Lines:* O l.5 ("ship in OpenDraft v2.19.0, the new Offscreen editor and a Beat plugin"), l.192 ("already ships in two editors").
- *Problem:* The Offscreen evidence is a T3 App Store listing, not verified in the app. The table at l.76 labels it correctly, but the Summary and verdict drop the label. The checklist requires "publicly mentioned" to be kept apart from "confirmed current".
- *Fix:* "ship in OpenDraft v2.19.0 and a Beat plugin, and are claimed by Offscreen's store listing (v1.1, Nov 2026)." Make the same change at l.192.

**S5 — use-207 is counted as a chronology hint, but its coding has no chronology content.**
- *Lines:* O l.294, l.306, l.10, l.354.
- *Problem/evidence:* research/reddit/threads.csv codes use-207 (Scriptnotes 677 listener letter) only as `USEFUL: Locked pages`, `WISH: script supervisor notes keyed to scene number not page` and `WISH: Script compare`. The "puzzle box" label comes from the episode title (06-hints-seed.md row E). As a result, I1's "14 threads … 4 from script coordinators or supervisors" counts it twice over.
- *Fix:* Drop use-207 from I1. That gives 13 threads, 9 about screenplays and 3 coordinator/supervisor voices. Update l.10, l.294 and l.354. use-207 stays valid for I2 (see M4).

**S6 — The Novelium contradiction is not surfaced.**
- *Lines:* O l.317, l.435.
- *Problem/evidence:* The claims ("conflict detection for impossible sequences", "who knows what, and when") come from a third-party AlternativeTo listing (opp-401, T3). Novelium's own App Store listing does not repeat them (opp-430 CSV note; N l.70). The checklist requires contradictions to be surfaced.
- *Fix:* Add "(third-party listing; the vendor's App Store listing does not repeat this claim [opp-430])" at both places, and add opp-430 as a footnote.

**S7 — The Summary leaves out the ScriptNoted caveat for the top-ranked idea.**
- *Lines:* O l.9 (caveat present at l.247, l.288, l.470).
- *Problem:* A possible notes product that bears directly on I2 was not assessed. The Summary's "not found" claim should carry that caveat. For the drafter's information: a reviewer web search on 2026-12-17 returned only a search-engine summary of the same Script Lab article. It describes ScriptNoted as a secure PDF-sharing and feedback platform that stores feedback per version (unverified; thescriptlab.com still not fetched). That would make it a partial (feedback per version), not a ledger with status.
- *Fix:* Append "(one possible notes product, ScriptNoted, could not be checked)" to l.9. Optionally note the search-summary description as [UNVERIFIED] at l.247.

**S8 — Part A's "who offers what" table omits derived tools the novelty passes found.**
- *Lines:* O l.84–86.
- *Problem/evidence:* novelty_V3 l.145 lists Inkwell's "Dialogue & cast balance" and "Pacing map cast arrivals" (opp-417; a screenwriting tool), plus novel tools that derive presence automatically: Fictionary StoryTeller (opp-420), Draftwell "goes dark" (opp-404) and Qenna (opp-433). None appears in the Part A table, which asks "who offers what".
- *Fix:* Add Inkwell to the "Other screenwriting editors" row and the three novel tools to the "Plugins for prose writers" row (rename it "Prose tools"). The verdict does not change.

### Nits (9)

**N1 —** Footnotes opp-301, 302, 309, 327, 328, 330, 331, 354, 369 and 370 read "applies to: dated undated…" (l.600–626). Write "undated (footer 2026)".

**N2 —** The publisher field of footnote opp-267 (l.596) is a GitHub username ("softwaregames1 via OpenDraft GitHub"). The project bans forum usernames in deliverables. Use "community contributor via OpenDraft GitHub".

**N3 —** The bibisco snippet (l.398) can be resolved rather than left unverified. Reviewer re-check, 2026-12-17: bibisco's blog "How to Analyze a Book" (https://bibisco.com/blog/does-your-novel-writing-software-analyze-your-novel/) says only that a character missing for half a novel "becomes immediately apparent" in the distribution chart. It describes no automatic flag, which supports the drafter's reading. Cite and log it if used.

**N4 —** The "instruction-like web content" list (l.476) names only LivingWriter. progress.md l.64 records a similar block on the Filmustage page (opp-367, cited at l.434), and N l.32 records the castandcrew.com "for AI assistants" link. List all three.

**N5 —** 17 cited IDs have `used_in_deliverable=no` in sources.csv: opp-024, 025, 109, 110, 122, 143, 156, 219, 220, 238, 239, 251, 276, 336, 376, 503 and 504. Most are search logs or blocked pages cited as evidence of searching. Set them to `yes`, or record the convention in Method.

**N6 —** l.106 says "2 are from working writers" for presence, but John August (opp-123, cited at l.111) is also a working writer, which makes 3 (opp-105, opp-123, ui-245). "11 found in task 06" also includes ui-245, a task-05 row. Reword.

**N7 —** Some rows counted as hints are practice descriptions or craft decisions, not complaints, workarounds or wishes: ui-233 (an ISA list of whiteboard types, I4 l.377), opp-125 ("simplifying flashbacks" during a rewrite, I1 l.305) and opp-162 (outline chronologically first). Label them "practice context". I1 and I4 still pass ≥3.

**N8 —** Two inferences are unlabelled: l.138 ("the same objection applies to a manual relationship map") and l.203 ("WriterDuet's Any/All filter shows the query is useful"). Prefix each with "Inference:".

**N9 —** I1 Severity 4 (l.352) rests on coordinator and supervisor workload downstream of the writer. opp-168's CSV note says "article does not say writers receive them". Add "(severity falls mainly on production roles)" to the reasoning cell, as Limitations l.458 already notes.

---

## Claim checks (evidence fidelity; 34 claims against notes/CSV, live where marked)

| # | Claim (line) | Checked against | Result |
|---|---|---|---|
| 1 | 346 rows; 150/64/117/15; 277 used (l.17–20) | sources.csv | ✓ |
| 2 | 17 search-log rows, 21 unreadable, 308 read (l.18–20) | N l.17 | ✓ (consistent) |
| 3 | 248 domains = tasks 01–05 + competitor list (l.46) | recomputation | ✗ 208 + 40 task-06 (M5) |
| 4 | 214 site units checked; N=214 for each idea (l.51, l.247, l.327, l.398) | N l.15, V2 l.500 | ~ 214 total ✓; I1/I2 should be 213 (S1) |
| 5 | M = 119 / 139 / 116 (l.9–11) | re-derived from V1–V3 tables | ✓ approx. |
| 6 | 19 Writers SE queries; 8 HN queries (l.32–33) | U-hints saturation log | ✓ |
| 7 | 17 FD KB / 15 Celtx queries (l.53) | opp-200, opp-212 titles | ✓ |
| 8 | 14 relationship-map threads, 2 screenwriters (l.103) | T l.116 | ✓ |
| 9 | 17 presence threads (11+6); "2 working writers" (l.106) | U cluster A | ✓ / ~ (N6) |
| 10 | Moviegalaxies 857 titles (l.87) | opp-019 | ✓ (847 movies + 10 series) |
| 11 | Stanford 580 scripts, regex (l.87) | opp-015 | ✓ |
| 12 | Character Relation Helper 61 downloads (l.86) | T l.23 | ✓ |
| 13 | BCG ~4 of 11 posters (l.136) | T l.129 | ✓ |
| 14 | Lead on ~90 of 105 pages; 2 scenes / 5 pages (l.113, l.205) | opp-048 | ✓ |
| 15 | Fido pet gone ~40 pages (l.110) | opp-105 | ✓ |
| 16 | FD13 video "how often characters interact" (l.82) | fd-264 | ✓ |
| 17 | Beat plugin computed once, no weights/types (l.77) | opp-234 | ✓ |
| 18 | OpenDraft v2.19.0 2026-12-11; PR #429 merged 12-13; #440 12-15; #461 open (l.254, l.319, l.433) | opp-264/265/266/269 | ✓ |
| 19 | Offscreen v1.1, Nov 2026, no AI (l.76) | opp-427 + live | ✓ (stating it as "ships" in Summary: S4) |
| 20 | Offscreen "works out a story day" yet seeded clock "not found" (l.322 vs l.327) | opp-427 + live | ✗ contradiction (M1) |
| 21 | Same-time checks only in novel tools (l.328) | opp-351, opp-301, V2 | ✗ (M2) |
| 22 | Scrite issues are from "Scrite users" (l.234) | GitHub API live | ✗ collaborator/owner-filed (M4) |
| 23 | Coordinator 2–3 h continuity read (l.299) | opp-166 | ✓ |
| 24 | Aeon staff "more complex than we would typically recommend" (l.331) | opp-306 | ✓ |
| 25 | Aeon sources disagree (l.315) | opp-302 vs opp-403 | ✓ surfaced |
| 26 | Laper contradictory (l.80) | opp-358 vs opp-360 | ✓ surfaced |
| 27 | Editorialist v3.7.0 statuses/rounds/replies; memos need AI (l.252) | opp-406 | ✓ |
| 28 | Scriptation yellow alerts on changed annotations (l.253) | opp-364 | ✓ (but see M3 on l.247) |
| 29 | FD blog prescribes Word list / checkboxes (l.238) | opp-201, opp-202 | ✓ |
| 30 | Plot Devices Airtable 2018 (l.239) | opp-345 | ✓ |
| 31 | Celtx "(FLASHBACK)" toggle; Starc story day 0.4.3 (l.320–321) | opp-213/214/245 | ✓ |
| 32 | FD10/11 Story Map overruns in red (l.433) | ui-029 (FD11-era video) | ✓ |
| 33 | Task 05 Rec 3 / task 04 row 10, effort M (l.197, l.216) | screenshot_comparison l.245; standout_features l.195 | ✓ |
| 34 | use-207 = puzzle-box chronology hint (l.306) | reddit/threads.csv coding | ✗ (S5) |

Single sources presented as patterns: none found beyond M4/S5. Vendor or AI-branded claims stated as fact: Offscreen in Summary l.5 and l.192 (S4). ScreenWeaver, Laper, Novelium and StoryOS are otherwise labelled as claims.

---

## Part A assessment (asked explicitly)

- **Existence:** well evidenced and correctly split into manual vs derived. Gaps are S8 (table omissions) and S4 (Offscreen stated as fact in the Summary).
- **Demand counts:** match T and U (14 relationship threads, only 2 from screenwriters; 17 presence threads; 1 explicit ask for a derived map). Minor wording issue in N6.
- **Counter-evidence:** thorough and fairly weighed (procrastination answer, map-in-head, bios as busywork, Campfire fiddliness, drift, clutter, no usage data).
- **Workflow moment:** clear table; the conclusion ("recurring jobs need derived data; typed relationships are once per project or season") follows from it.
- **Derivability:** answered with the Moviegalaxies method, the hobbyist Fountain parser, and the known limits (long scenes, silent characters, TV slicing, types need ML).
- **Rubric:** A 17 and B 22 sum correctly. The change from T's draft (B novelty 4 → 1) is explained at l.184. Scores match T's reasoning.
- **"Massive":** handled per the skill. Frequency, severity and workaround cost score 2/2/2 and 3/3/3, both said plainly to be below the bar. Method l.61 makes the threshold explicit (≥4 on all three).
- **Verdict:** "build as part of something else" follows from the evidence. **Part A passes**, apart from S4/S8.

---

## Verdict per acceptance criterion

| Criterion | Verdict | Notes |
|---|---|---|
| ≥15 unique sources; target 50+ | **Pass** | 346 task-06 rows; 195 cited (164 opp-, 31 earlier IDs). |
| Novelty check covers every website from tasks 01–05 + competitor list | **Pass on coverage, fail on statement** | All 208 task 01–05 domains and all 14 competitors are in the check. The 248 figure and "all 248" are misattributed (M5); N per idea is slightly off (S1); check depth is undisclosed (S2). |
| Phrased "not found in N sources checked as of <date>" | **Pass after fixes** | "not found in N sites / M pages as of 2026-12-17" is used. The I1 claims are wrong as phrased (M1, M2); I2 needs precise component wording (M3). |
| Every Part B idea has ≥3 independent cited hints | **Pass** (counts overstated) | I2 about 6–7 genuine voices, not 10 (M4); I1 13, not 14 (S5); I4 9 incl. practice descriptions (N7). All still ≥3. |
| No AI features in Part B | **Pass** | All three designs are rule-based parsing, matching and arithmetic. AI-only ideas are rejected (l.440). |
| Required headings and per-idea fields | **Pass** | All Part A subsections and all six per-idea fields are present, in order. |
| Reviewed by a fresh subagent | **This review** | Findings must be fixed or answered in tasks/progress.md. |

## Verdict per checklist item

| Checklist item | Verdict |
|---|---|
| Every factual sentence footnoted; footnotes follow the standard | Pass (Method l.36–38 list source types without footnotes; acceptable). Nit N1. |
| Footnote IDs in sources.csv; no orphans or unused | **Pass** (195/195). N5: `used_in_deliverable` flags. |
| No invented URLs/versions/dates/quotes; ≥10% spot-check | No invented items found in 34 checks. The drafter's ≥10% live spot-check is a separate task (research/notes/task06/spotcheck.md, launched per progress.md l.72); not assessed here. |
| Quotes ≤25 words; no Reddit usernames | **Pass** (N2: one GitHub username in a footnote). |
| Hard minimum met and stated in Method | **Pass** (l.22). |
| Absence claims list queries and sources | **Pass** for listing; accuracy fails for I1 (M1, M2) and I2 wording (M3). |
| Contradictions surfaced | Partial: Aeon, Laper and bibisco are surfaced; Novelium is not (S6); I1 is self-contradictory (M1). |
| Meets every acceptance criterion | Pass after M1–M5. |
| Publicly mentioned vs confirmed current | Mostly pass (OpenDraft unreleased/PR labels are good); S4. |
| Opinions/recommendations labelled | Mostly pass; N8. |
| Limitations: access, biases, date range | Pass: Reddit, novelist skew on Writers SE and the Scrivener forum, budget gaps, blocked sites, unreleased features and date range are all present. Missing: G3 check depth (S2), the origin of the 40 task-06 domains (M5) and the full list of instruction-like content (N4). |
| 5–10 line Summary | **Pass** (9 lines). Content needs M1–M4, S3, S4 and S7 updates. |
| Headings/tables follow structure | **Pass.** |
| Markdown renders; footnotes at end | **Pass.** |
| Exact filename in output/ | **Pass.** |
| Fresh reviewer (tasks 04–06) | This review. |

**Overall: pass after fixes.** The Part A verdict stands. Part B: I2 survives, but only as a precisely worded *combination* (M3, M4). I1 needs reframing in light of Offscreen and ScreenWeaver (M1, M2) and may fall to "partly exists in screenwriting". I4 should be either rejected as narrow or explicitly justified (S3).

**Counts:** 5 must-fix · 8 should-fix · 9 nits.

---

## Coordinator resolution (fixer, 2026-12-17)

Applied to `output/opportunities.md` and, where the log carried the same error, `research/notes/06-novelty.md`, following the coordinator's decisions (Part B keeps only I2; I1 and I4 moved to "Ideas rejected"). Live re-checks by the fixer, 2026-12-17: Offscreen App Store listing (WebFetch; confirmed "Each scene's status, synopsis and story day", "An empty square shows where a thread goes quiet.", "No AI.", v1.1 Nov 16) and `gh api` on Scrite #14 (author_association COLLABORATOR) and #163 (OWNER; body is a link to a Scrite forum topic). No new source rows were added.

**Must-fix**
- M1 — fixed: I1 moved to "Ideas rejected"; Offscreen listed first among screenplay-app partials with its listing wording, "mechanism not stated, so a heading-seeded story day may already exist there", labelled a listing claim; Summary and novelty log (§2 I1 row, I1 Offscreen line and verdict) updated.
- M2 — fixed: "checks found only in novel tools / 3 G3 domains" removed from the deliverable and withdrawn in the log; rejection now lists ScreenWeaver (G2, AI-branded "timeline problems"), Aeon dependency violations (G2), OpenDraft PR #461 red effect-before-cause links, StoryOS, Novelium, NovelGPT, with correct domains.
- M3 — fixed: ScreenWeaver row added to the I2 closest-existing table (opp-355, AI, vendor claim); novelty field rewritten link by link (PDF/Word import, anchored notes with resolve, statuses across rounds, Scriptation change flag, ScreenWeaver AI "addressed" check, Airtable); NEW part stated as the deterministic ledger inside a script editor; added a paragraph on why ScreenWeaver's claim sank I6 but not I2 and that the margin is thin (a reader counting single links would reject I2 too).
- M4 — fixed: recount to 7 independent voices (4 tracking routine: opp-127, opp-126, opp-145 [all PRO], opp-407; 3 anchoring: use-207, opp-135, the forum user behind opp-120); Scrite row relabelled (owner-filed item relaying a forum request); opp-118 and use-225/use-141/use-122 listed as not counted; Evidence strength 4 → 3; total 26 → 25/35; Method gains the maintainer-item counting rule.
- M5 — fixed: Method, Summary, Limitations and log §1 now say 248 = the 208 task 01–05 domains (incl. every protocol competitor) + 40 first visited in task 06 (G1 1, G2 14, G3 25, fixer-recomputed from sources.csv); "214 of 222 site units checked", with the 8 unchecked units named; "all 248" removed.

**Should-fix**
- S1 — fixed: N for I2 = 213 (Notion unverifiable), stated once with the rule in Method; log counting rule gives 213 for I1/I2 and 214 for I4. No "214 sites" phrase remains in the deliverable.
- S2 — fixed: "Check depth was uneven" paragraph in Method (combined G3 queries, results only, 14 with no on-site page) plus a Limitations bullet and a log coverage-gap bullet.
- S3 — fixed (option 1): I4 moved to "Ideas rejected" as a narrow increment like I3/I5; Offscreen's "An empty square shows where a thread goes quiet" (listing claim) and Draftwell Pro's computed "goes dark" chapters added, in the deliverable and the log.
- S4 — fixed: Offscreen now "claimed by its App Store listing" in the Summary, the Part A novelty row, the massive-impact note, the verdict bullets and the I7 row.
- S5 — fixed: use-207 dropped from I1 (13 threads, 9 screenplay, 3 coordinator/supervisor voices), kept for I2.
- S6 — fixed: Novelium contradiction surfaced with opp-430 in the I1 rejection and the I6 row.
- S7 — fixed: ScriptNoted caveat in the Summary; the search-summary description added at I2 as [UNVERIFIED] with what it would mean if true.
- S8 — fixed: Inkwell (opp-417) added to "Other screenwriting editors and tools"; row renamed "Prose tools" with Fictionary (opp-420), Draftwell Pro (opp-404) and Qenna (opp-433, labelled a listing claim).

**Nits**
- N1 — fixed: no "dated undated" remains (rebuilt from the CSV date field; opp-309/369/370 no longer cited).
- N2 — fixed in the deliverable ("Community contributor via OpenDraft GitHub"); the sources.csv publisher field for opp-267 still holds the username, because the fixer may only change used flags there.
- N3 — answered, not applied: logging the bibisco blog would need a new sources.csv row, which is outside the fixer's permissions. The unverified snippet sentence was removed from the deliverable; with I4 rejected it no longer bears on any verdict. The log keeps its existing "unverified" note.
- N4 — fixed: Limitations now lists LivingWriter (opp-327), Filmustage (opp-367) and Cast & Crew's AI-assistants link (edge-041); log updated too.
- N5 — answered: convention recorded in Method (search logs and blocked pages cited only as search evidence; 16 cited rows keep used=no). Flags left unchanged, since the fixer may flip only newly cited IDs; the coordinator can set them if preferred.
- N6 — fixed: presence row now says 11 coded in task 06 (ui-245 first logged in task 05) and 3 working writers.
- N7 — fixed: opp-125 and opp-162 (I1) and ui-233 (I4) labelled "practice context" in the rejected entries; a counting rule was added to Method.
- N8 — fixed: both inferences now start with "Inference:".
- N9 — fixed: the I1 rejection says the pain falls mainly on production roles. The I1 rubric was dropped along with the idea.

**Other.** I2 Novelty stays at 3 (the reviewer's suggested total of 25/35), with the reasoning that the change flag exists in a screenwriting-industry tool. All coordinator decisions were applied; none conflicted with the notes. Self-check after fixes: 197 definitions = 197 uses, all IDs in sources.csv, URLs and tiers match, longest quote 18 words, 8 tables consistent, Summary 6 lines.

Totals: must-fix 5/5 fixed; should-fix 8/8 fixed; nits 7 fixed, 2 answered (N3, N5).
