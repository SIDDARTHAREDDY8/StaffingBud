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
### 🆕 13 new roles this update · 2197 tracked total · updated `2026-12-30T21:10:24+00:00`

| Firm | New roles |
| --- | ---: |
| Robert Half | 11 |
| CRG | 1 |
| Beacon Hill | 1 |

| Role | Firm | Location | Found |
| --- | --- | --- | --- |
| [Software Engineer](https://www.roberthalf.com/us/en/job/delray-beach-fl/software-engineer/01000-9504445248-usen) | Robert Half | Delray Beach, FL | 2026-12-30 |
| [Security Engineer](https://www.roberthalf.com/us/en/job/west-palm-beach-fl/security-engineer/01000-9504445259-usen) | Robert Half | West Palm Beach, FL | 2026-12-30 |
| [Site Reliability Engineer Iii](https://www.roberthalf.com/us/en/job/boca-raton-fl/site-reliability-engineer-iii/04838-0013559378-usen) | Robert Half | Boca Raton, FL | 2026-12-30 |
| [Supply Chain Data Analyst](https://www.roberthalf.com/us/en/job/palo-alto-ca/supply-chain-data-analyst/04860-0013559344-usen) | Robert Half | Palo Alto, CA | 2026-12-30 |
| [Software Developer](https://www.roberthalf.com/us/en/job/houston-tx/software-developer/04130-0013557128-usen) | Robert Half | Houston, TX | 2026-12-30 |
| [Fulfillment Specialist Tier I](https://www.roberthalf.com/us/en/job/orlando-fl/fulfillment-specialist-tier-i/04860-0013559038-usen) | Robert Half | Orlando, FL | 2026-12-30 |
| [Principal Software Engineer](https://www.roberthalf.com/us/en/job/knoxville-tn/principal-software-engineer/03230-0013541571-usen) | Robert Half | Knoxville, TN | 2026-12-30 |
| [Senior Data Engineer](https://www.roberthalf.com/us/en/job/seattle-wa/senior-data-engineer/04410-0013558931-usen) | Robert Half | Seattle, WA | 2026-12-30 |
| [Senior Data Engineer Ms Fabric Integrations](https://www.roberthalf.com/us/en/job/seattle-wa/senior-data-engineer-ms-fabric-integrations/04410-0013558936-usen) | Robert Half | Seattle, WA | 2026-12-30 |
| [Jr It Security Engineer](https://www.roberthalf.com/us/en/job/bensalem-pa/jr-it-security-engineer/03720-0013559070-usen) | Robert Half | Bensalem, PA | 2026-12-30 |
| [Data Engineer](https://www.roberthalf.com/us/en/job/bridgewater-nj/data-engineer/02720-0013525415-usen) | Robert Half | Bridgewater, NJ | 2026-12-30 |
| [Java Developer](https://jobs.getcrg.com/jobs/16890) | CRG | Charlotte, North Carolina | 2026-12-30 |
| [Insectary Technician. Research Scientist](https://bhsg.com/jobs/job/545645_1798662677-insectary-technician-research-scientist-dover-delaware/) | Beacon Hill | — | 2026-12-30 |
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
