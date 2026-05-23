## ADDED Requirements

### Requirement: URL normalisation produces stable url_clean field
A Code node SHALL add a `url_clean` field to every job object by: (1) splitting the URL on `?` and taking the first part, (2) lowercasing the result, (3) trimming whitespace, (4) removing any trailing `/`.

#### Scenario: URL with UTM parameters normalised
- **WHEN** a job URL is `https://example.com/job/123?utm_source=linkedin&utm_campaign=x`
- **THEN** `url_clean` SHALL be `"https://example.com/job/123"`

#### Scenario: URL with trailing slash normalised
- **WHEN** a job URL is `https://example.com/job/123/`
- **THEN** `url_clean` SHALL be `"https://example.com/job/123"`
