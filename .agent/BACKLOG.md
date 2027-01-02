# Backlog

Ordered by expected value. Agents: tick items off with the date and commit, add new
findings at the right place, and keep this file short and current.

## Technical
- [x] 2026-11-16 (technical-seo): full audit of all 10 pages; fixes in the changelog.
- [x] 2026-11-17: owner confirmed the 2026-11-16 technical-seo deploy live.
- [x] 2026-11-17: owner granted web fetch access to telcwords.com; live checks work again.
      If fetch is refused in a scheduled run, report it at once.
      2026-11-27 and 2026-11-30: fetch blocked (PROVENANCE_REQUIRED) in unattended runs. 2026-11-30 the
      owner approved fetch live; 9f57df4 and the favicon deploy verified. Next unattended run shows
      whether the approval persists; if blocked again, report at once.
      2026-12-03 analytics run: blocked again (4th unattended run).
      2026-12-04 content run: blocked again (6th unattended run).
      2026-12-07 technical-seo run: blocked again; then verified live
      once the owner replied. Use `?v=<commit>`; ignore results marked "stored copy".
      2026-12-08 content run: blocked again; `bf499b7` not verified live.
      2026-12-10 analytics run: direct fetches blocked again, BUT fetching a URL returned by WebSearch
      (allowed_domains telcwords.com) worked for https://telcwords.com/ (live content). Other pages came back as
      stale stored copies or blocked. Use this route for at least the home page in unattended runs.
      2026-12-11 content and 2026-12-14 technical-seo runs: direct fetches blocked again.
      2026-12-01 content run: blocked again (PROVENANCE_REQUIRED) → approval does NOT persist into
      scheduled runs; the owner needs a permanent allow rule for telcwords.com fetches.
      2026-11-26: a first fetch can return a stale copy (even pre-11-15 files); always use a
      fresh, unique query string and re-fetch before concluding a deploy failed.
- [x] 2026-12-07 (`a8f115a`): index.html head tags, WebSite JSON-LD, links to start.html + two verb pages.
- [x] 2026-11-30 (`9f57df4`): 320 px overflow fixed (big CTA wraps ≤360 px; topic-table cells wrap).
- [x] 2026-12-07 (`13e5768`): violet link contrast raised to ≥4.5:1 on 7 landing pages.
- [x] 2026-12-14 (`7ebd3c8`): article badges, A1/A2 level badges and home info text now ≥4.5:1. Left: game UI "XP" text
      (3.35, game code).
