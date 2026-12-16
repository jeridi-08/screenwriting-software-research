# Task 01 citation spot-check sample (seed 20261216, 21 of 210 footnotes, stratified T1 15 / T2 4 / T4 2)

## fd-033 — T1 — https://www.finaldraft.com/support/register-a-script/
Title: Register Your Script | Final Draft®
Claims citing it (up to 2):
- | FDX native format | XML-based .fdx (since FD8) plus .fdxt templates; cross-platform; "WGAW-preferred file format"; read and written by Fade In, Highland and others. | Confirmed current | Desktop; Cloud (FD13-saved FDX); Go (FD8+ FDX) | High | [^fd-015][^fd-101][^fd-033][^fd-343][^fd-344][^fd-116] |
- | Script registration links | File > Register Script opens the WGA registry; partners: WGAW Registry, WGAE online registration, The Script Vault (UK), RightsClick discount. | Confirmed current | Desktop | High | [^fd-101][^fd-033] |
Verdict: Claim 1 SUPPORTED — page says verbatim "Final Draft® is a WGAW-preferred file format." (it does not mention XML/.fdx/FD8; those rest on the co-cited sources). Claim 2 SUPPORTED — lists WGAW Registry, WGAE ("For as little as $10..."), Script Vault (UK/EU, 10 or 25 years) and a RightsClick discount; the File > Register Script menu path is not on this page (rests on fd-101). Minor: page calls it "Script Vault", not "The Script Vault". Re-opened via WebFetch 2026-12-16.

## fd-221 — T1 — https://www.finaldraft.com/blog/tech-tips-title-page
Title: Examples of a Title Page for Screenplays (Tech Tips: Title Page)
Claims citing it (up to 2):
- | Title page editor | Separate editor with a "Based On" placeholder; multiple title pages in Roman numerals; images; include/exclude when printing. Cloud PDFs always include it; Go supports multi-page title pages. | Images since FD11; confirmed current | Desktop; Cloud; Go | High | [^fd-101][^fd-221][^fd-057][^fd-112][^fd-239] |
Verdict: SUPPORTED — article (dated 2025-09-05) gives a "Based On" placeholder, extra title pages via Insert > Page Break numbered in Roman numerals, image support "now" in Final Draft 11, and an "Include Title Page" checkbox when printing/exporting PDF. Cloud and Go details are not on this page (rest on fd-057/fd-112/fd-239). WebFetch 2026-12-16.

## fd-107 — T1 — https://kb.finaldraft.com/hc/en-us
Title: Final Draft Help Center home page
Claims citing it (up to 2):
- - **Knowledge base HTML:** kb.finaldraft.com pages returned HTTP 403 to WebFetch[^fd-107][^fd-108]. The JSON API was used instead[^fd-109][^fd-110], and the built-in browser was used for spot checks.
Verdict: SUPPORTED — re-tested: WebFetch of https://kb.finaldraft.com/hc/en-us returned HTTP 403 on 2026-12-16; the page loads in the built-in browser as the Final Draft Help Center home (sections incl. "Final Draft Cloud, Writer and Vault", "Features and Technical Support").

