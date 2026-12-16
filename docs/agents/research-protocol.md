# Research Protocol

How to research every task in this project. The task files say *what* to find; this file says *how*.

## 1. Plan with deep-research, then fan out

At the start of each task:

1. Invoke the **`deep-research`** skill (Skill tool, or `/deep-research`) with the task's research question copied from its task file, plus this protocol's coverage targets. Let it plan the sub-questions and coordinate subagents.
2. If `deep-research` is not available, do the same thing by hand: write a research plan into `research/notes/<task>-plan.md` (sub-questions, source list, search queries), then spawn subagents with the Agent tool for independent slices.

Good slices are narrow and non-overlapping, for example:

- Final Draft official product/feature pages (navigation walk)
- Final Draft support knowledge base and user guide
- Final Draft release notes / "what's new" per version
- Third-party reviews and comparisons
- Reddit, by query cluster (see `reddit-user-research` skill)

Each subagent must return findings **with full citations** in the format of `citation-standard.md`, and the list of every URL it opened (including dead ends). You merge, de-duplicate and verify; you own the final deliverable.

## 2. Source tiers

| Tier | What | Examples (verify each still exists) |
|---|---|---|
| **T1 Official** | The vendor's own channels | finaldraft.com product, feature, "what's new", support/knowledge base, user guides, official blog, official YouTube, App Store / Mac App Store listings; fadeinpro.com feature list, version history, manual |
| **T2 Reputable third party** | Independent editorial or expert sources | Screenwriting publications and blogs, established software review sites, educators, industry guild/organisation pages, well-known screenwriter blogs and podcasts |
| **T3 Community** | User discussion | r/Screenwriting first; then other screenwriting subreddits, Done Deal Pro forums, Stage 32, vendor community forums, social posts |
| **T4 Competitor marketing** | Rival apps describing themselves or comparing themselves to Final Draft | WriterDuet, Highland, Celtx, Arc Studio, StudioBinder, Scrivener, Movie Magic Screenwriter, Trelby, KIT Scenarist/Starc, Beat, Slugline, Plottr, Campfire, Dramatica — and any others you find |

Rules:

- Feature inventories (tasks 01–02): T1 → T2 → T4 → T3, Reddit last. A feature mentioned only on Reddit is listed with Low confidence and flagged.
- User sentiment and bugs (task 03): T3 is primary; corroborate bugs with T1 release notes or support articles where possible.
- T4 claims about a rival (e.g. "Final Draft can't do X") are biased: never state them as fact without T1/T2 confirmation.
- Skip content farms and AI-generated listicles as sole sources. If a page looks auto-generated, note it and find a better source.

## 3. Coverage targets

| Task | Hard minimum (unique sources actually opened and read) | Target |
|---|---|---|
| 01 Final Draft features | 10 | 40+ (incl. every reachable official feature page) |
| 02 Fade In features | 10 | 25+ |
| 03 Usefulness & bugs | 30 Reddit threads + 5 non-Reddit | 100+ Reddit threads |
| 04 Standout & edge | 10 (beyond tasks 01–03) | 25+ |
| 05 Screenshot comparison | 10 | 20+ (docs of comparable visual tools) |
| 06 Character graph & unmet needs | 15 | 50+ (incl. every competitor site in the novelty check) |

More is better only when it adds information. Stop a line of enquiry when it **saturates**: 10 consecutive new sources that add no new feature, complaint, bug or idea. Record saturation points in `tasks/progress.md`. Do not pad counts with near-duplicate pages. If usage limits allow, keep going past the target on the most valuable lines (official docs, high-engagement Reddit threads).

## 4. Tools, in order of preference

1. **WebSearch** — discovery and query variants.
2. **WebFetch** — reading static pages and PDFs quickly.
3. **The browser** (Claude in Chrome / a browser MCP, if connected) — anything that needs interaction: navigation menus, accordions, tabs, comparison tables rendered by JavaScript, "load more" buttons, Reddit threads with collapsed comments, pages WebFetch cannot render.
4. **curl** (Reddit `.json` endpoints only; see `browser-playbook.md`).

If a tool is blocked for a site, try the next tool once. If the site still refuses, log it in `tasks/progress.md` and move on; do not hunt for workarounds such as mirrors or caches.

## 5. Save progress continuously

- `research/sources.csv` — append every source you open, even if you end up not citing it.
- `research/notes/<task>.md` — raw findings with their citation IDs.
- `tasks/progress.md` — after every ~10 sources: what's done, counts, what's next, blockers.
- Write deliverables in drafts early and refine; never hold everything in context until the end.

A fresh session should be able to read `tasks/progress.md` and continue without repeating work.

## 6. Verification pass

Before finishing a task:

1. Re-open a sample of at least 10% of cited URLs (minimum 5) and confirm they say what you cite them for.
2. Check every version number and date against a T1 source.
3. Resolve contradictions between sources explicitly in the text ("FD's site says X; a 2024 review says Y; the release notes for v13 confirm X").
4. Run `quality-checklist.md`.

For tasks 04–06, which make recommendations, spawn one fresh subagent that has **not** seen your work to review the deliverable against its task spec and the checklist, and fix what it finds.
