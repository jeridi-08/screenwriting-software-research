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
- **FD13 release notes itemise almost no fixes.** Of 20 builds (13.0.0–13.5.1), 13 contain only "Minor bug fixes"/"Optimizations"/"Improved stability and performance" with no description. The only named fixes or stability items are: 13.2.1 "Mac: Fix for sign-out issue caused by macOS Sequoia"; 13.2.4 "Track Changes - Optimizations for large files"; 13.2.5 "Find > Replace All - Optimizations" and "Improved Stability for Large Undo Stacks"; 13.3.1 and 13.3.2 "Improved stability and performance"; 13.5.0 JAWS spellcheck-tab tab-order fix (Windows). Release-notes pages carry no dates. [use-306]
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
- **FD Go/Mobile (iPad): copy-paste between scripts loses ScriptNotes markers** — "This is a known issue"; use desktop. **OPEN / known.** KB art. 15575035312276, ed. 2023-05-19. [use-295]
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

(Fade In section follows.)

