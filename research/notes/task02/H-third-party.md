# Task 02 — Slice H: Fade In in third-party (T2/T3) and competitor (T4) sources

Researcher: slice H subagent · accessed 2026-12-16 · WebSearch + WebFetch only (no browser, no Reddit) · IDs fi-200 onward (see `sources_H.csv`).
Reliability key: **T2** = independent press/review; **T3** = crowd listing/forum; **T4** = competitor page (biased; recorded "per competitor"). The version each source reviews is given where the source states it; most older reviews state no version number, so the publication date is the best proxy.
Many sources were blocked to WebFetch (Capterra/GetApp/G2/Software Advice, AWN, Filmmaker Magazine, Backstage, NYT, Lifehacker, AppleVis = HTTP 403 or fetch refused; THR redirects to a bot paywall; TTR review gone). They are logged as `no` in sources_H.csv. Snippet-only claims from those pages are **not** used as findings.

### Source summary (dated)

| ID | Source | Date | Version / era reviewed | Tier |
|---|---|---|---|---|
| fi-201 | PCWorld review (Ian Harac) | 2011-11-11 | 1.x era (not stated) | T2 |
| fi-217 | Linux Journal "Fade In Pro" (Charles Olsen) | 2012-02-21 | not stated (Linux build) | T2 |
| fi-207 | Scriptnotes ep. 41 transcript | 2012-06-14 | pre-release/early build | T2 |
| fi-205 | Macworld review (Heath McKnight) | 2012-10-18 | not stated | T2 |
| fi-215 | No Film School review (Justin Morrow) | 2013-06-03 | not stated (tested on OS X 10.7.5) | T2 |
| fi-232 | Scriptnotes ep. 129 (Final Draft founders as guests) | 2014-02-06 | n/a | T4 (FD statements) |
| fi-229 | SimplyScripts interview with Kent Tessman | 2016-05-04 | n/a | T2 |
| fi-236 | MakeUseOf Linux FD alternatives (Christian Cawley) | 2016-05-06 | not stated | T2 |
| fi-238 | AddictiveTips Linux install guide | 2018-12-14 | not stated | T2 |
| fi-237 | Celtx "5 Final Draft Alternatives for 2024" | 2024-03-21 (upd. 2024-04-16) | not stated | T4 |
| fi-239 | Go `osf` library (pkg.go.dev) | 2026-11-29 | OSF 1.2/2.0 | T3 |
| fi-216 | ProVideo Coalition / Moviola | 2018-08-15 | not stated | T2 (promotional) |
| fi-231 | Literature & Latte forum thread | 2020-03-08 | not stated | T3 |
| fi-219 | Celtx "15 Best Screenwriting Software" | 2024-02-16, updated 2026-08-21 | current era | T4 |
| fi-211 | Celtx "Celtx vs. Fade In" | 2026-02-25 | current era | T4 |
| fi-212 | Boords buyer's guide | updated 2026-12-02 (price checked Aug 2026) | current era | T4 |
| fi-220 | Content Mavericks roundup | updated 2026-12-05 | current era | T2 (low; affiliate) |
| fi-213 | StudioBinder "Best screenwriting software" | 2026-12-09 | current era | T4 |
| fi-233 | Industrial Scripts "10 Best Final Draft Alternatives" | undated | unclear | T2 (low) |
| fi-218 | AlternativeTo listing | reviews dated 2019–2026 | n/a | T3 |
| fi-200 | Wikipedia "Fade In (software)" | live 2026-12 | 5.0.15 | T2 (tertiary) |

---

## 0. Product facts — independent confirmation / contradiction of official claims

