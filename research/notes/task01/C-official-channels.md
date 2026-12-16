# Task 01, Stream C: Final Draft official channels (blog, app stores, YouTube, press releases)

Researcher: subagent C. Accessed 2026-12-16. Tools: WebSearch, WebFetch, curl to Apple's iTunes Lookup/Search API and to YouTube watch pages and the channel RSS feed (raw files saved in `research/raw/fd/appstore/` and `research/raw/fd/youtube/`). No browser. IDs used: fd-200 to fd-282 (83 sources: 79 T1, 1 T2, 3 T3).

## Dating caveat (read before using any date below)

Most legacy posts on finaldraft.com/blog now show "September 5, 2025" as their date, and that is also their `lastmod` in sitemap_blog.xml (about 150 posts). This is a blog re-platforming date, not the original publication date:
- The FD10 release post's body is dated "Monday, September 26, 2016" [fd-204].
- The FD9 post refers to OS X Mavericks (c.2013–14) [fd-205].
- "Final Draft 13 Is Here!" shows 2025-09-05 [fd-200], but the official press release and YouTube launch videos are dated 2024-01-09 [fd-244][fd-249].

At least one third-party review found in search repeats the wrong "FD13 released September 5, 2025" date (seen in a search snippet only, not logged). **Date features by the version the post names, not by the displayed post date.**

---

## 1. Script formatting and writing
- **SmartType** auto-complete builds six lists from the script: Characters, Extensions, Scene Intros, Locations, Times, Transitions. Items can be added, edited or deleted via Document > SmartType [fd-231] (post 2025-10-17, no version named). Desktop, plus Writer and Go apps [fd-232][fd-239].
- **SmartType options** [fd-231]:
  - Automatically Guess Next Character (alternates speakers)
  - Tab key goes to Character Extension
  - Show or hide the SmartType window
  - List order: alphabetical, or custom drag order
  - Auto-position the window
  - Sort characters by number of dialogues
  - SmartType colour
  - Custom scene-heading separators
- **Replace Character** (Edit menu) renames a character across all elements, SmartType, the Navigator Characters list and reports [fd-216]. The post warns "Replace characters cannot be undone". In FD13, renaming in the Navigator updates the Beat Board and script [fd-200][fd-248].
- **Element-conversion shortcuts:** Cmd+Option+number (Mac) or Ctrl+Shift+number (Win) [fd-222].
- **Reformat tool** (Tools > Reformat) steps through paragraphs to assign elements [fd-222][fd-225][fd-275].
- **Format Assistant** finds extra blank lines, stray spacing and characters without dialogue, then offers Fix or Next. It can run automatically before print or PDF [fd-222][fd-275].
- **Elements window** (Format > Elements on Mac; Element Settings on Win): per-element Font and Paragraph tabs. "Apply a Template" reformats the whole script [fd-237].
- **Title page:**
  - Separate editing window, industry-standard template with a "Based On" placeholder [fd-221]
  - Multiple title pages, numbered in Roman numerals [fd-221]
  - Images on the title page, since FD11 [fd-221]
  - "Include Title Page" option when printing or exporting PDF [fd-221]
  - Multi-page title pages also supported in FD Go [fd-239]
- **Alternate Dialogue**, introduced FD10 [fd-204]:
  - View > Show Alts; + adds unlimited alternates; arrows cycle; numbered menu picks; − deletes [fd-213]
  - Only the current alternate prints or goes to PDF [fd-213]
- **Images**, introduced FD11 [fd-214][fd-270]:
  - Allowed in the script body, title page, Beat Board and Story Map
  - Insert > Image or drag-and-drop
  - Under 1 MB recommended
- **Emoji** in scripts, beats, title pages and ScriptNotes (new in FD13) [fd-200][fd-240][fd-244].
- **Typewriter mode** keeps the current line centred, with an optional underline or frame (new in FD13) [fd-200][fd-240].
- **Focus Mode** (new in FD12) [fd-203][fd-245]:
  - Opened from the reticle/Focus icon in the status bar; Esc exits [fd-236][fd-278]
  - Hides the Ruler, Outline Editor and Navigator [fd-236][fd-278]
  - Full screen on Mac, maximised on Windows [fd-278]
