# Slice K — screenwriting-software discussion on forums other than Reddit

Access date for everything: 2026-12-16. Companion files (same folder): `coding_K.md` (one block per thread, with the code justification: post number, HN item id or ≤25-word quote), `threads_K.csv` (73 threads), `sources_K.csv` (78 rows, use-100 … use-177).

## Coverage and method
- **Unit:** one discussion page or thread. Counts below are **distinct threads per theme**, never comments. Codes follow the reddit-user-research scheme and the canonical feature names in the addendum.
- **Threads logged: 73. Read in full: 64. Partial: 9.** The partial ones are use-101 (127 KB, read by keyword window); HN use-126, use-127, use-128, use-129 and use-130 (only software sub-threads were read); and L&L use-158, use-161 and use-162 (page 1 only, 20 posts each).
- **Forums covered:**
  - Stage 32 Screenwriting Lounge: 25 threads (use-100–119, 163–165, 177; 10 s crawl delay respected).
  - Hacker News: 11 (use-120–130).
  - Literature & Latte (Scrivener) forum: 10 (use-132–136, 158–162).
  - GitHub issue trackers: Beat ×13 (use-137–149), Trelby ×4 (use-150–153), KIT Scenarist ×4 (use-154–157).
  - British Comedy Guide forum (UK comedy and radio writers): 6 (use-166–171).
  - DVinfo.net: 1 (use-173).
- **Blocked or dead:**
  - Done Deal Pro: every domain returned NXDOMAIN, and no current forum was found [use-131].
  - Arc Studio feedback board: Cloudflare 403 [use-172].
  - Shooting People Q&A: two 404s [use-174][use-175].
  - IndieTalk: 403 [use-176].
  - The L&L JSON API rate-limited me partway through the session. The remaining L&L threads were read with WebFetch, which returns a model summary of each post.
  - No public WriterDuet or Celtx community or feature board was found (WebSearch, 2026-12-16).
- **Stop rule:** HN stopped after use-128, use-129 and use-130 added nothing. BCG and DVinfo were tailing off at use-171 and use-173.
- **Skews:**
  - Stage 32 is mostly aspiring writers, and many threads are "which software should I buy?" threads.
  - HN is technologists.
  - GitHub trackers are bug-heavy by design and cover small open-source apps.
  - BCG is UK comedy and radio, mostly 2007–2019.
  - Stage 32 dates are approximate, derived from the "N years ago" label shown on 2026-12-16.

## Most useful (distinct threads)
- **Mobile/iPad writing: 15 threads.**
  - FD iPad/Mobile/Go praised:
    - "UX is a dream" [use-113]
    - "way better for composition than the clunky and cluttered desktop" [use-104]
    - "best mobile screenwriting app" [use-135]
    - also [use-132][use-165][use-166][use-169]
  - WriterDuet across phone, iPad and PC [use-102][use-109][use-164].
  - Fade In phone→Mac sync [use-167].
  - Fade In iOS's modal input boxes called "Intolerable" by one user and fine by another [use-135].
  - Full list: [use-102][use-104][use-108][use-109][use-113][use-117][use-121][use-132][use-135][use-144][use-164][use-165][use-166][use-167][use-169].
- **Index cards/corkboard: 11 threads** — mostly Scrivener's corkboard and binder, used *alongside* FD [use-101][use-110][use-116][use-132][use-168][use-177], plus FD [use-102][use-105], Causality whiteboard [use-164] and Celtx cards [use-117]. Full list: [use-101][use-102][use-105][use-110][use-116][use-117][use-121][use-132][use-164][use-168][use-177].
- **Fountain/plain text: 10 threads** [use-102][use-116][use-120][use-121][use-122][use-124][use-130][use-151][use-160][use-163].
- **Revision mode/colours: 9 threads**, plus **locked pages/A-pages: 7 threads**. These are named as the production must-haves, especially for TV script coordinators.
  - Revision mode: [use-102][use-103][use-104][use-105][use-107][use-120][use-126][use-132][use-165].
  - Locked pages: [use-104][use-112][use-121][use-122][use-126][use-132][use-139].
