## 1. Gemini API Request

- [ ] 1.1 Add workflow variable `GEMINI_GENERATION_MODEL` (default: `"gemini-2.0-flash"`)
- [ ] 1.2 For each job in `top10[]`, add HTTP Request node: POST to `https://generativelanguage.googleapis.com/v1beta/models/{{ $('Set Variables').first().json.GEMINI_GENERATION_MODEL }}:generateContent?key={{ $('Set Variables').first().json.GEMINI_KEY }}`
- [ ] 1.3 Set body: `{ "contents": [{ "parts": [{ "text": "{{GENERATION_PROMPT}}" }] }] }`
- [ ] 1.4 Build the generation prompt by injecting: `CV_TEXT`, `title`, `company`, `location`, `work_mode`, `dutch_requirement`, `score`, `match_reasons`, `gap_reasons`, `description` (truncated to 4 000 chars), `hiring_manager.name` (if available)
- [ ] 1.5 Apply error-handling policy to HTTP Request node

## 2. Response Parsing

- [ ] 2.1 Add Code node to extract `candidates[0].content.parts[0].text` from the Gemini API response
- [ ] 2.2 Strip markdown code fences (```json ... ```) if present before JSON.parse
- [ ] 2.3 Parse the JSON and attach `cv_suggestions`, `cover_letter`, `outreach_message` to the job object
- [ ] 2.4 On any error: set `generation_failed = true` and set all three asset fields to `null`

## 3. Verify & Export

- [ ] 3.1 Test with one real job object and verify all 3 assets are returned and parseable
- [ ] 3.2 Test failure path: send a malformed prompt and verify `generation_failed = true` is set
- [ ] 3.3 Verify cover letter has no `[placeholder]` text
- [ ] 3.4 Export updated workflow JSON to `n8n-job-pipeline.json`
