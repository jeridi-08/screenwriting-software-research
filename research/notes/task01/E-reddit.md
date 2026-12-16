# Task 01, Slice E — Final Draft features as described on Reddit (T3) — BLOCKED

Status as of 2026-12-16: **no Reddit thread could be opened with the tools available to this subagent.** No findings are recorded under the taxonomy headings, because none could be verified against an opened source. This slice needs to be redone by the agent that owns the browser (Claude_Browser), which is the method the playbook lists first for Reddit.

## What was tried (all read-only, single requests, ≥3 s apart)
- `curl` with UA "screenwriting-app-research/1.0 (personal research, read-only)":
  - `https://old.reddit.com/r/Screenwriting/search.json?q=final+draft+13&restrict_sr=on&sort=relevance&t=all&limit=100` → HTTP 302 to `old.reddit.com/login/?reason=lor2` (login wall) [fd-400]
  - `https://old.reddit.com/r/Screenwriting/comments/<id>/.json` and `/r/Screenwriting/top.json` → same 302 to login [fd-401]
  - `https://www.reddit.com/r/Screenwriting/search.json?...` → HTTP 403 [fd-402]
  - `https://www.reddit.com/r/Screenwriting/comments/192ex2m/final_draft_13_is_out/` (HTML) → HTTP 200 but the body is a JavaScript bot-challenge page, no content [fd-403]. Not bypassed (bot-detection bypass is prohibited).
  - `https://api.reddit.com/r/Screenwriting/comments/192ex2m` → HTTP 403 [fd-404]
- WebFetch: "unable to fetch from www.reddit.com" and "unable to fetch from old.reddit.com" [fd-403][fd-405].
- WebSearch with `allowed_domains: ["reddit.com"]` → API error: reddit.com not accessible to the search user agent.
- WebSearch without a domain filter (11 queries, listed below) returns Reddit content only via third-party Reddit front-ends/mirrors (redlib/birdcat-style hosts). Per the browser playbook ("No mirrors, caches or archive sites as workarounds") these were **not opened** and nothing from their snippets is recorded as a finding.
- Nothing written to `research/reddit/raw/` (no JSON obtained).

Queries run (WebSearch, 2026-12-16): `site:reddit.com/r/Screenwriting final draft 13 new features worth upgrading`; `site:reddit.com/r/Screenwriting final draft story map removed`; `site:reddit.com/r/Screenwriting "final draft" hidden feature tips`; `r/Screenwriting final draft beat board useless OR love outline editor`; `r/Screenwriting "final draft cloud" OR "final draft go" thoughts`; `r/Screenwriting final draft collaboration lag OR "text to speech" OR "script compare"`; `r/Screenwriting final draft subscription suite reaction`; `r/Screenwriting final draft revision mode locked pages tips`; `r/Screenwriting final draft navigator reports characters useful`; `r/Screenwriting final draft fountain export highland`; `r/Screenwriting "final draft 12" OR "final draft 13" crash bug`; plus 3 broader variants (story map/index cards; worth it 2025; iPad/mobile discontinued).

## Candidate r/Screenwriting threads for the browser owner to open
Thread IDs and titles come from search-result URLs only; the canonical reddit.com URLs below were built from those IDs and have **not** been opened. Dates are the search engine's labels and are unverified. Each is in `threads_E.csv` with `read_in_full=no`.

| Thread ID | Title (from search result) | Date label | Why open it |
|---|---|---|---|
| 192ex2m | Final Draft 13 is OUT! | 2024-01-09 | Launch reactions; FD13 features, upgrade price, emoji etc. |
| 192tida | The official Final Draft post about Final Draft 13 | 2024-01-09 | Vendor's own post in the subreddit; comments = user Q&A on features |
| 1jcpclv | I hate Final Draft | 2025-03-16 | Subscription move, FD Mobile no longer supported, Highland on iPad |
| 1gpi606 | Writer Duet vs Final Draft | 2024-11-12 | Final Draft Go not on Android; cloud storage |
| 1mnib7g | I'm thinking about going back to Final Draft | 2025 (unverified) | Beat Board as digital index cards; split screen beats + script |
| 1kieu6e | What was your worst Final Draft crash | 2025 (unverified) | Crash reports incl. FD 13.2.3 on macOS 15.5; Windows stability (task 03 bugs) |
| 1kzu44u | Help: Final Draft 13 crashing on opening file | 2025 (unverified) | Bug; fix by reinstalling latest build (task 03) |
| 1jsensu | Final Draft keeps closing down due to an error | 2025-04-05 | Bug (task 03) |

Suggested browser queries (old.reddit.com search, restrict_sr=on, sort relevance/top/comments, t=all) not yet covered by candidates: "story map"; "final draft cloud"; "final draft go"; "navigator 2.0"; "structure lines"; "outline editor"; "speech" / "text to speech" / "dictation"; "script compare"; "tagging"; "reports"; "revision mode"; "locked pages"; "fountain"; "alt dialogue" / "alternate dialogue"; "smarttype"; "final draft tip".

## 1. Script formatting and writing
- No verified community-only findings (Reddit inaccessible).
## 2. Navigation and views
- No verified community-only findings.
## 3. Story development and outlining
- No verified community-only findings. Open question for the browser pass: do users confirm Story Map was removed after FD11 (slice B inferred removal from the FD12 manual)?
## 4. Revision and production
- No verified community-only findings.
## 5. Collaboration and sharing
- No verified community-only findings.
## 6. Import and export
- No verified community-only findings.
## 7. Audio and accessibility
- No verified community-only findings.
## 8. Productivity and analysis
- No verified community-only findings.
## 9. Platforms, pricing and licensing
- No verified community-only findings. Leads to check in the browser: FD Mobile (perpetual) replaced by subscription Final Draft Go; Go not on Android (threads 1jcpclv, 1gpi606).
## 10. AI and assistive features
- No verified community-only findings.
## 11. Ecosystem and integration
- No verified community-only findings.
## 12. Positioning claims
- Not applicable.

## Community corrections of official claims
- None verified. Leads only (unverified, from search-engine summaries of mirror pages; do not cite): crash reports on FD 13.2.3/macOS 15.5 and claims FD13 is less stable on Windows than Mac (1kieu6e).

## Suspicious content
- None seen. (Reddit's bot-challenge page is an access control, not an instruction to the agent.)

## For tasks 4–6
- Nothing verified. Leads for the browser pass: Beat Board used as "digital index cards" and paired with split-screen script view (1mnib7g) — relevant to visual-planning praise for tasks 4–5; subscription backlash and loss of perpetual mobile licence (1jcpclv) — competitor-edge angle for task 4.
