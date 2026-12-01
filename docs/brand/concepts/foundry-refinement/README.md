# Foundry — refinement after direction selection

**Issue:** #1 · **PR:** #8 · **Historical refinement evidence.** B1 and palette subsequently approved by the owner; see [current guide](../../README.md) and [integration validation](../../qa/FOUNDry-B1-validation.md). Original decision-stage text below is preserved as history.

## Decision and scope

The owner selected **B — Foundry** and explicitly requested further refinement. This records the chosen direction (layered geometry, amber / slate palette), not permission to replace production branding or close Gate A. The original boards remain historical candidates. No change to game names, game artwork, legal documents, public contact, HTML, CSS, favicon or deployment.

## Two refinements

![Foundry comparison](foundry-comparison.svg)

- **B1 / Sculpted — recommended:** preserves the original stepped silhouette; upper/middle/lower widths 40 / 48 / 32 units, one common 1:2 diagonal slope, equal vertical separation of 8 units wherever adjacent shapes overlap in x, and two lower bands with 8-unit vertical thickness. Extents x=8…56, y=6…58; centered on the 64×64 canvas. Warmer top plane with lighter supporting planes. Retains the asymmetric widths that distinguish the original from a regular layers icon.
- **B2 / Modular:** uniform width 48 units across all three layers; 1:2 diagonals, 8-unit vertical separation and band thickness, centered extents x=8…56, y=4…60. More uniform, larger visual mass, but closer to common layer symbols. Keep as an alternative rather than replacing the selected direction arbitrarily.

Both marks are editable, standalone SVG paths, no font dependence in the symbol, no embedded third-party assets: [B1 source](b1-sculpted.svg), [B2 source](b2-modular.svg). The comparison includes dark and light lockups and one-color marks. Wordmarks use system-ui / Arial preview text; exact typography and outline export require verification after approval. No font files added.

## Palette and website application

Preserve the selected B palette:

| Role | Color |
|---|---|
| Background | #151A24 |
| Surface | #202838 |
| Primary amber / action | #FFBC7A |
| Supporting mark / cream | #FFE0B6 |
| Text | #F2F4F7 |
| Muted text | #ABB8CD |
| Focus | #8CD4F3 |
| Control outline | #74839A |
| Light background | #FBF5ED |
| Light text | #2D2924 |
| Light mark primary / secondary | #8A4B18 / #6E5035 |

Primary button uses dark text (#151A24) on amber, not white. Retain the previously calculated palette pairs from the Gate A audit (no palette values changed). All actual UI states require component-level contrast tests after integration. Do not recolor the game's or asset pack's imagery.

![Foundry website application study](foundry-web-preview.svg)

This image is a composition study, **not a rendered screenshot or an implemented page**. It shows the intended hierarchy of mark, navigation, headlines and call-to-action, not a decision to change layout or replace the abstract illustration. Propose a restrained amber accent, slate surfaces, and existing system font stack; avoid using amber for long body copy or using brand colors to represent status alone. Site copy and structure remain English.

## Small-size validation — actual rasterization of the paths

CairoSVG 2.8.2 and Pillow 12.3.0, transparent raster at 16, 24, 32, 48, 64 pixels. Tested the original geometry from the selected Foundry board and the two exact standalone candidate SVGs; used the same viewBox and colors, alpha threshold >=128, 8-connected foreground components. Desired result: three disconnected foreground regions representing the planes. The counts below are sorted component pixel areas. This is a geometry/separation test, not a claim of readability under all browser renderers.

| Size | Original areas | B1 areas | B2 areas |
|---:|---|---|---|
| 16 px | 40, 32 — FAIL (2) | 24, 24, 16 — PASS | 36, 24, 24 — PASS |
| 24 px | 70, 61, 26 — PASS | 60, 58, 38 — PASS | 80, 54, 54 — PASS |
| 32 px | 128, 105, 53 — PASS | 100, 96, 64 — PASS | 144, 96, 96 — PASS |
| 48 px | 282, 239, 119 — PASS | 224, 216, 144 — PASS | 324, 216, 216 — PASS |
| 64 px | 504, 418, 206 — PASS | 400, 384, 256 — PASS | 576, 384, 384 — PASS |

Inspected the raster samples including 16 px enlarged with nearest-neighbor on a slate background. Original lower layers can visually join at that size; both refinements retain separation under the test method. Neither introduces extra contours or strokes. B1: SHA-256 `011c2fbfef6fa5db1bdf83516131008871f40194b5a4a21d10500f9c47a401b8`; B2: `34f30735f46936c0b9b0614afe32dd4c9408e8e37903f6d32ffeba173fdc4b13`. To reproduce, render the specified source SVG into an RGBA PNG at each size via CairoSVG svg2png, threshold the alpha channel at 128, then count connected components with horizontal, vertical and diagonal adjacency. Original test used identical geometry but normalized standalone SVG wrapper. No product or browser QA claimed. Further test monochrome, icon masks, real favicon and devices after approval.

## Next decision and integration guard

Approve B1 or B2 (or request geometric/color adjustments). Recommendation B1 to preserve Foundry's stepped character. Do not treat selecting B as approving final mark or legal clearance. Prior to commercial adoption, check relevant figurative and denominative marks (TMview / EUIPO, INPI Portugal, WIPO); layered geometric motifs are common. No new legal availability claim is made by this refinement. After explicit approval, centralize the chosen mark, build lockups/monochrome/favicon and transparent PNG exports, update tokens and brand usage guide, adapt only studio art if necessary, test actual pages at desktop/mobile sizes, and submit the implementation in the same PR for review. No merging, production deployment, or closure without the required approvals.
