# Data card — BBC News Igbo (`bbc_igbo`)

## Source and method of collection

- **Source:** BBC News Igbo RSS feed, `https://feeds.bbci.co.uk/igbo/rss.xml`.
- **Method:** `scripts/corpus_fetch.py` parses the feed and appends one
  record per *previously unseen* article URL to
  `corpus/manifests/bbc_igbo.jsonl`. Deduplication is by SHA-1 of the URL.
- **What is stored:** `url`, `url_sha1`, `published`, `recorded`, and a
  fixed `note`. **Article body text is never fetched or stored.**
- **What is not stored:** article text, images, author bylines, comments,
  and — contrary to this card's previous description — **no `title`
  field**. Checked directly against `corpus/manifests/bbc_igbo.jsonl` on
  2026-08-15: every one of the 15 records to date has exactly the five
  fields above; none has a `title` key. The card previously described a
  stored headline field and reasoned about its narrowness as an
  attribution/privacy question. That description did not match the data
  on disk. Corrected here; if a `title` field is added to the fetcher in
  future, the license/attribution reasoning below about headline
  quotation would need to be revisited at that point, not before.

## License and attribution

- **License: none granted. BBC article text is copyrighted**, and the BBC
  Terms of Use do not permit redistribution.
- This is exactly why the pipeline stores **URL manifests only** (see
  `corpus/SOURCES.md`). The manifest is a pointer list; it enables a
  researcher to rebuild the text **locally**, for their own analysis, without
  this repository ever redistributing it.
- **Obligations on anyone using this manifest:** fetching the listed URLs is
  your own act under your own jurisdiction's text-and-data-mining exception
  (e.g. EU DSM Art. 3/4, UK TDM for non-commercial research). Do not
  redistribute the rebuilt text. Do not commit rebuilt text to this repo.
- **Attribution if quoting:** "BBC News Igbo", with the article URL.

## Update cadence

Weekly, alongside the rest of the ingestion workflow (Sundays 04:00 UTC).

**Coverage caveat:** an RSS feed is a *sliding window* — typically the most
recent ~10–20 items. A weekly poll of a feed this size will silently miss
articles if BBC Igbo publishes faster than the window drains between runs.
This run recorded 11 URLs spanning **2026-07-21 to 2026-08-06** (17 days),
which suggests the window currently holds more than a week of output and the
weekly cadence is adequate *for now*. This should be re-checked as volume
changes; a gap in `published` dates between consecutive runs is the symptom.

**2026-08-15 update:** runs are in practice landing every 2-8 days, not
weekly (2026-08-07, 2026-08-13, 2026-08-15 so far), so the sliding-window
risk above is being tested more often than the nominal cadence implies.
The three batches' `published` ranges are 2026-07-21 to 2026-08-06,
2026-08-07 to 2026-08-11, and 2026-08-15 (a single item) respectively — the
first two are contiguous, but there is a **4-day silence, 2026-08-12 to
2026-08-14, with zero recorded items** between the second and third batch.
At the batch-1 long-run rate (11 items / 17 days ≈ 0.65/day) a 4-day gap
with nothing published is plausible on its own, so this is flagged as an
observation to watch, not a confirmed miss — but it is exactly the symptom
the caveat above says to watch for, and it should be rechecked against the
live feed if it recurs or lengthens.

## Cumulative size

| As of | New URLs this run | Cumulative URLs |
|---|---|---|
| 2026-08-07 | 11 | 11 |
| 2026-08-13 | 3 | 14 |
| 2026-08-15 | 1 | 15 |
| 2026-08-18 | 2 | 17 |
| 2026-08-23 | 0 | 17 |
| 2026-08-30 | 6 | 23 |
| 2026-09-13 | 8 | 31 |
| 2026-09-20 | 8 | 39 |
| 2026-09-27 | 7 | 46 |
| 2026-11-29 | 14 | 60 |

Cumulative figure derived directly by counting and grouping lines in
`corpus/manifests/bbc_igbo.jsonl` by `recorded` date (60 total, 14 of them
`recorded: "2026-11-29"`), not accumulated from the prior card.

**2026-11-29 correction: the previous "2026-09-27: 8 new, cumulative 31"
row was wrong, and two intervening runs (2026-09-13, 2026-09-20) were never
triaged into this card.** Grouping every line in the manifest by `recorded`
date finds nine distinct dates, not seven: the previous table jumped
straight from 2026-08-30 to 2026-09-27 and skipped `recorded: "2026-09-13"`
(8 lines) and `recorded: "2026-09-20"` (8 lines) entirely — both of which
are genuinely present in the manifest on disk, unlike the phantom
"2026-09-06" date corrected in the prior entry. The old "2026-09-27: 8 new"
row also does not match a direct count: this run finds exactly **7** lines
with `recorded: "2026-09-27"`, not 8 (8 is the correct count for
`2026-09-13`, suggesting the two got conflated when the card-writing pass
was skipped for 09-13/09-20). Old cumulative value: 31. New value: 46
(23 verified + 8 + 8 + 7), with this run's 14 bringing the total to 60.
Read together with the matching two-runs-behind gap in `wikipedia_ig.md`'s
cumulative-size section: the triage pass, not the fetcher, is what fell
behind — both raw sources show real, undamaged data for 09-13 and 09-20.

