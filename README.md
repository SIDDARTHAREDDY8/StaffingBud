# StaffingBuddy 💼

**A free, auto-updating job board for contract IT roles from staffing firms & IT vendors.**

Most contract software/IT work flows through staffing vendors — and checking each one's
career page by hand is tedious. StaffingBuddy watches **16+ firms** (TEKsystems, Kforce,
Collabera, Insight Global, Belcan, Agility, KellyMitchell, Harnham, …) and pulls every new
**IT contract role** — software & full-stack engineers, web developers, data/ML/AI,
cloud/DevOps, QA, and more — into one place, refreshed **every 3 hours**. No login, no cost.

### 👉 [Browse the live job board »](https://siddarthareddy8.github.io/StaffingBud/)

*(Searchable, filterable webpage — enable once via Settings → Pages → main → /docs.)*

**For job seekers** hunting contract/C2C IT roles: skip the 16-tab ritual. The list below
is a **feed of newly-found roles** — each job appears once (the run it's discovered), with a
direct apply link, so you only ever see what's new since you last looked.

| | |
| --- | --- |
| 🔄 **Refresh** | every 3 hours via GitHub Actions |
| 🎯 **Scope** | contract / contract-to-hire IT roles, US-wide |
| 🧹 **Filtered** | keeps IT; drops sales, nursing, warehouse, clearance, non-IT analyst/engineer roles |
| 📦 **Archive** | full searchable board at [`docs/index.html`](docs/index.html) · raw data in [`data/jobs.json`](data/jobs.json) |
| 🧭 **Sibling** | [JobsBuddy](https://github.com/SIDDARTHAREDDY8/JobsBuddy) does the same for full-time, H1B-sponsor roles |

## 🆕 Live Jobs

<!-- JOBS:START -->
### 🆕 18 new roles this update · 2973 tracked total · updated `2026-12-04T09:37:14+00:00`

| Firm | New roles |
| --- | ---: |
| Robert Half | 6 |
| Compunnel | 5 |
| Kforce | 2 |
| TEKsystems | 2 |
| Motion Recruitment | 1 |
| Brooksource | 1 |
| Fast Switch | 1 |

| Role | Firm | Location | Found |
| --- | --- | --- | --- |
| [Principal AI/ML Engineer (Remote)](http://www.kforce.com/Jobs/1696~WQG~2195856T1~99/) | Kforce | Dallas, TX | 2026-12-04 |
| [Machine Learning Developer V](http://www.kforce.com/Jobs/1696~WQG~2195830T1~99/) | Kforce | San Diego, CA | 2026-12-04 |
| [Proxy Engineer/Cybersecurity Engineer](https://careers.teksystems.com/us/en/job/JP-006453289/Proxy-Engineer-Cybersecurity-Engineer) | TEKsystems | Chicago, Illinois | 2026-12-04 |
| [IAM Cloud Engineer](https://careers.teksystems.com/us/en/job/JP-006454395/IAM-Cloud-Engineer) | TEKsystems | Chicago, Illinois | 2026-12-04 |
| [Senior Microsoft Security Engineer](https://www.roberthalf.com/us/en/job/troy-mi/senior-microsoft-security-engineer/02210-0013540222-usen) | Robert Half | Troy, 02210 | 2026-12-04 |
| [Senior Data Engineer](https://www.roberthalf.com/us/en/job/santa-monica-ca/senior-data-engineer/04838-0013540293-usen) | Robert Half | Santa Monica, 04838 | 2026-12-04 |
| [Ai Consultant](https://www.roberthalf.com/us/en/job/lansdale-pa/ai-consultant/03720-0013539810-usen) | Robert Half | Lansdale, 03720 | 2026-12-04 |
| [Software Engineer](https://www.roberthalf.com/us/en/job/orlando-fl/software-engineer/04838-0013538763-usen) | Robert Half | Orlando, 04838 | 2026-12-04 |
| [Data Engineer](https://www.roberthalf.com/us/en/job/oklahoma-city-ok/data-engineer/03500-0013380490-usen) | Robert Half | Oklahoma City, 03500 | 2026-12-04 |
| [Senior Servicenow Developer](https://www.roberthalf.com/us/en/job/san-gabriel-valley-ca/senior-servicenow-developer/00320-0013499937-usen) | Robert Half | San Gabriel Valley, 00320 | 2026-12-04 |
| [Data Analyst – LIMS Migration Readiness](https://motionrecruitment.com/tech-jobs/pleasanton/contract/data-analyst-lims-migration-readiness/895927) | Motion Recruitment | Pleasanton, California | 2026-12-04 |
| [Java Developers with UI and Java backend and react or angular](https://jobs.compunnel.com/jobs/6232936) | Compunnel | Whippany, New Jersey, United States | 2026-12-04 |
| [Senior C++/Python Full Stack Engineer](https://jobs.compunnel.com/jobs/6235069) | Compunnel | Jersey City, New Jersey, United States | 2026-12-04 |
| [Workday Developer](https://jobs.compunnel.com/jobs/6237061) | Compunnel | Greenbelt, Maryland, United States | 2026-12-04 |
| [Lead Software Engineer](https://jobs.compunnel.com/jobs/6292096) | Compunnel | Mountlake Terrace, Washington, United States | 2026-12-04 |
| [Lead Unqork Developer](https://jobs.compunnel.com/jobs/6293007) | Compunnel | Des Plaines, Illinois, United States | 2026-12-04 |
| [Ruby on Rails Developer](https://jobs.brooksource.com/jobs/job/a1wcv000001dshxeac-ruby-on-rails-developer-sunrise-florida/) | Brooksource | Sunrise, Florida | 2026-12-04 |
| [Developer](https://fastswitch.com/jobs/developer-61937/) | Fast Switch | Location: Springfield, Massachusetts | 2026-12-04 |
<!-- JOBS:END -->

## How it works

```
config/firms.yaml   →  one entry per firm (URL + how to read its job cards)
scraper/engine.py   →  fetch each firm (api / api_html / dom / apify_search)
scraper/filters.py  →  keep IT roles, drop non-IT; US/Cincinnati/remote locations
scraper/store.py    →  dedupe + first-seen tracking into data/jobs.json
build_site.py       →  render data/jobs.json into docs/index.html (GitHub Pages)
build_readme.py     →  inject newly-found roles into this README (JOBS markers)
.github/workflows   →  run every 3 hours, commit fresh jobs + site + README
```

Each firm can run in one of two modes:

- **`dom`** — Playwright renders the page and reads job cards via CSS selectors.
  Works on any site. Breaks if the firm redesigns (just re-fix the selectors).
- **`api`** — call the JSON endpoint the page itself calls (DevTools → Network → XHR).
  Faster and more stable. Use it when you can find the endpoint.

## Setup

```bash
cd staffing-buddy
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m playwright install chromium
```

## Run

```bash
python run.py                      # all firms
python run.py --only "TEKsystems"  # one firm
python run.py --headful            # watch the browser (debug selectors)
python build_site.py               # rebuild the HTML board
open site/index.html
```

## Calibrating a firm  (the one manual step)

Career pages differ, so each firm needs its selectors confirmed once:

1. Open the firm's job-search URL in Chrome.
2. Right-click a job listing → **Inspect**.
3. Find the repeating container element → that's your `card` selector.
4. Inside it, find the title / location / link elements → fill those selectors.
5. Run `python run.py --only "<Firm>" --headful` and watch it pull jobs.

**Tip:** before writing selectors, check the **Network → XHR** tab. If you see a
clean JSON request returning the jobs, switch that firm to `mode: api` instead —
it's far more reliable than scraping rendered HTML.

## Adding more firms

Append to `config/firms.yaml`. Your Desktop already has
`Comprehensive_List_of_US_Tech_Staffing_&_Vendor_Companies.pdf` — pull names from there.

## Notes / honesty

- These firms **want** their jobs found (that's how they fill reqs), so listings are
  public — no login wall.
- Be polite: the 6-hour cron is plenty. Don't hammer.
- Some firms use anti-bot (Cloudflare). If a firm returns nothing in `dom` mode,
  it may need `mode: api` or an Apify Actor.
- Selectors in `firms.yaml` are **starting points** and must be confirmed live.
