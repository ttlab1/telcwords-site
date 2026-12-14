# 2026-12-14 · technical-seo run (weekly)

## Live verification: NOT possible (again)
- Direct web fetches of telcwords.com (deploy-check.txt plain and `?t=…`, sitemap.xml) were refused:
  PROVENANCE_REQUIRED, permission prompt unanswered in the unattended run.
- Route from the 12-10 run: WebSearch (allowed_domains telcwords.com) only ever returns `https://telcwords.com/`.
  Fetching that link worked, but before AND 10 and 19 minutes after the push (pushed ~09:49 UTC, last fetch ~10:08 UTC)
  it showed the 12-10 state (plurals link present, new connectors link absent). This is most likely a stored copy,
  but a deploy problem cannot be ruled out: no push since 12-10 has been seen live (12-11 changed no home content).
- GitHub commit status for `7ebd3c8`: "pending" with no contexts (no deploy signal visible); hooks API not reachable.
- Owner check: https://telcwords.com/deploy-check.txt should read `2026-12-14T09:48:47Z deploy probe: technical-seo run`,
  and the home page link list should end with "German connectors list · How to learn TELC vocabulary".

## Audited (repo, 14 HTML pages + config)
- §4 checks by script on all 14 pages: one title, description ≤160, canonical = own URL, og:url, one H1, lang="en",
  viewport, GA4, OG/Twitter incl. og:image, JSON-LD parses, FAQ JSON-LD text visible on page, no heading skips,
  no duplicate ids, html.parser tag balance, no broken internal links or anchors, no absolute internal links.
  Titles and descriptions unique. No failures.
- Structured data: index WebSite + WebApplication; level lists BreadcrumbList + FAQPage + ItemList (count only, no
  elements: valid schema.org, not eligible for list rich results; left as is); guides BreadcrumbList + FAQPage + Article;
  start and B1 topics BreadcrumbList + FAQPage. Appropriate and truthful.
- sitemap.xml: 14 URLs = 14 pages, no duplicates, well-formed. robots.txt allows all + sitemap. .htaccess reviewed as
  a file (www/http → https 301, .agent blocked), unchanged.
- Internal links: every page linked from all 13 others except german-connectors-list.html, which lacked a home link (fixed).
- Local Chromium (external requests blocked) at 320/375/1200 px on all 14 pages: no horizontal overflow, no JS errors,
  layout shift ≤0.05. No `<img>` elements; og-image.png 99 KB. Only render-blocking resource is the Google Fonts CSS.
- Contrast (computed text vs background): failures only on the known badge items and home info text, see below.

## Changed
- `9260f90` index.html: home link list gets "German connectors list" (/german-connectors-list.html).
  Everything from `<!-- ═══ GAME ═══ -->` to end of file (326,040 bytes, all game scripts) byte-identical (compared).
- `7ebd3c8` contrast (backlog proposal, now done; accessibility basics are in this agent's remit):
  - Article badges on 13 landing pages: backgrounds der #3b82f6→#1d4ed8, die #ec4899→#be185d, das #22c55e→#15803d
    (white text was 3.68 / 3.53 / 2.28:1, now ≥5:1; same hues as the existing print colours).
  - A1/A2 level badges (4 pages with them): #16a34a→#15803d, #0d9488→#0f766e (were 3.30 / 3.74:1).
  - Home info section (h2, paragraph, links, in the `<head>` CSS before the game): #6868a0 → #9a9ac4, the muted
    colour the landing pages use (was 3.71:1). Game UI colours untouched ("0 / 500 XP" 3.35:1 remains; game code).
  - Re-measured after the change: no contrast failures left on the checked landing pages.
  - sitemap lastmod 2026-12-14 for all 14 URLs; deploy-check.txt = 2026-12-14T09:48:47Z.
- No title, description, H1 or body text changed. robots.txt, .htaccess untouched.

## Not done / open
- Live verification of this push and of the 12-11 content push (see top).
- http→https 301 check and file-deletion probe: need direct live fetches.
- Owner items: viewport `user-scalable=no` in index.html (proposal only); Bing Webmaster Tools; a permanent
  fetch allow rule for telcwords.com in scheduled runs.
