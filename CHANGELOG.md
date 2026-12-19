# Changelog

Each correction gets a new version and a line here. Report an error in a GitHub issue.

## 2026.Q4.1 — 19 December 2026

- Scope aligned with the published Q4 2026 report at `everyinfra.com/en/research/web-data-api-price-index`:
  the index covers 26 providers in two lines (16 search APIs, 10 scraping and platform-data APIs).
  All search and scraping figures, medians, quartiles and Wayback archive checks are unchanged.
- Recomputed `data/2026-q4/index.csv`, `data/2026-q4/headlines.json` and `README.md`, and updated
  `METHODOLOGY.md`, `CITATION.cff`, `.zenodo.json` and `datapackage.json`. Released on Zenodo under
  DOI `10.5281/zenodo.25420899` (concept DOI `10.5281/zenodo.24453413`).

## 2026.Q4 — 22 November 2026

- First edition with archived copies covering search APIs and scraping and platform-data APIs.
  The publisher's own rows are marked and are not part of any headline number.
- All pages were read on 22 November 2026 between 20:29 and 20:52 SGT and saved to the Wayback
  Machine the same day (19:19 to 21:19 SGT).
- Before release, a second reader recomputed every row from the saved pages without seeing the first
  reader's working. One error was found and corrected: the Bright Data SERP lowest price missed two
  steps of the plan slider (now $1,999 for 2,000,000 requests instead of the first step). The same
  pass led to the decisions on ScraperAPI, Zyte and EnsembleData in `METHODOLOGY.md`.
- A red-team review of the report draft, before release, led to these corrections. The comparison
  sentence now starts at the oldest earlier copy it uses (13 September 2026), not at the previous
  reading, and `changes.csv` has a `timing` column: Perplexity's Fast Search launched on 24 September
  2026, two days before the previous reading, and Exa's $4 mode appeared between 19 and 29 September.
  `METHODOLOGY.md` states what Linkup's documentation says about deep search.
- `data/2026-09-26/readings.csv` holds the earlier reading from everyinfra.com (period 0), for
  comparison. `changes.csv` gives the cause of each difference.

## Corrections

- 23 November 2026, before the 2026.Q4 release was tagged. The EveryInfra (publisher) rows now have a minimum
  payment of $10: `min_payment_usd` in `index.csv`, `min_topup_usd` and `min_topup_quote` in
  `providers.csv`. The EveryInfra pricing page did not state a minimum top-up when it was read on
  22 November 2026, so the field was blank, as it is for every provider whose page is silent. The
  smallest top-up in the customer console was already $10. The publisher then added the sentence
  "Each top-up must be at least $10." to the pricing page, and the rows quote it. The archived copy of
  22 November 2026 does not have the sentence; this later copy has it:
  https://web.archive.org/web/20261123030208/https://everyinfra.com/en/pricing. No price and no
  headline number changed.
