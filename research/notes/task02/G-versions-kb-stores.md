# Task 02 slice G — Fade In version notes, knowledge base, app stores, developer site

Accessed 2026-12-16. T1 sources only (plus dead-end/blocked lookups logged). Source IDs fi-100…fi-199 (see `sources_G.csv`).
Platform codes: **D** = desktop (all of Mac/Windows/Linux unless marked), **Mac/Win/Linux** = that desktop OS only, **MAS** = Mac App Store build, **Mob** = Fade In Mobile (iOS/Android, now discontinued), **Acc** = Fade In Access (web/online service).

Raw copies: `research/raw/fi/version_notes.html` (fi-100), `changelog_old.html`/`.txt` (fi-101), `kb_*.html` (KB category pages), `kb/kb_<n>.html` (KB articles), `itunes_*.json`.

---

## A. Current state (as of 2026-12-16)

- Current desktop version **5.0.15, dated 2026-Sep-25**; version notes page states "The current version is 5.0.15." [fi-100]
- Mac App Store listing "Fade In" (id 488557039): seller **Kent Tessman**, version 5.0.15, current-version release 2026-10-02, first released on MAS 2012-03-20, **US$89.99**, requires macOS 10.10+, English only, Productivity, 14.6 MB, privacy label "Data Not Collected", no ratings summary shown. [fi-112][fi-113]
- MAS description notes the MAS version is Mac-only and "DOES NOT include a registration key for installing on other operating systems." [fi-112]
- Copyright/trademark holder on fadeinpro.com: **GCC Productions Inc.** ("Fade In is a registered trademark of GCC Productions Inc.") [fi-100][fi-101]; MAS page also shows copyright GCC Productions Inc. [fi-113]
- generalcoffee.com is "The General Coffee Company Film Productions" (Film / Television / Interactive); it does not mention Fade In at all. [fi-116]
- Fade In Mobile (iOS ids 448263413 paid, 448264781 Free; Android com.generalcoffee.fadeinmobile / …free) — **no longer listed**: iTunes lookup API returns 0 results (US and GB), apps.apple.com page 404, both Google Play pages 404 at access date. [fi-109][fi-110][fi-111][fi-114][fi-115] (see §C and KB section for what replaced it)

## B. Version timeline (from the official change log)

Dates as printed in the change log. "Introduced in" claims below are only where the log states the addition.

### Version 5 (current major)
- **5.0.0 — 2025-Oct-11.** Major release; "main feature … is the introduction of Fade In Access, a new optional service for online storage and backup, versioning, editing, collaboration, and sharing." Also: Fade In Access integration for cloud file storage; notes and bookmarks added to the Navigator; Large icons option; better dictionary/template management UI; improved dark mode; double-click to edit header/footer; right-click element style in Format panel to modify; editing of unlocked scene/element numbers; word count target in This Session; better revision set management; better HTML paste; much faster importing; print title page only; smarter font substitution; improved import of arbitrarily numbered scenes/elements (FDX etc.); Table Read bug fixes; Find panel shortcut populates current selection; **Text Report added to production reports**; Avid Script-Based Editing .txt export fix; Mac three-finger-tap lookup, long-press accents, better international input. [fi-100]
- 5.0.2 — 2025-Oct-27: dark mode improvements; element numbers added to Element Report; **Preferences option to disable Fade In Access integration**; Linux .deb/.rpm packaging, XDG file locations. [fi-100]
- 5.0.5 — 2025-Nov-08: Tagging Report dark-mode fix; Fade In Access Save As fixes; Mac App Store fix for pre-13.0 macOS; Linux dependency fixes. [fi-100]
- 5.0.7 — 2025-Nov-28: password-protected documents open on launch fix; multi-page template content fix; revision-set reset fix; FDX summaries de-duplication. [fi-100]
- 5.0.8 — 2025-Dec-24: **default dictionary/thesaurus changed to Merriam-Webster**; zero-padded numbering in header/footer/element numbers; Fade In Access performance and functionality enhancements. [fi-100]
- 5.0.9 — 2026-Jan-07: Navigator tooltips for long/truncated scene headings; Scene Report CSV export fix. [fi-100]
- 5.0.10 — 2026-Jan-24: Navigator bookmark/note refresh fix; Linux uses X11 backend unless `--use-wayland`. [fi-100]
- 5.0.11 — 2026-Mar-27: older-version documents optionally backed up when saving; **Removed Grammarly integration**; Reset Line Adjustment; Copy to Clipboard in Scene Versions and Omitted Scenes dialogs; **Remove Formatting** in Format menu; reverted automatic translation of pasted text; Access: published PDFs viewer fix, handling of document opening with inactive subscription; Mac dark-mode colour fixes. [fi-100]
- 5.0.12 — 2026-Jul-16: **text cursor colour customization**; faster auto-refresh for Fountain editor; option to turn off combined page numbers (e.g. 2-3) for missing locked pages; **change multiple index card colours at once**; mm units in more places; **Parenthetical elements removed from Dialogue Tuner**; Fade In Access file dialog performance and sign-in fix; Access: better editing/draft printing pagination; Windows IME (Korean etc.); Linux Gtk4 paste. [fi-100]
- 5.0.13 — 2026-Aug-07: custom cursor colour defaults to custom text colour; FDX title-page import fix; Windows menubar flicker/cursor fixes. [fi-100]
- **5.0.14 — 2026-Sep-20: Added Microsoft Word (.docx) import and export; Added StudioBinder (.sbx) import and export**; better FDX margin round-tripping incl. title pages; improved HTML/RTF import/export; Highland Pro (non-Fountain) import fix; Element report CSV fix; Characters list can specify e.g. "CHARACTER (9 YEARS OLD)" to match full name; better Create PDF permissions handling. [fi-100][fi-112]
- **5.0.15 — 2026-Sep-25 (MAS 2026-10-02):** .docx property fixes; RTF indentation regression fix; .docx/RTF export options via Shift/Alt; Apply/Insert Element shortcut behaviour. [fi-100][fi-112][fi-113]

