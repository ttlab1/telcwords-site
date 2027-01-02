# Changelog

Newest entries at the bottom. One entry per run: date (UTC), agent, what changed,
commits. Record every title/description change with old and new text.

## 2026-11-14 · setup
- Imported the live site (15 files, byte-identical to the server) as `a3b0281`.

## 2026-11-15 · setup
- Hostinger Git auto-deployment connected by the owner; verified: pushes go live in
  about 5–20 s, dotfiles included (`d7e2a2f`, `5d52c2c`).
- Added `.htaccess`: 301 www → non-www, http → https (`6d236f5`). www redirect
  verified live; http redirect ends at https but the server hop was not observed.
- Added `og-image.png` (1200×630) and og:image / twitter:image tags on all 9 pages;
  `twitter:card` changed from `summary` to `summary_large_image`; all sitemap
  `lastmod` set to 2026-11-15 (`20244bf`).
- Added `.agent/` (playbook, backlog, changelog, reports) and blocked it from the web.

## 2026-11-16 · content
- New page `telc-b1-vocabulary-by-topic.html`: 622 B1 words from `WORDS` in 10 topics,
  study notes, FAQ, search filter (`806e72b`). Target: "German/TELC B1 vocabulary by topic".
- Expanded `german-articles-der-die-das.html` from ~330 to ~1,800 words: reliability of
  each gender ending counted on 2,391 pooled A1–C1 nouns from `WORDS` (`61073aa`).
  Title old: `German Articles: How to Learn der, die, das (With Examples) | TELC Words`
  Title new: `German Articles der, die, das: Rules by Ending | TELC Words`
  Description old: `Practical rules and memory tricks for German noun genders der, die, das, with real example words from the TELC A1 list. Free practice game included.`
  Description new: `Which endings mean der, die or das? We counted 2,391 nouns from our TELC A1–C1 word lists. See how reliable each rule is, plus the key exceptions.`
  H1 old: `German Articles: How to Learn der, die, das`; new: `German Articles der, die, das: Rules by Ending`.
  Removed an unverified exam claim from its FAQ (points lost in named exam parts).
- Internal links to the new page from `start.html` (Guides; articles link text also
  updated), `telc-b1-vocabulary.html` and `telc-exam-vocabulary-tips.html`; sitemap now
  10 URLs; deploy probe updated (`c6e781c`). `index.html` untouched.

## 2026-11-16 · content (follow-up, ordered live by the owner)
- `WORDS` corrections in `index.html`, mirrored in the A2/B1 list pages. A2: Überfall
  die → der. B1 English: Bank "bench / bank", bestehen "to pass (an exam) / consist of",
  Blitz "lightning", Fahrplan "timetable / schedule", Handtuch "towel", Höhe "height /
  altitude", Illustrierte "illustrated magazine", Kritik "criticism / review", Medikament
  "medicine / medication", Mitbestimmung "co-determination / having a say",
  Nahrungsmittel "food / foodstuff", Pass "passport", Schein "banknote / certificate",
  See "lake", Sprechstunde "consultation hour", Technik "technology / technique",
  sich wenden "to turn to / contact". B1 articles added: das Gift, die Quittung.
  B1 spelling: naß → nass. Word counts per level unchanged (6,224).
- Game: new B1 topic mode (home-screen chips, `/?level=b1&topic=<key>`, separate
  `seen_B1_t_<key>` progress; personal best and wrong-word list shared with B1).
  Tested in headless Chromium: topic and normal play, deep links, session end, no errors.
- Topic page: 622 → 636 words (14 corrected words added), a "Play these N words" button
  per topic; title/description/H1 changed only in the number.
- Articles guide rebuilt from corrected data: 2,391 → 2,394 nouns, -ung 257 → 258.
- Later the same day (owner request): the home-screen "B1 by topic" section was replaced
  by a chooser that opens when the B1 card is tapped ("All B1 words" or one of 10 topics).
  Other levels start directly; deep links unchanged. Tested in headless Chromium.

## 2026-11-16 · technical-seo
- NOT verified live: the web fetch tool refused telcwords.com in this unattended run.
  Local checks and headless rendering passed. See the report.
  2026-11-17: owner confirmed live: deploy-check.txt shows this run's probe and the B2
  list page works on his phone.
- `site.webmanifest` fixed: name, dark colours, only existing icons (`96b9928`).
- 9 landing pages: footer link to the B1 topic page, "telc gGmbH" spelling, theme-color,
  underlined in-text links and focus outline; level pages: Play buttons deep-link to the
  level, table cells wrap on phones; guides: Article JSON-LD + og:type article; articles
  guide links to the topic page; sitemap lastmod. No title/description/h1 changes.
  `index.html` and `.htaccess` untouched.

## 2026-11-25 · distribution
- No site changes. Report `.agent/reports/2026-11-25-distribution.md`: GA4 referral check
  (Reddit 82 sessions / 60 % engaged in 28 days, steady daily, all to `/`), community rules
  research, drafts for r/German and Lemmy !german (articles-guide counts), 5 backlink targets.

## 2026-11-26 · analytics (also November monthly review)
- Data: Windsor trial gives only 30 days, so no previous-28-day comparison; halves + baseline used.
  Report `.agent/reports/2026-11-26-analytics.md`.
