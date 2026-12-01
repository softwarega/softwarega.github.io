# Foundry B1 — integration validation

**Date:** 2026-12-01 · **Issue:** #1 · **PR:** #8. Base production source `a52554cda5f15cdcbced0dadb250778c2cab60e0`; refinement source `4a169d4ee0a531a2c6cccc6d718b72a1d6ced9e4`. Tested source tree `0203254de64d52415b797d74e6a63dab0cc6d28f` (includes final assets and integrated HTML/CSS; documentation added afterwards, no change to tested runtime).

## Method and evidence boundary

Nine baseline website files were reconstructed from exact connector reads and verified with Git blob SHA-1 against main. No clone/network access from the local execution environment. Candidate constructed from that baseline and checked against the GitHub tree: 23/23 web/assets file blobs matched (including unchanged merge-art.svg and props-art.svg and both PNGs). CairoSVG, Pillow, XML parsing and connected component test used for SVG/raster. Chromium 144.0.7559.96 via Playwright headless. Local HTTP navigation was attempted, but Chromium returned ERR_BLOCKED_BY_ADMINISTRATOR; do not bypass the policy or call this a browser visit to production. Render tests were performed using page.set_content with the same HTML, exact CSS inlined and original image bytes as data URIs, with favicon link removed in the render harness only. Static route checks resolve root-relative paths, files and fragment IDs using the candidate tree. They do not prove HTTP or live cross-page navigation. Render harness substitutions are not committed to site.

## Results

| Test | Result |
|---|---|
| Baseline SHA match | 9/9 PASS |
| Local candidate vs GitHub web/asset blobs | 23/23 PASS |
| SVG masters | 12/12 parsed and rasterized with content within canvas |
| Symbol raster: dark/light/mono white/mono black × 16,24,32,48,64 px | 20/20 PASS, three 8-connected alpha regions at threshold >=128 |
| PNG exports | 2/2 PASS: exact 512×512 / 1024×1024, alpha extrema 0…255, identical RGBA pixels to CairoSVG original after lossless indexed compression |
| Baseline DOM rendering, 4 pages × 5 widths | 20/20 PASS |
| Candidate DOM rendering, 4 pages × 5 widths | 20/20 PASS: scrollWidth <= viewport, no broken images/JS console errors in harness, two accessible brand links per page |
| Internal path/fragment occurrences (including CSS, icons, images) | 66/66 PASS by static file resolution |
| Keyboard on candidate at 390 px, each page | 4/4 PASS: first Tab skip-to-content with solid outline, second Tab named brand link |
| Selected computed contrast checks | 7/7 PASS (below) |
| Visual review of actual home screenshots | PASS, desktop 1440 × 900 and mobile 390 × 844; comparison evidence supplied separately |
| Full browser HTTP navigation / native browser favicon | BLOCKED (local HTTP restricted) |
| Real Android device, Firefox/Safari, screen reader, full WCAG/zoom and production | NOT RUN; coordinate #6 and post-merge check |
| Trademark registral/figurative similarity | NOT RUN; open-web screening inconclusive, see identity guide |

Viewport width matrix: 320, 390, 768, 1024, 1440 CSS px, deviceScaleFactor 1, reduced-motion set; heights 844 for mobile, 900 otherwise. Pages: /, /games/merge-turrets-defense/, /legal/, /404.html. All baseline and candidate page renders passed at all widths, no horizontal overflow measured.

| Selected computed contrast pair | Ratio | Required |
|---|---:|---:|
| Body text on background | 15.81 | 4.5 |
| Navigation on header | 8.69 | 4.5 |
| Primary button text | 10.56 | 4.5 |
| Card secondary text | 7.36 | 4.5 |
| Secondary border on dark background | 4.53 | 3 |
| Primary button hover text | 13.77 | 4.5 |
| Header focus outline | 10.64 | 3 |

