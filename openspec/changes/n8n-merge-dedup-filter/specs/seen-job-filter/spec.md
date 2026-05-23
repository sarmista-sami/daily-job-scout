## ADDED Requirements

### Requirement: Cross-run filter removes previously seen jobs using Notion SEEN_JOBS_DB
An HTTP Request node SHALL query the Notion SEEN_JOBS_DB database to fetch all existing `url_clean` values (paginating through all results using `next_cursor`). A Code node SHALL then filter the current deduplicated array, keeping only items whose `url_clean` is NOT in the seen-jobs Set. The output is the `new_jobs[]` array.

#### Scenario: Job seen in a previous run filtered out
- **WHEN** a job's `url_clean` exists in SEEN_JOBS_DB
- **THEN** that job SHALL be excluded from `new_jobs[]`

#### Scenario: Truly new job passes the filter
- **WHEN** a job's `url_clean` does NOT exist in SEEN_JOBS_DB
- **THEN** that job SHALL be included in `new_jobs[]`

#### Scenario: SEEN_JOBS_DB has more than 100 records (pagination)
- **WHEN** the Notion API returns a `has_more: true` response with a `next_cursor`
- **THEN** the node SHALL issue additional requests using `next_cursor` until all records are fetched

### Requirement: Empty new_jobs triggers clean exit
If `new_jobs[]` is empty after filtering, the workflow SHALL send a brief "No new listings today" email to `RECIPIENT_EMAIL` and stop execution without running any downstream stages.

#### Scenario: No new jobs found
- **WHEN** `new_jobs[]` has length 0 after seen-job filtering
- **THEN** a notification email SHALL be sent and the workflow SHALL terminate
