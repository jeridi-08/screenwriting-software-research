# Task 05 — my own reading of the two screenshots (before the brief)

Written 2026-12-16 from the image files themselves (Read tool, plus 2–3× zoomed crops made with PIL in the session scratchpad). Then compared with `docs/project-brief.md` → "The two screenshots".

## featured-bb.jpg — Final Draft (610 × 480 px JPEG, macOS window, light theme)

**Window and toolbar**
- Title bar: document icon + "My Original Screenplay".
- Toolbar (left to right): Collaboration (cloud/people icon), Split (with dropdown chevron), Views (dropdown), Beat Board, Title Page (greyed out / disabled), and an "Elements" pop-up currently showing **Summary** (i.e. the cursor is in a Summary element).

**Outline Editor (top band)**
- Three named lanes, labelled in blue on the left: **Outline 1 (Acts)** (with a "…" lane menu), **Outline 2 (Sequences)**, **Outline 3 (Scenes)**.
- Lane 1: ACT ONE (teal, ~pages 1–7) then ACT TWO (blue, from ~7, runs off the right edge).
- Lane 2: Meet Tangle (purple), Tangle sees Mossy/ (white, truncated), T & M begin quest (green), T & M on the road (white), The Creature! (green), "T & M gr…" (truncated at edge).
- Lane 3: Set (orange), Mai, Tangle's, Uncle, Tangle, Meets, Grandmot(her), Rivals, Hint, The, Off-road, Still, T & M, Scared — **labels are truncated to a word or two** at this zoom.
- Page ruler 1–12 visible, with a blue vertical location indicator at page 1 and a speech-bubble (ScriptNote) icon at the ruler's left.
- **Script** strip: thin coloured slivers (purple, orange, green, blue — scene/structure colours) and truncated scene headings: INT, K, HOME, FOY, FOYER - 5, EXT. FOREST -, DEEPER IN THE, EXT., VARIO, CLIF…
- A horizontal scroll bar under the lanes (the timeline is wider than the window).

**Beat Board (main area)**
- Grid-patterned infinite canvas.
- A wide, title-only beat "Major beats" acts as a section header.
- Cards (beats), each with bold title, body text and a small "Goal: a – b" page range top-right:
  - ACT ONE (teal, Goal 1–7), ACT TWO (blue, Goal 7–21) — act cards in the left column;
  - Meet Tangle (purple, 1–3) — body: set up Gold Key, Tangle's desire, Uncle's advice quote;
  - Tangle sees Mossy/BOOM (white, 3–5) — body: Uncle leaves, five years later a bomb destroys the home;
  - T & M begin quest (green, 5–7) — body includes a 🔑 key **emoji**, meeting Mossy, Grandmother, the Old Man, warning about the Creature;
  - T & M on the road (white, 7–9) — "Tests, allies & enemies.";
  - The Creature! (green, 9–12);
  - T & M grow closer (white, 12–14).
- One thin green **flow line** joins "T & M begin quest" (bottom-left corner) to "The Creature!" (top).
- Body text is cut off at the bottom of the window (cards are fixed size; text overflows).
- Card colours match the Outline Editor lane colours (purple Meet Tangle, green quest/creature beats) → the board and lanes are the same data.

**Observations the brief did not mention**
- The document title, the disabled Title Page button and the Elements pop-up showing "Summary".
- The page ruler, the blue location indicator, the ScriptNote icon and the coloured slivers in the Script strip.
- Lane labels truncated to a word ("Mai", "The", "Hint") — FD's own lanes get hard to read when scenes are short relative to the zoom.
- The title-only "Major beats" header beat, the emoji in a beat body, the grid background, overflowing body text.
- The Goal ranges imply a short script or a short target length (ACT ONE 1–7, ACT TWO 7–21) — consistent with a demo file.

## featured-ta.png — customapp (1472 × 826 px PNG, dark theme)

**Header**
- Title **Story Board**; subtitle "Your script at a glance, scene by scene from FADE IN to FADE OUT." (mid-grey on near-black — lower contrast than the title).
- Five pill tabs with icons: **Timeline** (selected, white fill; list icon), **Scene Cards** (grid icon), **Setups & Payoffs** (light-bulb icon), **Style Report** (sparkle/wand icon), **Audit** (circled "!" icon).
- Filter row: grey label "Follow a character", pills **Everyone** (selected, white), **Ayden** (coral-red dot), **Ziqi** (blue dot).

