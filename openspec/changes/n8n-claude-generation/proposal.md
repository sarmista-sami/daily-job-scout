## Why

The top 10 matched jobs need ready-to-send application assets: CV edits tailored to the specific role, a cover letter that references the company and job description, and a concise LinkedIn/email outreach message. This change calls the Google Gemini API once per job (single call returns all three assets as JSON) to generate these materials, using `gemini-2.0-flash` which is free-tier eligible.

## What Changes

- For each of the 10 selected jobs, make one HTTP POST to `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key={{GEMINI_KEY}}`
- Model: `gemini-2.0-flash` (configurable to `gemini-1.5-pro` via workflow variable for higher quality)
- Single prompt returns structured JSON: `{ cv_suggestions[], cover_letter, outreach_message }`
- Parse response and attach all three fields to the job object
- On generation failure: set a `generation_failed: true` flag on the job and continue

## Capabilities

### New Capabilities

- `gemini-asset-generation`: Single Gemini API call per job returning cv_suggestions, cover_letter, and outreach_message as structured JSON
- `generation-failure-flag`: On Gemini API failure, flag the job with `generation_failed: true` rather than halting

### Modified Capabilities

_(none)_

## Impact

- Depends on `top10[]` enriched with `hiring_manager` from proposals 4 and 5
- Requires `GEMINI_KEY` credential and `CV_TEXT` workflow variable (no Anthropic key needed)
- Cost: free under Gemini free tier (up to 1 500 requests/day on `gemini-2.0-flash`)
- Description capped at 4 000 chars before sending to Gemini to control token cost
