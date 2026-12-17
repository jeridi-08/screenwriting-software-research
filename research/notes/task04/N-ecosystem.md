# Slice N — Why Final Draft stays dominant beyond features (ecosystem, FDX interchange, adoption)

Task 04, slice N. IDs edge-001…edge-050 (sources in `research/notes/task04/sources_N.csv`; 50 opened, 29 used). Accessed 2026-12-16 unless noted. Tiers: a production-software vendor's own docs are T1 for that vendor's behaviour; studio/guild/school pages and trade/podcast pages T2; job boards T3; competitor marketing T4.
Already established in tasks 01–03 (not redone, cited only for context): MMS imports .fdx/.sex for breakdown [use-234]; ScriptE imports PDF/FDX/.mmx and needs locked pages/A-pages [use-233]; DreamWorks TV job posting requires FD [use-220]; Nicholl is PDF-only [use-227]; Scriptnotes on FDX hand-off and assistants converting Fade In to FDX [use-200][use-203]; FD .sex export to MMS (FD11–13) [fd-119]; FD13.5 "Netflix-approved Screenplay template" [fd-139]; FD + Yamdu educator webinar [fd-041].

**Bottom line for the coordinator (inference from the findings below):** FD's dominance outside its feature set rests on (1) habit and hiring signals (every readable coordinator/assistant posting names FD and no rival), (2) a production pipeline that expects FD-shaped output (scene numbers, locked pages, A-pages, revision colours, .sex/.fdx tags), and (3) brand/pipeline sponsorship (fellowships, contests, awards, school requirements). It does **not** rest on hard requirements: no studio, guild or contest page found requires FD; registration and contests take PDF or any format, and FD itself tells writers to submit PDFs. FDX is preferred, not mandatory, at the production hand-off, and rivals read/write it.

## FDX as production interchange

- **SetHero (call sheets) imports .pdf, .fdx and .fountain via "From Script File"; the vendor says ".fdx files give the most accurate results"; scanned PDFs are not supported.** [edge-006] Conflict: a search-engine snippet of an older version of the same article said script files could not be imported directly; the live page (fetched 2026-12-16) supersedes it.
- **Filmustage (AI breakdown) built a two-way Final Draft sync (2024-07-18) because FD edits re-imported into Filmustage lost previously set tags; it justifies the integration by calling FD "industry-standard software".** [edge-005] The post names no scene-number or revision handling.
- **Filmustage exports to Movie Magic Scheduling as .mmsx (MMS 10+: stripboard, units, script days, cast IDs) and as the legacy .sex (MMS 5/6 and Gorilla Scheduling: breakdown sheets only, Mac Roman text, accents lost).** [edge-002] → The schedule-side interchange is EP's .sex/.mmsx family as much as FDX; FD's .sex export [fd-119] plugs into the same pipe.
- **Scriptation (crew script-annotation app) works on PDF, not FDX: it opens "any PDF" and detects scenes by slug lines.** [edge-001] Its formatting guide uses Final Draft's "Untitled One-Hour TV Drama" template settings as the reference and warns that long FD scene headings push right-hand scene numbers off the page so Scriptation misses the scene. [edge-001]
- **Scriptation's revision workflow depends on production issuing locked-page revision packets (Collate Pages, Industry Pro tier); for new-scene packets without locked pages it advises asking production for locked pages, and for FD12 users suggests rebuilding the scene PDF in Final Draft "matching your pagination".** [edge-003] → What crews need from the writing app is stable pagination + locked pages + A-pages + scene numbers in the issued PDF, not FDX per se.
- **Shot Lister cannot re-import a revised script; revisions arrive only via its Scriptation integration, otherwise by hand.** [edge-007]
- **Yamdu (2018) imports a script and auto-identifies sets and characters, working "script version by script version"; formats not stated on that page.** [edge-008]
- **FD's SVP (2022) claims FDX is XML, open since FD8 (2009), "integrated into internal tools for studios like Pixar and Netflix" (and EA), and "has become the preferred file format for studios and production-related products/services".** [edge-043] Vendor claim, no evidence given for the integrations; single source.
- **Counterpoint from an ex-FD chief strategy officer (now Scripto CEO, 2025): writers export PDF rather than share the native file, partly for fear of unauthorised edits; he calls PDF "a publishing format", and coordinators juggle inconsistently named PDF drafts by email.** [edge-044] → In practice the circulating artefact is the PDF; FDX travels mainly from coordinator to production software.
- **Television Academy (2014) lists FD's companion Tagger for line producers and "sides" for auditions as production features.** [edge-013]
- UCLA Library's software guide lists Movie Magic Scheduling and Scenechronize alongside Final Draft as the production tools a writer meets. [edge-027]
- Dead ends: StudioBinder import help article and tutorial both 404 [edge-004][edge-010]; MMS docs home page has no import detail [edge-009]. Not opened (search-only, not counted): Scenechronize, Gorilla's own docs, Celtx breakdown import, Assemble, EP Cast & Crew tools.

