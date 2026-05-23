## ADDED Requirements

### Requirement: Hunter.io domain search returns HR/recruiting contact for each top-10 job
For each top-10 job, an HTTP GET SHALL be sent to `https://api.hunter.io/v2/domain-search` with `domain=company_domain`, `limit=10`, and the `HUNTER_KEY`. The response SHALL be filtered to contacts whose `department` contains "human resources", "recruiting", or "talent", OR whose `position` contains "recruiter", "talent", "HR", or "hiring". The first matching contact SHALL be extracted.

#### Scenario: Hunter returns matching HR contact
- **WHEN** Hunter returns at least one contact matching the HR/recruiting filter
- **THEN** `hiring_manager.name`, `hiring_manager.email`, `hiring_manager.job_title`, and `hiring_manager.linkedin_url` SHALL be populated from the first match

#### Scenario: Hunter returns no matching contacts
- **WHEN** Hunter returns no contacts or none match the HR filter
- **THEN** `hiring_manager` SHALL be set to `null` and processing SHALL continue

#### Scenario: Hunter API call fails
- **WHEN** the Hunter API returns an error (rate limit, auth failure, network)
- **THEN** `hiring_manager` SHALL be set to `null` (error-handling policy applies), processing SHALL continue
