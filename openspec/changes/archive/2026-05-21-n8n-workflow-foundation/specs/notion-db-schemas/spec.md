## ADDED Requirements

### Requirement: SEEN_JOBS_DB Notion database schema
The Notion database `SEEN_JOBS_DB` SHALL exist with the following properties:

| Property | Type | Notes |
|---|---|---|
| `url_clean` | title | Normalised job URL — primary key |
| `date_seen` | date | Date first seen |
| `title` | rich_text | Job title |
| `company` | rich_text | Company name |

#### Scenario: Seen job logged successfully
- **WHEN** a new job URL is processed for the first time
- **THEN** a page SHALL be created in SEEN_JOBS_DB with `url_clean`, `date_seen`, `title`, and `company` populated

#### Scenario: Duplicate URL not re-logged
- **WHEN** a job URL is already present in SEEN_JOBS_DB
- **THEN** no duplicate page SHALL be created

### Requirement: DIGEST_DB Notion database schema
The Notion database `DIGEST_DB` SHALL exist with the following properties:

| Property | Type | Notes |
|---|---|---|
| `Name` | title | `"{title} @ {company}"` |
| `url` | url | Job URL |
| `company` | rich_text | |
| `score` | number | 0–100 |
| `dutch_requirement` | select | required / plus / none |
| `work_mode` | select | remote / hybrid / onsite |
| `date_posted` | date | |
| `date_added` | date | Today |
| `source` | select | linkedin / werkdotNL / indeedNL / nationalevacaturebank / company_direct |
| `generated_assets` | checkbox | True if cover letter + CV edits created |
| `notion_page_url` | url | Self-reference, set after creation |

#### Scenario: All new jobs written to DIGEST_DB
- **WHEN** a new (unseen) job is scored
- **THEN** a page SHALL be created in DIGEST_DB with all properties populated, `generated_assets` defaulting to false

#### Scenario: Top-10 jobs marked with generated_assets true
- **WHEN** Claude generation for a top-10 job succeeds
- **THEN** the corresponding DIGEST_DB page's `generated_assets` property SHALL be set to true
