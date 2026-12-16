# Task 03 — Slice M: official (T1) record of bugs, known issues and fixes

Accessed 2026-12-16. T1 only (vendor KB, vendor release notes / change logs, vendor App Store text). Source IDs use-280 to use-349 (see `sources_M.csv`).

**Purpose.** Lets community bug reports (slices from Reddit/forums/app stores) be marked **fixed / unfixed / unknown** against what each vendor officially acknowledges.

**Status labels used below**
- **FIXED (vNN)** — vendor states the fix and the version.
- **FIXED (unversioned)** — vendor says it was fixed/updated but gives no version.
- **OPEN / known** — vendor calls it a known issue, defect or "will be fixed in a future update"; no fix version stated as of 2026-12-16.
- **WORKAROUND only** — vendor gives a workaround and does not frame it as a product defect, or attributes it to the OS/third party.
- **NOT A BUG (per vendor)** — vendor frames it as user error, design, or an unsupported configuration.

**Method notes**
- Final Draft KB HTML (kb.finaldraft.com/hc/...) is 403 to WebFetch; read here in the built-in browser through the same host's public Zendesk Help Center JSON API (section article lists include full article bodies). Each KB item below gives the article ID; the human-readable page is `https://kb.finaldraft.com/hc/en-us/articles/<ID>`. "ed." = the article's `edited_at` date from the API; "cr." = created date. KB articles carry no app version unless the text says so.
- Final Draft release-notes pages (update.finaldraft.com) are **undated**; dates come from the Mac App Store version history recorded by slice B (fd-138) and repeated here only where needed. App Store dates for 2026 builds show no year (year inferred).
- Fade In: the change logs were read from the local copies saved by slice G today (`research/raw/fi/version_notes.html`, `changelog_old.txt`) and the KB from `research/raw/fi/kb/kb_<n>.html`. Dates are as printed in the change log.

---

## 1. Final Draft

### 1.0 What Final Draft's release notes do and do not say (headline finding)
- **FD13 release notes itemise almost no fixes.** There are 19 builds (13.0.0–13.5.1). 16 include an undescribed "Minor bug fixes" line, and 7 (13.0.3, 13.2.3, 13.3.1, 13.3.2, 13.3.4, 13.4.0, 13.5.1) contain nothing beyond "Minor bug fixes" or "Improved stability and performance". The only named fixes or stability items are: 13.2.1 "Mac: Fix for sign-out issue caused by macOS Sequoia"; 13.2.4 "Track Changes - Optimizations for large files"; 13.2.5 "Find > Replace All - Optimizations" and "Improved Stability for Large Undo Stacks"; 13.3.1 and 13.3.2 "Improved stability and performance"; 13.5.0 JAWS spellcheck-tab tab-order fix (Windows). Release-notes pages carry no dates. [use-306]
- **FD12 (12.0.0–12.0.11)**: no fix is described; every point release ends "Minor Bug Fixes". OS items: 12.0.5 native Intel + Apple Silicon (Mac); 12.0.9 "Support for macOS Sonoma"; 12.0.1 "Optimization to improve performance on Mac and Windows"; 12.0.4 "Enhanced application security". [use-307]
- **FD11 (11.0.0–11.1.7)**: 11.1.4 "Improved Collaboration", "Improved Export as RTF", Big Sur support, "Other Bug Fixes"; 11.1.5 Windows 11 + Monterey support, "Application stability support"; 11.1.6 "Fix Synonyms"; 11.1.7 Sonoma support; 11.1.0–11.1.3 "Bug Fixes". [use-308]
- **FD10 (10.0.6–10.0.9)**: 10.0.6 "Scrolling fixes"; 10.0.7 Mac 64-bit; 10.0.8 Mojave support; 10.0.9 "Defect fixes". [use-309]
- **Mac App Store**: current Final Draft 13 build 13.5.1, released 2026-11-16, notes "Minor bug fixes" [use-310]. Final Draft Go 7.5.1 released 2026-12-07 ("New Home Screen", "Improved Create Script Sheet") [use-310][use-311].
- **Implication for coding community bugs:** for FD13 a community bug can almost never be matched to a stated fix in release notes. Use the KB (below) instead, and treat anything not in the KB as **unknown**.

### 1.1 Crash / launch / quit
- **"Final Draft Quit Unexpectedly" on quit (FD13, macOS Ventura and later)** — KB calls it "a known issue with multiple programs on MacOS Ventura and later" that "requires a fix from Apple"; says files are not affected; workaround: File > Close all scripts before quitting. **OPEN / attributed to Apple.** KB art. 35786544294676, ed. 2025-03-18. [use-281]
- **FD13 won't launch on Windows after Check for Updates** — "known issue" when using a very high-DPI monitor with display scaling of 250% or more. Workaround: uninstall, delete HKCU\SOFTWARE\Final Draft registry key, reinstall from the website. No fix version. **OPEN / known.** KB art. 45753888917780, ed. 2026-01-28. [use-281]
- **Windows: nothing happens when launching FD** — causes listed: another FD version already open (only one version can run at a time), admin rights, default printer; fix "Setting a new Default Printer". **WORKAROUND only.** KB art. 15575174163860, ed. 2025-08-18. [use-281]
- **Mac: double-clicking the app does nothing** — usually already open but hidden; Cmd+Tab. **NOT A BUG (per vendor).** KB art. 15575130760468. [use-281]
- **Mac App Store build: "Final Draft is damaged and can't be opened"** — Apple receipt-verification issue, "not an issue with Final Draft"; re-download and restart. **WORKAROUND only.** KB art. 15575155898260, ed. 2023-06-13. [use-281]
- **Windows: "edgegdi.dll was not found" on launch** — vendor says linked to EDGECAM Milling, not FD; workaround (copy a DLL). KB art. 15573730855060. [use-281]
- **Windows: "There was a problem sending the command to the program" on double-click** — delete the ddeexec registry key. **WORKAROUND only.** KB art. 15575229565076. [use-281]
- **Crash → vendor asks for a ticket**: the backup-folder article says if you are using backups "because you had a crash, please open a support ticket so we can determine the cause". No public crash list exists. KB art. 15575150988180, ed. 2023-12-10. [use-282]
- **FD Go (iOS): opening a script shows a black screen** — fix is to update the app from the App Store; no version given. **FIXED (unversioned), per KB ed. 2026-05-21.** KB art. 49497551619348. [use-289]
- **Search for "crash" returns 7 KB articles, none a crash known-issue page** (reinstall after computer crash; backups; activation reset; and a joke article). [use-293]

