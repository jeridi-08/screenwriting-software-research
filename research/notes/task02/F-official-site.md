# Task 02 — Slice F: fadeinpro.com interactive walk (T1)

Researcher: slice F subagent · accessed 2026-12-16 · built-in browser (own tab), ≥10 s between fadeinpro.com loads · IDs fi-010 – fi-030 (see `sources_F.csv`).
Method: opened each page in the browser; extracted full text; inspected link lists, lightbox captions (features page), hover tooltips (`data-balloon`, comparison page), modal dialogs (Access "Why a subscription?" FAQ) and HTML comments in live page source (retired sections). No cookie banner on the main site; Access page shows a necessary-cookies "I Agree" bar — not clicked. Nothing downloaded, no sign-in, no forms.

Platform key: **D** = desktop app (Win/Mac/Linux), **A** = Fade In Access (web/PWA, subscription), **M(old)** = retired Fade In Mobile apps.

---

## 0. Product facts (developer, version, platforms, pricing)

- **Developer:** GCC Productions Inc.; "Fade In is a registered trademark of GCC Productions Inc."; copyright 2011–2026 [fi-010][fi-018]. The footer link "GCC Productions Inc." points to generalcoffee.com, whose page title is "The General Coffee Company Film Productions" [fi-011][fi-030]. Access Terms give the mailing address as Oakville, Ontario, Canada, governed by Canadian law [fi-024]. → "General Coffee Company" is the trading/brand name of GCC Productions Inc.; legal developer name = GCC Productions Inc.
- **Current version:** 5.0.15 (Download, Support and Version Notes pages all agree) [fi-016][fi-017][fi-029]; 5.0.15 dated 2026-Sep-25 [fi-029].
- **Desktop platforms / system requirements** [fi-016]:
  - Windows 7 or later, Intel 32-bit or 64-bit (installer .exe).
  - macOS 10.10 or later, 64-bit Intel or Apple Silicon (.dmg).
  - Linux 64-bit Intel: .deb, .rpm, generic .tar.gz; installs to /usr/bin/fadein.
- **Mobile:** no native mobile app currently sold. Download page lists Android and iPhone/iPad only as "Fade In Access can be installed on mobile devices" [fi-016]; install = add the Access web app to home screen via Chrome (Android, "Install and create shortcut") or Safari "Add to Home Screen" (iOS) [fi-025]. Old Fade In Mobile and Fade In Mobile Free (iOS/Android) are **retired**, "no longer available to new purchasers"; past buyers may still download from the stores [fi-026]. The live Features and Support page sources still contain commented-out (hidden) "Get mobile" / "Fade In Mobile" sections describing the old $4.99 app and free "Mobile Basic" (imported scripts read-only in Basic) [fi-011][fi-017] — historical only.
- **Desktop price:** $79.95 USD shown, with "$99.95" displayed struck-through (CSS line-through) as the regular price — i.e. a sale/discount display at access time [fi-013]. Comparison page lists "Regular Price $79.95" [fi-012]; fd_price page uses $79.95 [fi-014]. Sold via FastSpring; prices converted to local currency; taxes may apply [fi-013].
- **Licence model (desktop):** one-time purchase ("It is a one-time purchase") [fi-017]; updates free — "Buy the current version and get updates for it at no charge" [fi-017]; purchase page: "updates to Fade In are free" [fi-013]. Individual licence lets you install on "your own computer(s) running Windows, Mac, and Linux" (cross-platform, no stated activation count) [fi-017]. Licence is for "individual, personal use", non-transferable, no distribution of key; publisher may disable key on breach [fi-018]. Site/multiuser licensing by email to sales [fi-013][fi-017].
- **Mac App Store variant:** Mac App Store purchases are Mac-only, no registration key; installable on your own computers with the same Apple ID [fi-017].
- **Student pricing:** $59.95 per individual registration for current post-secondary students, verified by school email + student ID [fi-015].
- **Demo/trial (desktop):** free download. Download page: demo "includes all key functionality except for online realtime collaboration, and will place a watermark on any printed/PDF output" [fi-016]. Support FAQ: demo "includes all of the features found in the full version, although it will pop up a registration reminder after 10 pages, and includes a watermark on printed scripts"; demo cannot accept a registration key — must download full version [fi-017]. (Note the two pages differ: only the Download page mentions the realtime-collaboration exclusion; only the FAQ mentions the 10-page reminder.)
- **Fade In Access pricing:** $9.95/month or $99.95/year ("SAVE TWO MONTHS"), "All Fade In Access features" on both, 7-day free trial on both; USD [fi-019]. Optional; does not include the desktop software [fi-017].
- **Social/official channels:** Bluesky (bsky.app/profile/fadeinpro.com) linked from Support [fi-017]; Mastodon (@fadein on mastodon.social) linked from homepage [fi-010].

