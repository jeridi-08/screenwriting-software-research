# Coding log (task 03, reused by task 06)

One block per thread or review: ID, URL, codes applied, and the comment/post permalink or quote location justifying each code.
Codes per .claude/skills/reddit-user-research/SKILL.md: USEFUL:<feature>, USELESS:<feature>, BUG:<app>:<short name>, SWITCH-TO:<app>:<reason>, SWITCH-FROM:<app>:<reason>, PRICE, WISH:<need>, WORKAROUND:<need>, PRO.
Note (2026-12-16): Reddit was inaccessible this session; entries here come from other community sources (see research/notes/task03-plan.md). Slices write their blocks to research/notes/task03/coding_<slice>.md; the coordinator merges them here.


<!-- ===== slice J (research/notes/task03/coding_J.md) ===== -->

# Coding — slice J (app-store reviews)

Justification: each code rests on the review text stored under the review `id` in the raw file named in sources_J.csv (research/raw/community/appstore_web_<app>_<cc>.json or appstore_fdgo_p1.json). The paraphrase is the justification; no reviewer names. `UNCODED` = no feature/bug/price/switching content (counted, not coded).


## use-007 — Final Draft Go (AU) — https://apps.apple.com/au/app/id1614876398?see-all=reviews

- **use-007-r001** (2024-05-06, ★1; raw id 11237867907): `BUG:FDGo:copy-paste fails;PRICE;SWITCH-FROM:Final Draft Go:copy-paste broken;SWITCH-TO:WriterDuet:paste works;USEFUL:Customer support` — Cannot paste text into app despite support fixes; switched to WriterDuet; annual sub felt costly; support quick but could not fix.
- **use-007-r002** (2024-09-26, ★3; raw id 11764945215): `BUG:FDGo:crash after iPadOS 18` — App keeps dropping out since iPad OS update; dev reply acknowledges iOS 18 crash behaviour being fixed.
- **use-007-r003** (2024-11-17, ★2; raw id 11958361062): `BUG:FDGo:sign-in/account failure;BUG:FDGo:restore purchases fails` — Cannot log in with desktop or Go account, password reset errors, restore purchases fails; only worked after account recreated.
- **use-007-r004** (2024-12-11, ★1; raw id 12049354219): `BUG:FDGo:sign-in/account failure` — Forced to give email after purchase; login would not accept email.
- **use-007-r005** (2025-03-25, ★1; raw id 12462019665): `BUG:FDGo:crash;BUG:FDGo:copy-paste fails;BUG:FDGo:repeated sign-in prompts;PRICE` — Constant crashes, paste from Notes fails, login prompt on each switch; dev says 7.3.0 issues fixed in 7.3.1.
- **use-007-r006** (2025-06-10, ★2; raw id 12756392110): `BUG:FDGo:new file hangs` — Creating a new screenplay file shows endless spinner; must force-quit; existing files open.
- **use-007-r007** (2025-10-05, ★1; raw id 13226758684): `BUG:FDGo:cloud sync overwrites file;PRICE` — Cloud sync overwrote newer file; only desktop autosave backup prevented losing hours; resents subscription on top of desktop licence.
- **use-007-r008** (2026-07-25, ★1; raw id 14346283201): `BUG:FDGo:sign-in/account failure` — Login error appeared overnight; cannot log in.
- **use-007-r009** (2026-08-14, ★5; raw id 14424780103): `USEFUL:Mobile app;WISH:automatic sync with Final Draft Cloud` — Does almost everything wanted from Final Draft; wishes auto-sync with cloud version.
- **use-007-r010** (2026-10-23, ★5; raw id 14700654008): `USEFUL:Mobile app` — Used over a year without problems; needs steady internet connection.

## use-006 — Final Draft Go (CA) — https://apps.apple.com/ca/app/id1614876398?see-all=reviews

- **use-006-r001** (2025-03-23, ★1; raw id 12455547939): `BUG:FDGo:repeated sign-in prompts` — Keeps demanding sign-in after signing in; dev points to 7.3.1 fix.
- **use-006-r002** (2025-04-04, ★1; raw id 12503639859): `BUG:FDGo:sign-in/account failure;SWITCH-FROM:Final Draft Go:sign-in update broke app` — Since sign-in update cannot get past account screen; support failed; cancelled subscription. Dev: 7.3.0 issue fixed in 7.3.1.
- **use-006-r003** (2025-06-06, ★1; raw id 12741905443): `BUG:FDGo:repeated sign-in prompts;PRO` — Long-time FD upgrader (three decades) says signing in is always hard, repeated resets, never gained access.
- **use-006-r004** (2025-08-20, ★1; raw id 13040704720): `BUG:FDGo:repeated sign-in prompts;USELESS:Mobile app` — Repeated login/password-change prompts; cannot number pages or format; deleted same day.
- **use-006-r005** (2025-11-22, ★2; raw id 13428858941): `BUG:FDGo:sign-in after update;USELESS:Customer support;SWITCH-FROM:Final Draft Go:sign-in bug and no human support` — Recurring sign-in bug after updates; only AI bot support; cancelled subscription.
- **use-006-r006** (2026-01-14, ★2; raw id 13633683570): `BUG:FDGo:crash;SWITCH-FROM:Final Draft Go:crashes (considering)` — Crashes and glitches constantly on iPad Pro; considering switching when sub ends.
- **use-006-r007** (2026-03-22, ★1; raw id 13876342972): `BUG:FDGo:FDX from desktop opens black;BUG:FDGo:trackpad/mouse selection` — Desktop FDX opens black-on-black; must paste into new file; trackpad selection inaccurate; unusable on iPad Pro.
- **use-006-r008** (2026-04-01, ★1; raw id 13909353858): `BUG:FDGo:FDX from desktop opens black` — Mac-created file shows black screen on iPhone and iPad.
- **use-006-r009** (2026-04-11, ★1; raw id 13944561962): `BUG:FDGo:copy-paste fails;BUG:FDGo:import fails` — Cannot paste or import script on iPad.
- **use-006-r010** (2026-08-11, ★1; raw id 14412682066): `PRICE;SWITCH-FROM:Final Draft Mobile:removed and replaced by paid Go;WISH:desktop-mobile sync` — FD Mobile gone; Go requires paying again on top of desktop; old app never synced with desktop.

## use-005 — Final Draft Go (GB) — https://apps.apple.com/gb/app/id1614876398?see-all=reviews

- **use-005-r001** (2023-05-17, ★1; raw id 9935728819): `USELESS:Mobile app;BUG:FDGo:copy-paste fails;WISH:import non-FDX files on mobile;PRICE` — Restricted text editor; only FDX opens, no import of other formats, paste fails; feels like advert for desktop; subscription.
- **use-005-r002** (2023-09-17, ★1; raw id 10376965147): `BUG:FDGo:sign-in/account failure;BUG:FDGo:subscription not recognised;PRO` — Working FD user: login error from email shared with Backstage account; then asked to pay again; needs internet to fix.
- **use-005-r003** (2024-01-23, ★1; raw id 10855053669): `BUG:FDGo:freeze at long page count` — Document flashes and freezes at page 43; every update brings new problems; dev says update fixes.
- **use-005-r004** (2024-01-31, ★2; raw id 10882911059): `USELESS:Mobile app;WISH:Beat Board on mobile;WISH:Navigator on mobile;WISH:writing goals on mobile` — Barebones text editor; no beat board, writing goals or navigator; infrequent updates; can edit FD files on the go.
- **use-005-r005** (2024-05-09, ★1; raw id 11248426631): `BUG:FDGo:mouse/trackpad cursor placement` — Cannot place cursor with mouse/keyboard on iPad; unusable. Dev: update improved Magic Keyboard compatibility.
- **use-005-r006** (2024-11-11, ★1; raw id 11936175033): `BUG:FDGo:sign-in/account failure` — Paid but cannot log in; account-creation loop; email shared with Backstage/Mandy blamed; dev says resolved.
- **use-005-r007** (2025-01-07, ★2; raw id 12153828701): `BUG:FDGo:logged out offline;BUG:FDGo:restore subscription fails` — Logged out in airplane mode so no file access during flight; cannot restore subscription. Dev: 7.2.4 sign-in fix.
- **use-005-r008** (2025-03-06, ★2; raw id 12390122523): `BUG:FDGo:app minimises with hardware keyboard;BUG:FDGo:Tab cycling broken` — With hardware keyboard, tapping toolbar sends app to Home Screen; Tab no longer cycles elements.
- **use-005-r009** (2025-11-06, ★5; raw id 13365435324): `USEFUL:Mobile app;USEFUL:Formatting/pagination;WISH:own cloud storage for mobile` — Good basic editor with screenplay formatting for changes on the go; wants built-in cloud storage like Campfire.
- **use-005-r010** (2026-11-17, ★1; raw id 14800993167): `PRICE;SWITCH-FROM:Final Draft Mobile:discontinued, Go subscription;WISH:mobile companion free for desktop owners` — FD Mobile discontinued; subscription on top of expensive desktop; bare-bones; looking at alternatives.

## use-009 — Final Draft Go (IE) — https://apps.apple.com/ie/app/id1614876398?see-all=reviews

- **use-009-r001** (2023-12-01, ★2; raw id 10645589286): `BUG:FDGo:crash with lost work;WISH:manual save` — Crashes every ~30 min losing progress; no manual save (dev: back arrow saves).
- **use-009-r002** (2024-06-03, ★1; raw id 11340306386): `PRICE` — Free version read-only; no trial before paying. Dev confirms no trial planned.
- **use-009-r003** (2025-01-07, ★1; raw id 12156130444): `BUG:FDGo:sign-in/account failure;PRICE` — Paid yearly then account creation button did nothing. Dev: 7.2.4 fix.

## use-008 — Final Draft Go (IN) — https://apps.apple.com/in/app/id1614876398?see-all=reviews

- **use-008-r001** (2023-06-10, ★4; raw id 10018351771): `BUG:FDGo:Find and Replace broken` — Find and replace not working; dev says fixed in next update (2023).
- **use-008-r002** (2023-07-05, ★1; raw id 10105503820): `BUG:FDGo:password reset fails` — Password reset errors; paid subscriber cannot access app.
- **use-008-r003** (2024-02-05, ★4; raw id 10903606893): `BUG:FDGo:cannot edit scripts` — Suddenly unable to edit scripts or new screenplay.
- **use-008-r004** (2024-03-09, ★5; raw id 11024754632): `USEFUL:Mobile app;BUG:FDGo:on-screen keyboard disappears` — Convenient, but keyboard keeps disappearing.
- **use-008-r005** (2024-09-24, ★1; raw id 11759979102): `BUG:FDGo:crash after iPadOS 18` — Crashes after a minute; reinstall does not help; dev acknowledges iOS 18 crash.
- **use-008-r006** (2024-12-01, ★3; raw id 12014594830): `BUG:FDGo:crash` — Crashes repeatedly.
- **use-008-r007** (2025-03-17, ★1; raw id 12430322337): `BUG:FDGo:repeated sign-in prompts` — Keeps prompting sign-in/create account; Access Denied. Dev: 7.3.1 fix.
- **use-008-r008** (2025-12-14, ★3; raw id 13511827406): `BUG:FDGo:password reset fails;USELESS:Customer support` — FD12 user cannot get reset link; emails to support unanswered.
- **use-008-r009** (2026-02-17, ★2; raw id 13759806586): `BUG:FDGo:FD13 FDX shows only scene headings` — FD13 (Windows) FDX imported shows only scene headings; rest vanished.
- **use-008-r010** (2026-04-02, ★2; raw id 13913154041): `BUG:FDGo:FD13 FDX formatting corruption/black;BUG:FDGo:crash on selection;USEFUL:Focus/distraction-free` — Desktop FD13 files lose formatting (lowercase names, sluglines to action), black document, crash on selection; loves focused iPad writing.

## use-010 — Final Draft Go (NZ) — https://apps.apple.com/nz/app/id1614876398?see-all=reviews

- **use-010-r001** (2024-01-30, ★1; raw id 10880637770): `BUG:FDGo:scrolling jumps` — Scrolling flickers and jumps on new iPad Pro; dev says update fixes (2024).
- **use-010-r002** (2024-02-04, ★1; raw id 10898899159): `BUG:FDGo:scrolling jumps` — Scrolling snaps back to top; dev says update fixes (2024).

## use-011 — Final Draft Go (SG) — https://apps.apple.com/sg/app/id1614876398?see-all=reviews

- **use-011-r001** (2025-09-18, ★1; raw id 13152133901): `PRICE;SWITCH-FROM:Final Draft Mobile:paid app replaced by subscription` — Paid for FD Mobile; removed and renamed Go with forced subscription; wanted grandfathering or one-off purchase.

## use-004 — Final Draft Go (US) — https://apps.apple.com/us/app/id1614876398?see-all=reviews

- **use-004-r001** (2023-05-15, ★1; raw id 9930669596): `BUG:FDGo:sign-in/account failure;BUG:FDGo:Find and Replace off-screen;BUG:FDGo:crash touching bracketed text;BUG:FDGo:Google Drive shared drives missing;USELESS:Dual dialogue` — Login conflict, Find/Replace off-screen, text selection jitter, crash touching [brackets], dual dialogue hard to edit, Shared Drives invisible.
- **use-004-r002** (2023-12-27, ★1; raw id 10750293074): `USELESS:SmartType/autocomplete` — SmartType pop-ups block page on iPad and cannot be disabled or moved on mobile (unlike desktop). Dev says toggle exists.
- **use-004-r003** (2024-02-02, ★1; raw id 10894382003): `BUG:FDGo:scrolling jumps;BUG:FDGo:password reset fails` — Scroll springs back to page 1 on 70-page script; password reset email never arrived; update did not fix.
- **use-004-r004** (2024-02-17, ★1; raw id 10948994398): `BUG:FDGo:revision strikethrough not shown;BUG:Final Draft (Windows):crash with long ScriptNotes;USELESS:Notes/ScriptNotes/comments` — Collaborator's strikethroughs invisible on Go; Windows FD crashes when ScriptNotes exceed ~200 words.
- **use-004-r005** (2024-02-27, ★4; raw id 10986418359): `BUG:FDGo:read-only scripts;BUG:FDGo:scrolling jumps;PRICE;USELESS:Customer support` — Scripts read-only for 17 days despite support; charged meanwhile; scroll-jump; used FD Mobile meanwhile.
- **use-004-r006** (2024-06-21, ★1; raw id 11407077227): `BUG:FDGo:crash/freeze device` — Claims crash froze iPhone, needing hard reset.
- **use-004-r007** (2024-07-27, ★2; raw id 11539221693): `BUG:FDGo:scrolling jumps;BUG:FDGo:trackpad cursor placement;SWITCH-FROM:Scrivener:mobile crashes` — Cannot scroll to end; trackpad cannot place cursor; still better than Scrivener mobile which crashed. Dev: 7.2.0 fixed trackpad/scroll.
- **use-004-r008** (2025-03-21, ★4; raw id 12446472178): `BUG:FDGo:page navigation jumps;BUG:FDGo:element selection finicky;WISH:SmartType learned words sync with desktop` — Navigation jumps pages; stops at random page; element selection finicky; learned words do not carry over from Mac.
- **use-004-r009** (2026-03-08, ★1; raw id 13825186575): `BUG:FDGo:iPhone-iPad sync fails;BUG:FDGo:scripts deleted;BUG:FDGo:repeated sign-in prompts;USEFUL:Mobile app` — Scripts deleted; no iPhone-iPad sync without download/remove trick; frequent sign-outs; still calls it one of the best when it works.

## use-002 — Final Draft Go (RSS US) — https://itunes.apple.com/us/rss/customerreviews/page=1/id=1614876398/sortby=mostrecent/json

- **use-002-r001** (2026-03-22, ★1, v7.3.2; raw id 13875743516): `BUG:FDGo:FDX from desktop opens black;WORKAROUND:review PDFs and keep page-numbered notes in another app` — Projects blacked out; support no fix; reviews PDFs and makes page-numbered notes elsewhere.
- **use-002-r002** (2026-03-28, ★1, v7.3.2; raw id 13898909313): `BUG:FDGo:FDX from desktop opens black` — All scripts load black, even ones that opened in FD Mobile.
- **use-002-r003** (2026-03-31, ★1, v7.3.2; raw id 13909179728): `WISH:onboarding tutorial;PRICE` — Wants a tutorial for newcomers; must subscribe to try.
- **use-002-r004** (2026-04-01, ★1, v7.3.2; raw id 13911529138): `BUG:FDGo:FDX from desktop opens black` — FDX files show black screen; only PDFs viewable.
- **use-002-r005** (2026-04-08, ★1, v7.3.2; raw id 13935332397): `BUG:FDGo:crash;BUG:FDGo:copy-paste fails;BUG:FDGo:scrolling jumps;USELESS:Spellcheck` — M4 iPad Pro: crashes, bad spell check, mouse support, paste and scrolling.
- **use-002-r006** (2026-04-09, ★1, v7.3.2; raw id 13938410830): `USELESS:Mobile app` — Fiddly and error-prone; only for emergencies.
- **use-002-r007** (2026-04-10, ★2, v7.3.2; raw id 13943873127): `BUG:FDGo:repeated sign-in prompts;BUG:FDGo:cloud sync overwrites file` — Rotating phone forces sign-in; lost writing opening a Dropbox file edited on desktop.
- **use-002-r008** (2026-04-12, ★1, v7.3.2; raw id 13952069537): `BUG:FDGo:FDX from desktop opens black;BUG:FDGo:Dropbox not available` — Text blacked out; cannot use Dropbox; dev responses stopped.
- **use-002-r009** (2026-04-24, ★3, v7.3.2; raw id 13992265168): `BUG:FDGo:FDX from desktop opens black` — Cannot view anything created since Oct 2025 (version incompatibility suspected).
- **use-002-r010** (2026-04-28, ★1, v7.3.2; raw id 14005497494): `BUG:FDGo:FD13 FDX incompatible;PRICE` — FD13-created FDX files fail in Go and FD Mobile; older files fine; subscription vs one-time Mobile.
- **use-002-r011** (2026-05-02, ★1, v7.3.2; raw id 14020340693): `BUG:FDGo:FDX from desktop opens black` — Files open black with red dots; cannot proofread on train.
- **use-002-r012** (2026-05-03, ★3, v7.3.2; raw id 14025720390): `BUG:FDGo:repeated sign-in prompts;BUG:FDGo:subscription not recognised;BUG:FDGo:cloud sync overwrites file;BUG:FDGo:keyboard pops up while reading;WORKAROUND:frequent manual backups` — Opening in iOS overwrote desktop changes, reverting drafts; logs out; forgets subscription; keyboard pops up when reading.
- **use-002-r013** (2026-05-04, ★1, v7.3.2; raw id 14028861897): `BUG:FDGo:FDX from desktop opens black;SWITCH-FROM:Final Draft Mobile:forced to Go` — Regrets moving from FD Mobile; black screen on all scripts.
- **use-002-r014** (2026-05-04, ★1, v7.3.2; raw id 14029414247): `BUG:FDGo:FD13 FDX opens black;PRICE` — FD 13.3.1 pages open black-on-black; vendor workaround is installing an older desktop version.
- **use-002-r015** (2026-05-05, ★1, v7.3.2; raw id 14032474688): `USELESS:Customer support;SWITCH-FROM:Final Draft:living off reputation` — Hours with tech support; says better apps exist.
- **use-002-r016** (2026-05-07, ★1, v7.3.2; raw id 14040598142): `BUG:FDGo:FDX from desktop opens black;BUG:FDGo:scrolling jumps` — Black pages and no scrolling; forced to this version on iPad.
- **use-002-r017** (2026-05-10, ★1, v7.3.2; raw id 14049988668): `BUG:FDGo:FDX from desktop opens black` — Everything opens as black box.

## use-004 — Final Draft Go (US) — https://apps.apple.com/us/app/id1614876398?see-all=reviews

- **use-004-r010** (2026-05-16, ★3, v7.3.2; raw id 14071529688): `BUG:FDGo:FDX from desktop opens black;WISH:reliable desktop-mobile handoff` — Script from MacBook FD invisible on iPad Go in any display mode; cross-device useless.

## use-002 — Final Draft Go (RSS US) — https://itunes.apple.com/us/rss/customerreviews/page=1/id=1614876398/sortby=mostrecent/json

