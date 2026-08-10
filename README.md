# Daily Job Scout

**Daily Job Scout** is an automated, self-hosted **n8n** pipeline that runs every weekday morning, scrapes job
listings from multiple Dutch and international sources, deduplicates them, scores each
against a stored CV with an LLM, generates application assets for the best matches, and
delivers a daily digest to Notion and email.

Targeted at a **Netherlands-based** job search, but the target role, CV, location, and
sources are all configurable inputs. Spec-driven with
[OpenSpec](https://github.com/Fission-AI/OpenSpec) and tracked with
[beads](https://github.com/gastownhall/beads).

> **Status:** Work in progress. Foundation + scraper stages are built into the workflow
> JSON; the AI, hiring-manager, generation, and delivery stages are specified but not yet
> implemented. See [Current State](#current-state).

---

## What it does

```
[1] Cron trigger (weekdays 07:00 Europe/Amsterdam)
        ↓
[2] Parallel scrape — LinkedIn (Apify), Werk.nl, Indeed NL (Apify),
    Nationalevacaturebank, company career pages
        ↓
[3] Merge + deduplicate (URL-normalised) + cross-run "seen job" filter (Notion)
        ↓
[4] Enrich — Dutch-language requirement + work-mode tags (Gemini)
        ↓
[5] Score every new role against the CV (Gemini) → all roles written to Notion digest
        ↓
[6] Select top 10 by score
        ↓
[7] Per-role generation — CV suggestions + cover letter + outreach message (LLM)
        ↓
[8] Hiring-manager lookup — Hunter.io + Google Boolean LinkedIn search
        ↓
[9] Write Notion pages (one per top-10 role) + log all seen URLs + email digest
```

Jobs are keyed by canonical URL and never processed twice across runs.

## Stack

| Layer | Tool |
|---|---|
| Orchestration | n8n (self-hosted) |
| Job scraping | Apify actors + n8n HTTP Request / HTML Extract nodes |
| Bulk AI (tagging, scoring) | Google Gemini (`gemini-2.0-flash`, free tier) |
| Generation (cover letters, CV edits, outreach) | LLM — Gemini by default; a Claude variant is specified |
| Hiring-manager lookup | Hunter.io + Google Boolean search |
| Seen-jobs log + output store | Notion API |
| Email digest | Gmail |

Full end-to-end specification: [`n8n_job_pipeline_openspec.md`](n8n_job_pipeline_openspec.md).

---

## Repository layout

| Path | Contents |
|---|---|
| `n8n-job-pipeline.json` | The exported n8n workflow (importable into an n8n instance) |
| `n8n_job_pipeline_openspec.md` | The complete 9-stage build specification |
| `openspec/specs/` | Stable capability specs (trigger, variables, Notion schemas, error policy) |
| `openspec/changes/` | Per-stage change proposals (proposal + design + specs + tasks) |
| `openspec/changes/archive/` | Completed changes |
| `.beads/` | beads issue tracker (issues live in a local Dolt DB; `issues.jsonl` is the export) |
| `AGENTS.md` / `CLAUDE.md` | Instructions for AI coding agents working on this repo |

## How it's built

Each pipeline stage is an OpenSpec **change** (`openspec/changes/<name>/`) with a proposal,
design notes, capability specs, and a task checklist. Changes are proposed before
implementation and applied one at a time. Task and bug tracking live in **beads**
(`bd ready` / `bd list`), not in markdown TODOs.

Apply order:

| # | Change | Covers | State |
|---|---|---|---|
| 1 | `n8n-workflow-foundation` | Cron trigger, variables, Notion DB schemas | ✅ Done (archived) |
| 2 | `n8n-parallel-scrapers` | 5 parallel scraper branches → Raw Job Schema | 🟡 30/31 tasks (in progress) |
| 3 | `n8n-merge-dedup-filter` | Merge, in-run dedup, seen-job filter | ⚪ Proposed |
| 4 | `n8n-ai-enrichment-scoring` | Gemini tagging + scoring, top-10 selection | ⚪ Proposed |
| 5 | `n8n-hiring-manager-lookup` | Hunter.io + Google Boolean search | ⚪ Proposed |
| 6 | `n8n-claude-generation` | Cover letters + CV edits + outreach | ⚪ Proposed |
| 7 | `n8n-notion-pages-email-digest` | Notion pages + seen-jobs log + Gmail digest | ⚪ Proposed |

---

## Current state

**Built**
- Workflow foundation: cron trigger, workflow variables, Notion database schemas.
- Parallel scraper branches (LinkedIn, Werk.nl, Indeed NL, Nationalevacaturebank, company
  pages) normalising to a shared Raw Job Schema — 30 of 31 tasks complete.
- Exported workflow JSON (`n8n-job-pipeline.json`) covering stages 1–3, validated in n8n.

**Not yet implemented**
- Stages 4–9: AI enrichment/scoring, hiring-manager lookup, per-role generation, Notion
  page writing, and the email digest are specified but not built into the workflow.

**Known issues / pending work** (tracked in beads)

| ID | P | Type | Summary |
|---|---|---|---|
| `sam-career-ayb` | P1 | bug | URL-clean strips the query string, collapsing Indeed-style URLs (with `jk=`) to one and over-deduplicating |
| `sam-career-dnd` | P2 | bug | Nationalevacaturebank is a client-rendered SPA — plain HTML extract returns 0 jobs; needs JS rendering |
| `sam-career-t76` | P2 | bug | Werk.nl search URL redirect-loops; selectors need a refresh |
| `sam-career-9l1` | P3 | bug | Most company career pages are SPAs; Split-In-Batches loop stalls on a zero-item iteration |
| `sam-career-3wl` / `-87o` | P2 | task | Finish applying `n8n-parallel-scrapers` (final manual test in the n8n UI) |

Run `bd ready` for actionable items or `bd list` for everything.

---

## Setup

**Prerequisites**
- A running n8n instance (self-hosted).
- API accounts: Apify, Google Gemini, Hunter.io, Notion; a Gmail account for the digest.
- Two Notion databases matching the schemas in `openspec/specs/notion-db-schemas/`.

**Configuration**
1. Import `n8n-job-pipeline.json` into n8n.
2. Provide your CV: copy `cv.example.txt` → `cv.txt` (gitignored) and fill it in, then
   paste that text into the `CV_TEXT` workflow variable.
3. Open the **Set Variables** node and replace every placeholder with your own input:
   - Secrets: `APIFY_TOKEN`, `GEMINI_KEY`, `HUNTER_KEY`, `NOTION_TOKEN`
   - Config: `JOB_TITLE`, `CV_TEXT`, `RECIPIENT_EMAIL`, `SEEN_JOBS_DB_ID`, `DIGEST_DB_ID`
   - (See `n8n_job_pipeline_openspec.md` → *Workflow-level variables* for the full list.)
4. Secrets and personal data are **not** stored in this repo — keep them in n8n's
   credential store or a local, gitignored file.

**Inputs you provide** (nothing personal ships in the repo):

| Input | Where | Committed? |
|---|---|---|
| CV text | `cv.txt` → `CV_TEXT` variable | No — gitignored |
| Target role | `JOB_TITLE` variable | No |
| Digest recipient | `RECIPIENT_EMAIL` variable | No |
| API tokens & DB IDs | n8n credentials / variables | No — gitignored |

> ⚠️ **Secrets & personal data are excluded from version control** via `.gitignore`
> (API tokens, the CV, prompt drafts). The committed workflow ships with placeholders
> only. Never commit real values.

## License

Personal project — no license granted for reuse.