- `f0860cb` (Opus subagent, reviewed): B1 and A1 list pages; A2/B2/C1 unchanged as control.
  B1 title old: `TELC B1 German Vocabulary List (2,098 Words with English) | TELC Words`
  B1 title new: `TELC B1 Vocabulary List: 2,098 German Words with English | TELC Words`
  B1 description old: `Complete TELC B1 German word list with English meanings and articles: 2,098 words you can search, learn and practise free with the TELC Words game.`
  B1 description new: `All 2,098 TELC B1 German words with der/die/das and English meanings. Search the list, revise 636 words by topic, then practise free in a quick game.`
  B1 H1 old: `TELC B1 German Vocabulary List: 2,098 Words with English`; new: `TELC B1 Vocabulary List: 2,098 German Words with English`.
  A1 title old: `TELC A1 German Vocabulary List (1,099 Words with English) | TELC Words`
  A1 title new: `TELC A1 Vocabulary List: 1,099 German Words with English | TELC Words`
  A1 description old: `Complete TELC A1 German word list with English meanings and articles: 1,099 words you can search, learn and practise free with the TELC Words game.`
  A1 description new: `All 1,099 TELC A1 German words with der/die/das and English meanings. Search the list or browse it by letter, then practise free in a quick game.`
  A1 H1 old: `TELC A1 German Vocabulary List: 1,099 Words with English`; new: `TELC A1 Vocabulary List: 1,099 German Words with English`.
  og/twitter title+description mirror the new title/description. A1: contextual links to the
  articles guide and the A2 list. Sitemap lastmod for both; deploy probe.
  Before (GSC 2026-11-11 – 11-24): B1 96 impr, pos 7.3, 5 clicks; A1 31 impr, pos 6.5, 1 click.
  Do not change these titles/descriptions again before 2026-12-17.
- Verified live 2026-11-26 ~15:50 UTC (second fetch; first fetch returned a stale copy).

## 2026-11-26 · analytics follow-up (owner replied live)
- Owner approved the German-term sentence. All five level pages (A1–C1) got one English paragraph
  after the topic list: `In German, a list like this is called a Wortliste or Wortschatzliste. This
  page is the TELC Words <level> Wortliste, with the article and an English meaning for every word.`
  No title/description/H1 changes. Sitemap lastmod 2026-11-26 for the five pages; deploy probe.
  Note for judging the A1/B1 title test: this body sentence went live the same day on all five
  pages, so it does not distort the A1/B1 vs A2/B2/C1 comparison.
- Owner decisions recorded in PLAYBOOK §5: no paid Windsor plan (14+14-day method); scheduled
  agent runs switched to Opus.
## 2026-11-26 · owner request: game modes
- `index.html`: new game types chosen per level in the level sheet — Meanings (unchanged),
  Articles (der/die/das buttons; article pill hidden until answered; speech says the bare
  noun before answering). Plurals mode is built and tested but ships with an empty
  `PLURALS` table until the owner approves the Wiktionary (CC BY-SA 4.0) data.
  Deep links: `/?level=a1&mode=articles` (also `&topic=` for B1). Storage per mode:
  `pb_/aw_/seen_<LEVEL>_article`; Meanings keys unchanged. `WORDS` byte-identical.
- Articles guide: CTAs and level row now open the Articles game. Sitemap lastmod.

## 2026-11-27 · content
- `e87ad9c` (Opus subagent wrote, lead reviewed): NEW https://telcwords.com/german-separable-verbs-list.html
  — 138 separable verbs from the A1/A2/B1 `WORDS` lists (A1 18, A2 67, B1 53), grouped by prefix,
  stored English and first level; rules (word order, modal, subordinate clause, Perfekt incl.
  vorbereitet/zubereitet exception, zu-infinitive, stress), inseparable and über/um/unter/durch
  sections, FAQ (FAQPage), Article + BreadcrumbList JSON-LD, search filter, CTAs /?level=a1|a2|b1.
- Tips guide expanded (~305 → ~1,790 words): words-per-day table from list sizes, sample week,
  game modes, nouns/verbs/phrases, common mistakes, 5-item FAQ. No exam facts stated.
  Title old: `How to Learn TELC Vocabulary Fast: A Practical Study Plan | TELC Words`
  Title new: `How to Learn TELC Vocabulary: Study Plan & Tips | TELC Words`
  Description old: `A simple, realistic plan to learn German vocabulary for TELC exams: daily sessions, spaced repetition, articles, collocations and review of mistakes.`
  Description new: `How to learn German vocabulary for telc exams: words per day for each level, a weekly routine, game modes, and tips for nouns, verbs and phrases.`
  H1 old: `How to Learn TELC Vocabulary Effectively`; new: `How to Learn TELC Vocabulary: A Study Plan with Tips`.
  Before (GSC last 28 days to ~2026-11-25): 11 impressions, pos 10.7, 0 clicks. Judge from 2026-12-18.
- Links: start.html Guides list; one contextual sentence on A1/A2/B1 list pages; footer row on all
  10 landing pages got "Separable verbs list". No title/description changes on level pages (A1/B1
  title test unaffected: all level pages got the same kind of body edit). Sitemap: 11 URLs, lastmod.
  `index.html` untouched. deploy-check.txt = 2026-11-27T10:35:41Z.
