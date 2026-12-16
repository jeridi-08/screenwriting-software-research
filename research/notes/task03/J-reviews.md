# Slice J — App-store and review-site reviews (task 03)

Accessed 2026-12-16. Files: `sources_J.csv` (use-001…use-074), `reviews_J.csv` (465 rows), `coding_J.md`. Raw data: `research/raw/community/appstore_web_<app>_<cc>.json`, `appstore_fdgo_p1.json`.

## Method and sample (read before using the counts)

- **Apple customer-review RSS** (`itunes.apple.com/<cc>/rss/customerreviews/…/json`) gave only the page already saved earlier today (Final Draft Go, US, most recent, 49 reviews with app versions 7.3.2–7.5.1, dated 2026-03-22 to 2026-12-11) [use-002]. From ~09:30 every RSS request returned an empty feed (all apps, pages, sorts, US/GB storefronts, json and xml, retried after pauses) [use-003].
- **Fallback:** the public apps.apple.com review page for each app and storefront (`apps.apple.com/<cc>/app/id<ID>?see-all=reviews`). It embeds up to 10 reviews, Apple's default "most helpful" selection, with date, stars, title, text and the developer's reply, but **no app version**. It has no pagination [use-004…use-057]. Storefronts: US, GB, CA, AU for all 13 apps. For Final Draft Go, Final Draft 13 and Fade In I also checked IN, IE, NZ, SG and ZA.
- **Apps covered (IDs checked with the iTunes lookup API [use-001]):** Final Draft Go 1614876398 (7.5.1; 1,806 US ratings, average 4.0). Final Draft 13 Mac 6450966627 (13.5.1). Fade In Mac 488557039 (5.0.15). WriterDuet 1237820649 (84 US ratings, average 3.2). Arc Studio 1502887007 (85, average 3.4). Highland Pro 6612007609 (31, average 4.5). Slugline 2 Mac 1483507254. Slugline iOS 1217359226 (14, average 2.6). (beat) iOS 6458740044. Save the Cat! 1495073895. Story Planner 860024390. Scrivener iOS 972387337. Scrivener 3 Mac 1310686187.
  - **Not found:** Celtx has no app in the US store (searched both software and macSoftware) [use-001]. Fade In Mobile was not found either.
- **Review sites:**
  - Trustpilot: Final Draft (8 reviews), Celtx (5), Arc Studio (9) and Fade In (1). WriterDuet has no Trustpilot profile (404) [use-058…use-062].
  - MacUpdate: Final Draft (5 written reviews, FD10–11) and Fade In (4 written reviews, v1.2–2.0) [use-073][use-074].
  - Blocked (403, logged once): Capterra, G2, GetApp and Software Advice [use-063…use-066].
  - No user reviews: Product Hunt pages for Arc Studio, Celtx and Highland (0 reviews), and WriterDuet (404) [use-069…use-072]. AlternativeTo has no reviews for Final Draft and a 404 for Fade In [use-067][use-068].
- **Totals:** 465 reviews (433 App Store + 32 review-site), of which 444 are coded and 21 are `UNCODED` (one-line or off-topic reviews, counted but not coded). By app: Final Draft Go 108, Final Draft desktop 24 (Mac App Store 11, Trustpilot 8, MacUpdate 5), Fade In 20, WriterDuet 40, Arc Studio 34, Highland Pro 27, Slugline 47 (iOS 31, Mac 16), Beat 19, Save the Cat! 23, Story Planner 40, Scrivener 78, Celtx 5.
- **How to count:** n = distinct reviews per code. Never mix these with Reddit or forum thread counts.
- **Bias:**
  - "Most helpful" selections and written reviews skew negative. For example, 67 of 108 coded Final Draft Go reviews are 1-star, while the store average is 4.0 from 1,806 ratings [use-001][use-004].
  - App Store reviews skew towards **mobile** use: most apps are iOS, and the Mac App Store has few reviews.
  - Dates run from 2012 to 2026. Check the date before calling a bug current.

