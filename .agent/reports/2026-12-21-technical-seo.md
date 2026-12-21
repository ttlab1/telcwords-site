# 2026-12-21 · technical-seo run (weekly)

## Live checks
- Direct web fetches (deploy-check.txt, sitemap.xml) refused again: PROVENANCE_REQUIRED (unanswered permission prompt).
- WebSearch-link route (allowed_domains telcwords.com) returned `/` and `/telc-b2-vocabulary.html`; fetched both BEFORE this run's push:
  - Home link list has "telc B1 exam format" and "How many words per level" → the 12-17 (`f8bd6db`) and 12-18 (`82070ea`) pushes
    are deployed.
  - B2 list footer contains links to how-many-german-words-per-level.html and telc-b1-exam-format.html → 12-18 footer change deployed.
  - The two new pages themselves were not fetchable (not in search results; direct fetch blocked).
- After the push (`42b41f1`, ~09:50 UTC, fetched ~1 min later): B2 page serves and renders its H1. The fetch tool strips `<style>`,
  so the CSS change itself cannot be seen this way, and deploy-check.txt could not be fetched. **This push is not proven live.**
  Owner check: https://telcwords.com/deploy-check.txt should read `2026-12-21T09:49:29Z deploy probe: technical-seo run`.

## Audited (repo: 16 HTML pages + config)
- §4 script on all 16 pages: one title, description ≤160, self canonical, og:url, one H1, lang="en", viewport, GA4, OG/Twitter incl.
  og:image, JSON-LD parses, no heading skips, no duplicate ids, html.parser balance, no broken internal links/anchors, no absolute
  internal links, every page in the sitemap. Titles and descriptions unique. **No failures.**
- Structured data: index WebSite + WebApplication; level lists BreadcrumbList + FAQPage + ItemList (count only); guides and the two
  new pages BreadcrumbList + FAQPage + Article; start and B1 topics BreadcrumbList + FAQPage. Every FAQ question is visible on its page.
  Note: Article on the articles guide and the tips guide has no `datePublished` (recommended, not required). Both pages existed before
  the repo (2026-11-16 initial import), so the real date is unknown → left out rather than invented.
- sitemap.xml: 16 URLs = 16 pages, well-formed. robots.txt allows all + sitemap. .htaccess unchanged (www/http → https 301, .agent 403).
- Internal links: every page has 15 inbound links (all other pages). No orphans.
- Local Chromium at 320/375/1200 px, all 16 pages: no horizontal overflow, no JS errors, layout shift 0, no unlabeled inputs or
  buttons, no `<img>` elements (og-image.png 99 KB). Fonts: preconnect + `display=swap` (only render-blocking resource).
- Contrast: one failure on landing pages (below, fixed). index.html game screen: tagline 3.71, level descriptions / "XP" 3.35, B1 badge
  4.07 — game UI, not touched (hard rule 2.1); proposal below.
- Tap targets: footer links 22 px tall (16 per page), breadcrumb links 15 px. They passed WCAG 2.5.8 only through the spacing exception;
  small for thumbs.

## Changed (commit `42b41f1`)
- 15 landing pages (all except index.html): `footer a` gets `padding:4px 0` (margin-bottom 6px → 2px, so row spacing stays similar),
  `.crumbs a` gets `display:inline-block;padding:4px 0`. Re-measured: no link or button under 24 px tall outside running text.
- how-many-german-words-per-level.html: `.btn` ("Start the test") background/border var(--ac) #8b5cf6 → #7c3aed (white text 4.23 → ≥4.5:1).
- No text, title, description, H1 or structured-data change. index.html, robots.txt, .htaccess untouched.
- sitemap.xml lastmod 2026-12-21 for the 15 changed pages (`/` stays 2026-12-18). deploy-check.txt = 2026-12-21T09:49:29Z.
- Re-ran §4 script and browser checks after the change: clean.

## Not done / open
- http→https 301 check and file-deletion probe: need direct live fetches (blocked); WebFetch also upgrades http to https itself.
- Windsor.ai still not used in this agent's remit; the paused reads remain the owner's item from 12-15.
- Proposals for the owner (game code, not changed): viewport `user-scalable=no`; game-screen text colours below 4.5:1 (#6868a0-like
  greys on the home/level screen → #9a9ac4 as on the landing pages).
- Owner: permanent fetch allow rule for telcwords.com in scheduled runs; Bing Webmaster Tools.