- NOT verified live: the web fetch permission for telcwords.com was not answered in this unattended
  run (PROVENANCE_REQUIRED). Push confirmed on origin/main (e87ad9c).

## 2026-11-27 · owner approved plural game
- `index.html`: `PLURALS` filled with 1,654 reviewed nouns (from 1,978 Wiktionary matches;
  324 dropped by review: mass nouns, months, plurals with another meaning, doubtful forms).
  Home text mentions plurals; credit line (Wiktionary via german-nouns, CC BY-SA 4.0).
  `data/plurals.tsv` publishes the list under the same licence. `WORDS` byte-identical.
- Deep link `/?level=<lv>&mode=plurals`. Tested in headless Chromium: all 1,654 nouns give
  4 distinct options with exactly one valid plural; no JS errors.
- Verified live 2026-11-27 12:40 UTC (probe + home page credit line). The first push
  (`1f804a6`) did not deploy within 3 minutes; a second probe-only push deployed at once.
  Same pattern as 2026-11-16: if a deploy does not appear, push a fresh probe once.

## 2026-11-27 · owner request · new favicon
- Replaced the old "tw" favicon with a new icon (owner request): two stacked word cards
  (teal behind, violet front) with a white W. Same file names overwritten
  (favicon-16x16.png, favicon-32x32.png, apple-touch-icon.png); added favicon.ico,
  favicon.svg, android-chrome-192x192.png / -512x512.png. Icon links in all 11 pages'
  `<head>` now carry `?v=2` (cache-busting) plus .ico and .svg links; manifest lists the
  192/512 icons. index.html game code verified byte-identical after the head edit.
- Same day, owner preferred concept C: favicon set redrawn as a violet rounded square with a
  white W and umlaut dots (Ẅ); icon links bumped to `?v=3`. The in-page logo (the gradient
  "T" box: `.logo-block` in index.html, `.brand i` on all landing pages) now shows the same
  icon via `background:url(/favicon.svg?v=3)`. The first favicon push (8c119d4) had not
  deployed; this push re-sends everything. index.html game code byte-identical.

## 2026-11-30 · technical-seo
- `9f57df4`: 320 px overflow fixed — `.play.big` CTA wraps under 360 px (all 10 landing pages),
  `td{overflow-wrap:anywhere}` on the B1 topic page. No text/title/description/H1 changes.
  Sitemap lastmod 2026-11-30 (10 pages). index.html, .htaccess, robots.txt untouched.
- Full audit: 0 self-check failures on 11 pages; no orphans; structured data unchanged.
- NOT verified live: web fetch blocked (PROVENANCE_REQUIRED). Probe = 2026-11-30T09:49:20Z.
- Update ~10:20 UTC: verified live after the owner approved fetch (probe 09:49:20Z, sitemap 11 URLs with
  11-30, new manifest → favicon deploy also live). Plain URLs and first queries can return stale cached copies.

## 2026-12-01 · content
- `2b02937`: NEW https://telcwords.com/german-verbs-with-prepositions.html — 149 verbs/verb phrases with
  preposition + case from the B2/C1 `WORDS` lists (Akk 77, Dat 72; auf+Akk 30, für+Akk 26, zu+Dat 16,
  mit+Dat 15, von+Dat 9), plus 19 nouns/adjectives and 14 fixed phrases (182 rows, all matched to `WORDS`
  by script). Guide: case rules with counted patterns, da-/wo- words, verb/noun pairs, FAQ (FAQPage),
  Article + BreadcrumbList, search filter, CTAs /?level=c1 and /?level=b2.
- Links: start.html Guides list; one sentence each in B2/C1 "How to learn" lists; footer row on all 10
  other landing pages. No title/description/H1 changes on existing pages. Sitemap 12 URLs.
  index.html untouched. deploy-check.txt = 2026-12-01T10:27:58Z.
- NOT verified live: web fetch PROVENANCE_REQUIRED again. Push confirmed on origin/main (2b02937).

## 2026-12-02 · distribution
- No site changes. Report `.agent/reports/2026-12-02-distribution.md`: Show HN draft (plural-data angle) and
  r/germanlearning draft (verbs with prepositions counts) for the owner to post; 5 new backlink targets
  (Emory, UT Austin, UW Libraries, Bates, Mount Allison). GA4 28 days to 12-01: reddit 79 sessions
  (63 % engaged), no reddit visits to the articles guide → 11-25 r/German draft probably not posted.

## 2026-12-03 · analytics (also December monthly review)
- Data: GSC 2026-11-04 – 12-01, GA4 11-05 – 12-02 (Windsor free plan, 30 days; halves method).
  Report `.agent/reports/2026-12-03-analytics.md`.
