## 1. Per-Job Parallel Lookup Setup

- [ ] 1.1 For each job in `top10[]`, add a branch node that splits into two parallel paths: Hunter lookup and Google search
- [ ] 1.2 Add a Merge node per job to combine both branch results before proceeding

## 2. Hunter.io Domain Search

- [ ] 2.1 Add HTTP Request node: GET `https://api.hunter.io/v2/domain-search?domain={{company_domain}}&limit=10&api_key={{HUNTER_KEY}}`
- [ ] 2.2 Add Code node to filter response contacts by department/title for HR/recruiting keywords and extract the first match
- [ ] 2.3 Set `hiring_manager.name`, `hiring_manager.email`, `hiring_manager.job_title`, `hiring_manager.linkedin_url` from the match (or `null` if no match)
- [ ] 2.4 Apply error-handling policy; on all retries exhausted set `hiring_manager = null`

## 3. Google Boolean LinkedIn Search

- [ ] 3.1 Add HTTP Request node: GET Google search URL with Boolean query for the company + LinkedIn recruiter profiles
- [ ] 3.2 Add Code node to extract up to 3 `href` values containing `linkedin.com/in/` from the HTML response
- [ ] 3.3 Set `hiring_manager_linkedin_url` array on the job object (empty array if none found)
- [ ] 3.4 Apply error-handling policy; on failure set `hiring_manager_linkedin_url = []`

## 4. Merge Hiring Manager Data

- [ ] 4.1 Add Code node after the per-job Merge to combine `hiring_manager` (from Hunter) and `hiring_manager_linkedin_url` (from Google) into a single `hiring_manager` object on the job

## 5. Verify & Export

- [ ] 5.1 Test with a job where `company_domain = "adyen.com"` — verify Hunter returns a result or graceful null
- [ ] 5.2 Verify workflow continues when Hunter returns no contacts for a job
- [ ] 5.3 Export updated workflow JSON to `n8n-job-pipeline.json`
