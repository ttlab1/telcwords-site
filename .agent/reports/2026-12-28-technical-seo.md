# 2026-12-28 · technical-seo run (weekly)

## Live checks
- Direct WebFetch of deploy-check.txt and sitemap.xml refused again (PROVENANCE_REQUIRED, before and after the push).
- WebSearch-link route + plain-URL fetches of linked pages (before this run's push):
  - Home link list contains "Reflexive verbs list" and "Nomen-Verb-Verbindungen" → 12-22 and 12-25 pushes deployed.
  - B2 list links german-nomen-verb-verbindungen.html in the intro (word "Funktionsverbgefüge"), tips and bottom links → 12-25 report commit deployed.
  - https://telcwords.com/german-nomen-verb-verbindungen.html fetched: live (H1, 78 rows in 11 tables, 12-question test, 5 FAQ). Backlog item closed.
- After the push (`42a039b`, ~09:51 UTC): telc-b1-exam-format.html and how-many-german-words-per-level.html fetched (plain URL), both serve with H1
  and TOC. The fetch tool strips CSS, so the CSS change itself cannot be seen, and deploy-check.txt is not fetchable. **This push is not proven live.**
  Owner check: https://telcwords.com/deploy-check.txt should read `2026-12-28T09:50:58Z deploy probe: technical-seo run`.

## Audited (repo: 18 HTML pages + config)
- §4 script on all 18 pages: one title, description ≤160, self canonical + og:url, one H1, lang="en", viewport, GA4, OG/Twitter incl. og:image,
  JSON-LD parses, no heading skips, no duplicate ids, html.parser balanced, no broken internal links or anchors, no absolute internal links,
  every page in the sitemap. Titles and descriptions unique. **No failures.**
- Structured data: unchanged pattern (index WebSite + WebApplication; level lists BreadcrumbList + FAQPage + ItemList; guides BreadcrumbList +
  FAQPage + Article; start / B1 topics BreadcrumbList + FAQPage). Every FAQPage question is visible on its page. The two new pages (reflexive verbs,
  Nomen-Verb-Verbindungen) carry datePublished. Articles guide + tips guide still without datePublished (real date unknown, left out).
- sitemap.xml: 18 URLs = 18 pages, well-formed. robots.txt allows all + sitemap. .htaccess unchanged (www/http → https 301, .agent 403).
- Internal links: every page has ≥21 inbound links; no orphans.
- Local Chromium at 320/375/1200 px, all 18 pages: no horizontal overflow, no JS errors, layout shift 0, no unlabeled controls, no `<img>`
  elements (og-image.png 99 KB).
- Contrast: no failures on landing pages. index.html game screen unchanged: tagline 3.71, level descriptions / "XP" 3.35, B1 badge 4.07 (game UI, proposal).
- Tap targets: home page link list (17 links, the home page's main internal links) only 14 px tall with 6 px row gap; table-of-contents links on
  how-many-german-words-per-level.html and telc-b1-exam-format.html 19 px. Fixed (below). Remaining <24 px: links inside table cells (A1/A2… in
  the separable verbs and tips tables) — spaced by cell padding, pass WCAG 2.5.8 via the spacing exception; left.

## Changed (commit `42a039b`)
- index.html `<head>` CSS for the marketing link list only: `.seo-info nav` row gap 6px → 0, new `.seo-info nav a{display:inline-block;padding:5px 0}`
  (links now 24 px tall; screenshot checked at 375 px). Proof: everything from the first game `<script>` (old line 442 / new 443) to the end, and
  everything from the `GAME` marker on, is byte-identical (Python compare).
- how-many-german-words-per-level.html, telc-b1-exam-format.html: `.toc a{display:inline-block;padding:3px 0}` (TOC links 25 px).
- No text, title, description, H1 or structured-data change. sitemap.xml lastmod 2026-12-28 for these 3 URLs. deploy-check.txt = 2026-12-28T09:50:58Z.
- Re-ran §4 script and browser checks after the change: clean.

## Not done / open
- http→https 301 check and file-deletion probe: still need direct live fetches (blocked; WebFetch also upgrades http itself).
- Search Console data is not part of this agent's remit; no numbers this run.
- Proposals for the owner (game code, unchanged): viewport `user-scalable=no`; game-screen text colours below 4.5:1.
- Owner: permanent fetch allow rule for telcwords.com in scheduled runs (deploy-check probe has never been fetchable unattended); Bing Webmaster Tools;
  Porter Metrics connector (backlog).
