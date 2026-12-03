# 2026-12-03 · analytics run (also the December monthly review)

## Data access and limits
- Windsor.ai connectors worked (Search Console `sc-domain:telcwords.com`, GA4 `531222453`).
- Free plan: only the last 30 days. A request from 2026-10-06 was refused again, so the previous
  28-day period is not available. Method per PLAYBOOK §5: two 14-day halves, previous report, baseline.
- Windows: Search Console 2026-11-04 – 2026-12-01 (H1 11-04 – 11-17, H2 11-18 – 12-01).
  GA4 2026-11-05 – 2026-12-02 (H1 11-05 – 11-18, H2 11-19 – 12-02).
- The previous report's window (10-28 – 11-24) overlaps this one by 21 days, so "vs previous report"
  is a weak comparison. Query rows cover only 28 queries (~4 of 70 clicks); page numbers are complete.
- All sums, weighted positions and rates computed in Python from the pulled rows.

## Key numbers
| | Baseline (28 d to 11-14) | Prev. report (10-28 – 11-24) | Last 28 days | H1 | H2 |
|---|---|---|---|---|---|
| GA4 sessions, all | 205 | 339 | 354 | 193 | 161 |
| direct | 83 | 118 | 132 | 72 | 60 |
| reddit.com referral | 53 | 84 | 81 | 38 | 43 |
| google organic | 30 | 84 | 96 | 49 | 47 |
| bing organic | 16 | 25 | 18 | 8 | 10 |
| ecosia organic | – | – | 10 | 10 | 0 |
| GSC clicks | 19 | 58 | 70 | 33 | 37 |
| GSC impressions | 289 | 557 | 727 | 253 | 474 |
| GSC avg position | – | 7.5 | 8.7 | 7.8 | 9.1 |
| GSC CTR | – | 10.4 % | 9.6 % | 13.0 % | 7.8 % |
| GA4 engagement rate | – | – | 49.2 % | 54.4 % | 42.9 % |

Readings:
- Impressions held the 11-15 step-up: 33.9/day in H2 vs 18.1/day in H1 (and 11.9/day before 11-15 in the
  last report). Clicks only +12 % (33 → 37), so CTR fell 13.0 → 7.8 %. Most of the extra impressions
  are low-position ones: the articles guide went 7 → 47 impressions at position 6.4 → 16.7 with 0 clicks
  (generic queries like "der die das german" at 47). Without that page H2 position is 8.4 (H1 7.9).
- Sessions are flat (339 → 354 on an overlapping window); Google organic slightly up (84 → 96).
  Last 7 days (11-26 – 12-02) 70 sessions vs 91 the 7 days before; Search Console clicks 19 vs 18 in
  the matching weeks, so the session dip is in direct traffic, not search.
- Engagement rate dropped from 54.6 % (11-05 – 11-22) to 37.9 % (11-23 – 12-02). The drop is mostly
  direct traffic from Germany (46 sessions, 12 engaged, in 11-23 – 12-02) and Google organic landing on
  `/` (27 sessions in 28 d, 5 engaged = 19 %, vs ~60 % on level pages). It started 11-23, three days
  before the game-mode change of 11-26, so that change is not the obvious cause. Possible: the owner's
  own test visits (direct, Germany, short) during the busy 11-23 – 11-27 change period. Not resolved;
  see owner questions.

Pages, Search Console H1 → H2 (clicks / impressions / position / CTR):
- `/` 8/71/5.4/11 % → 10/117/5.9/9 %
- B2 list 8/44/9.0/18 % → 14/101/7.8/14 % (best page; title never changed)
- B1 list 3/64/11.4/5 % → 7/108/9.1/6 %
- C1 list 8/33/3.3/24 % → 4/45/10.0/9 % (losing position; 11-29 and 12-01 at ~34–39 on few impressions)
- A1 list 0/21/11.7 → 1/36/10.1
- A2 list 5/24/6.8/21 % → 1/22/7.5/5 %
- articles guide 0/7/6.4 → 0/47/16.7
- start.html 1/22/6.0 → 0/14/19.1 (still losing; overlaps with `/`, see changes)
- tips guide 0/8/12.9 → 0/3/18.0; B1 topic page 1 impression; separable-verbs (11-27) and
  verbs-with-prepositions (12-01) pages: no impressions and no GA4 landings yet.

