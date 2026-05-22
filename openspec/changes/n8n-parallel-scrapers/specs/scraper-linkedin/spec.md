## ADDED Requirements

### Requirement: LinkedIn scraper uses Apify actor via HTTP Request
The LinkedIn scraper SHALL POST a run request to the Apify `curious_coder~linkedin-jobs-scraper` actor with `JOB_TITLE` in the search queries, wait for completion by polling the dataset URL, then fetch and normalise results.

#### Scenario: LinkedIn scraper returns jobs
- **WHEN** the Apify run completes with results
- **THEN** the node SHALL fetch all result items and normalise each to Raw Job Schema with `source: "linkedin"`

#### Scenario: Apify run times out
- **WHEN** the Apify run does not complete within 60 s
- **THEN** the scraper branch SHALL continue with an empty array (error-handling policy applies)

### Requirement: LinkedIn search queries cover Netherlands and remote roles
The Apify run body SHALL include at least 3 search queries: `"{{JOB_TITLE}} Netherlands"`, `"{{JOB_TITLE}} Amsterdam"`, `"{{JOB_TITLE}} remote Netherlands"`. `maxResults` SHALL be 50. `datePosted` SHALL be `"past-week"`.

#### Scenario: Multiple search queries submitted
- **WHEN** the LinkedIn scraper node executes
- **THEN** the Apify actor run body SHALL contain all 3 search query strings