- **Developer:** Wikipedia's infobox says "GCC Productions Inc." and names Kent Tessman as the developer; it says the product first shipped in 2011 [fi-200]. Scriptnotes (2012) calls it software "that Kent Tessman has authored" [fi-207]. The 2016 SimplyScripts interview presents Tessman as its creator [fi-229]. AlternativeTo lists it as "by Kent Tessman" [fi-218]. → Consistent with T1 (GCC Productions Inc.).
- **Current version:** Wikipedia infobox "5.0.15 / September 2026" [fi-200]. This matches T1 (5.0.15, 2026-Sep-25). A stale copy at en.wikipedia.com showed 4.1.0 (Aug 2023), seen in a search snippet only and not used.
- **Price (current):** independent and competitor 2026 sources agree on $79.95 one-time with a $99.95 list price and free updates [fi-212][fi-213][fi-220][fi-219]. Boords says it checked the price in August 2026 [fi-212]. This confirms T1.
  - Historical prices: introductory $50 / full $100 (2011) [fi-201]; $49.95 sale / $99.95 regular (2012) [fi-217]; $49 sale / $99 (2013) [fi-215]; $80 one-time cross-platform licence (2018) [fi-216].
  - **Contradiction:** Celtx's roundup gives a student price of $49.95 [fi-219], but T1 says $59.95 (slice F). Treat the T1 figure as correct.
- **Licence:** one licence covers Mac, Windows and Linux [fi-212][fi-220][fi-216]. AlternativeTo lists a "lifetime licence / lifetime updates" [fi-218]. This confirms T1.
- **Demo:** watermark on printed/PDF output and a purchase reminder after 10 pages. Reported in 2011 [fi-201], 2018 [fi-216] and 2026 [fi-212]; Industrial Scripts says the reminders come "frequently" [fi-233]. This confirms the T1 FAQ wording.
- **Platforms:** Linux support (DEB/RPM/tar.gz, 32/64-bit) is confirmed since 2012 [fi-217]. Boords calls Fade In "the only cross-platform native app that includes Linux" among the tools it reviewed [fi-212].
- **Mobile apps retired — third parties are mostly stale or wrong:**
  - Several current pages still describe Fade In Mobile as available or sold separately: Wikipedia lists iOS/Android and "Fade In Mobile" [fi-200]; Boords lists "Mobile apps sold separately" as a con [fi-212]; StudioBinder lists "Mobile versions require a separate purchase" [fi-213]; Industrial Scripts says mobile apps exist for Android and iOS [fi-233]; AlternativeTo lists Android/iPhone/iPad [fi-218].
  - Only Content Mavericks reflects the current state: it mentions no mobile app and says web access needs Fade In Access [fi-220].
  - T1 (slice F) says the native mobile apps are retired for new buyers. → **Third-party coverage lags the vendor.** Do not cite these pages for current mobile availability.
  - Historical: in 2012 the mobile apps came in free and paid editions and synced through Dropbox [fi-205]; Craig Mazin said in 2014 that he used Fade In on iPad [fi-232].
- **Celtx (2024, competitor)** also claims Fade In has "no cloud-based storage", that moving between computer and phone apps is difficult, and that Chromebook users see glitches [fi-237]. The cloud claim is contradicted by T1 (Access); the phone and Chromebook points are unverified second-hand user reports.
- **Collaboration — sources contradict each other:**
  - StudioBinder (a competitor) says Fade In "Lacks real-time collaboration" [fi-213].
  - Celtx says it "treats writing as a solitary act" [fi-211].
  - Boords calls collaboration "basic", with real-time collaboration only in the paid version [fi-212].
  - Celtx's roundup says live collaboration is limited to "Fade In Pro" users [fi-219].
  - Content Mavericks says online collaboration comes only through Fade In Access at $9.95/mo [fi-220].
  - AlternativeTo and Industrial Scripts list "Real time collaboration" as a feature [fi-218][fi-233].
  - T1 (slice F) documents both desktop "legacy" realtime collaboration (excluded from the demo) and Access real-time co-editing. → **StudioBinder's "lacks real-time collaboration" is false per T1.** No independent source explains how collaboration actually works; that is in the KB (slice G).
