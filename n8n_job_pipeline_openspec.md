# n8n Job Search Pipeline — OpenSpec Prompt

> Paste this entire document as your prompt to build the n8n workflow JSON.

---

## CONTEXT

Build a fully automated n8n job search pipeline for a job seeker (target location configurable, e.g. **the Netherlands**).
The pipeline runs every morning on a cron schedule, scrapes job listings from multiple sources,
enriches and classifies them with AI, matches them against a stored CV, generates application
assets for the top matches, and delivers a daily digest. It must track all previously seen jobs
and never process the same listing twice.

---

## STACK

| Layer | Tool |
|---|---|
| Orchestration | n8n (self-hosted) |
| Job scraping | Apify actors + n8n HTTP Request nodes |
| Bulk AI (classification, scoring) | Google Gemini API (free) |
| Quality AI (cover letters, CV edits, outreach) | Google Gemini API (gemini-2.0-flash, configurable to gemini-1.5-pro) |
| Hiring manager lookup | Hunter.io API (free tier) |
| Seen-jobs log + output | Notion API (free) |
| Secondary output | Gmail draft (optional) |
| Credentials store | n8n built-in credentials |

---

## WORKFLOW OVERVIEW — 9 STAGES

```
[1] Cron trigger (07:00 daily)
        ↓
[2] Parallel scrape (LinkedIn, Werk.nl, Indeed NL, Nationalevacaturebank, Company career pages)
        ↓
[3] Merge + deduplicate + seen-job filter
        ↓
[4] Enrich: WFH tag + Dutch language classify (Gemini)
        ↓
[5] CV match + score ALL new roles (Gemini)  →  ALL roles → Notion digest rows
        ↓
[6] Select top 10 by score
        ↓
[7] Per-role generation (Gemini): CV suggestions + cover letter + hiring manager outreach
        ↓
[8] Hiring manager lookup (Hunter.io + Google Boolean search)
        ↓
[9] Write Notion pages (one per top-10 role) + log all seen URLs + send email summary
```

---

## STAGE 1 — CRON TRIGGER

```
Node type: Schedule Trigger
Cron expression: 0 7 * * 1-5   (weekdays at 07:00 Amsterdam time)
Timezone: Europe/Amsterdam
```

---

## STAGE 2 — PARALLEL SCRAPERS

Run all scrapers in parallel using n8n's **Split In Batches** or parallel branch pattern.
Each scraper outputs an array of job objects conforming to the **Raw Job Schema** below.

### Raw Job Schema (all scrapers must normalise to this)

```json
{
  "url": "string (canonical job posting URL — used as unique ID)",
  "title": "string",
  "company": "string",
  "company_domain": "string (e.g. adyen.com — infer if not present)",
  "location": "string (city or 'Remote')",
  "date_posted": "ISO 8601 date string",
  "description": "string (full text, max 4000 chars — truncate if longer)",
  "source": "string (linkedin | werkdotNL | indeedNL | nationalevacaturebank | company_direct)"
}
```

### Scraper 2a — LinkedIn (Apify)

```
Node type: HTTP Request
Method: POST
URL: https://api.apify.com/v2/acts/curious_coder~linkedin-jobs-scraper/runs?token={{APIFY_TOKEN}}
Body:
{
  "searchQueries": [
    "{{JOB_TITLE}} Netherlands",
    "{{JOB_TITLE}} Amsterdam",
    "{{JOB_TITLE}} remote Netherlands"
  ],
  "maxResults": 50,
  "datePosted": "past-week"
}
Wait for run completion then fetch results from dataset URL.
Normalise to Raw Job Schema.
```

**JOB_TITLE** is a workflow-level variable set once (e.g. "UX Designer" or "Data Analyst").
Store it as an n8n workflow variable or in the first node's static data.

### Scraper 2b — Werk.nl

```
Node type: HTTP Request
Method: GET
URL: https://www.werk.nl/werk_nl/zoeken?query={{JOB_TITLE_ENCODED}}&resultaten=50
Parse: CSS selector scrape or use Apify actor "curious_coder~werk-nl-scraper" if available.
Extract: job title, company, location, URL, date posted.
```

### Scraper 2c — Indeed NL