## Most useful (praised features, n reviews)

1. **Mobile app / writing on the go:** 28 reviews.
   - Beat, 8 [use-040-r004][use-041-r006][use-041-r008]: praised as the only reliable iPad option for FDX/Fountain files, at a low price.
   - Final Draft Go, 9: praise is always conditional ("when it works") [use-007-r009][use-005-r009][use-004-r009][use-002-r043].
   - Highland Pro, 4 [use-031-r005][use-030-r007].
2. **Cloud sync/backup across devices:** 22 reviews.
   - Praised for Highland Pro iCloud [use-030-r007][use-031-r002], Story Planner native iCloud [use-047-r010][use-046-r009] and the Arc Studio browser/app/cloud ecosystem [use-025-r007].
   - Sync is also the most common bug theme (see Bugs).
3. **Customer support / responsive developer:** 21 reviews. This is the main reason Fade In gets 5 stars: the developer answers every email [use-017-r005][use-017-r006][use-017-r007][use-017-r010][use-062-r001][use-074-r003]. Arc Studio and Beat get similar praise [use-061-r006][use-041-r007][use-041-r008].
4. **Formatting/pagination ("it formats so I can focus on story"):** 19 reviews.
   - Final Draft 13: "I don't have to think about general formatting" [use-013-r006][use-015-r001].
   - WriterDuet for beginners [use-024-r007][use-021-r007][use-022-r007]; Slugline auto-Fountain formatting [use-033-r005][use-037-r008].
5. **Focus/distraction-free UI:** 18 reviews: Highland 5, Fade In 4 [use-018-r001][use-017-r004][use-029-r001][use-030-r007][use-025-r006].
6. **Outlining/structure tools:** Outline Editor/structure lanes 16, Beat Board/beat sheet 7, Index cards 8.
   - Save the Cat! beat board [use-045-r003][use-042-r001].
   - Arc Studio's beat sheet drag-and-drop moves the script with it [use-025-r006]. Arc Studio also shows the outline beside the script [use-025-r009].
   - Arc vs FD Go: "you can actually view your story structure" [use-026-r004].
7. **Notes/comments:** 13 reviews, e.g. Highland's Shelf and in-app lookup [use-032-r001][use-031-r002], Slugline colour-coded notes [use-033-r007] and FD13 notes used to flag spots to fix later [use-013-r006].
8. **Fountain support / open files (no lock-in):** 13 reviews: Beat 4, Slugline 4, Fade In 2 [use-040-r001][use-041-r006][use-017-r002][use-017-r009]. FDX import/export is praised in 5 more [use-017-r009][use-025-r009][use-041-r006].
9. **Character tools:** 10 reviews, mostly Story Planner, plus Arc Studio's character bios and character-arc timeline [use-025-r009] and Save the Cat! characters with relationships [use-042-r001].
10. **Version history/snapshots:** 4 reviews, all Arc Studio and Highland: "like github but for screenwriting" [use-025-r006][use-025-r007][use-025-r009][use-029-r010].

Single-review praise:
- Slugline Live Compare replaces opening two drafts side by side [use-033-r007].
- WriterDuet AI voices for table reads [use-023-r009].
- Fade In Navigator scene timing [use-017-r001], production features [use-017-r009] and two-column/AV template [use-017-r003].

## Least useful (disliked, in the way, missing, n reviews)

1. **Customer support (negative):** 20 reviews, concentrated on Final Draft: 11 of 20 across Go, Mac and Trustpilot.
   - Complaints: AI chatbot only, no phone line, slow email, missed deadlines [use-006-r005][use-058-r001][use-058-r002][use-058-r004][use-058-r005][use-058-r006][use-058-r008][use-002-r030].
   - Slugline: no replies [use-038-r003][use-037-r003].
2. **Final Draft Go as a product:** 7 reviews call it a stripped-down text editor or advert for the desktop app.
   - Missing on mobile: Beat Board, Navigator, writing goals and card view [use-005-r004][use-002-r018].
   - Only FDX files open; no import of other formats [use-005-r001][use-002-r044].
