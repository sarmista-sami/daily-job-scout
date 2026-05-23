## Why

The 5 scrapers produce overlapping results — the same job can appear on LinkedIn, Indeed, and a company career page simultaneously. Without deduplication the pipeline wastes AI quota scoring the same job multiple times and spams Notion with duplicate rows. This change merges all scraper outputs, normalises URLs, deduplicates within the current run, and filters out any job already seen in a previous run (stored in Notion SEEN_JOBS_DB).

## What Changes

- Add a Merge node that collects all 5 scraper branch outputs into a single array
- Add a Code node for URL normalisation (strip query strings, lowercase, trim slash)
- Add a Code node for in-run deduplication (Set-based on `url_clean`)
- Add an HTTP Request node to query Notion SEEN_JOBS_DB for all previously seen URLs
- Add a Code node to filter the current batch against the seen-jobs Set
- Add a conditional: if `new_jobs` array is empty → send "no new listings" email → stop

## Capabilities

### New Capabilities

- `scraper-merge`: Merge node collecting all parallel scraper outputs
- `url-normalisation`: Code node producing stable `url_clean` from raw URL
- `inrun-dedup`: Code node deduplicating within current run by `url_clean`
- `seen-job-filter`: Notion API query + Code node filtering already-seen jobs
- `empty-run-exit`: Conditional branch that exits cleanly when no new jobs found

### Modified Capabilities

_(none)_

## Impact

- Depends on all 5 scraper branches from proposal 2
- Outputs `new_jobs[]` consumed by Stage 4 (AI enrichment)
- Requires `NOTION_TOKEN` and `SEEN_JOBS_DB_ID` workflow variables to be set
