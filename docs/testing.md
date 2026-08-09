# Testing

## Completed checks

Testing was performed against the final local source on August 9, 2026.

| Area | Actual result |
|---|---|
| Static structure | Passed: titles, descriptions, landmarks, unique IDs, internal anchors, local assets, alt attributes and required files |
| JavaScript syntax | Passed with Node syntax checking |
| Responsive matrix | Passed at 320×568, 360×800, 375×667, 390×844, 412×915, 768×1024, 1024×768, 1280×720, 1366×768, 1440×900 and 1920×1080; no horizontal overflow remained after fixes |
| Interaction | Passed: mobile navigation and validated contact preparation |
| Forms | Required fields, email format and honest “nothing was sent” status verified where applicable |
| Images | Local files resolved; browser reported no failed image loads |
| Console | No browser warnings or errors on the tested page |
| Screenshots | Captured desktop, mobile, tablet, feature-section and full-page desktop evidence |
| Browser | Passed in the Codex in-app Chromium browser |

## Accessibility review

Semantic landmarks, a single page heading, labelled controls, visible focus treatment, keyboard-operable navigation and controls, Escape handling, focus restoration, reduced-motion support and meaningful link text were checked. Automated Lighthouse/axe packages were not installed, so no numeric score is reported.

## Browser limitations

Firefox and WebKit executables were not available in the bundled environment. Safari hardware testing is unavailable on Windows. Standards-based HTML/CSS/JavaScript and reduced-motion fallbacks are used, but those browsers are recorded as not device-tested rather than claimed as passed.

## Portfolio refinement — August 9, 2026

The published-project section was retested after its editorial-grid redesign. All nine cards render without horizontal overflow or missing assets. The All, Web experiences and AI & creative tech filters return 9, 5 and 4 cards respectively; mobile navigation and browser-console checks passed.

The gallery was subsequently refined into three responsive editorial posters. At 768px the lead poster spans the row at approximately 689×323px and the supporting posters form two 336×350px columns; at 390px all three become 343×280px single-column panels. Both layouts passed horizontal-overflow, missing-asset and console checks.
