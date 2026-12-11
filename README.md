# Research Desk checker

**Checks whether a reference is real.** A small MCP server that looks a reference up in public scholarly databases and returns a verdict with the reasons. It is the checker behind the [Research Desk](https://github.com/najikay/claude-research-skills) plugin for Claude, and it runs as a hosted service at `https://research-desk-checker.fly.dev/mcp`.

It is a lookup, not a judgement from memory: a reference is called verified only when a record was found.

## Tools

| tool | what it does |
|---|---|
| `verify_reference` | one reference (title, authors, year, DOI, arXiv id) → `verified` (title, first author, year agree) / `partial` (title agrees; year off or no authors given) / `mismatch` (wrong author or title, or an identifier that points elsewhere) / `not_found` (a broad index answered and has no such title) / `unchecked` (the services could not be asked), with the matched record and the reasons |
| `verify_bibtex` | the same for every entry of a `.bib` text, with counts |
| `lookup_reference` | clean metadata for a DOI, arXiv id or OpenAlex id |
| `search_works` | candidate papers for a few search words |
| `citation_neighbours` | what a paper cites and the most-cited papers citing it |

## How it looks a reference up

1. **By DOI**, at OpenAlex; when OpenAlex does not know it or cannot answer, at Crossref (arXiv for an arXiv DOI).
2. **By arXiv id**, at arXiv.
3. **By title**, at Crossref, then OpenAIRE, then arXiv, and last Semantic Scholar as a second opinion. Every candidate is compared with the reference on title, first author and year.

`not_found` is said only when a broad index (OpenAIRE or Semantic Scholar) answered in full and has no such title. If the services could not be asked, the verdict is `unchecked` and says why.

All five services are public and need no account or key. No OpenAlex search is ever made (its free search budget is small); OpenAlex is asked only for works by DOI or id and for citation lists, and both have a fallback.

## Use it

In an MCP client that speaks Streamable HTTP:

```json
{ "mcpServers": { "reference-lookup": { "type": "http", "url": "https://research-desk-checker.fly.dev/mcp" } } }
```

Or run it yourself (standard-library Python 3.10+, nothing to install):

```
python3 servers/reference_lookup/server.py                 # stdio
python3 servers/reference_lookup/remote.py --port 8080     # HTTP
```

Hosting, limits and the health endpoint are described in [hosting/README.md](hosting/README.md).

## Data

It stores nothing and has no account. What it receives and where that goes is in [PRIVACY.md](PRIVACY.md).

## Tests

`pip install -r requirements-dev.txt && python -m pytest -q` runs the offline tests: every HTTP call is replaced by a fake.

## License

Apache-2.0.
