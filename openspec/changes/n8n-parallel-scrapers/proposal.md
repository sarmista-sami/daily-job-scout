## Why

The pipeline has no data without scrapers. This change adds all 5 parallel scraper branches (LinkedIn via Apify, Werk.nl, Indeed NL, Nationalevacaturebank, and 10 direct company career pages) and normalises their output to a shared Raw Job Schema so downstream stages receive a uniform array regardless of source.

## What Changes

- Add 5 scraper branches running in parallel after the Schedule Trigger
- Each scraper outputs job objects conforming to the Raw Job Schema
- LinkedIn and Indeed NL use Apify HTTP POST → poll dataset; Werk.nl, NVB, and company pages use HTTP GET + HTML Extract
- Each node follows the global error-handling policy (continue, retry ×2, 5 s)
- Introduce workflow variable `JOB_TITLE_ENCODED` (URL-encoded version of `JOB_TITLE`)

## Capabilities

### New Capabilities

- `scraper-linkedin`: Apify LinkedIn jobs scraper — POST run, poll dataset, normalise to schema
- `scraper-werkdotnl`: HTTP GET Werk.nl search page, HTML Extract, normalise
- `scraper-indeed-nl`: Apify Indeed NL scraper — POST run, poll dataset, normalise
- `scraper-nationalevacaturebank`: HTTP GET NVB search page, HTML Extract, normalise
- `scraper-company-pages`: Loop over 10 hardcoded company career page URLs, HTML Extract, normalise
- `raw-job-schema`: Shared data contract all scrapers normalise to

### Modified Capabilities

_(none)_

## Impact

- Depends on `workflow-variables` and `error-handling-policy` from proposal 1
- Outputs merged into Stage 3 (n8n-merge-dedup-filter)
- Requires valid `APIFY_TOKEN` credential to be set before testing LinkedIn and Indeed scrapers