```
Node type: HTTP Request (via Apify actor)
Apify actor: misceres/indeed-scraper
Body:
{
  "country": "NL",
  "position": "{{JOB_TITLE}}",
  "maxItems": 50
}
```

### Scraper 2d — Nationalevacaturebank.nl

```
Node type: HTTP Request
Method: GET
URL: https://www.nationalevacaturebank.nl/vacature/zoeken?query={{JOB_TITLE_ENCODED}}&location=Nederland
Parse HTML response with n8n HTML Extract node.
Extract: .vacancy-title, .vacancy-company, .vacancy-location, .vacancy-date, href of each listing.
```

### Scraper 2e — Company career pages (direct)

Hardcode the following URL list as a static array. Loop with HTTP Request + HTML Extract.
Prioritise these because they post before aggregators.

```json
[
  { "company": "ASML",       "url": "https://www.asml.com/en/careers/find-your-job",          "selector": ".job-listing" },
  { "company": "Adyen",      "url": "https://careers.adyen.com/vacancies",                    "selector": ".vacancy-item" },
  { "company": "Booking.com","url": "https://jobs.booking.com/careers",                        "selector": ".job-card" },
  { "company": "Philips",    "url": "https://www.careers.philips.com/global/en/search-results","selector": ".job-result-item" },
  { "company": "ING",        "url": "https://www.ing.jobs/Netherlands/Vacancies",              "selector": ".vacancy-card" },
  { "company": "TomTom",     "url": "https://www.tomtom.com/careers/",                        "selector": ".job-item" },
  { "company": "Elastic",    "url": "https://www.elastic.co/about/careers",                   "selector": ".open-position" },
  { "company": "Mollie",     "url": "https://jobs.mollie.com/",                               "selector": ".job-listing" },
  { "company": "Coolblue",   "url": "https://www.werkenbijcoolblue.nl/vacatures",             "selector": ".vacancy" },
  { "company": "bol.com",    "url": "https://careers.bol.com/vacatures/",                     "selector": ".job-card" }
]
```

For each: GET the URL → HTML Extract node with the selector → normalise to Raw Job Schema.
Set `source: "company_direct"`.

---

## STAGE 3 — MERGE + DEDUPLICATE + SEEN-JOB FILTER

```
Node type: Merge (all scraper outputs → single array)
```

### 3a — URL normalisation (Code node)

```javascript
// Strip UTM params, trailing slashes, query strings from all URLs
// Produce a stable hash: url.trim().toLowerCase().replace(/\/$/, '')
items.forEach(item => {
  item.json.url_clean = item.json.url.split('?')[0].toLowerCase().trim().replace(/\/$/, '');
});
return items;
```

### 3b — In-run deduplication (Code node)

```javascript
// Deduplicate within this run by url_clean
const seen = new Set();
return items.filter(item => {
  if (seen.has(item.json.url_clean)) return false;
  seen.add(item.json.url_clean);
  return true;
});
```

### 3c — Cross-run seen-job filter (Notion API)

```
Node type: HTTP Request
Method: POST
URL: https://api.notion.com/v1/databases/{{SEEN_JOBS_DB_ID}}/query
Headers: Authorization: Bearer {{NOTION_TOKEN}}, Notion-Version: 2022-06-28
Body: { "filter": { "property": "url_clean", "rich_text": { "is_not_empty": true } } }
→ Extract all url_clean values into a Set
→ Code node: filter current items, keep only those whose url_clean is NOT in the Set
→ Output: new_jobs[] (unseen only)
```

If `new_jobs` array is empty → send a "No new listings today" email → stop workflow.

---

## STAGE 4 — ENRICH WITH AI TAGS (Gemini)

For each job in `new_jobs`, make a single Gemini API call that returns BOTH tags.
Batch in groups of 10 using Split In Batches to avoid rate limits.

```
Node type: HTTP Request
Method: POST
URL: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key={{GEMINI_KEY}}
```

**Prompt template (inject `{{description}}`):**

