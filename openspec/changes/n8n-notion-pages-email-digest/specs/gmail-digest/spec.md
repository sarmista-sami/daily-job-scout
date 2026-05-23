## ADDED Requirements

### Requirement: Gmail digest email sent with ranked top-10 table
A Gmail node SHALL send an HTML email to `RECIPIENT_EMAIL` with subject `"🔍 Job digest {{TODAY_DATE}} — {{new_jobs.length}} new roles, top score {{top_score}}"` containing an HTML table of the top-10 jobs ranked by score, each row showing rank, title, company, score, dutch_requirement, work_mode, hiring manager email (or "—"), and links to the job URL and Notion page.

#### Scenario: Email sent successfully
- **WHEN** the Gmail node executes with valid credentials and a non-empty top10 array
- **THEN** the email SHALL be delivered to `RECIPIENT_EMAIL` with all top-10 rows in the table

#### Scenario: Email body includes error footer when workflow errors occurred
- **WHEN** any node recorded errors in the workflow-level error array
- **THEN** the email body SHALL include an "Errors" section at the bottom listing each failed node and error message

#### Scenario: Email sent even when some generation failed
- **WHEN** one or more jobs have `generation_failed: true`
- **THEN** those rows SHALL still appear in the table with a "⚠️ Gen failed" indicator in the table

### Requirement: Remaining new jobs mentioned in email body
The email SHALL include a paragraph stating "All other new roles ({{remaining_count}}) are in Notion → Digest database, filtered by today's date."

#### Scenario: Email includes remaining count
- **WHEN** new_jobs.length > 10
- **THEN** the email SHALL reference `remaining_count = new_jobs.length - 10` in the body