Additional endpoint checks for elevated background #293348: text 11.47, muted 6.30, accent 7.66, focus 7.72, control outline 3.28. Warm mode surface #302B2A: muted 6.96, warm sand 11.03, focus 8.52. Decorative line not treated as required control outline. These checks cover selected roles, not a certification of WCAG 2.2 AA.

## Exact artifact checks

| File | Git blob SHA |
|---|---|
| index.html | 59d55473a2663764d409964bb28eb02c5e235d50 |
| games/merge-turrets-defense/index.html | 887fbf9d9535e254439086b9a69689ab468327a4 |
| legal/index.html | 219549fcc11c88d3449afcd46aad9f37b535e5f6 |
| 404.html | d6c9e810544c0f6c2e38f5a29b063e828db47e43 |
| assets/site.css | fdd805d217c45671e609b0d54b2b1f90e591c2dc |
| assets/studio-art.svg | 4901470c2a9ee9b774c700cbdd7734aaed2e2ead |
| assets/favicon.svg | c29dab62140fd4b4305b6380919284399701991e |
| assets/brand/symbol-dark.svg | cf7c36e0c2a1d1dd4cc94628b779955228320cf0 |
| assets/brand/lockup-horizontal-dark.svg | 3e9bbdfc5be8687ce34bb72dbc275c731d6a81f5 |
| assets/brand/symbol-512.png | d0b260bbf5d471d60ebae714bb653715c7ce991f |
| assets/brand/symbol-1024.png | 1f1ddcb440da34678505aa49de877a408a1cc0eb |
| assets/merge-art.svg (unchanged) | 107cc0ff234d2d0040a2902229553fcc71f08847 |
| assets/props-art.svg (unchanged) | e9bb4c7c77f063954ce947b37f419984acf12484 |

PNG SHA-256: 512 `f059c3beef27231f67e0f974e803623f8c355b58839aa0e4aae028eab50b5643`; 1024 `20a6e052445c56c47c5c6a29a6ffc03a739da76921f79ece0a8a8b142159d0aa`.

Actual screenshots of locally rendered home (before and after, combined without altering render content, labels added) are provided to owner in conversation; not committed as binaries. Screenshot comparison SHA-256:
- softwarega-foundry-desktop-comparison.png: b41292398bf1378feed1c05720fd1c179bf7ae06f1b578069d67ff30d4e36bd6
- softwarega-foundry-mobile-comparison.png: 8cfdaf968c5b880b89e0efb81f55b729da862ed9e881de2bbaf5a2af1f365c44
- softwarega-foundry-logo-variants.png: 5d20fed9b53959524f1fe0b0370ee5cd96ca09060f8c3f075dac0804b9134f0c

## Reproduction / remaining review

Check out the PR branch and use the exact candidate SHA/tree above; serve from root with python -m http.server 8000 on an authorized workstation. Compare main and candidate at the matrix widths; verify all hrefs and anchors including keyboard skip link activation, no network/console errors, actual browser favicon, image load, zoom/reflow, footer links and correct 404 route. Test Safari/Firefox and a physical mobile device when available. Run broader QA under #6 and record actual results. The local headless-render results above are useful evidence but not a replacement for live browser navigation. Before authorized merge, complete or explicitly address the brand similarity review and accept design/web candidate. After merge check GitHub Pages Actions SHA/status, HTTPS, actual deployed routes and visuals. No merge or issue closure has been performed. No changes to the game repository, product names, package IDs, legal wording, contact or product art.

## Rollout addendum — 01 December 2026

The owner reported a preliminary name search with partial matches (not the full name), reported as expired, and authorized continuation. See the [brand guide](../README.md#8-owner-reported-screening-and-rollout-decision--01-december-2026). The search is owner-reported, not independently verified, and does not resolve figurative clearance. The tested implementation remains unchanged. The prior blocked HTTP/native-favicon check is not upgraded to PASS; proceed with the reversible website rollout, then check the exact deployed version and public routes. Keep issue #1 open for any unverified acceptance criteria and coordinate broader browser/device regression with #6. No game release or trademark registration is authorized. This addendum is a pre-merge decision record, not evidence that merge or deployment has already happened.
