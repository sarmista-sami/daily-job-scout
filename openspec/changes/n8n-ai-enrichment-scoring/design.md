## Context

`new_jobs[]` may contain 10–150 items per run. Both Gemini calls (enrichment + scoring) must run per-job. Batching in groups of 10 avoids Gemini rate limits (free tier: 15 RPM). A single Gemini call returns both `dutch_requirement` and `work_mode` to halve API calls.

## Goals / Non-Goals

**Goals:**
- Every new job gets `dutch_requirement`, `work_mode`, `score`, `match_reasons`, `gap_reasons`
- Every new job written to Notion DIGEST_DB before top-10 selection
- Top 10 jobs selected by score DESC, date_posted DESC as tiebreaker

**Non-Goals:**
- Cover letters or CV edits (Stage 7)
- Hiring manager lookup (Stage 6)

## Decisions

**Decision: Combine WFH tag and Dutch tag into a single Gemini call**
Separate calls double the quota usage with no benefit. Both tags can be derived from the description in one pass. The combined prompt returns a single JSON object with both fields.

**Decision: Use `gemini-2.0-flash` (not Pro) for bulk scoring**
Flash is free up to 1 500 RPM on the free tier. At 10 jobs per batch it comfortably fits. Pro offers higher quality but costs money and isn't needed for classification/scoring.

**Decision: Write ALL new jobs to Notion DIGEST_DB before selecting top 10**
The user needs a full view of all new roles in Notion (to manually browse and filter by date). Writing only top 10 would hide the long tail. The write happens after scoring so the score property is always populated.

**Decision: On Gemini scoring failure, set score = 0 and continue**
A failed score means the job gets excluded from top 10 but still appears in the Notion digest. This is preferable to failing the run or silently losing jobs.

## Risks / Trade-offs

- **Risk: Description truncated to 4 000 chars loses important context** → Mitigation: 4 000 chars covers ~600 words — sufficient for most job descriptions. Rare edge cases acceptable.
- **Risk: Gemini free tier rate limit (15 RPM) hit with large job sets** → Mitigation: Split In Batches node with a Wait node after each batch (4 s delay for 15 RPM headroom).
