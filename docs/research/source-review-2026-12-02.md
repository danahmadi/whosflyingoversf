# Source and flight review — December 2, 2026

Baseline main: `9ebc6e0dee318075e2423f8e8ca750ce61931b7b`. This report separates the source-review date from the flight coverage boundary and the latest confirmed sighting.

## Sources

- Added one **undated Firmable report** based on [Kwan Suh's original LinkedIn post](https://www.linkedin.com/posts/kwan-suh_someone-in-a-meeting-said-what-if-we-just-activity-7508662168423145473-cwS9). The post says a Firmable banner was currently flying over San Francisco, but is marked edited, so its flight date cannot be established solely from the publication timestamp. The LinkedIn activity ID gives September 23, 2026 at 16:02 Pacific; it is recorded as publication time, not flight time. The embedded image was not inspected. No exact banner wording or aircraft is assigned. [Firmable's website](https://firmable.ai/) supports its sales intelligence description. The original URL was absent from baseline sightings and audit.
- A [third-party Gravity job listing](https://app.jobrona.com/job/01a23507-0c9a-7b30-85be-36079a376df9) reproduces text describing an SF banner-plane campaign. The employer's original posting was not located in this review, and neither date nor aircraft is established. It remains an audited lead rather than a published sighting or identification of the [Redwood City report](https://www.reddit.com/r/bayarea/comments/1y2iyqu/did_anyone_see_a_large_black_rectangular_object/).
- [Open PR #31](https://github.com/danahmadi/whosflyingoversf/pull/31) separately proposes a Supergood sighting and a partial December 1 N2792P route. The original X post could not be opened here, and it was not duplicated. [Open PR #29](https://github.com/danahmadi/whosflyingoversf/pull/29) separately proposes Runware sightings. Neither PR is merged as part of this review.
- Searches of indexed web, news, Reddit and LinkedIn covered November 23 through December 2, overlapping the November 30 source review by seven days. Search and direct social access are incomplete; direct X access failed. GitHub issue search returned no issues. No email submissions were reviewed and no outreach was sent. Vendor and price references were not changed; the last full public vendor review was November 30.

This review retains the existing source evidence and estimates. The site now has **43 dated brand-days and 11 undated reports**; the latest confirmed dated sighting remains **October 21, 2026**. No aircraft-to-advertiser link was added.

## Flight archive

The [December 1 UTC release](https://github.com/adsblol/globe_history_2026/releases/tag/v2026.12.01-planes-readsb-prod-0) was fetched in both listed parts and scanned for all seven detector registrations. Two trace files were extracted, N2792P and N97413. The previous UTC archive contained no matching files. The existing detector merged and deduplicated absolute sample timestamps and found one **partial** December 1 Pacific N2792P candidate, 13:39–15:59, with 2.34 observed hours over SF. It reaches the UTC archive boundary, so no new route is published until the adjacent archive can complete the Pacific day. This is not an advertiser identification.

The December 2 UTC release API returned 404. The reviewed coverage boundary is **December 1, 2026 at 16:00 Pacific, exclusive**; November 30 is the last complete Pacific day. The [machine-readable manifest](adsb-review-2026-12-02.json) records asset URLs, extracted trace checksums, detector hash and limitations. Missing releases or traces and the selected-aircraft list cannot establish that no flights occurred.

## Dataset and validation

The current full flight blob `ccf73230a2df28aeb5b6721ae8fd0f05e316c8e6` was fetched via the authenticated Git Blobs API and parsed in full: **4,443,326 bytes; 95 records; 223,758 track coordinates**. A pinned cloud checkout reproduced the Git blob ID and SHA-256 `085b37a9088e5b87cedc4ae322e42568190162d4219744e9e542aba9724d27cb`. All existing flight records were preserved. All existing sighting rows were retained and no duplicate source URLs were found.

The static build, 17 Python tests, and 14 JavaScript tests passed on the cloud checkout after the Firmable addition. No flight tracks were added or corrected.
