## Context

After 5 parallel scraper branches complete, their outputs are arrays of Raw Job Schema objects. The Merge node concatenates them. Before passing to AI stages, the pipeline must remove duplicates (same job from multiple sources) and filter out jobs already processed in previous runs (stored in Notion SEEN_JOBS_DB).

## Goals / Non-Goals

**Goals:**
- Single clean `new_jobs[]` array of truly new, deduplicated jobs passed to Stage 4
- Clean exit with a "no new listings" email if nothing new is found

**Non-Goals:**
- Scoring or enrichment (Stage 4)
- Updating SEEN_JOBS_DB (that happens at the END of the run in Stage 9, not here)

## Decisions

**Decision: Normalise URLs in a Code node before dedup, not in scrapers**
Scrapers may produce URLs with different query strings from the same job. Centralising URL normalisation (strip `?utm_*`, lowercase, trim trailing slash) at Stage 3 ensures consistent dedup regardless of source.

**Decision: Query ALL SEEN_JOBS_DB records at run start (full fetch), not per-job lookup**
Fetching the full seen-jobs set once and loading into a JavaScript Set is O(1) per lookup. Per-job API calls would be O(n) Notion requests — slow and burns rate limit.
Limitation: SEEN_JOBS_DB grows unboundedly. At typical scale (50–150 new jobs/day × 250 workdays/year ≈ 37 500 records after 1 year) the Notion API response is still well within payload limits.

**Decision: Early exit (stop workflow) when no new jobs, not just skip**
An empty `new_jobs` array means there's nothing for any downstream stage to do. Stopping the workflow cleanly and sending a brief email is more useful than running 6 more stages that each produce empty output.

## Risks / Trade-offs

- **Risk: Notion SEEN_JOBS_DB query times out for very large datasets** → Mitigation: Notion API paginates at 100 results — the Code node must loop through all pages using the `next_cursor` field.
- **Risk: URL normalisation misses edge cases (hash fragments, shortened URLs)** → Mitigation: the normalisation logic is isolated in one Code node and easy to extend.