- **use-002-r018** (2026-05-19, ★2, v7.3.2; raw id 14084306855): `PRICE;WISH:Index cards/corkboard on mobile;BUG:FDGo:text selection;USELESS:Mobile app` — Only adds subscription over FD Mobile; no card view; selection twitchy; competitors read FDX with slicker UI.
- **use-002-r019** (2026-05-22, ★1, v7.3.3; raw id 14095454735): `USELESS:Mobile app` — Buggy, not intuitive.
- **use-002-r020** (2026-05-24, ★1, v7.3.3; raw id 14102059879): `BUG:FDGo:scrolling/cursor jumps on long scripts;SWITCH-FROM:Final Draft Go:unfixed long-script bug` — From ~page 85 scrolling glitches and cursor jumps; known issue unfixed; recommends alternatives.
- **use-002-r021** (2026-05-25, ★2, v7.3.3; raw id 14103910222): `BUG:FDGo:crash on text selection;PRICE` — Crashes every time text highlighted in first hour.
- **use-002-r022** (2026-05-29, ★2, v7.3.3; raw id 14121994564): `PRICE` — If subscription lapses, cannot open own scripts.
- **use-002-r023** (2026-06-12, ★3, v7.3.3; raw id 14176724178): `BUG:FDGo:crash on text selection;PRICE` — Drag-to-select fails and quits app; forced upgrade from previous app.
- **use-002-r024** (2026-06-18, ★5, v7.3.3; raw id 14197605611): `PRICE` — Listed as free but needs payment.
- **use-002-r025** (2026-06-20, ★1, v7.3.3; raw id 14206773612): `BUG:FDGo:cannot create script` — Cannot start a script.
- **use-002-r026** (2026-06-26, ★2, v7.3.3; raw id 14227600250): `BUG:FDGo:cannot edit` — Cannot edit on iPad; account a mess.
- **use-002-r027** (2026-07-05, ★1, v7.3.3; raw id 14266678364): `BUG:FDGo:script lost;BUG:FDGo:no cross-device sync` — Script disappeared; nothing synced to phone.
- **use-002-r028** (2026-07-05, ★1, v7.3.3; raw id 14266904625): `PRICE;SWITCH-FROM:Final Draft Go:paid subscription replaced free Mobile;SWITCH-TO:Highland:checking it out;WISH:hyperlinks in scripts` — FD Mobile was free and synced with desktop; Go is paid; FD lacks hyperlinks; will try Highland.
- **use-002-r029** (2026-07-12, ★1, v7.3.3; raw id 14295987257): `USELESS:Mobile app` — Glitchy, doesn't work.
- **use-002-r030** (2026-07-22, ★1, v7.3.3; raw id 14334693224): `BUG:FDGo:sign-in/account failure;USELESS:Customer support` — Booted out; cannot sign in after reset; no way to contact anyone.
- **use-002-r031** (2026-08-07, ★1, v7.3.4; raw id 14400641857): `BUG:FDGo:copy-paste fails` — Cannot paste from Notes.
- **use-002-r032** (2026-08-08, ★1, v7.3.4; raw id 14404249197): `BUG:FDGo:password reset fails` — Changed password many times, still rejected.
- **use-002-r033** (2026-08-09, ★5, v7.3.4; raw id 14409087973): `UNCODED` — Praise only.
- **use-002-r034** (2026-08-24, ★1, v7.3.4; raw id 14467844304): `USELESS:in-app review prompt` — Review prompt interrupts work.
- **use-002-r035** (2026-09-02, ★1, v7.3.4; raw id 14502635709): `BUG:FDGo:scrolling jumps;BUG:FD Mobile:black page` — Text scrolls randomly; support could not fix; refunded; FD Mobile shows black pages.
- **use-002-r036** (2026-09-05, ★2, v7.3.4; raw id 14512817450): `BUG:FDGo:freeze;BUG:FDGo:text selection;USEFUL:Cloud sync/backup` — Syncing iPad-MacBook is nice but lasso selection and scrolling go haywire; locked up four sessions in three days.
- **use-002-r037** (2026-09-11, ★5, v7.3.4; raw id 14538112537): `USEFUL:Mobile app;BUG:FDGo:SmartType autocomplete splits line;WISH:formatting bar above keyboard` — Best writing software; SmartType Enter bug; wants bold/italic/parenthetical above keyboard; save/lockout issues.
- **use-002-r038** (2026-09-14, ★1, v7.3.4; raw id 14549246405): `BUG:FDGo:keyboard missing for Arabic input` — On-screen keyboard does not appear for Arabic input.
- **use-002-r039** (2026-09-23, ★2, v7.4.0; raw id 14586657581): `BUG:FDGo:cloud save overwrote newer draft` — Lost pages: phone load overwrote newer draft.
- **use-002-r040** (2026-09-29, ★1, v7.4.0; raw id 14608883600): `BUG:FD Mobile:black screen with current desktop files;PRICE;SWITCH-FROM:Final Draft Mobile:forced to Go` — Black-screen bug blocks desktop updates if staying on FD Mobile; wants free Go for Mobile buyers.
- **use-002-r041** (2026-09-29, ★1, v7.4.0; raw id 14609441115): `BUG:FDGo:sign-in/account failure` — Hard to log back in mid-project.
- **use-002-r042** (2026-10-04, ★5, v7.4.0; raw id 14629036789): `UNCODED` — Generic praise.
- **use-002-r043** (2026-10-13, ★5, v7.4.0; raw id 14662760084): `USEFUL:Mobile app;BUG:FDGo:slow copy-paste` — Can read, write and correct anywhere; paste a bit slow.
- **use-002-r044** (2026-10-14, ★1, v7.4.0; raw id 14667925245): `BUG:FDGo:copy-paste fails;BUG:FDGo:import non-FDX unsupported;USELESS:Web app;WISH:Go and Final Draft Cloud integration` — App and FD cloud cannot interact; minimal UI and docs; cannot paste large blocks or import other formats.
- **use-002-r045** (2026-11-08, ★1, v7.5.0; raw id 14767592661): `BUG:FDGo:sync fails;BUG:FDGo:deleted work;BUG:FDGo:sign-in/account failure` — Hard to log in, poor sync, deleted work; suggests Notes app plus AI.
- **use-002-r046** (2026-11-18, ★1, v7.5.0; raw id 14805019560): `BUG:FDGo:subscription not recognised` — Refuses paid subscription.
- **use-002-r047** (2026-11-19, ★1, v7.5.0; raw id 14809285868): `BUG:FDGo:SmartType list empty;PRICE;SWITCH-FROM:Final Draft Go:SmartType broken (seeking)` — SmartType shows nothing after rebuild; cannot edit character list; prefers old one-time-cost era.
- **use-002-r048** (2026-11-20, ★1, v7.5.0; raw id 14813104549): `UNCODED` — Complains about app icon.
- **use-002-r049** (2026-12-11, ★2, v7.5.1; raw id 14901861974): `BUG:FDGo:crash with lost work;USEFUL:Mobile app` — Works like desktop but crashes every few minutes, losing progress (7.5.1).

## use-012 — Final Draft Go (ZA) — https://apps.apple.com/za/app/id1614876398?see-all=reviews

- **use-012-r001** (2024-08-14, ★2; raw id 11608020140): `BUG:FDGo:scrolling jumps` — Cannot scroll through all pages.
- **use-012-r002** (2026-03-18, ★1; raw id 13860802186): `BUG:FDGo:FDX from desktop fails` — Cannot open Mac document on iPad.
- **use-012-r003** (2026-07-23, ★5; raw id 14340158019): `USEFUL:Mobile app` — Enthusiastic praise.

## use-016 — Final Draft 13 (Mac App Store) (AU) — https://apps.apple.com/au/app/id6450966627?see-all=reviews

- **use-016-r001** (2025-03-28, ★4; raw id 12472917049): `BUG:Final Draft (Mac):crash` — Good unless it crashes; industry-standard status means little improvement effort.
- **use-016-r002** (2025-06-27, ★1; raw id 12822226332): `BUG:Final Draft (Mac):fails to launch;PRICE;USELESS:Customer support` — Expensive, separate purchase needed for iPad, then refused to launch; no contact from company.

## use-015 — Final Draft 13 (Mac App Store) (CA) — https://apps.apple.com/ca/app/id6450966627?see-all=reviews

- **use-015-r001** (2025-05-08, ★5; raw id 12634714810): `USEFUL:Formatting/pagination;SWITCH-TO:Final Draft:needed for script editing job;PRO` — Moved from free apps to Final Draft for an editing job; says worth the money.

## use-014 — Final Draft 13 (Mac App Store) (GB) — https://apps.apple.com/gb/app/id6450966627?see-all=reviews

- **use-014-r001** (2024-07-27, ★5; raw id 11540441980): `USEFUL:Formatting/pagination` — New filmmaker: cuts out screenplay busywork.
- **use-014-r002** (2025-08-23, ★2; raw id 13052448626): `BUG:Final Draft (Mac):crash;PRICE` — Crashes every couple of minutes despite reinstalling; waste of 200 GBP.

## use-013 — Final Draft 13 (Mac App Store) (US) — https://apps.apple.com/us/app/id6450966627?see-all=reviews

- **use-013-r001** (2024-03-14, ★2; raw id 11043051529): `BUG:Final Draft (Mac):crash with Navigator open` — Crashes without warning on macOS 14.4, mostly when Navigator open; no backup.
- **use-013-r002** (2024-07-21, ★3; raw id 11519333014): `WISH:better documentation;BUG:Final Draft (Mac):scene view cannot print landscape` — Says no manual; scene tool cannot print in landscape; keeps using it.
- **use-013-r003** (2025-03-15, ★1; raw id 12423621655): `USELESS:Outline Editor/structure lanes;USELESS:Beat Board;BUG:Final Draft 13:Send Outline to Script duplicates;WISH:two-way sync between beats, outline and script;PRICE` — Paid $200; Send Outline to Script re-adds everything; beat and scene edits do not sync both ways; wants sync button.
- **use-013-r004** (2025-05-12, ★3; raw id 12649290162): `BUG:Final Draft (Mac):crash` — App closes unexpectedly while writing.
- **use-013-r005** (2026-01-08, ★1; raw id 13610244175): `BUG:Final Draft (Mac):crash on current macOS;SWITCH-FROM:Final Draft:constant crashes` — Long-time user: constant crashes, FD and Apple blame each other; recommends other software.
- **use-013-r006** (2026-03-21, ★5; raw id 13872131318): `USEFUL:Formatting/pagination;USEFUL:Notes/ScriptNotes/comments;USEFUL:Updates/upgrade policy` — FD13 the best: no thinking about formatting; marks doubts with notes; buys each new version; price like two video games.

## use-019 — Fade In (Mac) (CA) — https://apps.apple.com/ca/app/id488557039?see-all=reviews

- **use-019-r001** (2013-01-29, ★5; raw id 739633858): `BUG:Fade In (2013):format window focus;BUG:Fade In (2013):dialogue tab stalls` — Great but stalls in dialogue/character Tab, format window steals focus, hide doesn't hide page (2013).
- **use-019-r002** (2016-02-03, ★5; raw id 1327241781): `USEFUL:Performance/stability;USEFUL:PDF export;SWITCH-FROM:Final Draft:value` — Reliable, stable, all features needed; recommends over FD (2016).

## use-018 — Fade In (Mac) (GB) — https://apps.apple.com/gb/app/id488557039?see-all=reviews

- **use-018-r001** (2012-10-17, ★5; raw id 675902233): `USEFUL:Focus/distraction-free;PRICE` — Keeps it simple, uncluttered; great value (2012).
- **use-018-r002** (2014-09-27, ★5; raw id 1071168107): `SWITCH-FROM:Final Draft:expensive, cumbersome, bloated;SWITCH-FROM:Celtx:overpriced subscription;USELESS:Index cards/corkboard;USEFUL:Cloud sync/backup;WISH:live word count;USEFUL:Templates;PRICE` — Left FD (expensive, ugly, feature-bloated) and Celtx (subscription); Fade In intuitive; Dropbox sync with iPad; wants live word count, more templates (2014).

## use-017 — Fade In (Mac) (US) — https://apps.apple.com/us/app/id488557039?see-all=reviews

- **use-017-r001** (2012-04-18, ★4; raw id 566305481): `SWITCH-FROM:Final Draft:long-time user evaluating;USEFUL:Navigator/scene list;USEFUL:Focus/distraction-free;WISH:character bios linked to names;WISH:more/custom revision names;BUG:Fade In (2012):title page placement` — FD user since 2.0: likes full-screen and Navigator scene timing; wants character bios, more custom revisions; title page off (2012).
- **use-017-r002** (2012-07-22, ★5; raw id 626800829): `USEFUL:Fountain support;USEFUL:Keyboard flow (Tab/Enter);USEFUL:Word/other import;USELESS:Index cards/corkboard;USELESS:Dark mode` — Best thing Fountain support; customizable Tab/Enter; nested scene folders; dislikes dark UI; index cards weak (2012).
- **use-017-r003** (2013-03-14, ★5; raw id 769092155): `USEFUL:Templates` — Two-column (AV) template from site; best affordable two-column editor (2013).
- **use-017-r004** (2013-03-20, ★5; raw id 772622402): `USEFUL:Focus/distraction-free;SWITCH-FROM:Final Draft:inertia only` — Clean UI with every tool; FD standard due to inertia (2013).
- **use-017-r005** (2013-10-30, ★3; raw id 889363674): `BUG:Fade In (Mac App Store, 2013):open/import dialog flickers on OS X 10.9;USEFUL:Customer support` — Open/import dialog flickers on 10.9 in App Store build; developer fast and fixing.
- **use-017-r006** (2015-03-05, ★5; raw id 1163814491): `SWITCH-FROM:Final Draft:Fade In better at lower price;USEFUL:Customer support;PRICE` — Long-time FD user hooked on Fade In; low price; developer answers every email (2015).
- **use-017-r007** (2015-12-13, ★5; raw id 1299839266): `USEFUL:Customer support;PRICE` — Simple, affordable; developer replied quickly; finished first movie (2015).
- **use-017-r008** (2018-06-27, ★5; raw id 2778282777): `BUG:Fade In (2018):crash (fixed)` — Crash fixed; loves it (2018).
- **use-017-r009** (2026-02-16, ★5; raw id 13756186268): `USEFUL:FDX import/export;USEFUL:Fountain support;USEFUL:Production reports;BUG:Fade In (2026):full-screen not true macOS full screen` — Handles FDX and Fountain; clean responsive UI; production features; fullscreen not real macOS fullscreen (2026).
- **use-017-r010** (2026-03-12, ★5; raw id 13841023418): `USEFUL:Customer support;USEFUL:Focus/distraction-free` — Gets out of the way; outstanding tech support; stays after trying many apps (2026).

## use-020 — Fade In (Mac) (ZA) — https://apps.apple.com/za/app/id488557039?see-all=reviews

- **use-020-r001** (2023-04-21, ★1; raw id 9846649214): `SWITCH-FROM:Fade In:advises paying for Final Draft` — Advises paying for FD instead to avoid long-term headache (no detail, 2023).

## use-024 — WriterDuet (iOS) (AU) — https://apps.apple.com/au/app/id1237820649?see-all=reviews

- **use-024-r001** (2018-04-07, ★5; raw id 2393479618): `USEFUL:Mobile app` — Easier than browser for WD account.
- **use-024-r002** (2019-03-20, ★5; raw id 3905625683): `USEFUL:Real-time collaboration` — Writing a project with a friend.
- **use-024-r003** (2019-03-24, ★4; raw id 3919578389): `USEFUL:Cloud sync/backup;WISH:layout for newer devices` — Likes cross-device cloud sync; wants layout for newer devices (2019).
- **use-024-r004** (2020-06-23, ★4; raw id 6110995729): `USEFUL:Templates;BUG:WriterDuet iOS:slow on poor connection;WISH:full offline mode` — Best for documentaries (multi-column); lag/errors on slow internet; wants on-device offline mode (2020).
- **use-024-r005** (2021-04-09, ★1; raw id 7201446320): `BUG:WriterDuet iOS:login fails` — Cannot get past email login on iPad though web works (2021).
- **use-024-r006** (2024-07-18, ★5; raw id 11505327038): `USEFUL:Formatting/pagination` — Works well; school media arts.
- **use-024-r007** (2024-07-23, ★5; raw id 11524607156): `USEFUL:Formatting/pagination` — Beginner: fills in fiddly settings; faster writing.
- **use-024-r008** (2024-07-23, ★5; raw id 11524613013): `UNCODED` — Generic praise.
- **use-024-r009** (2025-01-04, ★1; raw id 12145606203): `BUG:WriterDuet:script deleted from account` — Long screenplay suddenly deleted from account (2025).
- **use-024-r010** (2025-03-22, ★5; raw id 12449794694): `USEFUL:Notes/ScriptNotes/comments;USEFUL:Real-time collaboration;PRICE` — Intuitive; many note and collaboration functions; free.

## use-023 — WriterDuet (iOS) (CA) — https://apps.apple.com/ca/app/id1237820649?see-all=reviews

- **use-023-r001** (2022-02-26, ★1; raw id 8397045010): `BUG:WriterDuet iOS:sign-in hangs` — Sign-in hangs forever (2022).
- **use-023-r002** (2022-02-27, ★2; raw id 8403347574): `BUG:WriterDuet:autosave/history lost work;USELESS:Version history/backups` — Lost much work; distrusts autosave/history timeline (2022).
- **use-023-r003** (2022-03-04, ★2; raw id 8419129242): `SWITCH-FROM:Celtx:app crashing;SWITCH-TO:WriterDuet:free features;BUG:WriterDuet iOS:UI freeze` — Left Celtx for crashes; WriterDuet freezes touch input (2022).
- **use-023-r004** (2022-03-11, ★2; raw id 8444461209): `BUG:WriterDuet iOS:bold applies to whole line` — Bolding one word bolds the whole dialogue line; many QoL issues (2022).
- **use-023-r005** (2022-09-05, ★1; raw id 9054215398): `BUG:WriterDuet iOS:typing lag;BUG:WriterDuet iOS:autocorrect erases last character` — Typing slowdowns; autocorrect erases last character (2022).
- **use-023-r006** (2022-10-16, ★1; raw id 9191469831): `BUG:WriterDuet iOS:frozen after update` — Frozen after update (2022).
- **use-023-r007** (2023-01-12, ★2; raw id 9499753102): `BUG:WriterDuet iOS:stuck on launch screen after update` — Stuck on blue splash after update; worse on iPhone than iPad (2023).
- **use-023-r008** (2025-07-13, ★5; raw id 12887055555): `PRICE` — Free plan limited to 3 scripts; wants unlimited/lower price.
- **use-023-r009** (2026-04-19, ★5; raw id 13974750626): `USEFUL:Text-to-speech/table read;BUG:WriterDuet iOS:glitchy` — Long-time user; AI voices for read-through work well; app glitchier than desktop (2026).
- **use-023-r010** (2026-06-12, ★3; raw id 14174910556): `PRICE` — Three-script limit annoying (2026).

## use-022 — WriterDuet (iOS) (GB) — https://apps.apple.com/gb/app/id1237820649?see-all=reviews

- **use-022-r001** (2017-08-10, ★5; raw id 1720748961): `USEFUL:Web app;USEFUL:Keyboard flow (Tab/Enter);PRICE` — Basic but easy; browser-based for travel; free with paid desktop (2017).
- **use-022-r002** (2024-10-16, ★3; raw id 11841622073): `PRICE` — Layout better than FD but full features cost more than FD long term (2024).
- **use-022-r003** (2024-11-02, ★1; raw id 11902749598): `BUG:WriterDuet:password reset email not received` — Cannot log in; reset email never arrives (2024).
- **use-022-r004** (2025-03-24, ★1; raw id 12456933135): `BUG:WriterDuet iOS:UI does not fit phone;BUG:WriterDuet iOS:old files do not load` — Premium payer: tools unusable in portrait, old files won't load (2025).
- **use-022-r005** (2025-05-03, ★1; raw id 12614245492): `BUG:WriterDuet iOS:never loads` — Blank loading screen (2025).
- **use-022-r006** (2025-05-11, ★5; raw id 12644483846): `BUG:WriterDuet iOS:cannot create documents` — Cannot create new documents: 'unavailable in account' (2025).
- **use-022-r007** (2025-06-19, ★5; raw id 12792476065): `USEFUL:Formatting/pagination;USEFUL:PDF export;USEFUL:Performance/stability` — First-time filmmaker: free, reliable, works offline, easy PDF, teaches formatting.
- **use-022-r008** (2026-07-16, ★1; raw id 14311957259): `UNCODED` — Doesn't work (no detail).
- **use-022-r009** (2026-07-24, ★5; raw id 14342226487): `USEFUL:Real-time collaboration;USEFUL:Formatting/pagination;PRICE;WISH:auto-bold scene headings` — Plus tier best value (collab, unlimited projects); intuitive (2026).
- **use-022-r010** (2026-08-21, ★1; raw id 14456326917): `BUG:WriterDuet:script vanished (data loss)` — Script vanished; lost 6 un-backed-up pages; support could not recover (2026).

## use-021 — WriterDuet (iOS) (US) — https://apps.apple.com/us/app/id1237820649?see-all=reviews

- **use-021-r001** (2024-09-26, ★3; raw id 11766913559): `USEFUL:Templates;BUG:WriterDuet iOS:paste from Google Docs` — Great formatting tools/templates; pasting from Google Docs hard; performance weak (2024).
- **use-021-r002** (2025-05-08, ★4; raw id 12632456943): `BUG:WriterDuet iOS:deleted words persist;WISH:offline import/export` — Deleted words reappear; no offline import/export (2025).
- **use-021-r003** (2025-06-09, ★1; raw id 12756016607): `BUG:WriterDuet:account locked after email loss;USELESS:Customer support` — Lost email access; support refused identity proof; locked out of project (2025).
- **use-021-r004** (2025-07-23, ★3; raw id 12928400229): `BUG:WriterDuet iOS:cursor jumps pages on tap` — Tap to edit jumps 2-3 pages (dev: caching) (2025).
- **use-021-r005** (2025-08-10, ★4; raw id 13000155904): `BUG:WriterDuet iOS:paste adds lines/crash` — Paste adds extra lines or kicks out of app (2025).
- **use-021-r006** (2025-08-11, ★4; raw id 13001231637): `WISH:drag-and-drop index cards on mobile;USEFUL:Index cards/corkboard` — Wants drag cards on iPhone/iPad like desktop; dev confirms cards not editable on mobile (2025).
- **use-021-r007** (2026-01-08, ★4; raw id 13607429807): `USEFUL:Formatting/pagination;SWITCH-FROM:Final Draft:prefers WriterDuet` — Focus on story not formatting; prefers over Final Draft (2026).
- **use-021-r008** (2026-03-07, ★2; raw id 13824598567): `BUG:WriterDuet iOS:sync stale (lost work)` — Phone app not updating from cloud, past data loss; stopped using phone app (2026).
- **use-021-r009** (2026-03-23, ★2; raw id 13878728420): `BUG:WriterDuet iOS:lag;BUG:WriterDuet iOS:cursor jumps pages on tap` — iPhone app and mobile browser laggy, stale, cursor jumps (2026).
- **use-021-r010** (2026-06-01, ★4; raw id 14132913260): `WISH:search in mobile app;BUG:WriterDuet iOS:lag on scroll` — Wants search bar; laggy scroll/tap (2026).

## use-028 — Arc Studio (iOS) (AU) — https://apps.apple.com/au/app/id1502887007?see-all=reviews

- **use-028-r001** (2021-11-30, ★1; raw id 8081023174): `UNCODED` — Could not get past terms of service (no detail).
- **use-028-r002** (2022-02-21, ★5; raw id 8380667753): `UNCODED` — Generic praise.
- **use-028-r003** (2023-01-04, ★2; raw id 9471751196): `PRICE;WISH:beat sheet on mobile` — Desktop great; premium features such as beat sheets unavailable in the app (2023).
- **use-028-r004** (2023-03-01, ★1; raw id 9667152286): `PRICE` — Paid $50 but must pay more for basic features (2023).
- **use-028-r005** (2024-07-23, ★1; raw id 11524557686): `BUG:Arc Studio iOS:error starting app` — 'Error starting app' after it had worked (2024).
- **use-028-r006** (2025-01-04, ★2; raw id 12143809465): `BUG:Arc Studio iOS:glitchy` — Desktop loved; iPhone app glitchy (2025).

