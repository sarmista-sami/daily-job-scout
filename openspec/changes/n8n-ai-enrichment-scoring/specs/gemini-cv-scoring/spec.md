## ADDED Requirements

### Requirement: Gemini CV scoring adds score, match_reasons, and gap_reasons to each job
For each job, an HTTP Request node SHALL POST to the Gemini `gemini-2.0-flash` endpoint with the scoring prompt (injecting `CV_TEXT`, `title`, `company`, and `description`). The response SHALL be parsed and `score`, `match_reasons`, `gap_reasons` added to the job object.

#### Scenario: Scoring returns valid JSON
- **WHEN** Gemini returns `score`, `match_reasons`, and `gap_reasons`
- **THEN** all three fields SHALL be added to the job object

#### Scenario: Score values
- **WHEN** the CV strongly matches the job
- **THEN** `score` SHALL be in the range 80–100
- **WHEN** the CV partially matches the job
- **THEN** `score` SHALL be in the range 40–79
- **WHEN** the CV is a poor match
- **THEN** `score` SHALL be in the range 0–39

#### Scenario: Scoring call fails
- **WHEN** the Gemini API returns an error or unparseable response
- **THEN** `score` SHALL be set to 0, `match_reasons` to `[]`, `gap_reasons` to `["Scoring failed"]`, and the job SHALL continue
