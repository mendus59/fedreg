# Executive Examiner (retired)

Executive Examiner collected presidential documents from the [Federal Register API](https://www.federalregister.gov/developers/documentation/api/v1)
every hour (executive orders, proclamations, memoranda, determinations and notices) and listed each executive order
with its publication date, a link to the official PDF and a summary from Kagi's Universal Summarizer. It was served at
www.executiveexaminer.com.

**It was retired on 2026-11-30 and replaced by [IsThisNormal](https://hownormalisthis.com/)**
([source](https://github.com/mendus59/is_this_normal)), which covers every presidential document type plus laws and
Supreme Court rulings, with plain-language summaries, search and filters, and citation checks.

- www.executiveexaminer.com now redirects to IsThisNormal (`index.html`).
- The hourly fetch workflow has been removed and the repository is archived.
- The collected data is kept for reference: `json_objects/` (one JSON file per document) and `logs/` (lists of the
  files by document type). Summaries stopped after 2026-04-09, when the summarizer calls began failing.

## What's here

| Path | What it is |
| --- | --- |
| `federal_register_api.py` | Fetched new presidential documents for a date and saved them (`python federal_register_api.py YYYY-MM-DD KAGI_API_KEY`) |
| `PresidentialDocument.py` | One document: fields from the API, plus the Kagi summary |
| `json_objects/`, `logs/` | The saved documents and per-type file lists |
| `index.html` | The redirect page now served at www.executiveexaminer.com |