### Version 4
- **4.0.0 — 11-Mar-2021.** "a free update for existing owners." Headline list: updated interface/appearance options; improved installation and updating; **virtual table read with customizable voices**; **production breakdown tagging**; **Fountain editor**; **additional reports incl. revisions, gender, and more**; more powerful scene/element numbering; more header/footer/element-number placeholders; better revision management incl. showing arbitrary revisions; additional version comparison capabilities; more flexible font reformatting; improved autocorrection; expanded language and dictionary/spelling support; **Extensions, to use writing resources outside of Fade In**; more non-modal dialogs (Find and Replace); additional printing/PDF options. [fi-101]
- 4.0.1 (22-Mar-2021) collaboration-incompatibility warning with older versions; Table Read narration tuning. 4.0.2 (3-Apr-2021) option to omit Character elements from table read. 4.0.6 (21-May-2021) optional "Document revision"; **toolbar customization**; Navigator "Flatten This Folder". [fi-101]
- 4.0.8 (29-Jun-2021): **Character Report with speaking (and optionally non-speaking) appearances**; max zoom 500%; **one-click revision mode**; option to hide scroll bars; new option for showing page revisions; document stays editable during Table Read; Android WebView workaround; iOS fix. [fi-101]
- 4.0.10 (4-Aug-2021): automatic capitalization of tag labels; "Find Next" in character/location lists; batch watermark formatting options; FDX export notes recognisable by FD12. 4.0.11 (27-Sep-2021): **Gender Inclusivity Report** (fix mentioned → report exists); Navigator "Select In Document". [fi-101]
- 4.0.12 (23-Feb-2022): **Table Read option to speak only Dialogue**; FDX headers/footers import/export; open supported files from right-click; Fountain import treats non-printing lines "à la Highland"; .highland import (Windows fix); "Mobile - Bug fixes and improvements" (last Mobile mention in the log). [fi-101]
- 4.0.13 (24-Mar-2022): Thai and CJK layout algorithm adjustments; right-click to change A-page revision colour. 4.0.14 (18-Apr-2022): current-document word count in This Session stats; clickable links on title page. 4.0.15 (12-May-2022): "Retag" button in tagging window. 4.0.16 (14-Aug-2022): Batch Watermark print fix; Dialogue Report numbering; **font issues added to Find Errors**. [fi-101]
- 4.0.17 (28-Oct-2022): **option to include notes in Create PDF**; **start page functionality added**. [fi-101]
- 4.0.18 (16-May-2023): default paper size choice for new documents; file-changed-on-disk preference; split left/right panel layouts; **"Added stand-in Grammarly extension"**; **Text justification**; Collaboration > Chat shortcut (Windows) mentioned; Mac Unix-style editing keys; Table Read updated for macOS Ventura. 4.0.19 (12-Jun-2023): full-justification refinements. [fi-101]
- **4.1.0 (12-Aug-2023): Added document password protection**; header/footer formatting using element text; **import Characters/Locations/Other lists from an existing document**; more shortcut-key preference toggles. [fi-101]
- 4.1.1 (31-Aug-2024): **Untag All** for tag categories; **block caret (text cursor)**; scene-version revert/alts fix; full justification of dual dialogue fix. [fi-101]
- 4.2.0 (8-Apr-2025): FD export revision page colour per Fade In's UI setting; Focus Current Text fix; Enter in Find panel repeats find; autocomplete list wraps. [fi-101]

