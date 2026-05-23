## Why

Knowing who to address a cover letter to and having a direct recruiter email significantly improves application success rates. This change adds hiring manager lookup for each of the 10 selected jobs using Hunter.io (email lookup by company domain) and a Google Boolean search fallback to find LinkedIn profiles of recruiters at the company.

## What Changes

- For each top-10 job, run two sub-steps in parallel:
  - HTTP GET to Hunter.io domain-search API filtered to HR/recruiting contacts
  - HTTP GET to Google search for LinkedIn recruiter profiles (scrape href only, not the profiles themselves)
- Combine Hunter result + LinkedIn URLs into a `hiring_manager` object on each job
- If Hunter returns no results, set `hiring_manager` to null and continue (do not fail)

## Capabilities

### New Capabilities

- `hunter-domain-search`: Hunter.io `/v2/domain-search` filtered to HR/talent contacts
- `google-linkedin-search`: Google Boolean search returning first 3 LinkedIn profile URLs for the company's recruiters
- `hiring-manager-merge`: Combine Hunter email + LinkedIn URLs into unified `hiring_manager` object per job

### Modified Capabilities

_(none)_

## Impact

- Depends on `top10[]` from proposal 4
- Requires `HUNTER_KEY` credential to be set
- Hunter free tier: 25 searches/month — sufficient for 10 jobs × weekdays ≈ 50/week (may hit limit; fallback to null gracefully)
- Google search scraping may be rate-limited; failure sets LinkedIn URLs to empty array and continues
