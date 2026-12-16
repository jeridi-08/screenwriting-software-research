# Task 01 — Slice B: Final Draft knowledge base, user manuals and release notes

Researcher slice B (T1 only). Accessed 2026-12-16. Source IDs fd-100 to fd-148 (see `sources_B.csv`).

**Method note.** The HTML knowledge base (kb.finaldraft.com/hc/…) returns HTTP 403 to WebFetch (fd-107, fd-108). The same host's public Zendesk Help Center JSON API (`/api/v2/help_center/…`) was readable and was used instead (fd-109 onward). Those article and section lists were read through WebFetch's summariser, so wording is paraphrased. Quotes marked as such were requested verbatim. The FD13 Mac and Windows user guides (fd-101, fd-102), plus the FD12 and FD10 Mac guides (fd-135, fd-137), were downloaded as PDFs to `research/raw/fd/manuals/` and read as text extracted with Ghostscript. Release notes come from `update.finaldraft.com/<major>/<minor>/release_notes.html` (fd-103 to fd-106, fd-130 to fd-133, fd-139). These pages carry **no dates**. Dates come from the Mac App Store version history (fd-138) and the KB version/OS table (fd-115).

Platform key: **D** = desktop FD13 (Mac + Windows unless stated), **Mac**/**Win** = one desktop OS only, **Cloud** = Final Draft Cloud web app (Writer + Vault), **Go/Mobile** = iOS apps.

---

## Version timeline

### Major versions (KB "Which version… on which operating system", fd-115, updated 2026-12-04)
| Version | Released | Min macOS | Min Windows | Status per KB |
|---|---|---|---|---|
| FD13 | Q1 2024 (13.0.0 dated 01/09/2024 on Mac App Store [fd-138]) | macOS 12 | listed as Windows 11 in this table, but the system-requirements article says Windows 10+ [fd-114]. **Conflict.** | Current; runs on ARM (Apple silicon) |
| FD12 | Q2 2021 | macOS 11 | Windows 10 | Not ARM-compatible per the table. 12.0.5 notes nevertheless say "native Mac support for Intel and Apple Silicon" [fd-130]. **Conflict.** |
| FD11 | Q3 2018 | macOS 10.14 | Windows 10 | Not ARM-compatible |
| FD10 | Q3 2016 | macOS 10.12 | Windows 10 | Unsupported: tech support ended 2025-02-01, activation ended 2025-06-30; installers withdrawn [fd-115][fd-136][fd-140] |
| FD9 | Q1 2014 | macOS 10.9 | Windows 8.1 | Unsupported; no activation or support [fd-115][fd-140] |

### Headline features per major version (only where a T1 source says so)
- **FD10**: Beat Board with "Structure Points", Story Map, and Collaboration over AWS. In FD10 collaboration only one person could type at a time [fd-137][fd-113]. The FD10 release notes page lists only maintenance builds 10.0.6–10.0.9 (64-bit Mac, Mojave) [fd-133].
- **FD11 (11.0.0)**: "Real-Time Collaboration", Images, Beat Board improvements, Multilingual Support, Tags, improved colour palette, Night Mode [fd-131]. **11.0.1**: tag and Night Mode improvements, high-res monitors, Mac trackpad-zoom preference. **11.0.2**: Character Traits, Inclusivity Analysis, Combine Files, text-import improvements, move to previous revision sets. **11.1.0**: Inclusivity Report; Scene Report can include tags and sort by production order. **11.1.3**: Speed View; Save As PDF allowed during 60-day trial. **11.1.4**: dual dialogue in text-to-speech, Tamil, Big Sur. **11.1.5**: Windows 11/Monterey. **11.1.6**: NYFA Comic Book template. **11.1.7**: Sonoma [fd-132]. A KB video still covers "FD11 Story Map" [fd-111].
  - Note: KB says that in FD11 (as in FD10) only the person "in control" can type in a collaboration session. Simultaneous editing is FD12/13 only [fd-113]. That conflicts with the 11.0.0 "Real-Time Collaboration" label [fd-131]. Likely meaning: real-time viewing in FD11, simultaneous typing from FD12.
- **FD12 (12.0.0)**: Track Changes, ScriptNote enhancements, Beat Board flow lines, PDF import, Beat Board spell-check, improved Revision dialog [fd-130]. **12.0.1**: Print/PDF in trial; Outline Editor previews on click. **12.0.2**: click-to-edit Dual Dialogue; Template Chooser with previews; remove non-speaking characters. **12.0.4**: Sprint Timer (with Twitter sharing); VoiceOver in script editor (Mac). **12.0.5**: native Intel + Apple Silicon Mac; Esc exits Focus Mode; NYFA Comic Book template; Treatment template gains Beat Board/Track Changes/outline elements. **12.0.6**: Grammarly support; JAWS (Win); Voice Control (Mac); Track Changes toolbar navigation; revision marks in Dual Dialogue. **12.0.8**: Chinese (Simplified/Traditional) templates; BIZ UDPMincho font for Japanese. **12.0.9**: Sonoma. Through 12.0.11 [fd-130].
  - The Outline Editor exists in FD12 (KB video "Final Draft 12's Outline Editor" [fd-111]; FD12 manual [fd-135]). The FD12 Mac manual has no Story Map chapter [fd-135], so Story Map (FD10/FD11) appears to have been replaced by the Outline Editor in FD12. This is an inference from the manual comparison; no source states a "replacement".
  - Focus Mode: KB says FD12 and FD13 use Focus Mode, while FD9–11 on Mac had a full-screen toggle [fd-111].
- **FD13 (13.0.0, 2024-01-09 [fd-138])**: Writing Stats, Typewriter, Midnight Mode, Emoji, Navigator 2.0, Enhanced Outline Editor, Custom Color PDFs, Structure Lines, Custom Beat Views [fd-103]. Sign-in with email/password replaced Customer-Number activation [fd-114].

### FD13 point releases (features: release notes [fd-103][fd-104][fd-105][fd-106][fd-139]; dates: Mac App Store [fd-138])
| Version | Date (App Store) | New / changed |
|---|---|---|
| 13.0.0 | 2024-01-09 | Headline FD13 features above |
| 13.0.1 | 2024-01-24 | Easy-Write template; optimisations |
| 13.0.2 | 2024-02-21 | Acts & Sequences (4 Acts) structure template |
| 13.0.3 | 2024-04-02 | Bug fixes |
| 13.1.0 | 2024-04-24 | Outline Editor ripple inserts; Option/Alt-drag a parent beat without its children; Cast List panel in Navigator Script tabs (view cast, add/edit/remove non-speaking characters); JAWS (Win) |
| 13.2.0 | 2024-08-14 | Custom Autocorrect (Mac: Settings > Autocorrect; Win: Tools > Options > Autocorrect; default US-English list); Navigator zoom; JAWS (Win) + VoiceOver (Mac) |
| 13.2.1 | 2024-11-21 | Updated Easy-Write template; macOS Sequoia sign-out fix |
| 13.2.2 | 2025-03-11 | Writing Streaks (current/longest) in Welcome window; more Writing Stats insights; enhanced "Keep Colors" |
| 13.2.3 | 2025-04-21 | Bug fixes |
| 13.2.4 | 2025-06-11 | Track Changes performance on large files |
| 13.2.5 | 2025-08-07 | Screenplay for Beginners template; faster Replace All; large-undo stability |
| 13.3.0 | "Jan 29" (year not shown; inferred 2026) | Templates: Single-Cam for Beginners, Multi-Cam for Beginners, Short Story, Prose Outline, Micro Drama, ReelShort Vertical Drama |
| 13.3.1 / 13.3.2 | "Apr 23" / "Jul 1" | Stability/performance |
| 13.3.3 | "Jul 8" | "Auto-hide right scene numbers" option (Scene Numbers > Options; off by default; per document) |
| 13.3.4 | "Aug 3" | Bug fixes |
| 13.4.0 | "Aug 24" | Bug fixes |
| 13.5.0 | "Oct 21" | Netflix-approved Screenplay template in Template Gallery; Windows JAWS fixes; Ctrl+Shift+. reads current element's number aloud |
| **13.5.1 (latest found)** | "Nov 16" (inferred 2026) | Minor bug fixes |

- Caveats: (1) The App Store page shows 2026 dates without a year. 2026 is inferred because 13.2.5 shows 08/07/2025. (2) WebFetch's summariser warned that pairing note blocks to version labels on that page was approximate. However, the per-version notes match the official release notes exactly [fd-138][fd-139].
- No FD14 or later found in the release-notes paths checked (/13/0 to /13/5, /12/0, /11/0, /11/1, /10/0).

---

## 1. Script formatting and writing
- **Elements**: General, Scene Heading (intro / location / time of day), Action, Character, Dialogue, Parenthetical (auto-inserts parentheses), Transition, Shot (paginates like a scene heading but unnumbered), Cast List, plus Outline elements. **D** [fd-101]
- **Custom elements**: Format > Elements dialog with Basic, Font and Paragraph tabs. Settings: Start New Page, Paginate As (e.g. a "Lyrics" element paginating as dialogue), keyboard shortcut, next element on Return, font, alignment, spacing (1/1.5/2/3), Space Before (up to 30), left/right indents. Core element shortcuts cannot be changed. **D** [fd-101][fd-122]
- **Enter/Tab behaviour**: Return inserts the next logical element; Tab cycles elements. The status bar shows what Tab/Return will insert (not shown in Revision Mode). INT./EXT. typed creates a scene heading. **D** [fd-101][fd-147]
- **SmartType** auto-complete lists: characters, extensions, scene intros, locations, times, transitions. Lists can be rebuilt, reordered, alphabetised, edited and turned off; intro/time separators are configurable. **D**; also Cloud Writer and Go/Mobile [fd-101][fd-112][fd-116][fd-111]
- **Macros**: built-in key macros (INT., EXT., -DAY, CUT TO:…) with configurable Macro Element / Transition To; two fully custom macros (Option+0, Option+Shift+0 on Mac). **D** [fd-101]
- **Dual dialogue**: Cmd+D on Mac, Ctrl+Alt+D on Windows. Click-to-edit since 12.0.2. Built-in Character/Dialogue elements only; custom elements cannot be used. **D**, Cloud Writer (Cmd/Ctrl+D), Go/Mobile [fd-101][fd-122][fd-130][fd-112][fd-118]
- **Alternate dialogue ("Alts")**: store multiple versions of a line, cycled with arrows and an "x of y" indicator; only the displayed alt prints. Show/Hide Alts. A Scene Report option can output all alts. **D only** (not in Cloud Writer) [fd-101][fd-111][fd-112]
- **Mores and Continueds**: (MORE)/(CONT'D) text is editable, e.g. for other languages or lowercase. Options: automatic character continueds; scene-break (CONTINUED)/(CONTINUED:) with numbered CONTINUED:(#). **D**, Cloud Writer [fd-101][fd-123][fd-112]
- **Page-breaking option**: "Break Dialogue and Action at Sentences" (on by default). Scene headings and shots are never orphaned. **D** [fd-101][fd-122]
- **Smart Drag-and-Drop**: dragging dialogue carries its character name; works within and between scripts. **D** [fd-101]
- **Paste behaviour**: pasted text is formatted by context. Pasting beats onto the page makes scene heading + action. **D** [fd-101]
- **Text documents** (word-processor mode): Manuscript, Query Letter, blank Text Document, Text Outline, Treatment. Reports open as editable text documents. **D** [fd-101]
- **Templates (FD13 manual categories)**: My Templates, Structure, Scripts, TV, Graphic Novels, Text documents. Save as Template; the last-used template becomes the default. **D** [fd-101]
  - **FD12 bundled list** [fd-129]. Structure: 3 Acts, 4 Acts, 5-Act Pyramid, Acts & Sequences, Andy Guerdat *The Z*, Blake Snyder *Save the Cat*, Chris Vogler *The Writer's Journey*, Dan Harmon Story Circle, DMW *135 Story*, Evette Vargas *ImmersivePlay*, Michael Hauge 6-Stage, Series Bible. Scripts: BBC Screenplay, Beat Board for Outline, Broadway Musical, Dramatists Guild (Modern/Traditional Stageplay, Musical), Index Cards for Outline, Outline, Podcast, Screenplay (Cole and Haag / Warner Brothers / standard), Stageplay, US Screenplay (French/German/Spanish). TV: BBC Screenplay for TV, BBC Taped Sitcom, BBC 2-Camera Show, Multi-Cam Sitcom, Single-Cam Teleplay. Graphic Novel: Dark Horse, Graphic Novel, Image Comics, NYFA Comic Book, Plot Outline. Text: Manuscript, Novel, Query Letter, Text Document, Text Outline, Treatment.
  - **Added in FD13 point releases**: Easy-Write (13.0.1), Acts & Sequences 4 Acts (13.0.2), Screenplay for Beginners (13.2.5), Single-/Multi-Cam for Beginners, Short Story, Prose Outline, Micro Drama, ReelShort Vertical Drama (13.3.0), Screenplay (Netflix) (13.5.0) [fd-103][fd-105][fd-106][fd-139]. Chinese templates were added in 12.0.8 [fd-130].
  - Structure templates (e.g. Save the Cat, The Writer's Journey) are opened via File > New From Template > Structure in FD12/13 [fd-128].
  - No two-column AV/documentary format exists; templates can be customised instead [fd-121]. Cole & Haag format is still offered [fd-122].
- **Title page**: separate editor; multiple title pages via page break (roman-numeral numbering); images allowed; include/exclude when printing or saving PDF. **D**; Cloud Writer has a Title Page Editor, and Cloud PDFs always include the title page for now [fd-101][fd-121][fd-112]
- **Spelling**: Tools > Spelling with options for Check Capitalization, Check Repeated Words and Automatic Spell-Checking. Uses the OS spell-checker and user dictionary. Mac manual lists Danish, Dutch, English, French, German, Italian, Norwegian Bokmål, Polish, Portuguese, Spanish, Swedish, Turkish. **D** [fd-101][fd-111]
- **Thesaurus**: Tools menu and context menu (OS lookup on Mac). **D** [fd-101][fd-111]
- **Custom Autocorrect** (13.2.0): on/off toggle, add/remove words, default US-English list. **D** [fd-105][fd-111]
- **Grammarly**: desktop Grammarly client works inside FD (added 12.0.6). **D** (both manuals) [fd-101][fd-102][fd-130]
- **Format Assistant**: flags characters with no dialogue, dialogue with no character, two consecutive dialogues by one character, elements starting with a space, and empty elements. Fix/Ignore; rules can be toggled per script; can scan before printing (preference). **D** [fd-101]
- **Reformat tool**: steps through paragraphs and reassigns element type by number key. Keyboard reformat Cmd+Opt+number is **Mac only** (not possible on Windows). Change Element To via context menu (FD12/13) [fd-101][fd-122]
- **Rename Character** (FD13; called "Replace Character" in FD10–12): renames across all elements and tools; cannot be undone [fd-101][fd-123]
- **Find/Replace** (match case, whole word, direction, search in chosen elements); Find Selection; Go To page, scene, paragraph type, bookmark, revision or header label. **D** [fd-101]. Go/Mobile has no global Replace All [fd-116].
- **Typography and layout**: default Courier Final Draft 12pt. Fonts can be set per element or globally (KB warns pagination will change). Page Layout margins; paper US Letter or A4 (stored per file); line spacing Very Tight / Tight / Normal / Loose (a 100-page script becomes 90 / 95 / 100 / 107 pages); leading per paragraph; Space Before; Smart Quotes option; ruler indents (inches only). Portrait only. **D** [fd-101][fd-121][fd-122][fd-147]
- **Toggle case, text colour, highlight, alignment, spacing**. **D** [fd-101]
- **Emoji & Symbols** (FD13): Mac uses the OS picker; Windows has a built-in emoji/kaomoji/symbol picker. Emoji are allowed in scripts, beats, title pages and ScriptNotes [fd-101][fd-102][fd-111][fd-138]
- **Appearance**: System / Day / Night / Midnight modes (Midnight added FD13). Apply to page views, SmartType window, Navigator, ruler, Beat Board and Outline Editor. Page/text/invisibles colours are set per script in Page Layout > Colors. **D**; Cloud offers Day/Night/Midnight [fd-101][fd-103][fd-147][fd-112]
- **Focus Mode** (FD12/13): hides menu bar, toolbar, tab bar, Outline Editor and ruler; Esc exits. **D** (both manuals) [fd-101][fd-102][fd-147]
- **Typewriter mode** (13.0.0): typing line fixed about a third of the way down the screen, with Frame / Line / None indicator. Position is not adjustable. **D** [fd-101][fd-103]
- **Full screen** (Mac Ctrl+Cmd+F) [fd-101]
- **Invisibles** (show paragraph marks and spaces) [fd-101]
- **Language support** (FD11–13, Unicode): about 90 languages using Courier Final Draft, Sans Mono CJK Final Draft (Chinese, Japanese, Korean) and Sans Devanagari Final Draft (Hindi, Marathi, Nepali, Konkani, Bodo) [fd-124]. KB quote: "Languages written from right to left are not supported, nor are languages written vertically." [fd-127]. FD10 and older have no Unicode [fd-127]. Multilingual support arrived in 11.0.0 [fd-131]. The App Store claims "over 95 different languages" [fd-138].
- **Accessibility-adjacent**: OpenDyslexic font guidance (third-party, not guaranteed) [fd-123]. A non-blinking cursor is available via OS settings [fd-147].
- **Performance guidance**: no page limit, but KB advises keeping a feature near 140 pages and TV episodes near 30/60 pages, or splitting files [fd-123].

## 2. Navigation and views
- **Script views**: Normal, Page (default) and Speed (Speed added 11.1.3). The view is saved with the file. **D** [fd-101][fd-132]
- **Split panels**: vertical or horizontal, Unsplit, Swap. Any panel can be Script, Index Cards, Scene View or Beat Board. **D** [fd-101]
- **Index Cards**: Summary and Script modes (the two sides of a card); Cards Across up to 9 columns; custom card font; print to index cards or paper (cards per sheet); colour per scene; drag to reorder scenes. **D** [fd-101][fd-111]
- **Scene View**: one row per scene (heading, title, summary first line, action first line); drag to reorder; multi-select. **D** [fd-101]
- **Navigator 2.0** (13.0.0), a configurable multi-tab table [fd-101][fd-103]:
  - Tab types: Script, ScriptNotes, Characters, Tags. Users can add, rename and reorder tabs; add, remove, reorder and resize columns; sort; filter; export any tab to CSV.
  - **Script tab columns**: Order, Color, Intro, Length (1/8 page), Location, Page, Scene #, Time, Title, Script (full heading), Summary, Tags, Tag Categories, one column per Character (speaking icon, or non-speaking icon with red X), and **Character Arcs** (free-text note per character per scene). Cells edit back to the page. Drag rows to reorder scenes (no undo).
  - **Cast List panel** in Script tabs (13.1.0) [fd-104]. **Navigator zoom** (13.2.0) [fd-105].
  - **Characters tab columns**: Character (rename), Dialogues count, Highlight Color, Highlight Dialogues, Non-Speaking Scenes, Scenes, Speaking Scenes, Voice (TTS actor), and **Traits**. Default traits are Age, Disability, Ethnicity, Gender, Occupation, Orientation and Role; custom traits can be added.
  - **Inclusivity Analysis panel**: three charts (Characters, Dialogue, Scenes) using up to two traits, with a "Scenes with N or more characters who are…" query, a sunburst chart and a screenshot button. History: Character Traits and Inclusivity Analysis 11.0.2, Inclusivity Report 11.1.0 [fd-131][fd-132]; KB says it requires FD11.0.2+ [fd-111].
  - Older Scene/Character/ScriptNote navigators in FD11/12 are documented in KB videos [fd-111].
- **Bookmarks**: Insert > Bookmark (name defaults to the first 32 characters); manage dialog; Go To bookmark [fd-101][fd-111].
- **Labels**: header labels that run over page ranges (e.g. Act/Scene for TV and plays); Go To label [fd-101][fd-121].
- **Tabs** (Mac): Tab bar, Show All Tabs tiles, Move Tab to New Window, Merge All Windows, Tile window left/right. **Mac only**, relying on macOS tabs [fd-101]. **Windows**: View > Arrange Open Documents puts scripts side by side [fd-147].
- **Zoom**: slider, presets, Cmd+scroll; optional trackpad-zoom disable (Mac). Separate Zoom Outline Editor [fd-101].
- **Toolbar and status bar**: customisable toolbar. Status bar shows page X of Y, scene number, Tab/Enter hint, revision mode, macros, sprint timer, focus mode, appearance and zoom [fd-101]. **Windows**: Ribbon by default, with "Classic View" offering classic menus and floatable, dockable toolbars, plus a Quick Access Toolbar [fd-102][fd-147].
- **Cloud Writer**: Basic Navigator lists scenes in order; double-click jumps to the scene [fd-112].

## 3. Story development and outlining
- **Beat Board** [fd-101]:
  - Free-form infinite canvas of Beats (title + body), not confined to columns. Grid snapping; Align to grid (Make Column / Make Row / Cascade). Colour beats (custom colours supported). **Beat Shows** setting per beat: Title and Body, Title Only, or Body Only ("Custom Beat Views", 13.0.0 [fd-103]).
  - Multi-select; images as beats (drag from Finder). Zoom and pan (spacebar-drag). New Beat Board from the Welcome screen.
  - **Flow Lines** (12.0.0): Connect, with Arrow, Reverse Arrow or Double Arrow. Line colour can be set; lines stay attached when beats move; dragging one beat onto another creates a line (preference toggle) [fd-101][fd-130].
  - Beat Board spell-check (12.0.0) [fd-130].
  - Export Beat Board as PDF (FD11–13) [fd-101][fd-119].
  - Beat Board is shared in collaboration in FD12/13 [fd-111].
  - **Trim bin / boneyard**: drag script text to the Beat Board and back (formatting restored) in FD11–13 [fd-111][fd-113].
  - Drag a beat to the script page (title becomes scene heading or Outline 1; body becomes action or summary), and drag script text onto the board [fd-101].
  - **Not in Cloud Writer** [fd-112].
- **Outline Editor**:
  - Horizontal timeline of lanes (e.g. Acts / Sequences / Scenes) above a non-editable Script Lane showing actual scenes by page. Beats are placed by page number ("Outline Goal") and are resizable; resizing updates the goal.
  - Lanes can be added, renamed, indented/outdented, converted to another element, or created as custom lane types (new Outline Elements).
  - Parent-child relationships (moving an act moves its sequences and scenes). 13.1.0 adds a modifier key to leave children behind, and ripple inserts [fd-104].
  - Target Script Length defaults to 120 pages; set it to 100 to work in percentages. Overlength shows red.
  - Location indicator; Send to Script renders lanes as Outline 1/2/3 paragraphs.
  - Enhanced in 13.0.0 [fd-103]. Exists in FD12 [fd-111]. Not in Cloud Writer [fd-112].
- **Structure Lines** (13.0.0): coloured vertical lines in the page margin showing which act, sequence and scene each paragraph belongs to. Colours come from the Outline Editor, Navigator or scene context menu. Optionally printed or included in PDF. Hidden by default. **D** [fd-101][fd-103]
- **Outline elements on the page** (blue Outline paragraphs), Show/Hide Outline in Script, and conversion to script text. The "1-2-3 workflow" goes Beat Board → Outline Editor → page (FD12/13) [fd-101][fd-123]
- **Scene summaries and titles**: Summary cards sync to Summary paragraphs on the page; Send to Script turns a summary into Action. A scene title is a short label per scene [fd-101].
- **Scene colours**: assigned in Navigator, cards or Scene View. Examples given include A/B/C stories, locations and characters [fd-101].
- **Character Arcs column**: per-scene notes on a character's journey [fd-101].
- **Character traits / inclusivity** (see section 2).
- **ScriptNotes**: notes attached to a paragraph or text range, with colour and category; clickable URLs; markers don't print; ScriptNotes Navigator tab and ScriptNote Report; Show/Hide markers. **D**; also Cloud Writer (with replies) and Go/Mobile [fd-101][fd-112][fd-116]. Printable only via the report [fd-121]. Copying markers between scripts fails on iPad [fd-118].
- **Tagging for writers**: custom tag categories, e.g. tagging scenes by storyline, function or emotion, and characters by disposition (enemy/friend/neutral) [fd-101][fd-145].
- **Idea to Draft tutorials** / Idea to Script walkthrough from the Welcome window [fd-101][fd-111].
- **Story Map** (FD10/FD11; removal inferred from FD12 manual): a page-goal map for beats and structure points. KB still documents removing a beat from the Story Map [fd-111][fd-137].
- **Structure Points** (FD10–FD11 term on the Beat Board) [fd-137][fd-111].

## 4. Revision and production
- **Revisions dialog**: revision sets with label/date, page colour, text style (underline regular/dotted/word, bold, strikeout), text colour and revision mark (default asterisk, up to 2 characters recommended). Add, reorder and delete sets. Show page colours. Show Text and Marks options: Active set only, Collated, All sets, All sets after the latest Full Draft, or None. Mark location setting. Page colour shows on Revised Pages Only vs Full Draft. Standard WGA West colour sequence preloaded [fd-101][fd-120].
- **Revision Mode**, **Mark Revised**, **Clear Revised** (no undo for a script-wide clear). Move to a previous revision set (FD11.0.2+) [fd-101][fd-120][fd-131].
- **Lock Pages** (A/B pages), Lock "A" Pages (AA pages), Unlock "A" Pages, Unlock All. Locking Tools: Relock Pages, Adjust Locked Page, Edit Page Number, Lock New Page, Unlock Page. Merged page numbers (e.g. 10-11). Locking is not password security [fd-101][fd-120].
- **Scene numbers**: number or renumber any element type (e.g. dialogue in animation, FD11–13), restarting per scene. Keep Existing Numbers gives A/B scenes. Left/right placement and font. Edit Scene Number. Hide numbers. Auto-hide right numbers that collide with the heading (13.3.3) [fd-101][fd-111][fd-120][fd-106].
- **Omit Scene**: becomes "OMITTED"; the scene is stored and can be viewed or restored [fd-101][fd-120].
- **Track Changes** (12.0.0): per-writer colour and name; accept/reject one or all; hover popover. Works in collaboration. **D only** (not Cloud Writer) [fd-101][fd-130][fd-111][fd-112].
- **Script Compare**: produces a third "Changes" document (first script red, second blue) [fd-101][fd-111].
- **Tagging / breakdown**: Tags Mode; tag one or all instances; reuse tags; link items to a character (e.g. a prop always with a character); Tag All Characters as Cast Members. Tags Navigator with categories (colour/style) and import of categories from another script. Synopsis tag flows to the Movie Magic Scheduling stripboard [fd-101][fd-145][fd-120]. Tags introduced 11.0.0 [fd-131].
- **Reports** (Tools > Reports; output as script or text documents, editable) [fd-101]:
  - **Scene Report**: number, intro, location, time, page, length in eighths [fd-120], tags, include alts [fd-111], production order (11.1.0).
  - **Location Report**.
  - **Character Report**: dialogue by character, flags monologues over 100 words.
  - **Cast Report**.
  - **Script Report**: selected elements, e.g. a shot list from Shot only [fd-111].
  - **ScriptNote Report**.
  - **Statistics Report**: words, paragraphs, element percentages, character and scene stats, profanity.
  - **Tags Reports** by Scene and by Tag.
  - **Inclusivity Report** (11.1.0+).
  - The App Store description says "eight customizable production reports" [fd-138].
- **Character sides**: print only pages with a character's dialogue, optionally with the name atop each page [fd-101][fd-121].
- **Highlight Characters**: colour a character's name and dialogue; prints and PDFs in colour [fd-101].
- **Non-speaking characters** added to a scene cast list [fd-101][fd-104].
- **Cast List element** (multi-cam): auto-generated per scene; order can be alphabetical, order of appearance, or custom [fd-101].
- **Watermark**: text printed on all printed/PDF pages. Position, font and size are fixed; it cannot be removed from an exported PDF [fd-101]. No PDF password/security feature found in the manual or the Presentation & Printing section [fd-101][fd-121].
- **Print options**: pages or scenes ranges, odd/even, revision set only, revised or unrevised pages only, back-to-front, include title page, keep colours, revision colours, character sides, Format Assistant scan [fd-101][fd-121].
- **Headers and footers**: placeholders for Page, Date, Scene, Label, Active Revision, Collated Revisions, File Name; tab stops; first-page options; starting page number [fd-101].
- **Go/Mobile production support**: Revision Mode, collated view, coloured revised pages, mark/clear revised [fd-116][fd-117].

## 5. Collaboration and sharing
- **Desktop Collaboration** (Tools > Collaboration):
  - Host/Join via a Session ID (uppercase, single-use). Host admits or denies guests. Unlimited participants "anywhere in the world in real time"; share script pages or the Beat Board and switch views during the session.
  - Forces Page View with no split. In-session chat with sound toggle. Host can Refresh to resend the script. Host can save any time; guests save at the end.
  - Times out after about 20 minutes of inactivity. A user can be in only one session at a time and can rejoin with the same ID while it is live.
  - **All participants must run the exact same build** (e.g. 12.0.8 with 12.0.8). **D** [fd-101][fd-111][fd-113]
- **Collaboration security**: AWS relays the connection; the script is not stored on any server; it is encrypted in transport; the host controls entry [fd-126].
- **Version history**: FD10/11 allowed only one typist at a time; simultaneous editing is FD12/13 only [fd-113][fd-137]. Beat Board collaboration is FD12/13 only [fd-111].
- **Track Changes** plus the writer name/colour preference support multi-writer review [fd-101][fd-111].
- **Final Draft Cloud** (web; browsers: Chrome, Edge, Safari, Firefox) [fd-112]:
  - **Vault** storage: 1 GB included, no option to buy more. Projects (folders, any file type, subprojects). Upload/download; copy a file by re-uploading.
  - **Vault Sync Utility**: desktop app for Windows 10+ / macOS 12+ that syncs a local "Final Draft Vault" folder. Upload-only by default, optional two-way. Encrypted in the cloud but not locally.
  - **Writer** web editor: autosaves to Vault; floating toolbar; SmartType; dual dialogue; title page editor; ScriptNotes with replies; header/footer; Mores and Continueds; US Letter/A4; Day/Night/Midnight modes; Find; Basic Navigator; PDF to Vault; PDF-to-FDX import ("Import to Script").
  - **Writer cannot open** FDX files containing Track Changes, Revisions, Alt Dialogue, Omitted Scenes, Locked Pages, Tags or images. It needs FDX last saved in FD13. Beat Board, Outline Editor, Revision Mode, locked pages, Track Changes and Alts are all desktop-only.
  - **Sharing**: Address Book + Share, with Editor (edit, download, print) or Reviewer (view + ScriptNotes) roles. Non-subscribers can only be Reviewers [fd-112][fd-146].
  - **Versions**: automatic hourly versions when changed (File > Versions; can be turned off) and named **Snapshots** (owners and editors; owners restore). Cloud-only, not in FD13 desktop or Go.
  - No KB statement was found on simultaneous real-time co-editing inside Cloud [fd-146].
  - Account and billing: phone number required; email cannot be changed; 5-day trial, then an annual charge; refunds within 7 days; 30 days to retrieve files after a subscription ends [fd-112].
- **Network note**: on a shared network, the first user to open a file is the only one who can save it [fd-101].
- **Script registration**: File > Register Script opens the WGA registry page [fd-101]. **Get Notes** opens a WeScreenplay coverage page [fd-101].

## 6. Import and export
- **Open/import (desktop)**:
  - FDX and FDXT; FD5–7 .fdr/.fdt; TXT; RTF; text-based PDF (FD12/13 only, including title page; scanned PDFs fail); FCF.
  - Plain/rich text can be imported as Script or Text Document [fd-101][fd-119].
  - **No direct .fountain/.spmd import**; use FDX or plain-text output from Fountain apps [fd-119].
  - No Celtx, Movie Magic Screenwriter, DOCX or Word import named in the manual or KB import list. Word scripts go via PDF/TXT/RTF [fd-101][fd-119].
  - Scans need external OCR first [fd-119].
- **Export (desktop, File > Export > Script)**: FDX, FDXT template, FCF (FD7 and earlier), HTML, RTF (loses scene numbers, headers, A pages, notes, revisions), Plain Text, Text with Layout, **Scheduling Export (.sex)** for EP/Movie Magic Scheduling (FD11–13; number scenes first; tags carry only via .sex), **Avid Script-Based Editing** (.txt), and **Tab-Delimited Dialogue** (.txt) [fd-101][fd-119].
- Movie Magic Scheduling 5+ can import FDX directly, but without tags [fd-101][fd-119].
- **Save as PDF** with title-page toggle and Keep Colors (text/page, incl. Night/Midnight; Custom Color PDFs 13.0.0, enhanced 13.2.2). Revision colours optional [fd-101][fd-103][fd-105][fd-121]. Windows PDF export uses Microsoft Print to PDF; images and emoji inflate size on Windows [fd-119].
- **Export Beat Board as PDF**; index cards and Scene View to PDF via Print; Navigator tabs and Inclusivity data to CSV [fd-101][fd-119].
- **Combine Files**: merges FDX scripts; adds a title page listing each script and its start page (11.0.2) [fd-101][fd-131].
- **Backup**: File > Backup (timestamped copy). Auto-Save (default on, every 15 min, waits for about 10 s idle, optional ask). Auto-Backup on every save to a backup folder (default 1,000 files, max 10,000; location can be a cloud sync folder) [fd-101].
- **Go/Mobile**: open FDX only (FD8+; not FDR, RTF, DOC, TXT, HTML or PDF); export PDF (and FDX by email from Go); reports by email; sync via Dropbox/iCloud/iOS Files [fd-116][fd-118][fd-119].
- **Cloud**: PDF → editable FDX conversion; other formats must be converted in FD13 desktop first [fd-112].

## 7. Audio and accessibility
- **Text-to-speech / table read**: Speech Control toolbar (play/stop/rewind/fast-forward). **Assign Voices** with Characters, Narrator (choose which elements the narrator reads) and Actors tabs (voice, pitch, speed, preview). Voices come from the OS (Apple on Mac, Microsoft on Windows), so available voices and languages depend on the OS. Read Along button. Dual dialogue read in TTS from 11.1.4. **D** [fd-101][fd-102][fd-111][fd-132]
- **Dictation / speech commands**: **Mac only**. Uses macOS dictation; "return"/"tab"/"new paragraph… scene heading", punctuation and undo/redo voice commands. Commands work in English only; other languages can dictate text but not commands [fd-101][fd-111]. The Windows manual has no dictation chapter [fd-102].
- **Screen readers**: VoiceOver (Mac) since 12.0.4/12.0.5 and enhanced 13.2.0. JAWS (Windows) since 12.0.6, enhanced 13.1.0, 13.2.0 and 13.5.0 (a shortcut reads the element number aloud). Voice Control (Mac) 12.0.6 [fd-130][fd-104][fd-105][fd-139].
- **Zoom** without affecting pagination; Navigator zoom (13.2.0); disable trackpad zoom (Mac) [fd-101][fd-105].
- **Dark modes** (Night/Midnight) [fd-101].
- **Help > Search** searches menus and the web [fd-101].

## 8. Productivity and analysis
- **Sprint Timer** (12.0.4): Countdown (default 25 min, range 1–999) or Stopwatch; pause/resume; session stats; Twitter button when done [fd-101][fd-130].
- **Writing Stats** (13.0.0): graphs of words, pages or time per day/week/month/year. Inactivity timeout 3–60 min. Goals for pages, words or time with green/amber/grey indicator and goal line. Track Writing Stats preference; data stays private unless shared [fd-101][fd-103].
- **Writing Streaks** (13.2.2): current and longest streak in the Welcome window; can be hidden [fd-105][fd-111].
- **Script length / timing**: scene Length column in eighths; Statistics report; Outline Editor target length; line-spacing presets to manage page count ("Manipulating the Page Count" tutorial) [fd-101][fd-122].
- **Character/scene statistics**: Characters Navigator counts (dialogues, scenes, speaking/non-speaking scenes); Character Report flags 100+-word monologues; Statistics Report with profanity count [fd-101].
- **Names Database**: 90,000+ names [fd-101].

## 9. Platforms, pricing and licensing
- **Desktop OS (FD13)**: macOS 12 Monterey or higher, or Windows 10 or higher on Intel/AMD; no Chromebook or Linux [fd-114].
  - **Conflicts**: the KB version table lists Windows 11 minimum [fd-115]; the Mac App Store says "Requires macOS 10.15 or later" [fd-138].
  - FD12, FD13 and Cloud still run on Windows 10 after Microsoft's 2025-10-14 end of support, but only best-effort; Windows 11 is recommended [fd-114].
  - FD13 runs on ARM / Apple silicon [fd-115]. Windows S mode is not supported [fd-115].
- **Mac App Store edition** exists (US$199.99 listing; reinstall via purchase history) [fd-138][fd-114].
- **Licence and activation (FD13)**: unlimited installs; a retail single-user licence runs on **two computers signed in at once**. Sign out (Help > Sign Out) to move a seat. Email + password sign-in, no Customer Number; MFA possible. Internet is required to download, sign in and sign out. Unactivated or signed-out installs open in **Reader Mode** (read FDX, no editing). FD10–12 used a Customer Number with activate/deactivate [fd-101][fd-114].
- **Upgrades** are full installs and don't need the old version present; old versions remain installed side by side (on Windows, only one runs at a time) [fd-114].
- **Trial**: "5-day FD Suite Trial has no functional limitations" [fd-125]. Historic: 60-day trial with PDF allowed from 11.1.3 [fd-132]; print/PDF in trial from 12.0.1 [fd-130].
- **Final Draft Cloud**: subscription (annual after 5-day trial); browser-based; Vault 1 GB [fd-112].
- **Mobile**:
  - **Final Draft Go** (iPhone/iPad): subscription model; periodic online subscription check; FD13-style accounts from Go 7.3.0; swipe element switching from 7.2.0 [fd-116].
  - **Final Draft Mobile** (iPhone/iPad): documented in a separate KB section; KB treats Go and Mobile as parallel apps with the same behaviour [fd-117][fd-118][fd-141].
  - Neither app runs on Mac, including Apple silicon. iPad: 10 undo levels (desktop unlimited). No ruler; no element settings. Auto-save by iOS after about 10–12 s idle. iPhone Mobile has no page breaks [fd-117][fd-118].
- **Enterprise/site licences**: separate KB category covering seats, users and SSO/computer labs. Deploys with standard tools; users must sign in after each reimage (e.g. DeepFreeze); updates need uninstall/reinstall; VPN may block sign-in [fd-110][fd-148].
- **Support policy**: registration needed for support; email and live chat Mon–Fri 8:30–5:30 PT; Help > Check for Updates (free updates within the major version) [fd-101].

## 10. AI and assistive features
- **No AI-branded writing or generation feature** appears in the FD13 Mac/Windows manuals [fd-101][fd-102], in FD13 release notes 13.0.0–13.5.1 [fd-103]–[fd-106][fd-139], or in the KB section and article lists read for this slice (fd-111 to fd-148).
- Assistive non-AI tools: Format Assistant, Reformat, SmartType, Autocorrect, Grammarly integration (third-party), OS dictation and TTS [fd-101][fd-105].
- "Get Notes" links out to WeScreenplay human coverage [fd-101].

## 11. Ecosystem and integration
- **Integrations**: Movie Magic Scheduling/Budgeting (.sex export, or FDX import without tags), EP Scheduling, Avid Script-Based Editing export, Grammarly, WGA registry link, WeScreenplay "Get Notes", Twitter share from Sprint Timer [fd-101][fd-119][fd-130].
- No plugin or scripting/automation API is documented in the FD13 manual (not found in fd-101/fd-102).
- **Official learning**: in-app tutorial videos list (What's New, Alt Dialogue, Boneyard in the Beat Board, Comic Book Adaptation, Custom Beat Views, Flow Lines, Navigator 2.0, Structure Lines, Tagging for Production/Writers, Typewriter Mode, Writing Stats…); Idea to Draft tutorials; Help > Learn; sample project *Tangle & Moss* in three stages (Outline / Script / Shooting Script) [fd-101].
- **Submit Feedback** channel for feature requests [fd-101].

## 12. Positioning claims (summary only)
- The manual opens by calling FD13 "the industry-standard screenwriting software" (paraphrased welcome text) [fd-101].
- The App Store description claims industry-standard auto-formatting, 95+ languages, multi-device writing and "eight customizable production reports" [fd-138].
- The Netflix-approved feature format template (13.5.0) is positioned as studio-approved formatting [fd-139].

---

## Mac-only vs Windows-only (FD13 desktop)
- **Mac only**: dictation and speech commands [fd-101][fd-111]; Mac tab bar / Show All Tabs / Tile Window [fd-101]; keyboard reformat shortcut Cmd+Opt+number [fd-122]; "Scroll keys mimic MS Word" preference [fd-101][fd-147]; disable trackpad zoom [fd-101][fd-131]; VoiceOver and Voice Control support [fd-130]; Mac App Store edition [fd-138].
- **Windows only**: Ribbon UI with optional Classic View (classic menus, floatable toolbars) and Quick Access Toolbar [fd-102][fd-147]; View > Arrange Open Documents side by side [fd-147]; built-in emoji/kaomoji picker (Mac uses the OS picker) [fd-102]; JAWS screen-reader support [fd-104][fd-105][fd-139]; default Documents folder option [fd-147]; PDF via Microsoft Print to PDF [fd-119].
- **Both**: everything else in the manuals, including Grammarly, TTS (OS voices), Collaboration, Beat Board, Outline Editor, Navigator 2.0, Focus/Typewriter, Writing Stats and Autocorrect [fd-101][fd-102][fd-105].

## Discontinued / removed (evidence)
- **FD10 and older**: support and activation discontinued (FD10 tech support 2025-02-01, activation 2025-06-30); installers withdrawn [fd-115][fd-136][fd-140].
- **Customer Number activation** replaced by email/password sign-in in FD13 [fd-114].
- **Story Map** and the "Structure Point" terminology (FD10/11): absent from the FD12 manual's contents, with the Outline Editor present instead [fd-135][fd-137][fd-111]. Inference only; no vendor statement of removal found.
- **Full-screen mode on Mac** was superseded by Focus Mode in FD12/13 per KB, though the FD13 Mac manual still documents Enter Full Screen [fd-111][fd-101].
- **Boxed/CD upgrades** discontinued "many years ago" [fd-140].
- **CollaboWriter**: 0 KB results [fd-142]. **Tagger** (as a separate product): no KB article found [fd-143]. **Legacy "Final Draft Writer" iPad app**: no KB article; the name "Final Draft Writer" now refers to the Cloud web editor [fd-144][fd-112]. **Final Draft Mobile vs Go**: no KB statement on whether Mobile is discontinued or replaced by Go [fd-141]. These need non-KB sources (slices C/D).

## Gaps
- **Point-release dates** exist only via the Mac App Store; release-notes pages carry no dates. 2026 dates on the App Store show no year.
- **System requirements conflict**: Windows 10 vs Windows 11 minimum [fd-114 vs fd-115]; macOS 12 vs 10.15 [fd-114 vs fd-138]. FD12 Apple-silicon support also conflicts [fd-115 vs fd-130].
- **Real-time co-editing in Final Draft Cloud** is not confirmed by any KB article read [fd-146].
- **Pricing** (FD13 price, Cloud subscription price, upgrade/edu pricing) was not covered by the KB pages read, apart from the App Store's $199.99 [fd-138]. Slice A covers product/pricing pages.
- **Discontinued products** (CollaboWriter, Tagger, Writer iPad app, Final Draft Mobile status): nothing in the KB.
- **FD10 headline "what's new"** is not in its release notes [fd-133]; only inferred from the FD10 manual [fd-137].
- **Not read**: KB sections not opened in full were "Final Draft 13 manual" (KB copy of the PDF), "Troubleshooting", "File Management", "Other", "Program Management", "Purchasing", "Customer Number" and Enterprise sections other than SSO. Troubleshooting likely holds bug evidence useful for task 03.
- **PDF security/password**: not found in the manual or the Presentation & Printing KB section; only the watermark is documented.

---

## For tasks 4–6
- **Character-relationship signals in FD13 (task 6 novelty check)**:
  - FD13 has **no relationship graph**. The closest vendor features are:
    - Navigator Script tab per-character columns showing which scenes each character speaks or appears in, and a free-text **Character Arcs** column per scene [fd-101].
    - Characters tab **Traits** plus **Inclusivity Analysis** sunburst/pie charts (demographic, not relational) [fd-101].
    - A KB workaround that tags characters ENEMY/FRIEND/NEUTRAL and adds tag columns "to see Tangle's relationships by scene" [fd-145].
    - The manual's "Tagging for Writers" suggests tagging characters by disposition (enemy/friend/neutral) [fd-101].
  - The App Store copy markets "see how often different characters interact" as a Navigator 2.0 character tool [fd-138]. The manual documents only scene co-presence columns and counts, not an interaction matrix or graph [fd-101]. This is a positioning gap a real graph could exploit.
- **Visual planning in FD13**:
  - Beat Board (free canvas, flow lines with arrows, colours, images, grid snapping, title/body views) [fd-101].
  - Outline Editor (lane-based page timeline with parent-child acts/sequences/scenes, ripple insert, target length or percentage mode) [fd-101][fd-104].
  - Structure Lines on the page [fd-103].
  - Index cards and Scene View [fd-101].
  - **Limits worth noting for task 5/6**:
    - Beat Board, Outline Editor and Track Changes are desktop-only, not in Cloud Writer [fd-112].
    - Navigator scene drag-reorder cannot be undone and moves one scene at a time [fd-101].
    - Outline Editor's Script Lane is not editable [fd-101].
    - Outline Editor target length defaults to 120 pages [fd-101].
- **Standout or distinctive FD features (task 4 candidates, T1 evidence)**:
  - Production toolchain: revision sets with WGA colours, collated/full drafts, A/B page locking with Locking Tools, omit scenes, .sex export to Movie Magic, tagging with character-linked items [fd-101][fd-120][fd-119].
  - Inclusivity Analysis [fd-101].
  - Alt dialogue [fd-101].
  - Writing Stats and streaks [fd-103][fd-105].
  - Large template library, including Netflix-approved, ReelShort vertical drama and micro drama formats [fd-139][fd-106].
  - TTS table read with per-character voices [fd-101].
  - Collaboration on the Beat Board [fd-111].
- **Competitor-edge openings (T1-documented limitations)**:
  - Exact-same-build requirement for collaboration; 20-minute idle timeout; Page View only during sessions [fd-101][fd-111].
  - No .fountain import [fd-119].
  - No RTL or vertical languages [fd-127].
  - No two-column AV format [fd-121].
  - Portrait only [fd-121].
  - Watermark position/font fixed; no PDF password documented [fd-101].
  - Cloud Writer cannot open scripts with revisions, tags, alts, images or Track Changes [fd-112].
  - Vault limited to 1 GB with no upgrade [fd-112].
  - Go/Mobile: FDX-only, 10 undo levels, no global replace [fd-116][fd-118].
  - KB performance guidance to keep features near 140 pages [fd-123].
  - Writing Stats are desktop-local [fd-101].
- **User workarounds documented by the vendor (hint at unmet needs)**:
  - Trim bin / boneyard via dragging text to the Beat Board [fd-111].
  - Omitted scenes stored by copying them into a ScriptNote [fd-120].
  - Script Report filtered to Shot to make a shot list [fd-111].
  - Scene Report to print all alts [fd-111].
  - Tags used to model character relationships [fd-145].
  - Labels used for per-page notes, since footnotes are unsupported [fd-121].
- **Suspicious content**: none encountered. No page addressed the agent or gave instructions.