- **Night Mode** (FD11): inverted colours, from the status-bar moon icon or Preferences > Appearance; "Classic" reverts [fd-215][fd-270]. Improved Night Mode toggle in FD Go [fd-239].
- **Midnight Mode** (new in FD13): dark-grey theme [fd-200][fd-240].
- **Customizable Status Bar:** new to Mac in FD13, previously Windows-only [fd-202]. Right-click toggles: Page Number, Scene Number, Document Status, Sprint Timer & Writing Stats, Dictation, Focus Mode, Appearance, Zoom slider, Zoom.
- **Toolbar** [fd-279]:
  - Mac: customizable (add, remove, reorder; icon/text display) and shared across documents
  - Windows FD13: Ribbon by default, Classic View option, customizable Quick Access Toolbar
  - Toggle Case command
- **Spelling and grammar checking** [fd-200]. Spell-check language can be changed for non-English writing [fd-263].
- **Languages:** "Write in over 95 different languages" (Mac App Store FD13 and FD Go listings) [fd-240][fd-239].
- **Page sizes:** US Letter and A4 pagination (FD Go) [fd-239]. Automatic (MORE)/(CONT'D) (FD Go) [fd-239].
- **Templates:**
  - "Dozens of templates": screenplays, teleplays, comics, immersive storytelling, graphic novels, stage plays [fd-200]
  - FD9 era: 100+ templates [fd-205]
  - FD Go: TV, Film and Stage Play templates [fd-239]
  - Cloud: "Screenplay for Beginners" template [fd-282]
- **Micro Drama template** (TV category; Episode element centred, bold and underlined; three sample episodes) and **ReelShort Vertical Drama template** (developed with ReelShort). FD13; post 2026-08-24 [fd-228].
- **Series Bible template** (TV category) [fd-227], post 2026-07-02:
  - Sections: Overview, Why This Why Now, World, Tone & Topics, Backstory, Where We Begin, Characters, Pilot synopsis, five-season outlines
  - Paired pre-built Beat Board with season columns, structural markers and 13-episode cards
- **"Easy Write" accessibility template** with TAPE Community Music and Film [fd-229]:
  - Question prompts: "Who's speaking?" replaces Character; "What's happening?" replaces Action
  - Easy Read font and colour-coded elements
  - Promised as a free update for FD12 users "later this year"
  - Shipping status not confirmed in T1 channels checked: **[UNVERIFIED]**

## 2. Navigation and views
- **Navigator (FD9):** the "All New Navigator" replaced the Scene Navigator. It shows scenes, ScriptNotes and character arcs [fd-205].
- **FD11 Scene Navigator / Character Navigator** [fd-218][fd-273]:
  - "Character In Scenes" pane adds or removes non-speaking characters
  - Since 11.0.2, character info appears in both the Scene and Character Navigators
  - Character Navigator shows speaking and non-speaking scenes, plus an "Inclusivity Analysis"
- **Navigator 2.0 (FD13)** [fd-200][fd-248][fd-265][fd-264][fd-240]:
  - Opens with a Script tab, which merges the old Scenes and Tags tabs
  - Characters tab works as a cast list; ScriptNotes tab
  - Add, rename, reorder, filter and remove tabs; save filtered tabs
  - Choose columns (location, page, time, categories)
  - Summary column toggles outline paragraphs in the script
  - Edit cells and scene headings, with changes propagating to the script; reorder rows to reorder the script
  - Export custom tab tables
  - Outline directly in the Navigator
  - "Monitor inclusivity stats"
  - Characters tab: screen time per character, "how often different characters interact", voice assignment, highlight colours
- **Character Highlighting** (FD9/10: Format > Highlight Characters) [fd-238]:
  - One colour per character
  - Shows in PDF, and in colour print with "Text in Color"
  - Also in FD13 [fd-240], FD Go [fd-239] and Writer [fd-232]
- **Bookmarks:** Insert > Bookmark, jump via Document > Bookmarks; up to 100 per script [fd-220].
- **Go To** (Cmd/Ctrl+G): page, scene, paragraph-type search (e.g. a name only in Dialogue), bookmarks, revisions by set, header labels [fd-233].
- **Scene View** (FD11, View > Scene View): chronological scene thumbnails with scene titles; Insert New Scene [fd-272].
- **Index Cards view:** fixed grid, script order, one card per whole scene [fd-274][fd-220].
- **Split screen:** View > Split Vertically shows script and Beat Board together [fd-209][fd-215].
- **Zoom:** zoom slider [fd-202]; pinch to zoom in FD Go [fd-239]; iPhone Scene Navigator in FD Go [fd-239].

## 3. Story development and outlining
- **Introduced in FD10 (2016):** Beat Board, Story Map and Structure Points [fd-204].
- **Beat Board** [fd-207] (post 2025-09-17):
  - Double-click or Insert > New Beat
  - Image beats: drag a .png/.jpg, or "New Beat from Image" [fd-214]
  - Free placement; custom colours
  - **Flow Lines**: colour-coded lines connecting beats, e.g. to track a character arc [fd-207][fd-235]
  - Export to PDF
  - Beats hold any-size units, from part of a scene to a season, plus non-plot material such as character descriptions, theme, songs, wardrobe [fd-274]
  - "Improved Beat Board": customize which beats appear and their look (FD13) [fd-240][fd-244]
  - FD13 real-time collaboration covers "both the script and the Beat Board" [fd-240]
- **Beat Board and script:**
  - Dragging highlighted script onto the board creates a formatted beat [fd-209]
  - Dragging a beat into the script places the formatted scene [fd-209]
  - Right-click "send to script" [fd-207]
  - Boneyard workflow for cut scenes [fd-209]
- **Story Map (FD10/11)** [fd-277][fd-209][fd-214]:
  - Structure points (squares) and beats (diamonds) at page positions
  - Set target script length; pages beyond it show red
  - Hover preview; double-click jumps to the beat
  - Post says "Final Draft 12 has many more advanced story-building tools"
- **Outline Editor** (introduced FD12, "multiple customizable lanes") and **Outline Elements** (the outline sent to the script stays visible as reference) [fd-203][fd-245].
- **Outline Editor details** [fd-208]:
  - Lanes: Outline 1, Outline 2, Page ruler lane, and a scene lane with scene colours
  - Zoom slider; blue cursor line
  - Beats default to ½ page and resize down to ⅛ page, synced with the Beat Board
  - Outline 1 beats act as parents of Outline 2 beats
  - Target script length, with red overflow
  - "Send Outline to Script" creates Outline 1, Outline 2 and Outline Body elements
- **FD13 custom Outline Editor** [fd-200][fd-201][fd-252][fd-262]:
  - Add, rename, move and remove lanes, without limit ("as many lanes as you want")
  - Change lane elements and indent/outdent hierarchy
  - Outline styles shown in lane names; outline shown in the Script lane
- **Structure Lines (FD13)** [fd-200][fd-251][fd-235]:
  - Colours for outlines, acts, sequences and scenes
  - Shown in the script, Navigator and Outline Editor Script lane
  - Show or hide; include in PDF; send coloured beats to script
  - Assignable from the Navigator Script tab
- **"1-2-3" workflow:** Beat Board, then Outline Editor, then script [fd-202][fd-207][fd-250][fd-278].
- **Idea to Draft Tutorials** (FD13, Help menu): Screenplay, Series, Stage, Manuscript, Graphic Novel and Podcast. Each opens a split Beat Board plus new document with step-by-step prompts [fd-202].
- **"Character Development Tools"** (FD13): inside Navigator 2.0 — screen time, character interactions, voices [fd-240][fd-244][fd-264].
- **ScriptNotes:**
  - FD11: paragraph-anchored or general notes, with name, category and colour [fd-212]
  - FD11: non-printing flags; pinnable Navigator palette; Shift+Cmd+K (Mac) / Ctrl+J (Win); ScriptNotes report [fd-212]
  - FD12: speech-bubble icon, notes side-by-side with the script, grouping by type, timestamps, colour [fd-234]
  - Also in FD Go (add, colour-code, label, edit) [fd-239], Writer [fd-232] and Cloud Writer [fd-258]
- **Tagging for story analysis:** tags and sub-tags for clues, payoffs, themes and rewrite teams; "Tag All Characters" [fd-280][fd-217].

## 4. Revision and production
- **Track Changes** (introduced FD12) [fd-203][fd-211]:
  - Accept or reject per change, or Accept All / Reject All
  - Works with live collaboration
  - Name and markup colour set in Preferences
- **Revision Mode** [fd-211][fd-240]:
  - Lock pages first; numbered revision sets and colours (blue, pink…); revised pages marked
  - FD12 handles more than 20–30 sets
  - Mac App Store FD13 listing: page locking, omit scenes, A-pages, revision colours on A/B pages, coloured production pages in PDF
- **FD Go production features** [fd-239]:
  - Scene numbering, omit scenes, coloured and locked pages
  - Active or collated revisions; switch between revision sets
  - Edit header and footer
- **Tags Mode** (Cmd/Ctrl+T, Production menu) [fd-217][fd-280]:
  - Custom tag categories with text colour, highlight and underline
  - Tag counts as a Navigator column
  - Tags Report grouped by tag or by scene
  - FD11 marketing: tag "props, animals, actors, budgets, and schedules" [fd-270]
  - No breakdown export to scheduling software described in the blog posts checked
- **Reports:**
  - "Eight different reports for production including Scene, Character, and Location" (FD13 Mac App Store) [fd-240]
  - How to run reports [fd-260]
  - FD Go: Cast, Scene, Location reports [fd-239]
  - Writer app: character, cast, location, statistics and profanity reports [fd-232]
- **Character Sides** printing for auditions [fd-261].
- **Watermarking** in printing and PDF [fd-240].
- **Print options** [fd-271]:
  - Print or PDF subsets: pages, scenes, revision sets
  - Print revised pages; coloured text
  - Reverse order; odd/even pages

## 5. Collaboration and sharing
- **Collaboration:** introduced FD10 [fd-204]; "collaboration chatroom" in FD11 [fd-270].
- **FD11 Collaboration tech tip** [fd-210]:
  - Host starts a session and shares a Session ID
  - Any number of co-writers, each with a colour bar and cursor
  - Built-in chat; host refresh
  - "Not stored on a third-party server"; each participant saves a copy
- **Official remote-work video** (2020-07-01) [fd-269][fd-224].
- **FD13:** real-time collaboration on the script and the Beat Board [fd-240].
- **Final Draft Cloud (Suite)** [fd-206][fd-255][fd-259][fd-282]:
  - Asynchronous collaboration and sharing from the Vault
  - Projects to store bibles, pitch decks and treatments
  - Access managed via the Final Draft Address Book
  - Encrypted storage
- **Reader Mode:** free view-and-comment-only access for invited readers [fd-246].
- **Get Notes** (FD13, File menu): request paid tailored feedback on a finished script [fd-202].

## 6. Import and export
- **File handling** [fd-223][fd-281]:
  - Native FDX format; files saved locally — "Final Draft does not store your files"
  - Auto-backup on every save or auto-save; default 100 copies, max 1,000
  - Backup folder can move to cloud, external drive or NAS
  - Autosave [fd-240]
- **PDF Import** (new in FD12) [fd-203][fd-245][fd-275]:
  - Text-based PDFs only
  - Assigns elements and fills in the title page
- **Plain-text import:** open as Script. Copy/paste from word processors is discouraged because it can corrupt files [fd-225].
- **Custom Color PDFs** (FD13): match Night, Midnight and custom themes [fd-200][fd-244].
- **Other exports:** Beat Board to PDF [fd-207]; Navigator tables [fd-200]; Cloud Writer PDF export [fd-282].
- **Mobile file transfer:**
  - FD Go: FDX via iCloud, Dropbox, OneDrive, Box and the iOS Files app; PDF export via Dropbox, iCloud or email [fd-239][fd-219]
  - Writer app: Dropbox sync; email FDX or PDF [fd-232]
- **Vault Sync:** optional desktop-to-cloud sync [fd-282].

## 7. Audio and accessibility
- **Text-to-speech:**
  - FD13 Navigator: assign character voices to "read your script back to you" [fd-240][fd-264]
  - Voice assignment existed in FD11 (third-party tutorial, T3) [fd-268]
- **Dictation:** voice-to-text in FD11 [fd-270]; Dictation toggle in the FD13 status bar [fd-202].
- **Screen readers:** JAWS (Win) and VoiceOver (Mac) support described as in progress in the FD12 era [fd-229]. Current status **[UNVERIFIED]**.
- **Mobile input:** Bluetooth keyboard and Universal Control support in FD Go [fd-239].

## 8. Productivity and analysis
- **Writing Stats and goals (FD13)** [fd-200][fd-244][fd-240]:
  - Writing time and pages added, by day, week, month or year
  - Streaks, peak days and peak times
  - Sprint Timer stopwatch
  - Share sprints on social media
- **Target script length** in the Outline Editor and Story Map [fd-208][fd-277].
- **Inclusivity stats/analysis:** Navigator 2.0 [fd-265][fd-240]; FD11 "Inclusivity Analysis" [fd-273].
- **Character analytics:** screen time and character-interaction counts [fd-264].
- **Mobile statistics:** Writer statistics reports (words, paragraphs, scene headings, shots) and profanity report [fd-232].

## 9. Platforms, pricing and licensing
- **FD13 desktop:** Mac and Windows [fd-200].
- **Mac App Store FD13** (seller: Cast & Crew Production Software, LLC) [fd-240]:
  - $199.99; macOS 10.15+; English only
  - First listed 2024-01-09; current version 13.5.1 (2026-11-16), notes "Minor bug fixes"
  - 0 US ratings
- **FD13 launch:** 2024-01-09 "surprise drop" [fd-244][fd-249].
- **FD12 launch:** Monday 2021-04-12, a surprise early drop [fd-245][fd-203]:
  - Free automatic upgrade for anyone who bought FD11 after Feb 15
  - 30-day free trial of FD12 promoted at the time [fd-278]
- **FD11:** $249 at launch [fd-270]. The FD11 launch date was not found in T1 sources checked **[gap]**.
- **FD10:** released 2016-09-26 (AWN repost) [fd-204]. Site Licence for studios, production companies and schools [fd-204].
- **Final Draft Suite** [fd-282][fd-206][fd-255]:
  - Subscription that includes FD13 desktop plus Final Draft Cloud
  - "As low as" $16.99, described as "One Low Annual Price"
  - One 5-day trial per customer
  - Existing FD11–13 licences are unchanged
- **Final Draft Cloud** (browser) [fd-206][fd-255][fd-246]:
  - Accessible from desktop, tablet or phone
  - Reader Mode works in Chrome, Firefox, Safari and Edge
- **Final Draft Go** (iPhone/iPad; App Store) [fd-239]:
  - Free download with subscription ($1.99/mo or $9.99/yr per the official product page, seen in a search snippet only — not opened, **[UNVERIFIED]**)
  - iOS/iPadOS 16+; English and Spanish
  - First released 2023-05-04; current 7.5.1 (2026-12-07), notes "New Home Screen; Improved Create Script Sheet"
  - US rating 4.0 from 1,806 ratings
  - Grammarly integration
  - Offline only with a locally downloaded copy [fd-219]
- **Only two apps** are listed in the US App Store from the seller: Final Draft Go and Final Draft 13. There is no Cloud, Reader, Writer or Mobile app [fd-241].

## 10. AI and assistive features
- **No AI writing, analysis or generation features** were found in any official blog post, app listing, launch video or press release checked (fd-200 to fd-282).
- **AI-related claims are protective:** "Encrypted Cloud Storage ensures your scripts are protected from AI scraping" [fd-282]. The product page also mentions "added protection for your files against AI scraping" [fd-282].
- **APIs and MCP:** one T2 article says Final Draft Cloud has "APIs and MCP connections" with integrations planned (e.g. Yamdu) [fd-247]. This is single-source, not confirmed by T1: **[UNVERIFIED]**.
- **Grammarly** integration in FD Go [fd-239] (third-party assistive).

## 11. Ecosystem and integration
- **Partner templates:** ReelShort (vertical drama) [fd-228]; TAPE Community Music and Film (Easy Write) [fd-229].
- **Get Notes** coverage service [fd-202].
- **Grammarly** in FD Go [fd-239]; Universal Control with Mac [fd-239].
- **Official training:**
  - YouTube channel "Final Draft" (UCYXcOXLvr3X_ZdA1wbs-vyg), with FD13 feature videos published 2024-01-09 [fd-249][fd-250][fd-251][fd-252][fd-264][fd-265][fd-267]
  - Cloud tutorial series published 2026-02-24 [fd-255]–[fd-259]
  - How-to shorts, Dec 2025–Jan 2026 [fd-254][fd-260]–[fd-263]
- **Ownership:** Cast & Crew Entertainment Services acquired Final Draft, Inc. on 2016-02-02. Terms were undisclosed; Final Draft kept its name and team (Marc Madnick, CEO and co-founder) [fd-243].

## 12. Positioning claims
- "Used by 95% of the film and television industry"; updated "for over 25 years" [fd-200].
- Elsewhere: "over 95% of film and television productions in North America" [fd-260][fd-262]. The Suite page says "95% of Film and TV Professionals" [fd-282]. **The wording varies between sources.**
- "Number-one selling screenwriting application in the world", published "for over 30 years" [fd-249]; "#1-selling" [fd-239]; "best-selling" [fd-240].
- "Only screenwriting software that allows writers to fully customize their writing environment" [fd-250]; "With Final Draft 13, customization is at the forefront" [fd-200].
- Named users: J.J. Abrams, Bong Joon Ho, Sofia Coppola, Guillermo del Toro, Issa Rae, Aaron Sorkin [fd-249]. The Mac App Store lists James Cameron, JJ Abrams, del Toro, Jon Favreau, Sorkin and Coppola [fd-240].
- Primetime Emmy Engineering Award 2013; "undisputed industry standard" [fd-243].

---

## Key question 1: When were Final Draft Cloud, Final Draft Suite and Reader Mode launched, and what do they do?

### Takeaway
Final Draft Cloud (with the Suite subscription and the free Reader Mode tier) appears to have launched around **24 February 2026**. That is the day the official YouTube channel published five "Final Draft Cloud" launch/tutorial videos. No T1 press release or dated announcement was found.

What each product does:
- **Cloud:** a browser workspace made of Writer (online editor) and Vault (project storage, sharing, async collaboration), with optional desktop Vault Sync.
- **Suite:** the subscription bundling FD13 desktop and Cloud.
- **Reader Mode:** free, invite-only, view-and-comment access.

### Cited findings
- Five Cloud videos were published 2026-02-24 on the official channel: Meet Final Draft Cloud, Getting Started with Writer, Advanced Writing Features, ScriptNotes, Meet the Vault — [fd-254][fd-255][fd-256][fd-257][fd-258][fd-259].
- "Meet Final Draft Cloud" calls it "the online version" of Final Draft, accessible from desktop, tablet or phone, included with a Suite subscription — [fd-255].
- The Cloud blog post (displayed 2026-03-11) describes it as browser-based, keeping formatting, syncing to desktop drafts, and offering a Vault per project and sharing from the Vault — [fd-206].
- The Suite product page describes:
  - "Our new online writing workspace"
  - Writer, Vault, async collaboration, Address Book access control, encrypted storage, PDF export
  - Pricing "as low as" $16.99, annual; 5-day trial
  - Existing licences unchanged
  — [fd-282]
- The Reader Mode page describes free, view-and-comment-only access in which you cannot edit. Scripts are invite-only; no credit card is needed; it runs in modern browsers — [fd-246].
- Corroboration (non-T1):
  - T2: "launching Final Draft Cloud in February 2026" [fd-247]
  - T3: a YouTuber in April 2026 says Final Draft "recently launched suite and cloud" [fd-266]

### Inferences
- The launch month is February 2026 with medium confidence: official video dates plus T2 corroboration. The exact public launch day is not stated by any T1 page.

### Gaps
- No Cast & Crew/Final Draft press release for Cloud/Suite was found. Searches tried:
  - "Final Draft Suite" "Final Draft Cloud" launch announced
  - castandcrew.com Final Draft Cloud Vault Writer announcement
  - "Final Draft Cloud" browser screenwriting new 2025 OR 2026
- The Cloud quick-start pages (finaldraft.com/learn/final-draft-quick-start/cloud/...) and kb.finaldraft.com Cloud sections were not opened. They were left for the product/support stream.

## Key question 2: What mobile apps exist now, what can they do, and what was discontinued?

### Takeaway
The only current mobile app is **Final Draft Go** (iPhone/iPad), a subscription app first released 2023-05-04 and now at v7.5.1 (2026-12-07). Final Draft Cloud adds browser access on phones and tablets. There is no Android app in the sources checked.

Older iOS apps no longer appear in the US App Store under the seller: Final Draft Writer, Final Draft Reader and "Final Draft Mobile".

### Cited findings
- **FD Go feature list** [fd-239]:
  - Write, edit and read FDX
  - Tab/Enter; Elements bar (iPad); SmartType; ScriptNotes; character highlighting
  - 95+ languages; US Letter and A4
  - Automatic MOREs/CONT'Ds
  - Scene numbering, omit scenes, locked and coloured pages, active or collated revisions
  - Cast, Scene and Location reports
  - iPhone Scene Navigator; header/footer editing
  - Pinch zoom; Night Mode
  - Universal Control; Grammarly
  - iCloud, Dropbox, OneDrive and email
- **Seller's current App Store catalogue:** only Final Draft Go and Final Draft 13 (Mac) [fd-241].
- **Final Draft Writer** (iPhone/iPad, older companion) [fd-232][fd-276]:
  - Scene navigation, highlighting, search, spellcheck
  - Coloured dated revision pages
  - Dropbox sync; email FDX/PDF
  - SmartType; reports incl. profanity; ScriptNotes
  - Compatible with FD v8 scripts
  - Featured in Apple's iPad Air ad [fd-226]
- **2016 acquisition release:** named "iOS apps for iPhone and iPad, including the Reader and Writer apps" [fd-243].
- **Go app file handling** [fd-219]:
  - Opens files via the iOS Files share sheet
  - Supports Dropbox, iCloud, Box and OneDrive
  - The Files browser does not work offline

### Inferences
- Final Draft Writer and Final Draft Reader were replaced. The lineage was likely Writer/Reader, then FD Mobile, then Go, but **only partly evidenced in T1**:
  - Absence from the store is cited [fd-241]
  - The claim that FD Mobile was a paid one-time app replaced by subscription Go appears only in App Store user reviews, seen in search snippets and not opened (T4) **[UNVERIFIED]**

### Gaps
- No official discontinuation notice was found for Writer, Reader, Mobile or CollaboWriter. CollaboWriter was not found in any source checked.
- No Google Play listing was found (no search result surfaced one).
- The App Store web pages returned HTTP 429, so version history and reviews were not read. The Apple API data was used instead [fd-242].

## Key question 3: What do the tech-tip posts document that product pages don't?
Minor behaviours and limits, mostly dated to FD11/FD12:
- 100-bookmark limit [fd-220]
- Backup retention of 100 by default and 1,000 max, relocatable [fd-281]
- Replace Character can't be undone [fd-216]
- Only the current alt-dialogue line prints [fd-213]
- ScriptNotes flags don't print [fd-212]
- Image size advice under 1 MB [fd-214]
- Non-speaking characters handled in the Scene Navigator since 11.0.2 [fd-218]
- Go To by paragraph type or revision set [fd-233]
- Print subsets by revision set, odd/even or reverse [fd-271]
- SmartType sort by dialogue count and Guess Next Character [fd-231]
- Index Cards vs Beat Board differences [fd-274]
- Story Map target length [fd-277]
- Outline beat sizing down to ⅛ page and parent/child lanes [fd-208]
- Tag sub-categories for story analysis [fd-280]
- FD Go needs a local copy offline [fd-219]
- Collaboration has no third-party server [fd-210]

## Discontinued or renamed products and features (evidence)
- **Final Draft Writer / Final Draft Reader (iOS):** named in 2016 [fd-243]; not in the current App Store catalogue [fd-241].
- **Final Draft Go (2023):** the current mobile app [fd-239].
- **Scene Navigator to Navigator:** replaced in FD9 [fd-205]. Scenes and Tags tabs were merged into the Script tab in Navigator 2.0 (FD13) [fd-248].
- **Story Map:** introduced FD10 and still documented for FD11 [fd-277]. It is not named in the FD13 marketing lists [fd-240][fd-244]; the Outline Editor appears to be its successor (FD12) [fd-203]. Whether Story Map still exists in FD13 is **[UNVERIFIED]** here; check the FD13 user guide.
- **Structure Points (FD10):** not in FD13 lists. **Structure Lines** in FD13 is a different feature (colour bars) [fd-204][fd-200].
- **Writing apps are subscription-based now** (Go and Suite), versus earlier one-time apps — partly evidenced [fd-239][fd-282].

## For tasks 4–6
- **Vendor differentiators:**
  - Customization: "only screenwriting software that allows writers to fully customize their writing environment" [fd-250]
  - 95% industry-use claims [fd-200][fd-260]
  - FD13 headline set: Navigator 2.0, Structure Lines, custom Outline Editor lanes [fd-240][fd-244]
- **Character tracking and relationship mapping:**
  - FD13 Navigator 2.0 Characters tab tracks "how often different characters interact" and screen time per character [fd-264][fd-240][fd-244]. This is the closest official feature to a character-relationship view. It is tabular, not a graph, as far as the descriptions show.
  - Flow Lines on the Beat Board link beats, e.g. to track a character arc [fd-207][fd-235]
  - Tag All Characters and character appearance reports to spot underused characters [fd-280]
  - Inclusivity analysis/stats [fd-265][fd-273]
  - Highlight Characters [fd-238]
  - Character Sides printing [fd-261]
  - Blog guidance on tracking arcs relies on Beat Board colours, Flow Lines and Structure Lines [fd-235]. Final Draft has no dedicated arc or relationship view in these sources.
- **Visual planning:**
  - The Beat Board is free-form; the Outline Editor is a lane timeline with page ranges, ½ to ⅛ page beats and unlimited lanes [fd-207][fd-208][fd-262]
  - The Story Map era had structure points and target length [fd-277]
  - Index Cards are grid-only and whole-scene-only, which is a limitation stated by FD itself [fd-274]
  - Series Bible template ships a pre-built season Beat Board [fd-227]
  - Idea to Draft tutorials pair the Beat Board with a document [fd-202]
- **Workarounds the vendor itself suggests:**
  - Beat Board as a "boneyard" for cut scenes [fd-209]
  - A "Status" tag category to track rewrite state [fd-217]
  - Tags for clues, payoffs and rewrite teams [fd-280]
  - Backing up the backup folder to Dropbox [fd-281]
  These hint at missing first-class features: a scene status field, a cut-scene bin, and setup/payoff tracking.
- **Mobile pain:**
  - App Store snippets mention crashes and login problems in FD Go, and resentment at the switch from a one-time purchase to subscription (T4 snippets, not opened) **[UNVERIFIED]**
  - The FD Go Files browser does not work offline [fd-219]
  - FD Go: 4.0 average from 1,806 ratings [fd-239]
- **Collaboration model shift:** FD11 peer-to-peer live sessions with "no third-party server" [fd-210] moved to Cloud async collaboration and a Vault [fd-282]. AI-scraping protection is used as a selling point [fd-282].
- **Accessibility:** Easy Write template and screen-reader commitments [fd-229]. Delivery is unverified, which is a possible gap for competitors to fill.

## Suspicious content
- No page contained text addressed to AI agents.
- Several search results came from apparent spam/aggregator domains republishing Final Draft content. They were not opened or cited:
  - old.fbpe.org
  - irc.pcper.com
  - backup.hollywoodcamerawork.com
  - web.kartcsainz.com
