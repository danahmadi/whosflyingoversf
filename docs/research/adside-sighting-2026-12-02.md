# Adside sighting follow-up — December 4, 2026

Scope: one December 2 SF sighting; this is not a full source or flight-archive refresh. Baseline main: `39c3eb71d2609c1c7b450424376c77adc1770733`.

## Evidence and confidence

- [Canonical Reddit post](https://www.reddit.com/r/sanfrancisco/comments/1ybd5kc/i_hate_this_plane/) is readable through web retrieval. Author `lionateme` names `flyadside.ai`, describes circles above UCSF, and links a banner-plane photo. This supersedes the access limitation recorded in audit row 216; follow-up row 217 preserves that history.
- Reader Dan separately confirms the flight date was **December 2, 2026**. The sighting date does not depend on a tail number or a correlated track.
- Reader-supplied visual confirmation identifies mirrored `flyadside.ai` lettering in the post's reverse-side banner photo. `banner_text` records that wording. Confidence is **high** for the photo-based named sighting and Dan's date confirmation, following the clear-banner-photo rule in CONTRIBUTING.md; this is not confidence in an aircraft match. The exact publication date/time and photo time have not been verified and are left blank rather than treating a relative page age as a timestamp.
- [FlyAdside's official site](https://flyadside.ai/) supports the factual brand description: AI agents for managing paid advertising. No logo is copied.

## Separate aircraft lead

The author's [replay link](https://globe.adsb.fi/?replay=2026-12-02-18:00&icao=~2b0b8e&lat=37.787&lon=-122.387&zoom=11.1) starts at December 2 18:00 UTC / 10:00 Pacific. That is a replay start, not an exact observation time. `~2b0b8e` is an unverified aircraft/track lead; no registration, track correlation or aircraft assignment is asserted. Reader-supplied ADS-B Exchange screenshots show a different anonymous non-ICAO key, `~2B19B3`, with no callsign, loops near UCSF Mission Bay / Chase Center and a later highlighted segment toward the East Bay. Keep these two keys as separate uncorrelated leads. Phone-clock readings of 2:18 and 2:23 do not establish an exact photo timestamp. No registration is inferred, no screenshot is republished, and no flight data is changed. The Monaco recollection adds no separate dated sighting, and comments about intended audiences are not evidence of targeting.

## Publication status

Source-only draft: the selected Mac is unavailable and this turn exposes no environment reconnect tool. The required Python regeneration, test commands and rendered preview review have not been run here. Generated `site/` output is intentionally not claimed current; do not merge until the existing checks pass.

Resume on the existing PR branch with:

```sh
python3 scripts/build_all.py
python3 -m unittest discover -s tests -v
node --test tests/*.cjs
```

Commit the generated output, review the preview and confirm one Adside brand-day on December 2 with unconfirmed aircraft/track. GitHub Actions, build scripts, flight data and the broader source-review checkpoint remain unchanged. The only publication blocker here is the execution environment, not missing aircraft evidence.