Queries at positions 5–20 with impressions (28 d): "telc b1 vocabulary list" B1 10 impr pos 16, 1 click;
"telc b2 vocabulary list" B2 10 / 9.5 / 2 clicks; "telc a1 vocabulary list" A1 3 / 8.3; "telc a2
vocabulary list" A2 3 / 8; "telc a1 word list" A1 1 / 7; "telc wortschatz" `/` 2 / 8.5; "telc b2
wortschatz" B2 4 / 5.75 / 1 click; "b2 telc wortschatz" 1 / 10; "wortschatz c1 deutsch liste pdf telc"
C1 1 / 9; "telc trainer" start 1 / 9; "termin artikel in german" articles 1 / 13.
"pdf" queries: "telc b1 vocabulary list pdf" (B1, pos 32), "telc almanca a2 kelime listesi pdf" (A2, 34),
"wortschatz c1 deutsch liste pdf telc" (C1, 9): three of 28 visible queries ask for a PDF.

Referrers (GA4 28 d): reddit 81 (62 % engaged; 75 to `/`, 1 each to A1, B1 and the tips guide),
chatgpt.com 2 + gemini 1 (all engaged; chatgpt lands on start.html), web.telegram.org 3 (0 engaged),
yahoo 3, cn.bing 2, t.co 1. No news.ycombinator.com, no reddit landings on the articles guide or the
verbs page → the 11-25 and 12-02 drafts show no measurable posting yet.

## Earlier changes judged
- 11-15/16 batch (og tags, sitemap, technical fixes, new topic page, articles guide): impression level
  held for two more weeks (H2 33.9/day). Consistent with a lasting effect; still not proven.
- Articles guide retitle 2026-11-16: 21-day mark is 12-07, so no verdict yet. Impressions ×6.7, but at
  position 16.7 and 0 clicks; the page is now tested on broad "der die das" queries. Judge 12-10.
- B1/A1 title test 2026-11-26: first look only (11-27 – 12-01, 5 days): B1 34 impr / pos 11.5 / CTR 5.9 %,
  A1 13 / 14.2 / 0 %; control B2 27 / 8.9 / 22 %, A2 10 / 9.6 / 0 %, C1 17 / 16.9 / 5.9 %.
  Positions jumped around site-wide on 11-28/29 (daily avg 17 and 20), so no conclusion. Verdict from 12-17.
- Tips guide expansion 11-27: 3 impressions in H2; judge from 12-18.
- Wortliste sentence on level pages 11-26: German queries unchanged so far (see monthly review).

