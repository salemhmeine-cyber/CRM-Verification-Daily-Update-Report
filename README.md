# CRM Verification Daily Update Report

A self-contained HTML tool for building CCSI/CRM critical-risk verification reports from Forwood platform data exports (Kinross Tasiast).

## Live version

https://salemhmeine-cyber.github.io/CRM-Verification-Daily-Update-Report/

(Use the link exactly as written, including capital letters.)

## What it does

- Loads a Forwood verification-list export and links each verifier to a department.
- Builds a Non-Compliance table matched against the action-plan list, filtered to each action's own Start Date.
- Produces summary KPI cards, filters by department/risk/location/date, and "copy as table/image" export tools.

## Files

- `index.html` - the application (open directly in a browser, no installation needed).

## Updating

Everything (layout, logic, built-in team/user directory) lives inside the single HTML file - edit it directly and commit.
