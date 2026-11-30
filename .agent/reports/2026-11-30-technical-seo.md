# 2026-11-30 · technical-seo run (weekly)

## Important: live verification was NOT possible
The web fetch tool blocked every telcwords.com URL with PROVENANCE_REQUIRED (the permission
prompt was not answered in this unattended run): deploy-check.txt, robots.txt, sitemap.xml,
home page, site.webmanifest (first attempt), then deploy-check.txt and telc-a2-vocabulary.html
after the push. No other route was tried (playbook §3; the cloud shell cannot reach the site).
Same situation as the 2026-11-27 content run. Consequence: the 2026-11-27 favicon deploy and
this run's push are both still unverified live. Owner can check:
https://telcwords.com/deploy-check.txt should read `2026-11-30T09:49:20Z deploy probe: technical-seo run`.

## Update 2026-11-30 ~10:20 UTC: verified live (owner present, fetch approved)
- deploy-check.txt?nocache=9f57df4-1018 = `2026-11-30T09:49:20Z deploy probe: technical-seo run` (this push is live).
- sitemap.xml?nocache=… : 11 <loc>, 10 with lastmod 2026-11-30, root 2026-11-27 (correct).
- site.webmanifest?nocache=… : new version with 192/512 icons, so the 2026-11-27 favicon deploy is live too.
- Home page: Wiktionary credit line present (2026-11-27 plural game live).
- Not checkable via fetch: CSS strings (the tool converts HTML to text and drops <style>). The same
  commit's probe is live, so the CSS change is live too.
- Caveat confirmed again: the PLAIN URL deploy-check.txt (no query) still returned the 11-26 probe,
  and a first query (?t=…c) returned stale copies (sitemap with 9 URLs/2026-10-24). This is the fetch tool's cache,
  not the site. Always use a fresh, unique query string and re-fetch before concluding anything.
- Minor finding: site.webmanifest is served as text/plain (would need an AddType in .htaccess;
  browsers accept it; not worth an .htaccess change on its own).

## Audited (repo, all 11 HTML pages + config)
- §4 self-check script on all 11 pages: one title, one description ≤160, self canonical,
  og:url = canonical, one h1, lang=en, viewport, GA4, all OG/Twitter tags incl. og:image,
  JSON-LD parses, html.parser OK, no heading-level skips, no broken internal links or
  in-page anchors, no images missing alt/width. Titles and descriptions unique. 0 failures.
- sitemap.xml: 11 unique URLs = the 11 pages, well-formed. robots.txt allows all, names sitemap.
  .htaccess unchanged (www→apex and http→https 301s, .agent blocked) — live behaviour not checkable.
- Structured data: WebApplication (home), BreadcrumbList + FAQPage on all landing pages,
  ItemList on level pages, Article on the three guides. Appropriate; no change.
- Internal links: every page is linked from 9–10 other pages; no orphans.
- site.webmanifest now lists 192/512 px icons (added in the 2026-11-27 favicon work) → backlog
  item closed.
- Headless Chromium at 320 and 375 px, all 10 landing pages, no JS errors.

## Changed (commit 9f57df4, pushed to main)
- 320 px horizontal overflow (6–52 px) fixed on the five level pages and the B1 topic page:
  - all 10 landing pages: `@media(max-width:360px){.play.big{padding:14px 18px;font-size:1rem;white-space:normal}}`
    (the nowrap "▶ Practise TELC xx words now" button was 326–330 px wide; now 279 px).
  - telc-b1-vocabulary-by-topic.html: `td{overflow-wrap:anywhere}` (same rule the level pages
    already had; the table was 331 px).
  Result: no horizontal scroll at 320 or 375 px on any landing page. No text, title,
  description or heading changed (A1/B1 title test unaffected).
- sitemap.xml lastmod 2026-11-30 for the 10 changed pages; deploy-check.txt probe.
- index.html, .htaccess, robots.txt untouched (git diff empty).

## Not done / open
- index.html head items (og:site_name, WebSite JSON-LD, theme-color, link to /start.html):
  backlog says only in a run that can verify live — skipped again.
- http→https 301 from outside a browser, and the file-deletion probe: need live fetches.
- Proposals for the owner (unchanged): das-badge contrast (~2.3:1); viewport user-scalable=no.
- Bing Webmaster Tools: needs the owner.

## Next steps
- Owner: allow web fetch for telcwords.com permanently so scheduled runs can verify deploys.
- Next technical-seo run with working fetch: verify 9f57df4 and the favicon deploy live, then
  do the index.html head items.
