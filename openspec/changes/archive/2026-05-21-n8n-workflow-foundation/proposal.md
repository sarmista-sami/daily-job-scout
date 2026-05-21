## Why

The n8n job search pipeline needs a stable base before any scraping or AI logic is added: a scheduled trigger that fires on Amsterdam time, workflow-level variables for the job title and CV text, credential slots for all external APIs, and the two Notion database schemas that every downstream stage writes to. Without this foundation none of the later stages can be built or tested in isolation.

## What Changes

- Create the n8n workflow JSON skeleton with a Schedule Trigger node (weekdays 07:00 Europe/Amsterdam)
- Define workflow-level static variables: `JOB_TITLE`, `CV_TEXT`, `RECIPIENT_EMAIL`
- Register n8n credential entries (empty, to be filled by user): `APIFY_TOKEN`, `GEMINI_KEY`, `HUNTER_KEY`, `NOTION_TOKEN`
- Document and create the two Notion databases: `SEEN_JOBS_DB` and `DIGEST_DB` with all required properties
- Add workflow-level variables for `SEEN_JOBS_DB_ID` and `DIGEST_DB_ID`
- Add a global error-handling policy node (continue on error, 2 retries, 5 s delay) to be referenced by all HTTP Request nodes

## Capabilities

### New Capabilities

- `workflow-trigger`: Schedule Trigger node firing weekdays at 07:00 Europe/Amsterdam
- `workflow-variables`: Static workflow variables for job title, CV text, email recipient, and all API keys/DB IDs
- `notion-db-schemas`: SEEN_JOBS_DB and DIGEST_DB schemas with correct property types, documented for manual creation in Notion UI
- `error-handling-policy`: Standard HTTP error policy (continue, retry ×2, 5 000 ms wait) applied globally

### Modified Capabilities

_(none — this is the first change)_

## Impact

- Creates `n8n-job-pipeline.json` workflow skeleton importable into http://localhost:5678/
- All subsequent proposals (scrapers, dedup, AI, etc.) depend on the credential names and variable names defined here
- User must manually create the two Notion databases and paste their IDs into the workflow variables before any stage can run