### 1.2 File corruption / data loss / save errors
- **Corrupt or unopenable scripts** — official procedure: open the timestamped copy in the Backup folder (made on every save/autosave), then "rebuild" via export to plain text and re-import; Word-based recovery if no backup. Vendor gives no cause and no fix. **WORKAROUND only.** KB arts. 15575253542164 (ed. 2023-10-06), 15575131452692 (ed. 2023-11-17). [use-282]
- **"File is not compatible with this version"** — either not an FD file or "the file has become damaged"; use the backup copy. KB art. 15575058172820, ed. 2025-03-04. [use-281]
- **"Final Draft cannot open files in the Final Draft File format"** — third-party apps (Elite Prompter, Previs Pro, ScriptE, Scripts Pro, Scriptigo, Scriptly, Shot Lister, Table Read Writer Solo) take over the .fdx association; only known solution is to uninstall that app. **OPEN / third-party.** KB art. 15573714879124, ed. 2024-12-05. [use-281]
- **Mac save errors**: invalid file name (slashes in name or folder path) [KB art. 15575374232852]; "could not be saved. You don't have permission" (OS location restriction) [15573718959764]; Save As with same name "read-only" is a deliberate safeguard [15574993099668]. All **NOT A BUG (per vendor)**. [use-281]
- **USB-drive files won't open** — extension stripped; rename to .fdx. KB art. 15575256291348. [use-282]
- **Older files open with new text highlighted in blue (FD12/FD13)** — "This is a known problem when opening older files in FD12 or FD13"; workaround: re-apply the template or clear highlight in Element Settings; Windows users told to contact support. **OPEN / known.** KB art. 31359514849044, ed. 2024-10-18. [use-281]
- **FD10 opening FD11–13 files shows question marks and empty beats** — FD10 lacks Unicode/graphics. **By design.** KB art. 15575249612052. [use-281]
- **FD Mobile (iOS) + Google Drive: file >3 MB spins endlessly / may never sync** — "known issue with script files over 3 megabytes"; recover from the app's Backups; keep scripts under 3 MB (shrink images). **OPEN / known.** KB art. 15573726635028, ed. 2023-06-13. [use-281]
- **FD Go/Mobile (iPad): copy-paste between scripts loses ScriptNotes markers** — "This is a known issue"; use desktop. **OPEN / known.** KB art. 15575035312276, ed. 2023-05-19; found via KB search "known issue" (95 loose full-text hits) [use-292]. [use-295]
- **FD Go/Mobile + Dropbox "(conflicted copy)" files and scripts not syncing between devices** — vendor explains it as Dropbox behaviour; protocol is "close on device A before opening on device B". **WORKAROUND only.** KB arts. 15574908181012, 15573919186452 (ed. 2023-10-06) [use-289]; 15574982911764 [use-299].
- **FD Go keeps last 100 saves as backups** (recovery path). KB art. 15573909810708. [use-289]
- **Uninstalling FD Mobile/Go deletes the Final Draft folder in the Files app** (data-loss risk flagged by vendor). KB art. 36169340858900, ed. 2025-03-31. [use-282]
- **Final Draft Cloud: files permanently deleted 30 days after a subscription lapses.** KB art. 44986287109780, ed. 2026-02-24. [use-286]

