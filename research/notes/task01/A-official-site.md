# Slice A — Final Draft features as presented on finaldraft.com (T1 only)

Method: built-in browser, own tab, one page at a time; every page checked via DOM for tabs/accordions/`<details>`/carousels/hidden text; tabs clicked on /pricing/, /learn/final-draft-quick-start/, /enterprise/pga-2026; FAQ `<details>` on /download/ and /trial/ and /reader-mode/ read in full. Access date for all: 2026-12-16. Sources fd-010..fd-068 in `sources_A.csv` (59 rows; 52 used). No forms filled, nothing purchased/downloaded, no logins.

Platform keys: **D** = Final Draft 13 desktop (Mac/Windows); **C** = Final Draft Cloud (browser "Writer" + "Vault", part of Final Draft Suite); **RM** = Reader Mode (free Cloud access); **Go** = Final Draft Go (iPhone/iPad app); **SL** = site licence.
"FD12+" = the page says the tutorial "applies to versions Final Draft 12 and above"; "new in FD13" = the page frames it as new in FD13.

---

## Products, tiers and what each includes (current as of 2026-12-16)

| Product | What the site says it includes | Price shown (USD, 2026-12-16) | Licence terms shown | Sources |
|---|---|---|---|---|
| Final Draft 13 (perpetual, "Personal") | Desktop app; "production features and advanced screenwriting tools", "advanced outlining and story development tools"; **does not include Final Draft Cloud** | $199.99 (struck-through $249.99, "Now 20% off!") one-time | Activation on 2 computers (Mac/Win mix); install on unlimited computers you own; 30-day money-back; macOS 12+ / Windows 11+ Intel or AMD; not Chromebook; internet needed for first sign-in only | [fd-011][fd-014][fd-015][fd-046] |
| Final Draft Suite (subscription) | Final Draft 13 desktop + Final Draft Cloud | Annual $99.99/yr ("as low as $8.33/month") or Monthly $16.99/mo | 5-day free trial, one per customer, one computer at a time during trial; auto-converts to paid; annual refundable within 7 days of first charge only; renewals non-refundable; cancel via My Account > My Licenses | [fd-011][fd-012][fd-014][fd-021][fd-048] |
| Final Draft Cloud | Browser writing app ("Writer") + "Vault" cloud storage, projects, sharing, ScriptNotes; "perfect for beginners"; "enterprise-secure collaboration and sharing"; accessible on desktop, tablet, browser | Only sold inside Suite (no standalone price found) | — | [fd-012][fd-014][fd-021][fd-034..038] |
| Reader Mode | Free, view + comment (ScriptNotes) access in Final Draft Cloud; scripts by invitation only; no editing; Chrome, Firefox, Safari, Edge | Free, no credit card | Sign-up requires account (18+) | [fd-013] |
| Final Draft 13 Upgrade | For owners of any previous FD desktop version; full install, old version not needed | Product page: $99.99 (was $129.99) [fd-017]; pricing page hidden legacy block: $79.99 (was $129.99) [fd-014] — **conflict** | Previous customer number or email required; 2 activations; 30-day guarantee | [fd-014][fd-015][fd-017] |
| Final Draft 13 Educational (students/teachers) | "All the features of Final Draft 13"; does not include Cloud; requires verification | $99.99 (was $129.99, "23% off") | 2 activations; 30-day guarantee | [fd-014][fd-020] |
| Military / First Responder editions | FD13 specially priced | $129.99 (was $249.99) each | 2 activations | [fd-022][fd-023] |
| Site Licence — Studios & Production | Multi-seat FD13; "Technical support and upgrades included in cost"; does not include Cloud; admin/invite users; yearly renewal | $365.36 shown with seat field defaulting to 3 (min 3, max 1000) — unclear whether per seat or total [UNVERIFIED interpretation] | FAQ: 3–130 seats online; 130+ via quote | [fd-014][fd-015][fd-018] |
| Site Licence — Schools & Non-profits | Same model for classes, nonprofits, churches, theatre groups | $365.36 shown, seats min 3 max 1000 | Yearly renewal | [fd-019] |
| Enterprise (PGA 2026 landing) | Centralized remote deployment, licence admin, "Recycle Seats", upgrades included, typically 3+ seats | Quote | — | [fd-051] |
| Final Draft Go (iPhone/iPad) | Separate app; numbered desktop versions don't run on iOS | Page shows two conflicting prices: "$3.99USD/month or $19.99USD/year" and "$1.99/month or $9.99/year" | App Store link id1614876398 | [fd-016][fd-046] |
| Writers Guild discount | Discount by contacting sales | — | — | [fd-014][fd-015] |

