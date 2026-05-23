## ADDED Requirements

### Requirement: Full Notion page created for each top-10 job with 7 content sections
For each top-10 job, an HTTP Request SHALL update the existing DIGEST_DB page (identified by Notion page ID from Stage 4) by appending block children in this order: Match Details (heading + bulleted list), Hiring Manager (heading + bulleted list), CV Suggestions (heading + bulleted list), Cover Letter (heading + paragraphs), Outreach Message (heading + paragraph), Why You Match (heading + bulleted list), Gaps to Address (heading + bulleted list).

#### Scenario: Full page written successfully
- **WHEN** Claude generation succeeded for a job
- **THEN** the Notion page SHALL contain all 7 sections with the correct content and `generated_assets` SHALL be set to `true`

#### Scenario: Generation failed — partial page written
- **WHEN** `generation_failed: true` is set on a job
- **THEN** the Notion page SHALL contain sections 1 (Match Details) and 2 (Hiring Manager) only, and a warning block SHALL be appended: "⚠️ Claude generation failed for this job. Assets not available."

#### Scenario: Notion block write fails
- **WHEN** the Notion API returns an error for a page write
- **THEN** the node SHALL retry twice (error-handling policy) then log the failure and continue