### 1.3 Activation / licence / sign-in
- **FD13 sign-out issue caused by macOS Sequoia** — **FIXED (13.2.1; Mac App Store date 2024-11-21 per fd-138).** [use-306]
- **FD13 keeps asking to sign in on every launch** — sign out, restart twice, sign in. **WORKAROUND only** (no fix stated). KB art. 30669102326036, ed. 2024-09-24. [use-281]
- **FD13 sign-in page loads forever** — "licensing service not fully connecting to our server"; workaround: sign in at licensing.finaldraft.com in the default browser first. **WORKAROUND only.** KB art. 35011026981908, ed. 2025-02-21. [use-281]
- **FD13 Mac blank white sign-in screen** — macOS below 12 (unsupported). **NOT A BUG (per vendor).** KB art. 34302742897940. [use-281]
- **"LICENSE NOT AVAILABLE, PLEASE CHECK WITH YOUR ADMIN"** — email has no FD13 licence (e.g. owns an older version). **NOT A BUG.** KB art. 35535286182420. [use-281]
- **Reader Mode / can't type** — not signed in (FD13) or not activated (FD10–12). KB art. 15575146502804, ed. 2025-03-10. [use-281]
- **"Your copy has been tampered with"** — deactivate/sign out then re-activate/sign in. KB art. 15573712743700, ed. 2025-02-14. [use-283]
- **FD10–12 Customer-Number activation errors (FlexNet/Flexera)**: "Activation server failed … Error code was: 0" (Mac and Windows; delete FLEXnet files) [KB arts. 15575135575956, 15575077573524]; "Flexera Failed to Initialize" (Windows; reinstall as administrator; ed. 2026-06-08) [15574088935828]; "could not contact the activation server" (causes "external to Final Draft") [15575146322964]; error 50040 (ARM Windows cannot activate FD12 and earlier) [15574034137236]; "Out of activations" (2 activations per Customer Number; self-service reset for FD11/12 only; ed. 2026-08-14) [28991324279444][15575376161556]. **WORKAROUND only.** [use-285]
- **Why FD13 dropped Customer Numbers** — vendor says authentication "causes the most confusion and stress for writers", so FD13 moved to email/password. KB art. 21918168926612, ed. 2023-12-15. [use-284]
- **Site licence: invite accepted but user can't sign in** — "On rare occasions"; contact licensing@. **OPEN / unexplained.** KB art. 37433975178004, ed. 2025-05-13. [use-290]
- **FD Go**: can't log in with backstage.com / mandy.com / starnow.com email addresses; prompted to subscribe after paying (Restore Purchase / re-subscribe, ask Apple for refund if double-charged) [KB arts. 16381947579668 ed. 2025-02-19, 29385026213140]; after 7.3.0 users must sign in with the FD13/web-store account [35660867978516]; stuck on profile page after password reset [35786129121812]. **WORKAROUND only.** [use-289]
- **End-of-support facts (affect "activation broken" reports)**: FD10 tech support ended 2025-02-01 and activation ended 2025-06-30; FD9 and older cannot be activated. KB art. 28991324279444 and others. [use-285][use-282]

### 1.4 Collaboration / sync / cloud
- **Collaboration session greys out Beat Board, index cards, Scene View, Speed/Normal view** — collaboration "doesn't support" those views; Beat Board in collaboration only in FD13 (not FD11). **By design (limitation).** KB art. 15573731285652, ed. 2024-06-18. [use-281]
- **FD11 11.1.4 "Improved Collaboration"** — **FIXED/improved (11.1.4), undated, no detail.** [use-308]
- **Final Draft Writer (Cloud) cannot open FDX files using Track Changes, Revisions, Alt Dialogue, Omitted Scenes, Locked Pages, Tags or images** — error "Unsupported FDX"; vendor says production features "will be added soon". **OPEN (feature gap), ed. 2026-02-04.** KB art. 45143952909972. [use-288]
- **Final Draft Writer cannot open FDX last saved in FD12 or older** — re-save in FD13 first. KB art. 45802394750740, ed. 2026-01-29. [use-288]
- **Cloud Snapshot errors** ("Couldn't save your latest changes. No Snapshot was created.", "Another save is in progress", "Couldn't create Snapshot") — retry/check connection. **WORKAROUND only**, ed. 2026-11-10. KB art. 54908999835412. [use-288]
- **Cloud PDF export always includes the title page**; omitting it "will be coming … in a future update". **OPEN.** KB art. 44414059048724, ed. 2026-02-04. [use-288]
- **Vault: no in-place duplicate**; "will be allowed in a future update". **OPEN.** KB art. 44412750510612, ed. 2026-02-24. [use-287]
- **Cloud browser support**: tested on Chrome, Edge, Safari, Firefox; others not confirmed. KB art. 44708425894548. [use-286]

### 1.5 PDF / print
- **Mac: Save as PDF does nothing** (FD11–13) — reset preferences via `defaults delete com.finaldraft.finaldraft.v13`. Two KB articles (ed. 2025-03-14 and 2026-09-21) — recurrence suggests it is still reported in 2026. **WORKAROUND only.** KB arts. 35662144063380, 53783856596244. [use-281]
- **PDF/print pages in reverse order** — OS print setting "Back to Front" is checked. **NOT A BUG.** KB art. 31091729792148. [use-281]
- **Windows FD12/FD13: PDF much larger than the FDX when the script contains emojis/images** — vendor calls it "a defect with Windows' handling of emojis" and says it is "investigating an update in the future". **OPEN.** KB art. 40275638015508, ed. 2025-08-14. [use-301]
- **Windows Index Card view: Print Preview shows a blank page with red lines** — "This problem was fixed in Final Draft 13." **FIXED (FD13).** KB art. 15575034745108, ed. 2023-12-21. [use-281]
- **FD10 (Windows): "printer is not activated"** (Amyuni PDF converter denied access) — run as administrator. KB art. 15575061667988. **Legacy.** [use-281]
- **FD10/9 Windows: PDF left margin too small** — run as administrator. KB art. 15574929483924, ed. 2025-01-28. **Legacy.** [use-300]
- **Printing a page range that ends beyond the last page silently does nothing** — vendor documents the behaviour; no fix stated. KB art. 15575171922324. [use-298]
- **Why won't my script print?** — generic printer troubleshooting (test with Notepad/TextEdit). KB art. 15575314261396. [use-297]
- **Windows 10 after end of support (2025-10-14)**: FD12, FD13 and Cloud "still run" but problems from Windows itself (printing, PDF export, display, drivers) may have no fix; support is best-effort. KB art. 52179791822356, ed. 2026-08-05. [use-302]

