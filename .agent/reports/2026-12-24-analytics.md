# 2026-12-24 · analytics run (weekly; not a monthly review: December review was 2026-12-03, next in the first January run)

## Data access
- Windsor.ai: `get_fields` worked for `searchconsole` and `googleanalytics4`; both `get_data` pulls (GSC by date/page, last 28 days;
  GA4 by date/source-medium/landing page, last 28 days) were refused: "reads are paused because you have 2 accounts connected
  (googleanalytics4: 1, searchconsole: 1) and your Free plan includes 1 account".
- 7th run in a row without data (since 2026-12-15). No numbers are given or guessed. Last known numbers: 2026-12-10 report
  (GSC 11-11 – 12-08: 76 clicks, 935 impressions, avg position 8.9; GA4 11-12 – 12-09: 364 sessions, google organic 118,
  direct 112, reddit 97, bing 20). Baseline (28 d to 11-14): 205 sessions, 19 clicks, 289 impressions.
- Owner notified by push notification during the run.

## Not possible without data (postponed)
- Queries at positions 5–20, low-CTR pages, pages losing ground, new referrers, content ideas from queries.
- Verdicts now overdue: A1/B1 title test (12-17), tips guide + printable lists (12-18), start.html hub repositioning (due today, 12-24).
  Coming: articles guide retitle + lookup (12-31), B1 topic print view and connectors page (12-25), exam format page (12-29),
  words-per-level page (01-01), reflexive verbs page (01-05).
- Note for the first run with data: the Windsor free plan only returns ~30 days, so by then the windows around the
  12-03 and 12-10 changes will have partly rolled out of reach. Judge with what is left and say so.
- No titles or descriptions changed (no data reason; the A1–C1 list pages are a running test/control group).

## Data-free checks (all passed; no site changes needed)
- 17 pages: one title, one description (≤160), self-canonical, one H1, lang="en", viewport, GA4 tag, og:image, twitter card;
  all JSON-LD parses; html.parser clean; 0 broken root-relative links; titles and descriptions unique.
- Internal links: every page has 16 inbound links from the other 16 pages (footers) → no orphans.
- sitemap.xml well-formed, 17 unique URLs = 17 pages; robots.txt points at it.

## Changed
- Only `deploy-check.txt` (= `2026-12-24T12:55:40Z`) and the .agent files (this report, changelog, backlog). No page edits.

## Live verification
- Direct WebFetch of https://telcwords.com/ and /sitemap.xml: refused (PROVENANCE_REQUIRED), as in earlier unattended runs.
- WebSearch-link route: home page fetched (stored copy, retrieved 11:03 UTC): renders, link list shows "Reflexive verbs list",
  "telc B1 exam format", "How many words per level" → the 12-22 state is live.
- deploy-check.txt probe after the push (`606b179`): direct fetch refused (PROVENANCE_REQUIRED) → probe NOT verified live; push confirmed on origin/main. No page changed, so nothing on the live site depends on it.

## Next steps
- Owner: restore Windsor reads (disconnect one of the two accounts, or upgrade). If only one stays, keep Search Console
  (rankings, queries, CTR drive this agent's work; GA4 adds sources and events).
- First run with data: all postponed verdicts in one go, then the normal 5–20 position work.
