## ADDED Requirements

### Requirement: All scrapers normalise output to Raw Job Schema
Every scraper branch SHALL produce an array of objects conforming to the Raw Job Schema before connecting to the Merge node.

```json
{
  "url": "string (canonical job posting URL — used as unique ID)",
  "title": "string",
  "company": "string",
  "company_domain": "string (e.g. adyen.com — infer if not present)",
  "location": "string (city or 'Remote')",
  "date_posted": "ISO 8601 date string",
  "description": "string (full text, max 4000 chars — truncate if longer)",
  "source": "string (linkedin | werkdotNL | indeedNL | nationalevacaturebank | company_direct)"
}
```

#### Scenario: Scraper output matches schema
- **WHEN** a scraper branch completes execution
- **THEN** each item in its output array SHALL have all 8 fields of the Raw Job Schema populated (empty string if unavailable, NOT null or missing)

#### Scenario: Description truncated at 4000 chars
- **WHEN** a job description exceeds 4 000 characters
- **THEN** the scraper SHALL truncate it to exactly 4 000 characters before emitting the item