Other licence facts:
- FD13 sign-in uses email + password; "Customer Numbers and activation / deactivation are no longer part of the process"; new store since 12 Dec 2023 [fd-015]. Switch computers via Help > Sign Out [fd-046].
- Licence is for the registered owner only, cannot be shared [fd-046]; owner's computers only [fd-046].
- FD10 support discontinued 30 June 2025; supported products: Final Draft Cloud, FD13, FD12, FD11, Final Draft Go [fd-067][fd-047].
- Self-service activation reset exists for FD12/FD11 [fd-024].
- EULA (last updated 23 Feb 2026) covers SaaS/browser, iOS app and installed software; licence management "may limit the number of installations"; internet + account "may be required" [fd-045].
- Site licence terms auto-renew unless 15 days' notice; install on licensee-owned/leased computers for staff and 1099 contractors (last updated 9 Jan 2024) [fd-065].
- Current build: installer filenames on the install pages are `finaldraft1351Mac.zip` / `finaldraft1351Win.zip` — suggests 13.5.1 [inference from filename only; not downloaded] [fd-027][fd-028].
- Stale/contradictory copy: FAQ says "We are not subscription-based" although Suite is a subscription [fd-015]; trial FAQ says trial converts "to an annual plan" although a monthly plan exists [fd-021]; Military/FR pages carry an expired "Cyber Week Sale … expires December 6" footer mentioning Suite annual $69.99 first year [fd-022].

---

## 1. Script formatting and writing
- Automatic formatting to "industry-standard" screenplay format; vendor claims "the only software that can guarantee consistent industry-standard formatting" (D) [fd-010][fd-043]
- Script elements: Scene Heading, Action, Character, Parenthetical, Dialogue, Transition (D, C) [fd-059][fd-035][fd-036]
- Tab/Enter element switching; Tab on character cue adds Parenthetical; Cmd/Ctrl+5 = Dialogue; after Scene Heading Enter moves to Action (D, C) [fd-059][fd-043][fd-035]
- SmartType auto-completion of locations, character names; typing "IN"/"EX" prompts INT./EXT.; locations saved per file (D, C) [fd-010][fd-043][fd-059][fd-035]
- Dual Dialogue (D, C) [fd-061][fd-036]
- Alternate Dialogue — "store multiple versions of dialogue simultaneously" (D) [fd-010][fd-056][fd-061]
- Automatic margins, indents, flush-right transitions, MOREs/CONT'Ds shown in Normal/Page view (D) [fd-062][fd-053]
- Templates: "over 300 templates for screenplays, teleplays, comics, immersive storytelling, graphic novels, and stage plays"; "free online template library that is constantly updated" (D; undated learn page) [fd-060]
- FD13 template categories: script, TV, graphic novel, text, and **Structure** (Save the Cat!, The Writer's Journey, Dan Harmon's Story Circle) via File > New From Template (D, FD13) [fd-032][fd-043][fd-054]
- "Screenplay for Beginners" template — introduced in FD13 (D) and also in Cloud (C) [fd-032][fd-027][fd-035]
- Use cases marketed: screenplays & TV scripts, stage plays, novels, graphic novels (D) [fd-010]; "film & TV, theater, documentary and other forms of media" [fd-068]
- Cloud template genres: Screenplay, Series (Television), Stage, Prose, Graphic Novel, Digital Content (C) [fd-035]
- Title page: Document > Title Page, can include images (D) [fd-057]; built-in title page at top of document (C) [fd-035]; multi-page title pages for TV (Go) [fd-016]
- Insert images into script/title page (D) [fd-057]
- Emoji in scripts, beats, title pages, ScriptNotes — new in FD13 (D) [fd-034]
- Spell check (Tools > Spelling), Find and Replace, Format Assistant (Tools > Format Assistant) highlights formatting errors (D) [fd-057]
- Grammarly integration — desktop app integration in FD (D) [fd-057]; Grammarly app with FD Go (Go) [fd-016]
- Rename Character across script (D) [fd-057]
- Spelling dictionaries: English (US, Canada, British), Catalan, Danish, Dutch, French, German, Swiss-German, Hindi, Tamil, Telugu, Kannada, Malayalam, Bengali, Marathi, Italian, Norwegian, Portuguese (Brazilian, European), Spanish, Swedish (D) [fd-043]
- Fonts supporting 96 listed languages ship with FD13 (incl. Chinese Simplified/Traditional, Japanese, Korean, Hindi, Russian, Vietnamese); users can add their own fonts. No right-to-left language (Arabic, Hebrew, Persian) appears in the list (D) [fd-044]; homepage counter says "Available in 93 languages" [fd-068] — count mismatch
- Courier Final Draft font "built specifically for this purpose" (D) [fd-043]
- Cloud text formatting: bold, italic, underline, strikethrough, text colour, highlight colour; undo/redo; floating toolbar (can hide via Settings > Show format palette) (C) [fd-036]
- Themes/modes: Day, Night, Midnight (D via moon icon in status bar; C via profile > Theme) [fd-053][fd-036]; Midnight Mode new in FD13 [fd-034]; "Custom Appearance" themes (D, FD13) [fd-034]
- Focus Mode (distraction-free; FD12+) and Typewriter mode (keeps current line centred; new in FD13) (D) [fd-034][fd-053][fd-010]
- Customizable toolbar (D) [fd-010]
- Autosave / backup "as you go" (D) [fd-010]; Cloud changes saved automatically (C) [fd-035]