## use-027 — Arc Studio (iOS) (CA) — https://apps.apple.com/ca/app/id1502887007?see-all=reviews

- **use-027-r001** (2022-04-20, ★5; raw id 8585665813): `USEFUL:Customer support;USEFUL:Mobile app` — Handy for editing on phone; support quick (2022).
- **use-027-r002** (2024-07-21, ★1; raw id 11518545183): `BUG:Arc Studio iOS:repeated crashes;USELESS:Customer support` — Crashed repeatedly; support ghosted; missed deadline (2024).
- **use-027-r003** (2024-08-15, ★1; raw id 11613333760): `PRICE` — App requires payment; free use is browser only (2024).

## use-026 — Arc Studio (iOS) (GB) — https://apps.apple.com/gb/app/id1502887007?see-all=reviews

- **use-026-r001** (2021-01-26, ★5; raw id 6917021723): `USEFUL:Mobile app;USEFUL:Performance/stability;WISH:folders for scripts` — Feels like desktop, fast; folders missing (dev: coming) (2021).
- **use-026-r002** (2022-09-17, ★1; raw id 9094155840): `PRICE` — Says app cons users into signing up (2022).
- **use-026-r003** (2024-08-22, ★1; raw id 11640481219): `PRICE;BUG:Arc Studio iOS:free browser app unsupported on iPad` — Free browser route loops to 'browser not supported' on iPad; cannot reach work (2024).
- **use-026-r004** (2024-10-20, ★4; raw id 11853068585): `USEFUL:Outline Editor/structure lanes;SWITCH-FROM:Final Draft Go:cannot view structure;WISH:Tagging/breakdown;WISH:Text-to-speech/table read;WISH:version history info` — Better than FD Go: can view story structure; lacks breakdown and table read (2024).
- **use-026-r005** (2025-01-20, ★1; raw id 12209346248): `PRICE;BUG:Arc Studio:Safari unsupported for free tier` — Update put app behind subscription; free browser tier rejects Safari; cannot view own drafts (2025).
- **use-026-r006** (2025-03-02, ★5; raw id 12373664769): `USEFUL:Performance/stability` — Works well, stable (2025).

## use-025 — Arc Studio (iOS) (US) — https://apps.apple.com/us/app/id1502887007?see-all=reviews

- **use-025-r001** (2022-02-13, ★2; raw id 8349318528): `PRICE;BUG:Arc Studio iOS:glitches and crashes after pricing change` — Free app became $70-90/yr; glitches every few lines, crashes (2022).
- **use-025-r002** (2022-03-23, ★1; raw id 8485422169): `PRICE;USELESS:PDF export` — Free tier: watermark on PDF, two scripts; $100/yr too much; suggests Google Docs workaround (2022).
- **use-025-r003** (2022-08-05, ★2; raw id 8948404302): `PRICE;BUG:Arc Studio:browser shows half of script` — After trial forced to browser which shows half the work (2022).
- **use-025-r004** (2023-04-19, ★4; raw id 9838021194): `PRICE;BUG:Arc Studio iOS:context menu unreliable;BUG:Arc Studio iOS:page breaks inconsistent and hide text;WISH:Outline Editor/structure lanes on mobile;WISH:Character tools on mobile` — Pro ~$100/yr twice; iPhone buggy; page-break view breaks; beat outliner and character/location builder absent on mobile (2023).
- **use-025-r005** (2023-11-03, ★2; raw id 10545761778): `BUG:Arc Studio:UI bouncing/jumping;BUG:Arc Studio iOS:text too small;BUG:Arc Studio iOS:comment navigation broken` — Text tiny on Pro Max; UI elements jump; nav moves 2 pages; comments nav does nothing; Mac also bouncy (2023).
- **use-025-r006** (2025-03-17, ★5; raw id 12429538137): `USEFUL:Real-time collaboration;USEFUL:Focus/distraction-free;USEFUL:Version history/backups;USEFUL:Beat Board;USEFUL:Customer support;PRO` — Feature writer: Google-Docs-like collaboration, minimal UI, versioning/branching like GitHub, beat sheet drag-and-drop moves script (2025).
- **use-025-r007** (2025-04-22, ★5; raw id 12573456126): `USEFUL:Version history/backups;USEFUL:Cloud sync/backup;SWITCH-FROM:Final Draft:Arc ecosystem better;BUG:Arc Studio iOS:some bugs` — Snapshots and browser/app/cloud ecosystem; much better than FD; iOS bugs (2025).
- **use-025-r008** (2025-07-01, ★5; raw id 12837571030): `USEFUL:Focus/distraction-free;USEFUL:Notes/ScriptNotes/comments;USEFUL:Updates/upgrade policy;SWITCH-FROM:Final Draft:challenger;WISH:page view on iOS;PRO` — Pro since 2007: closest challenger to FD; stable, beautiful; Stash used constantly; weekly updates; wants page view on iOS (2025).
- **use-025-r009** (2025-07-19, ★5; raw id 12911321933): `USEFUL:Character tools;USEFUL:Version history/backups;USEFUL:Writing goals/stats;USEFUL:FDX import/export;USEFUL:Fountain support;USEFUL:Outline Editor/structure lanes;SWITCH-FROM:Final Draft Go:watered down` — Outline beside script; character bios, locations, arcs; character arc timeline; snapshots; goals; writes FDX/Fountain (2025).
- **use-025-r010** (2025-08-05, ★2; raw id 12980217523): `PRICE;SWITCH-FROM:Arc Studio:free tier cut to 2 scripts;SWITCH-FROM:WriterDuet:free tier limit` — Aspiring writer: free tier browser-only, two scripts; previously left WriterDuet for same reason (2025).

## use-032 — Highland Pro (AU) — https://apps.apple.com/au/app/id6612007609?see-all=reviews

- **use-032-r001** (2025-09-09, ★5; raw id 13115409648): `USEFUL:Focus/distraction-free;USEFUL:Notes/ScriptNotes/comments` — Emerging writer: The Shelf and in-app lookup keep focus; beautiful (2025).
- **use-032-r002** (2026-11-14, ★5; raw id 14791405831): `PRICE` — Still best but wants pay-once pricing back (2026).

## use-031 — Highland Pro (CA) — https://apps.apple.com/ca/app/id6612007609?see-all=reviews

- **use-031-r001** (2025-03-05, ★5; raw id 12382817120): `PRICE;USEFUL:Focus/distraction-free;USEFUL:Mobile app` — Dislikes subscription, but new features and iOS keep it most distraction-free (2025).
- **use-031-r002** (2025-03-05, ★5; raw id 12385157647): `USEFUL:Cloud sync/backup;USEFUL:Mobile app` — Lookup feature a game changer; cross-platform sync (2025).
- **use-031-r003** (2025-03-14, ★4; raw id 12418250942): `USEFUL:Focus/distraction-free;USEFUL:Cloud sync/backup` — Simple, lets me focus; iPad integration (2025).
- **use-031-r004** (2025-03-21, ★5; raw id 12446586626): `UNCODED` — Likes free trial.
- **use-031-r005** (2025-03-30, ★5; raw id 12483953612): `USEFUL:Mobile app;PRICE` — Best mobile screenwriting app after trying all; pricing iffy (2025).
- **use-031-r006** (2025-04-29, ★1; raw id 12600895925): `BUG:Highland Pro iOS:crash while typing (lost work)` — Crashes while typing, losing progress (2025).
- **use-031-r007** (2026-11-25, ★1; raw id 14831614172): `BUG:Highland Pro:FDX import unclear;USELESS:Keyboard flow (Tab/Enter);SWITCH-TO:Final Draft:back after trial` — Cannot find FDX import; pasted script unformatted; no element prompts; back to FD (2026).

## use-030 — Highland Pro (GB) — https://apps.apple.com/gb/app/id6612007609?see-all=reviews

- **use-030-r001** (2025-03-14, ★1; raw id 12418319452): `BUG:Highland Pro iPad:no character autocomplete;USEFUL:Customer support` — iPad version lacks character name autofill; no themes; support responsive (2025).
- **use-030-r002** (2025-04-15, ★3; raw id 12545406644): `PRICE;SWITCH-FROM:Highland Pro:back to Highland 2` — Long-time Highland 2 user: changes too small for subscription; buggy; back to Highland 2 (2025).
- **use-030-r003** (2025-05-05, ★5; raw id 12622634300): `BUG:Highland Pro:iCloud sync opens older version` — iCloud opens older version on iPhone; reverted file unusable; recreated files (2025).
- **use-030-r004** (2025-06-18, ★2; raw id 12788452404): `BUG:Highland Pro:crash` — Keeps crashing (2025).
- **use-030-r005** (2025-10-19, ★1; raw id 13284488409): `PRICE` — Just wants your money (no detail).
- **use-030-r006** (2025-12-31, ★2; raw id 13577777379): `BUG:Highland Pro iOS:iCloud sync not seamless;BUG:Highland Pro iOS:text wiped (data loss)` — Sync between devices weak; lost entire chapters three times (2025).
- **use-030-r007** (2026-03-10, ★5; raw id 13833671346): `SWITCH-FROM:Final Draft:sluggish, bloated;SWITCH-TO:Highland:focus;USEFUL:Focus/distraction-free;USEFUL:Mobile app;USEFUL:Cloud sync/backup` — Left FD (sluggish, unwanted features, mobile cost/unreliable); Highland gets out of the way; iCloud mobile smooth (2026).
- **use-030-r008** (2026-11-07, ★3; raw id 14761406155): `PRICE;SWITCH-FROM:Highland:subscription` — Promised one-time purchase now subscription; will use competitors (2026).

## use-029 — Highland Pro (US) — https://apps.apple.com/us/app/id6612007609?see-all=reviews

- **use-029-r001** (2025-05-08, ★4; raw id 12634920910): `USEFUL:Formatting/pagination;USEFUL:Focus/distraction-free` — Formats without tabbing; frees creativity (2025).
- **use-029-r002** (2025-05-21, ★2; raw id 12682576788): `BUG:Highland Pro:subscription lockout;BUG:Highland Pro:typing lag on long scripts;BUG:Highland Pro:image insertion;BUG:Highland Pro:crash with lost work;USEFUL:Notes/ScriptNotes/comments` — Locked out as unpaid, no restore button; lag on long scripts; image bugs; crashes; likes #, =, [[ ]] organizing (2025).
- **use-029-r003** (2025-07-03, ★2; raw id 12847196064): `PRICE;USEFUL:FDX import/export` — Early adopter/teacher: Pro adds little over Highland 2; $60/yr too high (2025).
- **use-029-r004** (2025-07-09, ★4; raw id 12871189986): `BUG:Highland Pro:FDX conversion corrupts apostrophes;SWITCH-FROM:Final Draft:Highland better;USEFUL:Formatting/pagination` — Switched from FD; FDX round-trip mangles apostrophes; warns collaborators on FD (2025).
- **use-029-r005** (2025-08-18, ★3; raw id 13032295928): `BUG:Highland Pro:Shelf contents disappear;BUG:Highland Pro:notes vanish (lost work);BUG:Highland Pro:stage play PDF formatting` — Shelf contents and inline notes vanish; lost work; stage-play PDF ugly (2025).
- **use-029-r006** (2025-08-28, ★3; raw id 13068563331): `PRICE` — Subscription without early-adopter pricing (2025).
- **use-029-r007** (2025-09-28, ★5; raw id 13193833148): `USEFUL:Fountain support;USEFUL:Customer support` — Clean, snappy; plain-text Fountain files (2025).
- **use-029-r008** (2026-01-15, ★3; raw id 13634732173): `PRICE;USELESS:feature bloat (fear)` — Beta-era user fears subscription forces bloat; prefers paying once for stability (2026).
- **use-029-r009** (2026-04-30, ★2; raw id 14013595474): `SWITCH-FROM:Final Draft:crashes;SWITCH-TO:Final Draft:back after Highland;USELESS:Keyboard flow (Tab/Enter);USELESS:plain-text editing view;BUG:Highland Pro:instability after macOS update` — Left FD for crashes; Highland's no-Tab markup no better; dislikes plain-text view; bold/italic hotkeys fail; unstable after macOS update; back to FD (2026).
- **use-029-r010** (2026-07-03, ★4; raw id 14255788948): `BUG:Highland Pro iOS:cursor jumps;WISH:document library;WISH:full-screen on iPhone;USEFUL:Version history/backups;USEFUL:Notes/ScriptNotes/comments` — iPhone cursor jumps; no library or fullscreen; likes version tracking, notes, themes (2026).

## use-035 — Slugline 2 (Mac) (CA) — https://apps.apple.com/ca/app/id1483507254?see-all=reviews

- **use-035-r001** (2021-08-26, ★5; raw id 7737996966): `USEFUL:Beat Board` — Includes Blake Snyder beat sheet (2021).

## use-034 — Slugline 2 (Mac) (GB) — https://apps.apple.com/gb/app/id1483507254?see-all=reviews

- **use-034-r001** (2020-05-06, ★1; raw id 5910673204): `PRICE` — Charged for app then paid upgrade (2020).
- **use-034-r002** (2020-11-13, ★1; raw id 6640721577): `PRICE` — Paid upgrade a con (2020).
- **use-034-r003** (2021-01-30, ★5; raw id 6932027001): `USEFUL:Formatting/pagination` — Long-time user; most intuitive; v2 worth it (2021).
- **use-034-r004** (2021-02-18, ★1; raw id 7009817197): `PRICE` — Free version turns text red after few pages (2021).
- **use-034-r005** (2021-04-19, ★4; raw id 7241089733): `PRICE` — Lightweight and cheap vs 'that big other app' (2021).

## use-033 — Slugline 2 (Mac) (US) — https://apps.apple.com/us/app/id1483507254?see-all=reviews

- **use-033-r001** (2020-05-07, ★1; raw id 5914709558): `PRICE;USELESS:Updates/upgrade policy` — Paid upgrade unfair; v1 got little service (2020).
- **use-033-r002** (2020-05-08, ★1; raw id 5919973687): `BUG:Slugline 1 iOS:file corruption;PRICE;USELESS:Story Map/timeline;USEFUL:Index cards/corkboard;SWITCH-FROM:Slugline:to Scrivener or Fade In` — Slugline 1 iOS corrupted files; paid upgrade; timeline unattractive, non-essential; cannot change fonts; recommends Scrivener/Fade In (2020).
- **use-033-r003** (2020-05-09, ★4; raw id 5925185073): `USEFUL:Formatting/pagination;USEFUL:Story Map/timeline;USEFUL:Notes/ScriptNotes/comments` — Auto Fountain formatting; timeline and coloured notes helpful; fair upgrade (2020).
- **use-033-r004** (2020-05-16, ★1; raw id 5954045532): `PRICE;SWITCH-TO:Highland:upgrade price` — $40 upgrade outrageous; considering Highland 2 (2020).
- **use-033-r005** (2020-05-22, ★5; raw id 5980985885): `USEFUL:Formatting/pagination;SWITCH-FROM:Highland:double Return between elements` — Back from Highland 2; auto-formatting is the reason to use a screenwriting app; Highland needs double Return (2020).
- **use-033-r006** (2020-06-26, ★5; raw id 6122827434): `USEFUL:Focus/distraction-free;WISH:typewriter mode;WISH:focus mode` — Still uses FD but Slugline less stodgy for drafting; wants typewriter/focus mode (2020).
- **use-033-r007** (2020-07-27, ★5; raw id 6246119648): `USEFUL:Script compare;USEFUL:Story Map/timeline;USEFUL:Notes/ScriptNotes/comments;USEFUL:Dark mode` — Live Compare replaces side-by-side draft comparison; timeline handy; colour-coded notes; dark mode (2020).
- **use-033-r008** (2021-07-29, ★1; raw id 7629490595): `PRICE` — Paid v1, asked to pay again (2021).
- **use-033-r009** (2022-08-15, ★4; raw id 8982480200): `USEFUL:Fountain support;USEFUL:Focus/distraction-free` — Minimalist, future-proof Fountain (2022).
- **use-033-r010** (2023-05-05, ★3; raw id 9895440679): `BUG:Slugline 2 Mac:freeze/crash` — Freezes and crashes within 10 minutes (2023).

## use-039 — Slugline (iOS) (AU) — https://apps.apple.com/au/app/id1217359226?see-all=reviews

- **use-039-r001** (2018-11-09, ★4; raw id 3399729895): `WISH:typewriter mode;BUG:Slugline iOS:occasional crash` — Wants typewriter mode; crashed once or twice (2018).
- **use-039-r002** (2019-12-10, ★3; raw id 5254120713): `BUG:Slugline iOS:predictive text splits words` — Predictive text breaks words/apostrophes (2019).
- **use-039-r003** (2020-05-21, ★3; raw id 5975418634): `BUG:Slugline iOS:export/share fails on iPad Pro` — Export/share not working on iPad Pro (2020).
- **use-039-r004** (2024-12-13, ★1; raw id 12059390359): `BUG:Slugline iOS:sync fails;BUG:Slugline iOS:cannot open new screenplay` — No sync between devices; cannot open new screenplay (2024).

## use-038 — Slugline (iOS) (CA) — https://apps.apple.com/ca/app/id1217359226?see-all=reviews

- **use-038-r001** (2019-10-26, ★5; raw id 5020878016): `USEFUL:Cloud sync/backup` — Easy; iCloud sync; used for comics (2019).
- **use-038-r002** (2020-02-13, ★4; raw id 5526468014): `BUG:Slugline iOS:bugs interrupt flow` — Good for quick edits; bugs/missing features (2020).
- **use-038-r003** (2023-11-05, ★1; raw id 10553951694): `BUG:Slugline iOS:crash every 2 minutes;USELESS:Customer support` — Crashes within 2 minutes; no support reply (2023).
- **use-038-r004** (2024-09-02, ★1; raw id 11681814232): `UNCODED` — Insult, no detail.
- **use-038-r005** (2024-12-31, ★1; raw id 12128935838): `USELESS:Customer support` — Unclear if broken; web page gone (2024).
- **use-038-r006** (2026-01-04, ★2; raw id 13595356293): `BUG:Slugline iOS:buggy after updates` — Buggy after updates (2026).
- **use-038-r007** (2026-10-26, ★5; raw id 14714848491): `PRICE` — Incredible value (2026).

## use-037 — Slugline (iOS) (GB) — https://apps.apple.com/gb/app/id1217359226?see-all=reviews

- **use-037-r001** (2018-05-07, ★4; raw id 2516647840): `BUG:Slugline iOS 1.1:crash every 10 min (dev fix 1.1.1);USEFUL:Fountain support;WISH:rearrange scenes in outline;WISH:document search` — Crashes every 10 minutes (iPhone X); wants scene rearranging in outline and search (2018).
- **use-037-r002** (2018-11-02, ★1; raw id 3373635951): `BUG:Slugline iOS:iCloud folder not syncing;WISH:drag scenes in outline` — iCloud folder never appears on Mac; support suggested Dropbox; scene dragging promised for ages (2018).
- **use-037-r003** (2020-02-04, ★2; raw id 5487483577): `BUG:Slugline iOS:crash on open (lost work);USELESS:Customer support` — Crash on every open; lost commute writing; no reply (2020).
- **use-037-r004** (2020-08-12, ★5; raw id 6309791865): `USEFUL:Mobile app` — Phone writing enabled finishing a script (2020).
- **use-037-r005** (2020-08-31, ★3; raw id 6381067181): `BUG:Slugline iOS:crash several times an hour (lost changes);USEFUL:Fountain support` — Unstable, loses changes; Highland compatibility liked (2020).
- **use-037-r006** (2022-10-04, ★5; raw id 9149135148): `USEFUL:Mobile app` — Best iOS screenwriting app after trying all (2022).
- **use-037-r007** (2025-06-12, ★4; raw id 12763917342): `BUG:Slugline iOS:keyboard toolbar disappears` — Keyboard toolbar vanishes; needs restart (2025).
- **use-037-r008** (2026-09-01, ★5; raw id 14498207281): `USEFUL:Formatting/pagination;PRICE;SWITCH-FROM:Final Draft:cheaper Slugline` — Auto-formatting works; cheap vs FD/Fade In (2026).
- **use-037-r009** (2026-10-13, ★4; raw id 14660772607): `BUG:Slugline iOS:written words disappear` — Written words disappear (2026).
- **use-037-r010** (2026-11-20, ★3; raw id 14810769891): `WISH:foldable/Duo support` — Awkward on Duo (2026).

## use-036 — Slugline (iOS) (US) — https://apps.apple.com/us/app/id1217359226?see-all=reviews

- **use-036-r001** (2017-11-08, ★5; raw id 1904845010): `USEFUL:Fountain support;USEFUL:Formatting/pagination;USEFUL:Outline Editor/structure lanes` — Formats as you type, clean UI, easy outline on iPad (2017).
- **use-036-r002** (2018-01-13, ★1; raw id 2085297724): `BUG:Slugline iOS:crash every 5 min (lost text);USELESS:SmartType/autocomplete (missing);PRO` — TV writer: crashes deleting last paragraph; no character-name recall (2018).
- **use-036-r003** (2019-05-15, ★2; raw id 4151558215): `BUG:Slugline iOS:cursor jumps to top` — After update cursor jumps to top, page blank; back to laptop (2019).
- **use-036-r004** (2023-12-11, ★5; raw id 10683547267): `USEFUL:Focus/distraction-free;USEFUL:Fountain support;PRICE` — Distraction-free on iPad; no subscription (2023).
- **use-036-r005** (2023-12-26, ★2; raw id 10748048138): `BUG:Slugline iOS:crash 4-5 times/hour` — Crashes hourly; autosave limits loss (2023).
- **use-036-r006** (2024-03-22, ★3; raw id 11070760929): `BUG:Slugline iOS:sync creates duplicate copies` — Changes saved as separate copies, versions pile up (2024).
- **use-036-r007** (2024-05-09, ★1; raw id 11249722135): `BUG:Slugline iOS:crash on new file` — Crash creating new file (2024).
- **use-036-r008** (2024-05-31, ★1; raw id 11327762113): `USELESS:Keyboard flow (Tab/Enter);PRICE` — Return-key element flow needs backtracking; not intuitive (2024).
- **use-036-r009** (2024-08-12, ★1; raw id 11602783270): `BUG:Slugline iOS:crash on new project` — Crashes on new project (2024).
- **use-036-r010** (2025-11-05, ★1; raw id 13358918883): `BUG:Slugline iOS:outline and lines disappear (data loss)` — Outline chunk and script lines disappeared; old bugs unfixed (2025).

