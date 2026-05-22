## 1. Shared Setup

- [x] 1.1 Add `JOB_TITLE_ENCODED` as a workflow variable (URL-encoded value of `JOB_TITLE`)
- [x] 1.2 Add a Code node after the Schedule Trigger that URL-encodes `JOB_TITLE` and sets `JOB_TITLE_ENCODED`
- [x] 1.3 Create 5 parallel branches from the trigger using n8n's branch/split pattern

## 2. LinkedIn Scraper (Branch 1)

- [x] 2.1 Add HTTP Request node: POST to Apify `curious_coder~linkedin-jobs-scraper/runs` with auth token and body (3 search queries, maxResults 50, datePosted past-week)
- [x] 2.2 Add a Wait node (5 s) then HTTP Request to poll Apify run status until `status === "SUCCEEDED"` (max 12 polls = 60 s)
- [x] 2.3 Add HTTP Request to fetch dataset items from the Apify dataset URL
- [x] 2.4 Add Code node to normalise Apify output to Raw Job Schema (source: "linkedin")
- [x] 2.5 Apply error-handling policy (continue, retry ×2, 5 s) to all HTTP Request nodes in this branch

## 3. Werk.nl Scraper (Branch 2)

- [x] 3.1 Add HTTP Request node: GET `https://www.werk.nl/werk_nl/zoeken?query={{JOB_TITLE_ENCODED}}&resultaten=50`
- [x] 3.2 Add HTML Extract node with selectors for title, company, location, URL, date
- [x] 3.3 Add Code node to normalise extracted fields to Raw Job Schema (source: "werkdotNL")
- [x] 3.4 Apply error-handling policy to HTTP Request node

## 4. Indeed NL Scraper (Branch 3)

- [x] 4.1 Add HTTP Request node: POST to Apify `misceres/indeed-scraper/runs` with country "NL", position `JOB_TITLE`, maxItems 50
- [x] 4.2 Add Wait + poll loop for Apify run completion (same pattern as LinkedIn)
- [x] 4.3 Add HTTP Request to fetch dataset items
- [x] 4.4 Add Code node to normalise to Raw Job Schema (source: "indeedNL")
- [x] 4.5 Apply error-handling policy to all HTTP Request nodes

## 5. Nationalevacaturebank Scraper (Branch 4)

- [x] 5.1 Add HTTP Request node: GET NVB search URL with URL-encoded query and location=Nederland
- [x] 5.2 Add HTML Extract node for `.vacancy-title`, `.vacancy-company`, `.vacancy-location`, `.vacancy-date`, and href
- [x] 5.3 Add Code node to normalise to Raw Job Schema (source: "nationalevacaturebank")
- [x] 5.4 Apply error-handling policy to HTTP Request node

## 6. Company Career Pages Scraper (Branch 5)

- [x] 6.1 Add a Code node with the hardcoded array of 27 company objects (company, url, selector) — see scraper-company-pages spec for full list
- [x] 6.2 Add a Split In Batches node (batch size 1) to loop one company at a time
- [x] 6.3 Add HTTP Request node: GET `{{url}}` from current batch item
- [x] 6.4 Add HTML Extract node using `{{selector}}` from current batch item
- [x] 6.5 Add Code node to normalise to Raw Job Schema (source: "company_direct", company from batch item)
- [x] 6.6 Add Merge node to collect all 27 company results into one array
- [x] 6.7 Apply error-handling policy to HTTP Request node

## 7. Connect to Stage 3

- [x] 7.1 Connect all 5 branch outputs to the Merge node (to be built in n8n-merge-dedup-filter)
- [ ] 7.2 Test each branch individually using "Test Workflow" with manual trigger
- [x] 7.3 Export updated workflow JSON to `n8n-job-pipeline.json`