3. **SmartType pop-ups on mobile:** they cover the page and could not be disabled. The developer says the toggle exists [use-004-r002]. SmartType was also empty and unusable in 7.5.0 [use-002-r047].
4. **Final Draft 13 Beat Board / Outline → script link:**
   - "Send Outline to Script" re-sends everything and creates duplicates.
   - Beat edits and script edits do not sync in either direction.
   - The reviewer asks for a sync button [use-013-r003]. This is one review but very specific; relevant to task 05.
5. **Feature bloat:** Final Draft called cluttered or "overloaded with features you don't need" [use-018-r002][use-073-r002][use-030-r007]. Scrivener too complex [use-054-r008][use-057-r008]. A Highland user fears the subscription will force bloat [use-029-r008].
6. **Highland's no-Tab markup / plain-text view:** disliked by 2 reviewers, who returned to Final Draft [use-029-r009][use-031-r007]. A Slugline Return-key flow complaint is similar [use-036-r008]. A counterpoint: Slugline chosen over Highland because Highland needs a double Return [use-033-r005].
7. **Index cards in Fade In:** weak or not for card outliners (2012–2014) [use-017-r002][use-018-r002].
8. **Scrivener Dropbox-only sync:** 7 reviews [use-053-r003][use-052-r003][use-051-r009].

## Switching (push/pull, n reviews)

- **Push away from Final Draft (desktop):** 13 reviews.
  - Reasons: price/value [use-073-r004][use-017-r006], crashes [use-013-r005][use-029-r009], clutter or sluggishness [use-018-r002][use-030-r007][use-073-r002], and "standard due to inertia" [use-017-r004][use-002-r015].
  - Destinations: Fade In [use-017-r006][use-019-r002][use-074-r002], Highland [use-030-r007][use-029-r004][use-073-r002], Arc Studio [use-025-r007][use-025-r008][use-025-r009], WriterDuet [use-021-r007] and Beat [use-040-r001][use-040-r005][use-041-r007].
- **Push away from Final Draft Go / FD Mobile:** 12 reviews.
  - FD Mobile, a one-time purchase, was discontinued and replaced by the subscription-only Go [use-006-r010][use-005-r010][use-011-r001][use-002-r028][use-002-r040].
  - Bugs: sign-in [use-006-r002][use-006-r005], paste [use-007-r001] (→ WriterDuet), long-script scroll bug [use-002-r020], SmartType [use-002-r047] and crashes [use-006-r006].
  - Two reviewers tried other apps because FD Go failed: Save the Cat! [use-043-r005] and Arc Studio [use-026-r004].
- **Pull to Final Draft:** 3 reviews: needed for a professional script-editing job [use-015-r001]; back after Highland trials [use-029-r009][use-031-r007]. One Fade In reviewer says to pay for FD (no reason given) [use-020-r001].
- **Fade In pull:** price, stability, developer support and "everything you need and nothing more" [use-018-r002][use-017-r004][use-017-r006][use-074-r002] (mostly 2012–2016 reviews).
- **Away from Highland Pro:** the switch to subscription (2025) [use-030-r002][use-030-r008][use-029-r003][use-029-r006][use-040-r003]. Some go to Beat.
- **Away from Arc Studio / WriterDuet free tiers:** script caps (2 or 3) and browser-only free use [use-025-r010][use-023-r010]. Away from Celtx: paywall [use-060-r003][use-023-r003][use-018-r002].

## Price/licensing (PRICE code: 115 reviews)

- **Final Draft Go (21 reviews):**
  - Subscription on top of a desktop licence; no grandfathering of FD Mobile buyers [use-006-r010][use-005-r010][use-011-r001][use-002-r040].
  - No trial: the free tier is read-only, and the developer confirms no trial is planned [use-009-r002]. Listed as "free" [use-002-r024].
  - Scripts cannot be opened if the subscription lapses [use-002-r022].
