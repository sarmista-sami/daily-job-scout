## ADDED Requirements

### Requirement: Workflow-level static variables defined once
The workflow SHALL expose the following static variables, set once manually by the user and readable by all nodes via `$vars.<name>` or n8n workflow variable syntax:

| Variable | Type | Description |
|---|---|---|
| `JOB_TITLE` | string | Target job title / keywords, e.g. "UX Designer" |
| `CV_TEXT` | string | Full plain-text CV of the candidate |
| `RECIPIENT_EMAIL` | string | Email address to receive daily digest |
| `APIFY_TOKEN` | credential | Apify API token |
| `GEMINI_KEY` | credential | Google Gemini API key (used for enrichment, scoring, and generation) |
| `HUNTER_KEY` | credential | Hunter.io API key |
| `NOTION_TOKEN` | credential | Notion integration token |
| `SEEN_JOBS_DB_ID` | string | Notion database ID for seen-jobs log |
| `DIGEST_DB_ID` | string | Notion database ID for daily digest |

#### Scenario: Variables accessible by downstream nodes
- **WHEN** any downstream node references `$vars.JOB_TITLE`
- **THEN** it receives the string value set in the workflow variables panel

#### Scenario: Credentials stored as n8n credential entries
- **WHEN** a node requires an API token (Apify, Gemini, Anthropic, Hunter, Notion)
- **THEN** it SHALL reference the corresponding n8n credential entry by name, not inline the token in node parameters
