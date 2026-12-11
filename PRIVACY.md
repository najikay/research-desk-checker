# Privacy

Research Desk checker is a small web service that looks references up in public scholarly databases. This page says what that means for your data.

## What it collects

Nothing about you. There is no account, cookie or identifier, and no tracking.

## What it receives

Claude sends it a reference's own fields (title, author names, year, DOI or arXiv id), a BibTeX text, or a few search words. It never receives your draft or your conversation.

## Where that goes

To answer, it asks five public services, with no account of yours: Crossref (`api.crossref.org`), OpenAIRE (`api.openaire.eu`), arXiv (`export.arxiv.org`), Semantic Scholar (`api.semanticscholar.org`) and OpenAlex (`api.openalex.org`). They receive the title, identifier or search words, and see the request as coming from the checker's server, not from you.

## What it keeps

No copy of what it was asked. Answers from those services are held in memory for up to 12 hours so a repeated question is not asked twice, and are gone when the server restarts. Its log holds the name of the tool called, the status and the time taken, never the reference text. The client address is kept only in memory, for a rate limit.

## Where it runs

The hosted copy is run by the author on a rented server (Fly.io, Frankfurt region). The code is open (Apache-2.0), and you can run your own copy: see `hosting/README.md`.

## Contact

Questions or concerns: open an issue at https://github.com/najikay/research-desk-checker/issues

Last updated: 2026-12-11.