### Version 3
- **3.0.559 — 06-Feb-2017.** Initial v3 release: **"Support for image embedding"**; **"Real-time multiuser collaboration"**; website redesign; "A free update for existing owners." [fi-101]
- 3.0.561 (20-Feb-2017): font/style for PDF watermarking. 3.0.562 (11-Mar-2017): improved FDX formatting for import to breakdown tools. 3.0.563 (1-Apr-2017): **element-specific highlighting for printing/PDF**; enhancements to document comparison; RTF export for novel manuscripts. 3.0.566 (20-Jul-2017): more autosave backups; dialogue number formatting for feature animation. 3.0.570 (9-Aug-2017): .epub export of tags. 3.0.571 (28-Sep-2017): **added .cxscript import** (Celtx). 3.0.575 (12-Nov-2017): Celtx PDF import fix; "Mobile beta" Google Drive/Dropbox auth. 3.0.576 (12-Dec-2017): error detection of illegal/invisible characters; **Scrivener 3 import**; Dialogue Tuner mentioned. [fi-101]
- 3.0.583 (14-May-2018): final 32-bit Mac-compatible update. 3.0.584 (15-Jun-2018): new 64-bit-only Mac build. **3.0.589 (7-Jul-2018): "official release of the all-new Android app"**; total counts in reports. 3.0.596 (7-Oct-2018): search in keyboard shortcut editor. 3.0.598–3.0.599 (Oct-2018): Mac (Mojave) dark mode support. **3.0.603 (21-Nov-2018): View > Custom Page Colors preference toggle "for those wanting an easy 'night mode'".** [fi-101]
- **3.0.605 (20-Dec-2018): "iOS - Initial beta version for the totally rewritten app"; 3.0.609 (18-Feb-2019): "iOS - Initial release of the redesigned iOS app".** 3.0.606 (21-Jan-2019): Win/Linux option to allow multiple windows. 3.0.613 (29-Mar-2019): iOS rewritten cloud/sync layer. 3.0.616 (1-May-2019): Graphic Novel template element setup; Statistics Report longest/shortest scenes with page numbers; option to omit highlighting from print/PDF. 3.0.622 (13-Jul-2019): page breaks in Avid Script-Based Editing export. 3.0.627 (14-Dec-2019): MAS build gets printing entitlement and audio entitlement "(for dictation)"; Scrivener import fix. 3.0.630–3.0.636 (Mar–Jul 2020): collaboration chat, stability/resync; Android Dropbox/Google Drive fixes. 3.0.639 (16-Nov-2020): Cast report includes words/lines. 3.0.642 (9-Mar-2021) last v3 build. [fi-101]

### Version 2
- **2.0.500 — 19-Dec-2014.** Free update; re-architected; new flat light/dark themes, HiDPI; **new continuous scrolling non-page view and multi-page horizontal mode**; print/PDF with coloured revision text; **Dialogue Tuner** ("isolate and fine-tune a single character's dialogue"); more Tab/Enter control; more powerful Find/Replace and Change Character Name; **automatic line-length "Cheating Tweaking"** to shave pages; **current author/editor noted for each change**; **bookmarks and links** (internal and external resources/media); fully editable/customisable title pages; improved reports incl. new **statistics report**; expanded help; Fade In Mobile works with v2 files on iPhone/iPad/Android; **Fade In Mobile Free allows read-only import**. [fi-101]
- 2.0.509 (3-Feb-2015): scene sides for print/PDF; complex page ranges. **2.0.514 (1-Mar-2015): new Production menu (locking, revisions, reports, Omit Scene, Scene Versions)**; header/footer in Document menu; full import of OMITTED scenes from FD. **2.0.515 (12-Mar-2015): "Alternatives (alts) for any element"**. 2.0.519 (15-Apr-2015): FD import/export of all revision marks incl. deletions, revision colours, locked pages. 2.0.522 (8-Jun-2015): dialogue number locking; adjustable watermark lightness; fractional line spacing before elements. **2.0.525 (20-Jun-2015): keyboard shortcuts fully customizable; custom element styles get shortcuts.** 2.0.527 (20-Jul-2015): split/join tabs; reopen all tabs at startup. **2.0.530 (2-Sep-2015): Navigator fully drag-and-drop for folders and nesting; index card representation of navigator folders (and acts); per-document index card/navigator settings**; more scene/page numbering options. 2.0.533 (7-Oct-2015): comparison can include additions only. 2.0.534 (4-Nov-2015): invisible watermarks option for watermarked PDFs; Find Errors catches same character speaking twice. 2.0.535 (16-Nov-2015): adjust (unlock) a single locked page; max font 200 pt. 2.0.536 (29-Dec-2015): Enter on blank line brings up Apply Element. **2.0.537 (17-Jan-2016): new customizable element report**; OS X option for FD-style navigation shortcuts. **2.0.538 (18-Feb-2016): "Words and lineage report (for animation production)"**; default language preference. 2.0.540 (20-Mar-2016): custom page colour presets. 2.0.543 (17-May-2016): **coloured index cards based on synopsis colour**; Chinese formatting; profanity report available for any language; updated stage play / AV two-column templates. 2.0.544 (25-May-2016): custom lookup tool in Online Tools. 2.0.545 (29-Jun-2016): Adobe Story import retains scene numbers; right-click creation of scene versions, alts, synopsis, notes, bookmarks, links. 2.0.546 (31-Jul-2016): **customizable revision marks**. 2.0.547 (31-Aug-2016): custom highlighting colours; FDX A4 support; read-only viewer enhancements. **2.0.550 (8-Nov-2016): Novel manuscript template; Scrivener export (RTF for Import & Split)**; older .fdr import fix. **2.0.551 (11-Dec-2016): Avid Script-Based Editing export**; session timer reports total words and net new pages. [fi-101]

