# Supplemental review — December 3, 2026

Baseline main: `1d5f6539591639d5580f7e5823ae11af8eb915e7`. The complete authenticated Git blob `a12293a60060ef49d84dae4db0171723b7299514` for `data/flights.json` contains 4,480,437 bytes, 96 records and 225,625 track coordinates. Cloud checkout verified the Git blob and SHA-256 `3172edbbe6ccac20637548ce50124dcba95f3dd9ab2ff55576bd4e7f29918b81`. The existing build reports 47 dated brand-days and 11 undated reports.

## Source review

The user's Reddit share redirected to [this thread](https://www.reddit.com/r/sanfrancisco/comments/1ybd5kc/i_hate_this_plane/). The canonical page and JSON returned 403 in the cloud and could not be retrieved by search. Its text, image, date, location and advertiser remain unverified; the lead is recorded in `data/audit.csv` without a new public sighting. Retry original evidence. Direct X access also remains limited. Searches of indexed web, news, Reddit and LinkedIn covered November 25 through December 3. Existing Gravity and Redwood City leads reappeared; no new advertiser or flight day was independently established. GitHub issue and open PR searches returned no issues or open PRs at the initial check. No operator outreach or email-submission review occurred. The full vendor reference review was November 30; no vendor or price reference was changed in this pass.

Because the user-supplied source could not be read, the source-review checkpoint remains December 2.

## Flight archive status

The December 2 UTC release API returned 200 with two assets (2,000,000,000 and 1,571,304,448 bytes). The December 3 UTC release returned 404. Extraction of the December 1 and 2 UTC archives is in progress; this report does not yet advance the previously committed coverage boundary of December 1 at 16:00 Pacific, exclusive. Missing releases or matching traces do not establish that no flights occurred.

## Validation

On the unchanged main checkout, the site build, 17 Python tests and 14 JavaScript tests passed. The only proposed data change is an audit entry for the inaccessible Reddit lead; no sighting or track has been added or corrected.
