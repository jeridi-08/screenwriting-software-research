---
name: screenwriting-ui-critique
description: Evaluate screenshots, mockups or descriptions of screenwriting-software interfaces — especially visual story-structure views like beat boards, timelines, outline bars, scene cards and character views — against how working screenwriters actually write and rewrite, and recommend evidence-backed improvements. Use this whenever a task asks to compare app screenshots, critique a screenwriting UI, judge whether a design suits screenwriters, or make an app's "graphing" or visual planning stronger than Final Draft's.
---

# Screenwriting UI Critique

A screenwriting UI is good when it helps writers do the jobs they do every day — break story, restructure, rewrite fast, hit page targets and hand off to production — without breaking industry conventions. Pretty but unfamiliar views fail if they don't map to those jobs, so every judgment here is tied to a workflow and to evidence.

## Workflow

1. **Look before you read.** Open each image with your image-reading tool and write your own description in `research/notes/05-screens.md`: every visible control, label, data element and state. Then compare with the brief's description and note anything either missed.
2. **Read** `references/screenwriter-workflows.md` to ground the critique in real jobs-to-be-done.
3. **Gather evidence** for the comparable features: official docs for Final Draft's visual planning features, docs for visual planning in other screenwriting and plotting apps, and the user evidence from task 03 (`output/features_use.md`, `research/reddit/coding.md`).
4. **Score** each design on the criteria below (1–5 with one line of reasoning and a citation where possible).
5. **Stress-test at scale.** Mentally (or with a quick sketch) apply the design to a 110-page feature with 60 scenes and 25 characters, and to a TV episode with a teaser and 4–6 acts. Label any issue as "sample artefact" or "design issue".
6. **Recommend.** Prioritise by impact on the workflows × evidence strength. Each recommendation: what to change, which workflow it serves, evidence, rough effort (S/M/L), and how it beats Final Draft specifically.

## Evaluation criteria

| Criterion | Question |
|---|---|
| Workflow fit | Which daily job does this view serve? Is that obvious from the screen? |
| Structure literacy | Does it speak the language of acts, sequences, beats, page targets — and let writers use their own structure, not one imposed model? |
| Page/time awareness | Can writers see where beats land in pages/minutes, and when they drift from targets? (Final Draft's cards show "Goal" page ranges.) |
| Bidirectional editing | Does changing the plan change the script, and vice versa? Or is it a read-only picture? |
| Density and scale | Does it stay legible with 60 scenes and 25 characters? Overview vs detail? |
| Character insight | Can writers see presence, absence and arcs of characters across the script? |
| Rewrite speed | Can scenes be reordered, colour-coded, filtered and compared quickly? |
| Convention safety | Does it preserve standard formatting and FDX/PDF interchange? |
| Discoverability and clarity | Labels, icons, affordances understandable without a manual? |
| Accessibility | Contrast in dark theme, colour-only encoding (e.g. red/blue dots), keyboard use |

## Things to examine in the customapp screenshot specifically

- Each tab — Timeline, Scene Cards, Setups & Payoffs, Style Report, Audit: what job each serves, and whether any is a differentiator vs Final Draft (check `output/features_fd.md`).
- "Follow a character": the seed of character graphing — how it could extend (presence heatmap, scene co-occurrence, dialogue share).
- Day/night icons on the timeline: useful for production and continuity? Evidence?
- Structure markers (ACT II, Midpoint, Act II turn, Climax) stacked on one scene on page 1: sample artefact, or a sign markers are auto-placed by percentage regardless of content? Recommend how writers should set/override them.
- What's missing compared with Final Draft's Beat Board (free-form canvas, cards with body text, connectors, page goals, outline levels).

Write findings honestly: if customapp is already better for a workflow, say so and explain why.
