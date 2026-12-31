# 2026-12-31 · analytics run (weekly; not a monthly review: December's was 2026-12-03, January's is the next analytics run, ~2027-01-07)

## Data access and limits
- Porter Metrics tools NOT present in this run (tool search "porter", "search console analytics": nothing). Per PLAYBOOK §5, Search Console
  was read through Windsor.ai (`searchconsole`, `sc-domain:telcwords.com`); reads worked. GA4: no data (deselected in Windsor, Porter missing).
  So no sessions, sources, referrers or events (`article_lookup`, `print_list`, `size_test` …) this run.
- Windsor free plan = ~30 days, so the previous 28-day period cannot be pulled. Method per §5: two 14-day halves, previous report, baseline.
- Window: GSC 2026-12-02 – 12-29 (latest day available). H1 12-02 – 12-15, H2 12-16 – 12-29.
- Totals from the date×country pull (property level); page numbers from page pulls per half (page sums are slightly higher: 37/678 and 95/1,172).
  All sums, weighted positions and CTR computed in Python. Query rows: 122 rows (28 d), covering ~17 of 130 clicks.

## Key numbers (Search Console)
| | Baseline (28 d to 11-14) | Prev. report (11-11 – 12-08) | Last 28 d (12-02 – 12-29) | H1 | H2 |
|---|---|---|---|---|---|
| Clicks | 19 | 76 | 130 | 36 | 94 |
| Impressions | 289 | 935 | 1,762 | 658 | 1,104 |
| Avg position | – | 8.9 | 8.9 | 10.0 | 8.2 |
| CTR | – | 8.1 % | 7.4 % | 5.5 % | 8.5 % |
| GA4 sessions | 205 | 364 | no data | | |
Weeks: 12-09 – 12-15 20 clicks / 359 impr; 12-16 – 12-22 44 / 495; 12-23 – 12-29 50 / 609.
Countries (28 d): Germany 96 clicks / 797 impr / pos 7.0; India 11 / 178; USA 1 / 142 (pos 17.4); Türkiye 5 / 56 / 7.1; Switzerland 3 / 35; Austria 1 / 17.

Readings:
- Best period so far: clicks ×1.7 and impressions ×1.9 vs the 12-10 report (window overlaps 7 days), ×6.8 / ×6.1 vs baseline.
- The jump is in H2 (12-16 onward) and on all level list pages at once: B2 9→26 clicks (pos 11.2→5.3), C1 4→19 (6.6→6.8), B1 8→20 (8.8→7.4),
  home 10→21. Treatment and control pages moved together, so this is mainly a site-wide ranking recovery after the late-Nov/early-Dec
  volatility, not one edit. Exception with a page-specific gain: start.html (see below).

Pages H1 → H2 (clicks/impr, H2 pos, H2 CTR): B2 9/101 → 26/174, 5.3, 14.9 % · home 10/97 → 21/142, 6.7, 14.8 % · B1 8/163 → 20/275, 7.4, 7.3 % ·
C1 4/62 → 19/125, 6.8, 15.2 % · start 1/14 → 5/113, 6.8, 4.4 % · A1 3/52 → 2/63, 5.8, 3.2 % · A2 2/61 → 1/70, 6.2, 1.4 % · B1 topic 0/10 → 1/16, 22 ·
articles guide 0/114 → 0/184, 17.2 · tips 0/4 → 0/9. The 9 pages published since 11-27: 0 impressions (not indexed, see below).

Queries at positions 5–20 (28 d, visible rows): "telc b2 vocabulary list pdf" B2 20 impr / 5.4 / 3 clicks; "telc b1 vocabulary list" B1 14 / 5.2 / 2;
"telc b1 word list" B1 13 / 6.2 / 1; "telc b1 vocabulary list with meaning" B1 10 / 5.5 / 3; "telc a1 vocabulary list" A1 9 / 7.7 / 0;
"telc a2 vocabulary list" A2 7 / 6.9 / 0; "telc b1 vocabulary list pdf" B1 6 / 9.5 / 0; "telc liste" start 6 / 6.5; "telc b2 wortschatz" B2 7 / 16.6 / 1;
"telc b1 wortliste" B1 4 / 15; articles guide: "termin artikel in german" 5 / 11.6, "der die das words list" 12.5, "der die das table" 18.5,
"der die das ende" 9.5, "zeitung gender in german" 9.5; "der die das chart" 7 impr at 31.7, "german der die das finder" 27.5.
PDF intent: 8 visible "pdf" queries (B2 pdf ranks and clicks; B1 pdf 9.5; A2 "kelime listesi pdf"/"wortliste pdf" 6–6.5).

## Index status (inspect_url, weekly re-check)
Unchanged since 12-30: none of the 9 pages since 11-27 is indexed. Crawled – not indexed: verbs with prepositions (crawled 12-02), noun plurals (12-13),
reflexive verbs (12-24). Discovered – not crawled: separable verbs, B1 exam format. Unknown to Google: words per level, Nomen-Verb-Verbindungen,
connectors, B2 exam format. Owner "Request indexing" still the main lever.

