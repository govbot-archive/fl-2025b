# Florida legislature: 2025, Special Session B (2025B)

**A finished legislative session, archived.** From 2025-01-27 (OpenStates' dates); its actions run from 2025-01-27 to 2025-07-17.
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped once by Govbot on 2027-01-01, after the session had ended, then archived.
It was `govbot-data/fl-2025b` until it moved here. Govbot held no earlier copy of this session.
Nothing here is scraped again. Corrections are made as visible commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrape it was built from | [govbot-archive/fl-2025b-scraper](https://github.com/govbot-archive/fl-2025b-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- No bill is missing. On 2027-01-01 the Florida Senate's bill list for 2025B had 2 bills, and both are here, with the same numbers. Every bill has actions and its versions' text.
- Text was read only from the bill versions. The documents the bills list and the roll calls' records are kept as Florida sent them (see below), without extracted text.
- In `substance.jsonl`, the amendment summary, committee report and fiscal note parts are marked `unsure` on 2 bills; the state statutes part is marked `unsure` on 2 bills.
- 3 of the 7 roll calls have the same yeas and nays as the count in their bill's actions. The others (the committee votes and an amendment vote) have no count there, so they were not checked. Whether any roll call is missing was not checked against Florida's site.
- In the extracted text, words a bill deletes are not marked, and text read from a PDF can be garbled. Check the original before quoting.

## Layout
`country:us/state:fl/sessions/2025B/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first saw it (2027-01-01 here, the one scrape).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `substance.jsonl`: what the bill says, part by part, and where each part came from

The bill versions as Florida published them (one format each, a PDF or a web page), and the text read
from them, are in `refs/govbot/files`, not on `main`, so a clone stays small. One file:
`https://raw.githubusercontent.com/govbot-archive/fl-2025b/ca505292d52eb7ffe404476b2fc68ed70a52cc78/<path>`, where `<path>` is the
`original.path` of a line in `substance.jsonl` or the `path` of a line in `documents-fetched.jsonl`. All of them:
`git fetch --depth 1 origin refs/govbot/files:refs/govbot/files`, then `git show refs/govbot/files:<path>`.

The documents the bills list and the roll calls' records are there too, as Florida sent them: 40 files for the 26
documents (24 amendments and 2 analyses; each amendment as a PDF, 14 also as a web page) and 7 roll calls' records (4 PDFs and 3 web pages).
They were fetched on 2027-01-01, after the scrape, because a link can stop working. Each is listed in
`country:us/state:fl/sessions/2025B/documents-fetched.jsonl` there, with its URL, when it was fetched, the HTTP status and its sha256.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
