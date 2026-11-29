# Provenance: New Hampshire 2025 Regular Session

This repo is the archive of one finished legislative session: **New Hampshire 2025 Regular Session**
(OpenStates session id `2025`, 2025-01-08 to 2025-06-30). It holds only that session's folder:

    country:us/state:nh/sessions/2025/

| | |
|---|---|
| Bills | 1,072 |
| Files | 2,338 |
| Bills with roll-call votes | 195 |
| OpenStates' count when copied | 1,078 (API 2026-11-28) |
| Source | the raw history: [`govbot-history/nh-legislation-scraper`](https://github.com/govbot-history/nh-legislation-scraper) |
| Source commit | [`206bb0dd772b70a78819a0ea54a34005faf850d8`](https://github.com/govbot-history/nh-legislation-scraper/tree/206bb0dd772b70a78819a0ea54a34005faf850d8) (2025-12-04T21:33:15+00:00) |
| Built on | 2026-11-29 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/nh/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`27ee8a42253c2d55c18ce97b36779dc29caac2fa`](https://github.com/chihacknight/govbot/tree/27ee8a42253c2d55c18ce97b36779dc29caac2fa)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (148 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
