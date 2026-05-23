## Why

All the generated application assets need to be surfaced in a way the candidate can act on each morning. This final stage writes full rich Notion pages for each top-10 job (all assets, hiring manager info, match analysis), logs every new job URL to the seen-jobs database to prevent reprocessing, and sends an HTML email digest summarising the day's results.

## What Changes

- For each top-10 job: create or update its Notion DIGEST_DB page with 7 structured content sections (match details, hiring manager, CV suggestions, cover letter, outreach message, match reasons, gaps) and set `generated_assets = true`
- For every job in `new_jobs` (not just top 10): create a page in Notion SEEN_JOBS_DB with `url_clean`, `date_seen`, `title`, `company`
- Send an HTML email via Gmail with a ranked table of top-10 matches (score, Dutch req, work mode, hiring manager email, Notion link) plus a footer for remaining new jobs and any workflow errors

## Capabilities

### New Capabilities

- `notion-full-page-write`: Create/update Notion page per top-10 job with all 7 content sections
- `seen-jobs-log`: Batch-create SEEN_JOBS_DB pages for all new_jobs (prevents reprocessing in future runs)
- `gmail-digest`: Gmail node sending HTML email with ranked summary table and error footer

### Modified Capabilities

- `notion-digest-write-all`: Update `generated_assets = true` on DIGEST_DB pages for top-10 jobs after full page is written

## Impact

- Depends on `top10[]` with all assets from proposals 4, 5, 6
- Depends on `new_jobs[]` from proposal 3 for seen-jobs logging
- Requires Gmail credential configured in n8n and `RECIPIENT_EMAIL` workflow variable
- Notion write failures retry ×2; persistent failures logged in email footer
- This stage completes the end-to-end pipeline — after applying this proposal the workflow is fully functional
