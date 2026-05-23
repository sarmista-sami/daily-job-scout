## ADDED Requirements

### Requirement: Single Gemini API call per job returns all 3 application assets
For each top-10 job, one HTTP POST SHALL be sent to `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key={{GEMINI_KEY}}` with the generation prompt. The response SHALL be parsed and `cv_suggestions`, `cover_letter`, `outreach_message` SHALL be added to the job object.

#### Scenario: Gemini returns valid JSON with all 3 assets
- **WHEN** the Gemini API response contains valid JSON with `cv_suggestions`, `cover_letter`, `outreach_message`
- **THEN** all three fields SHALL be parsed and attached to the job object

#### Scenario: cv_suggestions contains at most 4 items
- **WHEN** Gemini returns `cv_suggestions`
- **THEN** the array SHALL contain between 1 and 4 items, each with `section`, `original`, `suggested`, `reason`

#### Scenario: cover_letter has no placeholder text
- **WHEN** Gemini returns `cover_letter`
- **THEN** it SHALL NOT contain `[Your Name]`, `[Date]`, `[Company]`, or any bracketed placeholder

#### Scenario: Generation fails or returns unparseable response
- **WHEN** the Gemini API returns an error or the response cannot be parsed as the expected JSON
- **THEN** `generation_failed` SHALL be set to `true` on the job object, and `cv_suggestions`, `cover_letter`, `outreach_message` SHALL be set to null

### Requirement: Gemini model configurable via workflow variable
The model used for generation SHALL be controlled by a workflow variable `GEMINI_GENERATION_MODEL` (default: `gemini-2.0-flash`). Setting this to `gemini-1.5-pro` SHALL switch to the higher-quality model.

#### Scenario: Model variable set to gemini-1.5-pro
- **WHEN** `GEMINI_GENERATION_MODEL` is `"gemini-1.5-pro"`
- **THEN** the HTTP Request URL model segment SHALL be `"gemini-1.5-pro"`
