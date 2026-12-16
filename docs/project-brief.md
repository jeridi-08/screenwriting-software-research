# Project Brief

## Who this is for

The developer of **customapp**, a screenwriting application in development. They want to know, with evidence, where the market leader (Final Draft) and a strong low-cost rival (Fade In) are strong, where working screenwriters are frustrated, and where customapp can be meaningfully better — especially in visual story structure ("graphing") and in workflows nobody offers yet.

## Questions this research must answer

1. What does Final Draft publicly claim to offer? (`output/features_fd.md`)
2. What does Fade In publicly claim to offer? (`output/features_fi.md`)
3. Which features do r/Screenwriting users find most and least useful, and what bugs do they keep hitting? (`output/features_use.md`)
4. What makes Final Draft stand out, and where can a competitor get an edge? (`output/standout_features.md`)
5. Is customapp's Story Board suitable for screenwriters, and how can its graphing beat Final Draft's? (`output/screenshot_comparison.md`)
6. Would a character-relationship graph genuinely and massively change writers' workflows? What non-AI workflows do users hint they want that no product offers? (`output/opportunities.md`)

## The two screenshots

Both are in the project root. Open them with your image-reading tool; do not rely only on these descriptions.

### `featured-bb.jpg` — Final Draft

A Final Draft window (macOS) showing:

- A toolbar with Collaboration, Split, Views, Beat Board, Title Page, Summary, Elements.
- Stacked horizontal **outline bars**: Outline 1 (Acts: ACT ONE, ACT TWO), Outline 2 (Sequences: "Meet Tangle", "T & M begin quest", "The Creature!"…), Outline 3 (Scenes), each as coloured segments, above a page ruler and a **Script** strip of scene headings (INT, EXT. FOREST, DEEPER IN THE…).
- Below, the **Beat Board**: a free-form grid canvas titled "Major beats" with coloured index cards ("ACT ONE", "Meet Tangle", "Tangle sees Mossy/BOOM", "T & M begin quest", "ACT TWO", "T & M on the road", "The Creature!", "T & M grow closer"). Each card has a title, body text and a **"Goal" page range** (e.g. 1–7, 3–5, 7–21). A connector line links two cards.

### `featured-ta.png` — customapp

A dark-themed customapp screen titled **"Story Board — Your script at a glance, scene by scene from FADE IN to FADE OUT."** It shows:

- Five tabs: **Timeline** (selected), **Scene Cards**, **Setups & Payoffs**, **Style Report**, **Audit**.
- A **"Follow a character"** filter: Everyone (selected), Ayden (red dot), Ziqi (blue dot).
- A vertical timeline with a sun icon at the top and moon icon at the bottom (day/night), a single yellow scene block with a moon icon, and structure markers on the left — **ACT II**, **Midpoint**, **Act II turn**, **Climax** — all pointing at that one block.
- One scene card: **INT. KITCHEN – NIGHT**, "Scene 1 · page 1 · 1/8 page", character chips Ayden and Ziqi.
- Footer: "End of script: 1 scene · 1 page".

**Important context:** the screenshot was taken with a one-scene, one-page test script. Judge the design by how it would behave on a real feature (≈90–120 pages, 40–70 scenes, 10–30 speaking characters) and a TV episode, not by the sparse sample. Some things (three structure markers stacked on one scene, an "ACT II" label on page 1) may be artefacts of the tiny sample or real design issues — say which you think, and why.

## What "graphing" means here

Any visual representation of story structure or story data: timelines, beat boards, outline bars, act/sequence maps, character presence over time, setups-and-payoffs links, relationship graphs, pacing or page-count charts. Compare customapp's approach to Final Draft's Beat Board, outline bars and any related views you find documented.

## Constraints on recommendations

- Recommendations for customapp must be grounded in evidence from tasks 01–03 (cite it) or in clearly-labelled reasoning about screenwriting practice.
- Task 06 asks for **non-AI** workflows: features that work deterministically from the script and the writer's own input. AI suggestions are out of scope for that section.
- Industry compatibility (e.g. FDX import/export, standard page formatting) is a constraint, not an optional extra — writers who cannot exchange files with Final Draft users often cannot use an app professionally. Verify this claim with evidence rather than assuming it.

## Glossary

- **FDX** — Final Draft's file format. **Fountain** — plain-text screenplay markup.
- **Beat Board / Story Map / Outline** — Final Draft's visual planning features (verify exact names and versions).
- **Setups & payoffs** — story elements planted early and resolved later.
- **Revision colours / locked pages / A-pages** — production-draft conventions.
- **Page ≈ minute** — the rule of thumb that one formatted page is about one minute of screen time.