- `c7e0181`: start.html repositioned as the hub of all vocabulary lists (was a near-duplicate of the
  home page's "trainer" metadata; start.html fell 6.0 → 19.1 while `/` held ~5.9).
  Title old: `TELC German Vocabulary A1–C1: 6,224 Words, Free Trainer | TELC Words`
  Title new: `TELC Vocabulary Lists A1–C1: All 6,224 German Words | TELC Words`
  Description old: `Free TELC German vocabulary trainer for A1, A2, B1, B2 and C1. 6,224 words with English meanings, articles and a fast game to learn them.`
  Description new: `All TELC German word lists in one place: A1, A2, B1, B2 and C1 with English and der/die/das, plus topic and verb lists and a free practice game.`
  H1 old: `TELC German Vocabulary Trainer, A1 to C1`; new: `TELC Vocabulary Lists, A1 to C1`.
  og/twitter title+description mirror the new text; hero paragraph rewritten; level links now
  "Open the TELC B1 vocabulary list (2,098 words) →" etc.
  Before (GSC 11-18 – 12-01): 14 impr, pos 19.1, 0 clicks (11-04 – 11-17: 22 / 6.0 / 1). Judge from 2026-12-24.
- Same commit: anchor text `TELC <lv> vocabulary` → `TELC <lv> vocabulary list` on 62 links in 11 pages
  (all five levels alike, so the A1/B1 title test is unaffected). Sitemap lastmod 2026-12-03 (11 pages).
  index.html byte-identical. deploy-check.txt = 2026-12-03T12:55:58Z.
- NOT verified live: web fetch PROVENANCE_REQUIRED (4th unattended run). Push confirmed on origin/main.

## 2026-12-04 · content
- `73e7f00`: printable / save-as-PDF word lists on the five level pages (no new page). New section
  "Printable TELC <LV> word list (PDF)" (`#print`) with "Print / save as PDF" and "Print test sheet (English
  hidden)" buttons; A4 print stylesheet (tables only, two columns, print title + independence footer);
  search filter limits what prints; GA4 event `print_list`. Hero sentence links to #print; new FAQ
  "Can I download the TELC <LV> word list as a PDF?" (visible + FAQPage). No title/description/H1 changes.
  Word rows byte-identical; index.html untouched. Sitemap lastmod 2026-12-04 (5 pages).
  deploy-check.txt = 2026-12-04T10:32:17Z.
- NOT verified live: web fetch PROVENANCE_REQUIRED again. Push confirmed on origin/main.

## 2026-12-07 · technical-seo
- `13e5768`: link colour #8b5cf6 → #a78bfa on 7 violet landing pages (contrast now ≥4.5:1; was 3.57–4.07 on
  chips/CTA boxes). No text/title/description/H1 changes. Sitemap lastmod 2026-12-07 (7 pages).
  index.html, .htaccess, robots.txt untouched. deploy-check.txt = 2026-12-07T09:47:51Z.
- Repo audit of 12 pages: no failures beyond the known index.html head gaps.
- NOT verified live: web fetch PROVENANCE_REQUIRED again. Push confirmed on origin/main.
- Update ~12:30 UTC, `a8f115a`: index.html head (og:site_name, theme-color, WebSite JSON-LD) + home links to
  start.html, separable verbs, verbs with prepositions; game code byte-identical. Sitemap root lastmod 12-07.
  deploy-check.txt = 2026-12-07T12:30:04Z. Both 12-07 pushes and the 12-01/03/04 work verified live (owner approved fetch).

## 2026-12-08 · content
- `bf499b7`: NEW https://telcwords.com/german-noun-plurals.html — plural rules tested on 1,654 nouns (five steps give
  75% correct; die 94%, der 60%, das 60%) + 937 A1–A2 nouns with article, plural, English; search, print/PDF, test sheet.
- Links: start, A1, A2, articles guide, tips (body) + footer of all 11 other landing pages; duplicate footer link removed on the
  verbs-with-prepositions page. No existing title/description/H1 changed. index.html untouched. Sitemap 13 URLs.
  deploy-check.txt = 2026-12-08T10:32:18Z.
- NOT verified live: web fetch PROVENANCE_REQUIRED again. Push confirmed on origin/main.

## 2026-12-09 · distribution
- No site changes. Report `.agent/reports/2026-12-09-distribution.md`.
- GA4 11-11 – 12-08: reddit 97 sessions (56 % engaged), google 113, direct 106, bing 21, chatgpt.com 5 (4 on start.html).
  No reddit/HN sessions on the pages promoted by the 11-25 / 12-02 drafts → those drafts are probably unposted.
- Drafts for the owner: r/German (plural rules on 1,654 nouns; replaces the 11-25 draft), r/lernen_german
  (B1 offices topic + paper test sheets). Backlink targets: Uni Marburg Sprachenzentrum, Bildungsserver adult
  portal page, Stadt Oldenburg "Deutsch lernen".

## 2026-12-10 · analytics
- Data: GSC 2026-11-11 – 12-08, GA4 11-12 – 12-09 (halves method). Report `.agent/reports/2026-12-10-analytics.md`.
- `9e5be3d`: articles guide gets an **article lookup** (`#lookup`, 2,420 nouns from `WORDS` in new `data/articles.tsv`,
  lazy-loaded; GA4 event `article_lookup`) + intro link. Reason: its 5–20 queries are look-ups ("termin artikel in german",
  "der die das eltern", "der die das words list"); 21-day lock ended 12-07.
  Title old: `German Articles der, die, das: Rules by Ending | TELC Words`
  Title new: `Der, Die, Das Rules + Article Lookup for 2,420 Nouns | TELC Words`
  Description old: `Which endings mean der, die or das? We counted 2,394 nouns from our TELC A1–C1 word lists. See how reliable each rule is, plus the key exceptions.`
  Description new: `Der, die or das? Look up the article of 2,420 German nouns from TELC A1–C1, and learn which ending rules really work, tested on our word lists.`
  H1 old: `German Articles der, die, das: Rules by Ending`; new: `Der, Die, Das: German Article Rules and Noun Lookup`.
  og/twitter/Article JSON-LD mirror it; dateModified 2026-12-10. Before (GSC 11-25 – 12-08): 88 impr, pos 16.4, 0 clicks. Judge from 2026-12-31.