## use-041 — Beat (iOS) (GB) — https://apps.apple.com/gb/app/id6458740044?see-all=reviews

- **use-041-r001** (2024-06-23, ★5; raw id 11412599090): `PRICE;USEFUL:Mobile app` — Far better than other script apps; very cheap (2024).
- **use-041-r002** (2024-06-24, ★5; raw id 11419080487): `USEFUL:Focus/distraction-free` — Simple, small, no setup (2024).
- **use-041-r003** (2024-07-18, ★4; raw id 11507085472): `PRICE;WISH:movable index cards on mobile` — Better than FD/Slugline; index cards cannot be moved on iOS (2024).
- **use-041-r004** (2025-02-07, ★5; raw id 12281793839): `USEFUL:Mobile app` — Best on iOS (2025).
- **use-041-r005** (2025-02-24, ★5; raw id 12349098346): `PRICE;USEFUL:Mobile app` — Works with Magic Keyboard without subscription (2025).
- **use-041-r006** (2025-03-11, ★5; raw id 12409717815): `USEFUL:Fountain support;USEFUL:FDX import/export;USEFUL:Mobile app;PRICE` — Edits files from Fade In etc. on mobile; file-over-app; open source, cheap (2025).
- **use-041-r007** (2025-08-24, ★5; raw id 13054513281): `SWITCH-FROM:Final Draft:Beat does everything needed;USEFUL:Customer support;USEFUL:Fountain support;PRICE` — Works flawlessly on iPad; free Mac version; plugins; won't go back to FD (2025).
- **use-041-r008** (2025-12-19, ★5; raw id 13529257109): `USEFUL:Mobile app;USEFUL:Customer support` — Writes more on phone; bugs fixed quickly (2025).
- **use-041-r009** (2025-12-22, ★5; raw id 13541735310): `UNCODED` — Generic praise.

## use-040 — Beat (iOS) (US) — https://apps.apple.com/us/app/id6458740044?see-all=reviews

- **use-040-r001** (2024-05-17, ★5; raw id 11276035441): `SWITCH-FROM:Final Draft:buggy on iPad;USEFUL:Fountain support;PRO` — Professional writer: FD buggy on iPad; Beat lean, fast, no lock-in (2024).
- **use-040-r002** (2024-06-18, ★3; raw id 11396370424): `WISH:Google Drive support` — Only iCloud; collaborators on Google Drive (2024).
- **use-040-r003** (2025-03-12, ★5; raw id 12409918052): `PRICE;SWITCH-FROM:Highland:subscription` — Does what Highland Pro does without subscription (2025).
- **use-040-r004** (2025-06-09, ★5; raw id 12754194796): `USEFUL:Mobile app;PRICE` — Finally a good iPad screenwriting app; no subscription (2025).
- **use-040-r005** (2025-10-20, ★4; raw id 13289433833): `SWITCH-FROM:Final Draft:clunky;BUG:Beat iOS:section markers missing in PDF;WISH:recency-sorted scene-heading autocomplete` — Less clunky than FD; section markers not in PDF (2025).
- **use-040-r006** (2025-12-28, ★4; raw id 13565217691): `WISH:notes attached to paragraph/section;WISH:visual hierarchy of linked episodes;WISH:logline and synopsis fields` — Wants per-section notes, visual diagram linking episodes, separate logline/synopsis fields (2025).
- **use-040-r007** (2026-03-16, ★5; raw id 13852524743): `SWITCH-FROM:Final Draft:cloud-based changes;USEFUL:Cloud sync/backup;PRICE;WISH:hide markup on iOS` — Prefers Beat over FD's cloud direction; iCloud cross-device; wants hidden markup on iOS (2026).
- **use-040-r008** (2026-05-11, ★5; raw id 14053826605): `PRICE;USEFUL:Mobile app` — Simple; free on Mac (2026).
- **use-040-r009** (2026-08-10, ★5; raw id 14408612022): `USEFUL:Mobile app` — Drafts scripts/outlines on the go (2026).
- **use-040-r010** (2026-10-06, ★5; raw id 14632518452): `USEFUL:Fountain support;WORKAROUND:GitHub to sync scripts;WISH:more sync options` — Uses phone on set for notes; syncs via GitHub (2026).

## use-045 — Save the Cat! (iOS) (AU) — https://apps.apple.com/au/app/id1495073895?see-all=reviews

- **use-045-r001** (2021-05-18, ★1; raw id 7353837893): `USELESS:Mobile app` — Clunky; only good for jotting ideas in meetings (2021).
- **use-045-r002** (2022-10-06, ★5; raw id 9155777198): `USEFUL:Images;USEFUL:Index cards/corkboard` — Adding photos to the board makes script come alive (2022).
- **use-045-r003** (2023-12-22, ★5; raw id 10732768882): `USEFUL:Beat Board;USEFUL:Outline Editor/structure lanes` — Save the Cat outline helps break down structural elements (2023).

## use-044 — Save the Cat! (iOS) (CA) — https://apps.apple.com/ca/app/id1495073895?see-all=reviews

- **use-044-r001** (2020-06-26, ★2; raw id 6125658622): `PRICE` — Paid for previous app, must pay again (2020).
- **use-044-r002** (2020-08-11, ★1; raw id 6306870105): `PRICE;WISH:Mac app with sync` — No Mac app; won't pay twice (2020).
- **use-044-r003** (2020-09-19, ★3; raw id 6446433931): `BUG:Save the Cat iOS:no autosave (lost scenes)` — Lost two scenes when iPad died; manual save only (2020).
- **use-044-r004** (2020-09-21, ★5; raw id 6450882632): `USEFUL:Customer support` — Support gave promo code to migrate from older version (2020).
- **use-044-r005** (2021-08-20, ★1; raw id 7715717786): `BUG:Save the Cat iOS:stuck in beat text field` — Gets stuck in beat field on iPhone 12 Pro (2021).

## use-043 — Save the Cat! (iOS) (GB) — https://apps.apple.com/gb/app/id1495073895?see-all=reviews

- **use-043-r001** (2020-08-11, ★3; raw id 6306745800): `PRICE` — Method great; full access too expensive; wants book-buyers access (2020).
- **use-043-r002** (2020-10-09, ★3; raw id 6517503646): `USEFUL:Beat Board;USEFUL:Cloud sync/backup;BUG:Save the Cat:crash/not saving;WISH:true zoomable board on tablet` — Syncs with desktop and Final Draft; crashes and loses boards; wants a real pinch-zoom board on tablet (2020).
- **use-043-r003** (2021-02-10, ★3; raw id 6977883200): `PRICE;BUG:Save the Cat iOS:crash` — Paid £28 then asked £20 for new app; old app crashed (2021).
- **use-043-r004** (2023-05-14, ★1; raw id 9926217287): `BUG:Save the Cat:iPad-desktop sync fails` — iPad project will not sync to Pro desktop; account confusion (2023).
- **use-043-r005** (2023-05-23, ★2; raw id 9956996834): `SWITCH-FROM:Final Draft Go:did not work;BUG:Save the Cat iOS:crash every 10-15 min` — Tried because FD app did not work; this crashes every 10-15 min (2023).

## use-042 — Save the Cat! (iOS) (US) — https://apps.apple.com/us/app/id1495073895?see-all=reviews

- **use-042-r001** (2020-05-08, ★5; raw id 5920730626): `USEFUL:Beat Board;USEFUL:Character tools;USEFUL:Index cards/corkboard` — Beat sheet, scene and character creation with relationships, locations, setups/payoffs integrated (2020).
- **use-042-r002** (2020-05-11, ★5; raw id 5933180368): `USEFUL:Outline Editor/structure lanes` — Indispensable for organizing plot before writing (2020).
- **use-042-r003** (2020-09-26, ★1; raw id 6471411813): `BUG:Save the Cat Mac:glitchy, sync to iPad fails;USELESS:Customer support` — Mac desktop glitchy; support could not fix; iPad sync fails (2020).
- **use-042-r004** (2021-01-13, ★5; raw id 6865098724): `USEFUL:Beat Board` — Improvement over previous version (2021).
- **use-042-r005** (2022-02-04, ★3; raw id 8318867861): `USEFUL:Outline Editor/structure lanes;WISH:print/export outline` — Outlining a breeze; template has fewer than 40 cards; wants printable board (2022).
- **use-042-r006** (2022-10-14, ★5; raw id 9184546376): `PRICE` — Helps creativity; cannot afford full unlock (2022).
- **use-042-r007** (2022-12-14, ★4; raw id 9396414202): `WISH:adjustable font size` — Wants bigger font (2022).
- **use-042-r008** (2023-03-15, ★5; raw id 9717312714): `USEFUL:Beat Board` — Novelist: blueprint tool after reading book (2023).
- **use-042-r009** (2025-12-07, ★3; raw id 13484569131): `BUG:Save the Cat:web login invalid;BUG:Save the Cat:previous app lost data` — Website rejects credentials; previous app lost everything (2025).
- **use-042-r010** (2026-01-06, ★5; raw id 13602767689): `USEFUL:Outline Editor/structure lanes` — Everything needed to outline scripts (2026).

## use-049 — Story Planner for Writers (iOS) (AU) — https://apps.apple.com/au/app/id860024390?see-all=reviews

- **use-049-r001** (2015-08-04, ★3; raw id 1237788926): `WISH:landscape layout;BUG:Story Planner:undeclared network calls (privacy)` — Portrait-only design; app 'phones home' (2015).
- **use-049-r002** (2018-09-21, ★3; raw id 3212828794): `UNCODED` — Design could be prettier (no specifics).
- **use-049-r003** (2019-05-23, ★3; raw id 4196519312): `WISH:import` — No import makes it useless (2019).
- **use-049-r004** (2019-11-25, ★1; raw id 5197142029): `PRICE;BUG:Story Planner:Family Sharing lost work after subscription change` — Subscription change broke Family Sharing; daughter lost work (2019).
- **use-049-r005** (2019-12-31, ★4; raw id 5344007968): `WISH:Windows version to print` — Wants Windows access to print (2019).
- **use-049-r006** (2021-04-25, ★5; raw id 7263081980): `USEFUL:Character tools;USEFUL:Cloud sync/backup;WISH:props/objects tracking;WISH:import outline as text` — Uncluttered, method-neutral; Mac+iOS; wants props/objects assignable to scenes (2021).
- **use-049-r007** (2021-06-22, ★4; raw id 7491547772): `BUG:Story Planner:PDF formatting` — PDF export formatting weak (2021).
- **use-049-r008** (2022-05-04, ★5; raw id 8637327693): `UNCODED` — Generic praise.
- **use-049-r009** (2024-02-22, ★5; raw id 10968570775): `USEFUL:Character tools;BUG:Story Planner:occasional crash` — Organizes novel lore; occasional crash; wants themes (2024).
- **use-049-r010** (2024-07-17, ★5; raw id 11502468025): `WISH:write manuscript in planning app;WISH:character appearance generator` — Wants writing and planning in one app (2024).

## use-048 — Story Planner for Writers (iOS) (CA) — https://apps.apple.com/ca/app/id860024390?see-all=reviews

- **use-048-r001** (2020-05-26, ★3; raw id 5996699954): `BUG:Story Planner:sync problems and duplicated items` — Sync needs daily fixes; items duplicated (2020).
- **use-048-r002** (2020-08-10, ★4; raw id 6302689152): `WISH:character relationship section` — Wants a section showing the relationship between specific characters (2020).
- **use-048-r003** (2020-10-17, ★2; raw id 6543541184): `BUG:Story Planner:sync opens previous version` — Sync opens previous version; refunded (2020).
- **use-048-r004** (2020-12-29, ★2; raw id 6808006383): `USELESS:Character tools;PRICE` — Basic outline fields; only one picture per character (2020).
- **use-048-r005** (2022-02-03, ★3; raw id 8312398268): `BUG:Story Planner:crash on launch iOS 15` — Crashes on open on iOS 15 (2022).
- **use-048-r006** (2024-03-04, ★4; raw id 11007940418): `BUG:Story Planner:iPad-iPhone sync stopped` — Sync stopped working (2024).
- **use-048-r007** (2024-05-16, ★5; raw id 11273580152): `USEFUL:Outline Editor/structure lanes;WISH:family tree tool` — Uses it to create families; wants a tool for that (2024).
- **use-048-r008** (2024-05-20, ★4; raw id 11288494860): `WISH:drag-and-drop visual timeline of plotlines` — Wants drag-and-drop visual timeline to spot story holes (2024).
- **use-048-r009** (2025-06-15, ★5; raw id 12777641806): `UNCODED` — Generic praise.
- **use-048-r010** (2025-10-02, ★1; raw id 13211910778): `BUG:Story Planner:locked out after update requires old device` — Locked out after update (2025).

## use-047 — Story Planner for Writers (iOS) (GB) — https://apps.apple.com/gb/app/id860024390?see-all=reviews

- **use-047-r001** (2017-10-07, ★3; raw id 1833367806): `WISH:split screen beside manuscript;WISH:timeline by scene dates;WISH:tension graph` — Wants split-screen mapping beside manuscript, timeline from scene dates, tension-vs-plot graph (2017).
- **use-047-r002** (2018-09-21, ★4; raw id 3214735033): `USELESS:Updates/upgrade policy` — Frequent vague updates (2018).
- **use-047-r003** (2018-11-22, ★5; raw id 3446546394): `USEFUL:Focus/distraction-free;USEFUL:Cloud sync/backup` — Simple; Mac mirror; frequent updates (2018).
- **use-047-r004** (2018-11-30, ★5; raw id 3477193729): `USEFUL:FDX import/export;USEFUL:Cloud sync/backup` — Exports to Scrivener and Final Draft; iPad to Mac (2018).
- **use-047-r005** (2019-07-23, ★4; raw id 4506912836): `WISH:custom character profile fields;WISH:search/tags` — Wants custom character fields and search (2019).
- **use-047-r006** (2021-10-24, ★2; raw id 7949935354): `USELESS:Character tools;WISH:multiple images and web clippings` — Like any notes app; one image per page; moved apps (2021).
- **use-047-r007** (2023-08-14, ★4; raw id 10256129878): `WISH:character relationships list` — Wants friends/relatives/enemies list on character profile; tags as workaround (2023).
- **use-047-r008** (2023-09-08, ★5; raw id 10347017395): `USEFUL:Character tools;USEFUL:Notes/ScriptNotes/comments` — Tags themes, locations, plots, characters; search (2023).
- **use-047-r009** (2024-03-12, ★5; raw id 11034882258): `PRICE;PRO` — Long-time screenwriter; one-time price vs subscriptions (2024).
- **use-047-r010** (2024-10-12, ★5; raw id 11825489687): `USEFUL:Cloud sync/backup;USEFUL:Index cards/corkboard;PRICE` — Native iCloud sync; drag-and-drop scenes; no subscription (2024).

## use-046 — Story Planner for Writers (iOS) (US) — https://apps.apple.com/us/app/id860024390?see-all=reviews

- **use-046-r001** (2019-03-05, ★4; raw id 3846296483): `USEFUL:Index cards/corkboard;USEFUL:Writing goals/stats;WISH:collapsible acts and compact card view` — Colour plots, stats, drag-drop scenes; wants collapsible acts, compact/timeline card views (2019).
- **use-046-r002** (2019-06-26, ★5; raw id 4373917817): `USEFUL:Character tools;USEFUL:Story Map/timeline` — Character/location details; chronological timeline of scenes helpful (2019).
- **use-046-r003** (2020-03-26, ★5; raw id 5714708159): `USEFUL:Character tools;PRICE` — Split-screen scene writing with character bio for consistency; one-time purchase (2020).
- **use-046-r004** (2021-07-17, ★5; raw id 7588139535): `WISH:write dialogue in scenes;WISH:custom character fields` — Wants dialogue per scene and likes/dislikes fields; copy characters to several stories (2021).
- **use-046-r005** (2021-08-08, ★5; raw id 7667590571): `USEFUL:Character tools;WISH:world-event timeline linked to characters;WORKAROUND:notes section used as timeline` — Wants integrated timeline showing which characters were present at events; uses notes meanwhile (2021).
- **use-046-r006** (2021-11-10, ★5; raw id 8007404635): `WISH:sequence grouping;WISH:query reports (e.g. high-tension scenes)` — Wants sequence level and filtered reports (2021).
- **use-046-r007** (2021-11-26, ★4; raw id 8066607625): `USEFUL:Outline Editor/structure lanes;PRICE` — Affordable, clean; structure helpful (2021).
- **use-046-r008** (2022-11-19, ★5; raw id 9307222326): `WISH:visual reference images in notes` — Wants visual references; ADHD organization (2022).
- **use-046-r009** (2023-03-18, ★5; raw id 9726460654): `USEFUL:Cloud sync/backup;WORKAROUND:plan in Story Planner, write in Scrivener or Final Draft` — Syncs iPad/Mac; uses Scrivener or Final Draft for actual writing (2023).
- **use-046-r010** (2023-05-09, ★5; raw id 9907902894): `USEFUL:Writing goals/stats;USEFUL:Notes/ScriptNotes/comments` — Visual scene/plot statistics; tagged colour-coded notes (2023).

## use-053 — Scrivener (iOS) (AU) — https://apps.apple.com/au/app/id972387337?see-all=reviews

- **use-053-r001** (2018-01-19, ★3; raw id 2103260150): `BUG:Scrivener iOS:font changes and cursor drops line` — Font changes on new line; cursor misplaces (2018).
- **use-053-r002** (2019-01-16, ★5; raw id 3655617407): `USEFUL:Outline Editor/structure lanes;PRICE` — All planning in one place; price worth it (2019).
- **use-053-r003** (2019-01-22, ★1; raw id 3683010523): `BUG:Scrivener iOS:Dropbox sync conflicts;USELESS:Cloud sync/backup` — Manual Dropbox sync creates conflicted documents; avoids app (2019).
- **use-053-r004** (2019-01-29, ★1; raw id 3707443949): `BUG:Scrivener iOS:font defaults not kept;BUG:Scrivener iOS:paste mixes fonts` — Default font resets; paste mixes fonts (2019).
- **use-053-r005** (2019-09-29, ★1; raw id 4856564271): `BUG:Scrivener iOS:cannot reorder chapters;PRICE` — Could not order chapters; tutorials unhelpful (2019).
- **use-053-r006** (2020-07-21, ★4; raw id 6225523949): `USEFUL:Cloud sync/backup;WISH:global search on mobile` — Mac+iOS via Dropbox works; wants project-wide search (2020).
- **use-053-r007** (2024-02-28, ★5; raw id 10986977947): `USEFUL:Index cards/corkboard;USEFUL:Outline Editor/structure lanes;USEFUL:Scene summaries/synopses` — Index cards, outlines, summaries suit spatial thinkers on iPad (2024).
- **use-053-r008** (2025-12-04, ★4; raw id 13472724417): `BUG:Scrivener iOS:formatting broken on iOS 26` — Formatting function broke after iOS 26; mobile fix months late (2025).
- **use-053-r009** (2026-04-24, ★2; raw id 13990957064): `BUG:Scrivener iOS:crash on formatting/options for a year` — Formatting or options crash app for ~a year (2026).
- **use-053-r010** (2026-07-15, ★3; raw id 14304298450): `BUG:Scrivener iOS:formatting bar disappears;WORKAROUND:enable third-party keyboard support setting` — Formatting bar disappears; workaround via setting (2026).

## use-052 — Scrivener (iOS) (CA) — https://apps.apple.com/ca/app/id972387337?see-all=reviews

- **use-052-r001** (2018-10-20, ★1; raw id 3323594895): `BUG:Scrivener iOS:erases desktop hyperlinks` — Opening project in iOS erases links made on desktop (2018).
- **use-052-r002** (2019-02-04, ★4; raw id 3730756669): `WISH:Apple Pencil notes;USELESS:Cloud sync/backup` — Wants Pencil support; Dropbox sync hassle (2019).
- **use-052-r003** (2019-07-03, ★1; raw id 4403000225): `USELESS:Cloud sync/backup;WISH:direct cross-device sync` — Dropbox-only sync makes multi-device unusable (2019).
- **use-052-r004** (2019-07-25, ★1; raw id 4515511309): `BUG:Scrivener iOS:French quotation marks unavailable` — Cannot type French guillemets on iPad (2019).
- **use-052-r005** (2019-08-14, ★1; raw id 4613387231): `BUG:Scrivener iOS:sync errors` — Sync errors; avoids sharing with iOS (2019).
- **use-052-r006** (2019-10-23, ★1; raw id 4999661447): `BUG:Scrivener iOS:locked out of projects` — Projects become unopenable white boxes (2019).
- **use-052-r007** (2020-03-07, ★1; raw id 5626433131): `WISH:iCloud sync` — No iCloud; Dropbox device limits (2020).
- **use-052-r008** (2021-01-14, ★1; raw id 6866821971): `BUG:Scrivener iOS:old-format projects will not open` — Older-format project cannot open on mobile (2021).
- **use-052-r009** (2023-02-15, ★2; raw id 9618572855): `BUG:Scrivener iOS:sync overwrote work (data loss)` — Lost a day's writing to sync overwrite (2023).
- **use-052-r010** (2026-05-03, ★1; raw id 14022267621): `WISH:iCloud sync;SWITCH-FROM:Scrivener:mobile to Drafts` — Still no iCloud; using Drafts on mobile (2026).

## use-051 — Scrivener (iOS) (GB) — https://apps.apple.com/gb/app/id972387337?see-all=reviews

