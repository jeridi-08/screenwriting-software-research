# Final Draft — Publicly Mentioned Features

## Summary

- **Current version:** Final Draft 13.5.1 ("minor bug fixes"), dated 2026-11-16 in Apple's Mac App Store data[^fd-240] (Wikipedia says 2026-11-26[^fd-302]). Current installers are named `finaldraft1351Mac/Win.zip`[^fd-027][^fd-028]. FD13 launched 2024-01-09[^fd-244][^fd-138]. No FD14 was found in the release-note paths checked[^fd-139].
- **Platforms:** FD13 desktop for macOS and Windows[^fd-011]. Final Draft Cloud is a browser app with two parts, Writer (editor) and Vault (storage and sharing); it has been public since about February 2026, when the official channel published five Cloud videos on 2026-02-24[^fd-012][^fd-254][^fd-255]. Reader Mode gives invited reviewers free access[^fd-013]. Final Draft Go is a separate iPhone/iPad app, now v7.5.1 (2026-12-07)[^fd-239]. No Android, Linux or Chromebook version was found[^fd-114][^fd-241].
- **Pricing model:** two paths:
  - perpetual FD13 at $199.99 (list $249.99), with 2 computers signed in at once and no Cloud[^fd-014][^fd-011];
  - the Final Draft Suite subscription (FD13 + Cloud) at $99.99/yr (shown as $8.33/mo billed annually) or $16.99 monthly, with a 5-day trial[^fd-014][^fd-012][^fd-021].

  Go is sold as its own subscription[^fd-016].
- **Headline capabilities:**
  - automatic formatting with SmartType[^fd-010];
  - visual planning: Beat Board, Outline Editor, Structure Lines[^fd-010][^fd-103];
  - a deep production toolchain: WGA-colour revision sets, locked/A pages, omitted scenes, tagging, "eight customizable production reports" and a Movie Magic scheduling export[^fd-101][^fd-138];
  - Navigator 2.0 scene and character tables with inclusivity analytics[^fd-101];
  - host-based real-time collaboration[^fd-101];
  - text-to-speech table reads[^fd-101];
  - writing stats and streaks[^fd-105].
- **Catalogue:** 199 feature rows across the 12 taxonomy categories (AI: nothing found; positioning claims are in this summary), plus 3 rows found only in unofficial sources and 16 discontinued or changed items. They draw on 245 logged sources (192 T1). **No AI-branded feature was found.**
- **Documented limits worth noting:**
  - Cloud Writer has no Beat Board, Outline Editor, Revision Mode, Track Changes or Alts, and cannot open FDX files that contain them[^fd-112].
  - Desktop collaboration needs the exact same build and times out after about 20 minutes idle[^fd-101][^fd-111].
  - There is no Fountain import[^fd-119] and no right-to-left script support[^fd-127].
  - Vault is capped at 1 GB[^fd-112].
- **Positioning claims (not features):**
  - Homepage counters: "Used in 95% of Hollywood productions", 3 million+ writers, 197 countries, 93 languages[^fd-068]. Other pages give the country count as 60+[^fd-043] and 185+[^fd-044].
  - "The only screenwriting software to win an Engineering Emmy®" (2013)[^fd-010][^fd-064].
  - "#1-selling" screenwriting software[^fd-044][^fd-249].
  - Used by Netflix, BBC, Warner Bros and Sony Pictures[^fd-018].
  - Customisation pitched as unique to Final Draft[^fd-250].

## Method

- **Sources:** 245 sources were logged in `research/sources.csv` for task 01, all accessed 2026-12-16.
  - **By tier:** T1 192, T2 32, T3 9, T4 12.
  - **Used:** 199 are marked as used; 46 were dead ends or absence checks.
  - **Cited here:** 210 distinct sources (T1 165, T2 27, T3 7, T4 11).
- **Order of work (as the task required):**
  1. **finaldraft.com in the built-in browser.** 59 pages, with every tab, accordion, `<details>` FAQ and animated counter expanded.
  2. **Support material.** The knowledge base (read through its public Help Center JSON API), the FD13 Mac and Windows user guides plus the FD12 and FD10 Mac guides (as PDFs), and the release notes on `update.finaldraft.com` for FD10–FD13.
  3. **Other official channels.** The blog, Apple App Store data via the iTunes Lookup API, the official YouTube channel, and Cast & Crew press releases.
  4. **Third-party reviews (T2) and competitor comparison pages (T4).**
  5. **Reddit**, as the last resource.
- **Date range of sources:** content runs from FD9-era posts (c.2013–14[^fd-205]) and the 2016-02-02 acquisition release[^fd-243] to December 2026[^fd-239][^fd-318].
- **Dating rule:** blog display dates are not reliable. Most legacy posts on finaldraft.com show "September 5, 2025", which is the date the blog moved platforms, not when the post was written[^fd-200][^fd-204]. So this file dates features by the version a post names, or by T1 release notes. Point-release dates come from Apple's version history[^fd-138].
- **Inaccessible:**
  - **Knowledge base HTML:** kb.finaldraft.com pages returned HTTP 403 to WebFetch[^fd-107][^fd-108]. The JSON API was used instead[^fd-109][^fd-110], and the built-in browser was used for spot checks.
  - **App Store web pages:** returned HTTP 429[^fd-242]. The lookup API was used instead[^fd-239][^fd-240].
  - **Several T2 sites:** 403 or no body: Filmmaker Magazine[^fd-306], AWN[^fd-316][^fd-317][^fd-326], AppleInsider[^fd-336], Backstage[^fd-337], Softpedia[^fd-303], TechRadar[^fd-327], ZDNET[^fd-308], Top Ten Reviews[^fd-320] and Elite Content Marketer[^fd-339]. WriterDuet's comparison page renders only with JavaScript[^fd-304]. Highland's switching PDF was over 10 MB[^fd-332].
  - **Reddit:** entirely inaccessible this session:
    - old.reddit JSON redirected to a login wall[^fd-400][^fd-401][^fd-405];
    - www.reddit.com and api.reddit.com returned 403 or a JavaScript bot challenge, which was not bypassed[^fd-402][^fd-403][^fd-404];
    - WebFetch and WebSearch refuse reddit.com, and the built-in browser also refused it.

    **As a result, no Reddit-only features could be catalogued.** Eight candidate threads are queued in `research/notes/task01/threads_E.csv` for a later pass.
- **Platform key used in the tables:**
  - **Desktop** = Final Draft 13 for Mac and Windows; **Mac only** and **Win only** mark one-OS features.
  - **Cloud** = Final Draft Cloud in a browser (Writer + Vault, Suite only).
  - **Reader Mode** = free reviewer access to Cloud.
  - **Go** = Final Draft Go for iPhone/iPad.
- **Confidence (per the citation standard):**
  - **High:** a current T1 source confirms it (FD13 manual, FD13 release notes, current product, KB or App Store pages, 2024–26 official videos).
  - **Medium:** T1 for an older version only, or two independent T2 sources.
  - **Low:** a single T2/T3/T4 source.
- **Version column:** "Confirmed current" means a current T1 source (FD13, Cloud or Go as of 2026) documents the feature. "Publicly mentioned" means only an older or undated source does.

## Version timeline

| Version | Date | Headline additions | Sources |
|---|---|---|---|
| FD9 | Q1 2014 (KB) | New Navigator replaced the Scene Navigator; Retina; OS X Mavericks | [^fd-115][^fd-205] |
| FD10 | 2016-09-26 | Beat Board, Story Map, Structure Points, Alternate Dialogue, Collaboration (one typist at a time) | [^fd-204][^fd-137][^fd-113][^fd-313] |
| FD11 (11.0.0) | Q3 2018 (KB); Sept 2018 | "Real-Time Collaboration", Images, Beat Board improvements, Multilingual (Unicode), Tags, Night Mode | [^fd-115][^fd-131][^fd-312] |
| 11.0.2 / 11.1.x | 2019 (Inclusivity update reported 2019-04-29) | Character Traits, Inclusivity Analysis, Combine Files, move to previous revision set (11.0.2); Inclusivity Report (11.1.0); Speed View (11.1.3); dual dialogue in TTS (11.1.4) | [^fd-131][^fd-132][^fd-331] |
| FD12 (12.0.0) | 2021-04-12 (surprise early release) | Track Changes, ScriptNote enhancements, Beat Board Flow Lines and spell-check, PDF Import, Focus Mode, Outline Editor and Outline Elements, Beat Board collaboration | [^fd-130][^fd-245][^fd-314][^fd-341] |
| 12.0.2–12.0.8 | 2021–23 (undated notes) | Template Chooser with previews (12.0.2); Sprint Timer and VoiceOver (12.0.4); native Apple silicon per notes (12.0.5); Grammarly, JAWS, Voice Control (12.0.6); Chinese templates (12.0.8) | [^fd-130] |
| FD13 (13.0.0) | 2024-01-09 | Writing Stats, Typewriter, Midnight Mode, Emoji, Navigator 2.0, enhanced Outline Editor, Custom Color PDFs, Structure Lines, Custom Beat Views; email sign-in replaced Customer Numbers | [^fd-103][^fd-138][^fd-244][^fd-114] |
| 13.0.1 / 13.0.2 | 2024-01-24 / 2024-02-21 | Easy-Write template; Acts & Sequences (4 Acts) template | [^fd-103][^fd-138] |
| 13.1.0 | 2024-04-24 | Outline Editor ripple inserts and parent-only drag; Cast List panel; JAWS | [^fd-104][^fd-138] |
| 13.2.0 | 2024-08-14 | Custom Autocorrect; Navigator zoom; JAWS and VoiceOver | [^fd-105][^fd-138] |
| 13.2.2 / 13.2.4 / 13.2.5 | 2025-03-11 / 2025-06-11 / 2025-08-07 | Writing Streaks and "Keep Colors"; Track Changes performance; Screenplay for Beginners template | [^fd-105][^fd-138] |
| 13.3.0 | "Jan 29" (2026 inferred) | Templates: Single-/Multi-Cam for Beginners, Short Story, Prose Outline, Micro Drama, ReelShort Vertical Drama | [^fd-106][^fd-138] |
| Final Draft Cloud, Suite, Reader Mode | about February 2026 (official launch videos 2026-02-24) | Browser Writer + Vault, Suite subscription, free Reader Mode | [^fd-254][^fd-255][^fd-256][^fd-259][^fd-247] |
| 13.3.3 | "Jul 8" (2026 inferred) | Auto-hide right scene numbers | [^fd-106][^fd-138] |
| 13.5.0 | "Oct 21" (2026 inferred) | Netflix-approved Screenplay template; JAWS fixes; shortcut reads the element number aloud | [^fd-139][^fd-138] |
| 13.5.1 | 2026-11-16 (App Store) vs 2026-11-26 (Wikipedia) | Minor bug fixes | [^fd-240][^fd-139][^fd-302] |
| Final Draft Go 7.5.1 | 2026-12-07 | New Home Screen; improved Create Script sheet (first released 2023-05-04) | [^fd-239] |

## Features by category

### 1. Script formatting and writing

| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |
|---|---|---|---|---|---|
| Automatic screenplay formatting | Applies industry-standard margins, indents, flush-right transitions and pagination while typing. | Confirmed current (FD13, Go) | Desktop; Cloud; Go | High | [^fd-010][^fd-062][^fd-043][^fd-239] |
| Script elements | General, Scene Heading, Action, Character, Parenthetical (auto-inserts parentheses), Dialogue, Transition, Shot (paginates like a heading, unnumbered), Cast List, Outline elements. | Confirmed current (FD13 manual) | Desktop; Cloud (core elements) | High | [^fd-101][^fd-059][^fd-035] |
| Custom elements (Format > Elements) | Per-element Basic/Font/Paragraph settings: start new page, "Paginate As", next element on Return, shortcut, font, alignment, spacing, Space Before (up to 30), indents; core shortcuts fixed. | Confirmed current | Desktop (Win: Element Settings) | High | [^fd-101][^fd-122][^fd-237] |
| Apply a Template | Applies another template's element formatting to a whole existing script. | Publicly mentioned (undated blog) | Desktop | Medium | [^fd-237] |
| Enter/Tab element flow | Return inserts the next logical element; Tab cycles elements and adds a parenthetical after a cue; the status bar shows what Tab/Return will insert; typing INT./EXT. makes a heading. | Confirmed current | Desktop; Cloud | High | [^fd-101][^fd-147][^fd-059][^fd-035] |
| Go element switching | Elements bar on iPad; swipe to switch elements (from Go 7.2.0). | Confirmed current (Go 7.x) | Go | High | [^fd-239][^fd-116] |
| SmartType auto-complete | Builds lists of characters, extensions, scene intros, locations, times and transitions; "IN"/"EX" prompts INT./EXT.; lists editable, rebuildable, can be turned off. | Confirmed current | Desktop; Cloud; Go | High | [^fd-101][^fd-231][^fd-043][^fd-112][^fd-239] |
| SmartType options | Automatically Guess Next Character, Tab to Character Extension, sort characters by dialogue count, custom/alphabetical order, auto-position window, colour, custom heading separators. | Confirmed current (blog displayed 2025-10-17) | Desktop | High | [^fd-231][^fd-101] |
| Macros | Built-in key macros (INT., EXT., -DAY, CUT TO: …) with configurable element/transition, plus two fully custom macros. | Confirmed current | Desktop | High | [^fd-101] |
| Dual Dialogue | Side-by-side dialogue (Cmd+D Mac / Ctrl+Alt+D Win); click-to-edit; built-in Character/Dialogue elements only. | Click-to-edit added 12.0.2; confirmed current | Desktop; Cloud; Go | High | [^fd-101][^fd-122][^fd-130][^fd-112][^fd-036][^fd-118] |
| Alternate Dialogue ("Alts") | Stores unlimited alternative versions of a line, cycled with arrows ("x of y"); only the displayed alt prints; Scene Report can output all alts. | Introduced FD10; confirmed current | Desktop only (not Cloud Writer) | High | [^fd-101][^fd-213][^fd-204][^fd-111][^fd-112] |
| (MORE)/(CONT'D) handling | Automatic character continueds; optional scene-break (CONTINUED) with numbering; MORE/CONT'D wording editable (e.g. other languages). | Confirmed current | Desktop; Cloud; Go | High | [^fd-101][^fd-123][^fd-112][^fd-239] |
| Page-breaking rules | "Break Dialogue and Action at Sentences" (default on); scene headings and shots never orphaned. | Confirmed current | Desktop | High | [^fd-101][^fd-122] |
| Smart drag-and-drop | Dragged dialogue carries its character name, within and between scripts. | Confirmed current | Desktop | High | [^fd-101] |
| Context-aware paste | Pasted text is formatted by context; pasted beats become heading + action. Vendor warns that pasting from word processors can corrupt files. | Confirmed current (warning FD11-era) | Desktop | High | [^fd-101][^fd-225] |
| Text documents | Word-processor mode for Manuscript, Query Letter, Text Document, Text Outline, Treatment; reports open as editable text. | Confirmed current | Desktop | High | [^fd-101] |
| Template library and chooser | Categories: My Templates, Structure, Scripts, TV, Graphic Novels, Text. Save as Template; last-used becomes the default; chooser with previews. Claimed counts vary: "over 300", "dozens", 100+ (FD9). | Chooser previews 12.0.2; confirmed current | Desktop | High | [^fd-101][^fd-130][^fd-060][^fd-200][^fd-205] |
| Online template downloads | A free online template library described as "constantly updated". | Confirmed current | Desktop | High | [^fd-032][^fd-060] |
| Structure templates | File > New From Template > Structure: 3/4/5-act, Acts & Sequences, Save the Cat!, The Writer's Journey, Dan Harmon's Story Circle, Hauge 6-Stage, *The Z*, *135 Story*, ImmersivePlay. | FD12 list; FD13 confirmed | Desktop | High | [^fd-128][^fd-129][^fd-032][^fd-054] |
| Bundled script, TV, stage and comic templates | E.g. BBC Screenplay/TV/Taped Sitcom/2-Camera, Broadway Musical, Dramatists Guild stageplays, Podcast, Cole & Haag, Warner Brothers, US Screenplay (French/German/Spanish), Multi-/Single-Cam, Dark Horse, Image Comics, NYFA Comic Book. | FD12 bundled list; FD13 presence of each not individually confirmed | Desktop | Medium | [^fd-129][^fd-122][^fd-132] |
| Beginner and new-format templates | Easy-Write (13.0.1, updated 13.2.1); Acts & Sequences 4 Acts (13.0.2); Screenplay for Beginners (13.2.5, also in Cloud); Single-/Multi-Cam for Beginners, Short Story, Prose Outline (13.3.0). | FD13 point releases | Desktop; Cloud (Screenplay for Beginners) | High | [^fd-103][^fd-105][^fd-106][^fd-035] |
| Micro Drama and ReelShort Vertical Drama templates | Micro Drama has a centred, bold, underlined Episode element and three sample episodes; the vertical-drama template was developed with ReelShort. | Added 13.3.0 | Desktop | High | [^fd-106][^fd-228] |
| Netflix Screenplay template | Netflix-approved feature screenplay format in the Template Gallery. | Added 13.5.0 | Desktop | High | [^fd-139] |
| Series Bible template | Bible sections (Overview, Why This Why Now, World, Characters, pilot synopsis, five-season outlines) plus a pre-built season Beat Board with 13-episode cards. | In FD12 list; blog displayed 2026-07-02 | Desktop | High | [^fd-227][^fd-129] |
| Chinese templates and Japanese font | Chinese (Simplified/Traditional) templates; BIZ UDPMincho font for Japanese. | Added 12.0.8 | Desktop | Medium | [^fd-130] |
| Title page editor | Separate editor with a "Based On" placeholder; multiple title pages in Roman numerals; images; include/exclude when printing. Cloud PDFs always include it; Go supports multi-page title pages. | Images since FD11; confirmed current | Desktop; Cloud; Go | High | [^fd-101][^fd-221][^fd-057][^fd-112][^fd-239] |
| Images in scripts | Insert > Image or drag into script body, title page and Beat Board; under 1 MB recommended. Cloud Writer cannot open FDX files with images. | Introduced 11.0.0; confirmed current | Desktop | High | [^fd-131][^fd-214][^fd-057][^fd-112] |
| Emoji & Symbols | Emoji in scripts, beats, title pages and ScriptNotes; Windows has a built-in emoji/kaomoji/symbol picker, Mac uses the OS picker. | New in 13.0.0 | Desktop (picker differs by OS) | High | [^fd-103][^fd-101][^fd-102][^fd-034][^fd-300] |
| Spell check | Tools > Spelling with Check Capitalization, Check Repeated Words and automatic checking; uses the OS spell-checker and user dictionary. | Confirmed current | Desktop | High | [^fd-101][^fd-057][^fd-111] |
| Spell-check languages | Language can be switched. Lists conflict: a vendor page names 20+ dictionaries incl. Hindi, Tamil, Telugu, Bengali, Catalan; the Mac manual lists 12 (Danish…Turkish). | Confirmed current (lists conflict) | Desktop | High | [^fd-043][^fd-101][^fd-263] |
| Thesaurus | Tools-menu and right-click thesaurus (OS lookup on Mac). | Confirmed current | Desktop | High | [^fd-101][^fd-111][^fd-319] |
| Custom Autocorrect | On/off, add/remove entries, default US-English list (Mac: Settings; Win: Tools > Options). | Added 13.2.0 | Desktop | High | [^fd-105][^fd-111] |
| Grammarly integration | The Grammarly desktop client works inside Final Draft; Grammarly also works with Go. | Added 12.0.6; confirmed current | Desktop; Go | High | [^fd-130][^fd-101][^fd-102][^fd-239] |
| Format Assistant | Flags cues without dialogue, dialogue without a cue, consecutive speeches by one character, leading spaces, empty elements, extra blank lines; Fix/Ignore; optional pre-print scan. | Confirmed current | Desktop | High | [^fd-101][^fd-057][^fd-222] |
| Reformat tool / Change Element To | Steps through paragraphs to reassign element types by number key; context-menu Change Element To. The KB says keyboard reformat is Mac-only (Cmd+Opt+number), but an older blog gives Ctrl+Shift+number on Windows (conflict). | Confirmed current (Windows shortcut conflict) | Desktop (keyboard reformat Mac only per KB) | High | [^fd-101][^fd-122][^fd-222] |
| Rename Character | Renames a character in all elements, SmartType, Navigator and reports; cannot be undone. Called "Replace Character" in FD10–12; in FD13, renaming in the Navigator also updates the Beat Board. | Confirmed current | Desktop | High | [^fd-101][^fd-123][^fd-216][^fd-200][^fd-248] |
| Find/Replace | Match case, whole word, direction, search within chosen elements; Find Selection; faster Replace All (13.2.5). Cloud has Find; Go has no global Replace All. | Confirmed current | Desktop; Cloud (Find); Go (no Replace All) | High | [^fd-101][^fd-105][^fd-112][^fd-116] |
| Fonts and typography | Default Courier Final Draft 12pt; fonts per element or global (changes pagination); users can add fonts; Smart Quotes option. | Confirmed current | Desktop | High | [^fd-101][^fd-043][^fd-044][^fd-121] |
| Page layout and paper size | Margins; US Letter or A4 per file; line spacing Very Tight/Tight/Normal/Loose (100 pages → 90/95/100/107); ruler in inches only; portrait only. | Confirmed current | Desktop; Cloud and Go (Letter/A4) | High | [^fd-101][^fd-121][^fd-122][^fd-112][^fd-239] |
| Text styling | Bold, italic, underline, strikethrough, text and highlight colour, Toggle Case, alignment; Cloud has a hideable floating format toolbar and undo/redo. | Confirmed current | Desktop; Cloud | High | [^fd-101][^fd-279][^fd-036] |
| Appearance modes and custom colours | System/Day/Night/Midnight themes across page, SmartType, Navigator, Beat Board, Outline Editor; per-script page/text colours; "Custom Appearance". | Night 11.0.0; Midnight 13.0.0; confirmed current | Desktop; Cloud (Day/Night/Midnight); Go (Night) | High | [^fd-101][^fd-103][^fd-131][^fd-034][^fd-036][^fd-239] |
| Focus Mode | Distraction-free view hiding menu bar, toolbar, tab bar, ruler, Outline Editor and Navigator; full screen on Mac, maximised on Windows; Esc exits (12.0.5). | Introduced FD12; confirmed current | Desktop | High | [^fd-101][^fd-102][^fd-236][^fd-278][^fd-130] |
| Typewriter mode | Keeps the typing line fixed on screen with a Frame/Line/None indicator; position not adjustable. Manual says about a third of the way down; marketing says "centred". | New in 13.0.0 | Desktop | High | [^fd-101][^fd-103][^fd-200] |
| Full screen | Enter Full Screen (Ctrl+Cmd+F). KB says Focus Mode replaced FD9–11's full-screen toggle, yet the FD13 Mac manual still documents it. | Confirmed in FD13 Mac manual | Mac only | High | [^fd-101][^fd-111] |
| Invisibles | Shows paragraph marks and spaces. | Confirmed current | Desktop | High | [^fd-101] |
| Names Database | Built-in database of 90,000+ names. | Confirmed current | Desktop | High | [^fd-101] |
| Multilingual (Unicode) writing | About 90 languages via Courier Final Draft, Sans Mono CJK and Sans Devanagari fonts; no right-to-left or vertical scripts. Counts vary (93, 96 listed, "over 95"). | Introduced 11.0.0; confirmed current | Desktop; Go | High | [^fd-124][^fd-127][^fd-131][^fd-044][^fd-068][^fd-240][^fd-239] |
| Script length guidance | No hard page limit; KB advises keeping features near 140 pages and splitting longer files. | Confirmed current | Desktop | High | [^fd-123] |

### 2. Navigation and views

| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |
|---|---|---|---|---|---|
| Script views (Normal, Page, Speed) | Page View (default) shows page breaks; Normal and Speed views reduce them; the view is saved with the file. | Speed View 11.1.3; confirmed current | Desktop | High | [^fd-101][^fd-053][^fd-132] |
| Split panels | Split vertically or horizontally, Swap, Unsplit; each pane can show Script, Index Cards, Scene View or Beat Board. | Since FD10; confirmed current | Desktop | High | [^fd-101][^fd-209][^fd-334] |
| Index Cards view | Cards with Summary and Script sides, up to 9 across, custom font, colour per scene, drag to reorder; print to cards or paper. Fixed grid, one card per scene. | Confirmed current | Desktop | High | [^fd-101][^fd-274] |
| Scene View | One row per scene (heading, title, first lines of summary and action); drag to reorder; multi-select; insert new scene. | Since FD11; confirmed current | Desktop | High | [^fd-101][^fd-272] |
| Navigator 2.0 | Configurable multi-tab table (Script, ScriptNotes, Characters, Tags): add/rename/reorder tabs, choose columns, sort, filter, save filtered tabs, export any tab to CSV. | New in 13.0.0 | Desktop | High | [^fd-101][^fd-103][^fd-200][^fd-248][^fd-265][^fd-034] |
| Navigator Script tab | Columns for colour, intro, length (⅛ page), location, page, scene #, time, title, summary, tags, per-character presence, Character Arcs; cells edit the page; drag rows to reorder scenes (no undo). | New in 13.0.0 (merged old Scenes and Tags tabs) | Desktop | High | [^fd-101][^fd-248][^fd-034] |
| Navigator Characters tab | Per character: dialogue count, scenes, speaking/non-speaking scenes, highlight colour, TTS voice, traits; rename from here. | New in 13.0.0 | Desktop | High | [^fd-101][^fd-264] |
| Cast List panel | Shows the scene cast in Script tabs; add/edit/remove non-speaking characters. | Added 13.1.0 | Desktop | High | [^fd-104] |
| Navigator zoom | Zooms the Navigator table. | Added 13.2.0 | Desktop | High | [^fd-105] |
| Bookmarks | Insert > Bookmark (named from the first 32 characters), manage dialog, jump via Go To; up to 100 per script. | Confirmed current (100 limit from undated blog) | Desktop | High | [^fd-101][^fd-111][^fd-220] |
| Labels | Header labels across page ranges (e.g. act/scene for TV and plays); also used for per-page notes since footnotes are unsupported. | Confirmed current | Desktop | High | [^fd-101][^fd-121] |
| Go To | Jump by page, scene, paragraph type (e.g. a name only in Dialogue), bookmark, revision set or header label. | Confirmed current | Desktop | High | [^fd-101][^fd-233] |
| Document tabs and window tiling | Tab bar, Show All Tabs, Move Tab to New Window, Merge All Windows, tile left/right. | Confirmed current | Mac only | High | [^fd-101] |
| Arrange Open Documents | Puts open scripts side by side. | Confirmed current | Win only | High | [^fd-147] |
| Zoom | Slider, presets, Cmd+scroll without affecting pagination; option to disable trackpad zoom (Mac, 11.0.1); pinch zoom in Go. | Confirmed current | Desktop; Go | High | [^fd-101][^fd-131][^fd-239] |
| Customisable toolbar (Mac) | Add, remove, reorder items; icon/text display; shared across documents. Windows has its own customisable Quick Access Toolbar instead (next row). | Confirmed current | Mac (Windows equivalent below) | High | [^fd-101][^fd-010] |
| Ribbon and Classic View (Windows) | Ribbon by default; Classic View with menus and dockable toolbars; customisable Quick Access Toolbar. | Confirmed current | Win only | High | [^fd-102][^fd-147][^fd-279] |
| Customisable status bar | Page X of Y, scene number, Tab/Enter hint, revision mode, sprint timer, dictation, focus, appearance, zoom; right-click to toggle items. New to Mac in FD13. | FD13 (Mac); earlier on Windows | Desktop | High | [^fd-101][^fd-202] |
| Help > Search | Searches menus and the web. | Confirmed current | Desktop | High | [^fd-101] |
| Cloud Basic Navigator | Lists scenes in order; double-click jumps to the scene. | Cloud (2026) | Cloud | High | [^fd-112] |
| Go Scene Navigator | Scene navigation on iPhone. | Go 7.x | Go | High | [^fd-239] |
| Vault search and sort | Search across projects; sort by modified date. | Cloud (2026) | Cloud | High | [^fd-037] |

### 3. Story development and outlining

| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |
|---|---|---|---|---|---|
| Beat Board™ | Infinite free-form canvas of beats (title + body) for scenes, sequences, set pieces or character research; colour-coded; zoom and pan; new board from the Welcome screen. | Introduced FD10; confirmed current | Desktop only (not Cloud Writer) | High | [^fd-101][^fd-010][^fd-055][^fd-204][^fd-112] |
| Image beats | Drag a .png/.jpg onto the board or use "New Beat from Image". | Since FD11; confirmed current | Desktop | High | [^fd-101][^fd-214][^fd-207] |
| Custom Beat Views | Per beat: Title and Body, Title Only, or Body Only. | New in 13.0.0 | Desktop | High | [^fd-101][^fd-103][^fd-300] |
| Beat layout tools | Grid snapping; Make Column / Make Row / Cascade alignment; multi-select. | Confirmed current | Desktop | High | [^fd-101] |
| Flow Lines | Connect beats with plain, arrow, reverse-arrow or double-arrow lines in chosen colours; lines follow moved beats; dropping one beat on another can link them. | Introduced 12.0.0 | Desktop | High | [^fd-101][^fd-130][^fd-207][^fd-054] |
| Beat Board spell-check | Spell checking inside beats. | Added 12.0.0 (no FD13 mention) | Desktop | Medium | [^fd-130][^fd-341] |
| Beat ↔ script drag and boneyard | Drag a beat to the page (title → heading or Outline 1; body → action or summary) or "send to script"; drag script text onto the board and back; vendor suggests the board as a cut-scene boneyard. | FD11–13 | Desktop | High | [^fd-101][^fd-207][^fd-209][^fd-111] |
| Outline Editor™ | Horizontal lanes (e.g. Acts/Sequences/Scenes) above a non-editable Script Lane; beats placed at page positions and resizable from ½ to ⅛ page; zoom; location indicator. | Introduced FD12; enhanced 13.0.0 | Desktop only (not Cloud Writer) | High | [^fd-101][^fd-208][^fd-103][^fd-034][^fd-112] |
| Custom outline lanes | Add, rename, move, indent/outdent, convert and remove lanes with no stated limit; custom lane types become new Outline Elements. | 13.0.0 | Desktop | High | [^fd-101][^fd-252][^fd-262][^fd-201] |
| Parent–child beats and ripple insert | Moving an act moves its sequences and scenes; Option/Alt-drag moves a parent alone; ripple inserts shift later beats. | Hierarchy FD12+; modifier drag and ripple 13.1.0 | Desktop | High | [^fd-101][^fd-104][^fd-208] |
| Target script length | Default 120 pages; set to 100 to work in percentages; overlength shows red. | Confirmed current | Desktop | High | [^fd-101][^fd-208] |
| Beat Board ↔ Outline Editor sync | Beats sync both ways between the board and the lanes. | FD12+; confirmed current | Desktop | High | [^fd-034][^fd-054][^fd-208] |
| Outline Elements / Send Outline to Script | Outline paragraphs (Summary, Outline 1–3, Note) shown on the page, show/hide, convertible to script text; "Send to Script" renders lanes as outline paragraphs. | FD12+; confirmed current | Desktop | High | [^fd-034][^fd-053][^fd-101][^fd-341] |
| "1-2-3" Idea-to-Script workflow | Vendor-taught path: Beat Board → Outline Editor → page. | FD12/13 | Desktop | High | [^fd-034][^fd-250][^fd-101] |
| Idea to Draft tutorials | Help-menu tutorials (Screenplay, Series, Stage, Manuscript, Graphic Novel, Podcast) open a split Beat Board plus document with step-by-step prompts. | FD13 | Desktop | High | [^fd-202][^fd-101] |
| Structure Lines | Coloured margin lines showing which act, sequence and scene each paragraph belongs to; colours set from Outline Editor, Navigator or scene menu; hidden by default; optional in print/PDF. | New in 13.0.0 | Desktop | High | [^fd-101][^fd-103][^fd-251][^fd-034] |
| Scene summaries and titles | Summary cards sync with Summary paragraphs on the page; short title per scene; Send to Script turns a summary into action. | Confirmed current | Desktop | High | [^fd-101] |
| Scene colours | Colour scenes in Navigator, cards or Scene View (e.g. A/B/C stories, locations, characters). | Confirmed current | Desktop | High | [^fd-101][^fd-010] |
| Character Arcs column | Free-text note per character per scene in the Navigator. | FD13 (Navigator character arcs since FD9) | Desktop | High | [^fd-101][^fd-205] |
| ScriptNotes™ (desktop/Go) | Notes on a paragraph, selection or the whole script, with colour, category, clickable URLs; non-printing markers; ScriptNotes Navigator tab; side panel and timestamps (FD12). | FD11+; confirmed current | Desktop; Go (Cloud: see §5) | High | [^fd-101][^fd-212][^fd-234][^fd-116][^fd-239] |
| Tagging for writers | Custom tag categories for story analysis (storyline, function, emotion, clues/payoffs, themes) and character disposition (enemy/friend/neutral), shown as Navigator columns. | Confirmed current (KB 2025) | Desktop | High | [^fd-101][^fd-145][^fd-217][^fd-280] |
| Cloud project metadata | Projects carry title, genre, logline, synopsis and cover image, and hold drafts, outlines, notes and concept art. | Cloud (2026) | Cloud | High | [^fd-037][^fd-282] |

**Character profiles / bibles and location notes: nothing found.** No dedicated character-profile or location-notes feature was found in the 245 task-01 sources checked as of 2026-12-16 (site walk, FD10/12/13 manuals, KB, release notes, blog, third-party reviews). Final Draft's own advice is to keep character bios and actor photos on the Beat Board[^fd-058]. The nearest built-in tools are the Characters-tab traits and the Character Arcs column[^fd-101]. No third-party source checked describes one either[^fd-333][^fd-338]. A Story Map timeline existed in FD10–11; see "Discontinued or changed features".

### 4. Revision and production

| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |
|---|---|---|---|---|---|
| Revision sets | Revisions dialog: label/date, page colour, text style and colour, mark character; WGA West colour sequence preloaded; add/reorder/delete sets. | Confirmed current | Desktop; Go (switch sets) | High | [^fd-101][^fd-120][^fd-211][^fd-239] |
| Revision Mode, Mark/Clear Revised | Marks changed text with the active set; Clear Revised script-wide cannot be undone; revision marks in dual dialogue (12.0.6). | Confirmed current | Desktop; Go; not Cloud Writer | High | [^fd-101][^fd-120][^fd-130][^fd-016][^fd-112] |
| Revision display options | Show Active set, Collated, All sets, sets after the latest Full Draft, or None; page colour on revised pages only or full draft. | Confirmed current | Desktop; Go (Active/Collated, coloured pages) | High | [^fd-101][^fd-016][^fd-239] |
| Move to previous revision set | Reassigns revisions to an earlier set. | Added 11.0.2 | Desktop | High | [^fd-131][^fd-101] |
| Locked pages and A/B pages | Lock Pages, Lock "A" Pages, unlock; Locking Tools (Relock, Adjust, Edit Page Number, Lock New Page, Unlock Page); merged page numbers; not password security. | Confirmed current | Desktop; Go | High | [^fd-101][^fd-120][^fd-240][^fd-016] |
| Scene numbering | Number any element type (e.g. dialogue for animation); Keep Existing Numbers gives A/B scenes; left/right placement, font, edit, hide. | Confirmed current | Desktop; Go | High | [^fd-101][^fd-111][^fd-120][^fd-016] |
| Auto-hide right scene numbers | Hides right-side numbers that collide with long headings (off by default; per document). | Added 13.3.3 | Desktop | High | [^fd-106] |
| Omit Scene | Replaces a scene with "OMITTED" while keeping its text for viewing or restoring. | Confirmed current | Desktop; Go | High | [^fd-101][^fd-120][^fd-016] |
| Track Changes | Per-writer name and colour; accept/reject one or all; hover popover; toolbar navigation (12.0.6); works in collaboration; faster on large files (13.2.4). | Introduced 12.0.0 | Desktop only (not Cloud Writer) | High | [^fd-101][^fd-130][^fd-211][^fd-105][^fd-112] |
| Script Compare | Compares two scripts and produces a third "Changes" document (first script red, second blue). | Confirmed in FD13 manual (§1.12.10) | Desktop | High | [^fd-101][^fd-111] |
| Tags Mode (production breakdown) | Tag words/phrases (props, wardrobe, animals…) once or in every instance; link items to a character; Tag All Characters as Cast; Cmd/Ctrl+T. | Introduced 11.0.0; confirmed current | Desktop | High | [^fd-101][^fd-131][^fd-010][^fd-280][^fd-312] |
| Tag categories and Tags Navigator | Preset and custom categories with colour/underline style; import categories from another script; tag counts as Navigator columns. | Confirmed current | Desktop | High | [^fd-145][^fd-101][^fd-217] |
| Reports (overview) | Tools > Reports output editable documents; "eight customizable production reports"; also in Navigator tabs. Go has Cast, Scene and Location reports (sent by email). | Confirmed current | Desktop; Go (subset) | High | [^fd-101][^fd-138][^fd-260][^fd-016][^fd-116] |
| Scene Report | Scene number, intro, location, time, page, length in eighths; can include tags and all alts; sorts by production order (11.1.0). | Confirmed current | Desktop; Go | High | [^fd-101][^fd-120][^fd-111][^fd-132] |
| Location Report | Lists locations used in the script. | Confirmed current | Desktop; Go | High | [^fd-101][^fd-016] |
| Character Report | Dialogue by character; flags monologues over 100 words. | Confirmed current | Desktop | High | [^fd-101] |
| Cast Report | Speaking characters and the scenes where they appear without speaking. | Confirmed current | Desktop; Go | High | [^fd-101][^fd-342][^fd-016] |
| Script Report | Outputs only chosen elements (e.g. Shot only, as a shot list). | Confirmed current | Desktop | High | [^fd-101][^fd-111][^fd-342] |
| ScriptNote Report | Lists ScriptNotes; the only way to print them. | Confirmed current | Desktop | High | [^fd-101][^fd-121][^fd-212] |
| Statistics Report | Words, paragraphs, element percentages, character and scene stats, profanity count. | Confirmed current | Desktop | High | [^fd-101][^fd-342] |
| Tags Reports | Tags grouped by scene or by tag. | Confirmed current | Desktop | High | [^fd-101][^fd-217] |
| Inclusivity Report | Report form of the inclusivity analysis. | Added 11.1.0 | Desktop | High | [^fd-132][^fd-101] |
| Character sides | Prints only pages with a character's dialogue, optionally with the name atop each page. | Confirmed current | Desktop | High | [^fd-101][^fd-121][^fd-261] |
| Highlight Characters | Colours a character's name and dialogue on screen, in colour print and PDF; Go has Character Highlight for table reads. | FD9/10+; confirmed current | Desktop; Go | High | [^fd-101][^fd-238][^fd-016][^fd-239] |
| Non-speaking characters | Add non-speaking characters to a scene's cast (FD11.0.2 pane; 13.1.0 Cast List panel); remove them (12.0.2). | Confirmed current | Desktop | High | [^fd-101][^fd-218][^fd-130][^fd-104] |
| Cast List element | Auto-generated per-scene cast list for multi-cam scripts, ordered alphabetically, by appearance or custom. | Confirmed current | Desktop | High | [^fd-101] |
| Watermark | Prints text on every printed/PDF page; position, font and size fixed; cannot be removed from an exported PDF. No PDF password feature found. | Confirmed in FD13 manual (§1.11.4) | Desktop | High | [^fd-101][^fd-240][^fd-121] |
| Print options | Page/scene ranges, odd/even, revision set only, revised/unrevised pages, back-to-front, title page, keep colours, revision colours, sides, pre-print format scan. | Confirmed current | Desktop | High | [^fd-101][^fd-121][^fd-271] |
| Headers and footers | Placeholders for page, date, scene, label, active/collated revision, file name; first-page options; starting page number. Editable in Go and Cloud Writer. | Confirmed current | Desktop; Cloud; Go | High | [^fd-101][^fd-112][^fd-239][^fd-313] |
| Production-ready output | Vendor says scripts are structured so producers can break down, schedule and budget in external tools; no built-in stripboard, call sheet or budget found. | Confirmed current (claim) | Desktop | High | [^fd-010][^fd-043][^fd-333] |

### 5. Collaboration and sharing

| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |
|---|---|---|---|---|---|
| Real-time Collaboration (desktop) | Tools > Collaboration: host shares a single-use Session ID and admits guests; unlimited participants; share the script or Beat Board and switch views; each writer gets a colour bar and cursor. | FD10 (one typist at a time in FD10–11); simultaneous typing and Beat Board FD12+ | Desktop | High | [^fd-101][^fd-111][^fd-113][^fd-046][^fd-210][^fd-240] |
| Collaboration constraints | All participants must run the exact same build; FD13 works only with FD13; Page View only, no split; ~20-minute inactivity timeout; one session per user. | Confirmed current | Desktop | High | [^fd-101][^fd-111][^fd-113][^fd-046] |
| Collaboration chat and host controls | In-session chat with sound toggle; host Refresh resends the script; host saves anytime, guests save at the end. | Chat since FD10; confirmed current | Desktop | High | [^fd-101][^fd-210][^fd-334] |
| Collaboration security | Connection relayed via AWS; script not stored on any server; encrypted in transport; host controls entry. | KB updated 2024-06-18 | Desktop | High | [^fd-126][^fd-210] |
| Final Draft Cloud Writer | Browser editor: autosave to Vault, floating toolbar, SmartType, dual dialogue, title page, ScriptNotes with replies, header/footer, Mores/Continueds, Letter/A4, themes, Find, Basic Navigator, PDF export, PDF→FDX import. | Cloud (official videos 2026-02-24) | Cloud (Chrome, Edge, Safari, Firefox) | High | [^fd-112][^fd-035][^fd-036][^fd-256][^fd-257] |
| Cloud Writer limits | Cannot open FDX with Track Changes, Revisions, Alts, Omitted Scenes, Locked Pages, Tags or images; needs FDX last saved in FD13; Beat Board, Outline Editor, Revision Mode, Track Changes and Alts are desktop-only. | Cloud (2026) | Cloud | High | [^fd-112] |
| Vault cloud storage | Projects and sub-projects (any file type) with cover images; upload, download, move, rename, trash (30-day retention); 1 GB included, no way to buy more; 30 days to retrieve files after a subscription ends. | Cloud (2026) | Cloud | High | [^fd-037][^fd-012][^fd-112][^fd-259] |
| Vault Sync utility | Desktop app that syncs a local "Final Draft Vault" folder: Smart Sync, pause/resume, conflict handling; upload-only by default, optional two-way; encrypted in the cloud, not locally. OS minimum conflicts: Windows 11+ (product page) vs Windows 10+ (KB); macOS 12+. | Cloud era (2026) | Desktop ↔ Cloud | High | [^fd-031][^fd-112][^fd-282] |
| Cloud sharing and roles | Share a file or project via Address Book/email as Editor (edit, download, print) or Reviewer (view + ScriptNotes only); non-subscribers can only be Reviewers; "Shared With Me" list. | Cloud (2026) | Cloud; Reader Mode | High | [^fd-037][^fd-038][^fd-112][^fd-146] |
| Cloud ScriptNotes | Margin icon, author and timestamp, threaded replies, labels addressed to roles (e.g. "Director"); edit/delete by creator or owner; not exported to PDF. | Cloud (2026) | Cloud; Reader Mode | High | [^fd-036][^fd-038][^fd-258] |
| Reader Mode | Free, invite-only view-and-comment access to Cloud scripts; no editing; no credit card; account required (18+). | Cloud (2026) | Reader Mode (Chrome, Firefox, Safari, Edge) | High | [^fd-013][^fd-246] |
| Cloud version history and Snapshots | Automatic hourly versions when a file changes (can be turned off) plus named Snapshots; owners restore. Not in FD13 desktop or Go. | Cloud (2026) | Cloud only | High | [^fd-112] |
| Encrypted storage / AI-scraping protection | Cloud storage is encrypted and marketed as protecting scripts "from AI scraping". | Cloud (2026) | Cloud | High | [^fd-282][^fd-206] |
| Auto-Save (desktop) | On by default, every 15 minutes after ~10 s idle, optional prompt. | Confirmed current | Desktop | High | [^fd-101][^fd-010] |
| Backup and Auto-Backup | File > Backup makes a timestamped copy; Auto-Backup on every save to a relocatable folder (cloud folder, external drive, NAS). Limits conflict: FD13 manual 1,000 default / 10,000 max; FD12-era blog 100 / 1,000. | Confirmed current (limits conflict) | Desktop | High | [^fd-101][^fd-281][^fd-223] |
| Local-file model | "Final Draft does not store your files": desktop FDX files live on the user's machine. | FD12-era blog | Desktop | Medium | [^fd-223] |
| Go file sync | Save locally or sync via iCloud, Dropbox, OneDrive, Box and iOS Files; the Files browser needs a local copy to work offline. | Go 7.x | Go | High | [^fd-016][^fd-239][^fd-219][^fd-116] |
| Shared-network file locking | On a shared network, only the first user to open a file can save it. | Confirmed current | Desktop | High | [^fd-101] |
| Enterprise remote collaboration | "Remote Collaboration" for writers' rooms, pitched with enterprise licences. | 2026 landing page | Desktop (site licence) | High | [^fd-051] |

**Cloud real-time co-editing: not confirmed.** No KB article read states that two Cloud users can edit at the same moment. Cloud collaboration is described as sharing plus ScriptNotes, i.e. asynchronous[^fd-146][^fd-282].

### 6. Import and export

| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |
|---|---|---|---|---|---|
| FDX native format | XML-based .fdx (since FD8) plus .fdxt templates; cross-platform; "WGAW-preferred file format"; read and written by Fade In, Highland and others. | Confirmed current | Desktop; Cloud (FD13-saved FDX); Go (FD8+ FDX) | High | [^fd-015][^fd-101][^fd-033][^fd-343][^fd-344][^fd-116] |
| Legacy and text import | Opens FD5–7 .fdr/.fdt, FCF, TXT and RTF (prompted to open as "Script or Text"). | Confirmed current | Desktop | High | [^fd-101][^fd-119][^fd-225] |
| PDF Import | Converts text-based PDFs (not scans) into editable scripts, assigning elements and the title page; Word/Pages scripts go via PDF. | Introduced FD12; confirmed current | Desktop; Cloud ("Import to Script") | High | [^fd-101][^fd-119][^fd-275][^fd-046][^fd-112][^fd-203] |
| Text, HTML and RTF export | Export > Script as HTML, RTF (loses scene numbers, headers, A pages, notes, revisions), Plain Text, Text with Layout; also FDXT and FCF. | Confirmed current | Desktop | High | [^fd-101][^fd-119] |
| Scheduling Export (.sex) | Export for EP/Movie Magic Scheduling (number scenes first); tags travel only via .sex; MMS 5+ can import FDX directly but without tags; Synopsis tag flows to the stripboard. | FD11–13 | Desktop | High | [^fd-101][^fd-119][^fd-120] |
| Avid Script-Based Editing export | Exports a .txt for Avid script-based editing. | Confirmed current | Desktop | High | [^fd-101][^fd-119] |
| Tab-Delimited Dialogue export | Exports dialogue as tab-delimited text. | Confirmed current | Desktop | High | [^fd-101][^fd-119] |
| Save as PDF | Title-page toggle, Keep Colors, optional revision colours; Windows uses Microsoft Print to PDF, and images or emoji inflate file size there. | Confirmed current | Desktop; Cloud; Go | High | [^fd-101][^fd-057][^fd-119][^fd-121][^fd-112][^fd-239] |
| Custom Color PDFs | PDFs keep Night, Midnight or custom theme colours. | New 13.0.0; "Keep Colors" enhanced 13.2.2 | Desktop | High | [^fd-103][^fd-105][^fd-034][^fd-200] |
| Beat Board PDF export | Exports the Beat Board as a PDF. | FD11–13 | Desktop | High | [^fd-101][^fd-119][^fd-207] |
| Cards/Scene View print and CSV export | Index cards and Scene View print to PDF; any Navigator tab or inclusivity data exports to CSV. | FD13 | Desktop | High | [^fd-101][^fd-119][^fd-200] |
| Combine Files | Merges FDX scripts and adds a title page listing each script and its start page. | Added 11.0.2 | Desktop | High | [^fd-101][^fd-131] |
| Cloud upload, download and conversion | Upload any file to Vault and download it; Cloud converts PDF → FDX; other formats must be converted in FD13 desktop first. | Cloud (2026) | Cloud | High | [^fd-035][^fd-037][^fd-112] |
| Go file formats | Opens FDX only (FD8+; not FDR, RTF, DOC, TXT, HTML or PDF); exports PDF; sends FDX and reports by email. | Go 7.x | Go | High | [^fd-116][^fd-118][^fd-119][^fd-239] |
| Trial file compatibility | Files edited during the Suite trial open in older Final Draft versions. | Current (2026) | Desktop | High | [^fd-021] |

**Not found:** no direct .fountain or .spmd import (the KB says to use FDX or plain text from Fountain apps)[^fd-119]. No Celtx, Movie Magic Screenwriter, DOCX or Word import is named in the FD13 manual or the KB import list[^fd-101][^fd-119].

### 7. Audio and accessibility

| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |
|---|---|---|---|---|---|
| Text-to-speech table read | Speech Control toolbar; Assign Voices (Characters, Narrator elements, Actors: voice, pitch, speed); OS voices; Read Along; voices also set in the Navigator Characters tab; dual dialogue read since 11.1.4. | FD11 or earlier; confirmed current | Desktop | High | [^fd-101][^fd-102][^fd-111][^fd-132][^fd-264][^fd-268] |
| Dictation and speech commands | macOS dictation with spoken commands ("return", "tab", "new paragraph… scene heading", punctuation, undo/redo); commands English only; status-bar toggle. | FD11+; confirmed current | Mac only (no Windows chapter) | High | [^fd-101][^fd-111][^fd-202][^fd-270][^fd-102] |
| VoiceOver support | Mac screen-reader support in the script editor. | 12.0.4; enhanced 13.2.0 | Mac only | High | [^fd-130][^fd-105] |
| Voice Control support | Works with macOS Voice Control. | Added 12.0.6 | Mac only | Medium | [^fd-130] |
| JAWS support | Windows screen-reader support; Ctrl+Shift+. reads the current element number aloud (13.5.0). | 12.0.6; enhanced 13.1.0, 13.2.0, 13.5.0 | Win only | High | [^fd-130][^fd-104][^fd-105][^fd-139] |
| Accessibility conformance report (VPAT) | Only an FD12 VPAT (2022-09-29) exists: WCAG 2.1 A/AA "partially supportive"; most content not reachable by screen readers; user guides not tagged. None found for FD13, Cloud or Go. | FD12 (2022) | Desktop | Medium | [^fd-042] |
| Easy-Write template | Accessibility template made with TAPE Community Music and Film: plain prompts ("Who's speaking?"), Easy Read font, colour-coded elements. | Promised for FD12; shipped 13.0.1, updated 13.2.1 | Desktop | High | [^fd-229][^fd-103][^fd-105] |
| Dyslexia and cursor guidance | KB guidance on using the third-party OpenDyslexic font (not guaranteed) and a non-blinking cursor via OS settings. | Confirmed current (KB) | Desktop | High | [^fd-123][^fd-147] |
| Go keyboard and Universal Control | Bluetooth keyboard support and Universal Control with a Mac. | Go 7.x | Go | High | [^fd-239] |

Zoom, dark modes and Focus Mode are listed under categories 1–2.

### 8. Productivity and analysis

| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |
|---|---|---|---|---|---|
| Writing Stats and Goals | Graphs of words, pages or time by day/week/month/year; page/word/time goals with green/amber/grey indicator; inactivity timeout 3–60 min; data stays private unless shared. | New in 13.0.0 | Desktop | High | [^fd-101][^fd-103][^fd-010][^fd-200] |
| Writing Streaks | Current and longest streak in the Welcome window (hideable); peak days and times; more stats insights. | 13.2.2 | Desktop | High | [^fd-105][^fd-111][^fd-200][^fd-300] |
| Sprint Timer | Countdown (default 25 min, range 1–999) or stopwatch; pause/resume; session stats; share to Twitter/social media. | 12.0.4 | Desktop | High | [^fd-101][^fd-130][^fd-010] |
| Scene length and script timing | Scene length in eighths (Navigator, Scene Report); line-spacing presets to manage page count; Outline Editor target length. | Confirmed current | Desktop | High | [^fd-101][^fd-120][^fd-122] |
| Character screen time and interactions | Navigator 2.0 is marketed as tracking screen time and "how often different characters interact". The manual documents per-scene presence columns and counts, not an interaction matrix. | 13.0.0 | Desktop | High | [^fd-034][^fd-264][^fd-138][^fd-101][^fd-300] |
| Character Traits and Inclusivity Analysis | Traits (Age, Disability, Ethnicity, Gender, Occupation, Orientation, Role, custom); charts of characters/dialogue/scenes by up to two traits; "Scenes with N or more characters who are…" query; sunburst chart; made with the Geena Davis Institute. | 11.0.2; confirmed current | Desktop | High | [^fd-101][^fd-131][^fd-111][^fd-331][^fd-034] |

The Statistics Report and Character Report under category 4 also give dialogue, profanity and monologue counts.

### 9. Platforms, pricing and licensing

| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |
|---|---|---|---|---|---|
| macOS desktop | FD13 needs macOS 12 Monterey+ per the product page and KB; the Mac App Store listing says 10.15+ (conflict). Runs on Apple silicon. | Current (2026) | Mac | High | [^fd-011][^fd-114][^fd-115][^fd-138][^fd-240] |
| Windows desktop | Intel/AMD. Windows 11+ per product page, FAQ and KB table, but the KB requirements article says Windows 10+ with best-effort support after 2025-10-14 (conflict). No S mode, Chromebook or Linux. | Current (2026) | Win | High | [^fd-011][^fd-015][^fd-115][^fd-114] |
| Mac App Store edition | FD13 sold in the Mac App Store at $199.99 (seller: Cast & Crew Production Software); reinstall via purchase history. | Listed since 2024-01-09; 13.5.1 | Mac | High | [^fd-240][^fd-138][^fd-114] |
| Final Draft Cloud (web app) | Browser access to Writer + Vault from desktop, tablet or phone; sold only inside the Suite. | Public since ~Feb 2026 (inferred from official videos) | Cloud | High | [^fd-012][^fd-254][^fd-255][^fd-112][^fd-247] |
| Final Draft Go (iOS app) | Separate subscription app for iPhone/iPad (iOS 16+, English/Spanish), v7.5.1. Its own page shows two prices ($3.99/mo or $19.99/yr, and $1.99/mo or $9.99/yr); third parties give $1.99/$9.99. The features page calls it "iPhone only". | Current (2026-12-07) | Go | High | [^fd-016][^fd-239][^fd-010][^fd-301][^fd-333] |
| Go limitations | No Mac version; 10 undo levels on iPad (desktop unlimited); no ruler or element settings; no global Replace All; iOS autosave after ~10–12 s idle; periodic online subscription check. | Current (KB) | Go | High | [^fd-117][^fd-118][^fd-116] |
| Perpetual FD13 licence | $199.99 one-time (list $249.99); Cloud not included; 30-day money-back. | Current pricing | Desktop | High | [^fd-014][^fd-011][^fd-338] |
| Activation and sign-in | Unlimited installs on the owner's computers; 2 signed in at once (Mac/Win mix); email + password (MFA possible), no Customer Number; Help > Sign Out moves a seat; not shareable. | FD13 | Desktop | High | [^fd-015][^fd-046][^fd-114] |
| Reader Mode on unactivated desktop | Signed-out or unactivated installs open FDX files read-only. | FD13 | Desktop | High | [^fd-114] |
| Final Draft Suite subscription | FD13 desktop + Cloud for $99.99/yr ("as low as $8.33/month") or $16.99 monthly; annual refundable within 7 days of first charge; renewals non-refundable. | Current (2026) | Desktop + Cloud | High | [^fd-014][^fd-012][^fd-048] |
| Free trial | 5-day Suite trial: one per customer, one computer at a time, "no functional limitations", auto-converts to paid (FAQ says to annual). | Current | Desktop + Cloud | High | [^fd-021][^fd-125][^fd-112] |
| Upgrade pricing | For owners of any earlier version; a full install. Product page says $99.99 (was $129.99); a hidden pricing-page block says $79.99 (conflict). | Current | Desktop | High | [^fd-017][^fd-014][^fd-114] |
| Education, military and first-responder editions | Educational $99.99 (verification required, no Cloud); Military and First Responder $129.99 each; 2 activations. | Current | Desktop | High | [^fd-020][^fd-022][^fd-023] |
| Site licences | Studios & Production and Schools & Non-profits: multi-seat FD13 with upgrades and support, yearly auto-renewal. $365.36 shown at a 3-seat default (min 3, max 1,000), unclear whether per seat; 130+ seats by quote. | Current | Desktop (site licence) | High | [^fd-014][^fd-015][^fd-018][^fd-019][^fd-065] |
| Writers Guild discount | Discount available by contacting sales. | Current | Desktop | High | [^fd-014][^fd-015] |
| Offline use | Desktop needs internet only to download, sign in and sign out; Go's Files browser needs a local copy offline. | Current | Desktop; Go | High | [^fd-015][^fd-114][^fd-219] |
| Free point updates | Help > Check for Updates; updates are free within a major version. | Confirmed current | Desktop | High | [^fd-101] |
| Support and supported versions | KB, email and live chat Mon–Fri 8:30–5:30 PT, registered users only (one learn page also mentions phone: conflict). Supported: Cloud, FD13, FD12, FD11, Go. | Current | All | High | [^fd-047][^fd-024][^fd-062][^fd-101] |
| Self-service activation reset | Reset tool for FD11/FD12 licences. | Current | Desktop (FD11/12) | High | [^fd-024] |

### 10. AI and assistive features

**Nothing found.** No AI-branded writing, analysis or generation feature appears in any of these:

- the 59 official site pages walked (features, FD13, Suite/Cloud, pricing, FAQ, Go, quick-start guides, learn pages, VPAT, EULA)[^fd-010][^fd-011][^fd-012][^fd-034];
- the FD13 Mac and Windows manuals[^fd-101][^fd-102];
- release notes 13.0.0–13.5.1[^fd-103][^fd-104][^fd-105][^fd-106][^fd-139];
- the KB sections read[^fd-111][^fd-112];
- the App Store listings[^fd-239][^fd-240];
- the FD13 launch press release[^fd-244];
- 2026 competitor reviews of FD13[^fd-333][^fd-338][^fd-335].

The only AI-related claims are:

- **Protective:** Cloud storage is marketed as protecting scripts "from AI scraping"[^fd-282].
- **About a partner:** Yamdu, a production tool, calls itself "cloud- and AI-native"[^fd-041].
- **Unconfirmed integrations:** a trade article's claim of Cloud "APIs and MCP connections" appears in the unofficial table below[^fd-247].
- **Unreliable third-party listing:** see Limitations.

Final Draft's non-AI assistive tools are SmartType, Format Assistant, Reformat, Custom Autocorrect, Grammarly integration and OS dictation and TTS (categories 1 and 7).

### 11. Ecosystem and integration

| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |
|---|---|---|---|---|---|
| Yamdu production workflow | An educator webinar shows FD scripts flowing into Yamdu (third-party) for breakdown, scheduling, budgeting and call sheets. | 2026 webinar | Desktop + third-party | High | [^fd-041] |
| Script registration links | File > Register Script opens the WGA registry; partners: WGAW Registry, WGAE online registration, Script Vault (UK), RightsClick discount. | Confirmed current | Desktop | High | [^fd-101][^fd-033] |
| Get Notes | File-menu link to paid WeScreenplay coverage of a finished script. | FD13 | Desktop | High | [^fd-101][^fd-202] |
| Official learning resources | Quick Start guides (Cloud guides + 21 FD13 videos), webinars, Learn articles, KB, official YouTube channel (FD13 videos 2024-01-09; Cloud series 2026-02-24; how-to shorts Dec 2025–Jan 2026). | Current | All | High | [^fd-034][^fd-039][^fd-024][^fd-249][^fd-254][^fd-255] |
| In-app tutorials and sample project | Help > Learn tutorial videos; sample project *Tangle & Moss* in Outline, Script and Shooting Script stages. | FD13 | Desktop | High | [^fd-101] |
| Submit Feedback | In-app channel for feature requests. | FD13 | Desktop | High | [^fd-101] |
| Site-licence administration | Invite users, add/replace administrators; centralised remote deployment and "Recycle Seats"; SSO and computer-lab guidance (sign in after each reimage; VPN may block sign-in). | Current | Desktop (site licence) | High | [^fd-018][^fd-051][^fd-110][^fd-148] |
| Production-staff use of Beat Board and tags | Parent company pitches the Beat Board to producers, directors and DPs for budget notes, shot lists and storyboard images, and tags for export to scheduling. | 2021 (FD12) | Desktop | Medium | [^fd-342] |
| Big Break contest | Vendor-run screenwriting contest (a community offering, not a software feature). | Current | — | High | [^fd-064] |

Integrations covered elsewhere: Movie Magic/EP Scheduling and Avid exports (§6); Grammarly (§1); iCloud/Dropbox/OneDrive/Box for Go (§5); partner templates from ReelShort, TAPE and Netflix (§1). **No plugin, scripting or automation API** is documented in the FD13 manuals[^fd-101][^fd-102].

### 12. Positioning claims

These are not features. Per the inventory skill, they are listed with citations in the Summary ("95%", Engineering Emmy, "#1-selling", studio users, customisation). Variant wordings are compared under Limitations.

## Features mentioned only by unofficial sources

| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |
|---|---|---|---|---|---|
| "Character Navigator" tracking arcs and relationships | A 2023 comparison review says FD has a Character Navigator that "tracks character arcs and relationships". No FD source uses this name or describes relationship tracking. | Publicly mentioned 2023, no version | Desktop | Low | [^fd-307] |
| Final Draft Cloud APIs and MCP connections | A Nov 2026 trade article says Cloud has "APIs and MCP connections", with integrations such as Yamdu planned. Not found in any T1 source. [UNVERIFIED] | Publicly mentioned 2026-11-23 | Cloud | Low | [^fd-247] |
| Bechdel-style scene tests | Deadline (2019) describes Inclusivity Analysis as including Bechdel-style tests. The manual describes a trait-based scene query, not a named Bechdel test. | FD11 update, 2019 | Desktop | Low | [^fd-331] |

**Why these may be unreliable:**

- Bloop is a 2023 review with no version stated.
- The MCP claim comes from a single trade article that profiles companies' pipelines.
- The Deadline piece is news copy written at announcement.

**Competitor claims that T1 sources contradict:** these are not listed as missing features.

- Arc Studio (Feb 2026) says FD has no browser access and no device syncing. That is false for Suite customers, who get Cloud and Vault Sync. It is true only for the perpetual licence[^fd-305][^fd-012][^fd-031].
- FinalBit (Jun 2026) says FD has no real-time co-writing. The FD13 product pages and manual contradict this[^fd-335][^fd-010][^fd-101].
- StudioBinder (Dec 2026) says FD has "no subscription" and a 30-day trial. Both are contradicted by the Suite and its 5-day trial[^fd-318][^fd-012][^fd-021].

**Absence claims from competitors, consistent with T1:**

- No stripboards, call sheets, budgeting or built-in scheduling[^fd-333][^fd-338][^fd-323][^fd-335].
- Upgrades are not included with the perpetual licence[^fd-305][^fd-323].

## Discontinued or changed features

| Feature / product | What changed | Evidence | Sources |
|---|---|---|---|
| Story Map | Page-goal timeline bar (structure points as squares, beats as diamonds, target length with red overflow) introduced FD10, documented for FD11. It appears to have been replaced by the Outline Editor in FD12. This is an **inference**, not an announcement. | FD10 manual has a Story Map chapter; FD12 and FD13 Mac manuals have none. The FD13 Windows manual still mentions it once, in the Night Mode paragraph (stale text; no chapter). A KB video still covers "FD11 Story Map"; a 2023 review still lists it. | [^fd-204][^fd-277][^fd-137][^fd-135][^fd-101][^fd-102][^fd-111][^fd-307] |
| Structure Points | FD10–11 term for page goals on the Beat Board/Story Map. No longer used. FD13's **Structure Lines** is a different feature (coloured margin lines). | Absent from FD13 marketing lists and manual | [^fd-137][^fd-313][^fd-200][^fd-103] |
| Scene Navigator → Navigator → Navigator 2.0 | FD9 replaced the Scene Navigator with the Navigator. FD13 merged the old Scenes and Tags tabs into the Script tab. | Vendor posts | [^fd-205][^fd-248] |
| Collaboration model | FD10–11 allowed only the person "in control" to type; simultaneous typing and Beat Board sharing came in FD12. Cloud (2026) adds asynchronous sharing; desktop sessions remain peer-hosted. | KB; FD11 release notes call FD11's version "Real-Time Collaboration" (likely real-time viewing) | [^fd-113][^fd-137][^fd-131][^fd-210][^fd-282] |
| Customer Number activation | Replaced in FD13 by email + password sign-in ("Customer Numbers and activation / deactivation are no longer part of the process"); new store since 12 Dec 2023. | FAQ and KB | [^fd-015][^fd-114] |
| Replace Character → Rename Character | Renamed in FD13; same function. | Manual and KB | [^fd-101][^fd-123] |
| Mac full-screen toggle → Focus Mode | KB says FD12/13 use Focus Mode instead of FD9–11's full screen, yet the FD13 Mac manual still documents Enter Full Screen. | Conflict noted | [^fd-111][^fd-101] |
| Final Draft Tagger → Tags Mode | The separate Tagger product was folded into FD11 as Tags Mode. Single sponsored source; no KB article on Tagger (see Limitations). | T2 sponsored article; T1 release notes show Tags in 11.0.0 | [^fd-312][^fd-131] |
| Final Draft Writer and Final Draft Reader (iOS) | Older iPhone/iPad apps (Writer: SmartType, reports, ScriptNotes, coloured revisions, Dropbox; Reader: free) named in the 2016 acquisition release. Neither is in the seller's current US App Store catalogue. "Final Draft Writer" now names the Cloud web editor. | No discontinuation notice found | [^fd-243][^fd-232][^fd-276][^fd-226][^fd-334][^fd-241][^fd-112] |
| Final Draft Mobile → Final Draft Go | Videomaker reports the rename at FD13's launch (Jan 2024). The Go listing's first-release date is 2023-05-04. The KB still keeps separate "FD Mobile" and "FD Go/Mobile" sections and treats them as parallel apps. Users reportedly resented the move from one-time purchase to subscription; this is seen only in unopened snippets, **[UNVERIFIED]**. | T2 + T1 KB | [^fd-301][^fd-239][^fd-117][^fd-118] |
| Easy Write template | Announced for FD12 users "later this year"; release notes show "Easy-Write" shipping in 13.0.1 and updated in 13.2.1. Whether it ever reached FD12 is unconfirmed. | Blog vs release notes | [^fd-229][^fd-103][^fd-105] |
| Trial length | 60-day trial in the FD11/FD12 era (PDF allowed from 11.1.3), with a 30-day FD12 trial also promoted. Now a 5-day Suite trial. | Release notes, blog, KB | [^fd-132][^fd-341][^fd-278][^fd-125][^fd-021] |
| FD10 and FD9 support | FD10 tech support ended 2025-02-01 and activation 2025-06-30 (the support statement says FD10 support ended 30 June 2025). Installers withdrawn. FD9 is unsupported. | KB and support statement | [^fd-115][^fd-136][^fd-140][^fd-047][^fd-067] |
| Boxed/CD upgrades | Discontinued "many years ago". | KB | [^fd-140] |
| Licensing model messaging | FAQ still says "We are not subscription-based", although the Suite is a subscription. FD11–13 perpetual licences are unchanged by the Suite. | Stale copy | [^fd-015][^fd-282] |
| Historic pricing | FD10 $249.99 (upgrade $100); FD11 $169.99 launch / $249.99 list (upgrade $79.99); FD12 $199 / $99 edu / $79 upgrade; FD13 $199 / $99 upgrade at launch. | Third-party launch coverage | [^fd-313][^fd-312][^fd-341][^fd-301] |

**CollaboWriter:** not found in the KB or any other source checked, so it is not listed as a discontinued feature (absence check in Limitations).

## Limitations

- **No Reddit evidence.** Every route to Reddit was blocked this session: login wall, 403, bot challenge, tool refusal[^fd-400][^fd-401][^fd-402][^fd-403][^fd-404][^fd-405]. Mirrors were not used, per the browser playbook. Community-only features, user corrections of official claims, and Story Map removal as seen by users are therefore missing. Eight candidate threads are queued for a browser pass.
- **Thin independent coverage.** No independent hands-on review of FD13, Final Draft Cloud or Final Draft Go was found.
  - Most T2 reviews cover FD10–FD12 (2016–2021)[^fd-313][^fd-315][^fd-341].
  - The 2026 "reviews" are written by competitors (T4) and are biased by design[^fd-333][^fd-338][^fd-335][^fd-318].
  - Feature claims here therefore rest mostly on vendor material, which describes intended behaviour and shows no limits beyond what the KB admits.
- **Dating:**
  - Blog display dates are re-platforming dates[^fd-200].
  - Release-notes pages carry no dates. Point-release dates come from App Store data, and 2026 years are inferred because the page omits them[^fd-138].
  - The Cloud launch month is inferred from official video dates[^fd-255].
- **Paraphrase risk.** KB article lists were read through the Help Center JSON API via a summariser, so their wording is paraphrased[^fd-109]. The FD13 manuals were read as text extracted from PDFs.
- **Not read:** KB sections "Troubleshooting", "File Management", "Program Management", "Purchasing" and most enterprise sections; the FD12, FD11 and FD10 Windows manuals.
- **Absence checks, as of 2026-12-16:**
  - KB searches for "CollaboWriter"[^fd-142], "Tagger"[^fd-143], "Final Draft Writer iPad"[^fd-144] and "Final Draft Mobile Go"[^fd-141] returned nothing useful.
  - No Google Play listing surfaced in searches.
  - "Not found" in this file means not found in the sources logged for task 01, not "does not exist".
- **Unreliable AI claims excluded.** A third-party AI-tool directory (updated 2026-06-01) claims FD13 has "Beat Board AI" and "Script Notes AI". It cites nothing, looks auto-generated and conflicts with every official source, so it was excluded[^fd-309]. Two other "Final Draft AI review" pages were dead or empty[^fd-310][^fd-311].
- **Contradictions between sources:** surfaced, not resolved, except where the coordinator re-checked (marked ✓).

| Topic | Values found | Sources |
|---|---|---|
| Suite price ✓ | $99.99/yr (= $8.33/mo) or $16.99 monthly; the Suite page's "$16.99 … annual" wording is wrong per browser re-check | [^fd-014][^fd-012][^fd-282] |
| FD13 upgrade price | $99.99 (product page) vs $79.99 (hidden pricing-page block) | [^fd-017][^fd-014] |
| Windows minimum | Windows 11+ vs Windows 10+ | [^fd-011][^fd-115][^fd-114] |
| macOS minimum | macOS 12 vs 10.15 (App Store) | [^fd-114][^fd-138] |
| FD12 Apple silicon | KB table: not ARM-compatible; 12.0.5 notes: native Apple silicon | [^fd-115][^fd-130] |
| Vault Sync Windows minimum | Windows 11+ vs Windows 10+ | [^fd-031][^fd-112] |
| Backup limits | 1,000 default / 10,000 max (FD13 manual) vs 100 / 1,000 (FD12-era blog) | [^fd-101][^fd-281] |
| Go price | $3.99/mo or $19.99/yr vs $1.99/mo or $9.99/yr (both on FD's own page; third parties give $1.99/$9.99) | [^fd-016][^fd-301][^fd-333] |
| Go devices | "iPhone only" vs iPhone and iPad | [^fd-010][^fd-016][^fd-239] |
| Countries | 60+ vs 185+ vs 197 | [^fd-043][^fd-044][^fd-068] |
| Languages | ~90 (KB) vs 93 (homepage) vs 96 listed vs "over 95" (App Store) | [^fd-124][^fd-068][^fd-044][^fd-240] |
| Template count | "over 300" vs "dozens" vs 100+ (FD9) | [^fd-060][^fd-200][^fd-205] |
| Founding year | 1990 (FD site, Wikipedia, Deadline) vs 1986 (socalTECH) | [^fd-064][^fd-302][^fd-314][^fd-322] |
| 13.5.1 date | 2026-11-16 (App Store) vs 2026-11-26 (Wikipedia) | [^fd-240][^fd-302] |
| Support channels | Email + live chat vs a learn page also listing phone | [^fd-047][^fd-062] |
| Windows reformat shortcut | Not possible (KB) vs Ctrl+Shift+number (older blog) | [^fd-122][^fd-222] |
| FD11 collaboration | "Real-Time Collaboration" (release notes) vs one typist at a time (KB) | [^fd-131][^fd-113] |
| Story Map ✓ | Absent from FD12/FD13 Mac manuals; one stale mention in the FD13 Windows manual; treated as discontinued after FD10/11 by inference | [^fd-135][^fd-101][^fd-102] |

## Footnotes

[^fd-010]: Final Draft (Cast & Crew) — "Features - Final Draft®" (product-page). https://www.finaldraft.com/products/features/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date · "The only screenwriting software to win an Engineering Emmy®"
[^fd-011]: Final Draft (Cast & Crew) — "Final Draft 13 - The Best Screenwriting Software" (product-page). https://www.finaldraft.com/products/final-draft-13 · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 (current page)
[^fd-012]: Final Draft (Cast & Crew) — "Final Draft Suite" (product-page). https://www.finaldraft.com/products/final-draft-cloud · Tier T1 · accessed 2026-12-16 · applies to: Final Draft Suite / Cloud (current page)
[^fd-013]: Final Draft (Cast & Crew) — "Free Reader-Only - Final Draft®" (product-page). https://www.finaldraft.com/reader-mode/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-014]: Final Draft (Cast & Crew) — "Pricing - Final Draft®" (product-page). https://www.finaldraft.com/pricing/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-015]: Final Draft (Cast & Crew) — "Frequently Asked Questions - Final Draft®" (support-article). https://www.finaldraft.com/products/faq/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date · "Customer Numbers and activation / deactivation are no longer part of the process"
[^fd-016]: Final Draft (Cast & Crew) — "Final Draft Go - Final Draft®" (product-page). https://www.finaldraft.com/products/final-draft-iphone-ipad/ · Tier T1 · accessed 2026-12-16 · applies to: Final Draft Go (current page)
[^fd-017]: Final Draft (Cast & Crew) — "Final Draft 13 Upgrade - Download Final Draft Upgrade" (product-page). https://www.finaldraft.com/products/final-draft-upgrade · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 upgrade (current page)
[^fd-018]: Final Draft (Cast & Crew) — "Final Draft Studio Site License" (product-page). https://www.finaldraft.com/products/final-draft-studio-enterprise · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-019]: Final Draft (Cast & Crew) — "Final Draft Educational Site License" (product-page). https://www.finaldraft.com/products/final-draft-edu-enterprise · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-020]: Final Draft (Cast & Crew) — "Final Draft 13 Educational" (product-page). https://www.finaldraft.com/products/final-draft-edu · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-021]: Final Draft (Cast & Crew) — "Trial" (product-page). https://www.finaldraft.com/trial/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-022]: Final Draft (Cast & Crew) — "Final Draft 13 Military" (product-page). https://www.finaldraft.com/products/final-draft-13-mil · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-023]: Final Draft (Cast & Crew) — "Final Draft 13 First Responder" (product-page). https://www.finaldraft.com/products/final-draft-13-fr · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-024]: Final Draft (Cast & Crew) — "Customer and Technical Support | Final Draft®" (support-article). https://www.finaldraft.com/support/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-027]: Final Draft (Cast & Crew) — "Install Final Draft 13 | Macintosh" (support-article). https://www.finaldraft.com/support/install-final-draft/install-final-draft-13-macintosh/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-028]: Final Draft (Cast & Crew) — "Install Final Draft 13 | Windows" (support-article). https://www.finaldraft.com/support/install-final-draft/install-final-draft-13-windows/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-031]: Final Draft (Cast & Crew) — "Final Draft Cloud Vault Sync" (product-page). https://www.finaldraft.com/support/manuals-and-software/cloud-vault-sync-utility/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-032]: Final Draft (Cast & Crew) — "Download Script Templates | Final Draft®" (support-article). https://www.finaldraft.com/support/script-templates/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-033]: Final Draft (Cast & Crew) — "Register Your Script | Final Draft®" (support-article). https://www.finaldraft.com/support/register-a-script/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-034]: Final Draft (Cast & Crew) — "Final Draft Quick Start - Final Draft®" (support-article). https://www.finaldraft.com/learn/final-draft-quick-start/ · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 12+/13 tutorials and Cloud quick start (current page)
[^fd-035]: Final Draft (Cast & Crew) — "Quick Start - Starting with Writer" (support-article). https://www.finaldraft.com/learn/final-draft-quick-start/cloud/starting-with-writer · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-036]: Final Draft (Cast & Crew) — "Quick Start - Advanced Writing Features" (support-article). https://www.finaldraft.com/learn/final-draft-quick-start/cloud/advanced-writing-features · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-037]: Final Draft (Cast & Crew) — "Quick Start - Meet the Vault" (support-article). https://www.finaldraft.com/learn/final-draft-quick-start/cloud/meet-the-vault · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-038]: Final Draft (Cast & Crew) — "Quick Start - Using ScriptNotes for Feedback and Revisions" (support-article). https://www.finaldraft.com/learn/final-draft-quick-start/cloud/using-scriptnotes · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-039]: Final Draft (Cast & Crew) — "From Idea To Script: How to Create Beat Boards and Outlines in Final Draft" (video). https://www.finaldraft.com/learn/webinar/beat-boards-outlines-final-draft · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-041]: Final Draft (Cast & Crew) — "How Ithaca College Teaches Beyond the Script: Final Draft + Yamdu Webinar for Educators" (video). https://www.finaldraft.com/learn/webinar/final-draft-and-yamdu-for-educators · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-042]: Final Draft (Cast & Crew) — "VPAT - Final Draft®" (other). https://www.finaldraft.com/company/legal/vpat/ · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 12; report dated 2022-09-29 · "Most of the application content is not accessible through the screen reader"
[^fd-043]: Final Draft (Cast & Crew) — "Why Use Screenwriting Software? - Final Draft®" (product-page). https://www.finaldraft.com/company/why-screenwriting-software/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date · "the only software that can guarantee consistent industry-standard formatting"
[^fd-044]: Final Draft (Cast & Crew) — "International | Final Draft®" (product-page). https://www.finaldraft.com/company/international · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-046]: Final Draft (Cast & Crew) — "Download - Final Draft®" (support-article). https://www.finaldraft.com/download/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-047]: Final Draft (Cast & Crew) — "Technical Support Statement - Final Draft®" (other). https://www.finaldraft.com/company/legal/technical-support-statement · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-02-24
[^fd-048]: Final Draft (Cast & Crew) — "Returns, Refunds, and Cancellations - Final Draft®" (other). https://www.finaldraft.com/company/legal/returns-and-refunds/ · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-02-24
[^fd-051]: Final Draft (Cast & Crew) — "PGA 2026" (product-page). https://www.finaldraft.com/enterprise/pga-2026 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-053]: Final Draft (Cast & Crew) — "How to Outline a Screenplay | Final Draft®" (support-article). https://www.finaldraft.com/learn/going-from-outline-to-script/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-054]: Final Draft (Cast & Crew) — "Building Screenplay Structure | Final Draft®" (support-article). https://www.finaldraft.com/learn/building-screenplay-structure/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-055]: Final Draft (Cast & Crew) — "Logline, Story Beats and Brainstorming | Final Draft®" (support-article). https://www.finaldraft.com/learn/loglines-story-beats-brainstorming/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-057]: Final Draft (Cast & Crew) — "Finishing Your Script | Final Draft®" (support-article). https://www.finaldraft.com/learn/finishing-your-script/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-058]: Final Draft (Cast & Crew) — "How to Create a Character in a Screenplay | Final Draft®" (support-article). https://www.finaldraft.com/learn/creating-characters-screenplay/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-059]: Final Draft (Cast & Crew) — "Screenplay Formatting and Elements | Final Draft®" (support-article). https://www.finaldraft.com/learn/screenplay-formatting-elements/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-060]: Final Draft (Cast & Crew) — "Difference Between Screenplay, Teleplay and Stage Play | Final Draft®" (support-article). https://www.finaldraft.com/learn/screenplay-stageplay-teleplay-whats-difference/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-062]: Final Draft (Cast & Crew) — "How to Format a Screenplay | Final Draft®" (support-article). https://www.finaldraft.com/learn/how-to-format-a-screenplay/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-064]: Final Draft (Cast & Crew) — "About Us | Final Draft®" (other). https://www.finaldraft.com/company/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-065]: Final Draft (Cast & Crew) — "Small and Medium Enterprise License - Final Draft®" (other). https://www.finaldraft.com/company/legal/small-and-medium-enterprise-license/ · Tier T1 · accessed 2026-12-16 · applies to: dated 2024-01-09
[^fd-067]: Final Draft (Cast & Crew) — "Final Draft 10 Manuals - Final Draft®" (support-article). https://www.finaldraft.com/support/manuals-and-software/fd10/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-068]: Final Draft (Cast & Crew) — "Screenwriting Software | Final Draft® (re-visit for animated counters)" (product-page). https://www.finaldraft.com/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-101]: Final Draft (Cast & Crew) — "Final Draft 13 User Guide (Mac)" (manual). https://www.finaldraft.com/downloads/manuals/fd13-user-guide-mac-exported.pdf · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 (Mac user guide; file dated 2026-07-10)
[^fd-102]: Final Draft (Cast & Crew) — "Final Draft 13 User Guide (Windows)" (manual). https://www.finaldraft.com/downloads/manuals/fd13-user-guide-win-exported.pdf · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 (Windows user guide)
[^fd-103]: Final Draft — "Final Draft 13 release notes (13.0.x)" (release-notes). https://update.finaldraft.com/13/0/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13.0.0–13.0.3
[^fd-104]: Final Draft — "Final Draft 13 release notes (to 13.1.0)" (release-notes). https://update.finaldraft.com/13/1/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13.1.0
[^fd-105]: Final Draft — "Final Draft 13 release notes (to 13.2.5)" (release-notes). https://update.finaldraft.com/13/2/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13.2.0–13.2.5
[^fd-106]: Final Draft — "Final Draft 13 release notes (to 13.3.4)" (release-notes). https://update.finaldraft.com/13/3/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13.3.0–13.3.4
[^fd-107]: Final Draft — "Final Draft Help Center home page" (support-article). https://kb.finaldraft.com/hc/en-us · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — HTML knowledge base returns HTTP 403 to WebFetch (blocked); worked around via the KB's public Help Center JSON API on the same host (fd-109 onward)
[^fd-108]: Final Draft — "FINAL DRAFT VERSIONS AND SUPPORTED OPERATING SYSTEMS" (support-article). https://kb.finaldraft.com/hc/en-us/articles/15575353614996 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — HTML article 403 via WebFetch; content retrieved via API instead (see later row if fetched)
[^fd-109]: Final Draft — "KB categories (Help Center API)" (other). https://kb.finaldraft.com/api/v2/help_center/en-us/categories.json · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-110]: Final Draft — "KB sections (Help Center API)" (other). https://kb.finaldraft.com/api/v2/help_center/en-us/sections.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-111]: Final Draft — "KB section 'Outlining, Collaborating, Templates, Revising and other Features' article list" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15997553946772/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-112]: Final Draft — "KB category 'Final Draft Cloud, Writer and Vault' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/categories/37915725584916/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: Final Draft Cloud (Writer + Vault), 2026
[^fd-113]: Final Draft — "KB section 'Outlining, Collaborating...' article list page 2" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15997553946772/articles.json?per_page=100&page=2 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-114]: Final Draft — "KB section 'Installing & Activating' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15877629323156/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 (Installing & Activating KB section)
[^fd-115]: Final Draft — "FINAL DRAFT VERSIONS AND SUPPORTED OPERATING SYSTEMS (API)" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15575353614996.json · Tier T1 · accessed 2026-12-16 · applies to: FD9–FD13 version/OS table; updated 2026-12-04
[^fd-116]: Final Draft — "KB section 'FD Go' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15996878905620/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: Final Draft Go
[^fd-117]: Final Draft — "KB section 'FD Mobile' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/28948295196436/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: Final Draft Mobile
[^fd-118]: Final Draft — "KB section 'FD Go/Mobile' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/28950556357908/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: Final Draft Go/Mobile
[^fd-119]: Final Draft — "KB section 'Importing & Exporting' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15877624673940/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-120]: Final Draft — "KB section 'Production' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15877856011796/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-121]: Final Draft — "KB section 'Presentation and Printing' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15877840607124/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-122]: Final Draft — "KB section 'Formatting' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15877483214740/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-123]: Final Draft — "KB section 'Writing' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15997498451860/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-124]: Final Draft — "What foreign languages can I use in Final Draft?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15575374290964.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-12-13
[^fd-125]: Final Draft — "What are the limitations of Final Draft's Trial mode?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15575075576340.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-09-12 · "5-day FD Suite Trial has no functional limitations"
[^fd-126]: Final Draft — "How secure is Final Draft's Collaboration feature?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15575173390100.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2024-06-18
[^fd-127]: Final Draft — "Can I use Cyrillic, Arabic, Hebrew, Hindi, Farsi, Asian or other foreign (non-Latin) fonts in Final Draft?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15575257867540.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-12-05 · "Languages written from right to left are not supported, nor are languages written vertically."
[^fd-128]: Final Draft — "How can I start a Final Draft document with a structural template already set up?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/30537912789524.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-10-10
[^fd-129]: Final Draft — "What templates come with Final Draft 12?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/15574005998356.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-12-03
[^fd-130]: Final Draft — "Final Draft 12 release notes (12.0.0-12.0.11)" (release-notes). https://update.finaldraft.com/12/0/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 12.0.0–12.0.11
[^fd-131]: Final Draft — "Final Draft 11 release notes (11.0.x)" (release-notes). https://update.finaldraft.com/11/0/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 11.0.x
[^fd-132]: Final Draft — "Final Draft 11 release notes (11.0.0-11.1.7)" (release-notes). https://update.finaldraft.com/11/1/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 11.0.0–11.1.7
[^fd-135]: Final Draft — "Final Draft 12 User Guide (Mac)" (manual). https://www.finaldraft.com/downloads/manuals/final-draft-12-user-guide-mac-exported.pdf · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 12 (Mac user guide)
[^fd-136]: Final Draft — "FD10 Manuals and Software" (support-article). https://www.finaldraft.com/support/manuals-and-software/fd10/ · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-137]: Final Draft — "Final Draft 10 User Guide (Mac)" (manual). https://www.finaldraft.com/downloads/manuals/fd10mac.pdf · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 10 (Mac user guide)
[^fd-138]: Apple / Final Draft — "Final Draft 13 (Mac App Store listing)" (app-store). https://apps.apple.com/us/app/final-draft-13/id6450966627?mt=12 · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13.5.1 (Mac App Store page; 2026 dates shown without year)
[^fd-139]: Final Draft — "Final Draft 13 release notes (to 13.5.1)" (release-notes). https://update.finaldraft.com/13/5/release_notes.html · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13.3.x–13.5.1
[^fd-140]: Final Draft — "KB search: discontinued" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?query=discontinued · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-141]: Final Draft — "KB search: Final Draft Mobile Go" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?query=Final%20Draft%20Mobile%20Go%20difference · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Go and Mobile treated as parallel iOS apps with identical behaviour; no renaming/discontinuation statement found
[^fd-142]: Final Draft — "KB search: CollaboWriter" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?query=CollaboWriter · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — 0 results - CollaboWriter not mentioned anywhere in current KB
[^fd-143]: Final Draft — "KB search: Tagger" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?query=Tagger · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — 9 results; no separate Tagger product or discontinuation documented; only a passing line in Tags Navigator article
[^fd-144]: Final Draft — "KB search: Final Draft Writer iPad" (support-article). https://kb.finaldraft.com/api/v2/help_center/articles/search.json?query=Final%20Draft%20Writer%20iPad · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — No article on a legacy 'Final Draft Writer' iPad app; current 'Final Draft Writer' = Cloud web editor; Chromebook not supported
[^fd-145]: Final Draft — "How do I use the Tags Navigator?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/27792465771156.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-02-19
[^fd-146]: Final Draft — "How do I share my script with another Final Draft Cloud user so we can write together?" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/articles/44710519919252.json · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-07-02
[^fd-147]: Final Draft — "KB section 'Settings' articles" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15877918024084/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-148]: Final Draft — "KB section 'SSO, Computer Labs and Special Configurations'" (support-article). https://kb.finaldraft.com/api/v2/help_center/en-us/sections/37435791751700/articles.json?per_page=100 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-200]: Final Draft (Cast & Crew) — "Final Draft 13 Is Here!" (blog). https://www.finaldraft.com/blog/final-draft-13-is-here · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; blog-migration date likely)
[^fd-201]: Final Draft (Cast & Crew) — "Outlining Your Screenplay Your Way" (blog). https://www.finaldraft.com/blog/map-out-your-story-with-personalized-outlining-in-final-draft-13 · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-202]: Final Draft (Cast & Crew) — "3 Final Draft 13 Features You Might've Missed" (blog). https://www.finaldraft.com/blog/3-final-draft-13-features-you-mightve-missed · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-203]: Final Draft (Cast & Crew) — "Final Draft 12 Launches in Surprise Drop on April 12" (blog). https://www.finaldraft.com/blog/final-draft-12-launches-in-surprise-drop-on-april-12 · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed); body dateline April 12, no year
[^fd-204]: Final Draft (Cast & Crew) / Animation World Network — "Final Draft Releases Final Draft 10 (repost of AWN)" (blog). https://www.finaldraft.com/blog/final-draft-releases-final-draft-10 · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 10; body dated 2016-09-26
[^fd-205]: Final Draft (Cast & Crew) / repost of FairerPlatform — "Final Draft 9 Gains New Navigator Mavericks Compatibility Retina Ready" (blog). https://www.finaldraft.com/blog/final-draft-9-gains-new-navigator-mavericks-compatibility-retina-ready · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 9 (c.2013–14)
[^fd-206]: Final Draft (Cast & Crew) — "The Benefits of Cloud-Based Screenwriting" (blog). https://www.finaldraft.com/blog/the-benefits-of-cloud-based-screenwriting · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-03-11 (displayed)
[^fd-207]: Final Draft (Cast & Crew) — "How To Use Final Draft: The Beat Board" (blog). https://www.finaldraft.com/blog/how-to-use-final-draft-the-beat-board · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-17 (displayed)
[^fd-208]: Final Draft (Cast & Crew) — "How To Use Final Draft: The Outline Editor" (blog). https://www.finaldraft.com/blog/how-to-use-final-draft-the-outline-editor · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-15 (displayed)
[^fd-209]: Final Draft (Cast & Crew) — "Tech Tips: Boneyard In the Beat Board" (blog). https://www.finaldraft.com/blog/tech-tips-boneyard-in-the-beat-board · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD11-era content)
[^fd-210]: Final Draft (Cast & Crew) — "Tech Tips: Collaboration" (blog). https://www.finaldraft.com/blog/tech-tips-collaboration · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD11-era content)
[^fd-211]: Final Draft (Cast & Crew) — "Tech Tip: Track Changes vs. Revision Mode" (blog). https://www.finaldraft.com/blog/tech-tips-track-changes-vs.-revision-mode · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed); image filename suggests Oct 2022
[^fd-212]: Final Draft (Cast & Crew) — "Tech Tip: ScriptNotes in the Navigator" (blog). https://www.finaldraft.com/blog/tech-tip-script-notes-in-the-navigator · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed); FD11-era content
[^fd-213]: Final Draft (Cast & Crew) — "Tech Tips: Alternate Dialogue" (blog). https://www.finaldraft.com/blog/tech-tips-alternate-dialogue · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD12-era content)
[^fd-214]: Final Draft (Cast & Crew) — "Tech Tips: Image Support" (blog). https://www.finaldraft.com/blog/tech-tips-image-support · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD11-era content)
[^fd-216]: Final Draft (Cast & Crew) — "Tech Tips: Globally Changing Character Names" (blog). https://www.finaldraft.com/blog/tech-tips-globally-changing-character-names · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-217]: Final Draft (Cast & Crew) — "Tech Tips: Tagging for Writers" (blog). https://www.finaldraft.com/blog/tech-tips-tagging-for-writers · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD11-era)
[^fd-218]: Final Draft (Cast & Crew) — "Tech Tip: Non-Speaking Characters" (blog). https://www.finaldraft.com/blog/tech-tip-non-speaking-characters · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD11.0.2-era)
[^fd-219]: Final Draft (Cast & Crew) — "Tech Tips: Opening Files in Final Draft Go" (blog). https://www.finaldraft.com/blog/tech-tips-opening-files-in-final-draft-go · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-220]: Final Draft (Cast & Crew) — "Tech Tips: Using Bookmarks" (blog). https://www.finaldraft.com/blog/tech-tips-using-bookmarks · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-221]: Final Draft (Cast & Crew) — "Examples of a Title Page for Screenplays (Tech Tips: Title Page)" (blog). https://www.finaldraft.com/blog/tech-tips-title-page · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD11-era)
[^fd-222]: Final Draft (Cast & Crew) — "Tech Tip: Reformatting" (blog). https://www.finaldraft.com/blog/tech-tip-reformatting · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-223]: Final Draft (Cast & Crew) — "Tech Tips: File Management" (blog). https://www.finaldraft.com/blog/tech-tips-file-management · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD12-era)
[^fd-225]: Final Draft (Cast & Crew) — "Tech Tip: Importing from Another Word Processor to Final Draft 11" (blog). https://www.finaldraft.com/blog/tech-tip-importing-from-another-word-processor-to-final-draft-11 · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-226]: Final Draft (Cast & Crew) — "Final Draft Writer App Featured in iPad Air Commercial" (blog). https://www.finaldraft.com/blog/final-draft-writer-app-featured-in-ipad-air-commercial · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; content c.2014)
[^fd-227]: Final Draft (Cast & Crew) — "Building Your TV Series Bible in Final Draft" (blog). https://www.finaldraft.com/blog/building-your-tv-series-bible-in-final-draft · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-07-02 (displayed)
[^fd-228]: Final Draft (Cast & Crew) — "How to Use the Final Draft Micro Drama and Verticals Templates" (blog). https://www.finaldraft.com/blog/how-to-use-the-final-draft-micro-drama-and-verticals-templates · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-08-24 (displayed)
[^fd-229]: Final Draft (Cast & Crew) — "Final Draft Creates Template to Remove Barriers for Differently-Abled Writers" (blog). https://www.finaldraft.com/blog/final-draft-creates-template-to-remove-barriers-for-differently-abled-writers · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD12-era content)
[^fd-231]: Final Draft (Cast & Crew) — "Using Final Draft SmartType" (blog). https://www.finaldraft.com/blog/using-final-draft-smarttype-maximizing-efficiency-and-consistency-in-your-final-draft-workflow · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-10-17 (displayed)
[^fd-232]: Final Draft (Cast & Crew) — "You Are Going to Want To Download The New Final Draft App" (blog). https://www.finaldraft.com/blog/you-are-going-to-want-to-download-the-new-final-draft-app · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; older content)
[^fd-233]: Final Draft (Cast & Crew) — "Tech Tips: Go To" (blog). https://www.finaldraft.com/blog/tech-tips-go · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-234]: Final Draft (Cast & Crew) — "Tech Tip: New and Improved ScriptNotes" (blog). https://www.finaldraft.com/blog/tech-tips-new-and-improved-scriptnotes · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD12-era)
[^fd-236]: Final Draft (Cast & Crew) — "Tech Tip: Focus Mode" (blog). https://www.finaldraft.com/blog/tech-tip-focus-mode · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD12-era)
[^fd-237]: Final Draft (Cast & Crew) — "Tech Tips: Changing the Look Of Your Script" (blog). https://www.finaldraft.com/blog/tech-tips-changing-the-look-of-your-script · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-238]: Final Draft (Cast & Crew) — "Tech Tip: Highlight Characters" (blog). https://www.finaldraft.com/blog/tech-tip-highlight-characters · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD9/10-era)
[^fd-239]: Apple App Store / Cast & Crew Production Software LLC — "Final Draft Go — App Store listing (via Apple iTunes Lookup API)" (app-store). https://itunes.apple.com/lookup?id=1614876398&country=us · Tier T1 · accessed 2026-12-16 · applies to: Final Draft Go 7.5.1, released 2026-12-07; first released 2023-05-04
[^fd-240]: Apple Mac App Store / Cast & Crew Production Software LLC — "Final Draft 13 — Mac App Store listing (via Apple iTunes Lookup API)" (app-store). https://itunes.apple.com/lookup?id=6450966627&country=us · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13.5.1, released 2026-11-16; first listed 2024-01-09
[^fd-241]: Apple App Store — "Cast & Crew Production Software LLC — developer app list (iTunes Lookup/Search API)" (app-store). https://itunes.apple.com/lookup?id=453097971&entity=software,macSoftware&country=us · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-242]: Apple App Store — "Final Draft Go — App Store web page" (app-store). https://apps.apple.com/us/app/final-draft-go/id1614876398 · Tier T1 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Blocked: HTTP 429 on repeated WebFetch attempts (also /au/ and Mac FD13 /ml/ page); used API lookup instead
[^fd-243]: Cast & Crew Entertainment Services — "Cast & Crew Acquires Final Draft" (other). https://blog.castandcrew.com/newsroom/news-releases/cast-crew-acquires-final-draft · Tier T1 · accessed 2026-12-16 · applies to: dated 2016-02-02
[^fd-244]: Final Draft press release (reprinted by Script Magazine 'Community Partner') — "FINAL DRAFT 13 LAUNCHES TODAY IN SURPRISE DROP" (other). https://scriptmag.com/news/final-draft-13-launches-today-in-surprise-drop · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 launch, 2024-01-09
[^fd-245]: Cast & Crew — "Final Draft 12 Drops Early Flipping the Script on Screenwriting Software Yet Again" (other). https://blog.castandcrew.com/final_draft_12_release · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 12 launch, 2021-04-12
[^fd-246]: Final Draft (Cast & Crew) — "Free Reader-Only - Final Draft (Reader Mode)" (product-page). https://www.finaldraft.com/reader-mode · Tier T1 · accessed 2026-12-16 · applies to: dated n/a (no date on page)
[^fd-247]: Cinema & Video International — "From Concept to Market: Three Companies Building the Filmmaker's Pipeline" (review). https://cinema.video/from-concept-to-market · Tier T2 · accessed 2026-12-16 · applies to: dated 2026-11-23
[^fd-248]: Final Draft (Cast & Crew) — "The Big Picture: How to Navigate Every Element of Your Script" (blog). https://www.finaldraft.com/blog/the-big-picture-how-to-navigate-every-element-of-your-script · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD13 content)
[^fd-249]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "What's New in Final Draft 13" (video). https://www.youtube.com/watch?v=-EUksm04ov4 · Tier T1 · accessed 2026-12-16 · applies to: dated 2024-01-09
[^fd-250]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Idea to Script (1-2-3 Workflow) - Final Draft 13" (video). https://www.youtube.com/watch?v=Zhxw-pDGUbk · Tier T1 · accessed 2026-12-16 · applies to: dated 2024-01-09 · "only screenwriting software that allows writers to fully customize their writing environment"
[^fd-251]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Structure Lines - Final Draft 13" (video). https://www.youtube.com/watch?v=bzMgRoAX1i4 · Tier T1 · accessed 2026-12-16 · applies to: dated 2024-01-09
[^fd-252]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Outline Editor - Final Draft 13" (video). https://www.youtube.com/watch?v=eGY4JQ77oWU · Tier T1 · accessed 2026-12-16 · applies to: dated 2024-01-09
[^fd-254]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Final Draft YouTube channel — latest 15 uploads (RSS feed)" (video). https://www.youtube.com/feeds/videos.xml?channel_id=UCYXcOXLvr3X_ZdA1wbs-vyg · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-12-01 to 2026-12-09
[^fd-255]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Meet Final Draft Cloud" (video). https://www.youtube.com/watch?v=OP8ctu5TULw · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-02-24
[^fd-256]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Final Draft Cloud: Getting Started with Writer" (video). https://www.youtube.com/watch?v=SIuzcjoAThc · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-02-24
[^fd-257]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Final Draft Cloud: Advanced Writing Features" (video). https://www.youtube.com/watch?v=QhUVP5cd9kY · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-02-24
[^fd-258]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Final Draft Cloud: Using ScriptNotes for Feedback and Revisions" (video). https://www.youtube.com/watch?v=-2viK_LQDRg · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-02-24
[^fd-259]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Final Draft Cloud: Meet the Vault" (video). https://www.youtube.com/watch?v=orcK1keYyWk · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-02-24
[^fd-260]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "How to Run Reports in Final Draft" (video). https://www.youtube.com/watch?v=JTaK_JnrJ6w · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-01-08
[^fd-261]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Need to print Character Sides from your script?" (video). https://www.youtube.com/watch?v=L795WRxtbXU · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-12-05
[^fd-262]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "How to Add Lanes in Final Draft's Outline Editor" (video). https://www.youtube.com/watch?v=jVjgCIbZBJE · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-01-29
[^fd-263]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "How to Change Your Spell Check Language in Final Draft" (video). https://www.youtube.com/watch?v=BG-DRJuUfww · Tier T1 · accessed 2026-12-16 · applies to: dated 2026-01-16
[^fd-264]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Navigator 2.0 (Characters) - Final Draft 13" (video). https://www.youtube.com/watch?v=TUIs7PsAudU · Tier T1 · accessed 2026-12-16 · applies to: dated 2024-01-09
[^fd-265]: Final Draft (official YouTube channel UCYXcOXLvr3X_ZdA1wbs-vyg) — "Navigator 2.0 (Script) - Final Draft 13" (video). https://www.youtube.com/watch?v=-fcvGetFg4g · Tier T1 · accessed 2026-12-16 · applies to: dated 2024-01-09
[^fd-268]: Sara Vitale (third-party YouTube) — "Final Draft 11 Tutorial - Have the Script Read to You" (video). https://www.youtube.com/watch?v=MMeu99Zv1rY · Tier T3 · accessed 2026-12-16 · applies to: dated 2020-06-27
[^fd-270]: Final Draft (Cast & Crew) / TechCrunch — "Tech Crunch: Final Draft Screenwriting Goes to 11 (repost of TechCrunch)" (blog). https://www.finaldraft.com/blog/tech-crunch-final-draft-screenwriting-goes-to-11 · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD11 launch-era repost; original date not in body)
[^fd-271]: Final Draft (Cast & Crew) — "Tech Tips: Customizing a Print Job in Final Draft" (blog). https://www.finaldraft.com/blog/tech-tips-customizing-print-job-final-draft · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-272]: Final Draft (Cast & Crew) — "Tech Tips: Using Scene View to Organize Your Story Beats" (blog). https://www.finaldraft.com/blog/tech-tips-using-scene-view-organize-story-beats · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD11)
[^fd-274]: Final Draft (Cast & Crew) — "Tech Tips: Beat Board vs Index Cards" (blog). https://www.finaldraft.com/blog/tech-tips-beat-board-vs-index-cards · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-275]: Final Draft (Cast & Crew) — "Importing a PDF into Final Draft" (blog). https://www.finaldraft.com/blog/importing-a-pdf-into-final-draft · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD12)
[^fd-276]: Final Draft (Cast & Crew) — "Final Draft Writer App For iPad" (blog). https://www.finaldraft.com/blog/final-draft-writer-app-for-ipad · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD8-era content)
[^fd-277]: Final Draft (Cast & Crew) — "Tech Tip: Breakdown your Script with the Story Map and Beat Board" (blog). https://www.finaldraft.com/blog/breakdown-your-script-with-story-maps-and-beatboard · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD11)
[^fd-278]: Final Draft (Cast & Crew) — "Focus Mode & other features we love for screenwriting" (blog). https://www.finaldraft.com/blog/focus-mode-other-features-we-love-for-screenwriting · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD12)
[^fd-279]: Final Draft (Cast & Crew) — "How To Use Final Draft: The Toolbar" (blog). https://www.finaldraft.com/blog/how-to-use-final-draft-the-toolbar · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed; FD13)
[^fd-280]: Final Draft (Cast & Crew) — "The Screenwriter's Toolbox Part V: Using Final Draft's tagging functions" (blog). https://www.finaldraft.com/blog/the-screenwriters-toolbox-part-v-using-final-drafts-tagging-functions · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-281]: Final Draft (Cast & Crew) — "Tech Tips: The Final Draft Backup Folder" (blog). https://www.finaldraft.com/blog/tech-tips-final-draft-backup-folder · Tier T1 · accessed 2026-12-16 · applies to: dated 2025-09-05 (displayed)
[^fd-282]: Final Draft (Cast & Crew) — "Final Draft Suite (Final Draft Cloud product page)" (product-page). https://www.finaldraft.com/products/final-draft-cloud · Tier T1 · accessed 2026-12-16 · applies to: Final Draft Suite / Cloud (current page) · "Encrypted Cloud Storage ensures your scripts are protected from AI scraping"
[^fd-300]: No Film School — "Final Draft 13 Is Here To Refine Your Writing Process" (review). https://nofilmschool.com/final-draft-13-arrives · Tier T2 · accessed 2026-12-16 · applies to: Final Draft 13; 2024-01-09
[^fd-301]: Videomaker — "Final Draft 13 gets major update" (review). https://www.videomaker.com/news/final-draft-13-gets-major-update/ · Tier T2 · accessed 2026-12-16 · applies to: Final Draft 13 launch (Jan 2024)
[^fd-302]: Wikipedia — "Final Draft (software)" (other). https://en.wikipedia.org/wiki/Final_Draft_(software) · Tier T2 · accessed 2026-12-16 · applies to: article as of 2026-12-16 (infobox: 13.5.1, 2026-11-26)
[^fd-303]: Softpedia — "What's new in Final Draft 13.0.0 (changelog)" (release-notes). https://mac.softpedia.com/progChangelog/Final-Draft-Changelog-18141.html · Tier T2 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: HTTP 403 on WebFetch
[^fd-304]: WriterDuet — "WriterDuet Is Better Than Final Draft" (competitor-page). https://www.writerduet.com/blog/writerduet-is-better-than-final-draft-html/ · Tier T4 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: WebFetch returned only the site title (JS-rendered); no claims readable
[^fd-305]: Arc Studio Pro — "Arc Studio vs Final Draft" (competitor-page). https://arcstudiopro.com/arc-studio-vs-final-draft · Tier T4 · accessed 2026-12-16 · applies to: dated 2026-02
[^fd-306]: Filmmaker Magazine — "Is Final Draft the Final Answer? On Alternatives to the Popular Screenwriting Software" (review). https://filmmakermagazine.com/?p=120862 · Tier T2 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: HTTP 403 on WebFetch
[^fd-307]: Bloop Animation — "Final Draft vs. Arc Studio Pro: Which One Should You Use?" (review). https://www.bloopanimation.com/final-draft-vs-arc-studio-pro/ · Tier T2 · accessed 2026-12-16 · applies to: dated 2023-07-19
[^fd-308]: ZDNET — "Arc Studio is the affordable Final Draft alternative you've been looking for" (review). https://www.zdnet.com.au/article/arc-studio-is-the-affordable-final-draft-alternative-youve-been-looking-for/ · Tier T2 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: 301 redirect to zdnet.com homepage; article not reachable (search snippet suggests 2022)
[^fd-309]: AIToolsCoop — "Final Draft (AI tool listing)" (other). https://aitoolscoop.com/tool/final-draft/ · Tier T2 · accessed 2026-12-16 · applies to: dated 2026-06-01; dead end / absence check — Dead end / unreliable: claims FD13 'Beat Board AI' and 'Script Notes AI' with no sources; templated, likely auto-generated; contradicted by 59 T1 pages with…
[^fd-310]: Laper — "AI screenwriting tools comparison 2025" (competitor-page). https://www.laper.ai/blog/2025-11-04-ai-screenwriting-tools-comparison-2025 · Tier T4 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: page fetched contains only a nav link 'vs Final Draft'; no FD content
[^fd-311]: BuildAIQ — "Final Draft AI Review" (review). https://www.buildaiq.com/blog/final-draft-ai-product-review · Tier T2 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: HTTP 404
[^fd-312]: No Film School (sponsored content from Final Draft) — "Final Draft 11 (sponsored article)" (review). https://nofilmschool.com/2018/09/final-draft-11-screenwriting · Tier T2 · accessed 2026-12-16 · applies to: Final Draft 11; 2018-09-11 (sponsored)
[^fd-313]: Videomaker — "Final Draft 10 Review: A Serious Tool for Serious Screenwriters" (review). https://www.videomaker.com/article/r01/18891-final-draft-10-review-a-serious-tool-for-serious-screenwriters/ · Tier T2 · accessed 2026-12-16 · applies to: Final Draft 10
[^fd-314]: Deadline (via Yahoo Entertainment) — "In A Script Twist Final Draft Drops Version 12 Early" (review). https://www.yahoo.com/entertainment/script-twist-final-draft-drops-210746968.html · Tier T2 · accessed 2026-12-16 · applies to: Final Draft 12; 2021-04-12
[^fd-315]: Script Magazine — "PRODUCT REVIEW: Final Draft 10 – Is It Worth It?" (review). https://scriptmag.com/features/product-review-final-draft-10 · Tier T2 · accessed 2026-12-16 · applies to: Final Draft 10; 2016-10-27
[^fd-316]: AWN (Animation World Network) — "Final Draft 11 Screenwriting Software Review" (review). https://awn.com/print/blog/final-draft-11-screenwriting-software-review · Tier T2 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: HTTP 403
[^fd-317]: AWN — "Final Draft 12 Now Available" (review). https://www.awn.com/news/final-draft-12-now-available · Tier T2 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: HTTP 403
[^fd-318]: StudioBinder — "Best Screenwriting Software (2026)" (competitor-page). https://www.studiobinder.com/blog/screenwriting-software/ · Tier T4 · accessed 2026-12-16 · applies to: dated 2026-12-09
[^fd-319]: No Film School — "Best Screenwriting Software" (review). https://nofilmschool.com/best-screenwriting-software · Tier T2 · accessed 2026-12-16 · applies to: dated 2021-01-25
[^fd-320]: Top Ten Reviews — "Final Draft 11 review" (review). https://www.toptenreviews.com/final-draft-11-review · Tier T2 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: URL now serves Top Ten Reviews homepage, no FD review
[^fd-322]: socalTECH — "Final Draft Acquired By Cast & Crew Entertainment" (other). https://www.socaltech.com/final_draft_acquired_by_cast_crew_entertainment/s-0063815.html · Tier T2 · accessed 2026-12-16 · applies to: dated 2016-02-03
[^fd-323]: Celtx — "Celtx vs. Final Draft: Which Screenwriting Software Is Best For You?" (competitor-page). https://blog.celtx.com/celtx-vs-final-draft-comparison/ · Tier T4 · accessed 2026-12-16 · applies to: dated 2025-12-04
[^fd-326]: AWN — "What's the Best Screenwriting Software?" (review). https://awn.com/blog/whats-best-screenwriting-software · Tier T2 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: HTTP 403 (search snippet: FD11 user found crashes/slow loading, never used Beat Board/Story Map — not verified, not used)
[^fd-327]: TechRadar — "Final Draft 8 review" (review). https://techradar.com/reviews/pc-mac/software/utilities/other-software/final-draft-8-602733/review · Tier T2 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: WebFetch returned only navigation (two attempts incl. offset); review body not readable
[^fd-331]: Deadline (via Yahoo Entertainment) — "Final Draft Teams With Geena Davis Institute To Add Inclusivity Analysis In New Software Update" (review). https://www.yahoo.com/entertainment/final-draft-teams-geena-davis-193214960.html · Tier T2 · accessed 2026-12-16 · applies to: Final Draft 11 update; 2019-04-29
[^fd-332]: Quote-Unquote Apps (Highland) — "Switching from Final Draft to Highland2" (competitor-page). https://quoteunquoteapps.com/highland-pro/library-files/Switching-from-Final-Draft-to-Highland2.pdf · Tier T4 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: PDF exceeded WebFetch 10 MB limit; not read
[^fd-333]: ScreenWeaver (Outerframe Studio) — "Final Draft 13 Review 2026: Is the Standard Worth It?" (competitor-page). https://www.screenweaver.ai/blog/final-draft-13-review-2026 · Tier T4 · accessed 2026-12-16 · applies to: dated 2026-08-26
[^fd-334]: 9to5Mac — "Review: Final Draft 10 (Mac) + Final Draft Writer (iPad)" (review). https://9to5mac.com/2017/04/21/final-draft-10-review-mac-ipad-screenplay-app/ · Tier T2 · accessed 2026-12-16 · applies to: Final Draft 10 + Final Draft Writer (iPad); 2017-04-21
[^fd-335]: FinalBit AI — "Final Draft vs. FinalBit AI: Time to Upgrade Your Screenwriting Workflow?" (competitor-page). https://www.finalbitai.com/blog/final-draft-vs-finalbit-ai · Tier T4 · accessed 2026-12-16 · applies to: dated 2026-06-25
[^fd-336]: AppleInsider — "Hands on: Final Draft 10 hangs on as the best tool for screenwriters" (review). https://appleinsider.com/articles/18/08/10/hands-on-final-draft-10-hangs-on-as-the-best-tool-for-screenwriters · Tier T2 · accessed 2026-12-16 · applies to: dated 2018-08-10; dead end / absence check — Dead end: HTTP 403 (date from URL path)
[^fd-337]: Backstage — "The Ultimate Guide to Screenwriting Software" (review). https://www.backstage.com/magazine/article/best-screenwriting-software-78776/ · Tier T2 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: HTTP 403
[^fd-338]: Squibler — "Final Draft Review: When the Industry Standard Is Worth the Price" (competitor-page). https://www.squibler.io/blog/final-draft-review · Tier T4 · accessed 2026-12-16 · applies to: dated 2026-08-23
[^fd-339]: Elite Content Marketer — "Final Draft 12 Review: Is It Worth The Money?" (review). https://elitecontentmarketer.com/?p=4846 · Tier T2 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Dead end: URL resolves to site homepage; review body not reachable (search snippet claims FD12 Beat Board export PDF-only and one Beat Board per script —…
[^fd-341]: No Film School — "Final Draft 12 Arrives with Improved Beat Boards and Outline Elements" (review). https://nofilmschool.com/final-draft-12-arrives-beat-boards-and-outline-elements · Tier T2 · accessed 2026-12-16 · applies to: Final Draft 12; 2021-04-14
[^fd-342]: Cast & Crew (parent company) — "Final Draft Isn't Just for Writers Anymore" (blog). https://blog.castandcrew.com/final-draft-isnt-just-for-writers-anymore · Tier T1 · accessed 2026-12-16 · applies to: dated 2021-08-09
[^fd-343]: Fade In (GCC Productions) — "Can Fade In open Final Draft screenplays?" (competitor-page). https://www.fadeinpro.com/kb/content/1/44/en/sitemap/A/en.html · Tier T4 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-344]: Quote-Unquote Apps (Highland) — "Can Highland import any Final Draft file?" (competitor-page). https://highland-kb.quoteunquoteapps.com/kb/importing/can-highland-import-any-final-draft-file · Tier T4 · accessed 2026-12-16 · applies to: current page as of access date
[^fd-400]: Reddit — "r/Screenwriting search JSON (final draft 13)" (reddit-thread). https://old.reddit.com/r/Screenwriting/search.json?q=final+draft+13&restrict_sr=on&sort=relevance&t=all&limit=100 · Tier T3 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Blocked: HTTP 302 redirect to old.reddit.com login wall (reason=lor2); score/comments n/a
[^fd-401]: Reddit — "Final Draft 13 is OUT! (old.reddit HTML and .json)" (reddit-thread). https://old.reddit.com/r/Screenwriting/comments/192ex2m/final_draft_13_is_out/ · Tier T3 · accessed 2026-12-16 · applies to: dated 2024-01-09; dead end / absence check — Blocked: HTTP 302 to login wall for HTML and .json; WebFetch also refused old.reddit.com; score/comments n/a
[^fd-402]: Reddit — "r/Screenwriting search JSON (www)" (reddit-thread). https://www.reddit.com/r/Screenwriting/search.json?q=final+draft+13&restrict_sr=on&sort=relevance&t=all&limit=100 · Tier T3 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Blocked: HTTP 403
[^fd-403]: Reddit — "Final Draft 13 is OUT! (www HTML)" (reddit-thread). https://www.reddit.com/r/Screenwriting/comments/192ex2m/final_draft_13_is_out/ · Tier T3 · accessed 2026-12-16 · applies to: dated 2024-01-09; dead end / absence check — Blocked: HTTP 200 but JavaScript bot-challenge page with no content (not bypassed); WebFetch refused www.reddit.com
[^fd-404]: Reddit — "Final Draft 13 is OUT! (api.reddit.com)" (reddit-thread). https://api.reddit.com/r/Screenwriting/comments/192ex2m · Tier T3 · accessed 2026-12-16 · applies to: dated 2024-01-09; dead end / absence check — Blocked: HTTP 403
[^fd-405]: Reddit — "r/Screenwriting top listing JSON" (reddit-thread). https://old.reddit.com/r/Screenwriting/top.json?limit=5 · Tier T3 · accessed 2026-12-16 · applies to: current page as of access date; dead end / absence check — Blocked: HTTP 302 to login wall; confirms all old.reddit JSON paths require login
