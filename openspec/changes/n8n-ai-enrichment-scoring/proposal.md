## Why

Raw job listings have no quality signal. This change uses Google Gemini (free tier) to tag each job with WFH mode and Dutch language requirement, then scores every new job against the candidate's CV. All scored jobs are written to the Notion DIGEST_DB, and the top 10 by score are selected for the expensive Claude generation stage. Using Gemini for bulk scoring keeps costs near zero while ensuring only the strongest matches get the full Claude treatment.

## What Changes

- Add a Split In Batches node (batch size 10) to loop through `new_jobs`
- Add an HTTP Request node calling Gemini `gemini-2.0-flash` with the enrichment prompt (returns `dutch_requirement` + `work_mode`)
- Add an HTTP Request node calling Gemini with the CV scoring prompt (returns `score`, `match_reasons`, `gap_reasons`)
- Add an HTTP Request node creating one Notion DIGEST_DB page per job (all new jobs, not just top 10)
- Add a Code node that sorts by score DESC and slices top 10

## Capabilities

### New Capabilities

- `gemini-enrichment`: Gemini API call returning `dutch_requirement` and `work_mode` per job
- `gemini-cv-scoring`: Gemini API call returning `score`, `match_reasons`, `gap_reasons` per job
- `notion-digest-write-all`: Write every new scored job to DIGEST_DB with `generated_assets: false`
- `top10-selector`: Code node sorting by score DESC and selecting first 10

### Modified Capabilities

_(none)_

## Impact

- Depends on `new_jobs[]` from proposal 3
- Requires `GEMINI_KEY` and `NOTION_TOKEN` credentials, `CV_TEXT` workflow variable
- Outputs `top10[]` consumed by proposals 5 and 6
- Cost: ~1 Gemini request per job per stage (stays within free quota for typical runs of ≤ 150 new jobs)