## Earlier changes judged
- Articles guide retitle + lookup (12-10, 21-day mark today): before (11-25 – 12-08) 88 impr / 14 d, pos 16.4, 0 clicks; after (12-11 – 12-29)
  224 impr (165 / 14 d), pos 16.8, 0 clicks. Reach ×1.9, no clicks, position flat. GA4 `article_lookup` not measurable (no GA4). Verdict: not working
  for clicks → changed again today, aimed at the "chart / table / finder" queries it now gets.
- start.html hub repositioning (12-03): 1/14 (H1, pos 8.1) → 5/113 (H2, pos 6.8); before the change 0/15 at 18.1. Clear gain, larger than the
  site-wide rise (impr ×8 vs ×1.7). Verdict: worked; keep. Its CTR (4.4 %) is low, but metadata is only 28 days old and it now ranks for
  "telc liste"/"telc wortliste"; leave it.
- A1/B1 title test (11-26), formal verdict: pre-test (11-11 – 11-24) B1 CTR 5.2 %, A1 3.2 %; now (H2) B1 7.3 %, A1 3.2 %; controls B2 14 → 14.9 %,
  C1 ~18 → 15.2 %, A2 ~20 → 1.4 % (tiny numbers). No title effect separable from the site-wide movement. Verdict: neutral; keep the titles, test closed.
- Printable lists (12-04): "pdf" queries now 8 visible rows; B2 pdf query brings 3 clicks at pos 5.4 → consistent with it helping B2; the event
  count needs GA4. Tips guide (11-27): 9 impressions in H2, 0 clicks → still weak.

## Changes made (commit `d1cdb45`)
1. `german-articles-der-die-das.html`: new section **Der, die, das chart: the rules at a glance** (`#chart`, after the finder): one table der/die/das
   × reliable endings / meaning rules / be careful, all numbers taken from the page's own tables; intro sentence links to it; lookup heading
   "Article lookup" → "Article finder". Reason: 0 clicks in 28 days at pos 14–17; its queries ask for a chart/table/finder.
   - Title old: `Der, Die, Das Rules + Article Lookup for 2,420 Nouns | TELC Words`
   - Title new: `Der Die Das Chart + Article Finder for 2,420 German Nouns | TELC Words`
   - Description old: `Der, die or das? Look up the article of 2,420 German nouns from TELC A1–C1, and learn which ending rules really work, tested on our word lists.`
   - Description new: `Der, die or das? A free article finder for 2,420 German nouns (TELC A1–C1) and a der/die/das chart of the ending rules that really work.`
   - H1 old: `Der, Die, Das: German Article Rules and Noun Lookup`; new: `Der, Die, Das Chart, Rules and Article Finder`
   - og/twitter + Article JSON-LD mirror; dateModified 2026-12-31. Before: 12-16 – 12-29 184 impr, pos 17.2, 0 clicks. Judge from 2027-01-21.
2. `telc-a2-vocabulary.html` description (+ og/twitter); title unchanged. Reason: CTR 1.4 % at pos 6.2 (H2) while B2/C1 get ~15 % at similar
   positions; a third of its visible queries ask for a PDF.
   - Old: `Complete TELC A2 German word list with English meanings and articles: 1,049 words you can search, learn and practise free with the TELC Words game.`
   - New: `All 1,049 TELC A2 German words with der/die/das and English meanings. Search the list, print it or save it as a PDF, then practise free in a quick game.`
   - Before: H2 70 impr, pos 6.2, 1 click. Judge from 2027-01-21 against A1 (unchanged).
3. Internal links into unindexed pages from the strongest indexed pages: B1 list → `/telc-b2-exam-format.html`; B2 and C1 lists →
   `/how-many-german-words-per-level.html` (one sentence each in the "related" paragraph).
4. Sitemap lastmod 2026-12-31 for the 5 changed pages; `deploy-check.txt` = `2026-12-31T12:54:36Z`.
- Not changed: index.html (untouched), word data, .htaccess, start.html, A1/B1/B2/C1 metadata.
Self-checks: 19 pages one title/description (≤160)/self-canonical/H1, lang, viewport, GA4, og:image, twitter card; JSON-LD parses; html.parser clean;
0 broken root-relative links; titles/descriptions unique; sitemap well-formed, 19 unique URLs = 19 pages. Playwright 360 px: no horizontal scroll, no JS errors.

## Live verification (direct WebFetch worked this run)
- `deploy-check.txt` → `2026-12-31T12:54:36Z` ✔
- Articles guide `?v=d1cdb45`: new title, H1 and chart section ✔ · A2 `?v=`: new description ✔ · B1/B2/C1 `?v=`: new sentences ✔
- `sitemap.xml?v=d1cdb45`: 19 URLs, 5 with lastmod 2026-12-31 ✔ (plain URL returned a stored copy from October; ignore those).
- IndexNow (PLAYBOOK §3.5, added by the owner during this run): GET for the articles guide and A2 list refused by the fetch tool
  (PROVENANCE_REQUIRED, permission request unanswered) → NOT submitted. To submit next time: articles guide, A2, B1, B2, C1 list URLs.

## Not done
- No GA4 analysis (no connector). No monthly review (next analytics run). No new content pages (analytics run).

## Next steps
- Owner: connect Porter Metrics (GA4 + GSC), and click "Request indexing" for the 9 unindexed pages.
- Next run (January monthly review): baseline vs December, German/Turkish query data and recommendation; re-inspect index status.
- 2027-01-21: verdict on articles guide (chart/finder) and A2 description.