### 1.6 Pagination / formatting / display
- **Margin ruler shows wrong measurements at zoom levels other than 100%** — "This is a known issue, and will be fixed in a future update"; print not affected. **OPEN / known (ed. 2025-08-06).** KB art. 40027228713108. [use-281]
- **Courier Prime: tops of some letters not displayed at page tops** — vendor calls it a display-only issue and disputes the font maker's view of who causes it; vendor advises against third-party fonts because page count changes. **OPEN / disputed.** KB art. 15575129777172, ed. 2023-06-13. [use-291]
- **FD Mobile (iPad): SmartType reverts a new multi-location scene heading to an older one** with the same first location — "This is a defect in the SmartType function"; iPhone unaffected. **OPEN / known (2023).** KB art. 15574828104340. [use-296]
- **FD Mobile on iPad Pro: "a few cosmetic defects we are in the process of correcting"** (revision marks too close to page centre). **OPEN (2023).** KB art. 15575065292052. [use-303]
- **Characters missing from Navigator/reports** — script needs at least one Scene Heading. **By design.** KB art. 40195859659028, ed. 2025-08-12. [use-281]
- **Character report lists non-speaking characters not in the scene** — manual non-speaking entries must be removed manually (FD11; FD12/13 via Character Navigator). **By design.** KB arts. 15573834057876, 15573790295828. [use-281]
- **Report edits don't flow to script / SmartType lists don't transfer on paste** — rebuild SmartType. **By design.** KB arts. 15575253491092, 15575130213524. [use-281]
- **CONT'D keeps coming back** — Automatic Character Continueds setting. **By design.** KB art. 15574993503124. [use-281]
- **FD13 autocorrects "i" to "I"** — FD13 autocorrect list; remove the entry. **By design.** KB art. 36217546352916, ed. 2025-04-02. [use-281]
- **FD11 Mac: script opens in the wrong font** — reinstall the bundled Courier Final Draft fonts. KB art. 15573719986580. [use-305]

### 1.7 Import / export
- **Imported Word/other-program scripts mis-formatted** (scene headings as action etc.) — reformat tools. **WORKAROUND only.** KB art. 15575256626964, ed. 2023-12-09. [use-304]
- **Windows FD doesn't list old .fdr scripts** — change "Files of type". KB art. 15575066956052. [use-281]
- **FD Go/Mobile (iPad): emailed script opens as one paragraph or code** — use "Copy to FD Go". KB art. 15574909617428. [use-289]
- **11.1.4 "Improved Export as RTF"** — FIXED/improved (FD11.1.4), no detail. [use-308]
- KB import/export limits (no direct Fountain import; PDF import text-based only, FD12/13) were recorded by slice B (fd-119); not repeated here.

### 1.8 Performance
- **Track Changes slow on large files** — "Optimizations for large files" **(13.2.4; 2025-06-11 per fd-138).** [use-306]
- **Replace All slow; instability with large undo stacks** — optimised/stabilised **(13.2.5; 2025-08-07 per fd-138).** [use-306]
- 13.3.1 / 13.3.2 "Improved stability and performance" (no detail; App Store "Apr 23"/"Jul 1", year inferred 2026, per fd-138). [use-306]
- 12.0.1 "Optimization to improve performance on Mac and Windows". [use-307]
- KB "Writing" section advises keeping features around 140 pages for performance (recorded by slice B, fd-123).

### 1.9 OS-update breakage
- **macOS Sonoma: FD10/11/12 show no script or show it upside down** — fixed in **FD12.0.10, FD11.1.7, FD10.1.1** ("optimized for MacOS Sonoma"); any FD13 is fine; update via Help > Check for Updates. **FIXED (versions stated).** KB art. 19725686541972, cr. 2023-10-03, ed. 2025-10-16. Note: the 12/0 release notes list "Support for macOS Sonoma" in **12.0.9**, while the KB names **12.0.10** as the Sonoma-optimised build — a discrepancy (12.0.10 may be a later refinement; neither source explains) [use-283][use-307]. Also KB art. 15575063563924 ("no text on the screen") repeats the Sonoma fix. [use-281]
- **macOS Sequoia sign-out issue** — FIXED 13.2.1 (see 1.3). [use-306]
- **macOS Ventura+ "quit unexpectedly"** — OPEN, attributed to Apple (see 1.1). [use-281]
- **macOS Tahoe (26)**: KB search for "Tahoe" returns 0 articles; no Tahoe statement found. [use-294]
- **Windows high-DPI (≥250%) launch failure after update** — OPEN (see 1.1). [use-281]
- **Windows multi-monitor / vertical monitor distortion** — change main display in Windows settings. **WORKAROUND only.** KB art. 34794684128788, ed. 2025-02-13. [use-281]
- **Windows FD12/13: scrollbar down arrow hidden** — View > Arrange Open Documents > Tile. KB art. 35520846488724. [use-281]
- **Windows update errors 1310/1304** — reboot, run as admin, then Check for Updates (ed. 2025-08-19); **installer says "you must exit Final Draft" when it isn't running** — install the 13.0.0 build first, then update. **WORKAROUND only.** KB arts. 32345685004436, 31685524969108. [use-281]
- **Mac selection colour invisible** if macOS highlight is Graphite. KB art. 30533694837780. [use-281]
- **Windows on ARM**: FD13 "should work"; FD12 and earlier unsupported. KB art. 15573712550164. [use-283]
- **Windows 10 end of support** — best-effort (see 1.5). [use-302]
- Vendor advice: asked whether to upgrade the OS before a deadline, the KB answers "No." KB art. 15573733528212. [use-291]

### 1.10 Final Draft Go App Store developer responses (vendor statements)
- On a Feb-2024 review reporting scripts stuck read-only and scroll jumping, the developer replied (2024-02-15) "we have released an update that addresses your issues" — **FIXED (unversioned)**. On a May-2023 review reporting a crash when touching bracketed text, Find/Replace off-screen and Google Shared Drives not visible, the developer replied it had "documented your reports" — **no fix stated**. Reviewer text is community evidence; only the developer replies are T1. [use-311]

---

## 2. Fade In

