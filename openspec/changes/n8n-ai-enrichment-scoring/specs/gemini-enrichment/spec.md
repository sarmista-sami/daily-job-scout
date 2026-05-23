## ADDED Requirements

### Requirement: Gemini enrichment adds dutch_requirement and work_mode to each job
For each job in `new_jobs`, an HTTP Request node SHALL POST to the Gemini `gemini-2.0-flash` endpoint with the enrichment prompt (injecting the job `description`). The response SHALL be parsed to extract `dutch_requirement` and `work_mode` and add them to the job object.

#### Scenario: Enrichment call returns valid JSON
- **WHEN** Gemini returns a response containing `dutch_requirement` and `work_mode` fields
- **THEN** both fields SHALL be added to the job object with their parsed values

#### Scenario: dutch_requirement values
- **WHEN** the job description says Dutch is mandatory
- **THEN** `dutch_requirement` SHALL be `"required"`
- **WHEN** the job description says Dutch is preferred
- **THEN** `dutch_requirement` SHALL be `"plus"`
- **WHEN** the job description makes no mention of Dutch
- **THEN** `dutch_requirement` SHALL be `"none"`

#### Scenario: Enrichment call fails
- **WHEN** the Gemini API returns an error
- **THEN** `dutch_requirement` SHALL default to `"none"` and `work_mode` to `"onsite"`, and the job SHALL continue processing
