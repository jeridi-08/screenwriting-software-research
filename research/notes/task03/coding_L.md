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