- Same commit: index.html home link list + "Noun plurals list"; game section byte-identical (cmp). Sitemap lastmod 12-10
  (`/`, articles guide). deploy-check.txt = 2026-12-10T12:56:13Z.
- Live: home page verified (new link present) via a WebSearch result link; direct fetches still PROVENANCE_REQUIRED;
  articles page returned only a stale stored copy → lookup not verified live.

## 2026-12-10 · distribution (owner follow-up)
- Owner instructed that the agent publishes outreach itself. PLAYBOOK rule 2.5 and §7 distribution updated (limits listed there).
- Sent from turguttulu@gmail.com: Uni Marburg Sprachenzentrum (sz@staff.uni-marburg.de), Bildungsserver/DIPF
  (d.hirschmann@dipf.de), Stadt Oldenburg (deutschlernen@stadt-oldenburg.de).
- Reddit drafts not posted: no browser with the owner's Reddit session in this cloud run.

## 2026-12-11 · content
- `520a647`: NEW https://telcwords.com/german-connectors-list.html — 43 A1–B1 connectors from `WORDS` in three word-order groups
  + two-part connectors, mix-ups, prepositions, opinion phrases B1–C1, self-test, FAQ. Title
  `German Connectors List A1–B1: Word Order + Examples | TELC Words`. telc B1 practice-test facts (writing = email reply,
  30 min, 3 criteria; speaking parts) from telc's own Übungstest 1 PDF.
- Same commit: B1 topic page gets print/PDF (topic chooser + per-topic 🖨 button, test sheet, GA4 `print_list` level `b1-topics`)
  + FAQ; no title/description/H1 change; word rows unchanged.
- Links: start, A2, B1, tips, topic page + footers of all 12 landing pages. index.html untouched. Sitemap 14 URLs, lastmod 12-11.
  deploy-check.txt = 2026-12-11T10:30:13Z.
- NOT verified live: web fetch PROVENANCE_REQUIRED again; push confirmed on origin/main.