### Version 1.x (the log prints dates only from 1.2.414, 30-Jan-2013; earlier 1.1/1.2 builds are undated)
- 1.1.294–1.1.300 (undated): user-installed templates/dictionaries management. 1.1.295/1.1.297: **SPMD (Screenplay Markdown) import/export** (predecessor of Fountain). 1.1.299: fully editable dual dialogue. **1.1.303: Full Screen Minimal** ("full-screen, page-only, no-distractions mode"). 1.1.310: break on sentences option. 1.1.316: FDX import/export of margins, ScriptNotes and scene descriptions/synopses; multiple revision sets; printing selected revisions and **character sides**. 1.1.320: "Safe" saving. 1.1.327: optional ruler; **RTF export**; mouseover notes/synopses. 1.1.329: preliminary **dialogue numbering for animation scripts**; Mac Reference look-up. 1.1.332: customizable editing window colour; CJK IME support. **1.1.346: Fountain 1.0 support**; Navigator "Show as Synopsis". 1.1.350: **Final Draft .fdr import; HTML screenplay import**. **1.1.355: EPUB export** (book or screenplay formatting). **1.1.359: Scrivener import**. 1.1.369: rearchitected Navigator with folders, outline levels, multi-select; Fountain outline support; Apply Element dialog. [fi-101]
- **1.2.380 (undated) — v1.2 initial release:** **Index Cards**; **Multi-Column Formatting** (AV, radio scripts); **Change Character Name**; **Show Invisibles**; **Scheduling Export**; downloadable templates (AV two-column, radio, multimedia, graphic novel); page numbering follows 10AA method; draggable notes; Mobile: night mode (white-on-black), separate edit/view font sizes. [fi-101]
- 1.2.388: **session statistics and session timer**. 1.2.392: global dictionary; FDX export marks revisions. 1.2.393: automatic recognition of transitions. 1.2.397: character autocomplete prefers characters in current scene. **1.2.403: Document comparison; Check for script formatting errors**; scene text display on index cards. 1.2.409: print preview for title pages. 1.2.412: **custom revision sets**; title page subtitle. **1.2.414 (30-Jan-2013): Adobe Story import**; .md accepted as Fountain. **1.2.415 (1-Feb-2013): new mode for focusing the text you're currently editing.** 1.2.417 (25-Feb-2013): basic footer/page numbers; keep typing centered (typewriter mode); strikethrough; option to include scene numbers in RTF export; .stdoc (Adobe Story). 1.2.420 (6-Mar-2013): File > Recover Backup; timestamped autosaves; Keep With Next. 1.2.424 (12-Mar-2013): **act break formatting**; updated stage play and TV templates. 1.2.430 (30-Mar-2013): "Light" theme. 1.2.432: Navigator "Show Scenes and Content". 1.2.434: arbitrary zoom. 1.2.437 (25-May-2013): **optional estimated total running time**; last release supporting Mac PowerPC. 1.2.446 (28-Jul-2013): scene numbers in Navigator; non-breaking hyphen. **1.2.448 (23-Aug-2013): dialogue report consolidating a character's dialogue**; FD-style revision shortcuts; Online Tools > Use Last Lookup. 1.2.451 (17-Oct-2013, beta): greatly improved revisions; more flexible document comparison; upgraded PDF output. 1.2.452: more powerful scene renumbering. 1.2.456 (2-Nov-2013): everything incl. document settings undoable. 1.2.457: customizable scene time separator; DOuble CAps autocorrect. 1.2.465: drag-drop .txt opens as Fountain. **1.2.470 (3-Mar-2014): PDF screenplay import; improved anti-copying security for watermarked PDFs.** 1.2.471 (20-Mar-2014): preliminary **Fountain 1.1 support**; BBC radio script columns; RTL system locale layout fixes on Windows. 1.2.491 (11-Dec-2014) last v1. [fi-101]

