## ADDED Requirements

### Requirement: All new_jobs logged to SEEN_JOBS_DB at end of run
For every item in `new_jobs[]` (not just top 10), an HTTP Request SHALL create a page in SEEN_JOBS_DB with `url_clean` (title), `date_seen` (today), `title`, and `company`.

#### Scenario: All new jobs logged regardless of score
- **WHEN** the run completes with N new jobs (any score)
- **THEN** N pages SHALL be created in SEEN_JOBS_DB, one per job

#### Scenario: SEEN_JOBS_DB log prevents re-processing the next day
- **WHEN** a job is logged in SEEN_JOBS_DB on Day 1
- **THEN** on Day 2 the seen-job filter in Stage 3 SHALL exclude that job from `new_jobs[]`