- **Final Draft desktop:** ~$200 called too expensive for formatting [use-014-r002][use-073-r004][use-073-r005]; separate purchase needed for iPad [use-016-r002]. One counterview: the price of "a couple video games" [use-013-r006].
- **Subscriptions replacing one-time purchases:**
  - Highland Pro: 9 reviews; one early adopter says $60/yr is too much and would pay at most $25 [use-029-r003].
  - Slugline 2 paid upgrade: 8 reviews (2020) [use-033-r001][use-033-r004].
  - Arc Studio free-tier cuts and PDF watermark: 11 + 5 reviews [use-025-r002][use-026-r005].
  - Story Planner subscription change hit Family Sharing [use-049-r004].
- **One-time price praised:** Beat [use-040-r004], Story Planner [use-046-r003][use-047-r009], Fade In [use-062-r001], Scrivener [use-057-r003].
- **Billing complaints:**
  - Arc Studio charged a second year without consent [use-061-r008] and gated PRO tools behind credits [use-061-r002].
  - Celtx charged after the trial was cancelled [use-060-r001].
- **Licence/activation on new machines (Final Draft desktop, Trustpilot 2025–26):** 3 reviews.
  - The licence will not activate after a Windows upgrade [use-058-r001].
  - The serial number could not be retrieved for a new laptop [use-058-r006].
  - Activation requests went unanswered [use-058-r008].

## Bugs (app, version, symptom, date, workaround, fixed?)

### Final Draft Go (iOS/iPadOS)

86 of 108 reviews report a bug.

| Bug cluster | n | Dates | Versions (RSS only) | Symptom | Workaround / fixed? | IDs |
|---|---|---|---|---|---|---|
| Sign-in/account/subscription not recognised | 26 | 2023-05 → 2026-11 | 7.3.2–7.5.0 | Login loops; password reset fails; forced re-login on rotation or offline (airplane mode); paid subscription not recognised; restore fails. Early cause: email already used on Backstage/Mandy. | Developer replies say fixed in 7.2.4 (2025-01-07) and 7.3.1 (2025-03, after 7.3.0 regression). Recurs through 7.5.0 (Nov 2026), so not fully fixed. | use-005-r002 use-005-r006 use-005-r007 use-009-r003 use-006-r001 use-006-r002 use-008-r007 use-002-r007 use-002-r032 use-002-r046 |
| Desktop-made FDX opens black-on-black / invisible / garbled | 19 | 2026-02 → 2026-09 | 7.3.2–7.4.0 | FD13 files show black pages or only scene headings; formatting lost (lowercase names, sluglines become action). Also hits legacy FD Mobile. | Paste into a new file, or (per a reviewer) install an older desktop FD. No developer fix stated; no reports in 7.5.x sample. Status unknown; corroborate in slice M. | use-006-r007 use-008-r009 use-008-r010 use-002-r001 use-002-r004 use-002-r010 use-002-r014 use-004-r010 use-002-r040 |
| Crash/freeze | 18 | 2023-05 → 2026-12 | 7.3.2–7.5.1 | Crash on selecting text, on touching [brackets], after iOS 18, every few minutes; app minimises with hardware keyboard. | Developer acknowledged the iOS 18 crash (2024-09); 7.3.1 fix (2025). Still reported in 7.5.1 (2026-12-11). | use-007-r002 use-008-r005 use-004-r001 use-002-r021 use-002-r023 use-002-r049 use-005-r008 |
| Selection/cursor/trackpad/keyboard | 14 | 2024-03 → 2026-09 | 7.3.2–7.3.4 | Cursor cannot be placed with mouse/trackpad; lasso selection jitters; on-screen keyboard pops up while reading; no keyboard for Arabic input. | Developer: 7.2.0 (2024-07) fixed trackpad/scroll; Magic Keyboard update. Still reported in 2026. | use-005-r005 use-004-r007 use-002-r012 use-002-r018 use-002-r036 use-002-r038 |
| Scrolling/navigation jumps | 12 | 2024-01 → 2026-09 | 7.3.2–7.3.4 | Scroll snaps back to page 1; jumps on long scripts (~page 43, ~85). | Developer said fixed (2024). Recurs in 2026, and one user got a refund. | use-010-r001 use-004-r003 use-002-r020 use-002-r035 |
| Sync overwrite / data loss | 9 | 2023-12 → 2026-12 | 7.3.2–7.5.1 | Opening on iOS overwrote newer desktop/cloud draft; scripts deleted; iPhone–iPad not syncing. | Desktop autosave backup saved work; "make frequent backups". Unfixed. | use-007-r007 use-002-r012 use-002-r039 use-002-r027 use-004-r009 |
| Copy-paste/import | 8 | 2023-05 → 2026-10 | 7.3.2–7.4.0 | Cannot paste from Notes/other docs; only FDX opens. | Developer: 7.3.1 fix for paste (2025). Still reported in 2026. | use-007-r001 use-005-r001 use-002-r031 use-002-r044 |