- **Fade In Access (subscription):** Content Mavericks is the only third party found that names it: $9.95/month, needed for cloud storage, sync, web access and online collaboration, and presented as Fade In's main cost drawback [fi-220]. No third-party source gives an Access launch date (see Gaps).
- **AI:** no credible source reports AI features. One autonomously AI-generated page invents a "Fade In 5 AI Assistant", a Save the Cat Structure Analyzer and a $9.95/mo AI add-on [fi-222]. This is **misinformation**: T1 shows no AI, and Grammarly integration was removed in 5.0.11. SourceForge's page contains no AI claim, despite a search snippet suggesting one [fi-221].

## 1. Script formatting and writing

- **Auto-formatting as you type:** scene heading → action → character → dialogue via Enter/Tab [fi-201][fi-217][fi-205]. Manual formatting by key combinations or menus [fi-217]. Traditional ⌘1/⌘2 element shortcuts [fi-215].
- **Autocomplete** of character names and locations [fi-201][fi-217][fi-205][fi-220].
- **Character renaming** throughout the script [fi-201].
- **(MORE)/(CONT'D)** handling [fi-205].
- **Templates:**
  - screenplay, stage play, half-hour sitcom, one-hour drama [fi-205][fi-215];
  - downloadable Cole & Haag, Warner Bros., A/V, radio and graphic-novel templates [fi-215];
  - templates "meeting Hollywood studio submission requirements" (promotional) [fi-216].
- **Spelling:** spellchecker and dictionary, described as "pretty good" [fi-205].
- **Editable styles** [fi-201]. Wikipedia also lists full Unicode support, revision page colours, character renaming, full-screen editing and batch watermarking [fi-200].
- **Distraction-free / full-screen:**
  - Macworld (2012) [fi-205]; Mazin calls it "full-screen beautiful" [fi-207].
  - AlternativeTo tags it Distraction-free and Dark Mode; a 2026 user comment says you can disable everything on screen [fi-218].
- **Interface (independent opinions):**
  - "Clean", easy [fi-201][fi-215]; "elegant simplicity" [fi-216].
  - Boords (2026, competitor): the UI "looks dated" next to Arc Studio or Highland [fi-212].
- **Early UI friction (2011):** after picking a style you had to click back into the text; the notes window had no save button [fi-201]. These are historical and likely fixed.
- **Right-to-left:** no third-party source found. A Fade In KB entry "Does Fade In support right-to-left text?" exists and is slice G's to read; a search snippet dated it to 2014 and said it was not supported (unverified here).

## 2. Navigation and views

- **Navigator sidebar:** automatic scene numbering, scene list, rearrange scenes, and link scene sequences so they move as a block (2011) [fi-201].
- **Index cards and scene lists** (2012) [fi-205].
- **Index cards — limitation (2013):** cards are generated automatically from sluglines. You "can't add more", so you cannot build a card board before writing, and cards were monochrome, less detailed than Final Draft's colour-coded cards [fi-215]. Historical only; T1 version notes mention index-card colours later (slice F/G).
- "Customisable navigator" [fi-233].

## 3. Story development and outlining

- Celtx (2024, competitor) vaguely credits "scene breakdown tools for visualizing story structure and timeline" [fi-237] — not supported by any other source or T1; treat as boilerplate (Low).
- Colour-coding of scenes and whole sequences; "importing of plot points"; "fully customizable way of organizing a script" (2012) [fi-205].
- Scene summaries / paragraph notes (2011) [fi-201]. Colour-code and mark plot points; highlight characters [fi-233].
- Roundups list "outlining" generically [fi-212][fi-213] without describing any specific tool.
- **Not found in any third-party source:**
  - beat board, corkboard canvas, timeline, story map;
  - structure templates (Save the Cat etc.);
  - character profiles or bibles, relationship tools.
  The only "structure analyzer" claim is the AI-generated misinformation [fi-222].
- **Competitor contrast:** StartupStash (search snippet only, not opened) said Final Draft wins on Beat Board / Outline Editor. Not used.

## 4. Revision and production

- **Revision colours:** standard sequence white → blue → pink with overrides; scene locking keeps original page/scene numbers; prints earlier revisions and character "sides" (2011) [fi-201].
- **Revision mode** locks pages or scenes and colour-codes rewrites [fi-205].
- **Current-era rewrite tools:** steady scene numbers, omitted-scene marking, coloured revision pages [fi-220]; "revision management" [fi-212][fi-213].
- **Reports:**
  - characters, dialogue lines, locations (2011) [fi-201];
  - scenes, cast, locations "and more", printed or saved as HTML or CSV (2012) [fi-217][fi-220];
  - "reports and breakdowns for budgeting and scheduling", export to pre-production software formats [fi-205].
- **Contradictions on production depth:**
  - No Film School (2013) says Fade In lacks the pre-production elements of Final Draft and Celtx [fi-215].
  - Celtx (2026, competitor) says Fade In "stops at the script" with no production tools [fi-211].
  - Both conflict with T1's breakdown tagging and reports. The likely reading is that Fade In has script-side reports and tagging but no scheduling, budgeting or call-sheet modules (Celtx's comparison point) [fi-211].
