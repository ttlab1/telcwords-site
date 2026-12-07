# 2026-12-07 · technical-seo run (weekly)

## Live verification was NOT possible
Web fetch refused telcwords.com (PROVENANCE_REQUIRED; permission prompt unanswered in an unattended run):
deploy-check.txt before the push; deploy-check.txt?t=…, sitemap.xml and the home page after it. No other
route tried. The live site, redirects and robots.txt as served were therefore not checked. Push
confirmed: origin/main = `13e5768`. No run has verified the site live since 2026-11-30, so the
12-01, 12-03, 12-04 and 12-07 pushes are all unverified.
Owner check: https://telcwords.com/deploy-check.txt should read
`2026-12-07T09:47:51Z deploy probe: technical-seo run`.

## Audited (repo, 12 HTML pages + config)
- §4 checks by script: title, description ≤160, canonical, og:url, H1, lang, viewport, GA4, OG/Twitter,
  JSON-LD parses, FAQ markup text matches visible text, no heading skips, duplicate ids, tag mismatches,
  broken links or anchors. Titles/descriptions unique. No failures; known gap: index.html lacks
  og:site_name and theme-color.
- Sitemap = the 12 pages. robots.txt and .htaccess reviewed as files, unchanged.
- Internal links: every page linked from 10–11 others. index.html does not link to start.html or the two verb pages.
- Local Chromium at 320/375/1200 px (external requests blocked, so no web fonts): no horizontal overflow,
  no JS errors, layout shift 0 (home 0.014 at 1200 px). No `<img>` elements; og-image.png 99 KB.
- Render-blocking: only the Google Fonts stylesheet (display=swap, preconnect). Left as is.

## Changed (commit `13e5768`)
- Link colour #8b5cf6 → #a78bfa on the 7 violet landing pages (start, B1 list, B1 topics, articles,
  separable verbs, verbs with prepositions, tips). Chip/CTA-box links measured 3.57–4.07:1 on six of them;
  all links there now pass 4.5:1 (start.html already passed; changed for consistency).
- No text, title, description or H1 changed. index.html, .htaccess, robots.txt untouched.
- Sitemap lastmod 2026-12-07 for these 7 pages; deploy probe.

## Not done / open
- index.html head items and links to start.html / the verb pages: wait for a run that can verify live.
- http→https 301 check and file-deletion probe: need live fetches.
- Owner proposals, not changed: article badge contrast (white on das 2.28, die 3.53, der 3.68); level
  badges on the separable verbs page (A1 3.30, A2 3.74); muted text on the home page (3.35–3.71);
  viewport user-scalable=no. Bing Webmaster Tools needs the owner.

## Update ~12:30 UTC: verified live, home page items done (owner present, fetch approved)
Supersedes the "not verified" section and the first "Not done" item above.
- Before the second push, deploy-check.txt showed `2026-12-07T09:47:51Z` (`13e5768` live).
- `a8f115a`: index.html gets og:site_name, theme-color, WebSite JSON-LD, and links to /start.html and the two
  verb pages. From the GAME comment to the end of the file (326,040 bytes, all game scripts) byte-identical.
  Local test: game starts via /?level=a1&mode=articles, no JS errors, page scrolls to its end.
- Live after the push: deploy-check.txt = `2026-12-07T12:30:04Z`; sitemap 12 URLs with the right dates; home shows
  the 3 new links; start.html has the 12-03 title/H1; B1 list has the 12-04 print section and buttons; B1 topics,
  tips, articles and both verb pages current. A1, A2, B2, C1 lists not fetched. Head tags/CSS are not visible
  through fetch; they are in the same deploys.
- Fetch caveat: results marked "stored copy" are old tool-cache copies; `?t=…` often returned them,
  `?v=<commit>` returned fresh pages.
- Still open: http→https 301 check, file-deletion probe, owner proposals.