## 1. Script formatting and writing

- Automatic formatting: transitions from scene heading → action → dialogue as you type; full range of standard screenplay styles; use built-in styles, customise, or create your own (D) [fi-011]. Comparison: "Modify element styles", "Custom formatting" = Yes [fi-012].
- Control all aspects of page layout and appearance; tweak individual line lengths with a single keypress (D) [fi-011]; "automatically adjust line lengths to avoid an extra couple of letters turning one line into two" (D) [fi-011]; comparison row "Auto line adjustment" [fi-012].
- Autocomplete: tracks character names and locations; as-you-type suggestions; lists can be customised, sorted, rebuilt; autocomplete lists for scene intros (INT./EXT.), scene times (DAY/NIGHT) and more (D) [fi-011]. Access has Characters, Locations, Other Lists, Scene Intros, Scene Times, Character Extensions, Transitions lists ("Manage Lists") (A) [fi-021][fi-023].
- Change character names "smartly and automatically" (D) [fi-011]; comparison "Change character names" [fi-012].
- Image support: insert images into the title page or screenplay body (D, A) [fi-011][fi-023]; comparison "Image support" [fi-012].
- Title page editing (D) [fi-011].
- Easy modification of "(MORE)" and "(cont'd)" (D) [fi-011]; comparison "More and Continued" [fi-012].
- Dual dialogue — editable on screen per vendor (D) [fi-012]; Access: Format > Dual Dialogue formats side-by-side columns (A) [fi-023].
- "Alt elements" (alternates for any element, per comparison row; Final Draft "Dialogue only") [fi-012]. [Feature described only by the comparison row name; details not on the page.]
- "Multiple columns" and "A/V script support" (two-column AV scripts) [fi-012]; AV script (two-column) template downloadable [fi-016].
- Templates: Television templates [fi-012]; downloadable extras — screenplay templates (incl. Cole and Haag, Warner Bros., Final Draft templates), stage play templates (incl. Times New Roman), misc script templates (AV two-column, radio script, multimedia script, graphic novel), manuscript templates for prose/novels [fi-016]. Managed via File > Templates > Manage Templates; files are `.fadein.template` [fi-016][fi-027]. Homepage: for motion pictures, television, video games, stage, radio [fi-010].
- Spelling: live spell-checking, custom user dictionaries, "language tools" (D) [fi-011]; dictionaries installed via Document > Spell Checking > Install/remove dictionaries; ~70 third-party language dictionaries listed (Arabic, Hebrew, Hindi, Korean, Russian, etc.) [fi-016][fi-028]. Thesaurus [fi-012].
- Extensive font and Unicode support (D) [fi-011]; comparison "Unicode support" row (rendered also in Chinese) [fi-012]; homepage: "support for multiple languages" [fi-010].
- Fonts: recommends screenplay Courier; free "Courier Screenplay" font offered, Courier Prime recommended [fi-016][fi-017].
- Text highlighting [fi-012]; Access: highlight with preset colours, bold/italic/underline/strikethrough, alignment, Format Font, Upper/Lower case, Page Break Before, Change Document Font, Page Layout (paper size, margins, line handling, element spacing) (A) [fi-023].
- Format checking: "Check scripts for formatting errors" (D) [fi-011]; comparison "Check script for errors" [fi-012].
- Find and replace (case-sensitive option, forward/backward) (A) [fi-023]; "Everything you'd expect from a word processing application" (D) [fi-011].
- Focus/no-distraction: page-only, full-screen mode, plus a "focused writing mode" that fades everything except the current text (D) [fi-011]; comparison "Full-screen mode", "Focused editing mode" [fi-012]. Access: Full Screen, Dark Mode toggle (A) [fi-023].
- WYSIWYG editing ("things look when you're editing the way they'll look on the page" — tooltip) [fi-012].
- Custom menu/key shortcuts [fi-012]; customise the application layout (D) [fi-011].
- Show Invisibles (formatting marks) (A) [fi-023].

