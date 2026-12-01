# SoftwareGA Studio — Foundry B1 identity guide

**Version:** 1.0 · 01 December 2026  
**Authority:** Owner approved Foundry B1 / Sculpted and its palette, and authorized preparation of masters, identity guide and web integration. [Issue #1](https://github.com/softwarega/softwarega.github.io/issues/1) · [PR #8](https://github.com/softwarega/softwarega.github.io/pull/8). Design selection is approved. The owner subsequently reported a name search and authorized continuation of the website rollout. This is not trademark clearance; registry/figurative review and deployed-site verification remain separate.

## 1. Identity

The exact studio name is **SoftwareGA Studio**. Foundry represents creation through stacked geometric planes, not a specific game genre. The mark is independent of every product name, logo, icon and art direction. Do not imply incorporation, trademark registration, or a release date. Public website copy remains English.

Approved geometry: Foundry B1 / Sculpted, three planar shapes on a 64 × 64 coordinate grid. Upper, middle and lower widths are 40, 48 and 32 units; 1:2 diagonal slope; three separate foreground regions. Preserve the silhouette and the approved amber/cream assignment. Never replace B1 with the rejected initial or B2 alternatives. The canonical symbol is [symbol-dark.svg](../../assets/brand/symbol-dark.svg). The original exploration remains historical in [concepts](concepts/README.md).

## 2. Master asset library

All SVGs have editable vector paths and no embedded external dependencies. The outlined wordmark is identical in every color variant. SVG is the source of truth; raster is an export.

| Asset | Dark backgrounds | Light backgrounds | Monochrome |
|---|---|---|---|
| Horizontal signature, 256 × 72 | [Dark](../../assets/brand/lockup-horizontal-dark.svg) | [Light](../../assets/brand/lockup-horizontal-light.svg) | [White](../../assets/brand/lockup-horizontal-mono-white.svg) · [Black](../../assets/brand/lockup-horizontal-mono-black.svg) |
| Stacked signature, 208 × 144 | [Dark](../../assets/brand/lockup-stacked-dark.svg) | [Light](../../assets/brand/lockup-stacked-light.svg) | [White](../../assets/brand/lockup-stacked-mono-white.svg) · [Black](../../assets/brand/lockup-stacked-mono-black.svg) |
| Standalone symbol, 64 × 64 | [Dark](../../assets/brand/symbol-dark.svg) | [Light](../../assets/brand/symbol-light.svg) | [White](../../assets/brand/symbol-mono-white.svg) · [Black](../../assets/brand/symbol-mono-black.svg) |

- [512 × 512 transparent PNG](../../assets/brand/symbol-512.png) and [1024 × 1024 transparent PNG](../../assets/brand/symbol-1024.png): approved dark-background colorway; use appropriate backing color, not an arbitrary light background. These are studio mark exports, **not Android game icons**. Follow each platform's actual avatar/icon specifications.
- [Favicon](../../assets/favicon.svg): same geometry with slate backing and rounded container for browser contrast, not an alternative logo.
- [Studio hero art](../../assets/studio-art.svg): decorative application of the canonical mark with construction grid. It is not a product screenshot or alternate master.

## 3. Palette

| Role | Token / color | Use |
|---|---|---|
| Deep Slate | `--bg` #151A24 | Main dark canvas, on-amber text |
| Graphite Blue | `--panel` #202838 | Cards and surfaces |
| Foundry Amber | `--accent` #FFBC7A | First plane, headings, primary actions |
| Warm Sand | `--accent-hover`, `--warm` #FFE0B6 | Two lower planes, hover, selective emphasis |
| Cloud White | `--text` #F2F4F7 | Primary text |
| Steel Grey | `--muted` #ABB8CD | Secondary text |
| Sky Blue | `--focus` #8CD4F3 | Visible keyboard focus |
| Control outline | `--control` #74839A | Interactive borders |
| Elevated slate | `--panel2` #293348 | Derived gradient/surface color |
| Decorative divider | `--line` #394457 | Derived non-interactive separators |
| Warm mode surface | #302B2A | Derived background for Endless card, not game art |
| Light canvas | #FBF5ED | Light-background signature |
| Light text | #2D2924 | Light-background wordmark |
| Light primary / supporting mark | #8A4B18 / #6E5035 | Light variant only |

The derived neutral colors are implementation choices to support the approved palette, not a change to the approved primary colors. Use dark text on amber; white on amber is not the primary button treatment. Do not make amber a dominant background or body-copy color. Meaningful states have text labels, not just color. Do not use decorative divider as a required control outline. Preserve each product's original imagery and palette.

## 4. Typography and reproduction

Website: retain system stack `system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`; use existing responsive type scales and 1.6 body line-height. The brand signature uses outlined Inter 4.001 Bold for SoftwareGA (29-unit em, -0.65 unit tracking) and Medium for STUDIO (11-unit em, 3.8-unit tracking) derived from the same modern sans-serif concept; contours rounded to 0.01 SVG units. This locks visual appearance without downloading a font at runtime. The outlined SVG is the editable vector master; it is not live editable text. To change text, recreate from licensed local Inter and preserve the approved proportions, then obtain approval. Do not substitute fonts within distributed signatures.

Font source: [Inter Project](https://github.com/rsms/inter), copyright 2016–2023 The Inter Project Authors; installed Inter 4.001, git-9221beed3. The local package copyright was checked (SIL Open Font License 1.1 and Apache-2.0 notices). The outlined wordmark is artwork created using the font; no font files or font software are distributed or embedded. [Inter license](https://github.com/rsms/inter/blob/master/LICENSE.txt). No third-party logo or downloaded illustration was traced. Do not represent this as legal clearance.

## 5. Usage

- Keep at least 8 units of clear space around the 64-unit symbol, proportional to its displayed size; for lockups keep external clear space of at least one eighth of the symbol's rendered grid height. Do not crop the supplied viewBox to eliminate protective space without checking context.
- Prefer horizontal signature at 212 CSS px wide (web implementation); proposed minimum 200 CSS px for readability of STUDIO. Use stacked at 208 CSS px where space permits or standalone symbol below that. Ordinary standalone minimum 24 CSS px; favicon may render at 16 px (geometry separation verified, visual device inspection pending).
- Always use the correct light/dark or monochrome variant. Avoid stretching, rotating, adding gradients/strokes/shadows, changing layer spacing, applying the amber mark directly to low-contrast or busy imagery, or treating product art as studio identity.
- Use the exact master at every header/footer. The link's accessible name is SoftwareGA Studio home; its image has empty alt to avoid duplicate speech. If used as a standalone meaningful image, use appropriate alt text.
- Preserve the 64 × 64 canvas and transparency when exporting PNG; export at 512 or 1024 exactly. Use SVG export in Inkscape or CairoSVG with the requested size (e.g. `cairosvg assets/brand/symbol-dark.svg -o symbol-512.png -W 512 -H 512`). The delivered PNGs were rendered by CairoSVG, encoded as an indexed PNG with transparency and losslessly optimized; RGBA pixels verified identical to the raster source. Do not use lossy JPEG for transparent marks.
- Do not use an app store badge or create a product icon using this symbol without evaluating the product and current platform requirements.

## 6. Integration and maintenance

The four existing HTML pages reference a shared horizontal SVG in both header and footer. CSS roles are in assets/site.css; the browser theme color and favicon match Foundry. The studio hero was adapted to the approved visual direction without changing the layout or content. Existing URLs, game copy, conceptual-art disclaimers, policy-status disclaimer and game/asset art remain intact. No JavaScript, remote fonts, frameworks, analytics or new hosting dependencies.

When changing any master, update its related variants and favicon; compare SVG geometry, export sizes and alpha, verify contrast on actual UI, run desktop/mobile checks and record a new revision. See [integration QA and pending checks](qa/FOUNDry-B1-validation.md). Review the exact candidate before an authorized merge and verify deployment from main afterwards. Preserve explicit limits and pending checks in the issue; website rollout does not establish legal clearance or full browser QA.

## 7. Trademark screening and limits

Visual identity approval is not trademark clearance. The 01 December 2026 open-web queries ("SoftwareGA Studio" excluding own GitHub/web; "SoftwareGA" trademark/marca software) returned no clear exact-name conflicting game studio in the retrieved results, but the result set was sparse and included irrelevant matches. This is inconclusive, not a comprehensive search. The layered motif is common and requires a figurative comparison. Official search instructions reviewed:
- [EUIPO availability](https://www.euipo.europa.eu/pt/trade-marks/before-applying/availability) and [TMview](https://www.tmdn.org/tmview/advancedSearch.html).
- [INPI Portugal — trademark search](https://servicosonline.inpi.pt/pesquisas/main/marcas.jsp?lang=EN).
- [WIPO — check availability](https://www.wipo.int/en/web/madrid-system/check-availability) and [Global Brand Database image search instructions](https://www.wipo.int/en/web/global-brand-database/faqs_branddb).

Before commercial adoption, search the official registries by name, variants (SoftwareGA, Software GA, SoftwareGA Studio), phonetic similarity and image (symbol and lockup; color and one-color). Scope by Portugal/EU and intended markets and relevant actual goods/services, assess active earlier rights and related classes; record query, date, scope, result IDs and review. Exact name alone does not rule out similarity. The interactive registry search and image upload have not been completed in this environment. No registration application, domain purchase, fees or declaration of availability. Keep the legal assessment separate from the website implementation and obtain competent review if necessary.

## 8. Owner-reported screening and rollout decision — 01 December 2026

The owner reported searching the studio name and finding some partial matches in the word Software, but not the complete name, and reported that those matches had expired. The owner authorized continuation of the website work. The exact registry, search terms, classes, territories, result IDs, status dates and figurative search evidence were not provided or independently checked; this is a report by the owner, not a verified search result. Do not infer availability, a right to register the mark, or absence of other earlier rights. Retain the full denominative/phonetic/figurative review before commercial expansion or trademark filing as appropriate. For the informational site, proceed with the approved identity and reversible PR rollout; record actual GitHub Pages and browser verification separately. No registration, expense, or product identity change is authorized by this decision.
