## ADDED Requirements

### Requirement: Top 10 jobs selected by score DESC, date_posted DESC as tiebreaker
After all jobs are scored and written to Notion, a Code node SHALL sort the `new_jobs` array by `score` descending, using `date_posted` descending as a tiebreaker, and return the first 10 items as `top10[]`.

#### Scenario: More than 10 new jobs
- **WHEN** `new_jobs[]` contains more than 10 items
- **THEN** `top10[]` SHALL contain exactly the 10 items with the highest scores

#### Scenario: Fewer than 10 new jobs
- **WHEN** `new_jobs[]` contains fewer than 10 items
- **THEN** `top10[]` SHALL contain all items (no padding or error)

#### Scenario: Score tie broken by date
- **WHEN** two jobs have identical scores
- **THEN** the more recently posted job SHALL rank higher in `top10[]`