- **use-051-r001** (2017-10-06, ★5; raw id 1830974863): `USEFUL:Cloud sync/backup;BUG:Scrivener iOS:sync conflict (no loss)` — Workhorse; two sync confusions, nothing lost (2017).
- **use-051-r002** (2020-09-13, ★1; raw id 6424117109): `USELESS:Mobile app;WISH:better in-app help` — iPad UI modal and unintuitive; help not for iPad (2020).
- **use-051-r003** (2020-11-12, ★3; raw id 6636291418): `WISH:iCloud sync;PRICE` — Missing iCloud; buying Mac+iOS costly (2020).
- **use-051-r004** (2023-01-18, ★4; raw id 9521850311): `USEFUL:Mobile app;USELESS:Cloud sync/backup` — Good iOS implementation; Dropbox/iTunes sync clunky (2023).
- **use-051-r005** (2023-05-07, ★5; raw id 9901422892): `USEFUL:Mobile app;USEFUL:Outline Editor/structure lanes` — Daily use; suits non-linear writing (2023).
- **use-051-r006** (2023-07-21, ★2; raw id 10166044534): `BUG:Scrivener iOS:crash with Dropbox sync (lost work)` — Crashes; must clear sync cache; lost hours (2023).
- **use-051-r007** (2023-11-11, ★3; raw id 10575510770): `WISH:move files between projects on iOS` — Cannot transfer files between projects (2023).
- **use-051-r008** (2024-02-25, ★1; raw id 10977139585): `PRICE;WISH:full compile on iPad` — Licences not transferable; compile and targets missing on iPad (2024).
- **use-051-r009** (2024-11-23, ★2; raw id 11981270687): `USELESS:Cloud sync/backup;WORKAROUND:email/Dropbox files between Mac and iPad` — Expected seamless handoff; still shuttling files (2024).
- **use-051-r010** (2026-10-05, ★1; raw id 14630187543): `BUG:Scrivener iOS:search/find box disappears;USELESS:Updates/upgrade policy;WISH:other cloud storage` — Find/replace box disappears; years without updates (2026).

## use-050 — Scrivener (iOS) (US) — https://apps.apple.com/us/app/id972387337?see-all=reviews

- **use-050-r001** (2017-07-12, ★4; raw id 1679747762): `BUG:Scrivener iOS:Dropbox sync setup fails;USEFUL:Customer support` — Dropbox sync failed; support helped (2017).
- **use-050-r002** (2017-11-21, ★4; raw id 1936134070): `BUG:Scrivener iOS:Dropbox sync crashes` — Sync refused, app shut down (2017).
- **use-050-r003** (2018-06-27, ★4; raw id 2782769004): `USEFUL:Cloud sync/backup` — Dropbox sync set up quickly (2018).
- **use-050-r004** (2019-01-13, ★3; raw id 3646708274): `USELESS:Cloud sync/backup;PRICE` — Only iTunes/Dropbox sync (2019).
- **use-050-r005** (2020-09-20, ★5; raw id 6450228976): `USEFUL:Notes/ScriptNotes/comments;USEFUL:Images` — Binder holds research, photos, notes with manuscript (2020).
- **use-050-r006** (2022-02-18, ★2; raw id 8369483266): `BUG:Scrivener iOS:no account sync with Mac` — iOS projects don't sync with Mac app like Final Draft accounts (2022).
- **use-050-r007** (2023-04-12, ★2; raw id 9812503076): `BUG:Scrivener iOS:screenwriting mode freezes on certain words` — Screenwriting mode freezes on words like SUPERINTENDENT, APARTMENT (2023).
- **use-050-r008** (2023-05-29, ★4; raw id 9976297031): `WISH:iCloud sync` — Dropbox free device limit (2023).
- **use-050-r009** (2024-06-02, ★4; raw id 11334958667): `WISH:clean paste from Google Docs (comment round-trip)` — Copies to Google Docs for feedback; no clean paste back (2024).
- **use-050-r010** (2024-10-04, ★4; raw id 11797368607): `USELESS:Cloud sync/backup` — Sync not real-time; must close app (2024).

## use-057 — Scrivener 3 (Mac) (AU) — https://apps.apple.com/au/app/id1310686187?see-all=reviews

- **use-057-r001** (2018-10-06, ★5; raw id 3268247325): `BUG:Scrivener 3 Mac:crash on macOS 10.14` — Crashes on Mojave (2018).
- **use-057-r002** (2018-10-09, ★5; raw id 3280325219): `USEFUL:PDF export` — Compile works on Mojave (2018).
- **use-057-r003** (2018-11-11, ★5; raw id 3407347701): `USEFUL:Customer support;PRICE` — One-off fee; forum support excellent (2018).
- **use-057-r004** (2018-11-14, ★5; raw id 3418365088): `UNCODED` — Most important software owned (no specifics).
- **use-057-r005** (2019-08-23, ★5; raw id 4657253971): `USEFUL:Outline Editor/structure lanes` — Organizes complex document drafts (2019).
- **use-057-r006** (2020-04-21, ★5; raw id 5842792819): `PRICE` — Great value (2020).
- **use-057-r007** (2020-10-23, ★3; raw id 6563856794): `PRICE;BUG:Scrivener:Mac and Windows licences incompatible` — Mac/PC bundle not cross-compatible (2020).
- **use-057-r008** (2024-11-24, ★1; raw id 11986612676): `USELESS:feature bloat;PRICE` — Overly complicated, overpriced (2024).

## use-056 — Scrivener 3 (Mac) (CA) — https://apps.apple.com/ca/app/id1310686187?see-all=reviews

- **use-056-r001** (2017-12-15, ★4; raw id 1998680690): `WISH:safe multi-computer iCloud use` — Data-loss warning on iCloud multi-computer use (2017).
- **use-056-r002** (2018-01-02, ★1; raw id 2049195782): `BUG:Scrivener 3.0.1 Mac:won't open` — 3.0.1 won't open; used .docx export (2018).
- **use-056-r003** (2018-08-16, ★1; raw id 3073372084): `BUG:Scrivener 3 Mac:freeze at launch` — Freezes at launch (2018).
- **use-056-r004** (2018-11-09, ★5; raw id 3399814678): `USEFUL:Cloud sync/backup` — Good desktop-mobile integration (2018).
- **use-056-r005** (2018-11-10, ★5; raw id 3399972979): `USEFUL:Outline Editor/structure lanes;WORKAROUND:organize in Scrivener, finish in Word or Final Draft` — Non-linear organizing; finish in Word/Final Draft (2018).
- **use-056-r006** (2018-11-21, ★5; raw id 3444552080): `USEFUL:Notes/ScriptNotes/comments` — IDE for writing; keeps notes/metadata together (2018).
- **use-056-r007** (2018-11-28, ★4; raw id 3469876343): `BUG:Scrivener 3 Mac:crash (fixed)` — Crash fixed (2018).
- **use-056-r008** (2019-02-20, ★4; raw id 3790795550): `UNCODED` — Best option; needs competition.
- **use-056-r009** (2021-12-27, ★1; raw id 8174789680): `WISH:iCloud sync;PRICE` — iCloud warnings; mobile and laptop separate (2021).
- **use-056-r010** (2023-04-27, ★2; raw id 9865038818): `PRICE` — Must buy again for iPad (2023).

## use-055 — Scrivener 3 (Mac) (GB) — https://apps.apple.com/gb/app/id1310686187?see-all=reviews

- **use-055-r001** (2018-07-26, ★5; raw id 2973892108): `UNCODED` — Footnotes (academic; not screenwriting).
- **use-055-r002** (2018-11-09, ★5; raw id 3397305682): `USEFUL:Notes/ScriptNotes/comments;USEFUL:Character tools` — Notes beside text; character descriptions in one place (2018).
- **use-055-r003** (2019-01-07, ★5; raw id 3622561531): `USEFUL:Writing goals/stats` — Features and analytics vs Word (2019).
- **use-055-r004** (2019-03-06, ★2; raw id 3849020429): `PRICE;USELESS:Updates/upgrade policy` — Paid upgrade forced by macOS (2019).
- **use-055-r005** (2019-03-27, ★5; raw id 3933170425): `USEFUL:Images` — Organizes images/research with text (2019).
- **use-055-r006** (2019-11-29, ★4; raw id 5211538975): `USEFUL:Customer support` — Outstanding support (2019).
- **use-055-r007** (2020-02-07, ★5; raw id 5498653027): `WISH:multi-author collaboration` — Wants collaborative manuscript tools (2020).
- **use-055-r008** (2020-11-14, ★5; raw id 6644697410): `USEFUL:Index cards/corkboard;USEFUL:Scene summaries/synopses;USEFUL:PDF export;USEFUL:Cloud sync/backup` — Index cards, synopses, compile, name generator, iPhone sync (2020).
- **use-055-r009** (2020-11-19, ★5; raw id 6661813322): `USEFUL:Performance/stability` — Smooth on Apple Silicon (2020).
- **use-055-r010** (2022-03-05, ★5; raw id 8424184323): `UNCODED` — Student essays (not screenwriting).

## use-054 — Scrivener 3 (Mac) (US) — https://apps.apple.com/us/app/id1310686187?see-all=reviews

- **use-054-r001** (2017-12-03, ★3; raw id 1967959467): `PRICE;BUG:Scrivener 3 Mac:Dropbox sync problem` — Paid upgrade without visible benefit; Dropbox sync quirk (2017).
- **use-054-r002** (2018-02-01, ★5; raw id 2154735538): `UNCODED` — Bookmark preference (minor).
- **use-054-r003** (2018-05-06, ★5; raw id 2513400415): `UNCODED` — Dissertation use (not screenwriting).
- **use-054-r004** (2018-10-27, ★5; raw id 3350942906): `USEFUL:Cloud sync/backup;USEFUL:Customer support` — Fifteen projects sync without issue (2018).
- **use-054-r005** (2018-12-12, ★5; raw id 3524131067): `USEFUL:Focus/distraction-free;USEFUL:Word/other import` — Composition mode; better docx conversion (2018).
- **use-054-r006** (2019-02-26, ★5; raw id 3818153309): `USEFUL:Character tools;USEFUL:Scene summaries/synopses` — Synopses on scenes; character studies per project (2019).
- **use-054-r007** (2020-05-26, ★1; raw id 5997502773): `PRICE;USELESS:Updates/upgrade policy` — Forced paid update after OS update (2020).
- **use-054-r008** (2020-08-05, ★1; raw id 6284437379): `USELESS:feature bloat` — Complicated, unintuitive; more time controlling app than writing (2020).
- **use-054-r009** (2023-09-27, ★4; raw id 10412935508): `BUG:Scrivener 3 Mac:sync overwrote newer file (data loss);WORKAROUND:know where backups live` — Sync overwrote today's file with two-month-old one (2023).
- **use-054-r010** (2026-07-19, ★4; raw id 14321970663): `BUG:Scrivener:Dropbox sync of large projects slow` — 1.15 GB project syncs painfully (2026).

## use-058 — Final Draft (Windows) (Trustpilot) — https://www.trustpilot.com/review/finaldraft.com

- **use-058-r001** (2026-10-20, 1 stars): `BUG:Final Draft (Windows):licence will not load/activate after Windows upgrade;USELESS:Customer support` — Chatbot-only support; licensed copy won't load or activate after Windows upgrade.
- **use-058-r002** (2026-07-12, 1 stars): `BUG:Final Draft:recurring formatting glitch;USELESS:Customer support` — Recurring format glitch; no phone support; six weeks to reply; unfixed after three months.
- **use-058-r003** (2026-06-29, 1 stars): `UNCODED` — Calls software unusable (no detail).
- **use-058-r004** (2026-05-09, 1 stars): `USELESS:Customer support;PRICE` — AI-bot and slow email support caused a missed deadline; price too high for support.
- **use-058-r005** (2026-05-03, 1 stars): `BUG:Final Draft:unresponsive after install on new computer;USELESS:Customer support` — No phone support; program on new computer unresponsive for three weeks.
- **use-058-r006** (2026-03-25, 1 stars): `BUG:Final Draft:licence/serial retrieval for new laptop;USELESS:Customer support` — Waited four days for serial number needed on new laptop.
- **use-058-r007** (2025-09-27, 1 stars): `BUG:Final Draft:crash` — Software repeatedly crashes.
- **use-058-r008** (2025-01-05, 2 stars): `BUG:Final Draft:activation fails after laptop upgrade;USELESS:Customer support` — After laptop upgrade software won't work; activation requests unanswered.

## use-060 — Celtx (Trustpilot) — https://www.trustpilot.com/review/celtx.com

- **use-060-r001** (2026-08-17, 1 stars): `PRICE;BUG:Celtx:charged after trial cancellation` — Charged after cancelling in free trial; billed for team plan.
- **use-060-r002** (2026-08-12, 1 stars): `USELESS:Customer support` — Advises against; support feels automated.
- **use-060-r003** (2026-06-05, 1 stars): `PRICE;SWITCH-FROM:Celtx:features moved behind paywall` — Long-time user: features moved behind paywall; harder access to saved work.
- **use-060-r004** (2024-11-15, 1 stars): `PRICE;USELESS:PDF export` — Refund refused after two-minute session; criticises watermark.
- **use-060-r005** (2022-09-16, 1 stars): `BUG:Celtx:sign-up login loop` — Sign-up loops back to login page.

## use-061 — Arc Studio (Trustpilot) — https://www.trustpilot.com/review/arcstudiopro.com

- **use-061-r001** (2025-12-05, 1 stars): `BUG:Arc Studio:17-hour outage;USELESS:Customer support;SWITCH-FROM:Arc Studio:outage` — 17-hour outage with little communication; cancelling.
- **use-061-r002** (2025-07-01, 1 stars): `PRICE` — PRO tier tools require undisclosed extra credit purchases.
- **use-061-r003** (2025-04-24, 5 stars): `USEFUL:Formatting/pagination;USEFUL:Outline Editor/structure lanes;USEFUL:Real-time collaboration;USEFUL:Customer support;PRICE` — Praises interface, auto-formatting, outlining, real-time collaboration, pricing, support.
- **use-061-r004** (2025-04-23, 5 stars): `PRICE` — Free tier enough to start; paid extras helpful.
- **use-061-r005** (2025-04-15, 5 stars): `USEFUL:Formatting/pagination;USEFUL:Real-time collaboration;USEFUL:Outline Editor/structure lanes` — Clean interface, auto-formatting, collaboration, outlining.
- **use-061-r006** (2025-04-03, 5 stars): `USEFUL:Updates/upgrade policy;USEFUL:Customer support` — Two-year user: keeps improving; responsive support.
- **use-061-r007** (2024-03-14, 1 stars): `UNCODED` — Marketing emails after unsubscribing (not product).
- **use-061-r008** (2023-08-22, 1 stars): `PRICE` — Charged for second year without authorisation.
- **use-061-r009** (2021-03-03, 5 stars): `PRICE;USEFUL:Cloud sync/backup;USEFUL:Customer support` — Affordable, easy; minor cursor issues; online backups; support.

## use-062 — Fade In (Trustpilot) — https://www.trustpilot.com/review/fadeinpro.com

- **use-062-r001** (2022-02-17, 5 stars): `USEFUL:Customer support;USEFUL:Updates/upgrade policy;PRICE` — Stage plays and screenplay; helpful support; one-time purchase includes free updates.

## use-073 — Final Draft (MacUpdate) — https://final-draft.macupdate.com/

- **use-073-r001** (2019-03-01, 3 stars, v11.0.1): `USEFUL:Formatting/pagination` — More professional than simpler alternatives; compares favourably with Screenwriter.
- **use-073-r002** (2019-02-27, 0 stars, v10.0.8): `USELESS:feature bloat;SWITCH-FROM:Final Draft:clutter, bugs, rare updates;SWITCH-TO:Highland:Highland 2` — Long-time user: later versions cluttered, buggier, rarely updated; switching to Highland 2.
- **use-073-r003** (2018-03-07, 5 stars, v10.0.6): `USEFUL:Performance/stability;WISH:more import/export formats;PRICE` — Works well, debugged; wants more import/export options; bought at discount.
- **use-073-r004** (2016-10-31, 2 stars, v10.0.0): `PRICE;SWITCH-TO:Fade In:much cheaper` — Mainly formatting; not worth price; Fade In much cheaper.
- **use-073-r005** (2016-10-17, 0.5 stars, v10.0.0): `PRICE` — Needs full rewrite and big price cut.

## use-074 — Fade In (MacUpdate) — https://fade-in.macupdate.com/

- **use-074-r001** (2016-02-08, 5 stars, v2.0.537): `USEFUL:Performance/stability` — Smooth, reliable; used for a contest quarterfinal screenplay.
- **use-074-r002** (2015-05-11, 5 stars, v2.0.519): `SWITCH-FROM:Final Draft:stability and price;USEFUL:Performance/stability;USEFUL:Updates/upgrade policy;PRICE;PRO` — Professional who left Final Draft: stability, lower price, frequent updates; title-page font fix.
- **use-074-r003** (2015-03-17, 5 stars, v2.0.516): `USEFUL:Customer support;PRICE` — Intuitive, all features, cheaper than Movie Magic and Montage; quick developer answer.
- **use-074-r004** (2014-01-10, 0 stars, v1.2.464): `WISH:stage play template` — Playwright: screenplay-only focus a dealbreaker; wants stageplay option.


<!-- ===== slice K (research/notes/task03/coding_K.md) ===== -->

# Coding — slice K (discussion forums other than Reddit)

Method: one block per thread. Codes per reddit-user-research scheme + canonical feature names from brief-addendum. Each code is justified by a paraphrase or ≤25-word quote locating the comment (Stage 32 has no per-comment permalinks; comments are located by order/date as shown on the page). No usernames. Stage 32 dates are relative ("N years ago") as displayed on 2026-12-16; converted to approximate years.
Raw copies: research/raw/community/K/ (s32_N = Stage 32 thread N, hn_* = Hacker News, etc.).

## use-100 — Stage 32 "Celtx vs Fade In - Screenwriting Software" (~2015; raw s32_0)
- SWITCH-FROM:Celtx:missing features — reply: Celtx has no find/replace, "which is a big fail!"; another: Celtx "wasn't very integrated".
- USEFUL:Cloud sync/backup (Fade In) — "my favourite feature is its seamless integration with Dropbox".
- USEFUL:FDX import/export (Fade In) — imports/exports many formats including fdx; OP later "I love that Fade In allows export in many formats".
- USEFUL:Tagging/breakdown (Celtx) — "I like Celtx for pre-production. I like Fade In for screenwriting."
- PRICE — Celtx used "only because it's cheap"; Fade In Pro "very reasonably priced".
- SWITCH-TO:Scrivener / Fade In — OP testing both after thread.

## use-102 — Stage 32 "Screenwriting software" (~2020, replies into ~2021; raw s32_2)
- USEFUL:Fountain support — long reply: write Fountain in any text editor/phone, send to any software.
- USEFUL:Real-time collaboration — WriterDuet "much better when it comes to collaboration… messaging function"; WriterDuet for writing partner; FD12 buyer: remote groups on same manuscript with colour-coded comments; OP chose FD partly for "live collaboration".
- USEFUL:Beat Board — FD "great features-like the beat board and index cards"; OP: "really missed not having a beat board" in Celtx, chose FD.
- USEFUL:Index cards/corkboard — same comment.
- USEFUL:Mobile app + Cloud sync/backup — WriterDuet on laptop, tablets, cell; "I write mostly on an iPad. It has great sync and backup".
- WORKAROUND:two-app pipeline — WriterDuet on the go for first draft, FD on main PC for edits/rewrites.
- USEFUL:PDF import — "Everything can import a PDF… just takes a PDF and imports it".
- USEFUL:FDX import/export — Fade In imports/exports fdx; MMS has a convert-to-FD button.
- USEFUL:Revision mode/colours + PRO — TV: production prints scripts, "lots of side pages"; script coordinators say master FD.
- USEFUL:Tagging/breakdown (FD) — FD "Links right up to scheduling software… board and schedule the film usually in a full day or two".
- USEFUL:Templates (FD) — "templates for various formats".
- USEFUL:Text-to-speech/table read (FD) — "especially when you need the script read back".
- USEFUL:Formatting/pagination (FD) — "I don't have to worry about formatting...just writing".
- USELESS:feature bloat (FD) — FD "kind of bloated with features I don't use"; another: "loads of other features I don't use".
- BUG:Final Draft:quits mid-sentence — "FREQUENTLY just closes midway through a sentence"; reply: FD11 does this "very infrequently"; WORKAROUND: Auto Save every 3–10 min (Tools > Options > General). Date ~2021. Fixed? unknown.
- BUG:Celtx:slow loading (free version) — "takes a bit to load sometimes".
- BUG:interop — production person: a "compatible" software joining an all-FD workflow "had several glitches".
- SWITCH-FROM:Celtx:started charging → FD ("as long as they're charging anyway, might as well get Final Draft").
- SWITCH-TO:Final Draft:industry standard/collaborators (OP + several).
- PRICE — FD ~$175 "small operating cost"; Fade In ~$80; free tiers limit project count (Celtx 2 projects, WriterDuet); Celtx watermark on free.
- PRO — production/pre-prod commenters; TV coordinator advice.
Apps: FD (FD6, FD11, FD12), WriterDuet, WriterSolo, Celtx, Arc Studio, Fade In, MMS, Scrite, Trelby, KIT Scenarist, Scrivener, DramaQueen, StudioBinder, Highland, MagicFountain.

## use-103 — Stage 32 "Need info on final draft" (~2024; raw s32_3)
- PRICE / Licensing — FD12 no longer sold, FD13 only; educational edition same functionality; warning about fake FD copies online.
- WORKAROUND:two-app pipeline — Trelby in coffee shops, import into FD13 to polish.
- USELESS:Outline Editor/structure lanes (FD) — FD outlining "great, but if you're not into the tedious approach… use Google Docs to outline"; WORKAROUND:outline in Google Docs.
- BUG:Celtx:copy & paste glitches (free version) — "very buggy... too many glitches especially the copy & paste".
- BUG:Final Draft:occasional crashes (FD12) — long-time user/ex-ambassador: "it crashes occasionally and it is rather overpriced"; won't buy future versions full price; leans to Fade In (SWITCH-TO:Fade In:price).
- BUG:Final Draft:page count changed after upgrade FD10→FD12 (112→124 pages); "Tech Support could not help"; reply attributes to paper size (A4 vs US). Fixed? unknown/possibly user setting.
- BUG:interop — Trelby vs FD differ in blank space after scenes, exported FDX one page longer.
- Trial user complaint: FD "DOUBLE spaces slug and action lines", right margin kept moving (likely misunderstanding of format; code USELESS:Formatting/pagination? — coded as onboarding confusion, not counted as bug).
- USELESS:feature bloat (FD) — Fade In user would find FD's "bells and whistles distracting".
- USEFUL:Revision mode/colours — "Learn revision modes. Practice tracking multiple drafts & dates" for script coordinator jobs.
- USEFUL:Web app (WriterDuet) — web based, any PC/laptop.
- USEFUL:FDX import/export — Fade In, Trelby export FD.