## 2. Navigation and views

- Navigator: move around the script, reorder scenes, create nested sequences (D) [fi-011]; comparison "Customizable navigator" [fi-012]. Access has a Navigator panel, but Navigator/Toolbar/Format/Accessory panels are flagged as not available on mobile in the Access web-app code (`noMobile`) (A) [fi-021][fi-023].
- Bookmarks and links to reference parts of the document (D, A); links can point to a bookmark or launch a URL [fi-011][fi-023]; comparison "Bookmarks and links" (vs FD "Bookmarks" only) [fi-012].
- Index cards mentioned ("You're not limited to organizing your screenplay by scenes and index cards") (D) [fi-011].
- Access views: Continuous (scroll) and Page View; Zoom; Go To (jump to scene); Accessory panel shows Bookmark, Note, Synopsis, Dual Dialogue, Page Break Before properties of the current element (A) [fi-023].

## 3. Story development and outlining

- Organise and colour-code however you like, marking sequences, plot points, themes, characters and other story elements "so you'll always have a clear overview" (D) [fi-011].
- Synopsis: descriptive info for scenes/elements plus colour categorisation; screenshot caption "Synopsis and the Navigator: two powerful tools for getting organized" (D, A) [fi-011][fi-023].
- Nested sequences in the Navigator (D) [fi-011].
- Sticky notes / Notes (not printed) (D, A) [fi-011][fi-023].
- Scene versions (comparison row; not explained on the page) [fi-012].
- No beat board, timeline, character-profile or structure-template feature is described anywhere on the pages walked (fi-010–fi-030) — "not found in 21 pages checked as of 2026-12-16" (version notes/KB not fully read here; slice G covers them).

## 4. Revision and production

- Revisions: manage revisions, page locking, scene locking, omitted scenes; view/edit/print/PDF modified pages on coloured "paper" in multiple standard revision colours (D) [fi-011]; caption "Lock scenes and pages, and manage revision page colors through pre-production" [fi-011]. Comparison rows: Revision page colors, Scene number locking, Page number locking [fi-012].
- Access Production menu: Revisions (choose colour), Revision Mode (auto-mark edits), Mark/Unmark Revision (A) [fi-023]. (No locking/omitted scenes listed for Access.)
- Extract and join pages (comparison row) [fi-012].
- Compare versions (D) [fi-011][fi-012].
- Breakdowns, reports and tagging: "industry standard script breakdowns and production reports"; standard reports include scenes, cast, locations "and more"; output printed, HTML or CSV (D) [fi-011]; caption "Tag script elements with a range of customizable tags for production breakdown" [fi-011]. Comparison: Production reports, HTML report output, CSV report output [fi-012].
- Batch generate securely watermarked copies (D) [fi-011]; comparison "Batch watermarking" [fi-012].
- Scene timing (comparison row) [fi-012].
- Password-protect a document (Access File > Password) (A) [fi-023].