### 2.0 What Fade In's change log does and does not say (headline finding)
- **Fade In itemises fixes line by line, with dates.** The current change log covers 5.0.0 (2025-Oct-11) to 5.0.15 (2026-Sep-25); the older log covers 1.1.x to 4.2.0 (8-Apr-2025). 35 builds were released in v4–v5 (Mar 2021 – Sep 2026). [use-312][use-313]
- **Keyword counts over the whole log (v1.1–v5.0.15; one line = one item; counting method: regex on item text):** crash 48 items (11 in v4–v5); freeze/hang 9 (5 in v4–v5, all Linux); explicit "regression" fixes 59 (11 in v4–v5); collaboration/sync items 25 (mostly v3, 2017–2020); FDX/Final Draft items 61 (12 in v4–v5); PDF/print items 125 (34 in v4–v5); pagination/page-break/(MORE)/A-page items 64 (12 in v4–v5); Fade In Access items 13 (all v5). Counts are indicative, not exact: some lines match several categories, and "save" also matches non-bug lines. [use-312][use-313]
- **Wording is hedged.** Most crash fixes say "potential" or "possible" crash; the log never says how many users were affected. No line in the log reports data loss directly, but several fixes concern content that could be lost (see 2.2).
- **Caution notice on 5.0.0:** the vendor advised caution about updating "if you are at a critical point, such as in production". [use-312]
- **Mac App Store**: Fade In 5.0.15, current-version release 2026-10-02, with the same notes (recorded by slice G, fi-112/fi-113).

### 2.1 Crash / launch / stability (all **FIXED** in the version shown)
- 5.0.10 (2026-Jan-24): "Fixed a stability issue with closing/(re)opening documents". 5.0.9 (2026-Jan-07): Mac — "Trying to mitigate a memory allocation issue" (wording suggests a mitigation, not a confirmed fix). 5.0.8 (2025-Dec-24): "Stability improvements". 5.0.7 (2025-Nov-28): "Fixed a crash-capable layout bug". 5.0.0 (2025-Oct-11): potential crash when extracting pages. [use-312]
- 4.1.1 (31-Aug-2024): potential crash in PDF Setup dialog; Windows crash in Other Numbering dialog; Windows crash in tags management. 4.1.0 (12-Aug-2023): Mac ruler crash in native full-screen. 4.0.17 (28-Oct-2022): Mac crash when closing/quitting with multiple files. 4.0.12 (23-Feb-2022): spelling-dialog crash. 4.0.9 / 4.0.10 (Jul/Aug 2021): Table Read crashes. 4.0.2 (3-Apr-2021): Windows "library-level crash". [use-313]
- Earlier: 3.0.640 (3-Dec-2020) crash reordering revisions; 3.0.634 (26-Apr-2020) regression crash in Compare to Previous; 3.0.585 (25-Jun-2018) Mac App Store startup crash; 3.0.576 (12-Dec-2017) Recover Backup crash. [use-313]
- **Linux freezes/hangs** (FIXED or "workaround"/"attempting to mitigate"): 4.1.0 click-and-drag freeze (workaround); 4.0.19 freeze importing FDX (fixed); 4.0.17 saving/changed-on-disk freeze (workaround); 4.0.11 UI-redraw hang (fixed); 4.0.10 mouse freezing ("attempting to mitigate"). [use-313]
- **KB (no versions):** startup crash → reset preferences by holding Ctrl+Alt+Shift (Cmd+Option+Shift) at launch, or delete the prefs file (page date 2026-02-22) [use-326]; Mac won't launch → same [use-327]; macOS crash reports should be emailed to Fade In support, not Apple (page dated 2025-12-24) [use-337]. Mac "Fade In is damaged and cannot be opened": vendor attributes it to a Gatekeeper glitch (2020) [use-338].

### 2.2 File corruption / data loss / saving / backups
- **FIXED items affecting content:** 4.1.1 "Reverting a scene version could lose alts"; 4.0.12 "Certain punctuation could get lost on export to Formatted Text"; 2.0.517 (24-Mar-2015) omitted/scene versions and alts "could be lost" when copy/pasting or dragging in the Navigator; 2.0.515 autosave failing with similarly named files; 1.2.464 autosave not saving on schedule. [use-313]
- **Recovery improvements:** 4.0.9 (17-Jul-2021) "Better (automatic) autosave backup recovery"; 4.0.11 (27-Sep-2021) "Smarter document recovery behavior"; 3.0.635 (6-Jun-2020) "Improvements to file handling integrity when saving"; 1.1.320 "Safe" saving (original not overwritten until save succeeds). [use-313]
- **Older-version files:** 5.0.11 (2026-Mar-27) optionally backs up older-version documents when saving; 5.0.12 better backup when edited; 5.0.2 "Fix for opening some older (pre-v4) documents". KB: versions before 5.0.11 added "-updated" to the name of an older-version file when opening it. [use-312][use-320]
- **Settings not persisting (FIXED):** 5.0.9 Tab/Enter styles not saving; 5.0.2 edited revision names not saved; 5.0.7 password-protected documents not opening on launch; multi-page template content not loading; revision-set reset incomplete. [use-312]
- **KB "Unable to save on Mac"** (page dated 2026-08-16): newer macOS versions keep asking for Files & Folders permission, and dismissing the prompt blocks saving; fix in System Settings > Privacy & Security. **WORKAROUND / OS-caused.** [use-328] Older KB: check folder permissions; don't rename parent folders while a document is open (2015). [use-329]