## 2. Navigation and views
- Views: Normal View, Page View, Speed View (D) [fd-053]; Focus Mode, Typewriter (D) [fd-053][fd-034]
- Navigator (Tools > Show Navigator): scenes with page numbers, character appearances; Reports available in Navigator tabs (D) [fd-056]
- **Navigator 2.0** (new in FD13): customizable; outline directly in Navigator; edit scene headings; "monitor inclusivity stats"; Characters view tracks screen time per character, "how often different characters interact", assign character voices for read-back (D) [fd-034][fd-017 'enhanced Navigator']
- ScriptNotes can be added to the Navigator (FD12+) (D) [fd-034]
- Cloud Vault search across projects; sort by modified date (C) [fd-037]
- Not found on site: bookmarks, split screen, index-card view by name, "Scene View" — check manuals (slice B)

## 3. Story development and outlining
- **Beat Board™**: "limitless space"/free-form canvas for beats; plan set pieces, store character research; colour-coded beats; drag images in to create visual beats; View > Beat Board (D) [fd-034][fd-054][fd-055][fd-010]
- Beat Board used for "scenes, sequences, plot, act structure, or character goals" (D) [fd-055]; vendor suggests storing character biographies and actor photos on Beat Board [fd-058]
- Webinar frames Beat Board as "scrapbook, relationship web, scene by scene sequencer" (D, FD13) [fd-039]
- **Flow Lines** on the Beat Board: highlight beats and create connections between them ("Story Flow"); "connect certain character beats with coinciding story beats" (D; tutorial "applies to FD12 and above" though text says "Final Draft 13 features Flow Lines") [fd-034][fd-054]
- **Outline Editor™**: horizontal lanes beneath toolbar ("as many customizable lanes as you want"; top lanes Outline 1, Outline 2); drag beats to a page position; two-way sync with Beat Board; "multi-lane outlines" (D) [fd-034][fd-054][fd-010]; webinar: see "flow of your scenes, character arcs and story pacing" [fd-039]
- **Outline Elements** & "Send Outline to Script": five elements Summary, Outline 1, Outline 2, Outline 3, Note; show/hide; convert via Format > Change Element To (D, FD12+) [fd-034][fd-053]
- "Idea to Script (1-2-3 Workflow)": Beat Board → Outline Elements → Outline Editor (D, FD13) [fd-034]
- **Structure Lines**: assign colours to outlines, acts, sequences, scenes to track them visually in the script — new in FD13 (D) [fd-034][fd-017]
- Colour-coding to organize story (D) [fd-010]
- Structure templates (Save the Cat!, Writer's Journey, Story Circle) (D, FD13) [fd-032][fd-054]
- **ScriptNotes™**: attach to paragraph or selected text block; colour/category; marker shows count; popover window; (D, FD12+) [fd-056][fd-034]
- Cloud projects carry title, genre, logline, synopsis, cover image; store drafts, outlines, notes, concept art (C) [fd-037]
- Not found on site: dedicated character profiles/bibles, location notes, a "Story Map" or timeline view (searched all pages above; check KB/manual — slice B)

## 4. Revision and production
- **Revision Mode**: set revision colours, lock pages, omit scenes, mark revisions, "save alternate content" (D) [fd-010]
- FD Go: revision mode, switch revision sets, show Active or Collated revisions with Colored Pages; Scene Numbering, Omit Scenes, Coloured and Locked Pages (Go) [fd-016]
- **Track Changes**: per-writer colour, accept/reject (D, FD12+) [fd-034][fd-056][fd-010]
- **Tagging for Production**: tag words/phrases (props, wardrobe) (D) [fd-010]
- **Reports**: track characters, locations, scenes etc. (Tools > Reports, also in Navigator tabs) (D) [fd-010][fd-056]; Go: Cast, Scene, Location reports "and more" (Go) [fd-016]
- "Production-Ready for Scheduling & Budgeting": structures content so producers can break down, schedule, budget (D) [fd-010]; claimed ability "to plug into today's budgeting and scheduling software" [fd-043]
- **Custom Color PDFs**: printable files in Night/Midnight/custom themes — new in FD13 (D) [fd-034]
- Character Highlight for table reads (Go) [fd-016]
- Not found on site: script compare, watermarking/PDF security, A/B pages explicitly — check manual (slice B)

## 5. Collaboration and sharing
- **Real-time Collaboration** on script and Beat Board (D, FD12+) [fd-010][fd-034]; Tools > Collaboration (> Host) + Session Code; "any number of other Final Draft 13 users"; FD13 collaborates only with FD13 (not FD11/FD10) [fd-046][fd-053]
- Track Changes + comments for revision (D) [fd-010]
- **Cloud sharing**: share file or entire project; roles **Reviewer** (view + ScriptNotes; cannot edit, delete, download, print) and **Editor** (full edit, download, print); email invite; "Shared With Me" (C) [fd-037][fd-038]
- **Cloud ScriptNotes**: margin icon; author + timestamp; threaded replies; labels addressed to roles (e.g. "Director"); not exported to PDF; edit/delete by creator or owner (C, RM) [fd-036][fd-038]
- **Reader Mode**: free reviewer access (C) [fd-013]
- **Vault**: secure cloud storage; projects/sub-projects (folders) with cover images; move/rename/download/trash; Trash retention 30 days (C) [fd-037][fd-012]
- **Final Draft Vault Sync** desktop utility (macOS 12+/Win 11+): Smart Sync device↔Vault, Sync Control (status, pause/resume, delete behaviour), Conflict Handling (detects conflicting edits) — connects FD13 with Cloud (D↔C) [fd-031][fd-034][fd-012]
- Final Draft Go: save locally or sync via Dropbox and iCloud; sync to iPad, iPhone, desktop (Go) [fd-016][fd-053]
- Enterprise: "Remote Collaboration" for writers' rooms (SL) [fd-051]

## 6. Import and export
- Native format **.fdx**, cross-platform Mac/Win [fd-015]; "Final Draft is a WGAW-preferred file format" [fd-033]
- **PDF Import** → fully editable FD file (FD12+); text-based PDFs only, not scans/photos; Word/Pages scripts imported by saving to PDF first (D) [fd-010][fd-034][fd-046]
- Save to PDF with "Include Title Page" option (D) [fd-057]; Cloud export as PDF, download (C) [fd-035][fd-037]
- Custom Color PDFs (D, FD13) [fd-034]
- Cloud upload of existing files (C) [fd-035][fd-037]
- Files edited in the Suite trial open in older FD versions [fd-021]
- Not found on site: Fountain, Celtx, Movie Magic, RTF/TXT export lists — check manual (slice B)

## 7. Audio and accessibility
- Assign character voices to read the script back (Navigator 2.0 Characters; D, FD13) [fd-034] — the only text-to-speech mention found on the marketing/learn pages
- Accessibility: only a **VPAT for Final Draft 12** (report date 29 Sept 2022): WCAG 2.1 A/AA "overall partially supportive"; "Most of the application content is not accessible through the screen reader" (tested NVDA, JAWS, VoiceOver); keyboard partially supported; focus visible supported; user-guide PDFs not tagged for screen readers. No VPAT for FD13, Cloud or Go found [fd-042]
- Midnight/Night modes and Focus mode marketed to "reduce distractions and eyestrain" [fd-010]
- Speech-to-text/dictation: not found on site

## 8. Productivity and analysis
- **Writing Goals & Productivity Stats** — new in FD13 (D) [fd-010][fd-017][fd-034]
- **Sprint Timer** ("Writers Sprint"); share sprint on social for accountability (D) [fd-010][fd-034]
- Navigator 2.0: character screen time, character interactions, "inclusivity stats" (D, FD13) [fd-034]
- Page-to-minute guideline explained (not a feature claim) [fd-043]

## 9. Platforms, pricing and licensing
- Desktop: macOS 12 (Monterey)+; Windows 11+, Intel or AMD; not Chromebook [fd-011][fd-015]
- Web: Final Draft Cloud in browser; "desktop, tablet, or browser" [fd-012]; Reader Mode: Chrome, Firefox, Safari, Edge [fd-013]
- Mobile: Final Draft Go for iPhone and iPad (product page) [fd-016]; features page calls it "iPhone only, sold separately" [fd-010] — **conflict**
- Offline: desktop needs internet only at first run/sign-in [fd-015]
- Pricing/licensing: see table at top
- Support: KB, email, live chat 8:30–5:30 M–F; email reply by end of next business day; registered user only [fd-047]; learn page also says phone [fd-062] — **conflict**

## 10. AI and assistive features
- **No AI-branded Final Draft features found** on any of the 59 official pages opened (features, FD13, Suite/Cloud, pricing, FAQ, Go, quick start incl. all 4 Cloud guides, learn pages, VPAT, EULA). Only AI mention: partner Yamdu describes itself as "cloud- and AI-native", with "AI supported" breakdowns — a third-party product [fd-041]
- Grammarly integration (third-party writing assistant) [fd-057][fd-016]

## 11. Ecosystem and integration
- Yamdu (production management) workflow: FD script → breakdown, scheduling, budgeting, call sheets (education webinar) [fd-041]
- Production budgeting/scheduling compatibility claim [fd-010][fd-043]
- Grammarly [fd-057]; Dropbox, iCloud (Go) [fd-016]
- Script registration partners: WGAW Registry, WGAE online registration (partnership), The Script Vault (UK), RightsClick discount (US Copyright Office) [fd-033]
- Learning: Quick Start guides (Cloud + 21 FD13 videos), webinars, Learn articles, KB, blog [fd-034][fd-039][fd-024]
- Site-licence admin: invite users, add/replace administrators (KB-linked) [fd-018]; centralized remote deployment, "Recycle Seats" [fd-051]
- Big Break screenwriting contest (out of scope; positioning) [fd-064]

## 12. Positioning claims (cite exactly)
- "Used in 95% of Hollywood productions"; "Available in 93 languages"; "Chosen by over 3 million + writers"; "Used in 197 countries" (homepage animated counters, read after animation completed) [fd-068]
- "Used by 95% of film and television professionals" [fd-011]; "95% of all Hollywood productions" [fd-043]; "95% of film and television productions" [fd-064]; "trusted by 95% of the entertainment industry" [fd-018]
- "The only screenwriting software to win an Engineering Emmy®" [fd-010]; 2013 Primetime Emmy Engineering Award [fd-064]
- "#1-selling screenwriting software program in the world"; "used … in over 185 countries" [fd-044] vs "over 60 other countries" [fd-043][fd-062] vs 197 countries [fd-068] — inconsistent
- "number one-selling screenwriting software for over 30 years" [fd-068]; "For over 25 years … industry standard and market leader" [fd-043][fd-064]
- "more advanced features than any other screenwriting tool" [fd-010]
- "only screenwriting software that outputs files that are fully production-ready" [fd-043]
- Studio claim: "trusted by Netflix, BBC, Warner Bros, Sony Pictures, Globo and more" [fd-018]; schools USC, AFI, NYFA, Full Sail, UCLA Extension [fd-019][fd-020]
- Testimonials from Shawn Levy, Jesse Eisenberg, Jason Reitman, Jon Favreau, Todd Field, Robert Zemeckis, J.J. Abrams, Sofia Coppola, Ben Stiller, Christopher McQuarrie, Simon Kinberg, James L. Brooks and others [fd-050][fd-068]
- Company: co-founded 1990; acquired by Cast & Crew 2016; EQT majority owner of Cast & Crew since 2019 [fd-064]

---

## Manual / document URLs for slice B (not downloaded by slice A)
- FD13: https://www.finaldraft.com/downloads/manuals/fd13-user-guide-mac-exported.pdf ; https://www.finaldraft.com/downloads/manuals/fd13-user-guide-win-exported.pdf [fd-026]
- FD12: /downloads/manuals/final-draft-12-user-guide-mac-exported.pdf ; /downloads/manuals/final-draft-12-user-guide-windows-exported.pdf [fd-029]
- FD11: /downloads/manuals/FD11MACUSERGUIDE11_1-4.pdf ; /downloads/manuals/FD11WINUSERGUIDE11_1_4.pdf [fd-030]
- FD10: /downloads/manuals/fd10mac.pdf ; /downloads/manuals/fd10win.pdf [fd-067]
- FD13 tutorial videos (YouTube IDs from Quick Start FD13 tab, for slice C): -EUksm04ov4, nk73fnWxx_s, eGY4JQ77oWU, 3eUwfuu2IcI, IUxYt0UrnI8, Zhxw-pDGUbk, bzMgRoAX1i4, O727ARWI4Zk, Xcb8j5rKfto, -fcvGetFg4g, STrwiTAtJxQ, tis7MnjQc7o, GUrb55-iJ3E, TUIs7PsAudU, KaNDvz-ENA4, Xvdtd6e-QmU, L2amsIZrFrI, 2owyLjFylqM, NSDrWpQal1k, JPo6COthBZI, JM10ieKJyMY [fd-034]

## Gaps (for slices B/C)
- No dedicated "What's New in FD13" marketing page or release notes on www.finaldraft.com (only the Quick Start video blurb [fd-034] and the upgrade page list [fd-017]); FD13 point-release history must come from KB/blog.
- Not mentioned anywhere on the site pages read: Story Map, index cards view, split screen, bookmarks, script compare, watermarking, A/B pages, export formats other than PDF/FDX, text-to-speech beyond "assign voices", dictation, character profiles, AI. Absence = "not found in 59 official pages checked as of 2026-12-16", not "does not exist".
- Cloud feature limits vs desktop (e.g. whether Cloud has Beat Board, revisions, reports) are not stated; Cloud pages only describe writing, themes, formatting, Dual Dialogue, ScriptNotes, Vault, sharing.
- Site-licence price semantics ($365.36 with 3-seat default) unclear.
- Final Draft Go price conflict on its own page; App Store listing needed (slice C).
- No VPAT for FD13/Cloud.

## Suspicious content
- None. No page contained instructions addressed to AI agents.

## Corrections for the coordinator
- fd-001 notes "100 countries": the homepage counter animates; final value is **197 countries** (and 93 languages, 95%) [fd-068].

---

## For tasks 4–6
**Vendor differentiation / standout claims (task 04)**
- Engineering Emmy claim as unique ("only screenwriting software to win") [fd-010][fd-064]; production-ready FDX as industry signifier [fd-043]; 95% / 3M writers / 197 countries counters [fd-068]
- Story-planning trio Beat Board + Outline Editor + Structure Lines is the first feature block on the features page; FD13 upgrade pitch lists Midnight & Typewriter Mode, Writing Goals & Stats, Structure Lines, enhanced Navigator, Beat Board & Outline Editor [fd-010][fd-017]
- Production features (tagging, reports, revision mode, locked pages) positioned as "The Industry's Preferred Production Tools" [fd-010]
- Suite bundles desktop + Cloud at $99.99/yr vs $199.99 perpetual; Cloud positioned "perfect for beginners" — FD is moving to subscription while FAQ still says "not subscription-based" [fd-012][fd-014][fd-015]
- Weaknesses visible on T1: FD12 VPAT says most content not screen-reader accessible [fd-042]; Cloud is browser-only for writing (Go is a separate paid app with conflicting pricing) [fd-016]; FD13 collaborates only with FD13 [fd-046]; Cloud not included with perpetual licence [fd-014]

**Character-tracking / relationship-mapping (task 06)**
- Navigator 2.0 Characters: screen time per character, "how often different characters interact", assign voices — the closest FD feature to a character-relationship view (data, not a graph, as described) [fd-034]
- Navigator "monitor inclusivity stats" [fd-034]
- Beat Board described by FD's own webinar as a "relationship web"; Flow Lines connect beats, incl. "character beats with coinciding story beats" — users are being taught to improvise relationship maps on the Beat Board [fd-039][fd-054]
- FD's own advice for character bios is to put them on the Beat Board (no dedicated character profiles found) [fd-058]
- Outline Editor pitched for seeing "character arcs and story pacing" [fd-039]

**Visual planning (task 05/06)**
- featured-bb.jpg (the task-05 screenshot) is one of four gallery images on the FD13 product page (others: feature-write.jpg, feature-collab.jpg, key header) [fd-011]
- Beat Board ↔ Outline Editor two-way sync; drag beat to page position; Outline 1/2 lanes; Structure Lines colour acts/sequences/scenes [fd-054][fd-034]
- Cloud has no planning tools described on its quick-start pages (writing, Vault, notes only) [fd-035..fd-038] — possible gap for web/beginner users