## 5. Collaboration and sharing

- Desktop: comparison says "Collaboration: Yes" [fi-012]; Access FAQ calls the desktop's built-in option "Fade In's original legacy collaboration" [fi-019]; demo excludes "online realtime collaboration" [fi-016]. (Details of desktop realtime collaboration are in the KB — slice G.)
- Access collaboration: multiple users on one document, simultaneously or separately; changes synced in real time "with a visual indication of who is editing what, and where" (A) [fi-023]. Share for Editing via a unique code added to the collaborator's "Shared With Me" folder; collaborators need Fade In Access [fi-023]. Folders cannot be shared [fi-023].
- Desktop + Access caveat: opening shared documents in the desktop app "does not sync automatically" to the online version; simultaneous co-writing recommended in Access (A/D) [fi-023].
- Publishing (A): make a PDF copy available via link to readers; owner toggles copy/print/save-download permissions; PDF can be updated anytime so the link always shows the latest; Publish/Unpublish buttons, "Published link", "Add PDF"/"Update PDF" in the web-app UI; unpublishing warns that any published PDF copy will be removed (UI strings only, wording partially seen) [fi-019][fi-021][fi-023]. Marketing: share securely, "protect them from copying and text extraction, and seamlessly update them remotely" [fi-019].
- Cloud storage, sync, folders, upload/import .fadein files (A) [fi-019][fi-023]; save/sync to cloud from inside desktop app with subscription (D+A) [fi-011].
- Version history (A): new version each time a file is re-opened (up to a preset number); Revert or Restore a Copy; history visible only to owner [fi-023]. "Automatic version history and backups" [fi-019].
- Ownership: Access Terms — "We claim no intellectual property rights" over material users create/publish [fi-024].

## 6. Import and export

- Native format: Open Screenplay Format (XML-based, application-agnostic, "future-proofing"), contrasted with proprietary binary formats (D) [fi-011]; OSF SDK published on GitHub [fi-016]; Access works with .fadein documents [fi-023].
- Final Draft: open, edit and save .fdx; open older .fdr (D) [fi-011]; import/export latest .fdx via File > Import / File > Export [fi-017].
- Microsoft Word .docx and RTF (e.g. from Movie Magic Screenwriter) import/export (D) [fi-011]; .docx import/export added 5.0.14 (2026-Sep-20) [fi-029].
- Fountain, Scrivener, Celtx, StudioBinder "and lots more"; text and HTML (D) [fi-011]; StudioBinder (.sbx) import/export added 5.0.14 [fi-029]. Comparison adds Adobe Story support and EPUB export [fi-012].
- PDF output directly (D) [fi-011]; Access: Print Draft to paper/PDF, desktop recommended for final layout fidelity [fi-023].
- Reports export HTML/CSV "for import into other applications" (D) [fi-011].

## 7. Audio and accessibility

- Nothing on table read / text-to-speech or dictation on the pages walked. (A KB article "Additional table read voices" exists in the KB index saved in research/raw/fi — not opened here; slice G covers KB.)
- Access: Zoom, Dark Mode [fi-023]. No screen-reader/accessibility statement found on pages walked.

## 8. Productivity and analysis

- Dialogue Tuner: see/edit all of one character's dialogue in one place for consistency and voice (D) [fi-011]; comparison row (FD "No") [fi-012]. (5.0.12 removed Parenthetical elements from Dialogue Tuner [fi-029].)
- Word-use frequency to find overused words (D) [fi-011].
- Session statistics (comparison row) [fi-012]; Scene timing [fi-012].

## 9. Platforms, pricing and licensing
See §0. Additional comparison-page claims: Native application = Yes; Apple Silicon support = Yes [fi-012]; iPhone/iPad and Android "app available" = Yes [fi-012] — now delivered by Access as a web app, the native Mobile apps being retired [fi-025][fi-026]. Offline: desktop saves to local disk; Access is online-only ("No download is provided") [fi-019].

