# Task 06 — Character-relationship graph and unmet workflows → `output/opportunities.md`

## Objective

**Part A — Character-relationship graph.** Using research, decide whether graphing the relationships between characters would be a genuine feature that would **massively** impact screenwriters' workflows. Weigh evidence for and against; reach a clear verdict.

**Part B — Unmet non-AI workflows.** Recommend workflows that:

1. are **non-AI** (deterministic, driven by the script and the writer's own input),
2. **do not currently exist** in the screenwriting industry and **do not appear on any of the websites looked at** during this project, and
3. users have **strongly hinted** they want (complaints, workarounds, wishes) without necessarily naming the feature.

## Skills and docs

- Skill: `unmet-needs-discovery` (hint mining, novelty check, scoring rubric)
- Skill: `reddit-user-research` (for the hint mining)
- `deep-research` to fan out the competitor novelty check and demand search

## Output structure

```markdown
# Opportunities: Character Graphs and Workflows Nobody Offers

## Summary

## Method

## Part A — Character-relationship graph
### Does it already exist? (who offers what, cited)
### Evidence of demand (threads, counts)
### Evidence against / reasons writers may not use it
### Workflow impact assessment (rubric scores with reasoning)
### Verdict: build / build as part of something else / don't build
### If building: minimum useful version for customapp (non-AI, derived from the script where possible)

## Part B — Unmet non-AI workflows
For each idea:
### <Idea name>
- The hint: what users say (≥3 independent threads, cited)
- The underlying need
- Novelty check: queries run + sites/pages checked where it was not found (IDs)
- Closest existing thing and why it falls short
- How it would work (non-AI)
- Rubric score and risks

## Ideas rejected
(ideas that turned out to exist already, or lacked evidence — with the evidence)

## Limitations

## Footnotes
```

## Acceptance criteria

- At least 15 unique sources; target 50+.
- The novelty check covers every website visited in tasks 01–05 (use `research/sources.csv`) plus the competitor list in `research-protocol.md`; phrased as "not found in N sources checked as of <date>".
- Every Part B idea has ≥3 independent cited user hints; ideas with fewer go to "Ideas rejected" or are flagged.
- No AI features in Part B.
- Reviewed by a fresh subagent. Passes `docs/agents/quality-checklist.md`.
