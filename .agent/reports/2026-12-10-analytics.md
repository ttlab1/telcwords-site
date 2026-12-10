# 2026-12-10 · analytics run (weekly; not a monthly review: December review was done 2026-12-03)

## Data access and limits
- Windsor.ai connectors worked (Search Console `sc-domain:telcwords.com`, GA4 `531222453`).
- Free plan (30 days): previous 28-day period not available. Method per PLAYBOOK §5: two 14-day halves,
  previous report (12-03), baseline.
- Windows: Search Console 2026-11-11 – 12-08 (H1 11-11 – 11-24, H2 11-25 – 12-08; 12-09 not yet in GSC).
  GA4 2026-11-12 – 12-09 (H1 11-12 – 11-25, H2 11-26 – 12-09).
- The 12-03 report's window overlaps this one by 21 days, so "vs previous report" is weak.
- Query rows: 68 rows (~6 of 76 clicks); page rows complete. All sums, weighted positions and rates computed
  in Python from the pulled rows (scratch files, not committed).

## Key numbers
| | Baseline (28 d to 11-14) | Prev. report | Last 28 days | H1 | H2 |
|---|---|---|---|---|---|
| GA4 sessions, all | 205 | 354 | 364 | 196 | 168 |
| google organic | 30 | 96 | 118 | 64 | 54 |
| direct | 83 | 132 | 112 | 61 | 51 |
| reddit.com referral | 53 | 81 | 97 | 49 | 48 |
| bing organic | 16 | 18 | 20 | 10 | 10 |
| chatgpt.com | – | 2 | 5 | 1 | 4 |
| GA4 engagement rate | – | 49.2 % | 47.3 % | 50.0 % | 44.0 % |
| GSC clicks | 19 | 70 | 76 | 41 | 35 |
| GSC impressions | 289 | 727 | 935 | 397 | 538 |
| GSC avg position | – | 8.7 | 8.9 | 6.6 | 10.6 |
| GSC CTR | – | 9.6 % | 8.1 % | 10.3 % | 6.5 % |

Last 7 days: GA4 12-03 – 12-09 98 sessions vs 70 in 11-26 – 12-02. GSC 12-02 – 12-08 16 clicks / 299 impr /
pos 10.3 vs 19 / 239 / 11.0 the week before.

Readings:
- Impressions keep rising (+36 % H2 vs H1; 935 vs 727 in the last report), clicks do not (41 → 35). The average
  position fell 6.6 → 10.6. Two parts: (1) the articles guide alone added 88 impressions at pos 16.4 with 0 clicks;
  (2) all five level list pages lost position at the same time (see title test below), with daily spikes on
  11-28/29 and 12-02 – 12-07. Because treatment and control pages moved together, the cause is not our
  metadata changes; it looks like ranking volatility plus broader queries. Not proven.
- Sessions slightly up (354 → 364, overlapping window). Google organic 96 → 118, reddit 81 → 97, direct 132 → 112.
  The recent week is the strongest since November (98 sessions).
- `print_list` (printable lists, live since 12-04): 16 events in 6 days (12-04 – 12-09). The feature is used.

Pages, GSC H1 → H2 (clicks / impressions / position / CTR):
- B1 list 5/96/7.3/5 % → 7/130/10.1/5 % (most impressions)
- `/` 11/107/4.5/10 % → 14/104/6.2/13 % (most clicks)
- B2 list 11/81/7.3/14 % → 9/84/9.3/11 %
- articles guide 0/19/6.6 → 0/88/16.4 (0 clicks in 28 days)
- C1 list 8/45/4.7/18 % → 3/48/10.2/6 %
- A2 list 4/20/6.7/20 % → 2/44/12.9/5 %
- A1 list 1/31/6.5/3 % → 0/31/14.1/0 %
- start.html 1/22/14.0 → 1/14/9.4; B1 topic page 0/1 → 0/9/12.0 (first visibility; 2 GA4 landings, both engaged)
- tips guide 0/5 → 0/2; separable verbs, verbs with prepositions, noun plurals: no GSC impressions yet
  (separable verbs: 2 GA4 landings, 1 from Google on 12-09).

Queries at positions 5–20 (28 d, visible rows): "telc b1 vocabulary list" B1 11 impr, ~8.5, 2 clicks;
"telc b2 vocabulary list" B2 5 / 9.6 / 2 clicks; "telc a1 vocabulary list" A1 6 / ~9; "telc a2 vocabulary list" 2 / 8;
"telc b1 vocabulary list with meaning" B1 pos 9; "c1 german vocabulary list pdf" C1 9; "c1 german words" C1 17;
"telc b2 wortschatz" B2 5 impr (pos 2–7, one day 44); "telc wortschatz" `/` 8–9; articles guide: "termin artikel in
german" 4 impr pos 10–13, "der die das words list" 10, "der die das eltern" 11, "der examples" 9, "der die das
endings" 5; broad "german articles der die das" 46–47.

Referrers (GA4 28 d): reddit 97 (55 % engaged; 1 landing each on the B1 topic page 12-05 and B1 list), chatgpt.com
5 (4 to start.html, all engaged), l.meta.ai 1 (new, B2 list), yahoo 3, duckduckgo 2, cn.bing 2, gemini 1.
No reddit landings on the noun plurals page yet (12-09 draft). "(not set)" landing 17 sessions, 0 engaged.

