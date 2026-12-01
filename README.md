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
### 🆕 16 new roles this update · 2949 tracked total · updated `2026-12-01T15:14:24+00:00`

| Firm | New roles |
| --- | ---: |
| Compunnel | 11 |
| Robert Half | 3 |
| Apex Systems | 2 |

| Role | Firm | Location | Found |
| --- | --- | --- | --- |
| [AI Engineer/Developer](https://www.apexsystems.com/job/3060680_usa/ai-engineerdeveloper) | Apex Systems | Richmond, VA | 2026-12-01 |
| [AI Security Engineer](https://www.apexsystems.com/job/3060704_usa/ai-security-engineer) | Apex Systems | Hoover, AL | 2026-12-01 |
| [Sr Security Engineer](https://www.roberthalf.com/us/en/job/st-paul-mn/sr-security-engineer/02310-0013542461-usen) | Robert Half | St. Paul, 02310 | 2026-12-01 |
| [Firmware Engineer](https://www.roberthalf.com/us/en/job/brookfield-wi/firmware-engineer/04600-0013541677-usen) | Robert Half | Brookfield, 04600 | 2026-12-01 |
| [Software Developer](https://www.roberthalf.com/us/en/job/norton-shores-mi/software-developer/02220-0013515862-usen) | Robert Half | Norton Shores, 02220 | 2026-12-01 |
| [Full Stack Engineer](https://jobs.compunnel.com/jobs/6203939) | Compunnel | Westlake, Texas, United States | 2026-12-01 |
| [DevOps Engineer](https://jobs.compunnel.com/jobs/6205948) | Compunnel | Irving, Texas, United States | 2026-12-01 |
| [Software Architect II](https://jobs.compunnel.com/jobs/6222879) | Compunnel | Atlanta, Georgia, United States | 2026-12-01 |
| [Duck Creek Billing Developer](https://jobs.compunnel.com/jobs/6204646) | Compunnel | Irvine, California, United States | 2026-12-01 |
| [Senior Microsoft Fabric Data Engineer/Lead/SME/Architect](https://jobs.compunnel.com/jobs/6206020) | Compunnel | Montvale, New Jersey, United States | 2026-12-01 |
| [Senior Data Engineer](https://jobs.compunnel.com/jobs/6207180) | Compunnel | Parsippany, New Jersey, United States | 2026-12-01 |
| [Senior Data Engineer](https://jobs.compunnel.com/jobs/6227613) | Compunnel | Des Plaines, Illinois, United States | 2026-12-01 |
| [Database Developer](https://jobs.compunnel.com/jobs/6207651) | Compunnel | Durham, North Carolina, United States | 2026-12-01 |
| [Senior Android Developer](https://jobs.compunnel.com/jobs/6207506) | Compunnel | Irving, Texas, United States | 2026-12-01 |
| [Data Engineer](https://jobs.compunnel.com/jobs/6207035) | Compunnel | Westlake, Texas, United States | 2026-12-01 |
| [Senior Frontend Developer](https://jobs.compunnel.com/jobs/6273062) | Compunnel | Issaquah, Washington, United States | 2026-12-01 |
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