## Changes made (commit `c7e0181`)
1. `start.html` repositioned from a second "trainer" page to the hub of all vocabulary lists. Reason: its
   title and description were near-duplicates of the home page ("Free TELC German vocabulary trainer for
   A1, A2, B1, B2 and C1 …"), and since mid-November it lost position (6.0 → 19.1) while `/` kept ~5.9:
   classic cannibalisation. The home page stays the "trainer"; start.html now targets "TELC vocabulary
   lists A1–C1". Title, description, og/twitter title+description, H1, hero paragraph, and the five
   "See the full … list" links (now "Open the TELC B1 vocabulary list (2,098 words) →"). Old/new text in
   CHANGELOG. Last title change on this page: none since import (21-day rule fine).
2. Sitewide anchor text: `TELC A1 vocabulary` … `TELC C1 vocabulary` → `TELC A1 vocabulary list` …
   (62 links in 11 pages: footers and a few in-text lists). The main English query family is
   "telc <level> vocabulary list" at positions 8–16. Applied equally to all five levels, so the A1/B1 vs
   A2/B2/C1 title test is not distorted.
3. Sitemap lastmod 2026-12-03 for the 11 changed pages; deploy-check.txt = `2026-12-03T12:55:58Z`.
- Not changed: `index.html` (byte-identical, verified with cmp), titles of A1/B1 (locked to 12-17),
  articles guide (locked to 12-07), A2/B2/C1 metadata (control group), `.htaccess`, word data.
Self-checks: 12 pages each one title/description/canonical/H1, descriptions ≤160 (start.html 144),
GA4 + og:image present, all JSON-LD parses, html.parser clean, 0 broken root-relative links,
sitemap well-formed with 12 unique URLs, no table rows touched.

## Live verification
NOT verified: the web fetch tool refused telcwords.com (PROVENANCE_REQUIRED) for both
deploy-check.txt and deploy-check.txt?t=…, the fourth unattended run in a row. Push confirmed on
origin/main (`c7e0181`). The owner can check https://telcwords.com/deploy-check.txt shows
`2026-12-03T12:55:58Z` and https://telcwords.com/start.html shows the H1 "TELC Vocabulary Lists, A1 to C1".

## Monthly review (December)
- Against baseline (28 d to 11-14): sessions +73 % (205 → 354), Google organic ×3.2 (30 → 96), Reddit
  +53 % (53 → 81), GSC impressions ×2.5 (289 → 727), clicks ×3.7 (19 → 70; baseline clicks likely
  understated). Bing organic flat (16 → 18).
- Against the November review (overlapping window): sessions +4 %, Google organic +14 %, impressions +31 %,
  clicks +21 %, CTR 10.4 → 9.6 %, position 7.5 → 8.7. Growth is slowing; new impressions are mostly
  low-position.
- What worked: the mid-November batch (impression level held); level list pages convert searchers
  well (B2 15 % CTR, ~60 % engagement). Not yet working: the four guide/grammar pages bring 0 clicks
  in 28 days; the two newest pages are not visible in search yet.
- German/Turkish/other-language queries (visible rows, 28 d): "telc b2 wortschatz" B2 pos 5.75, 4 impr,
  1 click (Nov: 4.5, 2 impr, 1 click); "b2 telc wortschatz" pos 10; "telc wortschatz" `/` pos 8.5, 2 impr
  (new); "telc b2 wortliste" pos 26 (Nov 26); "telc b1 wortschatz" pos 49.4, 5 impr (Nov 53.5, 2 impr);
  "wortschatz c1 deutsch liste pdf telc" pos 9; Turkish "telc a1 kelime listesi" pos 52 (Nov 52) and
  "telc almanca a2 kelime listesi pdf" pos 34 (new); two Russian queries at pos 1. By country: Germany 348
  of 727 impressions (48 %) and 47 of 70 clicks (67 %); India 87 impr / 10 clicks; Türkiye 15 impr,
  pos 11.9, 1 click; GA4 Türkiye 10 sessions (6 engaged).
- Recommendation: stay English-only. German-language queries show the B2 page already ranks top 6 for
  "telc b2 wortschatz" and the home page enters for "telc wortschatz", but volume is a handful of
  impressions; Turkish queries are ~2 impressions at positions 34–52. The 11-26 Wortliste sentence is only
  one week old; review again in the January monthly review. A German page would break hard rule 2.4 and
  is not worth it at this volume.

## Backlog changes
- Printable/PDF list moved up (three "pdf" queries now). start.html/home overlap item done (acted).
- Added: watch C1 position loss; GA4 engagement drop / internal-traffic filter question; guide pages
  with 0 clicks.

## Next steps
- 12-10 analytics: verdict on the articles guide retitle (now unlocked); check start.html position and
  whether `/` keeps "telc vocabulary list"-type queries.
- 12-17: A1/B1 title test verdict. 12-18: tips guide verdict.
- Content agent: printable/PDF-friendly level lists (print stylesheet first, no new page needed).
