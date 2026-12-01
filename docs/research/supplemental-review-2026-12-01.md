# Supplemental source and archive review — December 1, 2026

Baseline: main `64c5c5e6998cf555247191b015531c1ad0b3167c`. [PR #29](https://github.com/danahmadi/whosflyingoversf/pull/29) independently proposes Runware records and reports a November 30 archive check; its proposed results are not part of main and its claims have not been independently verified in this review. [PR #26](https://github.com/danahmadi/whosflyingoversf/pull/26) remains open.

## Dataset

Fetched the current blob `ccf73230a2df28aeb5b6721ae8fd0f05e316c8e6` through the authenticated Git Blobs API and parsed its complete JSON array: **4,443,326 bytes, 95 flight records, 223,758 track coordinates**. A checkout at the same main SHA yielded SHA-256 `085b37a9088e5b87cedc4ae322e42568190162d4219744e9e542aba9724d27cb`. The build reported **43 dated brand-days and 10 undated reports**. No sighting or flight data were changed in this supplementary review.

## Source research

- [Firmable, Kwan Suh](https://www.linkedin.com/posts/kwan-suh_someone-in-a-meeting-said-what-if-we-just-activity-7508662168423145473-cwS9): the original public post states a Firmable banner was currently flying over San Francisco. Its LinkedIn activity ID decodes to September 23, 2026 at 16:02 Pacific (23:02 UTC); this is publication time. It is a potential dated report, but the post is marked edited and the embedded image was not inspected. Retain as a research lead pending the normal sighting and audit update; no exact banner wording or aircraft is inferred. This URL was absent from baseline sightings and audit.
- Indexed searches spanning November 23–December 1 across web, Reddit and LinkedIn resurfaced the [Redwood City report](https://www.reddit.com/r/bayarea/comments/1y2iyqu/did_anyone_see_a_large_black_rectangular_object/), already audited outside SF, and older Firefox campaign coverage. A commenter mentions “gravity,” but the relation to the original observation and SF is not established.
- [PR #29's Runware LinkedIn source](https://www.linkedin.com/posts/vkansanen_good-morning-san-francisco-runware-activity-7508272047891021824-LIVH) was reopened as text. The post mentions Runware and San Francisco; its image was not inspected here. Its proposed X source could not be opened in this environment. No duplicate Runware entries were made.
- X direct retrieval failed; a LinkedIn profile result returned HTTP 999. Search indexing and direct social access are incomplete. No email submissions or operator outreach were undertaken. No vendor or price references were changed; the full prior public vendor review was November 30.

## Archive status

The [November 30 UTC release](https://github.com/adsblol/globe_history_2026/releases/tag/v2026.11.30-planes-readsb-prod-0) exists and its GitHub release API lists two parts: `v2026.11.30-planes-readsb-prod-0.tar.aa` (2,000,000,000 bytes) and `v2026.11.30-planes-readsb-prod-0.tar.ab` (1,476,247,552 bytes). The December 1 UTC release API returned HTTP 404 on December 1. A 404 is an unavailable release, not evidence of no flights. Both parts were downloaded at their listed sizes and scanned together with a streaming tar reader for the seven detector registrations. No matching trace files were found. The previously reviewed November 29 UTC archive also had none, so there were no adjacent-day samples to combine or deduplicate. The detector was invoked on the empty input and exited with its expected no-traces error without modifying output. The [manifest](adsb-review-2026-12-01.json) records the asset URLs, detector version and result. This extends reviewed UTC archives through November 30 and the coverage boundary to **November 30, 2026 16:00 Pacific, exclusive**; November 29 is the last complete Pacific day. The remainder of November 30 requires the December 1 UTC archive. Selected registrations cannot establish all flights.

## Validation

On the unchanged baseline cloud checkout, `python3 scripts/build_all.py`, `python3 -m unittest discover -s tests -v` (17 tests), and `node --test tests/*.cjs` (14 tests) passed. No data or generated pages changed. The source-review checkpoint is not advanced. The flight-coverage boundary is advanced only for the archive actually scanned; no flight data changed.