```
You are a job listing classifier. Given this job description, return ONLY valid JSON with exactly these two fields:

{
  "dutch_requirement": "required" | "plus" | "none",
  "work_mode": "remote" | "hybrid" | "onsite"
}

Rules for dutch_requirement:
- "required": description says Dutch is required/mandatory/must-have/essential
- "plus": description says Dutch is preferred/advantage/nice to have/is a plus
- "none": no mention of Dutch language at all

Rules for work_mode:
- "remote": fully remote, work from home, no office requirement
- "hybrid": hybrid, part remote, X days in office
- "onsite": on-site, in-office, office-based, mandatory office attendance

Job description:
{{description}}

Return ONLY the JSON object. No explanation, no markdown, no code fences.
```

Parse response → add `dutch_requirement` and `work_mode` fields to each job object.

---

## STAGE 5 — CV MATCH + SCORE (Gemini)

### CV storage

Store the full CV text as a **workflow-level static variable** named `CV_TEXT`.
Update it manually in n8n when the CV changes. Do not fetch from external source each run.

### Scoring prompt (per job, batch 10 at a time)

```
Node type: HTTP Request → Gemini API (same endpoint as Stage 4)
```

**Prompt template:**

```
You are a recruitment expert. Score how well this candidate's CV matches this job listing.

Return ONLY valid JSON:
{
  "score": <integer 0-100>,
  "match_reasons": ["<reason 1>", "<reason 2>", "<reason 3>"],
  "gap_reasons": ["<gap 1>", "<gap 2>"]
}

Scoring guide:
- 80-100: Strong match. Most required skills present, relevant experience, good seniority fit.
- 60-79: Good match. Core skills present, some gaps that are learnable.
- 40-59: Partial match. Some relevant skills but significant gaps or level mismatch.
- 0-39: Weak match. Different domain, missing core requirements.

CV:
{{CV_TEXT}}

Job title: {{title}}
Company: {{company}}
Job description:
{{description}}

Return ONLY the JSON object.
```

Add `score`, `match_reasons`, `gap_reasons` to each job object.

### Write ALL new jobs to Notion digest database

```
Node type: HTTP Request (Notion API — create page in DIGEST_DB)
One page per job. Properties:
  - Title (title): job title + company
  - url (url): job URL
  - company (rich_text): company name
  - score (number): match score
  - dutch_requirement (select): required | plus | none
  - work_mode (select): remote | hybrid | onsite
  - date_posted (date): from raw job
  - source (select): scraper source
  - generated_assets (checkbox): false (set to true after Stage 7)
  - date_added (date): today
```

### Select top 10

```javascript
// Sort by score DESC, then date_posted DESC as tiebreaker
const sorted = items.sort((a, b) => {
  if (b.json.score !== a.json.score) return b.json.score - a.json.score;
  return new Date(b.json.date_posted) - new Date(a.json.date_posted);
});
return sorted.slice(0, 10);
```

---

## STAGE 6 — HIRING MANAGER LOOKUP (per top-10 job)

Run both sub-steps in parallel per job.

### 6a — Hunter.io domain search

```
Node type: HTTP Request
Method: GET
URL: https://api.hunter.io/v2/domain-search?domain={{company_domain}}&limit=10&api_key={{HUNTER_KEY}}
Filter response: keep contacts where department contains "human resources" OR "recruiting" OR "talent"
OR job title contains "recruiter" OR "talent" OR "HR" OR "hiring"
Take first result. Extract: first_name, last_name, email, linkedin_url, job_title.
```

If Hunter returns no results → set hiring_manager to null. Do not fail the workflow.

### 6b — Google Boolean LinkedIn search (fallback / supplement)

```
Node type: HTTP Request
Method: GET
URL: https://www.google.com/search?q=site:linkedin.com/in+"{{company}}"+("recruiter" OR "talent acquisition" OR "HR manager")+"Netherlands"
Headers: User-Agent: Mozilla/5.0 ...
Parse: extract first 3 href values containing "linkedin.com/in/"
Store as hiring_manager_linkedin_url[] (to display in digest — do not scrape profile)
```

Combine Hunter result + LinkedIn URLs into `hiring_manager` object on the job.

---

## STAGE 7 — AI GENERATION (Gemini, per top-10 job)

Make one Gemini API call per job that returns all three assets in a single response to save tokens.

```
Node type: HTTP Request
Method: POST
URL: https://generativelanguage.googleapis.com/v1beta/models/{{GEMINI_GENERATION_MODEL}}:generateContent?key={{GEMINI_KEY}}
Body:
{
  "contents": [{ "parts": [{ "text": "{{GENERATION_PROMPT}}" }] }]
}
```