## use-104 — Stage 32 "Software" (~2020; raw s32_4)
- USEFUL:PDF export / "PDF is the standard" — several; FDX export everywhere.
- USEFUL:Real-time collaboration (FD11) — "collaboration mode… work on the doc at the same time online".
- USEFUL:Story Map/timeline + Beat Board (FD11) — "great story-mapping and brainstorming features".
- WISH:clean, uncluttered UI — "looking around for software with less crap on the screen"; replies point to WriterDuet reconfigurable panels, Highland 2 "super clean but Mac only".
- USEFUL:Locked pages/A-pages + Revision mode — buy FD to learn "locking pages and revision mode" for going pro.
- USEFUL:Mobile app (FD iPad) — FD iPad app "way better for composition than the clunky and cluttered desktop software", iCloud sync; used on set. USELESS:FD desktop clutter.
- BUG:WriterDuet:sync oddities (~2020) — "The sync has been a bit strange lately" (iPad).
- WORKAROUND:two-app pipeline — Scrivener for research and index cards, then FD.
- USEFUL:Navigator/scene list + Character tools + Index cards (FD) — "In the Rewrite phase, FD shines with all the different ways to look at a script, by Character, by scene heading, Post-It notes view".
- USEFUL:Word/other import (FD) — import a text file and FD formats it.
- SWITCH-TO:Fade In:upgrade cost + support — "not obligated to keep up with the expensive updates of Final Draft"; FD "customer service… a mess for about the last 10 years" (counter: another user says FD support always helpful). Codes: Customer support (mixed), Updates/upgrade policy.
- BUG:Fade In:FDX export loses bold/italics, page count slightly off (~2020).
- USEFUL:Mobile app (KIT Scenarist Android); Linux need (KIT Scenarist).
- PRICE — Fade In Pro $80 vs FD ~$200; WriterDuet ~£5/month.
- Typography: Courier Final Draft font "has a look and feel" — moving between programs "throws off total length".

## use-106 — Stage 32 "Best software" (~2014, replies to ~2020; raw s32_6)
- USEFUL:Cloud sync/backup (Celtx) — online + desktop, back up online, write anywhere; easy PDF export.
- USEFUL:Real-time collaboration (Adobe Story, ~2014).
- Updates/upgrade policy (FD) — points to Scriptnotes episode on "Final Draft's lack of meaningful updates"; "Final Draft is not the industry standard it once was".
- USEFUL:PDF import (FD) — "you can import pdfs in FD".
- USEFUL:Keyboard flow (FD) — "PROPER formatting shortcuts".
- Formatting differences FD11 vs Fade In "slight formatting differences on the page" (interop).
- PRO — coverage reader; TV writer: "employers give you software and a company computer".
- Claim: FD "the only software that guarantees support to productions" (unverified opinion).

## use-107 — Stage 32 "Best script writing software ?" (~2018–2019; raw s32_7)
- Thread quotes a Scriptnotes ep. 349 (2018) exchange: FD maddening when moving text — cut/paste into dialogue makes FD treat it as a character name; "every line has a definition" vs Highland's inference. (Primary source belongs to slice L; noted here as cited in thread.) Codes: USELESS:Keyboard flow/element model (FD) — secondhand.
- USEFUL:Mobile app/Web app (WriterDuet) multi-device first draft; WORKAROUND:two-app pipeline WD→FD for edits.
- USEFUL:Formatting/pagination — FD "revision and the whole script repaginates, asterisks magically appear and there's a spell checker" (Revision mode, Spellcheck).
- PRICE — "on the day they move to a monthly subscription fee, I'm out" (FD user).
- USEFUL:Formatting/pagination (Fade In) — "the coveted space shrinking so page count comes down".
- Fade In vendor-affiliated rebuttal quoted (claims of productions using Fade In) — treat as vendor-adjacent, unverified.
- WORKAROUND:outline in Save the Cat software → export to FD ("outline, define my characters and sketch out scenes in SAVE THE CAT").
- USELESS:FD for first drafts — "FD is useless for first drafts" (Highland 2 user, PRO: options/sale claimed).
- PDF metadata reveals generating app (FD7, celtx jsPDF, FadeIn 3.0.592) — curiosity.
- Links to Done Deal Pro threads t=84091 and t=82949 (domain now NXDOMAIN).

## use-108 — Stage 32 "Best Screenwriting Software?" (~2024; raw s32_8)
- USEFUL:Web app (Arc Studio, WriterDuet) — Arc "really easy to use but some might find it a bit limited in features"; WD free 3 projects.
- WISH/platform: FD "doesn't run on Linux".
- SWITCH-FROM:Celtx:technical issues → WriterDuet ("technical issued caused me to change").
- USEFUL:Keyboard flow (Fade In) — "The hotkeys make formatting a breeze".
- USEFUL:Mobile app (FD iPad, ~$10 in 2017).
- Celtx desktop program lost when changing laptop.
- WORKAROUND:Notion for plans/notes.

## use-109 — Stage 32 "Advice For the Tech Challenged" (~2019; raw s32_9)
- USELESS:Dictation — Dragon voice formatting "a hassle"; Script It "more trouble than doing my own formatting".
- USEFUL:Keyboard flow — "Enter and Tabs is all that's required".
- USELESS:feature bloat (FD) + PRO — professional FD user: "functions and options and tools I've never used".
- USEFUL:Cloud sync/backup + Mobile app (WriterDuet) — phone on train, iPad, PC; "stitches it into a coherent mess"; Highland "lacks the multiple devices idea".
- PRICE — FD $250, Fade In mobile $4.99, Celtx ~$99/yr; Celtx free desktop gone, online max 3 scripts (workaround: delete and re-upload).

## use-110 — Stage 32 "Harder to find cheap writing software" (~2024; raw s32_10)
- PRICE/SWITCH-FROM:Highland:subscription — Highland Pro moved to subscription (~$60/yr); paid once for Highland 2.
- PRICE — Celtx no free plan; Scrivener one-time but separate Mac/PC licences.
- USEFUL:Index cards/corkboard (Scrivener) — "notecard options… sub-documents and photos for research".
- USEFUL:Licensing/activation (FD) — "1 x fee was for 2 devices"; FD "Stable, lots of functionality".
- PRICE (anti-FD) — "will never pay for Final Draft… rested on being 'industry standard'".
- PRICE — Slugline 2 "Pay once and no subscription"; FD ~$200 perpetual; "newer versions [don't] add much value".
- BUG:Scrivener:script PDF page-number header not industry standard (workaround exists).
- Beat (free, open source Mac) mentioned.

## use-111 — Stage 32 "Screenwriting Software" (~2025; raw s32_11)
- USEFUL:Licensing/activation (FD) — "never charge you for new copies when you buy a new device".
- USELESS:auto-formatting settings (Fade In) — "I just have to turn off automatic settings. In every single script."
- BUG:Final Draft:crashes/lost work + SWITCH-TO:Fade In — "it crashes and so many complaints on social media about people losing work"; Fade In "One price includes endless upgrades unlike FD".
- WORKAROUND:Fountain/markup drafting, software only "to print the script or make reports".
- USEFUL:Navigator/scene list (Movie Magic Screenwriter 6) — "easy to navigate"; FD less "navigational".
- USEFUL:Focus/distraction-free (Beat) — "I like the UI to get out of the way… undistracted environment".
- USEFUL:Real-time collaboration (WriterDuet) — named for collaboration features.
- WORKAROUND:Story Work + FD.

## use-112 — Stage 32 "Screenwritng Software" (~2014; raw s32_12)
- USEFUL:Locked pages/A-pages (Fade In) — "features that working writers need, like page locking, that some of the other cheaper alternatives are missing".
- USEFUL:FDX import/export (Fade In).
- SWITCH-FROM:Celtx:moved to cloud.
- Movie Outline 3 "issues… in spite of all the whistles and bells, plus it's expensive".
- MMS: "workflow much easier" than FD.

## use-105 — Stage 32 "Best Screenwriting Software" (~2013, replies to ~2022; raw s32_5) — 157 likes shown
- USEFUL:Dual dialogue (Fade In) + USELESS/BUG:Dual dialogue (FD8) — long comparative review: FD "converts 'dual dialogue' into a fixed graphic that can no longer be edited"; MMS staggered columns "ugly"; Movie Outline lacks it; Fade In "exactly how it should be handled… fully editable". Celtx dual dialogue doesn't display until typeset.
- BUG:interop/pagination — moving a script between apps you "gain or lose several pages… they can't seem to agree" on industry standard; FD page count "bumped considerably… especially when using their default font".
- USEFUL:Index cards/corkboard (FD, Fade In, Movie Draft) — "basic 'index card' outlining is easy to use" (FD); Fade In's "could be improved".
- WISH/USEFUL:Character tools — FD/MMS/Fade In: "No character development or story development tools"; Movie Outline praised for "plot outliner, character and development tools… story pacing and character arc tools"; Celtx character sheets missed after moving to FD ("the one thing I miss about Celtx was the character sheets"). (feeds task 06)
- USEFUL:Production reports (FD) — "series of REPORTS… CHARACTER by name; LOCATION… invaluable for proper editing and polishing".
- USEFUL:Text-to-speech/table read (FD) — "voice thing is very cool… great for that last clean-up pass"; BUG:Final Draft:text-to-speech voices on newer PCs (~2013) — only one voice; workaround: import into ReadThrough.com for multiple voices.
- WISH:auto-colour a character's dialogue for table-read printouts (2013); Celtx community manager (vendor) replies Celtx sides can redact a character's lines.
- USEFUL:Revision mode/colours (FD) — "text color changes you could use for your different versions" vs Celtx.
- BUG:Final Draft:crashy (older version, ~2013) — "very crashy when I used it" → SWITCH-TO:Celtx (cloud storage, iPhone app). FD6/7 issues, "since 9 came out it has been perfect" (later reply ~2021).
- BUG:Word/other import (FD8 ~2013) — Celtx→FD by paste becomes one element; fixed by File>Open RTF/TXT (user error; discoverability problem).
- BUG:Celtx:needs internet for PDF export/typesetting; page count inaccurate until typeset; non-standard Tab/Enter (Keyboard flow).
- USEFUL:Keyboard flow (MMS) — "you need to know two keystrokes to start; tab and enter".
- Updates/upgrade policy — "big apps… development cycle is so very slow"; MMS same version 6+ years; FD8 "first version in a long while that has sorted out some long standing bugs"; MMS "don't charge for upgrades and give free tech advice which FD does not" (Customer support).
- USEFUL:Version history/backups (Scrivener snapshots) + live page count — Celtx desktop lacks "version snapshots and being able to see the page count as I type".
- Licensing/activation — FD 2 activations, MMS 3; FD install limit caused a user to wish they could write from home ("wishing I hadn't left my laptop at work"); Celtx "write from anywhere".
- USEFUL:Tagging/breakdown — FD "makes doing production breakdowns very simple"; Celtx scheduling/breakdowns/storyboard.
- USEFUL:Focus/distraction-free — Fade In "clean, and modern interface, that makes you want to write. Very responsive".
- PRO — editor/producer claims; Celtx community manager (vendor) present.
- Mac vs Windows — MMS "Windows version is several releases behind" (~2018).

## use-101 — Stage 32 "Final Draft only acceptable script format?" (~2013; raw s32_1; 127 KB — read via keyword windows, see threads_K note)
- BUG:Final Draft:high CPU when idle (FD8/9 era, ~2013) — "taking up to 50% CPU even when you're staring at a blank page"; also "very irritating bugs and shortcomings I haven't seen the FD developers acknowledge".
- USELESS:Dual dialogue (FD) — "FD turns dd into some kind of pic or locked section of text, so you have to undual edit, then dd it again".
- WISH/regression: two-column (AV) scripting "which FD dropped in FD8 sadly".
- WORKAROUND:two-app pipeline — "write in Fade In and import to FD9 for submission"; draft in Scrivener → polish in FD or Word.
- USEFUL:Index cards/corkboard (Scrivener binder) — "binder system is one of, if not the strongest feature"; "fantastic for plotting and building the story".
- BUG:Scrivener:dialogue across page break not formatted correctly; Scrivener "poor granularity for reporting".
- USEFUL:Real-time collaboration (FD, 2013) — "only advantage FD has over the others is that it gives you the ability to collaborate across the Internet".
- USEFUL:Production reports (FD) — asked whether MMS has same "Reports" capability.
- PRICE — Fade In $50 vs FD $250; FD "overpriced and underdeveloped"; "Final Shaft Tax".
- BUG:Word/other import — Word→Trelby import "a real pain"; Trelby lost data in older Android versions (hearsay).

## use-113 — Stage 32 "Found a deal on Final Draft." (~2017; raw s32_13)
- BUG:Final Draft:FD9 froze then would not open on Windows 10 (cdintf400.dll error); FD support uninstall/reinstall failed at first, eventually fixed "after several attempts with the instructions from the Final Draft tech" (fixed for that user). Customer support: slow but eventually resolved.
- BUG:WriterDuet:FDX export not matching latest FD (~2017) — "their Final Draft exports haven't matched the latest version of FD so I can't use it in Movie Magic or Gorilla" for breakdowns → bought FD (SWITCH-TO:Final Draft:production interop). USEFUL:Tagging/breakdown (FDX into MM Scheduling/Gorilla).
- USEFUL:Mobile app (FD iPad) — "most of all I love FD for iPad. The UX is a dream".
- PRICE — FD10 $129 deal (StackSocial); annual promo; user suspects forced upgrades.

## use-114 — Stage 32 "Has Apple just pottied on Final Draft again…" (~2020; raw s32_14)
- BUG:Final Draft:FD10 crashes on opening after macOS 11 Big Sur update; OP self-resolved via FD KB article "Final-Draft-crashes-on-macOS-11-Big-Sur" (fixed via KB workaround). Mac.

## use-115 — Stage 32 "A Final Draft 13 update question" (~2023, replies to ~2025; raw s32_15)
- BUG:Final Draft:random crashes FD12 — "even that version is still giving me issues...random crashes".
- BUG:Final Draft:FD13 regular crashes, "I think they fixed it recently" (~2025; fixed? reportedly).
- BUG/Licensing/activation:FD13 login — "Until FD-13 when they changed the whole system's log-in. THIS HAS BEEN THE WORST EXPERIENCE" (~2025). Codes: Licensing/activation (USELESS).
- USELESS:feature bloat — FD12/13 "more stuff than I need as a writer" (non-producer).
- Mac vs Windows — "more problems using FD on Apple computers than Windows PC" (two users agree); Celtx "save even if my computer crashes" (Cloud sync/backup USEFUL).
- Mentions "a lot of hate for 13 over at the reddit screenwriting forum" (secondhand).

## use-116 — Stage 32 "Script writing software" (~2020; raw s32_16)
- BUG/Licensing/activation:FD trial key not accepted ("I was sent a key for the 30 day trial software which was not accepted"); Trelby/WriterSolo/Arc Studio also failed to launch or work properly on Win10 for OP; Fade In "worked immediately and is totally intuitive" → SWITCH-TO:Fade In:works out of the box.
- USEFUL:Keyboard flow (Fade In) — "built in handy shortcuts".
- USEFUL:Formatting/pagination (FD) — "does all the formatting for me".
- BUG:interop + Revision mode — converting between brands "problematic… doing revision drafts (blue, pink...)".
- USEFUL:Index cards/corkboard (Scrivener) — "much better at planning than Final Draft"; WORKAROUND:Scrivener to break story/research + write in FD ("not fond of the way it handles writing and exporting the screenplay").
- BUG:Celtx:glitchy.
- USEFUL:SmartType/autocomplete-like inference (Highland 2) — "No more searching for whether you want V.O. or dialogue… You type a name and immediately start writing dialogue".
- USEFUL:Fountain support — plain-text Fountain, afterwriting.com.
- USEFUL:Word/other import — Word→RTF→FD formats; FD "doesn't understand .docx… You lose most of the formatting".
- PRICE — FD trial cannot export PDF; FD iPad ~$10; Mac-only Highland (Windows user wishes).

## use-117 — Stage 32 "Software Ideas??" (~2016; raw s32_17)
- USEFUL:FDX import/export (Fade In, WriterDuet).
- Undocumented features (WriterDuet) — "some of those very nice features I have not found any documentation for whatsoever".
- SWITCH-FROM:Celtx:moved desktop→online only → WriterDuet (easier); Celtx Android/desktop free.
- PRICE/Updates — Fade In "Buy once, use always (unlike subscription-based hostageware)… FREE incremental upgrade, developers respond to comments and feature suggestions" (Updates/upgrade policy USEFUL; Customer support USEFUL).
- USEFUL:Mobile app + Index cards (Celtx Card app → web sync; Celtx Script app phone/tablet; access control for sharing).
- WORKAROUND:Scrivener for story structuring + Fade In.

## use-118 — Stage 32 "Moving from Final Draft- Recommendations needed" (~2019; raw s32_18)
- Licensing/activation (FD) — Mac→PC: deactivate Mac licence, reuse on PC, no repurchase (cross-platform licence USEFUL).
- BUG:interop — "Pretty much all software will import from Final Draft… none do so perfectly"; tip: elements set to "General" won't be interpreted by other apps (WORKAROUND).
- MMS "fewer issues than FD, especially when going between Apple and PC".
- USEFUL:Word/other import (WriterDuet paste auto-detects formatting).
- Legacy .FDR files need old FD on old Mac to convert to FDX (WORKAROUND).

## use-119 — Stage 32 "Final Draft vs other software" (~2023; raw s32_19)
- USEFUL:Beat Board (FD) — "The beat board is just about the most useful tool I've seen in any screenwriting software" (10+ yr FD user).
- WISH/USEFUL:Cloud sync/backup — Arc Studio user: FD not cloud based, "have to backup… with Arc I can pick up my draft anywhere"; wants browser access without OneDrive on public machines; replies: save FD files to OneDrive/iCloud, FD KB sync articles (WORKAROUND:cloud folder). "Strange that FD doesn't have a cloud auto backup".
- Updates/upgrade policy — FD "release a new version every year without really any new, useful feature updates outside of little tricks and gadgets".
- PRICE — subscription aversion vs Arc annual sub.
- Page counts vary in other software → annoys line producer/1st AD (interop, PRO-ish).
- USEFUL:Real-time collaboration (WriterDuet) free cloud for collaborating online.
- PRO — writer got FD on first assignment: "I loath even having to open it as it feels like something from the 90's"; "industry standard" = .fdx file format, not interface.
- WORKAROUND:Google Docs draft then reformat.

## use-120 — Hacker News "Show HN: Arc Studio Pro – Collaborative Editing/Version Control for Screenplays" (2018-09-17; 75 pts, 33 comments; https://news.ycombinator.com/item?id=18005172)
- USEFUL:Revision mode/colours — vendor notes screenwriters "already had a notion of version control… blue draft, pink draft" (item 18006431); production-company commenter needs "Revision aka colored (replacement)pages, excerpts for set dressers" and hopes to "replace Final Draft at our company someday" (18006877) — PRO.
- USEFUL:Real-time collaboration / Version history — vendor positions OT collaboration + automatic versioning (18006183); skeptic: WriterDuet already offers collaboration and replacement pages, FD offers revision pages (18011017, 18011078).
- PRICE — monthly rental questioned: "I could probably tolerate the monthly rental as long as new features are coming in" (18006934); Amazon Storywriter short lifespan cited as risk.
- WISH:Cloud sync/backup to own Drive — wants file stored in Google Drive using Drive revision history (18007403); vendor plans Drive/Dropbox backups "to avoid data lock in" (18007168).
- USEFUL:Fountain support (18006567).
- Highland described as Mac-only minimal Fountain editor (18008627, vendor view).

## use-121 — Hacker News "Fountain – A markup language for screenwriting" (2015-10-31; 147 pts, 50 comments; https://news.ycombinator.com/item?id=10482517)
- BUG:Final Draft:reputation — "FD is a pile of crap that chugs, crashes, and can eat your file" (10483504, hearsay); "IE of screenwriting software… far less buggy" one-man alternatives (10485224).
- USELESS:collaboration absent (FD 2015) — "zero network-enabled features… only groupware-oriented feature is coloring pages" (10484939); correction: colored pages are about locked production pages (10485585) → Locked pages/A-pages.
- USEFUL:Fountain support — "lets me screenwrite like how I code"; vim/git/Dropbox; co-writer uses afterwriting; "vim + fountain + git is a winning combo" (10482806, 10483406). WORKAROUND:version control via git (no co-writers use git; 10482754).
- WISH:free Fountain→PDF on Linux (10482754/10485744).
- Origin: Fountain driven partly by wanting to write on iPad when FD lacked iOS (10482723) → Mobile app.
- USEFUL:Index cards/corkboard (Scrivener) — "hard to move away from Scrivener… It is just fantastic" (10482849).
- PRO-adjacent: company parses PDFs for breakdown/sides generation (10484223) → Tagging/breakdown.
- PRICE — Fade In $50, WriterDuet free/$99 (2015) (10485224).

## use-122 — Hacker News "Emacs Tools for Screenplays (2014)" (2020-01-20; 49 pts, 17 comments; https://news.ycombinator.com/item?id=22102252)
- USEFUL:Locked pages/A-pages — "doubt the emacs plugin can lock pages, which totally rules it out for production… you add page 32a" (22112929); Fountain Mode author proposes syntax for forced page numbers (22113588).
- USEFUL:Formatting/pagination (FD) — "handles the formatting automatically and correctly, so you can just write" (22112790).
- USELESS:story-management features — film-major screenwriter: "Other programs have a bunch of 'story-management' features that I find bloated and useless" (22135250); WORKAROUND: Org-mode file for brainstorming/outline + Fountain Mode for script; WISH: integrate outline notes with script (22135268).
- USEFUL:Fountain support — VS Code Fountain plugin live preview + PDF (22112270).
- WISH:research/character-arc cross-referencing — "a tool that allows good research tracking and cross-reference (… character arcs/plotlines for fiction…)" (22111506) → task 06.
- FDX conversion via WriterDuet free account (22135280) — WORKAROUND.

