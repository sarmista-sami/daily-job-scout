## Context

n8n is running locally at http://localhost:5678/. The workflow will be built as a JSON file importable into n8n. This first change establishes the skeleton: trigger, credential references, workflow variables, and Notion DB schemas. No scraping or AI logic is included here.

The two Notion databases must be created manually in the Notion UI before any downstream stage can write to them. Their IDs are pasted into the workflow variables.

## Goals / Non-Goals

**Goals:**
- Produce an importable `n8n-job-pipeline.json` with the Schedule Trigger node wired up
- Define all credential names so downstream proposals can reference them by name
- Document the exact Notion property types for both databases
- Establish the error-handling policy as a reusable node configuration

**Non-Goals:**
- Implement any scraping, enrichment, or AI logic
- Automatically create Notion databases (manual step)
- Provide a UI for updating `CV_TEXT` or `JOB_TITLE`

## Decisions

**Decision: Store CV_TEXT as workflow variable, not external fetch**
Rationale: The CV rarely changes. Fetching from an external source (Google Docs, Notion) each run adds latency and a failure point. A static variable is updated manually in the n8n UI when the CV changes — simple and reliable.
Alternative considered: Store in Notion and fetch at run start. Rejected: one more API dependency before any scraping runs.

**Decision: Use n8n built-in credentials for all API tokens**
Rationale: n8n encrypts credentials at rest and lets nodes reference them by name. Embedding tokens as plain strings in node parameters is a security risk and breaks when tokens rotate.

**Decision: Apply error policy at the node level (not a global try/catch)**
Rationale: n8n does not have a global error handler that allows per-node continuation. Each HTTP Request node must be individually configured. This is verbose but correct — it allows partial workflow success when one scraper fails.

**Decision: Timezone = Europe/Amsterdam on the Schedule Trigger**
Rationale: n8n Schedule Trigger supports IANA timezone strings. Setting `Europe/Amsterdam` handles CEST/CET transitions automatically without manual cron adjustment.

## Risks / Trade-offs

- **Risk: Notion database IDs change if databases are recreated** → Mitigation: Document the IDs in AGENTS.md once set; treat them as stable config.
- **Risk: CV_TEXT too long for some AI nodes** → Mitigation: Downstream stages (4, 7) truncate description to 4 000 chars; CV_TEXT is sent as-is but is typically < 2 000 tokens.
- **Risk: Error policy set to "continue" may hide systemic failures** → Mitigation: Stage 9 email digest footer always reports the workflow-level error array.