### 2.3 Licence / registration / update
- No activation server: registration key + username; KB covers "unregistered or demo version" (2024) and lost keys. **Not a bug category for Fade In** in the T1 record. [use-338]
- **Update/installer problems (WORKAROUND):** Windows "Error code 5 / Access is denied" when Fade In is still running (2020); "Unable to update" — close all dialogs first (2025-10-11); autoupdate not completing → re-download (2021). [use-338]
- **FIXED:** 5.0.5 (2025-Nov-08) Mac autoupdating issue; 5.0.5 Mac App Store issue on pre-13.0 macOS; 4.0.2 / 4.0.1 Mac autoupdate not completing. [use-312][use-313]
- **Fade In Access sign-in (FIXED):** 5.0.12 (2026-Jul-16) "Addressed a Fade In Access sign-in issue with some browsers"; 5.0.11 handling of documents opened with an inactive subscription. [use-312]

### 2.4 Collaboration / sync / Fade In Access
- **Legacy real-time collaboration (v3, 2017–2020)** shows a long run of stability fixes: 3.0.578 (Mar-2018), 3.0.579 (Apr-2018), 3.0.584 (Jun-2018), 3.0.624 (Sep-2019), 3.0.630 (Mar-2020: operations "processed out of sync", resync warnings), 3.0.635/3.0.636 (Jun–Jul 2020). 4.0.1 (Mar-2021) warns of collaboration incompatibility with older versions. **Recurring area.** [use-313]
- **Legacy collaboration is now deprecated**: KB says it "has been deprecated with the introduction of Fade In Access" and must be switched on under Preferences > Editing. KB says desktop Fade In opening Access documents "does not automatically and continually sync", so simultaneous work should be done in Access itself. Shared cloud-folder copies "may conflict". **By design (limitation).** [use-314] Sessions are not persisted on a server [use-315].
- **Fade In Access fixes (v5, all FIXED):** 5.0.5 Access Save As path issue and shortcut keys; 5.0.7 / 5.0.12 Access file-dialog performance; 5.0.8 "performance and functionality enhancements"; 5.0.11 published PDFs not loading in the viewer; 5.0.12 sign-in issue with some browsers, and "Better editing/draft printing pagination". [use-312]
- **Access known limitations (OPEN, by design):** Access does not paginate exactly like desktop (page numbers shown only in print/PDF output) [use-316]; it does not edit or output title pages [use-317]; Safari "not recommended" [use-318]; on Safari, Cmd+number element shortcuts are taken by the browser, with no override (use Ctrl+number) [use-319].
- **Discontinued Fade In Mobile (legacy KB, OPEN at retirement):** a greyed-out, non-editable box at the end of a mobile document was "a known issue" [use-321]; mobile page numbers were approximate ("Experimental") [use-322].

### 2.5 PDF / print
- **FIXED (v4–v5 sample):** 5.0.11 "Fixed a line-breaking issue with printing/PDF"; 5.0.14 better Create PDF permissions handling and justified-text optimisation; 4.1.1 PDF output issue with some TrueType fonts; 4.0.19 "Fixed regression with print/PDF optimization"; 4.0.16 Batch Watermark printing; 4.0.15 A-pages miscoloured when printing with a title page; 4.0.13 headers/footers printed on title pages; 4.0.11 non-breaking hyphens in Create PDF; 4.0.3 tags printed when not selected; 4.0.1 "printing and PDF scaling regressions". [use-312][use-313]
- **KB workarounds (fonts/OS):** Unicode/emoji text renders badly in Create PDF → use the OS "PDF printer" instead (page dated 2024-10-05) [use-330]; font missing in Create PDF (all font variants must be installed; 2022) [use-331]; Linux bold scene headings print bold-italic — "Until this issue is properly resolved", print to PostScript and convert (**OPEN since 2012**) [use-332]; printer problems → print from a PDF (2014) [use-333]; laser/PostScript printers substitute built-in Courier (2021) [use-334].

### 2.6 Pagination / formatting
- **FIXED:** 4.2.0 (8-Apr-2025) left column stranding a line breaking over a page; 4.1.1 incorrect positioning when breaking over a page, plus a "workaround for a mixed-formatting page-break edge case"; 4.0.18 / 4.1.1 improved (MORE)/(cont'd) formatting; 4.0.12 regression with automatic Character (cont'd); 4.0.12 pasting at the top of a locked page; 5.0.12 option to turn off combined page numbers (e.g. 2-3) for missing locked pages. [use-312][use-313]
- **KB explanations (NOT A BUG per vendor):** a script can be a different length than in Final Draft (margins, indents, line spacing) [use-323]; misaligned bold/italic/parentheses on Windows caused by the stock bitmap "Courier" font [use-335]; Courier Prime spacing wrong on macOS before Courier Prime 1.203 (2025-08-27) [use-336].

### 2.7 Import / export (FDX and others)
- **FDX (FIXED):** 5.0.14 better round-tripping of FDX margins incl. title pages; 5.0.13 possible title-page issue with FDX imports; 5.0.12 "Improved FDX importing/exporting"; 5.0.7 duplicated FDX summaries; 4.2.0 FD export revision page colour; 4.0.12 FDX headers/footers and some FDX notes not imported; 4.0.10 FDX export missing element numbering, and **FDX notes "no longer being recognized by FD12"**; 4.0.8 "FDX importer improvements to work around issues with the FDX file format". **Recurring area** (12 FDX items in v4–v5). [use-312][use-313]
- **Other formats (FIXED):** 5.0.15 .docx property import/export and an RTF indentation regression (5 days after .docx support shipped in 5.0.14); 5.0.14 Highland Pro (non-Fountain) import; 5.0.9 Scene Report CSV export; 5.0.2 RTF export; 5.0.0 Avid .txt export, CSV quoting; 4.0.13 RTF with embedded images; 4.0.12 .highland import on Windows. [use-312][use-313]
- **KB (workarounds):** punctuation garbled on text/Fountain import → use UTF-8 [use-324]; PDF import is inherently unreliable [use-325].