**Timeline**
- A vertical grey rail with a **sun** icon in a circle at the top and a **moon** icon in a circle at the bottom.
- One rounded **yellow/amber block** on the rail, with a moon glyph near its top (the scene is NIGHT).
- Left of the block: large grey **ACT II** label, and three **pink/red** structure labels — **Midpoint**, **Act II turn**, **Climax** — each with a horizontal pink line that crosses the block and ends in a pink dot at the block's right edge, next to the scene card.
- Within the block the three markers sit at different heights (zoomed: Midpoint ≈ 30% down, Act II turn ≈ 65%, Climax ≈ 87%), i.e. they keep their relative order and spacing inside the single scene — consistent with markers being placed at fixed fractions of script length and then drawn inside whatever scene covers that fraction.
- **No ACT I label** is shown, although page 1 is the start of the script.
- No page or minute axis, no zoom control, no add/edit affordance, no legend for the block colour or the sun/moon icons.

**Scene card (right)**
- Bordered dark card: **INT. KITCHEN - NIGHT** (bold, white), "Scene 1 · page 1 · 1/8 page" (grey), character chips **Ayden** (brown-red fill) and **Ziqi** (blue fill), whose colours match the filter dots.

**Footer**
- "End of script: 1 scene · 1 page" (grey).

**Observations the brief did not mention or framed differently**
- The marker lines cross the block at proportional heights and end in dots that touch the card — the design links structure points to a scene, not to a page position.
- No ACT I label; only ACT II appears on a one-page script.
- The sun/moon at the rail ends are ambiguous: they could be a day/night legend, decorative FADE IN/FADE OUT bookends, or the start/end of a "day" — the screen does not say. (The brief calls it day/night; that is one reading.)
- The pink of the structure markers is close to the coral red of Ayden's dot and chip → colour-only encoding that could be confused.
- Several grey-on-black texts (subtitle, "Follow a character", scene meta line, footer) are low-contrast — needs a measured contrast check before claiming a WCAG failure.
- Scene length is shown in eighths ("1/8 page"), the production convention — a good sign of production literacy.
- No visible equivalent of FD's card body text, page "Goal" ranges, connectors or outline levels in this tab (other tabs not visible).

## Measured contrast — featured-ta.png (coordinator, 2026-12-16)

Method: PIL, sRGB relative luminance and WCAG contrast-ratio formula; for each region the background is the most common pixel and the foreground the pixel furthest in luminance from it (the glyph core, not anti-aliased edges). The screenshot is a PNG, so colours are exact as rendered; display scaling does not change colour values. Script kept in the session log (python one-off).

| Element | Background | Foreground | Ratio | Needed (WCAG 2.2) |
|---|---|---|---|---|
| "Story Board" title | #1F1F1F | #FFFFFF | 16.5:1 | 3:1 (large) ✓ |
| Subtitle "Your script at a glance…" | #1F1F1F | #676767 | **2.9:1** | 4.5:1 (normal text) ✗ |
| "Follow a character" label | #1F1F1F | #676767 | **2.9:1** | 4.5:1 ✗ |
| Footer "End of script: 1 scene · 1 page" | #1F1F1F | #676767 | **2.9:1** | 4.5:1 ✗ |
| "ACT II" act label (large bold) | #1F1F1F | #636363 | **2.7:1** | 3:1 (large) ✗ |
| Scene meta "Scene 1 · page 1 · 1/8 page" | #242425 | #9D9D9D | 5.7:1 | 4.5:1 ✓ |
| Structure marker text (Midpoint, Climax) | #1F1F1F | #EC637F | 5.2:1 | 4.5:1 ✓ |
| Character chip text (Ayden / Ziqi) | #6A423E / #3E526F | ≈#E9E3E2 | 6.7:1 / 6.3:1 | ✓ |
| Filter dots (Ayden coral / Ziqi blue) | #202021 | #E97B6C / #6FA6F8 | 5.8:1 / 6.5:1 | 3:1 non-text ✓ |
| Timeline rail | #1E1E1E | #3F3E43 | **1.6:1** | 3:1 non-text, if the rail conveys information ✗ |
| Ayden coral dot vs structure-marker pink | — | #E97B6C vs #EC637F | **1.13:1 between them** | not a WCAG test; shows the two hues are nearly identical |

Reading: the secondary grey text (#676767) and the act label fail WCAG 2.2 AA contrast on the dark background; the structure-marker pink and Ayden's coral are almost the same colour, so "red" means two different things on one screen.
