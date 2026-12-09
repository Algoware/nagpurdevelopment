# Nagpur Development Tracker

A static page that tracks development announcements for Nagpur: what was announced, where, its cost and status, and the news source. Live at https://algoware.github.io/nagpurdevelopment/ (GitHub Pages, served from `main`).

## Data: a public Google Sheet
All records live in the Google Sheet "Nagpur Development Tracker – Records"
(ID `1iZZHBm-yjsOikr_9i3O_uKGMCBakeTdJ4tFPOU5hxS8`, anyone with the link can view):
https://docs.google.com/spreadsheets/d/1iZZHBm-yjsOikr_9i3O_uKGMCBakeTdJ4tFPOU5hxS8/edit
- `records` tab: one row per announcement, columns id, date, date_note, title, short, sector, area, lat, lon, cost_cr, cost_note, bucket, status, agency, summary, source_name, source_url. `bucket` (committed / announced / pipeline) decides which total a cost counts toward.
- `settings` tab: `last_checked` (shown as "updated" on the page) and `updated_by`.

To add or change a record, edit the sheet. No commit or deploy is needed: the page reads the sheet as CSV every time it loads and works out the 6-month window (rolling, from today's date), the 30-day window, totals, map and timeline itself.

## Files
- `index.html`: the whole page (Leaflet map, d3 timeline, table, summary tiles). `SHEET_ID` near the top of the script points at the sheet.
- `data/projects.json`, `data/meta.json`: an old snapshot used only if the sheet can't be reached. Not kept up to date.

## Rules
- Every row needs a public `source_url` (news article or official post). No unsourced figures.
- Keep the footer credit: "Conceptualised by Yash Gandhi, Algoware Techworks. All information is gathered from publicly posted news articles and official public posts; each item links to its source."
- Coordinates are approximate area locations, not exact sites.

## Daily update
A cloud scheduled task (trig_01N5sSj1hu1fQUtYmDnCo83L) runs every day at 6:00 AM IST. It searches the previous day's Nagpur announcements and writes new or changed rows straight into the sheet (Google Sheets connector), and sets `last_checked`. It does not commit to the repo unless the sheet can't be written, in which case it commits `data/pending/<date>.json` for someone to copy in.
