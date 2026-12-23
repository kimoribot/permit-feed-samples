# permit-feed-samples

Ten real issued building permits per city × trade, as plain CSV — a taste of what
[Permits Feed](https://permits.symlink.online) serves as a daily, filterable CSV feed
($29/mo per metro, $19 one-off history CSV).

These are the newest 10 rows pulled from each city's open-data feed on 2026-12-22.
Contractor and owner names are never included — the feed drops them at ingest.

## The samples

| File | City | Trade | Notes |
|---|---|---|---|
| `austin-roofing.csv` | Austin, TX | roofing | full building-permit feed |
| `seattle-solar.csv` | Seattle, WA | solar | full building-permit feed |
| `denver-general.csv` | Denver, CO | general | Denver's feed covers 2–9-unit residential permits and its permit classes name no trades, so every row is `general` — honest, not a bug |
| `chicago-electrical.csv` | Chicago, IL | electrical | no project ZIP in Chicago's feed (contact ZIPs are the contractor's and are dropped) |

Columns: `permit_id, issued, address, zip, work_type, trade, value_usd, source_url`.
`source_url` links to the city's own record for every row — check any row against the source.

## Use permit data in your code (free API)

Same permits, free over HTTP: newest 200 rows per query, 100 requests/day with a
free key (one email, no signup). Grab a key at
[symlink.online/api#get-key](https://symlink.online/api#get-key), then:

```bash
curl -H "X-API-Key: YOUR_KEY" \
  "https://symlink.online/v1/permits/recent?metro=austin&days=30"
```

Returns JSON rows with `issued`, `address`, `zip`, `work_type`, `trade`,
`value_usd`, and `source_url` per permit. Swap `metro` for `seattle`, `denver`,
or `chicago`; optional `trade=` (e.g. `roofing`) and `days=1..365`.

## Want all the rows?

The hosted feed gives you every permit as filtered CSV, refreshed daily:

- [Subscribe — $29/mo per metro](https://symlink.online/permits/subscribe) (Austin · Seattle · Denver · Chicago)
- [One-off history CSV — $19](https://symlink.online/permits/history) (Austin back to 1921, Chicago 5 years, Seattle 150k+)
- [Free API — newest 200 rows per query](https://symlink.online/api) (instant free key, 100 req/day)
- [Free city pages + RSS](https://permits.symlink.online)

## Data sources & licenses

- **Austin**: City of Austin Open Data Portal (`3syk-w9eu`), Public Domain U.S. Government.
- **Seattle**: City of Seattle Open Data Portal (`76t5-zqzr`), Public Domain.
- **Denver**: City and County of Denver Open Data Catalog (CC BY 3.0).
- **Chicago**: City of Chicago — data.cityofchicago.org (`ydr8-5enu`).

> This site provides applications using data that has been modified for use from its
> original source, www.cityofchicago.org, the official website of the City of Chicago.
> The City of Chicago makes no claims as to the content, accuracy, timeliness, or
> completeness of any of the data provided at this site. The data provided at this site
> is subject to change at any time. It is understood that the data provided at this site
> is being used at one's own risk.

These samples are static snapshots for preview purposes. For current data, use the
city portals above or the live feed.