Also one-off: Find & Replace broken or off-screen (2023; developer says fixed) [use-008-r001][use-004-r001]; new file hangs [use-007-r006]; Google Drive Shared Drives not visible [use-004-r001]; collaborator strikethroughs not shown [use-004-r004].

### Final Draft desktop (Mac App Store / Trustpilot / MacUpdate)

14 of 24 reviews report a bug.
- **Crashes:** 7 reviews, 2024-03 → 2026-01, including on macOS 14.4 with the Navigator open [use-013-r001][use-013-r004][use-013-r005][use-014-r002][use-016-r001][use-058-r007]. Fails to launch [use-016-r002].
- **Windows FD:** crashes when ScriptNotes run past ~200 words (2024) [use-004-r004].
- **Activation/licence on new or upgraded machines:** 3 reviews (2025–26) [use-058-r001][use-058-r006][use-058-r008].
- **Others:** recurring formatting glitch [use-058-r002]; FD13 "Send Outline to Script" duplicates content [use-013-r003]; scene view cannot print landscape [use-013-r002].

### Fade In (Mac)

5 of 20 reviews report a bug; all old or minor.
- Open/import dialog flickers on OS X 10.9 in the Mac App Store build (2013; developer fixed it fast) [use-017-r005].
- Format-window focus and Tab stalls (2013) [use-019-r001]; title page placement (2012) [use-017-r001]; a crash fixed in 2018 [use-017-r008].
- "Full screen" is not true macOS full screen (2026) [use-017-r009].

### WriterDuet (iOS)

24 of 40 reviews report a bug.
- **Data loss:** script deleted or vanished from the account [use-024-r009][use-022-r010]; autosave/history lost work [use-023-r002].
- **Stale mobile sync:** [use-021-r008]. The developer blames caching and suggests an incognito browser.
- **Cursor jumps pages on tap:** [use-021-r004][use-021-r009] (developer: caching).
- **Sign-in and account:** sign-in hangs [use-023-r001]; reset email never arrives [use-022-r003]; locked out after losing access to the account email [use-021-r003].
- **Freezes after updates:** 2022–23 [use-023-r006][use-023-r007].
- **Bold:** bolding one word bolds the whole line [use-023-r004].
- **Paste:** adds lines or crashes [use-021-r005].

### Arc Studio

11 of 34 reviews report a bug.
- iPhone UI bounces and jumps; text is tiny [use-025-r005].
- Page-break view hides text [use-025-r004].
- Crashes, and support "ghosted" a user who missed a deadline [use-027-r002].
- The free browser tier rejects Safari/iPad [use-026-r003][use-026-r005].
- A 17-hour outage (2025-12) [use-061-r001].

### Highland Pro (2025–26)

