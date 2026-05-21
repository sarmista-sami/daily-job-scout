## 1. Notion Database Setup (manual)

- [x] 1.1 Create `SEEN_JOBS_DB` in Notion with properties: `url_clean` (title), `date_seen` (date), `title` (rich_text), `company` (rich_text)
- [x] 1.2 Create `DIGEST_DB` in Notion with all properties per spec: Name (title), url, company, score, dutch_requirement, work_mode, date_posted, date_added, source, generated_assets, notion_page_url
- [x] 1.3 Copy both Notion database IDs and keep them ready for workflow variable entry

## 2. n8n Credentials Setup

- [x] 2.1 In n8n → Credentials, create a "Header Auth" credential named `APIFY_TOKEN` with the Apify token value
- [x] 2.2 Create credential `GEMINI_KEY` (Generic Credential / API Key) for Google Gemini
- [x] 2.3 ~~Create credential `ANTHROPIC_KEY`~~ — superseded; Gemini used for all AI stages
- [x] 2.4 Create credential `HUNTER_KEY` (Generic Credential / API Key) for Hunter.io
- [x] 2.5 Create credential `NOTION_TOKEN` (Notion API credential) for Notion integration

## 3. Workflow Skeleton

- [x] 3.1 Create a new workflow in n8n named "Job Search Pipeline"
- [x] 3.2 Add a Schedule Trigger node: cron `0 7 * * 1-5`, timezone `Europe/Amsterdam`
- [x] 3.3 Set workflow variables: `JOB_TITLE`, `CV_TEXT`, `RECIPIENT_EMAIL`, `SEEN_JOBS_DB_ID`, `DIGEST_DB_ID`
- [ ] 3.4 Paste the Notion DB IDs from step 1.3 into `SEEN_JOBS_DB_ID` and `DIGEST_DB_ID`
- [x] 3.5 Add a placeholder No-Op node after the trigger (to be replaced by Stage 2 scrapers)

## 4. Error Handling Policy

- [x] 4.1 Document the standard HTTP Request node error config (continue on error, retry ×2, 5 000 ms wait) in a workflow sticky note for reference during all future stages
- [x] 4.2 Verify the Schedule Trigger fires by using "Test Workflow" with a manual trigger

## 5. Export & Verify

- [x] 5.1 Export workflow JSON to `n8n-job-pipeline.json` in this repository
- [x] 5.2 Confirm all credential references appear in the JSON (no inline tokens)
- [x] 5.3 Verify workflow variables panel shows all 5 variables with correct names
