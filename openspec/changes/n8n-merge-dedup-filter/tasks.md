## 1. Merge All Scraper Outputs

- [ ] 1.1 Add a Merge node configured to collect all 5 scraper branch outputs into a single array
- [ ] 1.2 Verify Merge node receives items from all 5 branches before proceeding

## 2. URL Normalisation

- [ ] 2.1 Add a Code node after the Merge node that adds `url_clean` to each item:
  ```javascript
  items.forEach(item => {
    item.json.url_clean = item.json.url.split('?')[0].toLowerCase().trim().replace(/\/$/, '');
  });
  return items;
  ```
- [ ] 2.2 Test with URLs containing `?utm_source=`, `?ref=`, and trailing `/` to verify normalisation

## 3. In-Run Deduplication

- [ ] 3.1 Add a Code node that deduplicates by `url_clean` using a Set:
  ```javascript
  const seen = new Set();
  return items.filter(item => {
    if (seen.has(item.json.url_clean)) return false;
    seen.add(item.json.url_clean);
    return true;
  });
  ```
- [ ] 3.2 Verify dedup node reduces count when duplicate URLs are present

## 4. Cross-Run Seen-Job Filter (Notion)

- [ ] 4.1 Add HTTP Request node: POST to `https://api.notion.com/v1/databases/{{SEEN_JOBS_DB_ID}}/query` with Notion auth header and `Notion-Version: 2022-06-28`
- [ ] 4.2 Add Code node to loop through all Notion pages (handling `has_more + next_cursor` pagination) and collect all `url_clean` values into a Set
- [ ] 4.3 Add Code node to filter current items against the seen-jobs Set, outputting only items NOT in the Set as `new_jobs`
- [ ] 4.4 Apply error-handling policy to the Notion HTTP Request node

## 5. Empty-Run Exit

- [ ] 5.1 Add an IF node: condition `new_jobs.length === 0`
- [ ] 5.2 On true branch: add a Gmail node sending "No new listings today — {{TODAY_DATE}}" to `RECIPIENT_EMAIL`
- [ ] 5.3 Connect the true branch to a Stop node (workflow ends)
- [ ] 5.4 Connect the false branch to Stage 4 (AI enrichment)

## 6. Verify & Export

- [ ] 6.1 Run test with mock data containing duplicates and previously-seen URLs to verify filter logic
- [ ] 6.2 Export updated workflow JSON to `n8n-job-pipeline.json`
