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
### 🆕 19 new roles this update · 2335 tracked total · updated `2026-12-23T18:52:37+00:00`

| Firm | New roles |
| --- | ---: |
| Robert Half | 11 |
| Kforce | 3 |
| Agility Connect | 2 |
| TEKsystems | 1 |
| Vernovis | 1 |
| Harnham | 1 |

| Role | Firm | Location | Found |
| --- | --- | --- | --- |
| [Machine Learning / Data Scientist](http://www.kforce.com/Jobs/1696~AQG~2197376T1~99/) | Kforce | Long Island City, NY | 2026-12-23 |
| [Software Engineer](http://www.kforce.com/Jobs/1696~EQG~2190213T1~99/) | Kforce | New York, NY | 2026-12-23 |
| [AI Platform Engineer](http://www.kforce.com/Jobs/1696~WQG~2196235T1~99/) | Kforce | Irving, TX | 2026-12-23 |
| [Data Scientist](https://careers.teksystems.com/us/en/job/JP-006492654/Data-Scientist) | TEKsystems | Cupertino, California | 2026-12-23 |
| [Sr Software Engineer](https://www.roberthalf.com/us/en/job/los-angeles-ca/sr-software-engineer/00320-0013516451-usen) | Robert Half | Los Angeles, CA | 2026-12-23 |
| [Software Engineer](https://www.roberthalf.com/us/en/job/mckinney-tx/software-engineer/04010-0013549908-usen) | Robert Half | Mckinney, TX | 2026-12-23 |
| [Sr Mlops Engineer](https://www.roberthalf.com/us/en/job/king-prussia-pa/sr-mlops-engineer/03720-0013513388-usen) | Robert Half | King of Prussia, PA | 2026-12-23 |
| [Snowflake Data Engineer](https://www.roberthalf.com/us/en/job/radnor-pa/snowflake-data-engineer/03720-0013512453-usen) | Robert Half | Radnor, PA | 2026-12-23 |
| [Software Engineer](https://www.roberthalf.com/us/en/job/independence-oh/software-engineer/03340-0013555672-usen) | Robert Half | Independence, OH | 2026-12-23 |
| [Sr Software Engineer](https://www.roberthalf.com/us/en/job/exton-pa/sr-software-engineer/03720-0013429499-usen) | Robert Half | Exton, PA | 2026-12-23 |
| [Devops Engineer](https://www.roberthalf.com/us/en/job/minneapolis-mn/devops-engineer/02310-0013555265-usen) | Robert Half | Minneapolis, MN | 2026-12-23 |
| [Sr It Security Engineer](https://www.roberthalf.com/us/en/job/bensalem-pa/sr-it-security-engineer/03720-0013379975-usen) | Robert Half | Bensalem, PA | 2026-12-23 |
| [Artificial Intelligence Ai Engineer](https://www.roberthalf.com/us/en/job/conshohocken-pa/artificial-intelligence-ai-engineer/03710-0013536902-usen) | Robert Half | Conshohocken, PA | 2026-12-23 |
| [Data Engineer](https://www.roberthalf.com/us/en/job/princeton-nj/data-engineer/02720-0013509699-usen) | Robert Half | Princeton, NJ | 2026-12-23 |
| [Cyber Security Engineer](https://www.roberthalf.com/us/en/job/albuquerque-nm/cyber-security-engineer/02800-0013558065-usen) | Robert Half | Albuquerque, NM | 2026-12-23 |
| [Junior Analytics Engineer](https://agilityconnect.io/jobs/8733) | Agility Connect | Columbus, OH | 2026-12-23 |
| [Software Engineer](https://agilityconnect.io/jobs/8732) | Agility Connect | Columbus, Ohio | 2026-12-23 |
| [Data Engineer](https://vernovis.com/blog/jobs/12395/) | Vernovis | Cincinnati, | 2026-12-23 |
| [AI ENGINEER](https://www.harnham.com/job/e1aeb1da-8723-4ba1-d23d-08d5948a7341-ai-engineer-birmingham-west-midlands/) | Harnham | Birmingham, West Midlands | 2026-12-23 |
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
