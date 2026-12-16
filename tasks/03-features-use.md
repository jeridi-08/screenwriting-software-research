# Task 03 — Usefulness and bugs per r/Screenwriting → `output/features_use.md`

## Objective

From https://www.reddit.com/r/Screenwriting/ (primary) and other community sources (secondary), identify:

1. Features users find **most useful** (praised, relied on, cited as the reason they use or switch to an app).
2. Features users find **least useful** (ignored, disliked, called bloat, or actively get in the way).
3. **Common bugs** (crashes, data loss, formatting errors, sync/collaboration failures, licensing/activation problems, import/export corruption, performance), across Final Draft, Fade In and other apps.

## Skills and docs

- Skill: `reddit-user-research` (query bank, coding scheme, counting method)
- `deep-research` to fan out query clusters to subagents
- `docs/agents/browser-playbook.md` → "Reddit"

## Output structure

```markdown
# What Screenwriters Find Useful, Useless and Broken

## Summary

## Method
(subreddits, queries, threads read, date range, how mentions were counted, coding scheme)

## Most useful features
| Rank | Feature | App(s) | Threads mentioning (n) | Typical reason | Representative sources |

## Least useful features
| Rank | Feature | App(s) | Threads mentioning (n) | Typical complaint | Representative sources |

## Features people switch apps over
(pull factors and push factors, with counts)

## Common bugs
| Bug | App & version(s) | Symptoms | Threads (n) | Date range | Workaround reported | Fixed? (T1 release note/support article if found) | Sources |

## Patterns by user type
(e.g. students/aspiring vs working professionals, film vs TV, Mac vs Windows — only where the evidence supports it)

## Limitations

## Footnotes
```

## Acceptance criteria

- At least 30 Reddit threads read in full (comments included) + 5 non-Reddit sources; target 100+ threads.
- Every ranked item has a thread count and at least two cited threads, or is flagged as single-source.
- Bugs are attributed to an app and, where known, a version; "fixed?" column checked against T1 where possible.
- The thread log `research/reddit/threads.csv` is complete (see the skill).
- Passes `docs/agents/quality-checklist.md`.
