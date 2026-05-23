## Context

For each of the 10 selected jobs, one Gemini API call returns all three assets (cv_suggestions, cover_letter, outreach_message) as a single JSON object. This minimises API calls and keeps the prompt context coherent. The prompt includes the full CV, job description (capped at 4 000 chars), match/gap analysis from Stage 4, and hiring manager name from Stage 5.

## Goals / Non-Goals

**Goals:**
- One Gemini API call per job returning structured JSON with all 3 asset types
- Graceful failure flag (`generation_failed: true`) if Gemini returns an error or unparseable response
- Model configurable via workflow variable (default: `gemini-2.0-flash`)

**Non-Goals:**
- Multi-turn refinement of assets (single-shot generation)
- Automatic job application submission

## Decisions

**Decision: Single combined prompt returning all 3 assets in one JSON object**
Separate calls for cv_suggestions, cover_letter, and outreach_message would triple API calls and fragment the context (Gemini can write a better cover letter if it also sees what CV changes it's suggesting). One call with a structured JSON schema response is cheaper and more coherent.

**Decision: Use `gemini-2.0-flash` as default, expose model as workflow variable**
`gemini-2.0-flash` covers the free tier and produces good cover letter quality. Exposing the model as a variable lets the user switch to `gemini-1.5-pro` for higher quality if needed. Default to free.

**Decision: Cap description at 4 000 chars before sending**
A 10 000 char job description with full CV (~2 000 chars) plus prompt overhead would push toward the 8 000 token limit for economic operation. 4 000 chars covers all meaningful content.

**Decision: Flag generation failures rather than retry**
Gemini is highly reliable. On the rare failure, flagging the job (so it gets a "⚠️ Generation failed" tag in Notion) is better than retrying and potentially doubling cost. The user can manually trigger generation for that job if needed.

## Risks / Trade-offs

- **Risk: JSON parsing fails if Gemini wraps response in markdown code fences** → Mitigation: prompt explicitly says "Return ONLY the JSON object" and uses a Code node to strip fences before parsing.
- **Risk: Generated assets contain placeholder text** → Mitigation: prompt rules explicitly forbid `[Your Name]`, `[Date]`, bracket placeholders. Occasional hallucinations acceptable — human reviews before sending.
