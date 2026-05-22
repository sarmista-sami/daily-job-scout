## ADDED Requirements

### Requirement: Nationalevacaturebank scraper uses HTTP GET with HTML Extract
The NVB scraper SHALL issue an HTTP GET to `https://www.nationalevacaturebank.nl/vacature/zoeken` with URL-encoded `query` and `location=Nederland` parameters, then use HTML Extract to parse `.vacancy-title`, `.vacancy-company`, `.vacancy-location`, `.vacancy-date`, and href from each listing.

#### Scenario: NVB page contains listings
- **WHEN** the HTTP GET returns a valid HTML page with vacancies
- **THEN** the HTML Extract node SHALL produce items normalised to Raw Job Schema with `source: "nationalevacaturebank"`

#### Scenario: NVB HTML selectors return empty
- **WHEN** no elements match the CSS selectors (page structure changed or no results)
- **THEN** the branch SHALL output an empty array and continue
