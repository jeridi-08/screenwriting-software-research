# Citation Standard

Every deliverable uses Markdown footnotes. Every factual sentence or table row carries at least one footnote. Opinions and recommendations are labelled as such and point to the evidence they rest on.

## In-text

```markdown
Final Draft's Beat Board lets writers arrange free-form story beats on a canvas.[^fd-3]
```

In tables, put footnotes in a **Sources** column: `[^fd-3] [^fd-17]`.

## Footnote format

```markdown
[^fd-3]: Final Draft — "Beat Board" (product page). https://www.finaldraft.com/… · Tier T1 · accessed 2026-12-16 · applies to: Final Draft 13 · "short quote ≤25 words if the wording matters"
```

Fields, in order:

1. **Publisher — "Page title"** (page type)
2. **Full URL** — the exact page, not the homepage. For Reddit, the thread URL, or the comment permalink when citing one comment.
3. **Tier** — T1/T2/T3/T4 (see `research-protocol.md`)
4. **Accessed** — ISO date (run `date` to get today's date)
5. **Applies to** — app version or date of the post, when known
6. **Quote** — optional, ≤25 words, only if exact wording matters

ID prefixes: `fd-` (task 01), `fi-` (02), `use-` (03), `edge-` (04), `ui-` (05), `opp-` (06). IDs must match the `id` column in `research/sources.csv`.

## Confidence labels (feature tables)

- **High** — confirmed by a current T1 source.
- **Medium** — T1 but older version, or two independent T2 sources.
- **Low** — single T2/T3/T4 source only. Flag it.

## Evidence log — `research/sources.csv`

One row per source opened. Columns:

```
id,url,title,publisher,tier,type,date_published,accessed,task,used_in_deliverable,notes
```

- `type`: product-page, support-article, manual, release-notes, blog, review, video, reddit-thread, forum-thread, app-store, competitor-page, other
- `used_in_deliverable`: yes / no
- `notes`: one line — what it contributed, or why it was a dead end

Quote any field containing commas.

## Reddit specifics

- Cite thread or comment permalinks; record the post date and, in notes, the score and comment count at access time.
- Never include usernames in deliverables.
- When counting mentions (task 03), each thread counts once per theme no matter how many comments repeat it; record the count method in the deliverable.

## Absence claims

When you say something was not found, cite the search: list the queries and the pages checked, with their IDs. Phrase it as "not found in [N] sources checked as of [date]".
