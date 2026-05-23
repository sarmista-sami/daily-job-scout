## 1. Full Notion Page Write (top 10 jobs)

- [ ] 1.1 For each job in `top10[]`, add HTTP Request node: POST to `https://api.notion.com/v1/blocks/{{notion_page_id}}/children` to append block content
- [ ] 1.2 Build block array: Section 1 — "Match details" heading_2 + bulleted list (score, dutch, work mode, date posted, source)
- [ ] 1.3 Section 2 — "Hiring manager" heading_2 + bulleted list (name, title, email, LinkedIn URLs)
- [ ] 1.4 Section 3 — "CV suggestions" heading_2 + bulleted list per suggestion (section / original / suggested / reason)
- [ ] 1.5 Section 4 — "Cover letter" heading_2 + paragraph blocks for full cover letter text
- [ ] 1.6 Section 5 — "Outreach message" heading_2 + paragraph block
- [ ] 1.7 Section 6 — "Why you match" heading_2 + bulleted list from `match_reasons`
- [ ] 1.8 Section 7 — "Gaps to address" heading_2 + bulleted list from `gap_reasons`
- [ ] 1.9 If `generation_failed = true`, write only sections 1–2 plus a "⚠️ Generation failed" paragraph
- [ ] 1.10 Apply error-handling policy to all Notion HTTP Request nodes

## 2. Update generated_assets Flag

- [ ] 2.1 Add HTTP Request node: PATCH to `https://api.notion.com/v1/pages/{{notion_page_id}}` setting `generated_assets: true` for each successfully written top-10 page

## 3. Seen-Jobs Log (all new_jobs)

- [ ] 3.1 Add a loop (Split In Batches, size 20) over `new_jobs[]`
- [ ] 3.2 Add HTTP Request node per batch: POST to Notion pages API to create SEEN_JOBS_DB page with `url_clean`, `date_seen` (today), `title`, `company`
- [ ] 3.3 Apply error-handling policy; log failures to workflow error array

## 4. Gmail Digest Email

- [ ] 4.1 Add Gmail node with OAuth2 credential for the user's Google account
- [ ] 4.2 Set To: `{{RECIPIENT_EMAIL}}`, Subject: `"🔍 Job digest {{TODAY_DATE}} — {{new_jobs.length}} new roles, top score {{top_score}}"`
- [ ] 4.3 Build HTML body with: intro paragraph, top-10 ranked table (rank, title, company, score, dutch, mode, hiring manager email, job link, Notion link), remaining roles paragraph
- [ ] 4.4 Add Code node before Gmail to check for workflow errors and append error footer to email body if any exist
- [ ] 4.5 Apply error-handling policy to Gmail node

## 5. End-to-End Verify & Export

- [ ] 5.1 Run full workflow with test data through all 7 stages and verify Notion pages are created with all sections
- [ ] 5.2 Verify SEEN_JOBS_DB pages created for all new_jobs
- [ ] 5.3 Verify email arrives with correct table and count
- [ ] 5.4 Run workflow a second time and verify no previously seen jobs appear in new_jobs
- [ ] 5.5 Export final workflow JSON to `n8n-job-pipeline.json`
