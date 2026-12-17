# 2026-12-17 · analytics run (weekly; not a monthly review — December review was 2026-12-03, next in January)

## Data access
- Windsor.ai: `get_fields` worked for `searchconsole` and `googleanalytics4`, but every `get_data` call failed:
  "reads are paused because you have 2 accounts connected (googleanalytics4: 1, searchconsole: 1) and your Free plan
  includes 1 account". Four pulls tried (GSC by page, GSC by query, GA4 by source/landing page, GA4 events); all refused.
- This is the third run in a row without data (content 12-15, distribution 12-16, analytics 12-17). No numbers are given
  or guessed in this report. Last known numbers: 2026-12-10 report (GSC 11-11 – 12-08, GA4 11-12 – 12-09).
- Owner notified by push notification during the run.

## Not possible without data (postponed)
- Queries at positions 5–20, low-CTR pages, pages losing ground, new referrers: not analysed.
- A1/B1 title test verdict (due 12-17): postponed. When data returns, compare 11-27 → latest against the A2/B2/C1
  controls (all five fell together in the 12-10 window).
- Tips guide + printable lists verdict (due 12-18), start.html (12-24), articles guide (12-31): need data.
- No titles or descriptions changed (no data reason to change any).

## Changed (commit `f8bd6db`) — data-free fixes from the backlog
1. `telc-b1-exam-format.html`, section "The format": wrong sentence corrected, using the page's own points table
   (Reading 3 and Listening 2: 10 items for 25 points).
   - Old: "One extra correct answer in reading or listening is worth 5 points, while one gap in the Sprachbausteine is worth 1.5 points."
   - New: "One extra correct answer is worth 5 points in Reading 1 and 2 and in Listening 1 and 3, and 2.5 points in Reading 3
     and Listening 2, while one gap in the Sprachbausteine is worth 1.5 points."
   - Article JSON-LD dateModified 2026-12-17. No title/description/H1 change.
   - This unblocks the 12-16 Lemmy draft (it was to be posted only after this fix).
2. `index.html`: home link list gets "telc B1 exam format" → `/telc-b1-exam-format.html` (the page had no home link).
   Proof: from the first game `<script>` to the end of the file, and the whole `<head>`, byte-identical to before (Python compare).
3. `sitemap.xml` lastmod 2026-12-17 for `/` and the exam format page. `deploy-check.txt` = `2026-12-17T12:50:21Z`.

## Self-checks
15 pages: one title, one description (≤160), self-canonical, one H1, lang="en", viewport, GA4, og:image, twitter card,
all JSON-LD parses, html.parser runs, 0 broken root-relative links; sitemap well-formed, 15 unique URLs, every page listed.

## Live verification
- Direct WebFetch of deploy-check.txt?t=…, `/?v=f8bd6db` and the exam page `?v=f8bd6db`: refused (PROVENANCE_REQUIRED), as in earlier unattended runs.
- WebSearch-link route: `https://telcwords.com/` fetched (plain URL; may be up to 15 min old) and it shows the new
  "telc B1 exam format" link → `f8bd6db` is deployed.
- `telc-b1-exam-format.html` is not in the search index yet, so it could not be fetched; the corrected sentence and the
  12-15 page itself remain NOT verified live. Owner check: https://telcwords.com/telc-b1-exam-format.html#format

## Next steps
- Owner: restore Windsor reads (disconnect one account or upgrade). Without it the analytics agent cannot do its job.
  If only one connector can stay, Search Console is the more useful one for these runs (rankings, queries, CTR);
  GA4 adds sources and events (reddit, print_list, article_lookup).
- Next analytics run with data: all postponed verdicts above, in one go.
