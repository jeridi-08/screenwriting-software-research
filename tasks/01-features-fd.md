# Task 01 — Final Draft feature inventory → `output/features_fd.md`

## Objective

List **every Final Draft feature that is publicly mentioned**, each with a citation. Completeness matters: the developer will use this as a checklist for customapp.

## Skills and docs

- Skill: `screenwriting-feature-inventory` (use its taxonomy so no category is missed)
- `deep-research` to plan and fan out
- `docs/agents/browser-playbook.md` → "finaldraft.com"

## Source order (required by the user)

1. **Interact with https://www.finaldraft.com/ first**, in the browser: full navigation walk, sitemap, every feature page with all interactive elements expanded, support/knowledge base, user guide, release notes.
2. Then other official channels (blog, YouTube, app store listings for desktop and mobile).
3. Then related third-party sources (T2, T4).
4. Reddit as the final resource — only for features not documented elsewhere, flagged Low confidence.

## Output structure

```markdown
# Final Draft — Publicly Mentioned Features

## Summary
(5–10 lines: current version, platforms, pricing model, headline capabilities, number of features catalogued)

## Method
(sources opened by tier, date range, what was inaccessible)

## Features by category
### <Category from the taxonomy>
| Feature | What it does (1–2 lines) | Version introduced / last confirmed | Platforms | Confidence | Sources |

## Features mentioned only by unofficial sources
(same table, plus a note on why it may be unreliable)

## Discontinued or changed features
(features that once existed, with evidence)

## Limitations

## Footnotes
```

## Acceptance criteria

- At least 10 unique sources; target 40+. Every reachable official feature page is in `research/sources.csv`.
- Every taxonomy category is either filled or explicitly marked "nothing found" with the searches tried.
- Version/date of introduction given where any source states it.
- Desktop and mobile (if any) are distinguished.
- Passes `docs/agents/quality-checklist.md`.
