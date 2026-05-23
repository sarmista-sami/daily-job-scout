## 1. Batch Loop Setup

- [ ] 1.1 Add Split In Batches node after `new_jobs` output: batch size 10
- [ ] 1.2 Connect batch output to the Gemini enrichment node

## 2. Gemini Enrichment (dutch_requirement + work_mode)

- [ ] 2.1 Add HTTP Request node: POST to `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key={{GEMINI_KEY}}`
- [ ] 2.2 Set request body with enrichment prompt template, injecting `{{description}}`
- [ ] 2.3 Add Code node to parse Gemini response JSON and add `dutch_requirement` and `work_mode` to each job
- [ ] 2.4 Add fallback in parse node: on parse failure set defaults (`"none"`, `"onsite"`)
- [ ] 2.5 Apply error-handling policy to HTTP Request node
- [ ] 2.6 Add Wait node (4 s) after each batch to stay within Gemini 15 RPM limit

## 3. Gemini CV Scoring

- [ ] 3.1 Add HTTP Request node: POST to same Gemini endpoint with scoring prompt, injecting `CV_TEXT`, `title`, `company`, `description` (truncated to 4 000 chars)
- [ ] 3.2 Add Code node to parse response and add `score`, `match_reasons`, `gap_reasons` to each job
- [ ] 3.3 Add fallback: on parse failure set `score = 0`, `match_reasons = []`, `gap_reasons = ["Scoring failed"]`
- [ ] 3.4 Apply error-handling policy to HTTP Request node

## 4. Write All Jobs to Notion DIGEST_DB

- [ ] 4.1 Add HTTP Request node: POST to `https://api.notion.com/v1/pages` to create a DIGEST_DB page per job
- [ ] 4.2 Map all DIGEST_DB properties per spec (Name, url, company, score, dutch_requirement, work_mode, date_posted, date_added, source, generated_assets=false)
- [ ] 4.3 Store the returned Notion page `id` on the job object as `notion_page_id` (needed for Stage 7 update)
- [ ] 4.4 Apply error-handling policy to HTTP Request node

## 5. Select Top 10

- [ ] 5.1 Add Code node to sort `new_jobs` by `score` DESC then `date_posted` DESC and slice first 10:
  ```javascript
  const sorted = items.sort((a, b) => {
    if (b.json.score !== a.json.score) return b.json.score - a.json.score;
    return new Date(b.json.date_posted) - new Date(a.json.date_posted);
  });
  return sorted.slice(0, 10);
  ```
- [ ] 5.2 Output `top10[]` to Stage 5 (hiring manager lookup) and Stage 6 (Claude generation)

## 6. Verify & Export

- [ ] 6.1 Run test with ≥ 15 mock jobs and verify: all enriched, all written to Notion, correct 10 selected
- [ ] 6.2 Confirm `notion_page_id` is attached to each job in `top10[]`
- [ ] 6.3 Export updated workflow JSON to `n8n-job-pipeline.json`
