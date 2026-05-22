## Context

n8n supports parallel branch execution natively. After the Schedule Trigger, 5 branches run simultaneously. LinkedIn and Indeed use Apify (async run → poll dataset URL); Werk.nl and Nationalevacaturebank use direct HTTP GET + HTML Extract; company pages use a loop over a hardcoded array.

All scrapers must output objects matching the Raw Job Schema before connecting to the Merge node.

## Goals / Non-Goals

**Goals:**
- 5 working parallel scraper branches outputting Raw Job Schema objects
- Each branch gracefully continues on error (single-source failure doesn't stop run)
- URL-encode `JOB_TITLE` for use in GET query strings

**Non-Goals:**
- Deduplication (Stage 3)
- AI enrichment (Stage 4)
- Pagination beyond initial result set (first 50 results per source is sufficient)

## Decisions

**Decision: Use Apify for LinkedIn and Indeed, not direct scraping**
LinkedIn and Indeed actively block bots. Apify actors handle fingerprint rotation and CAPTCHA. Direct HTTP scraping of these sites would be unreliable and may violate ToS.

**Decision: Hardcode company career page list as static JSON in a Code node**
The list of 10 companies changes rarely. A static array in a Code node is readable, versionable, and requires no external config. Alternative: store in Notion — adds a dependency and latency.

**Decision: Normalise all output to Raw Job Schema in each scraper branch (not centrally)**
Each source has different field names. Normalising at the branch level keeps the Merge node simple (it just concatenates arrays). Centralised normalisation would require source-specific logic in one node — harder to debug.

**Decision: Poll Apify dataset with a Wait node (5 s intervals, max 60 s timeout)**
Apify runs are async. A simple polling loop with a Wait node is readable and testable. n8n doesn't have a native "wait for webhook" from Apify in the free tier.

## Risks / Trade-offs

- **Risk: Apify actor IDs or selectors change** → Mitigation: pin actor IDs in workflow variables; HTML selectors are best-effort and may need maintenance.
- **Risk: Werk.nl and NVB may change HTML structure** → Mitigation: scraper branches are isolated; failure just reduces that day's job set.
- **Risk: Google rate-limits company page scraping** → Mitigation: 10 pages with ~2 s interval between requests; failure continues silently.
