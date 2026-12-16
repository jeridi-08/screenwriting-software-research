---
name: reddit-user-research
description: Systematically mine r/Screenwriting (and other screenwriting communities) for what users find most and least useful in screenwriting software, recurring bugs, switching reasons and unmet wishes, with counted, cited evidence. Use this whenever a task involves Reddit, user sentiment, user complaints, bug reports, "what do writers think of" an app, feature demand, or finding hints of features users want — even if the request only says "check the subreddit" or "see what people say".
---

# Reddit User Research

Reddit is noisy: loud opinions, old threads, aspiring writers outnumbering professionals. The value comes from reading many threads in full, coding them consistently and counting — so one viral rant doesn't outweigh fifty quiet confirmations.

## Workflow

1. **Set up the logs** (create if missing):
   - `research/reddit/threads.csv` — `thread_id,url,title,date,score,num_comments,query,apps_mentioned,codes,read_in_full,notes`
   - `research/reddit/coding.md` — one block per thread: the codes you applied and the comment permalinks that justify each code.
   - `research/reddit/raw/` — saved JSON/HTML so nothing is fetched twice.
2. **Search** with the query bank below, using the access methods in `docs/agents/browser-playbook.md` → "Reddit". For each query, try relevance, top and comments sorting. Add new queries whenever threads use vocabulary you haven't searched yet (users' own words find more threads than product terms).
3. **Read each thread in full**, comments included. Skip threads with no substantive discussion, but still log them with `read_in_full=no` and a reason.
4. **Code** each thread with every code that applies (scheme below). Record the app and version when stated.
5. **Count** per theme: number of distinct threads, not comments. Note the date range: a bug from 2019 that's been fixed is history, not a current problem.
6. **Corroborate bugs** with official release notes or support articles where you can, and mark them fixed/unfixed/unknown.
7. **Update** `research/sources.csv` and `tasks/progress.md` every ~10 threads.

Fan out with subagents by query cluster (praise, complaints, bugs per app, switching, wishes). Each returns its rows for `threads.csv` and `coding.md`; you de-duplicate by thread ID.

## Coding scheme

| Code | Meaning |
|---|---|
| `USEFUL:<feature>` | Feature praised, relied on, or recommended |
| `USELESS:<feature>` | Feature ignored, called bloat, disliked, or gets in the way |
| `BUG:<app>:<short name>` | A defect: crash, data loss, formatting error, sync failure, activation/licensing problem, import/export corruption, performance |
| `SWITCH-TO:<app>:<reason>` / `SWITCH-FROM:<app>:<reason>` | Why people move between apps |
| `PRICE` | Cost, upgrade or licensing complaints/praise |
| `WISH:<need>` | Explicit request for something no app does |
| `WORKAROUND:<need>` | User describes a manual process, spreadsheet, wall of cards, second app, etc. — strong hint of an unmet need (feeds task 06) |
| `PRO` | Commenter states professional/working context (record the claim, don't verify identity) |

Normalise feature names so counts merge correctly (e.g. "Beat Board" and "the beat board thing" → `Beat Board`).

## Query bank (start here, then expand)

Replace `<app>` with Final Draft, Fade In, WriterDuet, Highland, Celtx, Arc Studio, etc.

- `<app>` worth it / vs / review / switch / alternative
- `<app>` crash / bug / lost my script / corrupted / freezes / won't open / activation / license
- `<app>` beat board / index cards / outline / navigator / revisions / reports / collaboration / mobile / iPad
- best screenwriting software / which software do you use / screenwriting app recommendations
- feature I wish / wish my software could / I use a spreadsheet for / I track characters / I use Trello/Notion/whiteboard for
- outlining workflow / how do you outline / corkboard / index cards on wall
- character arcs tracking / character map / relationship chart / who knows what (feeds task 06)
- table read / text to speech / production draft / locked pages / revision colours

## Reporting

In deliverables, show counts as "n threads", list representative citations (thread or comment permalinks, no usernames), and state the sampling limits: Reddit skews toward aspiring writers, toward people with problems, and toward English-speaking, US-based users.