## use-123 — Hacker News "Scrite: Open-Source Scriptwriting Software" (2020-07-12; 29 pts, 4 comments; https://news.ycombinator.com/item?id=23815439)
- No substantive feature/bug discussion (comparison to Trelby asked; build consistency). No codes.

## use-124 — Hacker News "The Screenplay Format Reference" (2021-03-01; 28 pts, 22 comments; https://news.ycombinator.com/item?id=26306809)
- USEFUL:Fountain support — student wants version control for assignments (26312947).
- SWITCH-FROM:Final Draft → Highland — "Speaking as someone who hated FD for years and years, highland blew my mind" (26320408).
- "Most screenwriters I know use Final Draft… pretty good product" (26313337, 26318051); "no matter what, you'll need Final Draft format" (26320280) → FDX import/export.
- Format rationale: margins for department annotations (26312885), one page ≈ one minute.

## use-125 — Hacker News "Apply Claude Code on Screenwriting" (2026-07-15; 6 pts, 1 comment; https://news.ycombinator.com/item?id=48922399)
- No substantive discussion (AI out of scope anyway). No codes.

## use-126 — Hacker News "How I Wrote the Screenplay for 'Arrival'…" (2016-12-03; 351 pts, 118 comments; https://news.ycombinator.com/item?id=13097103; software sub-threads read via keyword filter, 32 of 118 comments)
- WISH/USELESS:Images (FD) — "Final Draft costs $250 and can't even support image embedding is ridiculous" (13100235); WORKAROUND: illustrated TV screenplays assembled in Word (13100763); counter-view that images shouldn't be added (13101288).
- BUG:Final Draft:no Unicode/UTF support (2016) — "no support for UTF at all. Real fun writing in other languages… Fade In saves the day" (13100415).
- USEFUL:SmartType/autocomplete, Scene numbering, Revision mode, Production reports — "word completion for characters, scenes… consistent numbering and revision system… reporting" (13101267); "hotkeys, formatting based on element type, and autocomplete… alternate dialogue… scene numbering and reporting… omit… watermarking, script locking" (13101658) — Alternates (alts), Locked pages.
- USEFUL:Script compare (Fade In) + Customer support — writer emailed Fade In dev for a diff: "A day or two later it was in. I use it now constantly" (13102793).
- FD "notorious slow mover" (13102793) → Updates/upgrade policy.

## use-127 — Hacker News "The 'Dune' Screenplay Was Written in Movie Master on MS-DOS" (2021-10-26; 180 pts, 214 comments; https://news.ycombinator.com/item?id=29000175; keyword-filtered, 28 of 214 comments)
- USEFUL:Focus/distraction-free — focus/no-distraction rationale for old software (29004036, 29001485).
- USELESS:accounts/cloud/telemetry/subscription — "Maybe he doesn't want to have to create an account… disable cloud saves… pay a subscription fee" (29000675) → Licensing/activation, Cloud sync (anti).
- Script security via offline machine (29001621).
- Mostly general nostalgia; no screenwriting-app-specific bugs.

## use-128 — Hacker News "Lessons Learned from Trying to Break into Professional Screenwriting" (2017; https://news.ycombinator.com/item?id=14014962) — nothing on software beyond "use some software to help you get the hang of the format". No codes.
## use-129 — Hacker News "Courier Prime: It's Courier, Just Better" (2019; 444 pts, 94 comments; https://news.ycombinator.com/item?id=18802628) — typography only; Trelby dev recommends Courier 10pt (18804823). No app-feature codes.
## use-130 — Hacker News "The Tools I Use to Write Books (2018)" (2022; https://news.ycombinator.com/item?id=31394719) — Highland "good, but quirky, especially for non-screenplay applications" (31428484); Fountain low barrier. Minor: USEFUL:Fountain support.

