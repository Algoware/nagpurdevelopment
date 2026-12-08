# Nagpur Development Tracker

A one-page tracker of development projects announced in and around Nagpur: approvals, land allotments, investments, foundation stones and progress updates, each with its cost, location, status and source link.

**Live site:** https://algoware.github.io/nagpurdevelopment/

Conceptualised by **Yash Gandhi, Algoware Techworks**. All information is gathered from publicly posted news articles and public posts by official accounts; each item links to its source. This is not an official government source.

## How it works

- `index.html` – the page (map, timeline, totals and table). Uses [d3](https://d3js.org) from jsDelivr; no build step.
- `data/projects.json` – one row per announcement. The page reads it on load.
- `data/meta.json` – the snapshot date (`updated`) and the start of the period shown (`period_start`).

The "last 30 days" grouping is worked out from `meta.updated`, so updating the data and that date is all a refresh needs.

### Row fields

| Field | Meaning |
|---|---|
| `id` | Unique kebab-case id |
| `date`, `date_note` | Announcement date (YYYY-MM-DD) and a note such as "Approximate" or "Scheduled" |
| `title`, `short`, `summary` | Headline, short name used in the totals, one or two sentences |
| `sector`, `area`, `lat`, `lon` | Sector, place name and approximate position (`null` if region-wide) |
| `cost_cr`, `cost_note` | Cost in ₹ crore as reported (`null` if not reported) and any caveat |
| `bucket` | `committed`, `announced`, `pipeline`, `upcoming`, `progress`, `completed`, `part of another`, `statewide` or `none`. Only `committed`, `pipeline` and `announced` feed the totals. |
| `status`, `agency` | Current status and the body responsible |
| `source_name`, `source_url` | Where it was reported |

Figures are as reported in the news; where reports differ, the lower figure is used and the range noted.

## Preview locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```
