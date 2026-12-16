---
name: unmet-needs-discovery
description: Find and validate unmet user needs in screenwriting software — features or non-AI workflows users strongly hint they want but no product offers — and evaluate candidate features such as a character-relationship graph for genuine workflow impact, with a documented novelty check across competitor sites. Use this whenever a task asks whether a feature idea is worth building, whether something "already exists", what screenwriters want that nobody offers, or for product opportunities, gaps or white space in the screenwriting-tool market.
---

# Unmet Needs Discovery

The trap here is confirmation bias: finding a few posts that like your idea and calling it validated. Guard against it by mining hints before forming ideas, looking hard for evidence against, and documenting the novelty check so the "nobody offers this" claim can be audited.

## Part 1 — Mine hints before forming ideas

Users rarely name the feature they need; they describe pain and workarounds. Collect:
- `WORKAROUND` and `WISH` codes from `research/reddit/coding.md` (task 03);
- new searches for workaround language: "I use a spreadsheet to", "I keep a separate doc for", "index cards on my wall", "Trello/Notion/whiteboard for my script", "I wish [app] could", "is there any software that", "how do you keep track of".

Cluster the hints by underlying need (not by proposed solution). A need qualifies as a candidate when it has **≥3 independent threads** (different threads, ideally different years).

## Part 2 — Form non-AI ideas

For each candidate need, sketch the simplest deterministic workflow that solves it: derived from the script's structure (scenes, characters, dialogue, page positions) and the writer's own inputs (tags, notes, cards). No generation, no model inference. If the best solution needs AI, record it in "Ideas rejected" with that reason.

## Part 3 — Novelty check (document everything)

For each idea:
1. Extract 3–5 search phrasings, including the names competitors would plausibly use.
2. Search every site in `research/sources.csv` (tasks 01–05) with `site:` queries, and the competitor list in `docs/agents/research-protocol.md` — feature pages, docs, release notes.
3. Search the web broadly for the phrasings plus "screenwriting software" / "screenplay app".
4. Record in `research/notes/06-novelty.md`: idea → queries → sites/pages checked (IDs) → result (absent / partial match / exists).

An idea that exists anywhere — even in a non-screenwriting writing tool — moves to "Ideas rejected" or is reframed as "exists elsewhere, not in screenwriting apps", stated precisely. Phrase surviving claims as "not found in N sources checked as of <date>".

## Part 4 — Character-relationship graph evaluation

Treat it like any other idea, but answer these explicitly:
- **Existence:** which writing/plotting tools already offer relationship maps or character webs, and how (manual vs derived from text)?
- **Demand:** how often do screenwriters ask for it or describe workarounds for it (thread counts)?
- **Counter-evidence:** do writers say such tools are busywork, or that relationships live in their heads? Are relationship maps more popular with novelists than screenwriters?
- **Workflow moment:** in which job (breaking story, rewriting, notes, TV room continuity) would it be used, how often, and what does it replace?
- **Derivability:** could a useful graph be derived deterministically from the script (scene co-occurrence, who speaks to whom, presence over time) so it stays in sync with rewrites — the advantage over manual maps?

## Scoring rubric (1–5 each, with reasoning and citations)

| Dimension | 1 | 5 |
|---|---|---|
| Frequency of need | rare edge case | weekly/daily for most writers |
| Pain severity | mild annoyance | costs hours or causes errors in drafts |
| Workaround cost | trivial | heavy manual effort, error-prone |
| Evidence strength | 3 threads, one year | many threads across years and user types |
| Novelty | partial match exists | not found anywhere checked |
| Fit with screenwriting conventions | fights conventions | fits naturally |
| Build feasibility (non-AI) | needs AI or huge effort | derivable from script data |

"Massive workflow impact" requires high scores on frequency, severity and workaround cost together; say so plainly if the evidence doesn't reach that bar.