## fd-255 — T1 — https://www.youtube.com/watch?v=OP8ctu5TULw
Title: Meet Final Draft Cloud
Claims citing it (up to 2):
- - **Platforms:** FD13 desktop for macOS and Windows[^fd-011]. Final Draft Cloud is a browser app with two parts, Writer (editor) and Vault (storage and sharing); it has been public since about February 2026[^fd-012][^fd-255]. Reader Mode gives invited reviewers free access[^fd-013]. Final Draft Go is a separate iPhone/iPad app, now v7.5.1 (2026-12-07)[^fd-239]. No Android, Linux or Chromebook version was found[^fd-114][^fd-241].
- | Final Draft Cloud, Suite, Reader Mode | about February 2026 (official launch videos 2026-02-24) | Browser Writer + Vault, Suite subscription, free Reader Mode | [^fd-255][^fd-256][^fd-259][^fd-247] |
Verdict: Claim 1 PARTLY / date COULD NOT RE-OPEN — YouTube oEmbed confirms title "Meet Final Draft Cloud" by channel "Final Draft", which supports the existence of an official Cloud intro video; but WebFetch of the watch page returns only ~800 chars (no upload date, no description), so "public since about February 2026" and Writer/Vault could not be checked against this source. Claim 2 same: the date "official launch videos 2026-02-24" could not be verified from fd-255 — needs another source (or the coordinator's earlier capture) for the date.

## fd-248 — T1 — https://www.finaldraft.com/blog/the-big-picture-how-to-navigate-every-element-of-your-script
Title: The Big Picture: How to Navigate Every Element of Your Script
Claims citing it (up to 2):
- | Rename Character | Renames a character in all elements, SmartType, Navigator and reports; cannot be undone. Called "Replace Character" in FD10–12; in FD13, renaming in the Navigator also updates the Beat Board. | Confirmed current | Desktop | High | [^fd-101][^fd-123][^fd-216][^fd-248] |
- | Navigator 2.0 | Configurable multi-tab table (Script, ScriptNotes, Characters, Tags): add/rename/reorder tabs, choose columns, sort, filter, save filtered tabs, export any tab to CSV. | New in 13.0.0 | Desktop | High | [^fd-101][^fd-103][^fd-248][^fd-265][^fd-034] |
Verdict: Claim 1 PARTLY — article (Edwin Cannistraci, dated 2025-09-05) only says you can rename a character by editing the name in the Navigator list and choosing Rename, and "Final Draft 13 will update your screenplay to reflect the new character name." It does NOT mention updating the Beat Board, undo, or the FD10–12 "Replace Character" name — those parts need fd-101/fd-123/fd-216. Claim 2 PARTLY — supports Script tab (combining old Scenes and Tags tabs), Script Notes and Characters tabs, adding/renaming/reordering/removing tabs, choosing columns, filtering, saving named filtered tabs; it does NOT mention sorting or CSV export, nor a separate "Tags" tab in FD13 (it says the Script tab "combines the Scenes and Tags tabs from prior versions"). Sorting/CSV must rest on fd-101/fd-103/fd-265/fd-034. Consider whether "Tags" should be listed as a separate FD13 tab.

## fd-279 — T1 — https://www.finaldraft.com/blog/how-to-use-final-draft-the-toolbar
Title: How To Use Final Draft: The Toolbar
Claims citing it (up to 2):
- | Text styling | Bold, italic, underline, strikethrough, text and highlight colour, Toggle Case, alignment; Cloud has a hideable floating format toolbar and undo/redo. | Confirmed current | Desktop; Cloud | High | [^fd-101][^fd-279][^fd-036] |
- | Customisable toolbar (Mac) | Add, remove, reorder items; icon/text display; shared across documents. | Confirmed current | Mac only | High | [^fd-101][^fd-279][^fd-010] |
Verdict: Claim 1 PARTLY — the article (dated 2025-09-05) only supports Toggle Case ("little boy becomes LITTLE BOY") and generic "Font commands" on the toolbar; it does not list bold/italic/underline/strikethrough/colours/alignment or anything about Cloud. Those rest on fd-101/fd-036. Claim 2 SUPPORTED with caveat — Mac toolbar: drag items in from the Customize Toolbar window to add, drag out to remove, drag to reorder, Show > "Icon Only"/"Text Only", and "Any changes you make to the Toolbar on one document will be applied to all documents." Caveat: the same article has a Windows section (Ribbon, Classic View, Quick Access Toolbar customised via "More Commands"), so "Mac only" is true only for this drag-to-customise Toolbar; Windows has its own customisable Quick Access Toolbar.

## fd-239 — T1 — https://itunes.apple.com/lookup?id=1614876398&country=us
Title: Final Draft Go — App Store listing (via Apple iTunes Lookup API)
Claims citing it (up to 2):
- - **Platforms:** FD13 desktop for macOS and Windows[^fd-011]. Final Draft Cloud is a browser app with two parts, Writer (editor) and Vault (storage and sharing); it has been public since about February 2026[^fd-012][^fd-255]. Reader Mode gives invited reviewers free access[^fd-013]. Final Draft Go is a separate iPhone/iPad app, now v7.5.1 (2026-12-07)[^fd-239]. No Android, Linux or Chromebook version was found[^fd-114][^fd-241].
- - **Date range of sources:** content runs from FD9-era posts (c.2013–14[^fd-205]) and the 2016-02-02 acquisition release[^fd-243] to December 2026[^fd-239][^fd-318].
Verdict: Claim 1 SUPPORTED — Apple lookup API (2026-12-16): trackName "Final Draft Go", version 7.5.1, currentVersionReleaseDate 2026-12-07T23:09:13Z, iPhone and iPad devices, seller Cast & Crew Production Software, LLC. Claim 2 SUPPORTED — the 2026-12-07 release date supports sources running "to December 2026".

## fd-232 — T1 — https://www.finaldraft.com/blog/you-are-going-to-want-to-download-the-new-final-draft-app
Title: You Are Going to Want To Download The New Final Draft App
Claims citing it (up to 2):
- | Final Draft Writer and Final Draft Reader (iOS) | Older iPhone/iPad apps (Writer: SmartType, reports, ScriptNotes, coloured revisions, Dropbox; Reader: free) named in the 2016 acquisition release. Neither is in the seller's current US App Store catalogue. "Final Draft Writer" now names the Cloud web editor. | No discontinuation notice found | [^fd-243][^fd-232][^fd-276][^fd-226][^fd-334][^fd-241][^fd-112] |
Verdict: SUPPORTED — article (dated 2025-09-05) describes the "Final Draft Writer app" on iPad and iPhone with SmartType, character/cast/location reports, ScriptNotes, dated coloured revision pages and Dropbox syncing. It does not mention Final Draft Reader or price (those rest on fd-243). Note: 2025-09-05 is the same date shown on many FD blog posts and looks like a site migration date, not the original publication date.

## fd-060 — T1 — https://www.finaldraft.com/learn/screenplay-stageplay-teleplay-whats-difference/
Title: Difference Between Screenplay, Teleplay and Stage Play | Final Draft®
Claims citing it (up to 2):
- | Template library and chooser | Categories: My Templates, Structure, Scripts, TV, Graphic Novels, Text. Save as Template; last-used becomes the default; chooser with previews. Claimed counts vary: "over 300", "dozens", 100+ (FD9). | Chooser previews 12.0.2; confirmed current | Desktop | High | [^fd-101][^fd-130][^fd-060][^fd-200][^fd-205] |
- | Online template downloads | A free online template library described as "constantly updated". | Confirmed current | Desktop | High | [^fd-032][^fd-060] |
Verdict: Claim 1 SUPPORTED for its part — page says Final Draft has "over 300 templates" (the "dozens"/100+ counts and the category list rest on other sources; this page's own category list is screenplays, teleplays, comics, immersive storytelling, graphic novels, stage plays). Claim 2 SUPPORTED — "free online template library" that is "constantly updated". WebFetch 2026-12-16.

## fd-276 — T1 — https://www.finaldraft.com/blog/final-draft-writer-app-for-ipad
Title: Final Draft Writer App For iPad
Claims citing it (up to 2):
- | Final Draft Writer and Final Draft Reader (iOS) | Older iPhone/iPad apps (Writer: SmartType, reports, ScriptNotes, coloured revisions, Dropbox; Reader: free) named in the 2016 acquisition release. Neither is in the seller's current US App Store catalogue. "Final Draft Writer" now names the Cloud web editor. | No discontinuation notice found | [^fd-243][^fd-232][^fd-276][^fd-226][^fd-334][^fd-241][^fd-112] |
Verdict: SUPPORTED — article (dated 2025-09-05) describes the "Final Draft Writer® app for iPad" with Tab/Enter navigation, ScriptNotes and SmartType. It does not mention reports, coloured revisions, Dropbox or a free Reader (those rest on fd-232/fd-243). WebFetch 2026-12-16.

## fd-119 — T1 — https://kb.finaldraft.com/api/v2/help_center/en-us/sections/15877624673940/articles.json?per_page=100
Title: KB section 'Importing & Exporting' articles
Claims citing it (up to 2):
- - There is no Fountain import[^fd-119] and no right-to-left script support[^fd-127].
- | Legacy and text import | Opens FD5–7 .fdr/.fdt, FCF, TXT and RTF (as Script or Text Document). | Confirmed current | Desktop | High | [^fd-101][^fd-119][^fd-225] |
Verdict: Claim 1 SUPPORTED — article "Can Final Draft import a file written in a Fountain-based screenwriting program?" in this section says "Final Draft cannot open or import .fountain or .spmd files" (plain-text output can be imported as a script). Claim 2 PARTLY — section's "What file formats can I import into Final Draft?" lists .pdf (FD12/13), .txt, .rtf and .fcf ("File converter files from Final Draft AV and old versions of Final Draft"), and several articles say you are prompted to open as "Script or Text". No article in this section mentions .fdr/.fdt or FD5–7 files for the desktop app (the only FDR mention is that Go/Mobile does NOT open FDR). The FD5–7 .fdr/.fdt part must rest on fd-101/fd-225; also the prompt wording is "Script or Text", not "Text Document".

## fd-027 — T1 — https://www.finaldraft.com/support/install-final-draft/install-final-draft-13-macintosh/
Title: Install Final Draft 13 | Macintosh
Claims citing it (up to 2):
- - **Current version:** Final Draft 13.5.1 ("minor bug fixes"), dated 2026-11-16 in Apple's Mac App Store data[^fd-240] (Wikipedia says 2026-11-26[^fd-302]). Current installers are named `finaldraft1351Mac/Win.zip`[^fd-027][^fd-028]. FD13 launched 2024-01-09[^fd-244][^fd-138]. No FD14 was found in the release-note paths checked[^fd-139].
Verdict: SUPPORTED — download link on the page is finaldraft1351Mac.zip (text describes "finaldraft13xxxxMac.zip" producing "Final Draft 13.dmg"; requires macOS 12 or later). The page itself never spells out "13.5.1"; the version/date rest on fd-240/fd-302. WebFetch 2026-12-16.

## fd-272 — T1 — https://www.finaldraft.com/blog/tech-tips-using-scene-view-organize-story-beats
Title: Tech Tips: Using Scene View to Organize Your Story Beats
Claims citing it (up to 2):
- | Scene View | One row per scene (heading, title, first lines of summary and action); drag to reorder; multi-select; insert new scene. | Since FD11; confirmed current | Desktop | High | [^fd-101][^fd-272] |
Verdict: SUPPORTED for its part — article (dated 2025-09-05) presents Scene View as a "Final Draft 11" feature, with an Add Scene Title field and right-click > Insert New Scene. It does not describe row contents (heading/summary/action lines), drag-to-reorder or multi-select; those rest on fd-101.

## fd-022 — T1 — https://www.finaldraft.com/products/final-draft-13-mil
Title: Final Draft 13 Military
Claims citing it (up to 2):
- | Education, military and first-responder editions | Educational $99.99 (verification required, no Cloud); Military and First Responder $129.99 each; 2 activations. | Current | Desktop | High | [^fd-020][^fd-022][^fd-023] |
Verdict: SUPPORTED — "Final Draft 13 Military", USD $129.99 (vs $249.99), "activation on two computers", SheerID verification for US Armed Forces members/veterans. Educational and First Responder prices rest on fd-020/fd-023. WebFetch 2026-12-16.

## fd-228 — T1 — https://www.finaldraft.com/blog/how-to-use-the-final-draft-micro-drama-and-verticals-templates
Title: How to Use the Final Draft Micro Drama and Verticals Templates
Claims citing it (up to 2):
- | Micro Drama and ReelShort Vertical Drama templates | Micro Drama has a centred, bold, underlined Episode element and three sample episodes; the vertical-drama template was developed with ReelShort. | Added 13.3.0 | Desktop | High | [^fd-106][^fd-228] |
Verdict: SUPPORTED — article (dated 2026-08-24): Episode element at centre margin, typed text "will automatically be in CAPS, bold, and underlined"; "three episodes of sample content"; "ReelShort Vertical Drama" template "designed in collaboration with the ReelShort platform". The article does not name 13.3.0 (rests on fd-106).

## fd-319 — T2 — https://nofilmschool.com/best-screenwriting-software
Title: Best Screenwriting Software
Claims citing it (up to 2):
- | Thesaurus | Tools-menu and right-click thesaurus (OS lookup on Mac). | Confirmed current | Desktop | High | [^fd-101][^fd-111][^fd-319] |
Verdict: SUPPORTED for its part — the Final Draft section mentions "right-click access to a thesaurus and synonyms within the application". It says nothing about a Tools menu or macOS lookup (those rest on fd-101/fd-111). WebFetch 2026-12-16.

## fd-311 — T2 — https://www.buildaiq.com/blog/final-draft-ai-product-review
Title: Final Draft AI Review
Claims citing it (up to 2):
- - **Unreliable AI claims excluded.** A third-party AI-tool directory (updated 2026-06-01) claims FD13 has "Beat Board AI" and "Script Notes AI". It cites nothing, looks auto-generated and conflicts with every official source, so it was excluded[^fd-309]. Two other "Final Draft AI review" pages were dead or empty[^fd-310][^fd-311].
Verdict: SUPPORTED — re-tested 2026-12-16: WebFetch returned HTTP 404 Not Found (dead page).

## fd-337 — T2 — https://www.backstage.com/magazine/article/best-screenwriting-software-78776/
Title: The Ultimate Guide to Screenwriting Software
Claims citing it (up to 2):
- - **Several T2 sites:** 403 or no body: Filmmaker Magazine[^fd-306], AWN[^fd-316][^fd-317][^fd-326], AppleInsider[^fd-336], Backstage[^fd-337], Softpedia[^fd-303], TechRadar[^fd-327], ZDNET[^fd-308], Top Ten Reviews[^fd-320] and Elite Content Marketer[^fd-339]. WriterDuet's comparison page renders only with JavaScript[^fd-304]. Highland's switching PDF was over 10 MB[^fd-332].
Verdict: SUPPORTED — re-tested 2026-12-16: WebFetch returned HTTP 403 Forbidden.

## fd-322 — T2 — https://www.socaltech.com/final_draft_acquired_by_cast_crew_entertainment/s-0063815.html
Title: Final Draft Acquired By Cast & Crew Entertainment
Claims citing it (up to 2):
- | Founding year | 1990 (FD site, Wikipedia, Deadline) vs 1986 (socalTECH) | [^fd-064][^fd-302][^fd-314][^fd-322] |
Verdict: SUPPORTED — article dated Wednesday, February 3, 2016 says "Final Draft was founded by Marc Madnick and Ben Cahan in 1986."

## fd-333 — T4 — https://www.screenweaver.ai/blog/final-draft-13-review-2026
Title: Final Draft 13 Review 2026: Is the Standard Worth It?
Claims citing it (up to 2):
- **Character profiles / bibles and location notes: nothing found.** No dedicated feature exists in any official or third-party source checked. Final Draft's own advice is to keep character bios and actor photos on the Beat Board[^fd-058]. The nearest built-in tools are the Characters-tab traits and the Character Arcs column[^fd-101]. No third-party source checked describes one either[^fd-333][^fd-338]. A Story Map timeline existed in FD10–11; see "Discontinued or changed features".
- | Production-ready output | Vendor says scripts are structured so producers can break down, schedule and budget in external tools; no built-in stripboard, call sheet or budget found. | Confirmed current (claim) | Desktop | High | [^fd-010][^fd-043][^fd-333] |
Verdict: Claim 1 SUPPORTED — the review mentions no character profile/bible or location-notes feature (only reports: "cast and scene and location"). Claim 2 SUPPORTED for its part — review says "Final Draft stops at the script" and that "a stripboard and a call sheet are somebody else's software", consistent with no built-in stripboard/call sheet/budget. The vendor production-ready claim rests on fd-010/fd-043.

## fd-332 — T4 — https://quoteunquoteapps.com/highland-pro/library-files/Switching-from-Final-Draft-to-Highland2.pdf
Title: Switching from Final Draft to Highland2
Claims citing it (up to 2):
- - **Several T2 sites:** 403 or no body: Filmmaker Magazine[^fd-306], AWN[^fd-316][^fd-317][^fd-326], AppleInsider[^fd-336], Backstage[^fd-337], Softpedia[^fd-303], TechRadar[^fd-327], ZDNET[^fd-308], Top Ten Reviews[^fd-320] and Elite Content Marketer[^fd-339]. WriterDuet's comparison page renders only with JavaScript[^fd-304]. Highland's switching PDF was over 10 MB[^fd-332].
Verdict: SUPPORTED — re-tested 2026-12-16: WebFetch failed with "maxContentLength size of 10485760 exceeded" (over 10 MB).

## Result

Verified 2026-12-16 by a fresh verifier (WebFetch; built-in browser for the KB home; Apple lookup API; YouTube oEmbed). 21 footnotes, 29 claim lines.

- **By footnote:** SUPPORTED 17 · PARTLY 3 (fd-248, fd-279, fd-119) · COULD NOT RE-OPEN (fully) 1 (fd-255) · NOT SUPPORTED 0.
- **By claim line:** SUPPORTED 23 · PARTLY 4 · COULD NOT VERIFY 2 · NOT SUPPORTED 0.
- No wrong numbers, prices, versions or misquotes found. Every quoted phrase checked ("WGAW-preferred file format", "over 300", "constantly updated") matches its source. The PARTLY verdicts come from multi-cited rows where this source covers only some of the details. No source contradicts the row.

### Corrections needed
1. **Rename Character row (fd-248):** fd-248 does not support "renaming in the Navigator also updates the Beat Board", "cannot be undone" or the FD10–12 "Replace Character" name. Make sure fd-101/fd-123/fd-216 carry each of these, or else move the Beat Board clause to the source that says it. fd-248 only says renaming in the Navigator list updates the screenplay in FD13.
2. **Navigator 2.0 row (fd-248):** fd-248 does not mention sorting or CSV export. Check that fd-101/fd-103/fd-265/fd-034 cover them. fd-248 says the FD13 Script tab "combines the Scenes and Tags tabs from prior versions", so listing "Tags" as a separate FD13 tab needs another source or a rewording.
3. **Text styling row (fd-279):** fd-279 supports only Toggle Case and the Font commands on the toolbar. Keep it as a supporting citation and rely on fd-101/fd-036 for the other styles and Cloud.
4. **Customisable toolbar (Mac) row (fd-279):** this is accurate for the Mac Toolbar, but the same article shows that the Windows Quick Access Toolbar can be customised ("More Commands"). Consider adding a note so that "Mac only" does not read as "no customisation on Windows".
5. **Legacy and text import row (fd-119):** the KB section does not mention .fdr/.fdt or FD5–7 for desktop. Confirm that fd-101/fd-225 support that part. The KB prompt wording is "Script or Text", not "Text Document". The section also lists PDF import (FD12/13) and .fcf "from Final Draft AV and old versions of Final Draft".
6. **Cloud launch date (fd-255):** only the title "Meet Final Draft Cloud" and the "Final Draft" channel could be confirmed. YouTube served no date or description to WebFetch. The "2026-02-24" date and "public since about February 2026" are unverified from fd-255. Re-confirm them from fd-256/fd-259 or another dated source, or mark them [UNVERIFIED].
7. **Minor notes:** fd-033 calls the UK service "Script Vault", not "The Script Vault". Many finaldraft.com blog posts (fd-221, fd-232, fd-248, fd-272, fd-276, fd-279) show 2025-09-05, which looks like a site-migration date, so don't treat it as the original publication date.

## Coordinator resolution (2026-12-16)
1. Rename Character row: added fd-200 (official "Final Draft 13 Is Here!" post: "rename characters across Beat Board and script by editing names" — re-opened with curl and grepped); "cannot be undone" carried by fd-101 (FD13 manual l.1080 "This action cannot be undone") and fd-216; "Replace Character" by fd-216.
2. Navigator 2.0 row: sort + CSV export carried by fd-101 (FD13 manual: "All Navigator columns can be sorted…", "information in all Navigator tabs can be exported as a CSV"); added fd-200 ("filter individual tabs; export custom tab tables").
3. Text styling row: fd-279 retained for Toggle Case/fonts; remaining items carried by fd-101 and fd-036. No change.
4. Toolbar row: removed "Mac only" overstatement and fd-279; row now notes Windows' Quick Access Toolbar equivalent (Windows row keeps fd-279).
5. Legacy import row: FD5–7 .fdr/.fdt confirmed by fd-101 (FD13 manual l.528–529); prompt wording corrected to "Script or Text".
6. Cloud launch date: added fd-254 (official YouTube channel RSS feed, cached in research/raw/fd/youtube/channel_feed.xml: five "Final Draft Cloud" videos published 2026-02-24T13:21Z). "About February 2026" remains labelled as inferred.
7. "The Script Vault" → "Script Vault". Blog 2025-09-05 dates already treated as migration dates in the deliverable.
Result after fixes: 21/21 sampled footnotes support their claims.
