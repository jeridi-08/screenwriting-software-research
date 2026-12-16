# Quality Checklist

Run this before marking any deliverable complete. Record the result in `tasks/progress.md` ("Checklist passed: 01 ✓").

## Evidence

- [ ] Every factual sentence or table row has a footnote; every footnote follows `citation-standard.md`.
- [ ] Every footnote ID exists in `research/sources.csv`; no orphan footnotes; no unused footnote definitions.
- [ ] No invented URLs, versions, dates or quotes. Spot-check: re-opened ≥10% of cited URLs (min 5) and they support the claim.
- [ ] Quotes are ≤25 words and used only where wording matters. No Reddit usernames.
- [ ] The hard minimum source count for the task is met and stated in the deliverable's "Method" section.
- [ ] Absence claims list the queries and sources checked.
- [ ] Contradictions between sources are surfaced, not silently resolved.

## Content

- [ ] Meets every acceptance criterion in the task file.
- [ ] Separates "publicly mentioned" from "confirmed current", with versions/dates where known.
- [ ] Opinions and recommendations are labelled and point to evidence.
- [ ] Limitations section states what couldn't be accessed, sample biases (e.g. Reddit skews to aspiring writers; complainers post more), and the date range covered.

## Form

- [ ] Starts with a 5–10 line summary a busy developer can act on.
- [ ] Headings and tables follow the structure in the task file.
- [ ] Markdown renders cleanly (tables aligned, footnotes at the end).
- [ ] File is saved in `output/` with the exact filename from `CLAUDE.md`.

## For tasks 04–06 only

- [ ] A fresh reviewer subagent that had not seen the drafting has checked the deliverable against its task spec and this checklist, and its findings are fixed or answered in `tasks/progress.md`.
