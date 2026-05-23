## ADDED Requirements

### Requirement: Google Boolean search returns LinkedIn recruiter profile URLs
For each top-10 job, an HTTP GET SHALL be sent to Google search with the query `site:linkedin.com/in+"{{company}}"+ ("recruiter" OR "talent acquisition" OR "HR manager")+"Netherlands"`. The response HTML SHALL be parsed to extract up to 3 href values containing `linkedin.com/in/`. These SHALL be stored as `hiring_manager_linkedin_url[]` on the job object.

#### Scenario: Google returns LinkedIn profile URLs
- **WHEN** the Google search HTML contains links to LinkedIn profiles matching the pattern
- **THEN** up to 3 href values SHALL be extracted and stored in `hiring_manager_linkedin_url[]`

#### Scenario: Google search returns no matching LinkedIn URLs
- **WHEN** the HTML contains no `linkedin.com/in/` hrefs
- **THEN** `hiring_manager_linkedin_url` SHALL be set to `[]`

#### Scenario: Google search is rate-limited
- **WHEN** Google returns a 429 or CAPTCHA response
- **THEN** `hiring_manager_linkedin_url` SHALL be set to `[]` and processing SHALL continue

### Requirement: LinkedIn profile URLs are stored for display only, not scraped
The pipeline SHALL NOT follow or scrape the LinkedIn profile URLs. They are stored as-is for the candidate to click in the Notion page.

#### Scenario: LinkedIn URLs stored without scraping
- **WHEN** `hiring_manager_linkedin_url[]` is populated
- **THEN** no additional HTTP request SHALL be made to those URLs