## 10. AI and assistive features
- No AI-branded features mentioned on any page walked (fi-010–fi-030). Version notes top entries: Grammarly integration **removed** in 5.0.11 (2026-Mar-27) [fi-029].

## 11. Ecosystem and integration
- Open Screenplay Format SDK for developers (GitHub) [fi-016]; Fade In Access integration from desktop [fi-011]; downloadable extras (fonts, templates, dictionaries) [fi-016]; integrated help (D) [fi-011]; Knowledge Base linked from Support [fi-017]. No plugin/scripting API mentioned.

## 12. Positioning claims (cite as vendor claims)

- Tagline: "Fade In. The New Industry Standard." [fi-010]; "the most advanced software used by professionals writing for motion pictures, television, video games, the stage, radio, and more" [fi-010]; features list shows "how it blows other screenwriting software away" [fi-010].
- "Who uses Fade In?" (names as shown, with credits): Rian Johnson (Knives Out; Star Wars: The Last Jedi), Duncan Jones (Rogue Trooper), Craig Mazin (The Last of Us, Chernobyl), Kelly Marcel (Venom films), Rawson Marshall Thurber (Red Notice), Gary Whitta (Rogue One), Ben Collins & Luke Piotrowski (The Night House), Ken Levine (BioShock series) [fi-010]. Rian Johnson quote: "stable, elegant, stable, full featured, stable, affordable, and stable." [fi-010]
- Press quotes on homepage (dates only where the linked URL encodes them; articles not opened — slice H): New York Times ("a no-nonsense screenwriting app…", link dated 2015-02-05); Hollywood Reporter ("takes on the behemoth that is Final Draft"); PCWorld; Macworld ("has all the features you'd find in the more expensive apps, such as Final Draft"); Scriptnotes podcast (Craig Mazin: "my secret hope for the future", johnaugust.com 2012 links); Lifehacker ("features that rival Final Draft"); Top Ten Reviews ("Remarkable"); Systematic podcast (Rob Corddry: "the Final Draft killer"); Penguin Random House Writers Academy ("the most feature-rich software of its kind") [fi-010]. Most press links are years old (2011–2015-era URLs) — treat as historical.
- Price positioning: "does everything Final Draft does and more" and costs "less than the cost of a single Final Draft update" [fi-013]; 4-year cost of ownership $79.95 vs Final Draft $509.97 (FD $249.99 + two $129.99 upgrades, "as of this writing", undated) [fi-014].
- Anti-subscription stance: "we're frankly not fans of subscription-based software"; desktop "remains a one-time purchase"; Access subscription justified by ongoing cloud costs [fi-019].
- Open-format positioning vs "proprietary binary storage format" rivals [fi-011].

## Comparison page — row by row (vendor marketing; all rival claims are "per Fade In")

Page: https://www.fadeinpro.com/page.pl?content=comparison [fi-012]. Columns: Fade In | **Final Draft 11** | Movie Magic Screenwriter 6 | Celtx. Footer: "Features listed based on available information at the time of writing." **Undated and compares against Final Draft 11, not the current FD version — stale.** The page is reachable by URL but its links from the homepage and features page are commented out in the live HTML (i.e. de-listed) [fi-010][fi-011]. Hover tooltips (data-balloon) captured below in brackets.