## Earlier changes judged
- Articles guide retitle 2026-11-16 (21-day lock ended 12-07): impressions ×4.6 (19 → 88 per 14 days) but position
  6.6 → 16.4 and 0 clicks in 28 days. The rules-only page is shown for broad and "article of word X" queries it does
  not answer. Verdict: reach up, no result → changed today (below).
- A1/B1 title test 2026-11-26 (formal verdict 12-17): 11-27 – 12-08 vs 11-12 – 11-25, impr / position:
  B1 101/7.2 → 110/10.4 (clicks 5 → 5), A1 31/6.5 → 28/13.6 (1 → 0); control A2 22/6.7 → 40/13.6, B2 93/7.1 → 61/9.7,
  C1 46/4.7 → 44/10.6. Everything fell together, so no title effect is visible either way yet.
- start.html repositioning 2026-12-03: 12-04 – 12-08 7 impr, pos 10.7, 1 click vs 11-18 – 12-03 15 / 18.1 / 0.
  Early and tiny, but in the right direction. Judge from 12-24.
- Printable lists 2026-12-04: 16 `print_list` events in 6 days → used. "pdf" queries still few (C1 pos 9). Judge 12-18.
- Noun plurals page 12-08 and verbs pages: too new.

## Changes made (commit `9e5be3d`)
1. `german-articles-der-die-das.html`: new section **Article lookup** (`#lookup`): search box over 2,420 nouns from
   `WORDS` (A1–C1, der/die/das, single entries as stored; excluded 5 odd entries: `letzte`, `40-Stunden-Woche`,
   `360-Grad-Aufnahme`, `„Freundesliste“`, `Anwendung;`). Data in new file `data/articles.tsv` (loaded on first
   focus, keeps the page light), English and levels shown, query words like "der die das / Artikel / in german" are
   ignored, exact English meanings rank first, and a hint for reliable endings (-ung … → die, -chen → das) when a
   word is not in the lists. GA4 event `article_lookup` once per page view. One intro sentence links to it.
   Reason: the page's 5–20 queries are look-ups ("termin artikel in german", "der die das eltern",
   "der die das words list") that the rules page did not answer.
   - Title old: `German Articles der, die, das: Rules by Ending | TELC Words`
   - Title new: `Der, Die, Das Rules + Article Lookup for 2,420 Nouns | TELC Words`
   - Description old: `Which endings mean der, die or das? We counted 2,394 nouns from our TELC A1–C1 word lists. See how reliable each rule is, plus the key exceptions.`
   - Description new: `Der, die or das? Look up the article of 2,420 German nouns from TELC A1–C1, and learn which ending rules really work, tested on our word lists.`
   - H1 old: `German Articles der, die, das: Rules by Ending`; new: `Der, Die, Das: German Article Rules and Noun Lookup`
   - og/twitter title+description and Article JSON-LD headline/description mirror the new text; dateModified 2026-12-10.
   - Before (GSC 11-25 – 12-08): 88 impr, pos 16.4, 0 clicks. Judge from 2026-12-31.
2. `index.html`: link "Noun plurals list" → `/german-noun-plurals.html` in the home link list (backlog item).
   Everything from the first game `<script>` to the end of the file is byte-identical (cmp).
3. Sitemap lastmod 2026-12-10 for `/` and the articles guide; deploy-check.txt = `2026-12-10T12:56:13Z`.
- Not changed: A1–C1 list metadata (A1/B1 test runs to 12-17, others are its control), start.html (judge 12-24),
  word data, `.htaccess`.
Self-checks: 13 pages each one title/description (≤160)/canonical/H1, lang, viewport, GA4, og:image, twitter
card; all JSON-LD parses; html.parser clean; 0 broken root-relative links; sitemap well-formed, 13 unique URLs.
Local Playwright test at 360 px: lookup returns der Termin, die Eltern, der Termin for "appointment"; no horizontal
scroll; no script errors (only blocked external GA/fonts requests in the sandbox).

## Live verification
- Direct fetches of deploy-check.txt (plain and `?t=`), the articles page `?v=9e5be3d`, `data/articles.tsv` and
  sitemap.xml: refused (PROVENANCE_REQUIRED), as in earlier unattended runs.
- Workaround that worked: WebSearch (allowed_domains telcwords.com) returned `https://telcwords.com/`, and fetching
  that result link succeeded: the home page shows the new "Noun plurals list" link from `9e5be3d` → the push is
  deployed. The articles page fetch returned only a stored copy from 2026-11-17, so the lookup itself is NOT
  verified live. Owner check: https://telcwords.com/german-articles-der-die-das.html#lookup, type "Termin".

## Not done
- No monthly review (already done 12-03; next in the January run).
- No changes to level list pages (locked / control group).

## Next steps
- 12-17: A1/B1 title test verdict (note the site-wide position fall when judging).
- 12-18: tips guide and printable lists verdict. 12-24: start.html. 12-31: articles guide retitle + `article_lookup` events.
- Content agent: B1 topic page print view (now justified by `print_list` use); A2 topic page once the B1 topic page
  keeps impressions (first 9 impressions in H2).
- Distribution: the lookup is a good hook ("type any noun, see der/die/das") for a later post.
