## ADDED Requirements

### Requirement: Company pages scraper loops over 27 hardcoded career URLs
The company pages scraper SHALL iterate over a static array of 27 company career page objects (each with `company`, `url`, `selector` fields) using a Code node, issue an HTTP GET per URL, apply the per-company CSS selector to extract job listings, and normalise results to Raw Job Schema with `source: "company_direct"`.

Companies and career page URLs:

| company | url |
|---|---|
| Wipro | https://careers.wipro.com/careers-home/jobs?location=Netherlands |
| Deloitte | https://www.deloitte.com/nl/en/careers/search-jobs.html |
| Accenture Strategy | https://www.accenture.com/nl-en/careers/jobsearch |
| EY | https://careers.ey.com/ey/jobs?query=&location=Netherlands |
| Capgemini | https://www.capgemini.com/nl-nl/carriere/vacatures/ |
| Atos | https://atos.net/en/careers |
| Cognizant | https://careers.cognizant.com/global/en/search-results?location=Netherlands |
| Devoteam | https://www.devoteam.com/careers/ |
| BCG | https://careers.bcg.com/job-search?location=Netherlands |
| Oliver Wyman | https://careers.oliverwyman.com/search/?locationsearch=Netherlands |
| ServiceNow | https://careers.servicenow.com/careers/jobs?location=Netherlands |
| KPMG | https://www.kpmg.com/nl/en/home/careers/vacatures.html |
| NTT DATA | https://careers.nttdata.com/global/en/search-results?location=Netherlands |
| Korn Ferry | https://www.kornferry.com/about-us/careers |
| Fujitsu | https://jobs.fujitsu.com/search/?locationsearch=Netherlands |
| Signify | https://www.careers.signify.com/search/?locationsearch=Netherlands |
| Metyis | https://www.metyis.com/careers/ |
| Kantar | https://www.kantar.com/careers/job-search/?location=Netherlands |
| Kyndryl | https://www.kyndryl.com/nl/en/careers/jobs |
| Xebia | https://xebia.com/careers/ |
| Gartner | https://jobs.gartner.com/jobs?location=Netherlands |
| Riverflex | https://riverflex.com/our-work/careers/ |
| Sia Partners | https://www.sia-partners.com/en/careers/job-offers?location=Netherlands |
| AvePoint | https://www.avepoint.com/company/careers/ |
| Alvarez & Marsal | https://www.alvarezandmarsal.com/careers |
| HCLTech | https://www.hcltech.com/careers |
| TCS | https://ibegin.tcs.com/iBegin/jobs/ |

CSS selectors are site-specific and SHALL be determined by inspecting each page during implementation. A common fallback pattern is `a[href*="job"], a[href*="career"], a[href*="vacature"]` for job listing links.

#### Scenario: Company career page returns listings
- **WHEN** the HTTP GET for a company URL succeeds and the CSS selector matches elements
- **THEN** each matched element SHALL produce a Raw Job Schema item with `company` set to the hardcoded company name

#### Scenario: Single company page fails
- **WHEN** one company's HTTP GET fails or selector returns no results
- **THEN** the loop SHALL continue to the next company without halting (error-handling policy applies)

### Requirement: Company pages scraper does not filter by JOB_TITLE
Because career pages show all open roles (not search results), the scraper SHALL return ALL listings on the page. Filtering by relevance happens in Stage 5 (CV scoring).

#### Scenario: Unrelated roles included from company pages
- **WHEN** a company career page includes roles outside the target domain (e.g., facilities, sales)
- **THEN** those roles SHALL be included in the output and scored in Stage 5 (low-score roles will not reach top 10)