## Studio/network/guild requirements

- **WGA West Registry: "Preferred file formats are ASCII, XML, PDF (Adobe Acrobat), Word, Final Draft, and Movie Magic Screenwriter 2000; however, all file formats will be accepted."** 10 MB limit, one file, no zips; paper not accepted after 2020-01-01. [edge-011] → Guild registration does not require FD (the list looks dated: MM Screenwriter 2000).
- **History: FD once marketed itself as "the preferred file format" for the WGA Registry; John August (2014) pointed out it is one of several preferred formats and all are accepted; FD later removed the line.** [edge-038]
- **WGA East's 2025 New York Screenwriting Fellowship (with FilmNation) is sponsored by Final Draft, which gives fellows Final Draft 13; no other software sponsor named.** [edge-033] → Guild relationship = sponsorship, not requirement.
- **Final Draft's own submission advice (2025-09-05): "it's the PDF you're submitting and not the original document."** [edge-040]
- **Netflix: no Netflix-published script-format or FD requirement was found.** Only evidence: FD's "Netflix-approved Screenplay template" in FD13.5 [fd-139] and FD's vendor claim of FDX use in Netflix internal tools [edge-043]. Queries tried: "Netflix production script format requirements Final Draft PDF partner help", "partnerhelp.netflix.com "Final Draft" script", "Netflix writers room script delivery Final Draft file production fdx" (results: dubbing TTAL specs and a 2017 post-production spec only).
- **BBC Writersroom open-call FAQ could not be read** (WebFetch refused bbc.co.uk; curl 404). [edge-014] A search result offered a non-BBC copy (bbclatestnews.pages.dev); not used.
- Gaps: Screen Australia (search snippets of 2025 checklists ask for "industry-standard" formatting with a title page, no software named — PDFs not opened, not counted); CBC, Writers' Guild of Great Britain not reached. Classification so far: **requires FD — none found; requires PDF — contests (Nicholl [use-227], AFF [edge-050]); prefers FD among others — WGA Registry [edge-011]; no requirement found — Netflix, BBC (unread)**.

## Job postings