## use-132 — Literature & Latte forum "Scrivener as the main screenwriting program" (2025-08-27 → 2026-05; 38 posts, 1,415 views; https://forum.literatureandlatte.com/t/scrivener-as-the-main-screenwriting-program/150039) — posts read truncated at ~700 chars each
- USEFUL:Index cards/corkboard + Outline (Scrivener) — professional US screenwriter (PRO): "Scrivener's organizational tools are so good that I use it AND Final Draft at the same time" (#5).
- WORKAROUND:two-app round trip — write pages in FD → Paste Text to Screenplay in Scrivener → export FDX → FD for formatting/PDF (#5); ideation chain Notes→Scapple→Scrivener (#15); Curio for ideation/index cards/mind maps, embedding a Scrivener doc (#24, PRO).
- USEFUL:Formatting/pagination (FD) — "One of the benefits of pasting pages into Final Draft is that you get correct pagination… essential when you're looking at the overall length" (#7).
- Vendor (L&L staff) disclaims Scrivener as full screenwriting tool: can only output "proofing level copies" (#3); cross-app pagination drift explained by font metrics/kerning (#31) → BUG:interop pagination.
- USEFUL:Locked pages/Revision mode/Scene numbering (production) — "you need something like Final Draft for the production features… colored pages, A/B versions and keeping all the numbers straight" (#22, PRO).
- USEFUL:Mobile app (FD Mobile) — "Final Draft Mobile to be the best screenwriting experience on that tablet… I dislike the Fountain-based apps like (beat) and Highland" (#9).
- WISH — "I would also buy this in an instant — even if it was priced at Final Draft levels. The Scriv paradigm… more suitable to screenwriting" (#17) (i.e. Scrivener-style organisation in a dedicated screenwriting app).
- WISH:Scapple (freeform brainstorm canvas) on iPad (#26).
- Font: Courier Final Draft/Courier Prime/Fade In Courier Screenplay preferences (#38–41).

## use-133 — L&L "Will Scrivener substitute for Final Draft?" (2015-11-23; 6 posts, 4,355 views; https://forum.literatureandlatte.com/t/will-scrivener-substitute-for-final-draft/31985)
- BUG:interop pagination — Scrivener approximates pages; lines wrap differently in FD (#3).
- USELESS:FD UI — "clunky and cludgy, like it was written 30 years ago" (#5); BUG:Final Draft:crashes (reputation) + PRICE — "inferior, old technology that crashes… overpriced" (#6).
- SWITCH-TO:Fade In / WriterDuet — free WriterDuet, Fade In $50; afterwriting syncs to Google Docs/Dropbox (#6).
- WORKAROUND:Scrivener for outlining/planning in Fountain, Fade In for "heavy lifting" (#6).

## use-134 — L&L "Screenplay writing" (2023-12-04; 10 posts, 1,449 views; https://forum.literatureandlatte.com/t/screenplay-writing/137977)
- WISH:Scene numbering in Scrivener — added scene numbers manually (#7) (WORKAROUND).
- BUG:Scrivener:dialogue continuation across page breaks; UK stage-play export to WriterDuet/Fade In "a mess (via pdf, fdx, fountain)" → SWITCH-TO:WriterDuet (free) for stage plays (#9). Templates (UK stage play).
- USEFUL:Word/other import (Fade In imports Scrivener; FD does not) (#3).
- Aspiring writer; Windows; Fade In recommended (#4–5).

## use-135 — L&L "Scrivener 1 script settings, FDX format" (2026-01-29; 12 posts; https://forum.literatureandlatte.com/t/scrivener-1-script-settings-fdx-format/152950)
- BUG:interop — Scrivener compile to FDX imported into Fade In shows "268 blank pages (for a 60 page script)" (#3); fixed by Export (not compile) to FDX + WriterSolo (#4–6) (WORKAROUND).
- USEFUL:Formatting/pagination (MORE)/(CONT'D) — needed only FD for those (#1).
- Mobile: FD Mobile/FD Go "best mobile screenwriting app"; Fade In iOS "modal input boxes… Intolerable" (#7, #9) → USELESS:Mobile app (Fade In iOS UI); counter: other user had no issues (#8). FD Go moved "$10 all-in to $10/yr" subscription (#9) PRICE.
- PRO-adjacent: always output final FDX from FD "because there are less problems downstream… more compatible with production software" (#7) → FDX import/export, Tagging/breakdown.
- Fade In: on Linux, cheaper, "significant features that Final Draft doesn't have" (#10); FD advantages in production (#10).
- Licensing: Fade In demo full-featured, nags every 10 pages, watermark (#2).

## use-136 — L&L "A-list Screenwriters call out Scrivener flaws at AFF 2017 event" (2017-11-24; 3 posts, 5,612 views; https://forum.literatureandlatte.com/t/a-list-screenwriters-call-out-scrivener-flaws-at-aff-2017-event/38486)
- BUG:Scrivener:screenplay formatting (spacing, page headers wrong) in a script critiqued on Scriptnotes ep. 326 (secondhand) (#1); WISH: "make standard screenplay output simpler and easier" (#1).
- Notes Scriptnotes spent "an entire episode criticizing… Final Draft" (#2) (secondhand; slice L).

## Beat (lmparppei/Beat) GitHub issues — note: issue trackers over-represent bugs by design; developer = OWNER replies. Selected by comment count (top of 100 most-commented) + user-facing relevance.
### use-137 — #40 "[Feature Request] Character Mapping Report Based on Appearances" (2021-01-13 → closed 2021-01-25; 6 comments; https://github.com/lmparppei/Beat/issues/40)
- WISH:Character tools — "a map of the script showing where characters come in and out of the story… whether a character 'disappears'"; cites Trelby's character-appearance graph; wants colour. Owner implemented as plugin ("Map Character Appearances"). → task 06 (character tracking/visualisation demand; existing in Trelby + Beat plugin).
### use-138 — #39 "[Feature Request] Name Database" (2021-01-12; 5 comments; https://github.com/lmparppei/Beat/issues/39)
- USEFUL/WISH:Character tools (name database) — Trelby name DB "used to use it almost every day"; WORKAROUND: BehindTheName website; implemented as Beat plugin same week.
### use-139 — #107 "Two small suggestions re: revisions" (2022-02-14; 16 comments; https://github.com/lmparppei/Beat/issues/107)
- WISH→implemented: Revision mode/colours — jump to next/previous revision (for updating a translated script), clear all revision marks (took "almost a minute"); owner adds "Screenplay" menu grouping revisions, scene-number locking, title page; "Commit Changes". USEFUL:Locked pages/Scene numbering (production menu). Fixed in 1.931f.
### use-140 — #104 "Suggestion: Add different number of asterisks to different revision generations" (2022-01-28; 12 comments; https://github.com/lmparppei/Beat/issues/104)
- WISH→implemented: Revision mode/colours — per-generation asterisks; revisions renamed First/Second/Third/Fourth; hide/show revisions; revision colours exported to FDX.
### use-141 — #93 "Suggestion to allow notes to print with script" (2021-12-29 → 2023-09-25; 7 comments; https://github.com/lmparppei/Beat/issues/93)
- WISH→implemented (1.99.69): Notes/ScriptNotes/comments — print notes, section headings, synopses with script. (Scene summaries/synopses.)
### use-142 — #138 "Bug: Text in editor is constantly moving" (2023-10-31 → 2024-04-02; 30 comments; https://github.com/lmparppei/Beat/issues/138)
- BUG:Beat:text wiggle/anti-aliasing with caret blink, Beat 1.997.0, macOS Sonoma, M1 Pro; owner attributes to TextKit 1/2 change in Sonoma; closed 2024-04. Mac.
### use-143 — #127 "Bug: Export to PDF and print crashing app since updating to 1.97.4" (2022-11-15 → 11-17; 28 comments; https://github.com/lmparppei/Beat/issues/127)
- BUG:Beat:PDF export/print crash after auto-update (1.974, ARM Mac); WORKAROUND: export on another machine; closed in 2 days. PDF export.
### use-144 — #163 "Bug: Crashing when typing after latest update" (2025-01-19 → 2025-10-24; 16 comments; https://github.com/lmparppei/Beat/issues/163)
- BUG:Beat:iPad crashes while typing/backspacing, work not saved; iOS 17/18 text-view change suspected; patches did not fix for reporter for weeks. Mobile app. Performance/stability.
### use-145 — #180 "Bug: Crashes whenever I try to save project" (2025-10-01 → 12-22; 13 comments; https://github.com/lmparppei/Beat/issues/180)
- BUG:Beat:crash on save (Beat 2.0.x, macOS); WORKAROUND: deleting backup/autosave files stopped crashes; owner reopened as unsolved. Version history/backups.
### use-146 — #209 "Bug: Files gone after update" (2026-09-27; 4 comments; https://github.com/lmparppei/Beat/issues/209)
- BUG(perceived):Beat iPad — scripts missing from library after update; found in "On my iPad" folder (file location confusion; no data loss). Cloud sync/backup (iCloud vs local) confusion. Owner: "latest version has some unfortunate bugs".
### use-147 — #162 "So many problems now" (2024-08-31 → 12-03; 7 comments; https://github.com/lmparppei/Beat/issues/162)
- BUG:Beat:transitions left-justified, cursor jumps, characters replaced/garbled near scene headings → SWITCH-FROM:Beat:bugs → bought Fade In ("This problem became so bad I had to use a different editor. I bought Fade In"); owner could not reproduce; closed without fix confirmation.
### use-148 — #178 "It's not free!" (2025-08-30; 4 comments; https://github.com/lmparppei/Beat/issues/178)
- PRICE — iOS Beat costs €12.99 one-time despite "free and open source"; owner explains funding.
### use-149 — #134 "Bug: Index Card view error" (2023-08-10 → 08-29; 9 comments; https://github.com/lmparppei/Beat/issues/134)
- BUG:Beat:Index cards view error on macOS 10.14 (JS replaceAll unsupported); fixed in 1.996.4. Index cards/corkboard.

## Trelby (trelby/trelby) GitHub issues — open-source revival era (2022–2026)
### use-150 — #32 "How should scene/page locking and revision marks be implemented." (2024-09-19, open; 18 comments; https://github.com/trelby/trelby/issues/32)
- WISH:Locked pages/A-pages + Revision mode/colours — user request for page/scene locking and revision marks for production; maintainers: "it's 1% feature and adds 90% complexity" (2025-01-02) — production features seen as niche by free-tool devs; Fade In cited as model (toggle locking on/off).
### use-151 — #36 "Meta thread for any potential future for trelby" (2024-09-23; 21 comments; https://github.com/trelby/trelby/issues/36)
- USEFUL:Fountain support / plain-text file format — long-time user (12 years, ~400 shorts) values simplicity; "screenwriting deserves a libre equiv to fade in pro or final draft"; maintainer: keep format human-readable so you can open it without Trelby (Version history/backups; data longevity). Bought Fade In "mostly because they supported Linux" (Linux = pull factor).
### use-152 — #51 "A few issues with 2.4" (2024-12-27 → 2025-01-03; 24 comments; https://github.com/trelby/trelby/issues/51)
- BUG:Trelby:2.4 import of >2000-page document truncated at 705 pages; scrollbar/mouse-wheel scrolling broken (fixed 2.4.12); Alt-key crash (not reproduced). Linux/GTK. Word/other import.
### use-153 — #19 "Strange freezing up every 5-10 minutes." (2024-01-23, open; 11 comments; https://github.com/trelby/trelby/issues/19)
- BUG:Trelby:keyboard input freezes every 5–10 min on Linux (GTK); persists in flatpak (2025-03), possibly Windows pip build (2025-10); WORKAROUND: old Python-2 v2.2 via Wine. Unfixed.

## KIT Scenarist (dimkanovikov/KITScenarist) GitHub issues
### use-154 — #957 "Cards / Acts issues" (2021-11-16, open; 9 comments; https://github.com/dimkanovikov/KITScenarist/issues/957)
- BUG:KIT Scenarist:cards view loses cards after ~40, acts turn into cards, act markers tangle when moving scenes between acts; WORKAROUND: recreate act via "Convert to Folder"; vendor: can't reproduce, KIT discontinued in favour of Story Architect (Starc) "much more stable cards module" (2023-05). Index cards/corkboard; Outline Editor/structure lanes. User otherwise "really happy… great piece of software" once keyboard shortcuts learned (Keyboard flow USEFUL); USELESS: "SCENE CHARACTER button… I ever used it once".
### use-155 — #880 "collaborating Problems" (2020-04-26; 7 comments; https://github.com/dimkanovikov/KITScenarist/issues/880)
- BUG:KIT Scenarist:real-time collaboration — just-written text disappears, changes not propagated, cursors visible but text not, character colours reset (0.7.2 rc9h; Android client involved); vendor says fixed later (2021-04). Real-time collaboration.
### use-156 — #926 "Idea - add a feature to add reference photos and videos to scene in the script" (2020-09-05; 5 comments; https://github.com/dimkanovikov/KITScenarist/issues/926)
- WISH:Images — link reference photos/videos to scenes, icon beside scene opens floating window; vendor: "Nice idea!… Will be implemented in the Starc". Aspiring writer.
### use-157 — #931 "Add a option to save all characters 'Characters Speaking Parts' by one click…" (2020-09-12; 6 comments; https://github.com/dimkanovikov/KITScenarist/issues/931)
- WISH:Character tools — export every character's dialogue in one click to study a character "a little deeper" and improve dialogue in Google Docs (WORKAROUND: per-character export one by one). Vendor: "very specific case". → task 06 (character-focused review).

## L&L threads read via WebFetch (HTML page, model summary of each post; raw JSON API rate-limited from 2026-12-16 ~mid-session)
### use-158 — L&L "World building and character building tools" (2020-09-07 → 2021-10; 22 posts, page 1 = 20 posts read; https://forum.literatureandlatte.com/t/world-building-and-character-building-tools/51328)
- WISH:Character tools — social-media-style character profiles, map pins linked to locations, notes tab; uses Campfire/World Anvil externally (#1) → WORKAROUND:external apps.
- WISH:Character tools (dynamic) — ex-StoryMill user wants character maps and location maps "that update automatically from manuscript mentions, plus a dynamic timeline"; Scrivener metadata "does not dynamically tie in to the mentions of the characters in the story" (#8) → task 06 strong signal.
- USEFUL:Character tools/Outline (FD) — "Final Draft handles plotting and characters but has a weak prose editor"; Plottr covers all but world-building (#9); leans to FD for "the planning features" (#11).
- WORKAROUND:templates — custom character/world templates filled in after drafting "to document the novel, not to plan it" (#7); vendor suggests keywords to assign characters to scenes + corkboard (#2, staff).
- Screenwriter: FD "best screenwriting app", WriterSolo free ~80% of features; Wiki Links / Obsidian / Hypernotes for two-way world-building links (#20) → WORKAROUND:linked-notes apps.
- (Mostly novelists; screenwriting relevance moderate.)
### use-159 — L&L "Potential Scrivener buyer/user - moving text between Scrivener and Movie Magic" (2021-03-20; 7 posts; https://forum.literatureandlatte.com/t/potential-scrivener-buyer-user-moving-text-between-scrivener-and-movie/95027)
- WISH (two-sided) — "Scrivener's screenplay formatting were industry standard and that Screenwriter or Final Draft had Scrivener's organizational features" (#3) → gap: outlining/organisation + production-grade formatting in one app.
- BUG:Final Draft:pasted all-caps action lines misread as character names (#2, pro screenwriter).
- BUG/limitation:MMS Windows cannot import/export FDX (Mac-only) (#3, #6) → Mac vs Windows parity; WORKAROUND: Word/RTF as conduit "too cumbersome for whole screenplays" (#3).
- USEFUL:FDX import/export; WriterSolo recommended free no-cloud.
### use-160 — L&L "Slugline screenwriting app" (2013-04-19; 11 posts; https://forum.literatureandlatte.com/t/slugline-screenwriting-app/22100)
- USEFUL:Fountain support + Cloud sync (Slugline Dropbox; "Dropbox integration is easy"), SmartType/autocomplete (#2); outlining/commenting in Markdown mode (#6).
- BUG:Slugline:Dropbox autosave false permissions error (2013, reportedly being fixed) (#2); hidden settings note appears on import into Scrivener (#2, #4).
- USELESS: Preferences menu "a joke" (#2); Slugline lacks reference-material support, "a step back from index cards" (#7, competitor dev).
- WORKAROUND:co-writing — moved to Fountain + Markdown notes because co-writer on iPad and sharing .fdx difficult; final formatting in Highland/FD (#10); Fountain first drafts free you from formatting worries (#11).
- PRICE — $40 app without demo too risky (#5–6).
### use-161 — L&L "Scrivener, the iPad & a lost screenwriter" (2012-03-15; 28 posts, page 1 = 20 posts read; https://forum.literatureandlatte.com/t/scrivener-the-ipad-a-lost-screenwriter/17266)
- WISH:Mobile app — no easy way to exchange screenplays between Scrivener and iPad (2012) (#1); WORKAROUND chains: TXT→Celtx (scenes import as Shots, garbled non-ASCII) (#2), FDX via Scripts Pro (#7), Fountain in Scrivener → Fade In → FD (#11).
- BUG:Scrivener:sync moves .fountain files to trash; rename to .txt (#16); Scripts Pro sync unreliable; Storyist recommended (#16).
### use-162 — L&L "Screenwriting elements change on their own" (2020-03-19; 23 posts, page 1 = 20 posts read; https://forum.literatureandlatte.com/t/screenwriting-elements-change-on-their-own/49283)
- BUG:Scrivener:script elements (Dialogue→Character/Stage Direction) change on their own, macOS, 2020; reproducible case logged by staff; no fix confirmed on page 1. WORKAROUND: write in WriterSolo or FD and Paste Plain Text As Screenplay; outline in MindNode/Dynalist (#3, #5, #8).

## use-163 — Stage 32 "Celtx took a dump: can you recommend a free scriptwriting software?" (~2016; 22 likes; raw s32_20)
- BUG:Celtx:not saving all text + PDF formatting "way off" (~2016) → SWITCH-FROM:Celtx; latest Celtx release "sorely lacking".
- USEFUL:Word/other import (WriterDuet) — format plain text on tablet, upload, WD reformats: "Even FD can't do that"; Celtx issues with speech-to-text (Dictation).
- USEFUL:Fountain support — notes/sequence/beat headings "great for structure".
- PRICE / anti-subscription — WD free version online-only ("if their servers go offline, you're SOL"); Adobe Story "ransomware" subscription; Fade In one-off.
- WORKAROUND:Fade In → delimited RTF → Scrivener for novelisation; Word "incapable of keeping track of scenes, locations and characters".
- USEFUL:Formatting/pagination (FD) — "software I am not constantly messing with".
- Proofreader exported a client's Fade In script to FDX to work in FD (preference/interop).

## use-164 — Stage 32 "Screenwriting Programs" (~2021, replies ~2022; 40 likes; raw s32_21)
- BUG:Movie Writer Pro (Steam): auto "Fix" removes words/sections.
- USEFUL:Index cards/corkboard + Story Map (Causality) — "lets me create whiteboards and index cards for scenes" for multiple episodes ($7.99/mo).
- USEFUL:Outline (Arc Studio) — "great if you are creating whole series with beat sheets for different episodes" (TV).
- USELESS:StudioBinder scene numbers in headings by default (spec vs shooting script).
- PRICE — FD sales ($149 Memorial Day), 50% edu discount; subscription unaffordable on disability income; FD/Fade In trials watermark PDFs; WriterDuet 3 free scripts then $9.99/mo.
- USEFUL:Mobile app (WriterDuet iOS); FD12 "does have some quirks".
- SWITCH-TO:Final Draft — started on WD, "changed to Final Draft. So much better" (mentoring producers used it).
- FDX import "almost accurate on page… if you're going into production, buy the same platform for scheduling" (interop; Tagging/breakdown).

## use-165 — Stage 32 "Scriptwriting Software" (~2020; 21 likes; raw s32_22)
- USEFUL:Revision mode/colours + Tagging/breakdown + PRO advice — "If you want to be an Asst/television Script Coordinator, master FD… revision mode, breakdown, printing"; FD WGA registration portal; PRICE: "you got to pay extra $$ for updates".
- USEFUL:Real-time collaboration (WriterDuet).
- USEFUL:Beat Board + Story Map/timeline (FD11) — "settled on Final Draft 11 because of its story ribbon and beat board tools"; USEFUL:Dictation (FD11 Mac speech-to-text; "windows version, not yet") → Mac vs Windows parity gap.
- USEFUL:Character tools (FD) — "sets up Beats, and allows you to create character backgrounds".
- PRO — writer drafts in Scrivener, "begrudgingly fire up Final Draft 11 and travel back in time to… mid-nineties" for collaboration; FD iPad app for on-set rewriting "actually quite nice" (WORKAROUND:two-app pipeline; USEFUL:Mobile app).
- SWITCH-FROM:Celtx:cloud subscription (solo writer).
- Language support — Indian-language scripts in Word via Google Input Tools; Scrite supports Indian languages (Unicode/multilingual WISH).
- Mentions linked thread "Anyone use digital index cards" (followed up separately if reachable).

## use-166 — British Comedy Guide forum "Script writing software" (2011-01-19 → 2016-03; 3 pages; https://www.comedy.co.uk/forums/thread/19893/ ; /2/ ; /3/) — UK comedy/radio/sitcom writers
- USEFUL:Templates — UK formats (radio sitcom, sketch, play) matter; Celtx "more geared towards US movie format"; a member's free Word "Scriptwriters' Toolkit" offers 14 formats (self-promotion by its author); one Play format broken.
- USELESS/BUG:BBC Script Smart (Word macros) — "a nightmare… we can't edit it"; "Enable Macros?" box; co-writers "could *never* properly edit the scripts he sent me"; unmaintained → Word/other import, Real-time collaboration (co-writing friction).
- USEFUL:Formatting/pagination — auto-formatting gives "a sense of how long your scenes and speeches are"; FD8 (£30 used) "sorting out the formatting for you as you type".
- WORKAROUND:plain-text drafting (Notepad++/Vim), format at the end; Fountain + afterwriting free for sketches but "wouldn't use it for long form".
- SWITCH-TO:Fade In — after Windows→Mac (Script Smart unusable) and not getting on with Celtx; Fade In £30 "really happy".
- Cloud worry — Celtx web-only: "I worry that the scripts on there could be lost" (Cloud sync/backup USELESS/trust).
- USEFUL:Mobile app — "Final Draft Writer on an iPad… It's marvellous" (2016).
- Lock-in by habit — FD user: "can't be arsed to change horses midstream".

## use-167 — British Comedy Guide "Fade In Pro" (2014-06-05; 6 posts; https://www.comedy.co.uk/forums/thread/30349/)
- SWITCH-TO:Fade In:performance — "my little laptop not up to running Final Draft" (Performance/stability, FD).
- USELESS:Templates (Fade In 2014) — "limited templates" (UK formats).
- USEFUL:Cloud sync + Mobile app (Fade In) — "syncing stuff from my phone to my Mac… work while commuting".
- USEFUL:Customer support + Updates (Fade In) — dev "replies to any queries insanely fast… always updating the software to reflect feedback".
- USEFUL:Keyboard flow (Fade In) — "instinctively know the shortcuts… jump from dialog to action to transition without breaking stride"; SWITCH-FROM:Celtx.

## use-168 — British Comedy Guide "Writing software or manual?" (2014-07-16 → 08-07; 2 pages; https://www.comedy.co.uk/forums/thread/30554/ and /2/)
- USEFUL:Index cards/corkboard + research (Scrivener) — "virtual pin-board for blocking out your screenplay"; keeps notes, pictures, audio, web pages; owner of FD "just don't use it anymore - unless I have to work on someone else's SP already in FD".
- USELESS:feature bloat (FD) — "there are still great chunks of it I've never used".
- USEFUL:Formatting/pagination — (MORE)/(CONT'D) on page breaks a pain by hand; ScriptThing better than FD but FD "went down well with producers".
- PRO-adjacent: "As soon as… my work [was] seeing the light of recording day I was forced to buy final draft".
- USEFUL:Templates (Fade In BBC radio play template, Courier Screenplay font); MMS6 templates confusing; FD demo access code not found (Licensing/activation friction, 2014).
- USEFUL:Customer support (Fade In) — emailed dev Saturday, reply Sunday; "free of all the clutter" (Focus/distraction-free).
- Offline/cloud question — can Fade In save locally/offline (2014).

## use-169 — British Comedy Guide "Final Draft on offer" (2019-12-08; 7 posts; https://www.comedy.co.uk/forums/thread/35399/)
- USEFUL:Mobile app (FD iPad "pared down version really cheaply").
- USEFUL:Word/other import (FD) — import then assign elements block by block; "you shouldn't have to re-type anything".
- WISH/accessibility — writer needs 14–16pt font for drafting (low vision) then 12pt for submission; FD allows but "flashes up some stupid warning… about not being acceptable for Hollywood".
- PRICE — £70 off sale; Scrivener cheaper.

## use-170 — British Comedy Guide "What is the best software for writing Sitcoms?" (2007-11-17; 2 pages; https://www.comedy.co.uk/forums/thread/3838/)
- USEFUL:Text-to-speech/table read (FD, 2007) — "voice allocation option, so you can hear your script read out… helps you to spot errors".
- WISH:Templates (FD 2007) — "despite Final Draft having tons of templates none of them are for radio! So I still have to use ScriptSmart"; MMS vendor produced BBC Radio template on request.
- USEFUL:SmartType/autocomplete — "Having the character name pop up intuitivly"; writing same name repeatedly "a real bind".
- BUG:Final Draft:crash lost an entire rewrite (2007; "should have kept saving"); "final draft is ok but messes up alot".
- ScriptSmart (BBC Word template) free, "throws wobblies"; some write manually in Word.

## use-171 — British Comedy Guide "Final Draft etc." (2008-10-04; 3 pages; https://www.comedy.co.uk/forums/thread/9564/)
- BUG/PRICE:Final Draft "too buggy and overpriced" vs "Has the odd bug, but nothing that's made me want to bin it"; "less buggy than it used to be" with updates.
- USEFUL:Formatting/pagination + SmartType — "using proper scriptwriting software doubles my speed… you don't have to… even type the characters' names".
- USEFUL:Word/other import (FD) — start in text doc, import into FD, formats automatically.
- WISH:Templates — UK spec sitcom template where a page ≈ a minute (ScriptSmart/FD copy wastes paper).
- PRO-ish: UK TV writers reportedly use plain Word; others asked for FD files by email.
- Mac vs Windows: Word toolkit never ported to Mac (demand too low).

## use-173 — DVinfo.net forum "Final Draft - FADE IN:" (2003-02-16, reply 2009; 4 posts; https://www.dvinfo.net/forum/totem-poll-totally-off-topic-everything-media/6979-final-draft-fade.html)
- USELESS:Templates (FD6 Mac, 2003) — every FD template right-aligns "FADE IN:" like a transition; WORKAROUND (2009): change element to General. Minor; nothing new (counts toward stop rule).

## use-177 — Stage 32 "'Note Card' Apps" (~2023; 10 likes; https://www.stage32.com/lounge/screenwriting/Note-Card-Apps ; raw s32_24)
- WORKAROUND:Index cards/corkboard (free-form) — outlining a two-lead feature that crosses over in act three; "I don't want to do scene-header notecards like Final Draft or Writer Duet offer. Something more free form."; uses Padlet web app to "make scene cards, color code them by character, and move them around", then exports back to a text doc; Card Buddy ($20) considered → USELESS/WISH:Index cards tied to scene headings; WISH:free-form cards colour-coded by character (task 06 + task 05 Beat Board relevance).
- Paper/Google Docs back-and-forth; Amazon Storywriter cards dead; Save the Cat software "strangely expensive".
- USEFUL:Index cards/corkboard (Scrivener) — notecards "that can expand into outlines, then into full scenes", split screen with notes/alternate drafts/pictures; Scapple for free-form cards; One Stop for Writers for characters/worldbuilding; physical cards still used; Notion suggested.
- PRICE — Scrivener separate Mac/Windows licences.


<!-- ===== slice L (research/notes/task03/coding_L.md) ===== -->

# Coding — slice L (working-writer and expert voices)

Method: every source was read with WebFetch, using a prompt that pulled out the whole page's software discussion. These are podcast transcripts, blog posts and articles. None has a comment section we used, except use-216, where the comments were read via the same extraction. Codes follow `.claude/skills/reddit-user-research/SKILL.md` and use the canonical feature names in brief-addendum.md. Each source counts once per code. `PRO` means the speaker states a working context on the page (Scriptnotes hosts are working screenwriters, and the letters come from ADs, script coordinators or post supervisors as stated). Justifications are ≤25-word quotes or paraphrases taken from the extraction. Speaker names appear only where they are public professionals speaking on the record (podcast hosts and guests), never commenters.

**Concentration warning:** 19 of the 25 coded sources are johnaugust.com (Scriptnotes) pages, and most of them are two speakers, John August and Craig Mazin. John August owns Highland, a Final Draft competitor. Craig Mazin uses Fade In and calls Final Draft his "least favorite writing software" (use-200). Read the counts as "distinct episodes/pages", not as independent voices.

## use-200 — Scriptnotes 646 Industry Software (2024-07-15)
- PRO: hosts discuss their own productions.
- USEFUL:FDX import/export + WORKAROUND: Mazin writes in Fade In. His assistant converts scripts to FDX because the script supervisor's program only imports Final Draft files.
- SWITCH-FROM:Final Draft: "You start to see the problem with the closed system and the proprietary formats." (Mazin)
- USELESS:Locked pages/A-pages: Mazin asks why locked pages persist in PDFs. August calls them "ridiculous".
- USEFUL:Revision mode/colours: the blue/pink/goldenrod system is still used, now digitally.
- USEFUL/USELESS:Real-time collaboration: WriterDuet, Celtx and Arc "can be overkill for the single writer, but can be useful for team situations." (August)
- USEFUL:Web app: Scripto, described as "more like a Google doc", is used by late-night shows.
- PRICE: August jokes that Final Draft adds "a useless feature that no one needs, just so we can keep the lights on."

## use-201 — Scriptnotes 268, FD10 review (2016-09-27)
- PRICE: "There is literally no reason, none, to buy this upgrade" ($80). (Mazin)
- USELESS:UI clutter/toolbars [new code]: "Every square inch of the screen is filled with some doo-dad." (August) Only half a page is visible on a 13-inch screen.
- USELESS:Story Map/timeline: "It assumes that all scripts should be about 120 pages." (August)
- USELESS:Beat Board: "I really had a hard time envisioning anyone using this professionally." (August)
- BUG:Final Draft (FD10): collaboration allows one editor at a time, and the chat transcript is "gone forever" when the window closes.
- BUG:Final Draft: dual dialogue is "still a broken implementation in Final Draft." (Mazin)
- USEFUL:Alternates: Mazin says he proposed alternate lines to Fade In's developer, who shipped them free.
- USEFUL:Scene numbering: both apps handle 8A/A9.
- USEFUL:PDF export / USELESS:FDX import/export: "The industry standard is PDF." (Mazin) FDX matters mainly for scheduling import.
- WORKAROUND: Workflowy is a better outliner than the Beat Board.

## use-203 — Scriptnotes 236 transcript (2016-02-14)
- BUG:Final Draft: "when the Mac System Software gets updated, Final Draft breaks." (August)
- USEFUL:FDX import/export: FDX value lies in production breakdown and scheduling. "every good screenwriting solution offers an export to FDX" (Mazin)
- USEFUL:Revision mode/colours + Locked pages: Final Draft and Fade In are the production-level choices. "maybe 100 people in all of Hollywood" need that software. (August)
- PRICE: Final Draft "grotesquely more expensive" (~$200 vs Fade In ~$49). (Mazin)
- SWITCH-TO:Fade In: "for my money, Fade In is vastly superior" (Mazin)

## use-204 — Scriptnotes 497 (2021-05-21)
- USEFUL:PDF import: FD12's PDF import is mocked as catching up to Highland 1.0.
- USEFUL:Updates/upgrade policy: a free Fade In update added PDF watermarking, scene numbering and revision options.
- USEFUL:Scene numbering, USEFUL:Revision mode/colours, USEFUL:PDF export: same update.

## use-205 — Scriptnotes 349 (2018-05-15)
- WORKAROUND: Mazin outlines and writes treatments in Word, citing numbered lists and track changes. August uses Workflowy: "I like it. I don't love it."
- USEFUL:Alternates: Fade In "Alt" holds cut material inside the document.
- BUG:Final Draft: deleting text changes the formatting of the text that follows. (Mazin) August says it "reminded me of why Final Draft is so maddening."
- USEFUL:PDF import (Highland). USEFUL:Performance (launch speed comparison).

## use-207 — Scriptnotes 677 (2025-03-17)
- USEFUL:Locked pages: a letter from a script coordinator on a large TV series says script supervisor software (ScriptE, MovieSlate) ties notes to locked pages, so locking must stay.
- WISH: Mazin: "The companies that make the software really need to just make this very simple change" (key notes by scene).
- USELESS/USEFUL:Revision colours: the letter says "no one cares about keeping color names". August says "the concept of colored pages is good" (dated).
- WISH:Script compare: August struggled to reconstruct "what changed draft to draft" for an arbitration.

## use-208 — Scriptnotes 652 (2024-10-07)
- USELESS:Locked pages: first AD #1: "I loathe locked pages."
- USEFUL:Locked pages: first AD #2: "With unlocked pages, even small revisions will cause a chaotic cascade". A post supervisor asks writers to consider post's needs.
- USELESS:Revision colours: August: "the concept of color is silly". Mazin uses asterisks, not colours.
- USEFUL:Scene numbering: scene numbers are "the key" for editors. (Mazin)
- USEFUL:Real-time collaboration: WriterDuet and Scripto give "one central source of truth". (August)
- USEFUL:Version history + WISH: Highland versions files under the hood but does not show it to the user.

## use-209 — Scriptnotes 651 (2024-09-10)
- USELESS:Locked pages: "As long as the scene numbers stay locked, there is no reason." (Mazin)
- USELESS:Revision colours + WISH: "Revision 1, 2, 3, 4, 5, 6, 7. Just do levels." (Mazin)
- USEFUL:Scene numbering: everything in production is numbered.

## use-211 — Scriptnotes 731 (2026-04-14)
- USEFUL:Locked pages + WORKAROUND: Mazin tried unlocked pages on The Last of Us, but the script supervisor said "some aspect of the software" made it "more arduous", so the pages stayed locked.

## use-212 — Switching from FD to Highland (2015-10-08)
- USELESS:Keyboard flow (Tab/Enter): "I constantly have to hit Tab a certain number of times, or Enter a certain number of times". The writer's role is not stated.
- SWITCH-TO:Highland: plain text and price (~$30 vs ~$250). USEFUL:Fountain support: the writer drafts in any text editor on the go.

## use-213 — Kevin Frasure, Substack (2025-12-27)
- Not PRO: a self-described horror writer with no credits on the page.
- USEFUL:FDX import/export, Revision mode, Formatting/pagination are named as what matters professionally.
- USELESS:Index cards/corkboard: storyboarding, visual outlining and index cards are said not to be required.
- BUG:Final Draft: crashing or lagging on older machines or large files.
- USEFUL:Performance/stability: Fade In.
- BUG:KIT Scenarist: can crash.
- PRICE: FD ~$200–250 plus paid upgrades, vs Fade In ~$80 with free updates.
- "No producer is going to refuse to read (or buy) your horror screenplay just because you didn't use Final Draft."

## use-215 — Michael Jamin Ep 118 (2024-01-31)
- PRO: an Emmy-nominated TV writer per his site bio, who has used FD since FD5.
- USEFUL:Real-time collaboration: the co-host used FD collaboration mode in a writers room. Jamin: "The collaboration is a good feature."
- Caveat: he disclosed an FD brand deal and offers a 25% discount.

## use-216 — Ken Levine, Final Draft revenge (2006-04-25)
- USELESS:Keyboard flow: FD "keeps sending me to the dialogue tab over and over".
- SWITCH-TO:Movie Magic Screenwriter.
- BUG:Final Draft 7: comments report crashes and slow or garbled redraws; 7.1.1 is called stable.
- USEFUL:PDF export (comments).

## use-219 — Scriptnotes 30, script department (2012-03-28)
- USEFUL: Revision mode (automatic asterisks), Lock Pages, A-pages, Omit Scene, "Keep Current Scene Numbers Fixed". "Every change is an asterisk which is automatic in Final Draft or Movie Magic." (Mazin)
- USEFUL/USELESS:Notes/ScriptNotes: Mazin uses Script Notes. August: "I hate them."
- USEFUL:PDF export: PDFs are sent to avoid accidental edits.

## use-222 — Scriptnotes 7 (2011-10-19)
- BUG:Final Draft: "Final Draft has a history of releasing buggy product." (Mazin)
- USELESS:Customer support: FD charges for tech support. USEFUL:Customer support: Movie Magic support is free.
- SWITCH-TO:Fade In: fast and clean. "I love this thing." (Mazin) USEFUL:FDX import: "just open it up and it works."
- BUG:Fade In: typing lag (August, 2011).
- USELESS:Outline Editor: Mazin doesn't use Scrivener's outlining features.
- USEFUL:Focus/distraction-free.

## use-223 — Scriptnotes 191, Scripped.com (2015-04-08)
- BUG:Scripped: "Recent scripts and backups had been irreversibly deleted as a result of technical errors" (shutdown notice).
- USEFUL:Version history/backups: the hosts advise owned software plus your own backups.
- USELESS:Cloud sync: cloud is a weaker choice for solo writers, though it suits collaboration. (Mazin)

## use-225 — Film Companion (2020-04-03)
- USEFUL:Real-time collaboration: the Mirzapur showrunner suggests WriterDuet for remote rooms.
- WORKAROUND: without a whiteboard, a team needed extra notes to map shifting timelines.

## use-226 — Television Academy (2020-06-03)
- USEFUL:Real-time collaboration + Index cards: the studio-provided Writers Room Pro "emulates the white board and index cards". No evaluation given.

## use-228 — Scriptnotes 129 with Final Draft execs (2014-02-06)
- PRICE: FD9 "should have been released as a free update." (Mazin)
- BUG:Final Draft: CollaboWriter "didn't even come close to work". (Mazin)
- USELESS:Customer support: $25 per phone call.
- USEFUL:Formatting/pagination: the FD CEO calls pagination the core of trust: "Does it paginate properly?"
- WISH: Google-Docs-style simultaneous editing. FD promised: "We are going to build that."

## use-229 — Scriptnotes 533 (2022-02-02)
- USEFUL:Formatting/pagination: automatic scene-header keep-with-next. "You and I don't think about it because you and I never have to manually do that." (August)
- USELESS:Formatting: CONT'D/continueds are never "especially useful". (August)
- USEFUL:Text-to-speech: Highland 2 narrated script (vendor-owner speaking).
- USELESS:PDF export: "PDF that format is just kind of useless." (Mazin, on reuse)

## use-236 — Slate, Kate Powers (2015-03-20)
- PRO ("newly minted TV writer") + WORKAROUND: rooms break story on cards, corkboards and whiteboards. "It's nearly impossible to hold all the ideas under discussion in your head". No software mentioned.

## use-237 — Scriptnotes 3 (2011-09-21)
- WORKAROUND: physical cards and whiteboards. August uses a spreadsheet beat sheet that also tracks which characters appear in which scenes. Mazin dictates an outline that is typed into Word.

## use-238 — Scriptnotes 673 (2025-02-04)
- USELESS:Index cards: August: "You just don't need cards anymore."
- WORKAROUND: Mazin: "I now do more whiteboard."

## use-239 — Scriptnotes 555, Michael Waldron (2022-08-04)
- WORKAROUND: story circles on iPad, whiteboard lines for time-travel rules, the Notes app. August uses Notion.

## use-240 — Scriptnotes 353 (2018-06-13)
- WORKAROUND: Mazin prints index cards from a Word template onto a corkboard. August uses a whiteboard.
- USELESS:Story Map/timeline: of Causality's timeline, "they've basically tried to Avid a screenplay". (Mazin)
- USELESS:Outline Editor (complex outliners): "you're spending your time figuring out how to use the app and not figuring out how to structure your story." (August)
- USEFUL:Real-time collaboration: a shared Workflowy outline.

## Non-thread evidence (not coded as threads; used for the FDX question and usage share)
- use-214 Stephen Follows survey (2019): data, not opinions.
- use-224 Alex Epstein poll (2011).
- use-220 DreamWorks TV script coordinator posting (2023).
- use-227 Nicholl (PDF only).
- use-233 ScriptE import formats.
- use-234 Movie Magic Scheduling import formats.
- use-235 ProVideo Coalition (2018).
- use-241 No Film School roundup (2021).