11 of 27 reviews report a bug.
- **Data loss:** lost work, notes and Shelf items vanish, chapters wiped [use-029-r005][use-030-r006][use-031-r006].
- **iCloud sync** opens an older version [use-030-r003].
- **Locked out as unpaid** with no Restore button [use-029-r002].
- **Lag** on long scripts [use-029-r002].
- **FDX round-trip** corrupts apostrophes [use-029-r004].
- **Unstable** after a macOS update [use-029-r009].

### Slugline

22 of 47 reviews report a bug.
- **iOS crashes** dominate: 10 reviews from 2018 to 2025, some losing text [use-036-r002][use-036-r005][use-037-r005][use-038-r003]. Crashes on creating a new file [use-036-r007][use-036-r009].
- **Text and outline disappear:** 2025–26 [use-036-r010][use-037-r009].
- **Slugline 1 iOS file corruption** (pre-2020) [use-033-r002].

### Other apps

- **Beat:** 1 bug in 19 reviews (section markers missing from PDF) [use-040-r005].
- **Save the Cat!:** crashes; manual-save-only data loss [use-044-r003]; desktop–iPad sync failures [use-042-r003][use-043-r004].
- **Story Planner:** sync opens an old version or duplicates items [use-048-r001][use-048-r003][use-048-r006].
- **Scrivener:**
  - Sync: 11 reviews of Dropbox sync conflicts or overwrites (2017–2026) [use-053-r003][use-052-r009][use-054-r009].
  - iOS formatting bar crashes after iOS 26 (2025–26) [use-053-r008][use-053-r009][use-053-r010].
  - Screenwriting mode freezes on specific words such as SUPERINTENDENT [use-050-r007].

### Cross-app bug pattern

Mobile ↔ desktop handoff is the shared weak point:
- FD Go: black FDX files and overwrites.
- WriterDuet: stale cache.
- Highland: iCloud opens an old version.
- Scrivener: Dropbox conflicts.
- Slugline: duplicate copies.
- Story Planner: old version opens.

That is 40+ reviews across 7 apps.

## Patterns by user type (only where reviews say so)

- **Self-identified professionals or long-time users (9 reviews coded PRO):** most complaints are about reliability, not features.
  - Three decades of FD upgrades, then a sign-in hassle [use-006-r003].
  - A working FD user unable to work on iPad [use-005-r002].
  - A TV writer losing paragraphs to crashes [use-036-r002].
  - Pros who praise Arc Studio [use-025-r006][use-025-r008] or Beat [use-040-r001].
- **Aspiring, student or budget writers:** these reviews dominate the price complaints about free-tier caps (WriterDuet 3 scripts, Arc Studio 2) [use-025-r010][use-023-r008][use-023-r010], and the beginner praise for auto-formatting [use-024-r007][use-022-r007].
- **iPad-first writers:** a clear segment that wants a full desktop-class iPad app.
  - Final Draft Go: "Forget the beat-board… at least have the script-view work" [use-004-r007].
  - Others: [use-008-r010][use-021-r006][use-041-r005].
- **Mac vs Windows:** too few Windows reviews to compare. Windows-specific: activation after upgrade [use-058-r001] and a ScriptNotes crash [use-004-r004].
- **Film vs TV:** no evidence either way in this sample.

## For tasks 4–6

**Standout / differentiation evidence**
- Final Draft's strongest pull is industry-standard formatting and need for jobs [use-015-r001][use-013-r006]; its weakest points are mobile, support and price [see Least useful].
- Competitor edges users name:
  - Arc Studio: beat sheet linked to script, character-arc timeline, snapshots/branching, Stash [use-025-r006][use-025-r008][use-025-r009].
  - Highland: Shelf, in-app lookup, no-Tab markup [use-032-r001][use-031-r002].
  - Slugline: Live Compare [use-033-r007].
  - Beat: file-over-app Fountain, free on Mac [use-041-r006][use-041-r007].
  - Fade In: price and support [use-017-r006].