**2026-09-27 correction: the "2026-09-06" row this table previously
showed (5 new, cumulative 28) does not exist in the manifest.** Grouping
every line by `recorded` date finds exactly seven distinct dates —
2026-08-07, 08-13, 08-15, 08-18, 08-23, 08-30, 2026-09-27 — with zero lines
recorded 2026-09-06. This run's 8 new lines bring the file from 23 to 31,
not from a prior 28 to 33. The previous card's 28/2026-09-06 figures, and
the matching flags 33–36 in `wikipedia_ig.md` (which describe a same-dated
Wikipedia run "read directly, in full"), describe a run that left no trace
in any of this run's three source files (this manifest, the HF catalog,
or the Wikipedia raw files — see the equivalent correction in
`wikipedia_ig.md`'s cumulative-size section and flag 37 there). Old value:
28. New value: 31 (23 verified real + 8 this run). Recommend to the
reviewer: check whether a 2026-09-06 commit was made and later reverted,
or whether that prior card update was written without a matching data
commit.

**2026-08-18 gap check:** the two new items are published 2026-08-17 and
2026-08-18, a 2-3 day gap since the last recorded item (2026-08-15). This is
back to the normal cadence the coverage caveat above expects, unlike the
4-day silent gap flagged on 2026-08-15.

**2026-08-23 gap check:** zero new items this run. The most recent recorded
`published` date is still 2026-08-18, so this is a **5-day silence
(2026-08-19 through 2026-08-23) with nothing recorded** — longer than the
4-day gap flagged on 2026-08-15 and, at the batch-1 long-run rate
(≈0.65 items/day), enough that a couple of items would statistically be
expected in that window. Flagged as an observation to check against the live
feed, not a confirmed miss (RSS feeds do have quiet news days), but this is
now the second gap of this shape and worth checking whether the sliding
20-item window is starting to drop items between the weekly-ish runs.

**2026-08-30 gap check:** the 6 new items are published 2026-08-24 through
2026-08-29 (checked directly against `corpus/manifests/bbc_igbo.jsonl`),
resuming immediately after the previous run's last recorded date
(2026-08-18). **The 2026-08-23 flag's suspected gap (2026-08-19 through
2026-08-23) is not covered by any item in this run either** — this run's
earliest new `published` date is 2026-08-24, not 2026-08-19. Since this
poll ran after the RSS window would have long since slid past that date
range, that 5-day span is now unrecoverable from this feed. Read together
with flag 2026-08-15's window-adequacy caveat, this is evidence (not proof)
that the sliding-window risk is real rather than hypothetical: a
weekly-ish cadence can permanently lose days of coverage, not just delay
them.

**2026-09-06 gap check — retracted, see the cumulative-size correction
above.** This entry described a run and a manifest state that do not
exist in `corpus/manifests/bbc_igbo.jsonl`; left here struck through in
spirit (not deleted, per this project's policy of correcting in place with
old/new values) rather than silently removed.

**2026-09-13 / 2026-09-20 gap check (backfilled this run, see the
cumulative-size correction above):** `published` ranges, checked directly,
are 2026-09-04 to 2026-09-12 (09-13 batch) and 2026-09-15 to 2026-09-19
(09-20 batch) — contiguous with each other and with the 09-27 batch's
2026-09-23 start, aside from an unremarkable ~3-day seam each time. No
gap-of-concern in this stretch; the only problem with this window was that
it was never written up, not that coverage was missing.

**2026-11-29 gap check: a ~58-day silent gap, more than double the
previous largest.** The last item recorded before this run
(`recorded: "2026-09-27"`) has `published` up to 2026-09-27 07:24 UTC; this
run's earliest new item is published 2026-11-24 13:52 UTC. That is
**2026-09-27 through 2026-11-24, roughly 58 days, with zero recorded
items** — far wider than the RSS feed's sliding window (~10-20 items), so
per the 2026-09-27 entry's reasoning this coverage loss is almost certainly
**permanent and unrecoverable from this feed**. **Recommend to the
reviewer:** this is the second gap of this unrecoverable size in three
runs (the first was 2026-08-29 to 2026-09-23); check the ingestion
workflow's actual run history rather than assuming the nominal weekly
cadence held, since an infrequently-running workflow would produce exactly
this symptom independent of feed window size.