- **Batch watermarking** [fi-200].

## 5. Collaboration and sharing

- See §0 for the conflicting claims.
- **Historical:** Dropbox sync with no extra subscription, and mobile apps importing desktop scripts via Dropbox (2012) [fi-205].
- **Celtx framing:** Fade In is "desktop-first", "thrives offline", and stores files on the user's machine, which Celtx presents as both ownership and isolation [fi-211].

## 6. Import and export

- **2011:** saves its own format plus plain text, PDF, HTML and Final Draft; reads Final Draft [fi-201].
- **2012 (Linux Journal):**
  - import: Final Draft, Formatted Text, "Screenplay Markdown" (Fountain's early name), Unformatted Text, XML, Celtx, RTF;
  - export: Final Draft, Formatted Text, Screenplay Markdown, Unformatted Text, XML, PDF, HTML [fi-217].
- **2012 (Macworld):** RTF, FDX, EPUB, PDF, XML [fi-205].
- **2013:** imports Final Draft and Celtx and exports Final Draft, but cannot export Celtx [fi-215].
- **2026:** opens, edits and saves .fdx; imports Fountain, Scrivener and Celtx [fi-220]; Fountain and .fdx import/export [fi-212].
- **FDX fidelity (anecdotal, 2020):** a user forum reply says Fade In's FDX "can be janky" when imported into Scrivener; the workaround is to re-export through WriterSolo [fi-231].
- **Pagination fidelity dispute (2014):** Final Draft's founder said his test of a 215-page Final Draft script in Fade In gave different page counts. Craig Mazin said "It worked for me". Final Draft framed pagination as its core advantage [fi-232]. This is a competitor claim, and old.
- No independent side-by-side fidelity test was found.

## 7. Audio and accessibility

- **Table read / text-to-speech:** only competitor Celtx mentions it, describing a "Table Read feature" that lets writers assign voices to characters with gender and accent preferences [fi-219]. T1 corroboration is expected from the KB ("Additional table read voices" article; slice G).
- **Dictation:** nothing found.
- **Screen readers:** no third-party accessibility evaluation of Fade In found. Searches returned only Final Draft VPAT/Emerson material and a 2014 AppleVis thread, which was blocked [fi-228].

## 8. Productivity and analysis

- **Dialogue Tuner:** groups one character's lines together [fi-220]. An AWN snippet called it something Final Draft lacks, but AWN was blocked and that claim is not used.
- "Action-to-dialogue calculator" [fi-233]. This is a Low-confidence single source; check whether it maps to a T1 statistics feature.
- Dialogue Tuner praised: shows one character's dialogue in a single panel to keep voice consistent; reviewer "particularly impressed" (2016) [fi-236].
- Performance: fast [fi-201][fi-215][fi-212].

## 9. Platforms, pricing and licensing
See §0.

## 10. AI and assistive features
- None credible. One AI-generated page carries false claims [fi-222].

## 11. Ecosystem and integration
- **Moviola training:** ProVideo Coalition carries Moviola's "survival guide" training for Fade In (promotional) [fi-216].
- **Scrivener:** interoperates through FDX [fi-231].
- **Open Screenplay Format tooling:** an independent Go library (v0.0.11, 2026-11-29) reads and writes OSF 1.2 and 2.0, converts .fadein → OSF and Fountain → OSF, and calls zipped OSF "the native format of Fade In" [fi-239]. This is evidence that the open format enables third-party tools.
- **Linux packaging:** DEB, RPM and generic tar.gz with install.sh/uninstall.sh; an unofficial AUR package exists for Arch (2018) [fi-238].

## 12. Positioning, reception and notable users (cite carefully)

- **Reception:** PCWorld 5/5 and Macworld 4.5/5 per Wikipedia [fi-200]. The fetched PCWorld page showed no score [fi-201], and the Macworld page showed none either [fi-205], so the scores are Wikipedia-only.
- **Macworld verdict:** "a fully featured professional screenwriting app" at "a quarter of the price" of Final Draft [fi-205].
- **Craig Mazin:**
  - In 2012 he called Fade In his "secret hope for the future"; he gave the developer feedback that was adopted [fi-207].
  - In 2014 he said he uses it on iPad [fi-232].
  - Tessman (2016) calls him a "vocal advocate" [fi-229].
  - StudioBinder (2026) calls Fade In "prominently used by Craig Mazin" [fi-213].
  → Mazin's use is independently corroborated.
- **Rian Johnson and others** (Kelly Marcel, Gary Whitta, Duncan Jones…) appear on the vendor's list (slice F). No independent source confirming Johnson's use was found; a 2018 ProVideo piece links to the vendor's accolades [fi-216]. No production was found to be documented as "written in Fade In" by an independent source.
- **Rob Corddry** "Final Draft without the suck", quoted in No Film School 2013 [fi-215]. The vendor quotes him differently ("the Final Draft killer"; slice F).
- **Tessman (2016):** "so many professional writers are switching to Fade In" (developer claim) [fi-229].
- **2026 roundup positioning:**
  - Boords: pick it if Final Draft's price is a deterrent; it is an alternative "on cost, not on industry acceptance" (paraphrase) [fi-212].
  - StudioBinder: "Best for quick drafts" [fi-213].
  - Content Mavericks: "Best Bang For The Buck" [fi-220].

## Fade In's comparison page (vs Final Draft 11) checked against current Final Draft (task 01 T1 notes)

The Fade In comparison page is undated and targets FD11 (slice F, fi-012). Rows checked against FD13 facts recorded in `research/notes/task01/` (A = A-official-site.md, B = B-kb-manual-releases.md):

| Fade In claim about FD | Current FD13 per task-01 T1 notes | Verdict |
|---|---|---|
| Version upgrades $99.95 | FD13 upgrade $99.99 (product page) / $79.99 (hidden block); perpetual $199.99 sale / $249.99 list; Suite subscription $99.99/yr (A, fd-014/017) | Roughly still true (paid upgrades), but FD now also sells a subscription |
| Collaboration "Limited — one editor at a time" | True for FD10/11; FD12/13 allow simultaneous editing, unlimited participants, Beat Board shared (B, fd-113/111) | **Outdated** |
| Dual dialogue non-editable | Click-to-edit dual dialogue since 12.0.2 (B, fd-130) | **Outdated** |
| Alt elements "Dialogue only" | FD Alts still dialogue-only per KB (B) | Still broadly true |
| Full-screen "Mac only" | FD12/13 Focus Mode on both OSes (B, fd-111) | **Outdated** (equivalent now exists) |
| Apple Silicon "No" | FD13 runs on ARM/Apple silicon (B, fd-115) | **Outdated** |
| Fountain support "No" | FD has no direct .fountain import (B, fd-119) | Still true for import (FD founders said in 2014 it was easy to add [fi-232]) |
| Bookmarks, no linking | FD has bookmarks + Go To (B); no hyperlink feature recorded | Still plausibly true |
| Scene timing / Session statistics "No" | FD has scene length in eighths, Sprint Timer session stats (12.0.4), Writing Stats (13.0) (B) | **Outdated** |
| Custom menu/key shortcuts "No" | FD has custom element shortcuts and two custom macros; full menu remapping not recorded (B) | Partly outdated |
| CSV report output "No" | FD exports Navigator tabs and Inclusivity data to CSV (B, fd-101/119) | **Partly outdated** |
| Linux "No", Android "No" | FD13: no Linux/Chromebook; Go is iOS only (B, fd-114) | Still true |
| Unicode "Limited" | FD11–13 support ~90 languages; no RTL listed (A/B) | Partly outdated; RTL gap persists |
| EPUB/HTML/Scrivener "No" | FD exports HTML (B) | HTML row **wrong/outdated**; EPUB/Scrivener not recorded for FD |

Independent 2026 sources describe FD13 at $199.99–$249.99 with a 5-day [fi-212] or 30-day [fi-213] trial (the two conflict), real-time collaboration (called "limited" by Boords) [fi-212], and story planning tools/index cards [fi-213].

---

## Gaps

- **Saturation:** the last ~10 sources (fi-230–fi-240) added only minor items (Linux packaging, an OSF library, Celtx 2024 claims). With the review aggregators blocked, this T2/T4 line is saturated.

- **Fade In Access launch date:** not found in any third-party source. Queries tried: "Fade In Access" subscription launch; Fade In 5 cloud collaboration announcement. Content Mavericks (2026) is the only independent mention [fi-220]. → Use T1 version notes (slice G).
- **Desktop real-time collaboration mechanics:** no third-party description found; the KB has them (slice G).
- **Beat board / timeline / character profiles / relationship tools:** not found in any of the 41 sources checked (fi-200–fi-240), apart from the unsupported Celtx 2024 "timeline" phrase [fi-237].
- **Dictation, screen-reader support, right-to-left:** no independent evidence found.
- **Blocked sources that likely hold relevant material:**
  - Capterra / G2 / Software Advice / GetApp user reviews (crash and backup complaints, Chromebook issues seen only in snippets);
  - AWN (Dialogue Tuner praise vs FD11; load-speed anecdote);
  - Filmmaker Magazine (FD alternatives; possibly Kelly Marcel's switch);
  - Backstage; NYT 2015; Lifehacker; THR.
- **Not found:** no Arc Studio, WriterDuet or Highland page that compares itself with Fade In; no Final Draft blog post comparing with Fade In.
- **Famous productions:** no independent source ties any specific film or series to Fade In, beyond Mazin's personal use.

## Suspicious content
- None addressed to AI agents. Note fi-222: an AI-generated page with fabricated Fade In AI features (misinformation, not an injection).

## For tasks 4–6

- **Differentiation (task 04):**
  - Linux plus one cross-platform licence, highlighted by Boords [fi-212].
  - Free updates and one-time price highlighted repeatedly [fi-212][fi-220][fi-216].
  - Celtx's attack line is "stops at the script", desktop-first and solitary [fi-211]. A competitor's edge is to bridge script and production while keeping offline file ownership.
- **Final Draft's founder (2014):** pagination fidelity is FD's moat — "What it comes down to is pagination. Period." [fi-232]. Any competitor must match FD pagination when handling FDX.
- **Visual planning:**
  - No Film School (2013): Fade In's index cards are auto-generated from sluglines, so you can't pre-plan a card board before writing, and they lack colour compared with FD [fi-215]. This is a pre-writing visual-planning complaint.
  - No third-party source credits Fade In with a beat board or timeline [all H sources].
- **Character tracking:**
  - Dialogue Tuner (per-character dialogue view) [fi-220]; "highlight characters" [fi-233].
  - Character "sides" printing [fi-201].
  - No relationship mapping found anywhere.
- **Interoperability pain:** "janky" FDX exports and a workaround through a third app [fi-231].
- **Highland Pro "shelf"** for cut material kept per document, praised on Scriptnotes 2025 [fi-230] (context; not Fade In).
- **Pricing and trust:** many third-party pages misstate Fade In's mobile and collaboration status [fi-212][fi-213][fi-233]. Clear, current public feature documentation is itself a competitive lever.