### Platform milestones (from the log)
- Linux builds throughout (GTK; GTK+3 from 4.0.8; X11 default/Wayland opt-in 5.0.10; .deb/.rpm/.tar.gz; x64 naming 5.0.2). [fi-100][fi-101]
- Mac: MAS build exists since at least 1.2.x era (MAS-specific fixes from 1.2.412); 64-bit-only from 3.0.584 (Jun-2018); PowerPC dropped after 1.2.437 (May-2013). [fi-101]
- Windows: Windows XP still mentioned as supported in 3.0.564/3.0.571 (2017) [fi-101] — current requirements to be checked on download page (slice F).
- Android app "all-new" official release 3.0.589 (Jul-2018); iOS redesigned app release 3.0.609 (Feb-2019); last mobile-specific change-log mention 4.0.12 (Feb-2022). [fi-101]
- Collaboration: real-time multiuser collaboration from v3 (Feb-2017) with later chat (Collaboration > Chat mentioned 4.0.18); Fade In Access (online storage/versioning/editing/collaboration/sharing) from v5 (Oct-2025). [fi-100][fi-101]
- Discontinued/removed items found in log: Grammarly integration (stand-in extension added 4.0.18 May-2023, **removed 5.0.11 Mar-2026**); Parentheticals removed from Dialogue Tuner (5.0.12); automatic translation of pasted text reverted (5.0.11); letter-key element shortcuts removed (1.1.356); Android built-in search temporarily disabled (3.0.631); {PageRevAll} rescinded → {PageRevColors} (2.0.551). [fi-100][fi-101]
- **AI features:** none mentioned anywhere in either change-log page (searched both for "AI", "artificial", "generat", "GPT", "machine"). [fi-100][fi-101]

---

## C. Feature inventory by taxonomy (change log + KB + Mac App Store)

