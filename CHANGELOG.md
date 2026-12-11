# Changelog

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
