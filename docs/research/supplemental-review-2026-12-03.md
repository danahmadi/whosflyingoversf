# Supplemental review — December 3, 2026

Baseline main: `1d5f6539591639d5580f7e5823ae11af8eb915e7`. The complete authenticated Git blob `a12293a60060ef49d84dae4db0171723b7299514` for `data/flights.json` contains 4,480,437 bytes, 96 records and 225,625 track coordinates. Cloud checkout verified the Git blob and SHA-256 `3172edbbe6ccac20637548ce50124dcba95f3dd9ab2ff55576bd4e7f29918b81`. The existing build reports 47 dated brand-days and 11 undated reports.

## Source review

The user's Reddit share redirected to [this thread](https://www.reddit.com/r/sanfrancisco/comments/1ybd5kc/i_hate_this_plane/). The canonical page and JSON returned 403 in the cloud and could not be retrieved by search. Its text, image, date, location and advertiser remain unverified; the lead is recorded in `data/audit.csv` without a new public sighting. Retry original evidence. Direct X access also remains limited. Searches of indexed web, news, Reddit and LinkedIn covered November 25 through December 3. Existing Gravity and Redwood City leads reappeared; no new advertiser or flight day was independently established. GitHub issue and open PR searches returned no issues or open PRs at the initial check. No operator outreach or email-submission review occurred. The full vendor reference review was November 30; no vendor or price reference was changed in this pass.

Because the user-supplied source could not be read, the source-review checkpoint remains December 2.

## Flight archive status

Both parts of the December 1 and December 2 UTC archives were downloaded at the published sizes and scanned for the seven registrations in the detector. Adjacent traces were combined and absolute timestamps deduplicated by the existing detector. The [manifest](adsb-review-2026-12-03.json) records asset URLs, trace SHA-256 values and the detector version.

The existing December 1 N2792P route was truncated at the UTC boundary. The combined traces extend its SF endpoint from **15:59 to 16:01 Pacific**, observed SF time from **2.34 to 2.37 hours**, and total airborne time from **3.16 to 3.90 hours**; the route grows from 1,867 to 1,886 points. No new qualifying track was found. A corrected full dataset and generated site file were prepared and tested in the cloud, preserving the other 95 records. The authenticated GitHub file write for the 4.48 MB flight file timed out; a Git blob creation retry also failed when the connector runtime was replaced. The correction is **not committed** and must be retried. No advertiser can be assigned from the track.

The December 2 UTC scan gives an observed archive window ending **December 2 at 16:00 Pacific, exclusive**, with December 1 the last complete Pacific day. The December 3 UTC release API returned 404. Because the correction is not published, retain the previous committed checkpoint of **December 1 at 16:00 Pacific, exclusive**, and retry the overlap. Selected registrations and missing releases do not establish that no flights occurred.

## Validation

The build, 17 Python tests and 14 JavaScript tests passed in the cloud with the proposed correction. A separate validation passed for the audit entry. The PR contains the audit entry and review documentation only; the flight correction remains uncommitted.
