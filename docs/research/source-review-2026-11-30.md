# Source review — November 30, 2026

This review starts from `ec33916`, the current `origin/main` when work began, and incorporates the existing Firefox update in [PR #23](https://github.com/danahmadi/whosflyingoversf/pull/23), commit `0540829`. The local checkout was 35 commits behind and was fast-forwarded before edits. Existing published records and the Firefox research audit were preserved.

## Sighting evidence

- **Firefox, November 2026:** imported the two undated Firefox reports and local brand logo already researched in repository commit [`0540829`](https://github.com/danahmadi/whosflyingoversf/commit/0540829) on `cursor/research-update-firefox-sf-42b1`. [Mozilla CMO John Solomon's original LinkedIn account](https://www.linkedin.com/posts/johnsolo_unless-you-live-under-a-rock-you-know-that-activity-7529208833991180289-Ve1u) was independently reopened and confirms an airplane banner over SF during Ignite week, without a single flight day. [Mozilla's November 17 blog](https://blog.mozilla.org/en/mozilla/has-microsoft-wronged-you/) corroborates the SF campaign but does not itself mention an airplane. The [eyewitness X photo report](https://x.com/bjblyth/status/2125101953986244675) remains attributed to the prior repository review; X could not be reopened in this pass. Neither source is turned into a dated sighting.
- [Onescreen's Parloa campaign account](https://www.linkedin.com/posts/onescreen-ai_onescreen-ooh-dreamforce-activity-7514409128623046656-QqGO): the campaign agency confirms aerial banners over San Francisco during Dreamforce. Added an undated report and a Parloa brand record. The retrospective post does not establish a single flight day or exact wording on the airborne banner. Publication time from the activity ID: October 9, 2026, 12:39 PT. [Parloa's website](https://www.parloa.com/) supports the customer-service software description.
- [DIVY SHAH's Apify account](https://www.linkedin.com/posts/divyshah2102_marketing-boldmarketing-apify-activity-7478639910502051840-T8cr): a firsthand sighting from Salesforce Tower, with no stated flight date. Added an undated report. Search results display July 3 UTC; the activity ID resolves to July 2, 2026, 19:45 PT. Neither is treated as a flight date.
- [IBTimes' Artisan report](https://www.ibtimes.co.uk/ai-job-cuts-artisan-campaign-san-francisco-1794414): the article explicitly dates the flight to April 29. Corrected publication to April 30 at 01:55 PT, from the byline's 09:55 BST, and added author Jim Manzon. The flight date stays April 29.
- [November 20 Reddit report](https://www.reddit.com/r/bayarea/comments/1y2iyqu/did_anyone_see_a_large_black_rectangular_object/): the original observer describes Highway 101 near Redwood City, about 12:30 PM. Other commenters identify a towed billboard. Logged as outside SF, without a verified advertiser. A search snippet mentioning “gravity” could not be corroborated in the opened thread and was not used to identify a brand.

There are still **43 dated brand-days**, with the latest confirmed dated SF report on **October 21, 2026**. Four additions increase undated reports from six to ten, including the November Firefox campaign; they do not change spending, fuel or carbon scenarios or create aircraft-to-advertiser assignments.

The publication metadata was also checked against 89 X snowflake timestamps and 14 LinkedIn activity IDs, converted to America/Los_Angeles. Seven older LinkedIn publication times were incorrect, mostly by seven hours; these were corrected and individually logged in `data/audit.csv`. None changed a publication day, flight date, location or confidence. This is a metadata check, not independent verification of those posts' content.

## Search coverage and limits

Reviewed indexed web, Reddit and LinkedIn results for recent SF banner aircraft and blimps, using post-October-14 and November queries. Brand queries included Monaco, Apify, Artisan, Hyperbound, Parloa, Firefox and Gravity. Searches included “banner plane”, “plane banner”, “San Francisco”, “SF”, and month/date bounds. Web search and Exa surfaced the original sources listed above.

No new confirmed dated SF report after October 21 was found in the available results. Direct X latest search for November 10–30 redirected to sign-in, so this was **not an exhaustive X scan**. Search indexing and source access are incomplete; a missing report does not mean no flight happened. GitHub issue search for this repository returned no issues. Email submissions were not reviewed.

This is a catch-up review and targeted correction of sources, not a fresh independent verification of every historical social post. Existing X evidence and prior audit decisions remain attributed to their earlier reviews.

## Flight archive coverage

Reviewed all 20 daily `planes-readsb-prod-0` UTC archives from **November 10–29** in [adsb.lol's 2026 history](https://github.com/adsblol/globe_history_2026). The search included all seven aircraft in `scripts/detect.py`, including N4388A, and found 15 trace files. Trace sections were scanned across the split archive assets; adjacent UTC traces were combined and samples deduplicated before running the existing detector. [The machine-readable review](adsb-review-2026-11-30.json) records every release, asset URL and trace SHA-256.

No new qualifying SF track was found, so the archive retains **92 tracks**. The two November 10 candidates match the existing N5832J and N4388A records, with one correction: N4388A's return-flight coverage after UTC midnight increases stored `airborne_hours` from **3.90 to 4.35**. Its **2.71 hours over SF**, mapped route and other fields are unchanged. This field is excluded from public estimates. The partial November 9 candidate was not allowed to replace the existing full-day record. N5832J's November 24 trace had no positions inside the SF bounding box.

| UTC archive dates | Trace files for tracked aircraft |
| --- | ---: |
| November 10 | 3 |
| November 11, 15, 16, 22, 24, 28 | 1 each |
| November 19–21 | 2 each |
| November 12–14, 17–18, 23, 25–27, 29 | 0 |

The UTC window covers **November 9 at 16:00 through November 29 at 16:00 PT**, including all of November 10–28 PT. The November 30 UTC release returned 404 at the final check, so this review does not cover the rest of November 29 PT or any of November 30 PT. Only the seven known registrations were searched; anonymous TIS-B identifiers, other aircraft and other archive variants were not covered. Missing tracks do not establish that no flight occurred, and the track pattern does not identify an advertiser. No Firefox or other brand was assigned to a track from a campaign-week reference.

## Vendor and price references

The six publicly listed operator/broker service pages were reviewed:

| Reference | Result |
| --- | --- |
| [FlyVerto](https://flyverto.com/), [pricing](https://flyverto.com/pricing), [quote terms](https://flyverto.com/how-quotes-work) | Still describes a broker coordinating independent operators, with written itemized quotes and operator acceptance. Updated evidence date. |
| [Aerial Advertising Services](https://aerialadservices.com/) | Still lists Livermore and Bay Area service. Service-page review does not independently confirm registration records or campaign assignments. |
| [FlySigns SF](https://www.flysigns.com/op-san-francisco.php) | Page lists Hayward operations but carries a 2016 footer. Its undated printed-banner rates should not be presented as current quotes. Changed to HTTPS and clarified that limitation. |
| [SoCal Skywriting](https://socalskywriting.com/services/) | Still lists a Bay Area banner-towing base and FlySigns contact details. |
| [Van Wagner SF](https://www.vanwagneraerial.com/aerial-advertising-san-francisco/) | Still markets SF aerial banners and related formats. |
| [Blue Line Media](https://www.bluelinemedia.com/aerial-airplane-banner-skywriting-advertising) | Still includes San Francisco–Oakland–Hayward in its markets. |

[Aerial Messages' rate table](https://www.aerialmessages.com/commercial-advertising-rates/) still supports the published examples: $2,550 for two hours and $935/hour at 100 hours. These are published provider packages, not a quote for an SF flight. Availability was not confirmed with operators. No inquiries were sent. The Buoyant Aero record is excluded from the booking page and was not reverified in this pass.

## Update workflow corrections

- `scripts/get.sh` now imports the detector's aircraft list instead of maintaining a separate six-aircraft list that omitted N4388A.
- The method page now acknowledges relayed tracks without usable altitude, matching the existing detector behavior.
- The README now correctly describes the existing per-brand scenarios rather than claiming the site never publishes them.
- The homepage and method page show the source-review date separately from the latest sighting date and link to this report.

## Validation

The static build, data validation, 17 Python tests, 14 JavaScript tests and downloader shell syntax check passed after the source changes and airborne-time correction. All 103 public ID-derived publication timestamps were checked after correction; all 106 baseline source records retained their flight dates, location, confidence and brand, and no duplicate evidence URLs were added. All 20 archive manifests and 15 extracted trace checksums were verified, and the final detector run confirmed no additional tracks. A local tar fixture also verified that the downloader extracts N4388A and an existing tracked aircraft while excluding an unrelated registration. The browser preview displayed the review date separately and correctly kept Parloa in the undated section and out of calendar counts.

## Supplementary cloud review — November 30, 2026

The authenticated GitHub connector resolved main to `10e72f309311729c199c3cd82e85bcfdc8f5fff4` (merged PR #24). An open-issue/PR search returned no results. Supplemental indexed searches covered November 23–30 for SF banner planes, aerial billboards and blimps, including Reddit, LinkedIn and X-indexed results. The already-audited Redwood City Reddit thread resurfaced, including a comment mentioning Gravity, but this does not establish a dated SF sighting or a verified advertiser assignment; no new records are added. Direct original-source re-verification was not completed in this supplementary pass. No email or operator outreach occurred.

The GitHub contents response for `data/flights.json` returned its blob SHA but no content. No additional archive extraction or detector run was completed, and neither the source review checkpoint nor the existing flight coverage cutoff (November 29, 16:00 PT) is advanced. No dataset or generated site files are changed by this documentation-only addendum. The prior review's validation results above are historical, not new test results for this addendum.

## Cloud blob verification — November 30, 2026, 13:24 PT

Main resolved to `cb9a0be15619b782b49b145c26f6c10517a1cd86`. Authenticated Git Blobs retrieval of `aa06c46338989b890b3b0470525b754cd60cd6ab` returned 4,356,860 UTF-8 bytes; the complete JSON array parsed to 92 records and 219,420 track coordinate entries. SHA-256 was not independently computed. No tracks changed.

Indexed web/news/social searches for November 23–30 yielded no additional verified SF sighting. Reopened the already-audited [Redwood City thread](https://www.reddit.com/r/bayarea/comments/1y2iyqu/did_anyone_see_a_large_black_rectangular_object/): original text confirms November 20 outside SF, with no readable advertiser established. A [LinkedIn profile search result](https://in.linkedin.com/in/jaykothari06) mentions a Runware banner in SF but the profile returned HTTP 429 on opening; original post, flight date and image remain unverified. Audit-only lead, not a sighting. No open PRs or issues found. No vendor changes or outreach. X original-source coverage remains incomplete.

The November 30 UTC release API and tag page could not be accessed by the web fetcher; this does not establish a fresh 404 or release absence. No archive processed or detector rerun. Retain November 29 16:00 PT cutoff (full days through November 28), 43 dated brand-days, ten undated reports and October 21 latest confirmed dated sighting. No checkpoint advancement or generated output changes. New CI results must be checked separately.
