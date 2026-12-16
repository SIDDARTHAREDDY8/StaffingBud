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
### 🆕 20 new roles this update · 2524 tracked total · updated `2026-12-16T23:59:38+00:00`

| Firm | New roles |
| --- | ---: |
| Robert Half | 11 |
| Kforce | 4 |
| Brooksource | 3 |
| TEKsystems | 1 |
| Motion Recruitment | 1 |

| Role | Firm | Location | Found |
| --- | --- | --- | --- |
| [Data Engineer](http://www.kforce.com/Jobs/1696~NRC~2196780T1~99/) | Kforce | New York, NY | 2026-12-16 |
| [Data Architect](http://www.kforce.com/Jobs/1696~AQG~2196837T1~99/) | Kforce | Jersey City, NJ | 2026-12-16 |
| [Senior AI/ML Data Engineer](http://www.kforce.com/Jobs/1696~WQG~2191035P1~99/) | Kforce | Frisco, TX | 2026-12-16 |
| [Senior Principal Software Engineer](http://www.kforce.com/Jobs/1696~AQG~2175722P1~99/) | Kforce | New York, NY | 2026-12-16 |
| [Full Stack Software Developer](https://careers.teksystems.com/us/en/job/JP-006483949/Full-Stack-Software-Developer) | TEKsystems | Cincinnati, Ohio | 2026-12-16 |
| [Software Engineer](https://www.roberthalf.com/us/en/job/nashville-tn/software-engineer/03930-9504441437-usen) | Robert Half | Nashville, TN | 2026-12-16 |
| [Cybersecurity Engineer](https://www.roberthalf.com/us/en/job/nashville-tn/cybersecurity-engineer/03930-9504441417-usen) | Robert Half | Nashville, TN | 2026-12-16 |
| [Platform Engineer](https://www.roberthalf.com/us/en/job/glendale-ca/platform-engineer/00320-9504441606-usen) | Robert Half | Glendale, CA | 2026-12-16 |
| [Software Engineer](https://www.roberthalf.com/us/en/job/jacksonville-fl/software-engineer/01120-9504441171-usen) | Robert Half | Jacksonville, FL | 2026-12-16 |
| [Data Engineer](https://www.roberthalf.com/us/en/job/nashville-tn/data-engineer/03930-9504441422-usen) | Robert Half | Nashville, TN | 2026-12-16 |
| [Data Analyst](https://www.roberthalf.com/us/en/job/nashville-tn/data-analyst/03930-9504441429-usen) | Robert Half | Nashville, TN | 2026-12-16 |
| [Ai Software Engineer](https://www.roberthalf.com/us/en/job/nashville-tn/ai-software-engineer/03930-9504441416-usen) | Robert Half | Nashville, TN | 2026-12-16 |
| [Security Engineer](https://www.roberthalf.com/us/en/job/north-hollywood-ca/security-engineer/00320-9504441472-usen) | Robert Half | North Hollywood, CA | 2026-12-16 |
| [Nnet Et Developer](https://www.roberthalf.com/us/en/job/nashville-tn/nnet-et-developer/03930-9504441440-usen) | Robert Half | Nashville, TN | 2026-12-16 |
| [Data Engineer](https://www.roberthalf.com/us/en/job/los-angeles-ca/data-engineer/00320-9504441548-usen) | Robert Half | Los Angeles, CA | 2026-12-16 |
| [Ai Operations Engineer](https://www.roberthalf.com/us/en/job/austin-tx/ai-operations-engineer/04160-9504441604-usen) | Robert Half | Austin, TX | 2026-12-16 |
| [Senior Software Engineer / Law Firm / Remote](https://motionrecruitment.com/tech-jobs/new-york/direct-hire/senior-software-engineer-law-firm-remote/896775) | Motion Recruitment | New York, New York | 2026-12-16 |
| [Senior Data Engineer](https://jobs.brooksource.com/jobs/job/a1wcv000001ultxeak-senior-data-engineer-atlanta-georgia/) | Brooksource | Atlanta, Georgia | 2026-12-16 |
| [Snowflake Data Engineer](https://jobs.brooksource.com/jobs/job/a1wcv000001taifeac-snowflake-data-engineer-washington-dc/) | Brooksource | Washington, DC | 2026-12-16 |
| [Software Engineer – Enterprise Architecture](https://jobs.brooksource.com/jobs/job/a1wcv000001ugxvea0-software-engineer-enterprise-architecture-charlotte-north-carolina/) | Brooksource | Charlotte, North Carolina | 2026-12-16 |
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