**2026-09-27 gap check: a ~25-day silent gap, the largest yet recorded.**
Checked directly against `corpus/manifests/bbc_igbo.jsonl`: this run's 8
new items are published 2026-09-23 15:12 UTC through 2026-09-27 07:24 UTC;
the previous real batch (`recorded: "2026-08-30"`) tops out at 2026-08-29
15:12 UTC. That leaves **2026-08-29 through 2026-09-23, roughly 25 days,
with zero recorded items** — five times longer than the 5-day gap flagged
on 2026-08-23 and the largest gap this card has observed. At the
batch-1 long-run rate (≈0.65 items/day) this window would statistically be
expected to contain quite a few articles. Unlike the earlier, shorter gaps,
a 25-day span is almost certainly wider than the RSS feed's sliding window
(typically ~10–20 items), meaning this coverage loss is very likely
**permanent and unrecoverable from this feed** — not a "check next run"
observation. **Recommend to the reviewer:** treat this as confirmation, not
just a repeat of the standing coverage caveat, and consider whether the
ingestion workflow actually ran on its stated cadence between 2026-08-30
and 2026-09-27 — a 28-day span between runs would itself explain a gap
this size even with a healthy feed window, independent of the window-size
question.

## Known limitations and quality flags

Flags dated **2026-08-07** unless noted. The topical-skew and register
observations below were made against the live RSS feed at fetch time; they
are **not reproducible from the manifest alone**, since (see above) no
`title` field is actually persisted to `corpus/manifests/bbc_igbo.jsonl`.

- **Manifest only — zero tokens.** This source contributes nothing to corpus
  size until someone rebuilds it locally. It is a *pointer* asset.
- **Topical skew.** Of the 11 headlines recorded, 6 concern violent crime or
  death (killings, a collapsed building, sexual assault, bodies found). This
  is normal news-cycle composition, but a corpus built from BBC Igbo will
  carry a strong negative-event and named-victim skew. Relevant for sentiment
  work (label priors will be badly unbalanced) and for anyone fine-tuning a
  generative model on it.
- **Privacy: named private individuals.** Several headlines name
  non-public-figure victims of crime. Anyone rebuilding the text should treat
  it as containing personal data about identifiable people and handle it
  accordingly — this is a stronger constraint than the copyright one for EU/UK
  researchers, and it does not expire when copyright arguments do.
- **Register.** BBC Igbo is edited, standard-orthography, journalistic Igbo
  with consistent diacritic marking — from the headlines, notably higher
  orthographic quality than the Wikipedia batch (see
  [wikipedia_ig.md](wikipedia_ig.md)). Valuable as a *reference register*
  precisely for that reason.
- **Not verified:** whether BBC Igbo articles are human-written or partly
  translated from BBC English. Worth establishing before treating this as
  gold-standard native Igbo.
- **2026-08-15 — no headline field is actually stored.** See the corrected
  "Source and method" section above. Practical effect: nothing in
  `bbc_igbo.jsonl` itself supports topic filtering, keyword search, or the
  kind of per-item skew check performed for this card at fetch time (the
  topical-skew and register flags above). A reviewer or future card author
  working from the manifest alone, without also capturing feed content at
  fetch time, cannot repeat that check — only `url` and `published` are
  available for any such analysis going forward.
- **2026-11-29 — one item this run has an empty `published` field.**
  `https://www.bbc.co.uk/igbo/live/cvn0d2jkrj28t...` (note the `/live/` path
  segment, unlike every other URL's `/articles/` segment) has
  `"published": ""`. Checked directly: this is the only record in the
  60-line manifest with an empty `published` value. Live-blog-style BBC
  pages evidently do not carry a fixed RSS `pubDate` the way article pages
  do. Practical effect: any date-based analysis (the gap checks above, or a
  future per-item join against republish/update times) will silently
  mis-sort or crash on this record if it assumes `published` always parses.
  **Recommend to the reviewer:** either filter out `/live/`-path URLs at
  fetch time (they are a different content type from the articles this
  manifest otherwise indexes) or have the fetcher fall back to `recorded`
  when `pubDate` is absent, rather than writing an empty string.

## Intended uses

- **Suitable:** building a locally-rebuilt monolingual news corpus for LM
  adaptation; NER (dense in Nigerian person, place, and organisation names);
  topic classification; a high-quality orthographic reference for
  diacritic-restoration evaluation.
- **Suitable:** longitudinal tracking of Igbo news vocabulary, using the
  manifest alone as a URL index.
- **Not permitted:** committing rebuilt article text to this repository, or
  redistributing it in any dataset release.
- **Use with care:** sentiment and safety work, given the topical skew above.