Postings whose text could be read (task 03's one plus four new):

| Posting | Software named | Source |
|---|---|---|
| Hooligan Animation (Brisbane), Script Coordinators, undated | "Screenwriting: Final Draft (essential)"; plus Google Docs/Sheets, Word/Excel, Acrobat, ShotGrid | [edge-020] |
| Sony Pictures Animation, Script Coordinator – Series (removed 2025-06-23) | "Solid understanding of Final Draft, Microsoft Word, and Excel" | [edge-021] |
| Confidential A-list writer/director, Writer's Assistant (2024-10-30, filled) | Final Draft, FileMaker, MS Office, Adobe CC (technical skills) | [edge-022] |
| Moonbug Entertainment (West Hollywood), Script Coordinator (contract), updated 2026-08-10, filled 2026-08-17 | desired: "Knowledge of Final Draft and Google Drive/Sheets"; scripts on Frame.io | [edge-024] |
| (task 03) DreamWorks TV Script Coordinator (2023) | "Working knowledge of Final Draft, Microsoft Word, and Excel" | [use-220] |

- **4 of 4 new readable postings (2024–26) name Final Draft; none names any other screenwriting app** [edge-020][edge-021][edge-022][edge-024]; with task 03's, 5 of 5. Wording ranges from "essential" [edge-020] to "Solid understanding" [edge-021] to desired "Knowledge of" [edge-024]. **Small sample (5)**; 8 further postings could not be read and are not counted. [Coordinator correction 2026-12-17, per review item 7: these are 7 logged URLs covering about 5 distinct jobs.]
- Duties that tie the role to FD's production features: "Managing version control and revision pages, so everyone is working from the latest draft" [edge-020]; conforming scripts to animatics/locked picture, record drafts, cast lists with line counts [edge-021]; clearance tracking and Frame.io file management [edge-024].
- Dead ends (expired/blocked): NBCUniversal NY (truncated) [edge-025]; Disney TVA ×2 (404) [edge-015][edge-019]; Moonbug on Workable (404) [edge-016]; Sony Pictures Animation Greenhouse (board only) [edge-017]; BRON on Showbizjobs (403) [edge-018]; Sony Pictures Animation Feature on Built In LA (404) [edge-023]. Search snippets for several claimed FD requirements but are not counted.
- Gap: no posting naming WriterDuet, Fade In, Highland or Arc Studio was found (query: "writers' assistant" OR "script coordinator" job "WriterDuet" OR "Fade In" proficiency — returned no postings). Indeed/LinkedIn search pages not attempted (login walls/bot blocks likely); counts are from opened pages only.
- Saturation: job-postings line stopped after 9 consecutive fetch attempts that were dead ends or repeated the same FD-only pattern.

## Education and contests

- **Ithaca College (Writing for Film, TV and Emerging Media) expects students to "own a copy of Final Draft, the industry-standard professional screenwriting software"; no alternative named; edu pricing with student ID.** [edge-026] Ithaca is also FD's showcase school for the FD + Yamdu educator webinar [fd-041].
- **UCLA Library's screenwriting guide lists Final Draft, Celtx, StudioBinder and Arc Studio as "a selected list of a few examples" and the library "does not provide an institutional license".** [edge-027] (updated 2026-12-11) → no requirement.
- **History: FD and Write Brothers "found the broad, non-professional market" by selling to universities and students, which a 2022 Humanitas history credits for their success over Movie Master.** [edge-046] → Education is a long-standing funnel into FD habit.
- Howard University publishes a "How to Request a Final Draft License" PDF (2025-04 path) but its text could not be extracted [edge-047]; Full Sail program pages (snippets: "Final Draft (Download)" in Project LaunchBox) blocked [edge-034][edge-036]. Not counted.
- **Contests take PDF, not FDX: Austin Film Festival entries need a "PDF script" and name no software (2017)** [edge-050]; Nicholl is PDF-only [use-227]. AFF's current FilmFreeway page was blocked [edge-048].
- **FD sponsors the pipeline: WGA East 2025 Fellowship (FD 13 to fellows)** [edge-033]; **Final Draft Awards (17th in 2022) and Big Break contest (>$100k prizes)** [edge-032][edge-028]. FD president from 2020, Shelly Mellott, came from Script magazine and Big Break (FD acquired Script's publisher in 2006). [edge-028]
- **Television Academy ties: a 2012 Academy session on "being a pro with FINAL DRAFT" run by FD's Director of Studio Relations** [edge-012]; **a 2014 Academy article calling FD "the top-selling scriptwriting software"** [edge-013].
- Gaps: USC, NYU, AFI, NFTS pages stating software requirements not found (query: "USC School of Cinematic Arts OR NYU Tisch OR AFI Conservatory screenwriting students software Final Draft requirement" returned only FD's own "used by USC, AFI…" claim, already logged as [fd-*] edu pages).

## Market share and adoption data

- **No new independent market-share data found.** The only survey-style figure remains Stephen Follows 2019 (FD 59%, Celtx 12%, MM Screenwriter 8%, WriterDuet 7%, Fade In 4%), inferred from PDF metadata of 12,309 Screencraft-submitted scripts (2016–18) plus a 2,128-writer survey; Humanitas (2022) restates it and notes research is "scant" and the sample non-random. [edge-046]
- **History of dominance: FD (1991, Mac; PC 1995) and Movie Magic Screenwriter were the two rival "industry standard" claimants by 1999; software had "fully penetrated" Hollywood by about 2003.** [edge-046]
- **Dominance persisted while features lagged: TechCrunch (2018) called FD a long-lived niche tool that had fallen behind the state of the art before FD11.** [edge-039] Mazin's 2014 "perilously close to being disrupted" quote is restated in [edge-046].
- Vendor superlatives only (no method given): "the number one screenwriting application in the world" (2020) [edge-028]; "31st year as the industry standard" (2022) [edge-032]; "used by 95% of film and television productions" (2022 interview intro) [edge-043].
- Rejected: a 2024 pzaz.tv "Screenwriting Statistics USA" page (search snippet: Scrivener 70.5%, FD 21.7% from "AI-driven audience profiling") — page 404'd, method not credible, not used. [edge-030] A second Follows URL resolved to the homepage. [edge-031]
- Gaps/queries tried: "screenwriting software survey percent writers use Final Draft WriterDuet Fade In 2024"; "Hollywood Reporter OR Variety OR Deadline "Final Draft" screenwriting software 2025 OR 2026" (no 2025–26 trade coverage of FD surfaced); Black List / Coverfly software data not found. Saturation: market-share line stopped after ~8 consecutive results with no new data.

## Cast & Crew ownership and integrations

- **Cast & Crew's homepage markets a script-to-cast path: "Go from script to cast with Final Draft, Backstage and Cast & Crew", connecting "screenwriting, talent discovery, casting, contracts and payments"; FD billed as "industry-standard software".** [edge-041]
- **No data integration is described: no API, sync or script feed from FD into Backstage, payroll or production accounting on the homepage** [edge-041] **or in the 2018 "It All Starts With The Script" post (FD "an integral part" of Cast & Crew's production-workflow push, no specifics)** [edge-042].
- **FD's SVP (2022): the potential of downstream script data was "a driving force in our acquisition by Cast & Crew"; FD is working to integrate with Cast & Crew's other production services — stated as a goal, not a product.** [edge-043] → Four years later the homepage still shows brand adjacency, not integration (inference from [edge-041]).
- Leadership: Shelly Mellott named FD president 2020-09-11; strategy framed as community resources plus prewriting and post-production tools. [edge-028] FD's former chief strategy officer now runs Scripto, a rival collaboration platform pitched as an "operating system" for scripted production. [edge-044]
- FD's scheduling export targets Entertainment Partners' Movie Magic Scheduling (.sex) [fd-119]; EP is a Cast & Crew payroll competitor [UNVERIFIED: background knowledge, no source opened in this slice] — so FD's production interchange runs through a rival's scheduler.
- Cast & Crew "Studio Release Notes" support section blocked (403). [edge-029] Gap: no 2024–26 Cast & Crew press release on FD pricing/Cloud/partnerships found (query: "Final Draft Cloud launch 2026 press release Cast & Crew"; "Cast & Crew Final Draft 2025 announcement").

## Counter-evidence (non-FD productions, PDF-is-standard)

- **PDF is the circulating standard for submissions and crews:** FD's own blog says submit PDF [edge-040]; contests require PDF [edge-050][use-227]; Scriptation annotates PDFs and revision packets are locked-page PDFs [edge-003][edge-001]; writers avoid sharing native files and coordinators circulate PDFs [edge-044].
- **Production tools accept non-FD inputs:** SetHero takes Fountain and PDF as well as FDX [edge-006]; WGA Registry takes any format [edge-011][edge-038].
- **A major streaming series credits a rival in vendor testimonials: Arcane's showrunner (Christian Linke) and head writer (Alex Yee) endorse Arc Studio for season-long collaboration and notes management** [edge-045] (T4, vendor-hosted; season and extent of use not stated).
- **New entrants target the coordinator's PDF/email chaos directly (Scripto, 2025)** [edge-044].
- **Education is not uniform:** Ithaca requires FD [edge-026]; UCLA Library lists four apps and licenses none [edge-027].
- Already in tasks 01–03: Mazin (Fade In) and August (Highland) rooms convert to FDX for the script supervisor [use-200].

## For tasks 5–6

- **Revision-stable data is a downstream pain point:** Filmustage built two-way sync to stop losing tags on re-import [edge-005]; Shot Lister cannot re-import revisions [edge-007]; Scriptation needs locked pages to carry notes [edge-003]. → Scene identities that survive renumbering, exported with the script, would help every downstream tool (idea; no product found offering it in this slice).
- **Coordinators track characters by hand:** animation coordinators maintain "series bible, character lists, and continuity records" [edge-020] and "cast lists with line counts" per draft [edge-021] → character tracking across drafts is a real chore (input to task 06 character-graph verdict).
- **TV-room boards:** Arc Studio's Showrunner Edition pitches a season/episode whiteboard with character, storyline and location notes beside the scripts, a script status dashboard and showrunner approval of tracked changes [edge-045] — a competitor already occupies "room board linked to scripts" (novelty check for task 06).
- **Draft comparison:** Scripto snapshots every few seconds and compares any two drafts; coordinators otherwise reconcile differently named PDF drafts by email; in late-night/variety, last-minute script changes can fail to reach the teleprompter/rundown [edge-044].
- **Template fidelity matters to crews:** Scriptation calibrates to FD's one-hour TV template and breaks on long FD scene headings [edge-001] → customapp's PDF output must match FD pagination and scene-number placement.
