---
name: screenwriting-feature-inventory
description: Build an exhaustive, citation-backed inventory of a screenwriting app's publicly mentioned features (Final Draft, Fade In, WriterDuet, Highland, Celtx, Arc Studio or any other). Use this whenever a task asks to list, catalogue, compare or audit the features of screenwriting or script-writing software, to find a product's standout features, or to check whether a competitor already offers something — even if the request just says "what can Final Draft do" or "does Fade In have X".
---

# Screenwriting Feature Inventory

The goal is a feature list complete enough to use as a product checklist, where every row can be traced to a source. Missing a whole category (say, production reports) is the most common failure, so work from the taxonomy rather than from whatever the marketing homepage emphasises.

## Workflow

1. **Load the taxonomy.** Read `references/feature-taxonomy.md`. Copy its category list into `research/notes/<task>.md` as empty headings; you will fill them as you go.
2. **Walk the official site first, interactively.** Follow `docs/agents/browser-playbook.md`. Marketing pages list headline features; the user guide, knowledge base and release notes list the rest. Expand every accordion, tab and carousel — feature lists often hide there and WebFetch won't see them.
3. **Date the features.** Release notes and "what's new" pages tell you which version introduced what. Record "introduced in vX" or "confirmed in vX as of <date>".
4. **Widen out by tier.** T2 reviews and comparisons, T4 competitor comparison pages (treat as biased), then community sources last. A feature found only in community sources is listed with Low confidence.
5. **Fill the gaps deliberately.** For each empty taxonomy category, run at least two targeted searches (`"<app>" <category term>`, `site:<official domain> <term>`). If still empty, write "nothing found" with the queries.
6. **Log as you go.** Each source → a row in `research/sources.csv`; each feature → a row with its footnote in the notes file. Update `tasks/progress.md` every ~10 sources.
7. **Assemble** the deliverable in the structure given by the task file. One row per distinct feature; merge duplicates that are the same feature under different names and note the alternate name.
8. **Verify** using `docs/agents/research-protocol.md` §6 and the quality checklist.

## What counts as a "feature"

A user-facing capability the vendor or a credible source says the product has: an editor behaviour, a view, a report, a file format, a platform, a collaboration mode, a setting that changes output. Pricing/licensing and platform support go in their own category because they shape adoption as much as features do. Do not list vague marketing claims ("industry standard", "trusted by professionals") as features — capture them under "Positioning claims" in the summary, cited, because task 04 needs them.

## Standout analysis (task 04)

A feature "stands out" when at least two of these are true, each with evidence:
- the vendor positions it as a differentiator;
- independent reviewers single it out;
- users cite it as a reason to choose, stay with or switch to the app;
- rivals lack it or copy it explicitly.

## Common pitfalls

- Treating a competitor's "unlike Final Draft…" claim as fact. Confirm with T1.
- Listing features from an old version as current. Check the latest release notes.
- Mixing desktop and mobile capabilities. Keep a Platforms column.