## 2026-12-14 · technical-seo
- Audit of all 14 pages + config: no §4 failures; sitemap/robots consistent; no overflow, JS errors or layout shift locally.
- `9260f90`: index.html home link list + "German connectors list" (the only page without a home link). Game section byte-identical.
- `7ebd3c8`: contrast to WCAG AA: article badges on 13 landing pages (der #1d4ed8, die #be185d, das #15803d; white text),
  A1/A2 level badges (#15803d, #0f766e), home info text #9a9ac4. No text/title/description/H1 changes.
  Sitemap lastmod 2026-12-14 (all 14). deploy-check.txt = 2026-12-14T09:48:47Z.
- NOT verified live: direct fetches PROVENANCE_REQUIRED; home page via WebSearch link still showed the 12-10 state
  19 min after the push (probably a stored copy). Report `.agent/reports/2026-12-14-technical-seo.md`.

## 2026-12-15 · content
- `3bef2a8`: NEW https://telcwords.com/telc-b1-exam-format.html — telc Deutsch B1 (Zertifikat Deutsch) format table, points
  weighting, pass mark (60 % in written 135/225 and oral 45/75), grade bands, worked examples, one section per part with 82 words
  from `WORDS` (meanings verbatim), 8-week plan, FAQ. Title `telc Deutsch B1 Exam Format: Parts, Points, Pass Mark | TELC Words`.
  Facts from telc's own Übungstest 1 (revised ed.) + telc.net exam page; says telc Deutsch A2·B1 is a different exam.
- Links: start, B1 list, B1 topic page, tips, connectors + footers of all 13 landing pages. index.html untouched. Sitemap 15 URLs,
  lastmod 12-15. deploy-check.txt = 2026-12-15T10:28:02Z.
- Windsor.ai reads paused (free plan now allows 1 account, 2 connected) → no Search Console data this run.
- Live: 12-14 push confirmed (home shows connectors link via WebSearch route); new page NOT verified (PROVENANCE_REQUIRED).

## 2026-12-16 · distribution
- No site changes. Report `.agent/reports/2026-12-16-distribution.md`. Nothing posted or sent (run prompt forbids it; playbook 2.5 allows it → owner to align).
- Windsor.ai reads still paused → no referral data. No replies yet to the three 12-10 emails.
- Drafts: r/germanlearning (connectors by word order; replaces the unposted 12-02 draft), Lemmy !german (telc B1 points per part).
- Backlink targets: Agentur für Arbeit Reutlingen link PDF, IBIS e.V. Oldenburg, Stadt Offenbach "Deutsch üben", WhatsUp Germany.
- Found: `telc-b1-exam-format.html` says every reading/listening item is worth 5 points; Reading 3 and Listening 2 are 2.5 (backlog).

## 2026-12-17 · analytics
- Windsor.ai reads still paused (free plan 1 account, 2 connected): no GSC/GA4 data; nothing analysed or judged; no numbers.
  Report `.agent/reports/2026-12-17-analytics.md`. Owner notified.
- `f8bd6db`: `telc-b1-exam-format.html` sentence fixed (backlog item from 12-16).
  Old: `One extra correct answer in reading or listening is worth 5 points, while one gap in the Sprachbausteine is worth 1.5 points.`
  New: `One extra correct answer is worth 5 points in Reading 1 and 2 and in Listening 1 and 3, and 2.5 points in Reading 3 and Listening 2, while one gap in the Sprachbausteine is worth 1.5 points.`
  dateModified 2026-12-17; no title/description/H1 change.
- Same commit: index.html home link "telc B1 exam format"; head and game section byte-identical. Sitemap lastmod 12-17 (`/`, exam page).
  deploy-check.txt = 2026-12-17T12:50:21Z.
- Live: home page shows the new link (WebSearch-link route) → deployed. Exam page not verified (direct fetch PROVENANCE_REQUIRED, not in search index).

## 2026-12-18 · content
- `82070ea`: NEW https://telcwords.com/how-many-german-words-per-level.html — official list sizes (A1 ~650, A1+A2 ~1,250, Goethe B1
  ~2,400; none found for B2/C1), our counts from `WORDS` (new per level, cumulative 5,078 different entries), word types per level,
  receptive vs active, time arithmetic, 50-word vocabulary self-test (GA4 event `size_test`), FAQ, sources.
  Title `How Many German Words for A1, A2, B1, B2, C1? | TELC Words`.
- Links: home link list (head + game section byte-identical), start, A1 FAQ, B1 list, tips guide + footers of all 15 landing pages.
  Sitemap 16 URLs, lastmod 12-18. deploy-check.txt = 2026-12-18T10:29:24Z.
- Windsor.ai reads still paused → no Search Console data. NOT verified live (PROVENANCE_REQUIRED; search route gave a 12-17 stored copy).


## 2026-12-21 · technical-seo
- Audit of all 16 pages + config: no §4 failures; sitemap/robots consistent; no orphans, overflow, JS errors or layout shift locally.
- `42b41f1`: footer and breadcrumb links on 15 landing pages get 4px vertical padding (tap targets ≥24 px); "Start the test" button on
  how-many-german-words-per-level.html #8b5cf6 → #7c3aed (contrast ≥4.5:1). No text/title/description/H1 changes. index.html untouched.
  Sitemap lastmod 2026-12-21 (15 pages). deploy-check.txt = 2026-12-21T09:49:29Z.
- Live: 12-17 and 12-18 pushes confirmed (home link list + B2 footer, WebSearch-link route). This push NOT proven live (direct fetch
  PROVENANCE_REQUIRED; fetch tool strips CSS). Report `.agent/reports/2026-12-21-technical-seo.md`.

## 2026-12-22 · content
- `0111bb3`: NEW https://telcwords.com/german-reflexive-verbs-list.html — 162 reflexive verbs: 37 A1–B1 verbs stored without sich (with
  reflexive use noted) + all 125 sich entries of B1/B2/C1 verbatim; Akk/Dat label per verb (13 dative), "3rd"/"fixed"/"always sich"
  marks, pronoun table, dative rule, word order, Perfekt with haben, mistakes, 12-question test (GA4 event `reflexive_quiz`), FAQ.
  Title `German Reflexive Verbs List A1–C1: sich, mich or mir? | TELC Words`.
- Links: home link list (head + game section byte-identical), start, B1/C1 lists, tips, separable, prepositions, connectors + footers of
  all 15 other landing pages. Sitemap 17 URLs, lastmod 12-22. deploy-check.txt = 2026-12-22T10:38:15Z.
- Windsor.ai reads still paused → no Search Console data. Live: new page, home link and footers verified by WebFetch; also confirmed
  telc-b1-exam-format.html and how-many-german-words-per-level.html live.

## 2026-12-23 · distribution
- No site changes. Report `.agent/reports/2026-12-23-distribution.md`. Nothing posted or sent (run prompt is draft-only; playbook 2.5 still differs).
- Windsor.ai reads still paused → no referral data.
- Drafts: r/German (reflexive verbs: mich or mir?, link to the 12-22 page; replaces the unposted 12-09 plural draft this week),
  r/lernen_german (how many words for B1, link to the 12-18 page). Goethe B1 ~2,400 lexical units re-checked in the Goethe PDF.
- Backlink targets: Hochschule Heilbronn DaF link list, awesome-german/vocabulary (GitHub), marcogrimaldi29.com German resources, WUSTL Germanic LibGuide.

## 2026-12-24 · analytics
- Windsor.ai reads still paused (free plan 1 account, 2 connected): no GSC/GA4 data, 7th run in a row; nothing analysed or judged,
  no numbers. start.html verdict (due today) postponed with the other overdue verdicts. Owner notified by push.
- Data-free self-checks on all 17 pages + sitemap passed; no page changes. deploy-check.txt = 2026-12-24T12:55:40Z.
- Live: home page (WebSearch-link route, stored copy) shows the 12-22 state; deploy-check probe not verifiable (PROVENANCE_REQUIRED). Report `.agent/reports/2026-12-24-analytics.md`.