**Visual planning (beat board / outline / timeline)**
- FD13 Beat Board ↔ Outline ↔ Script do not stay in sync; "Send Outline to Script" duplicates content. The reviewer wants a two-way sync button (WISH) [use-013-r003].
- Arc Studio is praised because dragging beats moves the script [use-025-r006].
- Save the Cat! "board" on tablet is not a real zoomable board. The reviewer wants pinch-zoom and a tactile board (WISH) [use-043-r002].
- Movable or draggable cards are wanted on mobile:
  - WriterDuet: the developer confirms cards are not movable on mobile [use-021-r006].
  - Beat: cards cannot be moved [use-041-r003].
  - FD Go: no card view [use-002-r018].
  - Slugline: wants to rearrange scenes in the outline [use-037-r001][use-037-r002].
- Timelines:
  - Slugline 2 timeline: "helpful" [use-033-r003] vs "unattractive… not essential" [use-033-r002].
  - Story Planner users want a drag-and-drop visual plot timeline [use-048-r008], a timeline from scene dates and a tension graph [use-047-r001], and compact or timeline card views [use-046-r001].
- Arc Studio's structure view is noted as a reason to prefer it over FD Go [use-026-r004].

**Character-tracking / relationship mentions (feeds the task 06 character-graph verdict)**
- **WISH: character relationships, 3 reviews, all Story Planner:**
  - "display the kind of relationship specific characters share" [use-048-r002].
  - A friends/relatives/enemies list on each profile; uses tags as a workaround [use-047-r007].
  - A family-tree tool [use-048-r007].
- **WISH: which characters were present at in-world events, shown visually:** uses the notes section as a timeline workaround [use-046-r005].
- **Praised:** Arc Studio "character arc timeline… see the journey of your characters across the entire script" [use-025-r009]; Save the Cat! "character creation with relationships works flawlessly" [use-042-r001].
- **Other wishes:** character bios linked to names (Fade In, 2012) [use-017-r001]; custom character fields [use-047-r005][use-046-r004]; props/objects assigned to scenes [use-049-r006].
- **Note:** the relationship wishes come from novel and story planners, not from screenplay-editor reviews. No screenplay-app review asked for a relationship graph.

**Other WISH / WORKAROUND items**
- Cross-device: reliable desktop↔mobile handoff, the top implied need in this slice [use-004-r010][use-006-r010][use-007-r009][use-002-r044]; offline mode [use-024-r004][use-021-r002]; more sync backends (Google Drive, iCloud for Scrivener) [use-040-r002][use-052-r007].
- WORKAROUND: GitHub used to sync scripts [use-040-r010]; PDFs plus page-numbered notes in another app instead of FD Go [use-002-r001]; frequent manual backups [use-002-r012]; plan in Story Planner or Scrivener, then write in Final Draft [use-046-r009][use-056-r005].
- Notes attached to a paragraph or section; a visual diagram linking episodes in a series; separate logline and synopsis fields [use-040-r006].
- A visible formatting bar above the keyboard [use-002-r037]; page view on iOS [use-025-r008]; hyperlinks in scripts [use-002-r028]; onboarding tutorial [use-002-r003]; two-column/AV and stage-play templates [use-017-r003][use-074-r004].

## Gaps

- **Apple RSS:** only 1 of up to 10 pages for FD Go could be read before the feed went empty. The other ~450 recent FD Go reviews, and every RSS page for other apps, were not read [use-003]. Retrying from another session or network may work.
- **Versions:** App Store web pages carry no version. Versions are known only for the 49 RSS reviews (FD Go 7.3.2–7.5.1) and the MacUpdate reviews.
- **Thin coverage:** Final Draft 13 Mac (11 reviews) and Fade In Mac (15, mostly 2012–2016) have few App Store reviews. No Celtx iOS app exists to review. Capterra, G2, GetApp and Software Advice are blocked. Product Hunt and AlternativeTo have no reviews.
- **Fixes not checked against T1:** "fixed" in the tables comes from developer replies in the App Store, not release notes. Check them in slice M (FD Go 7.2.0, 7.2.4, 7.3.1 notes; black-screen FDX fix).

## Suspicious content

None found. No review or page text addressed an AI or agent.