| Row | Fade In | Final Draft 11 (per FI) | MMS 6 (per FI) | Celtx (per FI) |
|---|---|---|---|---|
| Regular price | $79.95 | $249.95 to $299.95 | $169.95 to $249.95 | $180/yr to $600/yr |
| Version upgrades | Free updates | $99.95 | $99.95 | (subscription) |
| Windows / Mac version | Yes / Yes | Yes / Yes | Yes / Yes | Web browser [browser-based, online-only] |
| Linux version | Yes | No | No | Web browser |
| iPhone/iPad app | Yes | Yes | No | Yes |
| Android app | Yes | No | No | Yes |
| WYSIWYG editing | Yes | Yes | Yes | Limited [output may not match online editor] |
| Collaboration | Yes | Limited [only one collaborator has editing access at a time] | Limited [(May no longer work.)] | Limited [document-sharing, not real-time] |
| Unicode support | Yes | Limited [some symbols may not import or copy/paste properly] | No | Limited [some symbols not reproduced on screen/PDF] |
| Image support | Yes | Yes | No | No |
| Modify element styles | Yes | Yes | Yes | No |
| Custom formatting | Yes | Yes | Yes | No |
| Text highlighting | Yes | Yes | Yes | No |
| Auto line adjustment | Yes | No | Yes | No |
| More and Continued | Yes | Yes | Yes | Printing only [not visible when editing] |
| Scene versions | Yes | No | No | No |
| Alt elements | Yes | Dialogue only [FD alts only for dialogue] | No | No |
| Extract and join pages | Yes | No | No | No |
| Revision page colors | Yes | Yes | Yes | No |
| Scene number locking | Yes | Yes | Yes | No |
| Page number locking | Yes | Yes | Yes | No |
| Dual dialogue | Yes | Non-editable [FD dual dialogue not editable] | Printing only [not properly shown when editing] | Printing only [same] |
| Multiple columns | Yes | No | No | No |
| A/V script support | Yes | No | No | No |
| Dialogue tuner | Yes | No | No | No |
| Change character names | Yes | Yes | Yes | No |
| Thesaurus | Yes | Yes | Windows only [MMS thesaurus fails on Mac as of OS X 10.10] | No |
| Bookmarks and links | Yes | Bookmarks [no linking] | Bookmarks [no linking] | No |
| Customizable navigator | Yes | Yes | Yes | No |
| Scene timing | Yes | No | No | No |
| Full-screen mode | Yes | Mac only [no full-screen on Windows] | No | No |
| Focused editing mode | Yes | No | No | No |
| Session statistics | Yes | No | No | No |
| Open Screenplay Format | Yes | No | No | No |
| Final Draft support | Yes | Yes | No | No |
| Adobe Story support | Yes | No | No | No |
| PDF export | Yes | Yes | Yes | Online only [needs internet to output PDF] |
| EPUB export | Yes | No | No | No |
| Fountain support | Yes | No | No | No |
| HTML support | Yes | No | No | No |
| Scrivener support | Yes | No | No | No |
| Batch watermarking | Yes | No | No | No |
| Television templates | Yes | Yes | Yes | No |
| Compare versions | Yes | Yes | Yes | No |
| Check script for errors | Yes | Yes | Yes | No |
| Production reports | Yes | Yes | Yes | Limited [some limited report functionality] |
| HTML report output | Yes | Yes | Yes | No |
| CSV report output | Yes | No | No | No |
| Custom menu/key shortcuts | Yes | No | No | No |
| Native application | Yes | Yes | Yes | No |
| Apple Silicon support | Yes | No | No | No |

Inference (flag for coordinator/task 01 cross-check): several FD-column "No" entries are likely outdated for current Final Draft (e.g. Fountain support, Apple Silicon, collaboration model) — verify against task 01 T1 sources before using any of them; do not treat as fact. Also the Fade In "iPhone/iPad app"/"Android app" = Yes rows now refer to Access as a web app, the native apps being retired [fi-025][fi-026].

## Fade In Access vs desktop (summary)