**GEMINI_GENERATION_MODEL** defaults to `gemini-2.0-flash` (free tier). Set to `gemini-1.5-pro` for higher quality.

**Generation prompt template:**

```
You are a professional career coach and expert copywriter helping a candidate apply for a job in the Netherlands.

You will produce THREE assets. Return ONLY valid JSON in this exact structure:

{
  "cv_suggestions": [
    {
      "section": "string (which CV section to change)",
      "original": "string (current wording from CV — quote exactly)",
      "suggested": "string (improved wording)",
      "reason": "string (why this change helps for this specific role)"
    }
  ],
  "cover_letter": "string (full cover letter text, 3 paragraphs, ~250 words, no placeholder brackets)",
  "outreach_message": "string (LinkedIn DM or email, max 100 words, friendly and specific, no placeholder brackets)"
}

Rules:
- cv_suggestions: maximum 4 suggestions. Focus on the most impactful changes only. If a section is already strong, skip it.
- cover_letter: address it to the hiring team. Mention the company name naturally. Reference 2-3 specific requirements from the job description. Show genuine enthusiasm. No "Dear Sir/Madam".
- outreach_message: reference the specific role. One concrete reason why the candidate is a fit. End with a clear but soft call to action. Do not ask for a referral on first contact.
- Do NOT invent qualifications not present in the CV.
- Do NOT use placeholder text like [Your Name] or [Date].

Candidate CV:
{{CV_TEXT}}

Job title: {{title}}
Company: {{company}}
Location: {{location}}
Work mode: {{work_mode}}
Dutch requirement: {{dutch_requirement}}
Match score: {{score}}/100
Top match reasons: {{match_reasons}}
Gaps to address: {{gap_reasons}}

Job description:
{{description}}

Hiring manager name (use if known, else omit): {{hiring_manager_name}}

Return ONLY the JSON object.
```

Parse response. Add `cv_suggestions`, `cover_letter`, `outreach_message` to job object.

---

## STAGE 8 — WRITE NOTION PAGES (top 10 jobs)

For each top-10 job, create or update its Notion page with full assets.

```
Node type: HTTP Request (Notion API — create page in DIGEST_DB or update existing)

Page content blocks (in order):
  1. Heading 2: "Match details"
     - Score: {{score}}/100
     - Dutch: {{dutch_requirement}}
     - Work mode: {{work_mode}}
     - Date posted: {{date_posted}}
     - Source: {{source}}

  2. Heading 2: "Hiring manager"
     - Name: {{hiring_manager.name}} (if found)
     - Title: {{hiring_manager.job_title}} (if found)
     - Email: {{hiring_manager.email}} (if found)
     - LinkedIn options: {{hiring_manager_linkedin_url[]}}

  3. Heading 2: "CV suggestions"
     - Bulleted list of suggestions (section / original / suggested / reason)

  4. Heading 2: "Cover letter"
     - Full cover letter text as paragraph blocks

  5. Heading 2: "Outreach message"
     - Message text

  6. Heading 2: "Why you match"
     - match_reasons as bulleted list

  7. Heading 2: "Gaps to address"
     - gap_reasons as bulleted list

Set property "generated_assets" = true on this page.
```

---

## STAGE 9 — LOG SEEN JOBS + EMAIL SUMMARY

### 9a — Log all new job URLs to seen-jobs database

```
Node type: HTTP Request (Notion API — batch create pages in SEEN_JOBS_DB)
For EVERY job in new_jobs (not just top 10):
  Create a page with:
    - url_clean (title): the normalised URL
    - date_seen (date): today
    - title (rich_text): job title
    - company (rich_text): company name
```

### 9b — Send email digest (Gmail)

```
Node type: Gmail
To: {{RECIPIENT_EMAIL}}
Subject: 🔍 Job digest {{TODAY_DATE}} — {{new_jobs.length}} new roles, top score {{top_score}}
```

**Email body template (HTML):**