## 2026-12-25 · content
- `8527a1c`: NEW https://telcwords.com/german-nomen-verb-verbindungen.html — 78 Nomen-Verb-Verbindungen from `WORDS` (B2 20, C1 58) in 11 verb
  groups, stored German/English verbatim, own simpler verb + example per phrase; "you know the noun" table (15 nouns, 3 meaning shifts);
  sentence position, passive meaning, nicht/kein, stellen/stehen, six mistakes, 12-question test (GA4 event `nvv_quiz`), FAQ.
  Title `Nomen-Verb-Verbindungen List B2–C1: 78 German Noun-Verb Phrases | TELC Words`. One telc fact (B2 Sprachbausteine: grammar + vocabulary
  part) checked in telc's B2 Lernzielbeschreibung on telc.net.
- Links: home link list (head + everything from `</nav>` byte-identical), start, B2/C1 list tips, verbs with prepositions + footers of all 16
  other landing pages; report commit adds a link on the B2 list's word "Funktionsverbgefüge". Sitemap 18 URLs, lastmod 12-25.
  deploy-check.txt = 2026-12-25T10:32:29Z.
- Windsor.ai reads still paused → no Search Console data (8th run). NOT verified live (PROVENANCE_REQUIRED; search route gave 12-24 stored copies).
  Report `.agent/reports/2026-12-25-content.md`.
- Later the same day (owner reply): GA4 account deselected in Windsor (free plan = 1 account); Search Console reads work again
  (test pull, last 28 days by page: B2 list 28 clicks / 227 impr, home 25 / 215, B1 list 22 / 336, C1 14 / 148, articles guide 0 / 218 at pos 14.7).
  GA4 data no longer available via Windsor; no free alternative connector found. PLAYBOOK §5 updated.

## 2026-12-25 · analytics (owner reply in the 12-24 session)
- Owner: stop using Windsor.ai, find a free alternative; then chose "Windsor until Porter is connected". Free alternative found:
  Porter Metrics (free plan 3 accounts = GSC + GA4 fit, 30 days history, MCP reads free). PLAYBOOK §5 gets a transition note:
  Search Console via Windsor until Porter's tools appear, then both sources via Porter and no more Windsor.
  Direct Google API route checked: not possible (googleapis.com blocked by the workspace network allowlist).
- Prompts of the analytics and content scheduled tasks now point at PLAYBOOK §5 instead of naming Windsor; the distribution
  task followed on 2026-12-30 after the owner approved it (the first attempt was blocked by auto mode).
- Backlog: owner action item for connecting Porter. No site changes.

## 2026-12-28 · technical-seo
- Audit of all 18 pages + config: no §4 failures; sitemap (18) / robots consistent; structured data valid, FAQ text visible; no orphans,
  overflow, JS errors or layout shift locally.
- `42a039b`: tap targets ≥24 px for the home page link list (index.html `<head>` CSS `.seo-info nav` only; game scripts byte-identical) and for the
  table-of-contents links on how-many-german-words-per-level.html and telc-b1-exam-format.html. No text/title/description/H1 changes.
  Sitemap lastmod 2026-12-28 (3 URLs). deploy-check.txt = 2026-12-28T09:50:58Z.
- Live: 12-22 and 12-25 pushes confirmed (home link list, B2 links, Nomen-Verb-Verbindungen page fetched). This push: both changed guide pages serve,
  CSS change not provable (fetch strips CSS; deploy-check.txt refused). Report `.agent/reports/2026-12-28-technical-seo.md`.

## 2026-12-29 · content
- `b9d4067`: NEW https://telcwords.com/telc-b2-exam-format.html — telc Deutsch B2 part by part (format table, points per answer, writing/oral scoring,
  score calculator with GA4 event `b2_calc`, 60 % rule + grades + worked examples, B1 vs B2 table, reading/Sprachbausteine/listening/writing/speaking
  with 75 words from `WORDS`, 6-week plan, 6 FAQ). Title `telc Deutsch B2 Exam Format: Parts, Points + Score Calculator | TELC Words`.
  Facts from telc.net (B2 overview, B2 Handbuch) and telc's B2 Übungstest 1, checked this run.
- Links: home link list (head + everything from `</nav>` byte-identical), start, B2 list, B1 exam format, footers of all 17 other pages. Sitemap 19 URLs,
  lastmod 12-29. deploy-check.txt = 2026-12-29T10:31:12Z.
- Search Console via Windsor (Porter not yet present): B2 list now top page (34 clicks / 261 impr, 28 d); the 8 pages published since 11-27 have 0 impressions.
- Live: deployed (B2 list fetched with new link; new page fetched live). deploy-check.txt still refused. Report `.agent/reports/2026-12-29-content.md`.

## 2026-12-30 · distribution
- No site changes. Report `.agent/reports/2026-12-30-distribution.md`. Nothing posted or sent (run prompt is draft-only; playbook 2.5 still differs).
- No referral data: GA4 deselected in Windsor, Porter tools not present.
- Drafts: r/German (telc B2 points per answer + Reading 3 ad words, link to the 12-29 B2 exam page), r/germanlearning (10 Nomen-Verb-Verbindungen
  self-test, link to the 12-25 page; replaces the unposted 12-16 connectors draft this week).
- Backlink targets: Omniglot German links, TH Ingolstadt Sprachenzentrum self-study DaF page, unibz "Useful links – learning German" PDF, AlternativeTo "Learn German" tag (owner account needed).