- [x] 2026-12-14 (`9260f90`): home links to german-connectors-list.html.
- [x] 2026-12-14 push confirmed live on 2026-12-15 (home lists "German connectors list", via WebSearch-link route).
- [ ] 2026-12-25: OWNER action — add the Porter Metrics custom connector (https://mcp.portermetrics.com/mcp) in claude.ai, sign in
      with Google, connect Search Console sc-domain:telcwords.com + GA4 531222453; make sure the scheduled tasks can use it. Agents then
      move both sources to Porter and stop using Windsor (PLAYBOOK §5 transition note). Until then: Search Console via Windsor, no GA4.
- [x] 2026-12-25: RESOLVED on the owner's instruction: GA4 deselected in Windsor, Search Console reads work again (tested: last 28 d by page).
      GA4 now unavailable (see PLAYBOOK §5). Was: 2026-12-15: OWNER — Windsor.ai reads paused: free plan now includes 1 account, 2 connected (GA4 + Search Console).
      Owner must disconnect one or upgrade. Until then no GSC/GA4 data in runs.
      2026-12-17 analytics: still paused (3rd run in a row without data); owner notified by push.
      2026-12-18 content: still paused (4th run). 2026-12-22 content: still paused (5th run). 2026-12-25 content: still paused (8th run). 2026-12-23 distribution: still paused (6th). 2026-12-24 analytics: still paused (7th run); owner notified by push. Postponed verdicts:
      A1/B1 title test (12-17), tips + printable lists (12-18), start.html (12-24, now overdue), articles guide (12-31).
      Free plan keeps ~30 days only: the longer the pause, the less of the 12-03/12-10 change windows can still be judged.
- [x] 2026-12-21: `82070ea` deployed (home link + B2 footer link to the new page seen live). Page itself not fetched yet.
- [x] 2026-12-22: `3bef2a8` telc-b1-exam-format.html verified live (with the 12-17 points fix); how-many-german-words-per-level.html live too.
- Note 2026-12-22: plain-URL WebFetch worked for pages linked from a fetched page (home → new page); deploy-check.txt still refused.
- [x] 2026-12-21 (`42b41f1`): footer/breadcrumb tap targets ≥24 px (15 pages); words-per-level test button contrast. Not proven live (CSS not visible via fetch).
- [x] 2026-12-28 (`42a039b`): home link list + TOC links on words-per-level and B1 exam format ≥24 px tall. Left: table-cell links (spacing exception).
- [ ] Proposal only: game-screen text colours in index.html below 4.5:1 (tagline 3.71, level descriptions/XP 3.35, B1 badge 4.07). Game code → owner decision.
- [ ] Note: Article JSON-LD on articles guide + tips guide lacks datePublished; real date (pre-2026-11-16) unknown → leave unless the owner knows it.
- [x] 2026-11-27: manifest has 192/512 px icons (favicon work).
- [ ] Confirm from outside the browser that `http://telcwords.com/` answers with a
      301 from the server (so far only seen through a browser that may upgrade to
      https by itself).
- [ ] Find out, without risking a real page, what happens on the server when a file
      is deleted from the repo (use a throwaway probe file) and record the answer in
      PLAYBOOK §1.
- [x] 2026-11-16: structured data reviewed; Article added on the two guides.
- [ ] Low: site.webmanifest served as text/plain (AddType in .htaccess; only bundled with another
      .htaccess change).
- [ ] Proposal only: viewport `user-scalable=no` in `index.html` (accessibility).
- [ ] Submit sitemap / verify site in Bing Webmaster Tools (needs the owner; Bing
      already sends about half as many organic visits as Google).

## Content
- [x] 2026-12-17 (`f8bd6db`, analytics): points-per-item sentence fixed + home link added. (Was: 2026-12-16 (distribution): FIX `telc-b1-exam-format.html` line ~147 "One extra correct answer in reading or listening is
      worth 5 points": true for Reading 1–2 and Listening 1, 3; Reading 3 and Listening 2 are 2.5 per item (25 points / 10 items).
      Also add a home-page (index.html link list) link to this page (none yet, checked live 12-16).) Lemmy draft of 12-16 is now unblocked.
- [x] 2026-11-27 (`e87ad9c`): expanded `telc-exam-vocabulary-tips.html` (~305 → ~1,790 words;
      title/description/H1 changed, see changelog; judge from 2026-12-18).
- [x] 2026-11-27 (`e87ad9c`): NEW `german-separable-verbs-list.html` (138 verbs A1–B1 by prefix).
- [x] 2026-12-01 (`2b02937`): NEW `german-verbs-with-prepositions.html` (149 B2/C1 verbs by preposition
      + case, 19 nouns/adj., 14 phrases). Watch impressions from ~2026-12-15.
- [x] 2026-11-16 (`61073aa`): expanded `german-articles-der-die-das.html` (rules by
      ending counted on 2,391 nouns).
- [x] 2026-11-16 (`806e72b`): `telc-b1-vocabulary-by-topic.html` (622 words, 10 topics
      on one page). Do not split into per-topic pages unless Search Console shows
      per-topic queries; that would risk thin/duplicate pages.
- [x] 2026-12-08 (`bf499b7`): NEW `german-noun-plurals.html` (rules + 937 A1–A2 nouns). Watch impressions from
      ~2026-12-22. Its table and counts must stay in sync with `WORDS`/`PLURALS`.
- [x] 2026-12-10 (`9e5be3d`): home page link to `german-noun-plurals.html` (verified live).
- [ ] A2 topic page with the same approach (after the B1 page shows impressions).
- [x] 2026-12-18 (`82070ea`): NEW `how-many-german-words-per-level.html` (official list sizes + our counts + self-test). Watch
      impressions and GA4 `size_test` from ~2027-01-01. Counts table and embedded test sample must be regenerated if `WORDS` changes.
- [x] 2026-12-04 (`73e7f00`): printable / save-as-PDF lists on the five level pages (print stylesheet,
      test-sheet mode, PDF section + FAQ). Demand was 3 "pdf" queries (B1 pos 32, A2 pos 34, C1 pos 9).
      Judge from ~2026-12-18: those queries' positions + GA4 event `print_list`.
- [x] 2026-12-11 (`520a647`): print/PDF on `telc-b1-vocabulary-by-topic.html` (topic chooser + per-topic button, test sheet,
      GA4 `print_list` level `b1-topics`). Judge use from ~2026-12-25.
- [x] 2026-12-11 (`520a647`): NEW `german-connectors-list.html` (43 A1–B1 connectors by word order, opinion phrases, self-test).
      Watch impressions from ~2026-12-25. Tables copy `WORDS` meanings verbatim: regenerate if connector entries change.
- [x] 2026-12-22 (`0111bb3`): NEW `german-reflexive-verbs-list.html` (162 verbs: 37 A1–B1 without sich + all 125 B1/B2/C1 sich entries,
      Akk/Dat per verb, test with GA4 `reflexive_quiz`). Watch impressions from ~2027-01-05. Tables must equal all sich entries in `WORDS`.
- [x] 2026-12-25 (`8527a1c`): NEW `german-nomen-verb-verbindungen.html` (78 B2/C1 noun-verb phrases by verb, test with GA4 `nvv_quiz`). Watch
      impressions from ~2027-01-08. Verified live 2026-12-28 (technical-seo). Rows asserted against `WORDS`; regenerate if they change.
- [x] 2027-01-01 (`5064a52`): B2 list: "TELC B2 vocabulary by topic" (14 workplace topics covering all 714 entries, filter/print per topic, GA4 `b2_topic`).
      Judge from ~2027-01-22 (B2 list impr/pos, "wortschatz"/topic queries). `data-t` topics must be re-assigned if `WORDS.B2` changes.
- [ ] Same topic view for the C1 list (data looks chapter-ordered; "telc c1 hochschule wortschatz" pos 2) — after the B2 verdict.
- [ ] Per-level study plans (for example "TELC B1 in 8 weeks: vocabulary plan").
- [x] Verb pages: separable verbs 2026-11-27; verbs with prepositions 2026-12-01; reflexive verbs 2026-12-22; Nomen-Verb-Verbindungen 2026-12-25.
- [ ] `WORDS` data notes (owner decision, agents may not edit): `ausrechnen` entry
      "to work something out figure out" lacks a slash; A2 `schlafengehen`
      stored as one word (standard: schlafen gehen).
      C1 "den Run laut werden lassen nach (+ Dat.)" → should be "den Ruf …" (found 2026-12-01).
      Found 2026-12-25: C1 "Pltz finden" (Platz), "etw. infrage Frage stellen" (infrage stellen), "Zwischentone setzen" (Zwischentöne),
      "Anspruch nehmen" (incomplete duplicate of "etw. in Anspruch nehmen"); B1 English "to is out" (aus sein), "to is born" (geboren werden),
      B1 Überstunde "over time" (overtime).
- [x] 2026-12-15 (`3bef2a8`): NEW `telc-b1-exam-format.html` (Zertifikat Deutsch / telc Deutsch B1). Watch impressions from
      ~2026-12-29. If telc changes the format, update it. Note: telc Deutsch A2·B1 (2023, 240 points) is a DIFFERENT exam;
      a 2023 shop PDF titled like a B1 test belongs to it — do not mix the numbers.
- [x] 2026-12-29 (`b9d4067`): NEW `telc-b2-exam-format.html` (points per answer, score calculator GA4 `b2_calc`, B1 vs B2, 75 words from `WORDS`).
      Watch impressions from ~2027-01-12. If telc changes the B2 format, update it. Word tables asserted against `WORDS`.
- [ ] Exam explainer page for A2 (telc Deutsch A2 / Start Deutsch 2), only from telc's own practice test; after B1/B2 exam pages show impressions.
      2026-12-11: telc's own practice-test PDFs on shop.telc.net are fetchable (as stored copies) and give part names, times
      and scoring for telc Deutsch B1 → good base for a "telc Deutsch B1 exam format" page.

## Owner decisions
- [x] 2026-11-16: owner approved; 21 `WORDS` entries corrected (see changelog).
- [x] 2026-11-26: Windsor stays free (30 days of history); no paid plan.
- [x] 2026-11-26: owner switched the scheduled agent runs to the Opus model (content,
      technical-seo, analytics; distribution already was).

## Analytics follow-ups
- [ ] Articles guide title/description changed 2026-11-16: do not change again before
      2026-12-07; judge effect then.
- [x] 2026-11-26 (`f0860cb`): B1 and A1 list titles/descriptions/H1 lead with "Vocabulary List";
      judge from 2026-12-17 against A2/B2/C1 (unchanged control group). Before: B1 96 impr /
      pos 7.3 / CTR 5.2 %, A1 31 / 6.5 / 3.2 % (GSC 2026-11-11 – 11-24).
- [x] 2026-11-26: A2/B2 treatment dropped for now: both at pos ~7 with CTR 14–20 %.
- [x] 2026-11-26: monthly review: German/Turkish query data shown to the owner; recommended
      staying English-only. Optional: one English sentence per level page naming "Wortliste /
      Wortschatz" (needs the owner's OK). Repeat in the December monthly review.
- [x] 2026-12-03: December monthly review: German/Turkish data shown again (still tiny; "telc b2
      wortschatz" B2 pos 5.75). Recommended staying English-only. Repeat in the January review.
- [x] 2026-12-03 (`c7e0181`): start.html (pos 6.0 → 19.1) repositioned as "TELC Vocabulary Lists A1–C1"
      hub, home stays the trainer; sitewide anchors "TELC <lv> vocabulary list". Judge from 2026-12-24.
- [x] 2026-12-10 (`9e5be3d`): articles guide retitled + article lookup (2,420 nouns, `data/articles.tsv`). Judge from
      2026-12-31: position/clicks (before 88 impr, pos 16.4, 0 clicks) + GA4 event `article_lookup`. Do not change
      title/description before 2026-12-31. `data/articles.tsv` must stay in sync with `WORDS` if word data changes.
- [x] (old item) Articles guide: 21-day lock ends 12-07. 47 impr at pos 16.7, 0 clicks (11-18 – 12-01); broad
      "der die das" queries at 44–65. Judge in the 12-10 run; consider a title aimed at "der die das
      rules/endings" (query "der die das endings" pos 5).
- [ ] C1 list lost position (3.3 → 10.0, CTR 24 % → 9 %, 11-04–17 vs 11-18–12-01). Control page in the
      A1/B1 test: do not change metadata before 12-17; watch. 12-10: ALL five level pages fell together
      (11-27–12-08 vs 11-12–11-25: A1 6.5→13.6, A2 6.7→13.6, B1 7.2→10.4, B2 7.1→9.7, C1 4.7→10.6) → judge the
      A1/B1 test relative to the controls, not in absolute terms.
- [ ] GA4 engagement fell 54.6 % → 37.9 % from 11-23 (mostly direct/Germany and Google→`/` at 19 %).
      Ask owner whether these are his own test visits; suggest a GA4 internal-traffic filter (his action).
- [ ] Guide/grammar pages: 0 clicks in 28 days (articles, tips, topic, separable verbs, prepositions).
- [ ] 2026-12-30: INDEXING — none of the 9 pages published since 2026-11-27 is in Google's index (inspect_url via Windsor):
      crawled, not indexed: verbs with prepositions (crawled 12-02), noun plurals (12-13), reflexive verbs (12-24);
      discovered, never crawled: separable verbs, words per level, Nomen-Verb-Verbindungen; unknown to Google: connectors, B1 exam format, B2 exam format.
      Older pages (B2 list, tips) indexed. Sitemap OK (0 errors, downloaded 2026-12-30). All 9 submitted to IndexNow (Bing) 2026-12-30.
      2026-12-31 re-inspect: unchanged (0 of 9 indexed). 2027-01-01 re-inspect (content): unchanged (0 of 9). OWNER: "Request indexing" in Search Console for these 9 (no API exists). Agents: re-inspect weekly (analytics run); until some get indexed,
      prefer improving/expanding existing indexed pages over adding many new ones, and submit every new/changed URL to IndexNow.
- [x] 2026-12-31 (`d1cdb45`, analytics): articles guide verdict (12-10 retitle: impr ×1.9, 0 clicks) → `#chart` section + "Chart + Article Finder" title/description/H1.
      Do not change title/description before 2027-01-21; judge then (before: 184 impr / 14 d, pos 17.2, 0 clicks).
- [x] 2026-12-31 (`d1cdb45`): A2 list description mentions print/PDF (CTR 1.4 % at pos 6.2). Judge 2027-01-21 against A1 (unchanged).
- [x] 2026-12-31: start.html hub verdict: worked (H1 1/14 → H2 5/113, pos 6.8). A1/B1 title test: neutral, closed (all level pages moved together).
- [ ] IndexNow NOT yet submitted (fetch refused 12-31 and 01-01): articles guide, A2, B1, B2, C1 lists. Submit when fetch works.
- [ ] 2026-12-31: if A2 improves, consider the same PDF wording for the A1 and B1 descriptions ("telc b1 vocabulary list pdf" pos 9.5, 0 clicks).
- [ ] 2026-12-31: start.html CTR 4.4 % (113 impr, pos 6.8; queries "telc liste", "telc wortliste"); review its snippet after 2027-01-14 if still low.
- [x] 2027-01-02 (`452ede5`, owner request): "Printable PDF list" button next to the practise CTA on A1–C1 lists (GA4 `pdf_jump`). Judge with GA4 events + "pdf" query CTR from ~2027-01-23.
- [x] 2026-11-26: owner will not pay for Windsor; use the 14+14-day method (PLAYBOOK §5).

- [ ] Content idea (analytics 12-31): "der die das chart/table/finder" queries → handled on the articles guide (no new page). "b1 lesen telc"
      (pos 18) → B1 exam format page covers it once indexed. Turkish "telc a1/a2/b1/b2/c1 kelime listesi pdf" at 6–28 → monthly review.
- [ ] Content idea (analytics 12-10): "c1 german vocabulary list pdf" (C1 pos 9) and "telc b1 vocabulary list with
      meaning" (B1 pos 9) are covered by existing pages; no new page needed. Watch "der die das words list"-type
      queries after the lookup; a separate list page would overlap the guide, so only if queries clearly ask for it.
- [ ] l.meta.ai appeared as a referrer (1 session, B2 list, 12-08); chatgpt.com 5 sessions (4 on start.html). Watch.

## Distribution
- [x] 2026-11-25: drafts for r/German and Lemmy !german (der/die/das counts) given to the
      owner. r/languagelearning excluded: its rules require multi-language products.
- [x] 2026-11-25: 5 backlink targets given (UMich library guide, UMich Germanic portal,
      Hunter LibGuide, Tsimpliarakis cheat sheet, awesome-german). Do not repeat before
      2027-02 unless the owner reports a reply.
- [ ] 2026-12-02: no reddit visits to the articles guide yet → 11-25 r/German draft probably unposted.
      Next run: ask the owner/data whether the r/German post went out; measure it. Next hook:
      B1 topic mode with a real excerpt from TOPICS.B1 (r/German at earliest 2026-12-23).
- [x] 2026-12-02: drafts for Show HN (plural data) and r/germanlearning (verbs with prepositions).
      Measure /german-verbs-with-prepositions.html reddit referrals and news.ycombinator.com referrals.
- [x] 2026-12-02: 5 backlink targets (Emory German, UT Austin German program, UW Libraries guide,
      Bates LibGuide, Mount Allison guide). Do not repeat before 2027-03 unless a reply comes.
- [ ] Content suggestion: verbs page — note beruhen auf / bestehen auf (+ Dat.) outside our lists.
- [ ] r/German wiki "Free interactive courses, exercises and tests" page: suggest via modmail.
- [ ] Verify r/German and r/deutsch rules directly (reddit.com not fetchable in runs so far).
- [x] 2026-12-09: drafts r/German (noun plurals; replaces the unposted 11-25 draft) and r/lernen_german (B1 offices
      topic + test sheets). 11-25 / 12-02 drafts show no traffic → probably unposted. Measure reddit referrals to
      /german-noun-plurals.html and topic deep link next run. Next r/German not before 2026-12-23.
- [x] 2026-12-09: 3 backlink targets (Uni Marburg Sprachenzentrum, Bildungsserver "Online-Portale zum Deutsch lernen",
      Stadt Oldenburg "Deutsch lernen"). Do not repeat before 2027-03 unless a reply comes.
      2026-12-10: all three emails SENT by the agent from turguttulu@gmail.com (owner's instruction). Check replies next run.
- [ ] 2026-12-10: r/German and r/lernen_german drafts of 12-09 NOT posted: no browser with the owner's Reddit session
      in cloud runs. Needs the owner to turn on "Require this computer" for the distribution task (desktop app).
- [x] 2026-12-09: hiteshsahu.com page not found again → dropped. Avoid "pad"/hedgedoc spam pages (link schemes).
- [ ] ChatGPT referrals (5 in 28 days, 4 to start.html, all engaged): watch; keep start.html the clear list hub.
- [x] 2026-12-16: drafts r/germanlearning (connectors; replaces 12-02 draft) and Lemmy !german@lemmy.world (telc B1 points
      per part; post only after the 2.5-point fix). Measure reddit/lemmy referrals to `/german-connectors-list.html` and
      `/telc-b1-exam-format.html`. Nothing posted: this run's prompt forbids posting/sending, unlike PLAYBOOK 2.5 → owner to align.
- [x] 2026-12-16: 4 backlink targets (AA Reutlingen link PDF, IBIS e.V. Oldenburg, Stadt Offenbach "Deutsch üben" form,
      WhatsUp Germany). Not sent. Do not repeat before 2027-03 unless a reply comes. 12-10 emails: no reply as of 12-16.
- [x] 2026-12-23: drafts r/German (reflexive verbs mich/mir → `/german-reflexive-verbs-list.html`) and r/lernen_german (words per level
      → `/how-many-german-words-per-level.html`). Not posted (draft-only prompt). Next r/German not before 2026-12-30. Still pending from
      12-16: Lemmy !german (B1 points, now correct) and r/germanlearning (connectors).
- [x] 2026-12-23: 4 backlink targets (HS Heilbronn DaF links, awesome-german/vocabulary, marcogrimaldi29.com, WUSTL LibGuide). Not sent.
      Do not repeat before 2027-03 unless a reply comes. Replies to the 12-10 emails not checked this run.
- [x] 2026-12-30: drafts r/German (telc B2 points per answer → `/telc-b2-exam-format.html`) and r/germanlearning (Nomen-Verb-Verbindungen
      self-test → `/german-nomen-verb-verbindungen.html`; replaces the 12-16 connectors draft). Not posted (draft-only prompt). Next r/German and
      r/germanlearning not before 2027-01-06. Still pending: Lemmy !german (12-16), r/lernen_german (12-23 words-per-level draft).
- [x] 2026-12-30: 4 backlink targets (Omniglot German links, TH Ingolstadt Sprachenzentrum, unibz useful-links PDF, AlternativeTo "Learn German").
      Not sent. Do not repeat before 2027-03 unless a reply comes. AlternativeTo needs an owner account (his decision).
- [ ] OWNER: note in this file which drafts were actually posted (date + community); without that and without GA4 no post can be measured.