```html
<h2>Today's job search digest</h2>
<p>{{new_jobs.length}} new roles found. {{top10.length}} full application packages generated.</p>

<h3>Top 10 matches — full assets in Notion</h3>
<table border="1" cellpadding="6" style="border-collapse:collapse;font-family:sans-serif">
  <tr>
    <th>#</th><th>Role</th><th>Company</th><th>Score</th><th>Dutch</th><th>Mode</th><th>Hiring manager</th><th>Link</th>
  </tr>
  {{#each top10}}
  <tr>
    <td>{{rank}}</td>
    <td>{{title}}</td>
    <td>{{company}}</td>
    <td>{{score}}</td>
    <td>{{dutch_requirement}}</td>
    <td>{{work_mode}}</td>
    <td>{{hiring_manager.email ?? '—'}}</td>
    <td><a href="{{url}}">View job</a> | <a href="{{notion_url}}">Notion</a></td>
  </tr>
  {{/each}}
</table>

<h3>All other new roles ({{remaining_count}})</h3>
<p>Full list in Notion → Digest database, filtered by today's date.</p>
```

---

## NOTION DATABASE SCHEMAS

### Database 1: SEEN_JOBS_DB

| Property | Type | Notes |
|---|---|---|
| url_clean | title | Normalised job URL — primary key |
| date_seen | date | Date first seen |
| title | rich_text | Job title |
| company | rich_text | Company name |

### Database 2: DIGEST_DB (all new jobs, daily)

| Property | Type | Notes |
|---|---|---|
| Name | title | "{title} @ {company}" |
| url | url | Job URL |
| company | rich_text | |
| score | number | 0–100 |
| dutch_requirement | select | required / plus / none |
| work_mode | select | remote / hybrid / onsite |
| date_posted | date | |
| date_added | date | Today |
| source | select | linkedin / werkdotNL / indeedNL / nationalevacaturebank / company_direct |
| generated_assets | checkbox | True if cover letter + CV edits created |
| notion_page_url | url | Self-reference, set after creation |

---

## WORKFLOW-LEVEL VARIABLES (set once, update manually)

| Variable | Description |
|---|---|
| `JOB_TITLE` | Target job title / keywords e.g. "UX Designer" |
| `CV_TEXT` | Full plain-text CV of the candidate |
| `RECIPIENT_EMAIL` | Email address to receive daily digest |
| `APIFY_TOKEN` | Apify API token |
| `GEMINI_KEY` | Google Gemini API key |
| `GEMINI_GENERATION_MODEL` | Gemini model for Stage 7 generation, default `gemini-2.0-flash` |
| `HUNTER_KEY` | Hunter.io API key |
| `NOTION_TOKEN` | Notion integration token |
| `SEEN_JOBS_DB_ID` | Notion database ID for seen-jobs log |
| `DIGEST_DB_ID` | Notion database ID for daily digest |

---

## ERROR HANDLING RULES

Apply to every HTTP Request node:

```
On error: Continue (do not fail entire workflow)
Retry on fail: true
Max retries: 2
Wait between retries: 5000ms
```

If a scraper fails → log to a workflow-level error array → continue with other scrapers.
If Gemini scoring fails for a job → set score = 0, skip it (it won't make top 10).
If Gemini generation fails for a job → write Notion page without assets, flag with a "⚠️ Generation failed" tag.
If Hunter fails → set hiring_manager = null, continue.
If Notion write fails → retry twice → log failure in email digest footer.

---

## COST OPTIMISATION NOTES

- Use `gemini-2.0-flash` for Stage 4 (tagging) and Stage 5 (scoring) — free quota covers ~1500 requests/day.
- Use `gemini-2.0-flash` for all AI stages (free tier, up to 1 500 req/day) — switch to `gemini-1.5-pro` for better cover letter quality if needed.
- Cap description length at 4000 chars before sending to any AI node.
- Combine WFH tag + Dutch tag into a single Gemini call (Stage 4) to halve API calls.
- Combine CV suggestions + cover letter + outreach into a single Gemini call (Stage 7).
- Do not re-score jobs already in SEEN_JOBS_DB.

---

## OUTPUT SUMMARY

| Output | Location | Audience |
|---|---|---|
| All new scored roles | Notion DIGEST_DB | Browse and filter |
| Top 10 full packages | Notion pages (child of DIGEST_DB row) | Ready to apply |
| Email summary table | Gmail / inbox | Morning overview |
| Seen-jobs log | Notion SEEN_JOBS_DB | Internal deduplication |
