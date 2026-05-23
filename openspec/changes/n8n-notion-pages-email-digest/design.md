## Context

This is the output stage. It has two distinct write targets (Notion pages for top-10 jobs, Notion seen-jobs log for all new jobs) and one notification output (Gmail HTML email). The Notion page write updates an existing DIGEST_DB row (created in Stage 4) with full content blocks.

## Goals / Non-Goals

**Goals:**
- Full rich Notion pages for top-10 jobs with all 7 content sections
- Complete seen-jobs log for all new_jobs (not just top 10)
- HTML email digest delivered to RECIPIENT_EMAIL
- `generated_assets = true` set on top-10 DIGEST_DB pages

**Non-Goals:**
- Sending the cover letter or outreach message automatically (human review first)
- Notion page deletion or archiving of old records

## Decisions

**Decision: Update existing DIGEST_DB page (created in Stage 4) rather than creating a new one**
Stage 4 already created a DIGEST_DB row for each job. Updating it (via Notion page ID) ensures there's one canonical page per job. Creating a new page would create a duplicate.

**Decision: Use Notion block API to write content sections, not properties**
The assets (cover letter, CV suggestions) are long-form text. Notion page properties have size limits. Appending blocks to the page body allows rich formatting (headings, bulleted lists, paragraphs) without limit issues.

**Decision: Log ALL new_jobs to SEEN_JOBS_DB, not just top 10**
The purpose of SEEN_JOBS_DB is to prevent reprocessing. If a job scored below top 10 today, it should not be re-scraped tomorrow. All new jobs (even score 0) must be logged.

**Decision: Send Gmail via n8n Gmail node, not SMTP**
n8n has a native Gmail OAuth2 node. Using it avoids configuring an SMTP relay and works with Google's auth requirements. The user must connect their Gmail account in n8n credentials.

## Risks / Trade-offs

- **Risk: Notion block API has a limit of 100 blocks per append request** → Mitigation: CV suggestions (≤4 items), cover letter (~15 blocks), outreach (3 blocks) total well under 100.
- **Risk: Gmail OAuth2 token expires** → Mitigation: n8n auto-refreshes OAuth2 tokens. If it fails, the workflow continues and logs the email failure in the error array.
- **Risk: Seen-jobs log batch write to Notion is slow for large new_jobs sets** → Mitigation: Notion API allows sequential page creates; for 150 jobs this takes ~30 s — acceptable for a background pipeline.
