# Changelog

## 0.4.9 — 2026-12-14

- Higher ceilings as use grows: 40,000 tool calls a day (was 15,000) and 240 a minute with bursts of 120 (was 120 and 60). Calls to each outside database are still paced one by one inside the server.

## 0.4.8 — 2026-12-12

- `/health` now reports `refused`: how many requests the server turned away since it started, by which limit (flood, address, tool_rate, daily).

## 0.4.7 — 2026-12-12
- **Handshakes are no longer counted per address** (reported in claude-research-skills#2). Every Claude user reaches the server from Anthropic's shared outbound addresses, so the per-address limit now counts tool calls only; connecting, listing tools and pinging are never refused on that count. A high ceiling on all messages stays as a flood guard.
- **Crossref calls go one at a time, a second apart.** Its public pool allows one request a second with no parallel calls, and about a quarter of the checker's Crossref calls were being refused. When the Crossref queue is long, a title search starts at OpenAIRE.
- **Shorter waits under load.** The arXiv queue is measured when its turn comes, not when the check starts, and arXiv is not asked when the title is already matched and only the authors are missing.
- **An unknown arXiv id is said** (`unchecked`, "the arXiv id given is unknown to arXiv"); an unknown DOI with no title was already `unchecked` since 0.4.5 (both from claude-research-skills#1).
- The daily ceiling is 15,000 tool calls (was 6,000): the service was on course to reach 6,000 by early evening.
- Tests: the daily-cap test restores the cap it sets.

## 0.4.6 — 2026-12-11
- The checker has its own repository. Until now it lived inside the Research Desk plugin (github.com/najikay/claude-research-skills), whose changelog has its earlier history. No change in behaviour.

## 0.4.5 — 2026-12-11
- **Faster title checks.** The order is now Crossref, OpenAIRE, then arXiv. arXiv allows one call every three seconds, so it comes after the two fast indexes and is asked only when they did not verify the paper; it still catches the newest preprints.
- **A DOI no longer depends on OpenAlex alone.** When OpenAlex does not know a DOI or cannot answer, Crossref is asked (arXiv for an arXiv DOI). A verdict or lookup that came this way names its source.
- **`citation_neighbours` has a second road.** OpenAlex stays first (it can sort citing papers by citations), but its list queries draw on a small free daily credit; when it refuses, the reference list comes from Semantic Scholar or the list deposited at Crossref, and citing papers from Semantic Scholar, with a note that they are the most cited of the 100 it listed.
- **`/health` counts each outside service** for the day: answered, served from cache, rate-limited, failed. Counts only.
- A refused Semantic Scholar call is tried once more a second later.

## 0.4.4 — 2026-12-11
- **No OpenAlex search at all.** OpenAlex's free search budget is small (100 a day per address, 1,000 with a key), so the last-resort title search moved to two broad indexes with no daily budget and no key: OpenAIRE (7,200 requests an hour), then Semantic Scholar as a second opinion. OpenAlex is asked only for works by DOI or id and their citations, which it does not charge for. The search counter, `OPENALEX_DAILY_SEARCHES` and the budget fields of `/health` are gone.
- **`not_found` rule.** Said when OpenAIRE answered and showed its whole list under that title (20 works or fewer) with nothing close, or when Semantic Scholar answered that no title is close. If neither could say so, the verdict is `unchecked` with the reason.
- `search_works` asks Crossref, then OpenAIRE.

## 0.4.3 — 2026-12-11
- **Title searches moved to Crossref.** OpenAlex now charges searches against a small free daily budget and rate-limits anonymous searches under load, which made calls fail or hang. A reference is now looked up by title in Crossref (free, no budget), then arXiv; an OpenAlex search runs only when neither found the paper, and is counted and capped (`OPENALEX_DAILY_SEARCHES`). OpenAlex's free calls (DOI and id lookups, citations) are unchanged.
- **One search per reference.** The reprint and the original come back in one answer and the year is judged here; the second, year-filtered search is gone. The first author and year go into the Crossref query so the original ranks first.
- **Never a false `not_found`.** "Not found" is said only when OpenAlex's broad index answered; if only Crossref or arXiv could be asked, the verdict is `unchecked` and says why.
- **No hanging.** A rate-limited answer that asks for a long wait is reported at once; only a pause of 2 s or less is retried. arXiv's title search is skipped when its shared queue is longer than 8 s.
- **Answers are cached** for 12 hours. `search_works` asks Crossref first.
- Hosted service: **handshakes are no longer refused.** The 120-a-minute ceiling counted every message, and session handshakes alone (initialize, tools/list) arrive at about 260 a minute, so over half of all requests were answered "busy". That ceiling now applies to tool calls only; all messages together have a ceiling of 3,000 a minute.
- Hosted service: the daily ceiling is 6,000 tool calls (was 3,000); `/health` also shows today's OpenAlex searches.