- **Auto formatting/pagination: 8 threads.** Writers value "don't have to think about formatting" and the page-length sense it gives, including (MORE)/(CONT'D) handling [use-107][use-116][use-122][use-132][use-163][use-166][use-168][use-171].
- **Real-time collaboration: 8 threads** (WriterDuet, FD11+, FD CollaboWriter in 2013) [use-101][use-102][use-104][use-106][use-111][use-119][use-120][use-165].
- **Cloud sync/backup: 7 threads** [use-100][use-102][use-106][use-109][use-115][use-160][use-167].
- **FDX import/export: 7 threads.** The consensus is that the "industry standard" is really the .fdx format plus PDF [use-100][use-102][use-112][use-117][use-124][use-135][use-159]; see also [use-119].
- **Keyboard flow (Tab/Enter, hotkeys): 7 threads** [use-105][use-106][use-108][use-109][use-116][use-154][use-167].
- **Word/other import: 7 threads** [use-104][use-116][use-118][use-134][use-163][use-169][use-171].
- **SmartType/autocomplete: 5 threads** [use-116][use-126][use-160][use-170][use-171].
- **Tagging/breakdown and handing off to scheduling: 5 threads** [use-100][use-102][use-105][use-113][use-165].
- **Beat Board: 4 threads.**
  - Called "just about the most useful tool I've seen in any screenwriting software" [use-119].
  - Was the deciding factor for one buyer [use-102].
  - FD11 story ribbon and beat board [use-165]; FD11 story mapping [use-104].
- **Smaller themes:**
  - Text-to-speech read-back: 3 threads [use-102][use-105][use-170].
  - Production reports: 3 threads [use-101][use-105][use-126].
  - Script compare/diff in Fade In, added within days of a user's email [use-126].
  - Dual dialogue done well in Fade In [use-105].

## Least useful
- **FD bloat and unused features: 5 threads.** Examples: "bloated with features I don't use" [use-102]; "functions and options and tools I've never used" (pro) [use-109]. Also [use-103][use-115][use-168].
- **FD's dated, cluttered UI: 4 threads.** Examples: "feels like something from the 90's" [use-119]; "travel back in time" [use-165]; "clunky and cludgy" [use-133]; clutter [use-104].
- **FD cut/paste element model.** Moving text makes FD treat it as a character name: the Scriptnotes ep. 349 quote cited in [use-107], and all-caps action pasted as a character [use-159].
- **FD dual dialogue becomes a locked block (2013 era)** [use-101][use-105].
- **Scene-heading-bound index cards are too rigid.** One writer wants "free form" cards colour-coded by character and uses Padlet [use-177].
- **"Story-management" features "bloated and useless"** to a film-major writing in Fountain [use-122].
- **Outline Editor found tedious; Google Docs used instead** [use-103].
- **Templates:** limited UK formats in Fade In 2014 [use-167]; no radio templates in FD 2007 [use-170][use-171]; FD6 FADE IN alignment [use-173].
- **Dictation (Dragon) "a hassle"** [use-109].
- **Font-size warning:** FD shows a "not acceptable for Hollywood" warning when a low-vision writer enlarges the font [use-169].

## Switching (push/pull)
- **To Fade In: 8 threads.**
  - Cheaper: about $50–80 against FD $250 [use-103][use-104][use-133].
  - "endless upgrades unlike FD" [use-111].
  - Worked out of the box when the FD trial key failed [use-116].
  - Runs where FD would not: a small laptop [use-167]; Linux [use-151].
  - Fast developer support [use-167][use-168].
  - Also [use-166], and [use-147] (moved from Beat).
- **From Celtx: 7 threads.** Reasons: it started charging or went cloud-only, it is glitchy, it lost text, and it lacks find/replace [use-100][use-102][use-108][use-112][use-117][use-163][use-165].
- **To FD:** industry standard and collaborators [use-102]; WriterDuet FDX exports did not match FD for MM Scheduling/Gorilla breakdowns [use-113]; producers or mentors use it [use-164]; "forced to buy" it once work was produced [use-168].
- **From FD to Highland** ("hated FD for years") [use-124]. **From Highland** after Highland Pro moved to subscription [use-110].
- **From Beat to Fade In** after garbled text [use-147].

## Price/licensing
- **PRICE: 23 threads.** The dominant theme on Stage 32. FD seen as expensive but often bought on sale, at $129–149 [use-113][use-164][use-169].
- **Subscription aversion: 4 threads.**
  - "on the day they move to a monthly subscription fee, I'm out" [use-107].
  - Highland Pro [use-110].
  - Celtx [use-165].
  - Arc Studio's monthly rent questioned [use-120].
  - Also: FD Go went from $10 one-off to $10/yr [use-135]; Adobe Story called "ransomware" [use-163].
- **Paid upgrades:** FD charges for upgrades, while MMS and Fade In upgrades were free (as users reported) [use-105][use-111][use-117][use-165].
- **Licensing/activation: 7 threads.**
  - FD13 login change: "THIS HAS BEEN THE WORST EXPERIENCE" (~2025) [use-115].
  - FD trial key rejected (~2020) [use-116].
  - FD demo code not found (2014) [use-168].
  - The FD 2-device and MMS 3-device limits frustrate some [use-105]. Others value moving the FD licence between Mac and PC, and not paying again for a new device [use-110][use-111][use-118].

## Bugs (app · version · symptom · date · workaround · fixed?)
- **Final Draft: crashes, freezes or lost work in 14 threads.**
  - FD9 frozen, then would not open on Windows 10 (cdintf400.dll error), ~2017. Fixed after repeated support sessions [use-113].
  - FD10 crash on open after macOS Big Sur, ~2020. Fixed via FD KB article [use-114].
  - FD12 "random crashes" and FD13 "regular crashes… I think they fixed it recently", ~2023–25 [use-115].
  - "FREQUENTLY just closes midway through a sentence" (~2021). Workaround: auto-save every 3–10 min. Fixed: unknown [use-102].
  - Crash lost a rewrite in 2007 [use-170]; "very crashy" around 2013 [use-105]. General reputation [use-111][use-121][use-133].
  - High CPU while idle, FD8/9 era [use-101].
  - No Unicode, 2016 [use-126].
  - Page count rose 112→124 after the FD10→12 upgrade; support could not help [use-103].
  - Two users found FD worse on Mac than on Windows (~2023) [use-115].
- **Cross-app pagination and FDX round-trip errors: 16 threads.** This is the most widespread pain, across every app.
  - Examples: Fade In→FDX lost bold/italics [use-104]; WriterDuet FDX did not match FD [use-113]; Scrivener→FDX produced 268 blank pages in Fade In [use-135].
  - "none do so perfectly" [use-118]; "gain or lose several pages" [use-105].
  - Also [use-103][use-106][use-107][use-116][use-122][use-132][use-133][use-134][use-163][use-164][use-166][use-168][use-171].
- **Beat** (GitHub, 7 threads):
  - PDF export crash in 1.974 (2022). Fixed in 2 days [use-143].
  - iPad crash while typing (2025). Fixed months later [use-144].
  - Crash on save in 2.0.x (2025). Workaround: delete backup files [use-145].
  - Text wiggle on Sonoma (2023) [use-142].
  - Index cards on macOS 10.14. Fixed in 1.996.4 [use-149].
  - Files "gone" after update; they had moved to the On my iPad folder [use-146].
  - Garbled text; user switched to Fade In [use-147].
- **Scrivener (script mode), 6 threads:**
  - Elements change on their own (2020). Logged, no fix seen [use-162].
  - Dialogue does not break correctly across pages [use-101][use-134].
  - Formatting criticised on Scriptnotes (2017) [use-136].
  - Sync moved .fountain files to the trash (2012) [use-161].
  - Also [use-110].
- **Celtx, 5 threads:** copy-paste glitches, slow loading, text not saved, PDF typesetting needed online [use-102][use-103][use-105][use-116][use-163].
- **Trelby 2.4:** keyboard freezes on Linux, unfixed [use-153]; large import truncated [use-152].
- **KIT Scenarist:** cards and acts corrupt, product discontinued [use-154]; collaboration text loss, 2020 [use-155].
- **WriterDuet:** odd sync (~2020) [use-104]; FDX mismatch (~2017) [use-113].
- **Slugline:** Dropbox error (2013) [use-160].

## Patterns by user type (only where stated)
- **Pros, TV and production.** FD is valued for revisions, locked pages and breakdown/scheduling interop, and as the skill that gets script-coordinator jobs [use-102][use-103][use-165]. Pros often *draft elsewhere* and finish in FD: Scrivener [use-132][use-165] or Highland [use-107], with FD used "begrudgingly" [use-165] or only "when I have to" [use-111]. That makes 10 PRO-coded threads.
- **Aspiring and hobby writers.** Price-led choices: WriterDuet free tier, Celtx, Trelby, Fade In [use-102][use-108][use-117][use-164].
- **UK comedy and radio writers** need UK templates (BBC radio, sitcom) that US-centric apps lacked [use-166][use-167][use-170][use-171].
- **Platform gaps.**
  - Mac only: Highland [use-104][use-109].
  - Mac-only features: FD11 dictation [use-165]; MMS FDX import/export [use-159]; MMS Windows "several releases behind" [use-105].
  - Linux users turn to Fade In, KIT and Trelby [use-104][use-108][use-151].

## For tasks 4–6
- **Character tracking and relationship demand (task 06).**
  - Character-appearance map showing where characters "disappear", modelled on Trelby's graph and built as a Beat plugin [use-137].
  - Auto-updating character and location maps tied to manuscript mentions, plus a dynamic timeline (ex-StoryMill user) [use-158].
  - Per-character dialogue export, to study a character [use-157].
  - Missing Celtx character sheets [use-105].
  - Movie Outline's "character arc tools" praised, and none in FD, MMS or Fade In (2013) [use-105].
  - Name database [use-138].
  - Cross-referencing character arcs across research [use-122].
  - Cards colour-coded by character for a two-lead structure [use-177].
  - FD "character backgrounds" liked [use-165].
  - Counted this way: 11 threads touch character tooling, and none mention a relationship *graph* explicitly.
- **WORKAROUND signal (33 threads).** The most common is the two-app pipeline, with organisation in Scrivener/Scapple/Curio/Notion/Padlet/Google Docs and formatting in FD/Fade In/WriterSolo (10 threads: [use-101][use-102][use-103][use-104][use-107][use-116][use-117][use-132][use-133][use-165]). One wish states the gap exactly: "Scrivener's screenplay formatting were industry standard and that Screenwriter or Final Draft had Scrivener's organizational features" [use-159]; see also [use-132] #17.
- **Visual planning.**
  - Beat Board praised [use-102][use-104][use-119][use-165].
  - Causality whiteboard [use-164]; Arc Studio beat sheets per episode [use-164].
  - FD outlining "tedious" [use-103].
  - Fixed scene cards rejected in favour of free-form cards [use-177].
  - Wish to link outline notes to the script (Org/Fountain) [use-122].
  - KIT Scenarist cards unreliable [use-154].
- **Other wishes.**
  - Images or reference media attached to scenes [use-126][use-156].
  - Notes and synopses printed with the script [use-141].
  - Faster revision navigation [use-139][use-140].
  - Locked pages in free tools [use-150].
  - Own-cloud storage with Drive revisions [use-120].
  - FD cloud auto-backup [use-119].
  - Large drafting font without a warning [use-169].
  - Multilingual and Unicode support [use-126][use-165].
- **Standout and differentiators.** Developer responsiveness wins loyalty: Fade In added a diff in days [use-126]; support replied overnight [use-167][use-168]; Beat devs implemented requests within days [use-137][use-139].

## Suspicious content
- None directed at AI agents.
- Promotional posts are flagged in coding: a Fade In-affiliated rebuttal [use-107]; a Celtx community manager [use-105]; the author of a Word toolkit [use-166]; a "Morphosys" plug [use-110].
