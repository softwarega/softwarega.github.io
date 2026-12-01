# SoftwareGA Studio — official website

Public informational website for SoftwareGA Studio, hosted on GitHub Pages at https://softwarega.github.io/.

## Structure

- `index.html` — studio, games, 3D assets and contact information.
- `games/merge-turrets-defense/index.html` — game design overview and development status.
- `legal/index.html` — product-policy publication status, **not** a privacy policy or terms.
- `404.html` — custom not-found page.
- `assets/` — shared CSS and original illustrative SVGs; no external frontend dependencies.
- `assets/brand/` — Foundry B1 editable SVG masters and transparent PNG exports.
- `docs/brand/README.md` — approved design direction, identity usage and export guide; integration/release status and QA limitations are documented there.

The site uses no JavaScript, remote fonts, analytics scripts, advertising scripts or forms. Artwork is illustrative, not a screenshot or final product render. The Foundry B1 design and palette are owner-approved and authorized for integration through PR #8. The owner reported a preliminary name search; full trademark/figurative review and live browser validation remain separate checks. See the brand guide and QA record. No public release date, store listing or unconfirmed business contact is asserted.

## Publish and preview

GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root).
For local preview, run `python -m http.server 8000` from the repository root, then open http://localhost:8000/. Serve from the root because internal links are root-relative.

## Before product release

- Replace illustrative artwork with approved images and screenshots.
- Confirm dedicated public support and business contact details.
- Publish product-specific privacy policy and terms after verifying the actual SDKs, processing, legal identity and applicable requirements. Do not submit the status page to Play Console as a privacy policy.
- Confirm store URLs, product status, trademark screening and final identity deployment.
- Verify navigation, keyboard accessibility, responsive layouts and deployed pages in real browsers.
- Keep the site informational; no checkout or direct payment processing.

Game description is based on the project's current approved design (REV11 CORR1); it describes planned features, not a claim of release readiness. No game repository changes are made here.
