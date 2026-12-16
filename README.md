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
### 🆕 17 new roles this update · 2505 tracked total · updated `2026-12-16T16:56:10+00:00`

| Firm | New roles |
| --- | ---: |
| Brooksource | 4 |
| Kforce | 3 |
| TEKsystems | 3 |
| Robert Half | 2 |
| Talent Groups | 2 |
| Motion Recruitment | 1 |
| Agility Connect | 1 |
| Nesco Resource | 1 |

| Role | Firm | Location | Found |
| --- | --- | --- | --- |
| [Data Analyst](http://www.kforce.com/Jobs/1696~WQG~2196818T1~99/) | Kforce | Foster City, CA | 2026-12-16 |
| [AI Engineer](http://www.kforce.com/Jobs/1696~WQG~2196822T1~99/) | Kforce | Spring, TX | 2026-12-16 |
| [Senior Planisware Software Engineer](http://www.kforce.com/Jobs/1696~TVT~2192131T1~99/) | Kforce | Warren, MI | 2026-12-16 |
| [Lead Data Engineer](https://careers.teksystems.com/us/en/job/JP-006480779/Lead-Data-Engineer) | TEKsystems | Milwaukee, Wisconsin | 2026-12-16 |
| [Lead Data Engineer](https://careers.teksystems.com/us/en/job/JP-006482737/Lead-Data-Engineer) | TEKsystems | Milwaukee, Wisconsin | 2026-12-16 |
| [Guidewire Developer (Jutro)](https://careers.teksystems.com/us/en/job/JP-006480699/Guidewire-Developer-Jutro) | TEKsystems | Chicago, Illinois | 2026-12-16 |
| [Senior Infrastructure Engineer](https://www.roberthalf.com/us/en/job/santa-barbara-ca/senior-infrastructure-engineer/00320-0013419297-usen) | Robert Half | Santa Barbara, CA | 2026-12-16 |
| [Senior Cloud Security Engineer](https://www.roberthalf.com/us/en/job/los-angeles-ca/senior-cloud-security-engineer/00320-0013509833-usen) | Robert Half | Los Angeles, CA | 2026-12-16 |
| [Senior Cloud Architect (Hybrid)](https://www.talentgroups.com/job-details/senior-cloud-architect-hybrid-in-cloud-computing-jobs-1835214) | Talent Groups | Boston, MA | 2026-12-16 |
| [Senior Artificial Intelligence Developer (Hybrid)](https://www.talentgroups.com/job-details/senior-artificial-intelligence-developer-hybrid-in-artificial-intelligence-and-machine-learning-jobs-1835202) | Talent Groups | Boston, MA | 2026-12-16 |
| [Staff Software Engineer, Robotics - Onsite or relocation to Metheun, MA](https://motionrecruitment.com/tech-jobs/methuen/direct-hire/staff-software-engineer-robotics-onsite-or-relocation-to-metheun-ma/896707) | Motion Recruitment | Methuen, MA | 2026-12-16 |
| [Back End Developer](https://agilityconnect.io/jobs/8716) | Agility Connect | OH | 2026-12-16 |
| [Security Data Analyst](https://jobs.brooksource.com/jobs/job/a1wcv000001ujnjea0-security-data-analyst-green-bay-wisconsin/) | Brooksource | Green Bay, Wisconsin | 2026-12-16 |
| [Coca-Cola – Lead Data Engineer (via Infosys)](https://jobs.brooksource.com/jobs/job/a1wcv000001ultxeak-coca-cola-lead-data-engineer-via-infosys-atlanta-georgia/) | Brooksource | Atlanta, Georgia | 2026-12-16 |
| [Sr. Software Engineer (GKE)](https://jobs.brooksource.com/jobs/job/a1wcv000001usnteag-sr-software-engineer-gke-grand-rapids-michigan/) | Brooksource | Grand Rapids, Michigan | 2026-12-16 |
| [M365 Developer](https://jobs.brooksource.com/jobs/job/a1wcv000001uvchea4-m365-developer-washington-virginia/) | Brooksource | Washington, Virginia | 2026-12-16 |
| [Sr. Fabric Data Engineer](https://www.nescoresource.com/job-details/sr-fabric-data-engineer-in-jobs-1834739) | Nesco Resource | Austin, TX | 2026-12-16 |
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