### 2.8 Performance
- 5.0.8 "Document-loading optimization"; 5.0.0 "Much faster document importing"; 5.0.12 faster Fountain-editor refresh and Access file-dialog performance; 4.0.12 Windows Table Read performance. Few explicit performance fixes overall. [use-312][use-313]

### 2.9 OS-update breakage (by platform)
- **macOS:** 4.0.18 (May-2023) Table Read updated for Ventura; 3.0.625 (10-Nov-2019) Catalina notarisation and Quick Reformat dialog fixes; 3.0.599/3.0.611 Mojave dark-mode glitches; 3.0.584 (Jun-2018) 64-bit-only build ahead of the 32-bit removal (KB: 32-bit warning → update) [use-338]; 5.0.12 "Better Swift support for older macOS"; 5.0.11 Mac dark-mode colour fixes. No Sonoma/Sequoia/Tahoe-specific line found in the log. [use-312][use-313]
- **Windows:** 4.0.9 scaling fixes for arbitrary scale factors; 4.0.10 Navigator scaling; 5.0.12 IME (Korean); 5.0.13 menubar flicker, cursor misalignment; 5.0.2 "ghost caret traces"; KB HiDPI jagged fonts (2016). [use-312][use-313][use-338]
- **Linux (most recurrent OS area):** GTK3 move (4.0.8), Wayland → X11 default (5.0.10), webview Wayland "Error 71" workaround (KB 2026-01-12), shared-library errors, scroll-bar jitter, Gtk4 paste (5.0.12). [use-312][use-338]
- **Android (legacy):** 4.0.8 an Android WebView update "broke some typing functionality; now worked around". [use-313]

---

## 3. Competitors (T1 status / changelog pages) — item 4

