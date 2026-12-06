# CRM Verification Daily Update Report

A self-contained HTML tool for building CCSI/CRM critical-risk verification reports from Forwood platform data exports (Kinross Tasiast).

## Live version

Once GitHub Pages is enabled for this repository (Settings → Pages → Deploy from branch → `main` / root), the tool will be available at:

```
https://salemhmeine-cyber.github.io/crm-verification-daily-update-report/
```

## What it does

- Loads a Forwood verification-list export and links each verifier to a department.
- Builds a Non-Compliance table matched against the action-plan list, filtered to each action's own Start Date.
- Produces summary KPI cards, filters by department/risk/location/date, and "copy as table/image" export tools.

## Files

- `index.html` — the application (open directly in a browser, no installation needed).
- `CRM Verification Daily Update Report.html` — identical copy, kept for a friendlier download filename.

## Updating

Everything (layout, logic, built-in team/user directory) lives inside the single HTML file — edit it directly and commit.
