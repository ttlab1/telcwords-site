# 2026-12-16 · distribution run

## Scope note
The stored prompt of this scheduled run says: do NOT post, comment, message, submit forms or sign in anywhere.
PLAYBOOK rule 2.5 (since 2026-12-10) lets this agent send emails and post itself. The run prompt is stricter and was
followed: nothing was sent or posted. The owner should align the playbook and the scheduled prompt (one of them is out of date).

## Checked
- Playbook, backlog, changelog to 2026-12-15, reports incl. distribution 11-25 / 12-02 / 12-09.
- New since the last distribution run: `german-connectors-list.html` (12-11), print/PDF on the B1 topic page (12-11),
  contrast fixes (12-14), `telc-b1-exam-format.html` (12-15).
- Windsor.ai: GA4 read failed — reads paused (free plan includes 1 account, 2 connected). No referral data this run;
  no numbers are guessed. Last known (12-09 report, GA4 11-11 – 12-08): reddit 97 sessions / 56 % engaged, google 113,
  direct 106, bing 21, chatgpt.com 5. Implication unchanged: Reddit is the strongest engaged referral channel.
- Gmail (read only): the three emails of 2026-12-10 (Uni Marburg SZ, DIPF/Bildungsserver, Stadt Oldenburg) have no reply yet.
- Live check: home page (via WebSearch link route) shows the 12-14 connectors link; it has NO link to the new
  `telc-b1-exam-format.html`, and that page itself could not be verified live (only the home page is reachable this way).

## Problem found on the site (not changed; content agent)
`telc-b1-exam-format.html` line 147: "One extra correct answer in reading or listening is worth 5 points". By the page's
own table that is wrong for Reading 3 (10 items, 25 points → 2.5 each) and Listening 2 (10 items, 25 points → 2.5 each).
5 points per item holds for Reading 1, Reading 2, Listening 1, Listening 3. telc's own Prüfungstraining sample chapter
(telc.net PDF) confirms "5 Punkte für jede richtige Überschrift, insgesamt 25 Punkte" for Reading 1.
Suggested fix: "worth 5 points in Reading 1–2 and Listening 1 and 3, and 2.5 points in Reading 3 and Listening 2".

## Community rules found
- reddit.com still not fetchable; mirrors showed no sidebars. Rules for r/germanlearning remain unverified first-hand;
  third-party summary (ReplyHey, Aug 2026): self-promotion restricted. A mirror of r/German/new showed a recent post sharing
  telc mock exams, so telc-exam content is on topic there; r/German stays blocked for us until 2026-12-23 anyway.
- Lemmy !german@lemmy.world (old.lemmy.world, stored copy): 344 readers, "RULES" heading with no rule text; quiet community,
  no visible self-promotion posts. The 11-25 Lemmy draft (der/die/das) was never posted, so this is not a repeat.
- Lemmy languagelearning@sopuli.xyz: 673 readers, rule 5 "No ads or spam", weekly thread. Not used.
- Turkish-language communities (r/Almanya-type, Ekşi Sözlük, DonanımHaber): no verifiable rules or suitable place found;
  Ekşi forbids promotion. Not used.

## Produced (nothing was posted)
1. r/germanlearning (English): connectors sorted by what they do to the verb (3 groups), "verb, comma, verb" check,
   weil/denn, nämlich, als/wenn; disclosure; one link to `/german-connectors-list.html`. Replaces the unposted 12-02
   r/germanlearning draft (verbs with prepositions): post only one of the two. All examples copied from the page.
2. Lemmy !german@lemmy.world (English): where the points are in telc Deutsch B1 (225 + 75, 60 % per half, points per item
   per part, retake rule as printed in telc's practice test), disclosure, link to `/telc-b1-exam-format.html`.
   Per-item numbers computed from the page's table (correct), not from the wrong sentence. Post after the page sentence is fixed.

## Backlink opportunities (fetched 2026-12-16; none repeat 11-25, 12-02, 12-09)
1. Agentur für Arbeit Reutlingen, "Linksammlung Online-Sprachlernangebote Deutsch" (PDF, Stand August 2026; has a
   telc/Goethe exam-prep category) https://www.arbeitsagentur.de/vor-ort/datei/linksammlung-online-sprachlernangebote-deutsch_ba232254.pdf
   — Balingen-Reutlingen.BCA@arbeitsagentur.de
2. IBIS e.V. Oldenburg, "Hilfreiche Links, Apps und weitere Tipps zum Deutsch lernen" (published 2026-01-08; section
   "Prüfungsvorbereitung") https://ibis-ev.de/hilfreiche-links-apps-und-weitere-tipps-zum-deutsch-lernen/ — info@ibis-ev.de
   (separate NGO from Stadt Oldenburg, contacted 12-10).
3. Stadt Offenbach, "Deutsch üben" (lists Langula, telc practice tests) https://www.offenbach.de/buerger_innen/bildung/deutsch-lernen/deutsch-ueben.php
   — no email; contact form https://www.offenbach.de/service/kontakt.php
4. WhatsUp Germany, "Free German Language Resources for Students (2026)" (English, 2026-06) https://www.whatsupgermany.com/education/free-german-language-resources-students/
   — hello@whatsupgermany.com
Skipped: integration-fulda.de "Deutsch üben" (no contact on page), Integreat Vogelsbergkreis/INVOS (fetch refused),
Göttingen PDF (2023) and Euskirchen PDF (2019) (stale), commercial "best websites" blogs (studygerman.io, langey,
deutschwunder, butterfluent: competitors' own lists), pad.geolab.space / hack.allmende.io (spam pads).

## Not done
- No site changes (by design). No GA4/GSC data (Windsor paused). Nothing posted or sent (run prompt).

## Next steps
- Content agent: fix the per-item points sentence on `telc-b1-exam-format.html`; add a home-page link to that page.
- Owner: Windsor (disconnect one account or upgrade); decide whether the distribution agent sends emails itself
  (playbook) or only drafts (this run's prompt); post at most one draft per community per week.
- Next distribution run: r/German allowed again from 2026-12-23 (12-09 plural draft is the pending candidate);
  check replies to the 12-10 emails and to any emails the owner sends from this list.
