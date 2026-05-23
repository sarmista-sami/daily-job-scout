## Context

For each of the 10 selected jobs, two lookups run in parallel per job: Hunter.io domain search (returns structured email + name) and a Google Boolean search (returns LinkedIn profile URLs to display in the digest). Both are best-effort — failure returns null/empty and the pipeline continues.

## Goals / Non-Goals

**Goals:**
- Populate `hiring_manager.name`, `hiring_manager.email`, `hiring_manager.job_title` from Hunter when available
- Populate `hiring_manager_linkedin_url[]` from Google search (for display only — profiles not scraped)
- Graceful null when neither source returns results

**Non-Goals:**
- Scraping LinkedIn profiles (legal and technical risk — URLs only)
- Email verification beyond what Hunter provides

## Decisions

**Decision: Filter Hunter results to HR/recruiting contacts, take the first**
Hunter returns all contacts at a domain. Filtering by department/title for "human resources", "recruiting", "talent", "recruiter", "HR" gives the most relevant contact. Taking the first is a reasonable heuristic.

**Decision: Google Boolean search for LinkedIn (not LinkedIn API)**
LinkedIn's API doesn't support unauthenticated recruiter search. Google search with `site:linkedin.com/in` is reliable for finding public profiles. Rate limiting is managed by the error-handling policy.

**Decision: Run Hunter and Google searches in parallel per job**
Both are independent HTTP calls. Parallel execution halves the per-job latency. n8n supports this with a branch node.

## Risks / Trade-offs

- **Risk: Hunter free tier limit (25 searches/month)** → Mitigation: 10 jobs/day × 22 workdays = 220 searches/month — exceeds free tier. User may need to upgrade Hunter or reduce to top-5 jobs for lookup.
- **Risk: Google search returns irrelevant LinkedIn profiles** → Mitigation: Results are displayed for human review in the Notion page, not used programmatically.