KB article IDs: fi-119…fi-198 (one per article; KB # in brackets in sources_G.csv notes); fi-199 = grouped low-value KB pages. Platform = D unless noted. "Intro" = version/date the change log says it was added.

### 1. Script formatting and writing
- Automatic element transitions as you type; built-in, customisable and user-created element styles; autocompletion of character names and locations. Platform D (MAS desc). [fi-112]
- Element style parameters: name, font, uppercase, left/right/first-line indent, space before, line spacing, alignment/justification, column, keep with next, page break before, act break, base element, Tab-before/Tab-after/Enter behaviour. [fi-163] Custom element styles (Format > Element Styles > Create Element Style), e.g. a "Lyrics" style based on Dialogue. [fi-181] Custom element styles get shortcut keys (Intro 2.0.525, 20-Jun-2015). [fi-101]
- Customisable Tab/Enter behaviour per element (more control Intro v2.0.500, Dec-2014). [fi-101][fi-163]
- Enter on a blank line brings up Apply Element choice (Intro 2.0.536, 29-Dec-2015); Apply Element dialog (Intro 1.1.369). [fi-101]
- Autocomplete: next-speaking-character guessing; prefers characters in current scene (1.2.397); "(" after character name autocompletes extensions (4.0.12); customisable scene time separator (1.2.457); autocomplete lists for Scene Intros, Scene Times, Character Extensions customisable in templates. [fi-101][fi-174]
- Dual dialogue: Format > Dual Dialogue [fi-169]; fully editable dual dialogue (Intro 1.1.299). [fi-101]
- (MORE)/(cont'd)/CONTINUED controls in Document > More and Continued; lowercase "(cont'd)" by design; single override with trailing space. [fi-175][fi-177][fi-180]
- Break on sentences across pages (Intro 1.1.310). Keep With Next per element (Intro 1.2.420). [fi-101]
- Multi-column formatting for AV, radio scripts etc. (Intro 1.2.380). [fi-101]
- Templates: screenplay, teleplay, stage play built in; radio play, multimedia, AV two-column, graphic novel, novel manuscript (Intro 2.0.550), Final Draft-metrics screenplay template, Screenplay (Warner) template downloadable; Apply Template switches a document's template; custom templates (.fadein.template) incl. default text; templates default to US Letter, A4 variants via Page Layout; default paper size choice for new docs (4.0.18). [fi-101][fi-120][fi-130][fi-165][fi-167][fi-170][fi-174][fi-179]
- Title page: editable sub-document (fully editable/customisable Intro v2.0.500); bookmarked fields feed headers/PDF metadata; character/location list pages can sit after the title page; print title page only (5.0.0). [fi-101][fi-100][fi-171][fi-172]
- Headers/footers: Document > Header and Footer with placeholders {Title} {Subtitle} {Writtenby} {PageRev} {Revision} {Page} {Pages} and date formats; double-click to edit (5.0.0); element-text formatting (4.1.0). [fi-166][fi-100][fi-101]
- Spelling: live and on-demand spell-check, per-document and global dictionaries, third-party Hunspell dictionaries in many languages; no grammar checker (by design). [fi-119][fi-129][fi-133] Default dictionary/thesaurus changed to Merriam-Webster (5.0.8, Dec-2025); online look-up via right-click Look Up / Document > Online Tools, configurable. [fi-100][fi-156]
- Autocorrection (Preferences > Editing) incl. DOuble CAps, "i"→"I". [fi-148][fi-101]
- Find/Replace (non-modal from v4), Change Character Name (Intro 1.2.380). [fi-101]
- Find Errors / check for script formatting errors (Intro 1.2.403); catches same character speaking twice (2.0.534), illegal/invisible characters (3.0.576), font issues (4.0.16). [fi-101]
- Text justification (4.0.18); strikethrough (1.2.417); Remove Formatting (5.0.11); Show Invisibles (1.2.380). [fi-100][fi-101]
- Images embedded in scripts (Intro 3.0.559, Feb-2017): Document > Images > Insert Image (JPEG, PNG), Image Size. [fi-101][fi-153]
- Default margins 1.25"/1.25" (centred PDFs), changeable to 1.5"/1.0". [fi-176] Ruler / Adjust Line Length. [fi-164]
- Distraction-free: Full Screen Minimal (page-only, Intro 1.1.303) [fi-101][fi-112]; View > Full Screen [fi-122]; "focus the text you're currently editing" mode (Intro 1.2.415); keep typing centered (1.2.417). [fi-101]
- Themes: light/dark flat themes (v2.0.500), Light theme (1.2.430); "dark mode" = custom page colours toggled via View > Custom Page Colors (toggle Intro 3.0.603 Nov-2018); improved dark mode (5.0.0); text cursor colour (5.0.12); block caret (4.1.1); large icons (5.0.0); toolbar customisation (4.0.6). [fi-101][fi-100][fi-140]
- Languages: Unicode, CJK IME (1.1.332), Thai/CJK layout (4.0.13), Korean IME (5.0.12); **right-to-left text not supported** per KB (last updated 2014) [fi-168]; default language for new documents (2.0.538). [fi-101][fi-100]
- Keyboard shortcuts fully customisable (Intro 2.0.525) with search (3.0.596); Mac Unix-style editing keys (4.0.18); FD-style Mac navigation shortcut option (2.0.537). [fi-101][fi-121]
- Document password protection (Intro 4.1.0, 12-Aug-2023). [fi-101]

### 2. Navigation and views
- Navigator: scenes/synopses/notes; folders and nesting fully drag-and-drop (Intro 2.0.530, Sep-2015; folders/outline levels 1.1.369); "Flatten This Folder" (4.0.6); "Select In Document" (4.0.11); notes and bookmarks in Navigator (5.0.0); tooltips for long headings (5.0.9). [fi-101][fi-100][fi-112]
- Views: page view, **continuous (non-page) scrolling view** and multi-page horizontal/side-by-side view (Intro v2.0.500); index card view (Intro 1.2.380); split/join tabs (2.0.527); multiple windows (Win/Linux option 3.0.606); start page (4.0.17); zoom to 500% (4.0.8). [fi-101]
- Bookmarks and links (internal and to external resources/media) (Intro v2.0.500). [fi-101]

### 3. Story development and outlining
- Index cards (Intro 1.2.380, "virtual 3x5 cards"); scene text on cards (1.2.403); coloured cards from synopsis colour (2.0.543); cards represent Navigator folders/acts (2.0.530); per-document card settings; change multiple card colours at once (5.0.12); index card printing. [fi-101][fi-100]
- Synopses (coloured), sticky notes, mouseover notes/synopses (1.1.327); "marking and color-coding significant sequences, plot points, themes, characters" (MAS description). [fi-101][fi-112]
- **Dialogue Tuner** — isolate and edit one character's dialogue in one place (Intro v2.0.500, Dec-2014; Parentheticals removed from it 5.0.12). [fi-101][fi-100][fi-112]
- Alternatives ("alts") for any element (Intro 2.0.515) and Scene Versions (Production menu 2.0.514). [fi-101]
- No beat board / free-form canvas / story timeline / character-profile feature found in change log or KB (searched both for "beat", "timeline", "character profile", "corkboard"). [fi-100][fi-101] *(absence = not documented in these T1 sources; slice F covers features page)*

### 4. Revision and production
- Production menu: locking, revisions, reports, Omit Scene, Scene Versions (Intro 2.0.514, Mar-2015). [fi-101]
- Revisions: revision sets/colours (custom sets 1.2.412), customisable revision marks (2.0.546), one-click revision mode (4.0.8), show arbitrary subset of revisions (v4), "Document revision" vs current revisions (4.0.6), A-page colour control (4.0.13), revision names with dates. No Word-style track changes; asterisk margin marks + page colours. [fi-101][fi-141][fi-178]
- Author/editor noted for each change (Intro v2.0.500). [fi-101]
- Locked pages and scenes, A/B pages (10AA method 1.2.380), unlock single page (2.0.535), omitted scenes. [fi-101]
- Scene and element numbering incl. locking, dialogue numbering for animation (1.1.329; locking 2.0.522), editing unlocked numbers (5.0.0). [fi-101][fi-100]
- Document comparison / Compare to Previous (Intro 1.2.403); additions-only (2.0.533); "comparison as revisions" (4.0.9). [fi-101][fi-139][fi-141]
- **Production breakdown tagging** (Intro 4.0.0, Mar-2021); Tagging Report; Retag (4.0.15); Untag All (4.1.1). [fi-101]
- Reports (Production > Reports): Scene, Location, Cast (words/lines 3.0.639), Character (speaking/non-speaking appearances 4.0.8), Dialogue (1.2.448), Statistics (v2.0.500; incl. word count), customisable Element report (2.0.537), Words and lineage report for animation (2.0.538), Profanity report, Revisions and Gender (v4.0.0; "Gender Inclusivity Report" 4.0.11), Tagging report, Text Report (5.0.0); CSV/HTML output. [fi-101][fi-100]
- Estimated total running time (1.2.437); scene length in eighths. [fi-101]
- Batch watermark (secure, anti-copying 1.2.470; invisible watermarks 2.0.534); options for lightness/opacity, position, orientation, font. [fi-101][fi-151][fi-112]
- Page-length cheating: automatic line-length tweaks, element/line spacing, margins (v2.0.500). [fi-101][fi-173]
- Print dialog: revision colours, character or scene sides, screenplay page ranges (4A, 5-10B); element-specific highlighting for print/PDF (3.0.563); forced B&W. [fi-126][fi-101]

### 5. Collaboration and sharing
- **Fade In Access** (Intro 5.0.0, 11-Oct-2025): optional service — cloud storage, backup, version history, online editing, collaboration, sharing, publishing; account required (desktop app needs none); works in a browser on computer or mobile; desktop opening of Access docs does not continuously sync — simultaneous editing recommended in Access directly; publish an always-current PDF with download/copy/print controls; monthly and annual subscriptions with 7-day trial; can be disabled in Preferences > User Interface. [fi-100][fi-128][fi-139][fi-146][fi-191][fi-192]
- Access limitations: no exact pagination (page numbers only in print/PDF); no title-page editing/output; Chrome recommended, Safari not; Sign In With Apple supported; installable to iOS/Android home screen as a web app. [fi-193][fi-194][fi-195][fi-196][fi-197][fi-198]
- Legacy realtime collaboration (Intro 3.0.559, Feb-2017): session ID, in-app chat, port 2200, no persistent cloud copy; **deprecated** with Fade In Access, must be enabled in Preferences > Editing; not available in demo. [fi-101][fi-136][fi-135][fi-139][fi-158]
- Cloud sync via Dropbox/Google Drive/OneDrive folders. [fi-138]

### 6. Import and export
- Native .fadein = Open Screenplay Format (XML-based) per MAS description. [fi-112]
- FDX import/export (FD8+), incl. revisions, colours, locked pages (2.0.519), notes, headers/footers; .fdr import only (1.1.350). [fi-123][fi-101]
- Fountain (1.0 support 1.1.346; 1.1 prelim 1.2.471); built-in **Fountain editor** (Intro 4.0.0); SPMD (1.1.295). [fi-101]
- PDF output via Create PDF (smaller files), notes in PDF (4.0.17); **PDF screenplay import** (Intro 1.2.470, Mar-2014). [fi-127][fi-134][fi-101]
- **Microsoft Word .docx import/export (Intro 5.0.14, 20-Sep-2026)** with Shift/Alt export options for numbering; RTF import/export (RTF export 1.1.327). [fi-100][fi-125][fi-149][fi-154]
- **StudioBinder .sbx import/export (Intro 5.0.14)**. [fi-100]
- Celtx import (.cxscript 3.0.571), Adobe Story (1.2.414), Scrivener import (1.1.359; v3 3.0.576) and export (2.0.550), Highland/Highland Pro import, HTML import/export, EPUB export (1.1.355), plain/formatted text, Avid Script-Based Editing export (2.0.551), Scheduling Export (1.2.380). [fi-101][fi-100]
- No .mmsw import (use RTF); no Movie Magic Scheduling/Budgeting (.sex) export. [fi-124][fi-131]
- Scriptation: works via PDF only. [fi-152]

### 7. Audio and accessibility
- **Virtual Table Read** with customisable voices (Intro 4.0.0); OS voices (Linux espeak-ng); dialogue-only option (4.0.12); omit Character names (4.0.2); doc editable during read (4.0.8). [fi-101][fi-147]
- Dictation: Mac input-method dictation (MAS audio entitlement "for dictation", 3.0.627). [fi-101]
- Accessibility (screen reader) — not documented in change log or KB.

### 8. Productivity and analysis
- Session statistics and session timer (Intro 1.2.388); session timer reports words and net new pages (2.0.551); word-count target in This Session (5.0.0). [fi-101][fi-100]
- Statistics report incl. longest/shortest scenes. [fi-101]

### 9. Platforms, pricing and licensing
- Desktop Mac, Windows, Linux (.deb/.rpm/.tar.gz); no native ChromeOS (Linux build on Intel Chromebooks, or Fade In Access in browser). [fi-142][fi-132]
- Website licence: one key for Mac, Windows and Linux; install on multiple computers you personally own; one licence per user; organisations contact. [fi-159][fi-161][fi-143]
- MAS: US$89.99, Mac only, Apple ID, receipt instead of key, sandbox differences, may update later than website build. [fi-112][fi-159][fi-160]
- Free demo: full functionality except realtime collaboration; purchase reminder after 10 pages; watermark on output. [fi-158]
- Updates: "all Fade In updates and upgrades, since it was introduced, have been free" (with caveat); v2, v3, v4 each a free update per change log. [fi-137][fi-101]
- Refund within 14 days for direct purchases; payment via FastSpring/Apple/Google. [fi-128][fi-144]
- Fade In Access: separate optional subscription (monthly/annual; 7-day trial); price not in KB. [fi-128]
- Fade In Mobile (iOS/Android, US$4.95 separate app; Free version read-only import from v2) — **retired**; no longer sold to new buyers; replaced by Fade In Access. Old app: .fadein only, no revisions mode, no print/PDF, approximate page numbers, manual cloud sync (Dropbox/Google Drive/OneDrive/iCloud). [fi-190][fi-188][fi-187][fi-182][fi-184][fi-183][fi-189][fi-186][fi-101]
- Developer/publisher: App Store seller Kent Tessman; trademark GCC Productions Inc.; bundle id com.generalcoffee.fadein. [fi-112][fi-113][fi-100]

### 10. AI and assistive features
- None in change log or KB. Grammarly "stand-in extension" added 4.0.18 (May-2023) and integration removed 5.0.11 (Mar-2026). [fi-100][fi-101]

### 11. Ecosystem and integration
- "Extensions, to use writing resources outside of Fade In" (Intro 4.0.0); Online Tools lookup. [fi-101][fi-156]
- Downloadable templates and dictionaries; enterprise silent install switches. [fi-120][fi-119][fi-142]
- Third-party tutorials list (not official); in-app Help > Fade In Help is the manual (no public online manual found). [fi-162]
- Linux command-line switches. [fi-155]

### 12. Positioning claims (summary only)
- MAS: "a complete application for writing motion picture screenplays"; "modern, state-of-the-art application interface"; Open Screenplay Format "maximum accessibility, compatibility, and future-proofing" vs "proprietary binary storage format". [fi-112]
- KB frames Fade In as "modern software designed with modern needs in mind" (1.25" margins rationale). [fi-176]

---

## For tasks 4–6
- **Differentiation claims:** open XML file format vs competitors' proprietary formats [fi-112]; free upgrades since launch [fi-137]; one licence across Mac/Windows/Linux [fi-159]; centred-PDF margins framed as "modern" vs FD's 1.5"/1.0" legacy [fi-176]; lowercase "(cont'd)" framed as "more discreet" than FD's (CONT'D) [fi-175]; Fade In explicitly mimics/accommodates FD (Final Draft template, FD-style shortcuts, FDX round-tripping) [fi-167][fi-101].
- **Character-focused tools (relevant to character-graph question):** Dialogue Tuner (one character's dialogue in one place) [fi-101]; Character Report with speaking/non-speaking appearances [fi-101]; Gender Inclusivity Report [fi-101]; Cast report with words/lines [fi-101]; Characters list with "CHARACTER (9 YEARS OLD)" full-name matching (5.0.14) [fi-100]. No relationship mapping/graph found in any T1 page checked (change log, 97 KB articles).
- **Visual planning:** only index cards (colour by synopsis, folders/acts as cards) and Navigator folders — no beat board, timeline or canvas documented [fi-101]. MAS desc mentions colour-coding plot points, themes, characters [fi-112].
- **Discontinuations / gaps that competitors could exploit:** native mobile apps retired (Oct-2025 era) → web app only [fi-190]; Access cannot paginate or show title pages [fi-193][fi-194]; legacy realtime collaboration deprecated [fi-139]; no RTL support [fi-168]; no grammar checker [fi-133]; no .mmsw / Movie Magic Scheduling export [fi-124][fi-131]; Safari issues in Access [fi-196].
- **Pricing contrast:** MAS US$89.99 one-time [fi-112]; Access is a subscription add-on (monthly/annual) [fi-128].
