# Provenance: Florida 2025, Special Session B

This repo is the archive of one finished legislative session: **Florida 2025, Special Session B**
(OpenStates session id `2025B`, from 2025-01-27). It holds only that session's folder:

    country:us/state:fl/sessions/2025B/

| | |
|---|---|
| Bills | 2 |
| Bills with roll-call votes | 2 |
| Roll-call votes | 7 |
| Bill actions | 56 |
| Bills with extracted text | 2 |
| Checked against | The Florida Senate's bill list for the session (`flsenate.gov/Session/Bills/2025B?chamber=both`, 2027-01-01 09:12 UTC): 2 bills, the same numbers as here |
| Seeded | no: Govbot held no earlier copy of this session |
| Scraped | once, 2027-01-01 02:38 to 03:30 UTC, on Govbot's home runner (Ida): OpenStates' `fl` scraper, image `openstates/scrapers` `sha256:af966b4fc09667fc80a9d884a11a052e40a4e85faea0d306861017635fd439d0`; run [53076962125](https://github.com/govbot-archive/fl-2025b-scraper/actions/runs/53076962125) |
| Raw scrape | [`govbot-archive/fl-2025b-scraper`](https://github.com/govbot-archive/fl-2025b-scraper) @ [`c312b913`](https://github.com/govbot-archive/fl-2025b-scraper/tree/c312b913703fd14118682429c49cfb665f93c18e) |
| Formatted | right after, on a GitHub-hosted runner, by Govbot's formatter (`actions/format` at [`379da4b58`](https://github.com/chihacknight/govbot/tree/379da4b58ce629bd5b1e35edf1042418eaaa4f22)): run [53082528639](https://github.com/govbot-archive/fl-2025b/actions/runs/53082528639) |
| Text extracted | right after that: run [53082570606](https://github.com/govbot-archive/fl-2025b/actions/runs/53082570606); the bill versions (one file each) and their text are in `refs/govbot/files` @ `7c7a4aa6` |
| Documents fetched | 2027-01-01 09:56 to 09:59 UTC, on Ida: the documents the bills list and the roll calls' records, as Florida sent them (40 document files and 7 roll-call records), added to `refs/govbot/files` @ `ca505292` with a list of them, `documents-fetched.jsonl`. Their text was not extracted. |
| Moved here | 2027-01-01: this repo from `govbot-data/fl-2025b`, the scraper repo from `govbot-openstates-scrapers/fl-2025b-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a manual pair ([chihacknight/govbot#648](https://github.com/chihacknight/govbot/pull/648));
  `jurisdictions.py apply` created `govbot-openstates-scrapers/fl-2025b-scraper` and `govbot-data/fl-2025b`.
- The scraper ran once, on Govbot's home runner (Ida), the state's runner: earlier full Florida runs outlasted
  GitHub's 6-hour job limit. It read Florida's legislature sites directly.
- Florida's site rate-limited the run (HTTP 429) on the session's bill list. The scraper stopped after 6 retries, was started a second time in the same run, and then read the whole list, so both bills are here.
- The formatter built this repo from that one scrape, and the extract-text workflow read each bill version.
  `first_seen` says when Govbot saw an item (2027-01-01 for everything here), not when it happened: every
  action and vote carries its own date.
- Later on 2027-01-01, the documents the bills list and the roll calls' records were fetched as Florida sent them, in case a link
  stops working, and added to `refs/govbot/files` (see Documents fetched above).
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
