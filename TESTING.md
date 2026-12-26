# QA / Test Notes

## Checks completed

- `node --check assets/js/site.js` — passed (no JavaScript syntax errors).
- Static HTML audit across all seven pages — passed (no missing local page or asset references).
- In-page and cross-page anchor audit — passed.
- Required site files checked — passed (`README.md`, favicon, `robots.txt`, `sitemap.xml`, CSS and JavaScript).

## Not verified in this build environment

- Full interactive browser QA (theme persistence, language switching, responsive visual review, work filters/search, mobile menu/tab bar, and form interactions). The available Chromium runtime blocked navigation to both local HTTP and file URLs with `ERR_BLOCKED_BY_ADMINISTRATOR`, so a real browser session could not be completed here. These controls are implemented in the source and should be checked in VS Code Live Server before launch.
- External Unsplash image and Google Fonts availability in the visitor's network.
- A live contact submission. The form is configured for `mailto` by default; a real delivery test needs the owner's email app. Direct web submission requires a valid form-service endpoint in `assets/js/site.js`.
- Production domain / SEO verification. Replace `example.com` in `robots.txt`, `sitemap.xml`, and the configuration before deployment.