## 2026-12-30 · content (owner reply: "if something needs doing, do it")
- Search Console inspect_url (Windsor, read-only) on all 9 pages published since 11-27: none indexed (3 crawled–not indexed, 3 discovered–not crawled,
  3 unknown). B2 list and tips guide indexed. Sitemap: 0 errors, downloaded 2026-12-30. Request indexing has no API → owner action.
- `70cbde5`: IndexNow key file `/95823853d230200aff1d50a03720b329.txt`; all 9 URLs submitted to api.indexnow.org (GET, empty responses; status not visible).
- PLAYBOOK §5: note on inspect_url / list_sitemaps and IndexNow. Backlog: indexing item rewritten.

## 2026-12-31 · owner decision
- Owner approved automatic IndexNow submission. PLAYBOOK §3.5: every agent submits new or substantially changed page URLs to IndexNow after
  live verification. Content task prompt updated (IndexNow step; prefer improving existing pages while the INDEXING backlog item is open;
  list unindexed URLs for the owner in the report).

## 2026-12-31 · analytics
- Search Console via Windsor (Porter tools not present; GA4 no data). GSC 12-02 – 12-29: 130 clicks, 1,762 impr, pos 8.9 (prev. report 76 / 935 / 8.9;
  baseline 19 / 289). H2 (12-16 – 12-29) 94 clicks vs H1 36: all level pages rose together → site-wide ranking recovery.
- Verdicts: start.html hub (12-03) worked (1/14 → 5/113, pos 6.8); A1/B1 title test neutral, closed; articles guide retitle (12-10) gave reach, 0 clicks.
- `d1cdb45`: articles guide: new `#chart` section (der/die/das chart from the page's own numbers), "Article lookup" → "Article finder".
  Title `Der, Die, Das Rules + Article Lookup for 2,420 Nouns | TELC Words` → `Der Die Das Chart + Article Finder for 2,420 German Nouns | TELC Words`.
  Description `Der, die or das? Look up the article of 2,420 German nouns from TELC A1–C1, and learn which ending rules really work, tested on our word lists.`
  → `Der, die or das? A free article finder for 2,420 German nouns (TELC A1–C1) and a der/die/das chart of the ending rules that really work.`
  H1 `Der, Die, Das: German Article Rules and Noun Lookup` → `Der, Die, Das Chart, Rules and Article Finder`. Judge from 2027-01-21 (before: 184 impr / 14 d, pos 17.2, 0 clicks).
- `d1cdb45`: A2 list description `Complete TELC A2 German word list with English meanings and articles: 1,049 words you can search, learn and practise free with the TELC Words game.`
  → `All 1,049 TELC A2 German words with der/die/das and English meanings. Search the list, print it or save it as a PDF, then practise free in a quick game.`
  (title unchanged). Judge from 2027-01-21 (before: 70 impr, pos 6.2, 1 click).
- `d1cdb45`: contextual links B1 list → B2 exam format; B2 + C1 lists → words per level. Sitemap lastmod (5 URLs). deploy-check.txt = 2026-12-31T12:54:36Z.
- inspect_url: still 0 of 9 new pages indexed. Live: all changes verified by direct WebFetch. IndexNow (new §3.5): submission of the 5 changed URLs refused by the fetch tool (PROVENANCE_REQUIRED) → not submitted. Report `.agent/reports/2026-12-31-analytics.md`.

## 2027-01-01 · content
- No new page (INDEXING item open; inspect_url: still 0 of 9 pages since 11-27 indexed). Search Console via Windsor (Porter not present; no GA4).
- `5064a52`: B2 list expanded: new `#topics` section "TELC B2 vocabulary by topic" (all 714 entries in 14 workplace topics, notes, key entries, example sentences,
  two-week plan), topic filter chips/select + topic print + `#topic-<key>` deep links, GA4 event `b2_topic`; "What is in" topics corrected to match the data;
  collocation tip examples replaced with real B2 entries; FAQ (+ FAQPage) about topics. Title/description/H1 unchanged.
- Links: start.html guide list and B1 topic page → `/telc-b2-vocabulary.html#topics`. Sitemap lastmod 3 URLs. deploy-check.txt = 2027-01-01T10:30:55Z.
- Live: B2 page verified via WebSearch-link fetch; direct fetches and IndexNow refused (PROVENANCE_REQUIRED) → IndexNow not submitted. Report `.agent/reports/2027-01-01-content.md`.

## 2027-01-02 · owner request (in the 12-31 analytics session)
- `452ede5`: A1–C1 level lists: secondary button "📄 Printable PDF list" next to the first "Practise TELC <lv> words now" button, jumping to `#print`
  (on B2 the print section sits ~15,000 px down on mobile, below the topic section). GA4 event `pdf_jump` (level). CSS `.pdf-jump` only; no
  title/description/H1 change; index.html untouched. Sitemap lastmod 2027-01-02 (5 URLs). deploy-check.txt = 2027-01-02T11:18:25Z.
- Reason: "telc b2 vocabulary list pdf" is the top visible query (20 impr, pos 5.4, 3 clicks in 12-02 – 12-29); 8 "pdf" query rows in total.
- Live: deploy-check and all five pages verified by WebFetch. No IndexNow submission (small UI change, not a substantial content change, §3.5).
- Judge: `pdf_jump` + `print_list` events once GA4 is available; "pdf" query CTR from ~2027-01-23.
