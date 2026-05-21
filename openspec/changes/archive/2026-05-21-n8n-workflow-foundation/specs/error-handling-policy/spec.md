## ADDED Requirements

### Requirement: Global HTTP error policy applied to all HTTP Request nodes
Every HTTP Request node in the workflow SHALL be configured with:
- **On error**: Continue (do not fail entire workflow)
- **Retry on fail**: true
- **Max retries**: 2
- **Wait between retries**: 5 000 ms

#### Scenario: Single HTTP Request node fails transiently
- **WHEN** an HTTP Request node receives a 5xx response or network timeout
- **THEN** the node SHALL retry up to 2 times with 5 s delay before continuing

#### Scenario: HTTP Request node fails after all retries
- **WHEN** an HTTP Request node exhausts all retries
- **THEN** workflow execution SHALL continue to the next node (not halt), and the failure SHALL be recorded in the workflow-level error array for inclusion in the email digest footer

#### Scenario: Scraper node failure does not block other scrapers
- **WHEN** one scraper branch fails completely
- **THEN** all other scraper branches SHALL continue executing independently