- What it is: optional online-only subscription service — cloud storage (folders), automatic version history/backup, browser editor usable on desktop and mobile browsers, real-time collaboration, PDF publishing with permissions; no download [fi-019][fi-023]. Desktop integrates: save/sync to cloud from within the app [fi-011].
- Access editor feature set (from its help menu reference): File (Close, Save, Password, Print Draft, Settings); Edit (undo/redo, clipboard, Find & Replace, Go To scene); View (Continuous/Page View, Accessory/Format/Navigator panels, Toolbar, Show Invisibles, Zoom, Dark Mode, Full Screen); Format (element styles, B/I/U/S, alignment, highlighting, font, case, Dual Dialogue, Page Break Before); Document (Page Layout, Change Document Font, Notes, Synopsis, Bookmarks and Links, Images, Manage Lists); Production (Revisions colour, Revision Mode, Mark/Unmark Revision) [fi-023]. Not listed for Access: reports/tagging, locking, watermarking, import/export of other formats, Dialogue Tuner, compare — "Certain features … may not be available in Fade In Access" [fi-023].
- Limits: page layout not guaranteed identical to desktop (page/line lengths may differ); desktop recommended for final PDF [fi-023]; most create/modify/share functions require an active subscription [fi-023]; panels Navigator/Toolbar/Format/Accessory hidden on mobile [fi-021].
- Fade In Mobile (native, old): retired; Access is the replacement mobile workflow [fi-026].

---

## For tasks 4–6

- **Differentiation claims (task 04):** price + free upgrades vs FD paid upgrades [fi-013][fi-014]; Linux support and cross-platform single licence [fi-012][fi-017]; open XML file format (OSF) vs proprietary formats, OSF SDK [fi-011][fi-016]; Dialogue Tuner, Scene versions, Alt elements, Extract/join pages, Multiple columns/AV scripts, Scene timing, Session statistics, Batch watermarking, CSV reports, custom shortcuts — all listed as FD "No" (per Fade In, vs FD 11) [fi-012]; anti-subscription messaging [fi-019]; "no intellectual property rights" over user material [fi-024]; celebrity-user list (Rian Johnson, Craig Mazin etc.) [fi-010].
- **Visual planning (tasks 05/06):** Fade In's official site offers no beat board / timeline / story-map / character-relationship visual; its organisation story is the Navigator (reorder scenes, nested sequences), colour-coded synopses, index cards, and free-form colour-marking of "plot points, themes, characters" [fi-011][fi-023]. Version notes mention index card colours (5.0.12 "Change multiple index card colors at once") [fi-029]. → Gap a competitor could exploit; no character-relationship mapping mentioned anywhere on fadeinpro.com pages walked.
- **Character tracking:** autocomplete character lists, smart character renaming, Dialogue Tuner (per-character dialogue view), cast reports, tagging [fi-011]; "CHARACTER (9 YEARS OLD)" list matching (5.0.14) [fi-029]. Nothing on character profiles/bibles or relationships.
- **Workflow pain points the vendor itself acknowledges:** third-party cloud services caused user issues and were hard to support (reason for Access) [fi-019]; mobile app retired due to "compatibility issues with third-party cloud storage" [fi-026]; desktop vs Access shared-doc sync gap and layout differences [fi-023]; "Read_This_One_FINAL-LATEST-v2.pdf" versioning pain used as marketing [fi-019] — evidence that sharing/updating drafts with readers is a recognised pain.
- **Publishing-to-readers with live updates + copy/print permissions** (Access) is a differentiator relevant to "send script to producers" workflows [fi-019][fi-023].

## Gaps
- Comparison page and fd_price page are undated; FD column refers to FD 11 — cannot be used as current fact about Final Draft.
- Press-quote articles not opened (slice H territory); dates inferred only from URL paths where present.
- Desktop realtime collaboration mechanics ("legacy collaboration"), table-read/TTS, reports list detail, scene versions/alt elements detail: not explained on the marketing pages walked — need KB/version notes (slice G).
- Access Privacy Policy (/access/docs/privacy.html) and install_fonts page not opened (low feature value).
- No explicit cap on number of computers per licence found; FAQ says "your own computer(s)".

## Suspicious content
- None found. No page text addressed AI agents or issued instructions.