### 3.1 Highland Pro (Quote-Unquote Apps) — detailed, dated change log
- Change log runs from Highland 3.0 (2025-03-03, first release of Highland Pro) to 3.4.1 (undated on the page; App Store current-version date 2026-11-16, per the local iTunes data). [use-339][use-310]
- **Sync/data loss (FIXED):** 3.4.0 "Fixed writing being lost or replaced when a script changed on another device", with unsaved writing kept and the other version saved to Backups; 3.3.6 (2026-07-28) "two rare sync conflict bugs that could discard your edits" (iOS and macOS), and iCloud updates now back up unsaved edits instead of silently reloading; 3.3.5 (2026-05-26) iCloud sync reliability, plus text corruption with input methods on macOS; 3.2.0 (2025-09-29) "Major improvements to iCloud syncing"; 3.1.0 (2025-05-07) synchronisation improvements; also "Improve conflict resolution of changes across iCloud devices" (version label not captured). [use-339]
- **Crashes/freezes (FIXED):** 3.4.1 crash opening Find on macOS 15.0.1, crash switching to Preview; 3.4.0 quitting unexpectedly on Mac/iPhone/iPad, Mac editor freezing; 3.3.6 freeze with high-resolution title-page images; "Crash fixes" in 3.3.3–3.3.6; 3.0.3 (2025-04-28) reduced crashes. [use-339]
- **Pagination/print (FIXED):** 3.4.1 long speech running off the bottom of a printed page; scene heading printing at page bottom apart from its text; (CONT'D) printed twice after a page break; 3.3.6 page-break indicator wrong when dialogue splits; 3.2.6–3.2.8 PDF line-breaking and justification. [use-339]
- **FDX/.docx (FIXED):** 3.4.0 Final Draft files losing revision colours, exports adding an "Untitled" title page or failing with & or <; .docx exports opening as damaged with a forced page break; 3.4.1 FDX title page formatting marks and missing notes. [use-339]

### 3.2 Celtx — dated release notes in the Help Center (web app; auto-updated)
- Quarterly "Releases and Updates" articles run from Jan 2022 to **Jul–Sep 2025 (last entry 2025-09-16, "Various fixes")**; no article found for Oct 2025 – Dec 2026 in the section list (15 articles). [use-340][use-341]
- Specific fixes: 2025-06-30 "Fix for Safari pagination issue"; 2025-03-13 Firefox text selection; 2024-10-03 Chrome zoom bug; 2024-06-10 editor auto-translation prevention and draft fixes; most other entries say only "Bug fixes". [use-342][use-343][use-344][use-345][use-340]
- Earlier fixes (touch-screen crash, pre-2015 projects not loading, both 2022) were seen only in search-result snippets and not opened; **not verified**.

### 3.3 WriterDuet — troubleshooting articles, no known-issues list
- No public status page or known-issues list found. Troubleshooting article (updated 2026-01-28) covers missing content, projects that won't load (open in an incognito window first; local plain-text backups), offline/"not connected", formatting reset, slow performance and desktop-to-web sync. [use-346]
- Export troubleshooting (updated 2025-04-22): spinning wheel, nothing happens, blank or jumbled PDF → incognito window, then support. [use-347]
- Connection & Performance (updated 2025-06-23): green/yellow/red sync indicator; "DO NOT close out of the tab or app when this indicator is red"; slowness blamed on cache growth in long sessions → refresh twice / log out and in. **No versions; no fix statements.** [use-348]
- App Store WriterDuet 7.0.657 (2026-07-21) notes "Bug fixes and performance improvements" only (local iTunes data). [use-310]

### 3.4 Arc Studio — no public changelog found
- Help Center "reset offline cache" article (undated; no warning about unsynced edits). [use-349] App Store 3.473.0 (2026-11-16) notes are generic ("many bug fixes and quality of life improvements") (local iTunes data). [use-310]

---

## 4. Cross-vendor matrix: what each vendor officially acknowledges (as of 2026-12-16)

| Bug category | Final Draft (FD13/Cloud/Go) | Fade In (desktop/Access) | Highland Pro | Celtx / WriterDuet / Arc |
|---|---|---|---|---|
| Crash on open/save/quit | Ventura+ quit crash: OPEN, blamed on Apple; Win high-DPI no-launch after update: OPEN; no other crash itemised | ~11 crash fixes in v4–v5, all FIXED with version and date | Several FIXED (3.3.x–3.4.1) | Not itemised |
| Corruption / data loss | Recovery how-tos only; no root cause or fix; Mobile >3 MB sync OPEN | Lost alts/punctuation FIXED; autosave recovery improved | Sync edits lost/discarded FIXED (3.3.6, 3.4.0) | WD: don't close while red; recovery how-tos |
| Activation / licence | Sequoia sign-out FIXED 13.2.1; sign-in loops: workaround only | Key-based; autoupdate fixes | — | — |
| Collaboration / sync | Writer can't open production FDX: OPEN ("soon"); collab view limits by design | Legacy collab stability fixed 2018–20, now deprecated; Access fixes FIXED v5 | iCloud fixes FIXED | WD indicator guidance; Arc cache reset |
| PDF / print | Mac PDF does nothing (workaround, 2025 and 2026 articles); Win emoji PDF bloat OPEN | Many FIXED; Linux bold-italic OPEN since 2012 | FIXED 3.2.6–3.4.1 | Celtx Safari pagination FIXED 2025-06-30 |
| Pagination / formatting | Ruler at non-100% zoom OPEN ("future update"); blue highlight on old files OPEN | Page-break edge cases FIXED 4.1.1/4.2.0 | FIXED 3.4.1 | — |
| Import / export | Third-party apps hijack .fdx (OPEN) | FDX recurring; 12 FDX fixes v4–v5 | FDX/.docx FIXED 3.4.0/3.4.1 | — |
| Performance | Track Changes large files 13.2.4; undo/Replace All 13.2.5 | Loading/import speed 5.0.0/5.0.8 | Long-document typing FIXED | WD cache/session slowness |
| OS-update breakage | Sonoma FIXED (12.0.10/11.1.7/10.1.1 per KB); no Tahoe article; Win10 best-effort | Linux most frequent; Ventura Table Read | macOS 15.0.1 Find crash FIXED; macOS 26 toolbar icons FIXED | Celtx browser-specific fixes |

Sources: as cited in sections 1–3.

**Coding rule for slices using this file:** mark a community bug **fixed** only when the vendor line matches the symptom and the version is later than the report; **unfixed** when the vendor calls it known/OPEN or "future update"; **unknown** for everything else. That includes every FD13 bug not in the KB, because FD13 release notes say only "Minor bug fixes".

---

## 5. Gaps
- **FD13 fixes are not itemised** in release notes (16 of 19 builds carry only an undescribed "Minor bug fixes" line for fixes; 7 builds have no other content); fix status for most FD13 bugs is therefore unknowable from T1. [use-306]
- **FD Go version history** (App Store modal) could not be opened in the browser; only the current version (7.5.1) and developer replies were read. [use-311]
- **No KB article on macOS Tahoe (26)** or a Windows 11 known-issue article (KB searches, [use-294]).
- **FD Cloud/Writer** has no release notes or status page that I found. KB items describe missing features ("future update"), not bugs.
- **Fade In KB article dates**: each phpMyFAQ page shows two timestamps. The second (presumed last update) is reported here; neither is labelled on the saved page.
- **Highland 3.4.0/3.4.1 dates** are not shown on the change-log page; one "iCloud conflict resolution" block could not be tied to a version (the Notion page renders lazily).
- **Celtx**: no release notes after 2025-09-16 found; the 2022 fix items were seen only in search snippets.
- **WriterDuet / Arc Studio**: no public status page, changelog or known-issues list found (searches: "WriterDuet status page known issues", "Arc Studio Pro screenwriting changelog release notes bug fixes", "Arc Studio help center troubleshooting offline sync lost changes").
- **Not opened:** Movie Magic Screenwriter release notes (techsupport.screenplay.com, seen in search results), out of scope for this slice.

## For tasks 4–6
- **Transparency edge:** Fade In and Highland publish dated, itemised fix logs (including "could lose alts", "writing being lost or replaced"). Final Draft's FD13 notes give an undescribed "Minor bug fixes" in 16 of 19 builds. customapp could win trust with a public, itemised changelog and a known-issues page. [use-306][use-312][use-339]
- **Sync-safety pattern:** Highland (3.3.6/3.4.0) now keeps unsaved edits and saves the conflicting version to Backups. WriterDuet relies on users watching a red/yellow/green indicator, and FD Go/Mobile relies on users closing the script before switching devices. Conflict-safe sync without user discipline is an edge. [use-339][use-348][use-289]
- **Cloud feature gap:** Final Draft Writer cannot open scripts with revisions, Track Changes, alts, locked pages, tags or images [use-288]. Fade In Access cannot show pagination or title pages [use-316][use-317]. A web editor with full production features and true pagination would be differentiated.
- **Licensing pain is vendor-acknowledged:** FD calls authentication the most confusing and stressful part of using Final Draft [use-284], and its KB still carries many sign-in and activation workaround articles in 2025–2026. [use-281][use-285]
- No character-tracking or visual-planning bugs found in the official records, beyond FD collaboration sessions disabling Beat Board and index cards in FD11 (Beat Board collaboration available in FD13). [use-281]

