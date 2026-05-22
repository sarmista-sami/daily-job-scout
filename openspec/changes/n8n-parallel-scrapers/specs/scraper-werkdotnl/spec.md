## ADDED Requirements

### Requirement: Werk.nl scraper uses HTTP GET with HTML Extract
The Werk.nl scraper SHALL issue an HTTP GET to `https://www.werk.nl/werk_nl/zoeken` with `query` and `resultaten=50` query parameters, then use an n8n HTML Extract node to pull job fields from the page.

#### Scenario: Werk.nl returns job listings
- **WHEN** the HTTP GET returns a valid HTML page with job results
- **THEN** the HTML Extract node SHALL extract title, company, location, URL, and date posted fields and normalise each to Raw Job Schema with `source: "werkdotNL"`

#### Scenario: Werk.nl page returns no results
- **WHEN** the HTTP GET returns a page with zero listings
- **THEN** the branch SHALL output an empty array and continue
