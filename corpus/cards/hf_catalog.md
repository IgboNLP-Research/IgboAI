# Data card — Hugging Face dataset catalog (`hf_catalog`)

## Source and method of collection

- **Source:** Hugging Face Hub datasets API,
  `https://huggingface.co/api/datasets?search=<term>&limit=50&full=true`.
- **Search terms:** `igbo`, `yoruba`, `hausa`, `naija`, `pidgin nigerian`,
  `masakhane`, `african languages`.
- **Method:** `scripts/corpus_fetch.py` queries each term, deduplicates by
  dataset id, and records `id`, `url`, `license`, `languages`, `tags`,
  `downloads`, `last_modified`, `matched_term`, sorted by download count.
- **What is stored:** `corpus/catalog/hf_datasets.json` — **metadata only**.
  No dataset content is downloaded or committed. Datasets remain on the Hub
  under their own licenses (see `corpus/SOURCES.md`).

## License and attribution

The catalog file itself is factual metadata. **Each listed dataset carries
its own license**, which governs any actual use of its data. A dataset
appearing in this catalog is *not* an endorsement that it is usable — it is
a pointer to be license-checked before ingestion.

Datasets whose license field resolves to `UNKNOWN` must be treated as
**"verify before use"**: unlicensed, not permissively licensed. The Hub's
license field is self-declared by uploaders and is frequently absent, wrong,
or inapplicable to re-uploaded third-party data.

## Update cadence

Weekly, with the rest of the ingestion workflow (Sundays 04:00 UTC). The
catalog is rebuilt in full each run; `new_since_last_run` diffs against the
previous file.

## Cumulative size

| As of | Datasets catalogued | New this run |
|---|---|---|
| 2026-08-07 | **0 (fetch failed — see below)** | 0 |
| 2026-08-15 | 278 | 0 |
| 2026-08-18 | 278 | 0 |
| 2026-08-23 | 286 | 8 |
| 2026-08-30 | 290 | 4 |
| 2026-09-27 | 291 | 1 |
| 2026-12-06 | 312 | 21 |

**2026-12-06:** verified by diffing dataset ids between this run's
`corpus/catalog/hf_datasets.json` and the prior commit's: 291 → 312, **zero
ids removed**, 21 ids added, matching `new_since_last_run` exactly. (A
naive `git diff` on the file looks much larger than a 21-dataset change
because, as the 2026-08-18 note below already explains, every entry's
`downloads`/`last_modified` fields refresh and the sort order shifts each
run — the id-set diff, not the byte diff, is what to trust.)

**2026-09-27 correction: the previous "2026-09-06" row (292, +2) does not
match `corpus/catalog/hf_datasets.json`.** This run's summary reports
`"total": 291"` with exactly one `new_since_last_run` entry, which only
arithmetically works out (290 + 1 = 291) if the catalog actually stood at
290 — the 2026-08-30 figure — going into this run, not 292. Read together
with the same-dated correction in `bbc_igbo.md` and flag 37 in
`wikipedia_ig.md`, all three sources agree: nothing from a "2026-09-06" run
is present in any committed file this run can see. Old value: 292. New
value: 291 (290 carried over + 1 new).

**2026-08-18:** verified directly by diffing dataset ids between this run's
`corpus/catalog/hf_datasets.json` and the prior commit's: identical 278-id
set, zero additions, zero removals. The file still shows as fully changed
in `git diff` because the catalog is rebuilt from scratch each run (per-
dataset fields like `downloads` and `last_modified` refresh even when the
member set doesn't change) — a byte-level diff is not evidence of new
datasets; `new_since_last_run` is the field to trust, and it agrees with the
id-set check here.

**Provenance gap:** the fetch recovered from the 2026-08-07 rate-limit
failure at some point before this run (the committed
`corpus/catalog/hf_datasets.json` already held 278 entries at the start of
this run, and `new_since_last_run` is empty), but no card update recorded
that recovery or an intermediate count. The table above cannot show when the
catalog actually filled in; treat the 278 figure as "current as of
2026-08-15" rather than as a stable long-run trend point.

## Notable datasets (first full listing — populated 2026-08-15)

This section was never filled in previously because every prior run either
failed (2026-08-07) or landed without a card update. With 278 entries now on
file and `new_since_last_run` empty, this is a survey of the current catalog
rather than a diff. By search term: `igbo` 50, `yoruba` 51, `hausa` 51,
`naija` 47, `masakhane` 46, `african languages` 22, `pidgin nigerian` 11
(terms overlap; totals don't sum to 278).

- **`HausaNLP/NaijaSenti-Twitter`, `HausaNLP/AfriSenti-Twitter`** — CC-BY-NC-
  SA-4.0, multi-way sentiment over Hausa/Igbo/Yoruba/Pidgin (and, for
  AfriSenti, a dozen more African languages) Twitter text. Directly relevant
  to Igbo sentiment work; non-commercial license restricts downstream use.
- **`Davlan/masakhanerV1`, `BlakBot/masakhaner`** — MasakhaNER, the standard
  African-language NER benchmark, includes Igbo. License field is `UNKNOWN`
  on both listings despite the underlying MasakhaNER release being CC-BY-
  4.0-ish in its paper/repo — **verify against the original MasakhaNER
  release before treating the Hub license field as authoritative.**
- **`Davlan/NaijaRC`** — CC-BY-NC-4.0 reading-comprehension set covering
  Igbo, Yoruba, and Hausa. Non-commercial.
- **`HausaNLP/Naija-Lex`, `HausaNLP/Naija-Stopwords`** — CC-BY-NC-SA-4.0
  lexicon/stopword resources spanning Igbo, Hausa, Yoruba.
- **`ccibeekeoc42/TinyStories_igbo`, `ccibeekeoc42/DollyHHRLHF_igbo`,
  `ccibeekeoc42/english_to_igbo`** — Apache-2.0/MIT Igbo instruction- and
  story-style parallel data, apparently machine-translated from the English
  originals (TinyStories, Dolly). Permissively licensed but MT provenance
  means the same MT-laundering caution as this card's Wikipedia sibling
  applies if used for MT training.
- **`Tommy0201/JW300_Igbo_To_Eng`** — built from JW300, a dataset whose
  withdrawal is already flagged as a standing precedent in
  `corpus/SOURCES.md`; this re-upload's `UNKNOWN` license needs verification
  regardless of the parent corpus's own history.
- **Long tail of `UNKNOWN`-license, low-download re-uploads**, notably the
  `michsethowusu/igbo-<lang>_sentence-pairs` series (Igbo paired with Shona,
  Tumbuka, Xhosa, Pedi, Yoruba, Kikuyu, etc.) — plausible bitext but
  unverified license and unverified sentence-alignment quality; "verify
  before use" per the license policy below.

## 2026-08-23 — 8 new datasets

All 8 arrived via the `african languages` / `yoruba` search terms rather than
a direct `igbo` match; one (`0xnu/igbo`) is Igbo-specific by id, the rest are
multi-language African-language bundles or catalogs that list `ig` among
many other language codes (or list no `languages` at all).

- **`0xnu/igbo`** — Apache-2.0, tagged `ig` directly. Worth a closer look on
  its own merits, not just as part of a bundle.
- **`rufatronics/african-languages-hplt-filtered`, `VelkroLM/african-
  languages-corpus`** — CC0-1.0 (public-domain-equivalent), both list `ig`
  alongside ten-plus other African languages (ha, yo, pcm-adjacent kr, ff,
  am, so, ti, wo, ln, lg, sn). Permissive license; worth checking how much of
  the bundle is actually Igbo before committing to ingest.
- **`rufatronics/african-languages-filtered`, `VelkroLM/african-languages-
  filtered`** — license `other` (not a standard SPDX identifier on the Hub);
  treat like an unclear license, i.e. read the dataset card before use, even
  though this is a step above `UNKNOWN`.
- **`VelkroLM/african-languages-catalog`** — license `UNKNOWN`, no
  `languages` field populated. **Verify before use.**
- **`VelkroLM/african-languages-speech`** — CC-BY-4.0 but no `languages`
  field populated; unclear from the catalog alone whether it actually
  contains Igbo speech data or just matched the `african languages` search
  term.
- **`michsethowusu/kikuyu-yoruba_sentence-pairs`** — license `UNKNOWN`, and
  not an Igbo pair (Kikuyu-Yoruba); listed here only because it matched a
  search term. Same `michsethowusu/*_sentence-pairs` family already flagged
  in the notable-datasets list below for its Igbo-paired siblings.

## 2026-08-30 — 4 new datasets

- **`michsethowusu/Code-170k-igbo`** — Apache-2.0, tagged `ig` only. By id
  this reads as ~170k code-generation/instruction examples with Igbo-
  language text, likely translated (machine or otherwise) from an English
  code-instruction corpus into the `michsethowusu` uploader's usual
  translated-pairs style (compare the `*_sentence-pairs` family already
  flagged in this card). Permissive license; worth a closer look at
  translation quality before use, same MT-provenance caution as the
  `ccibeekeoc42` entries above — code-instruction text machine-translated
  into Igbo is a plausible but unverified source of unnatural or
  code-switched Igbo.
- **`McGill-NLP/NaijaS2ST`** — license `UNKNOWN`, audio+text, speech-to-
  speech translation across English/Hausa/Igbo/Yoruba/Naija-Pidgin
  (10K-100K scale, per its size-category tag). If the license clears, this
  is directly relevant to Igbo ASR/TTS and speech-translation work, and is
  one of the few catalogued datasets pairing Igbo *speech* rather than text
  alone. **Verify before use.**
- **`CLEAR-Global/Hausa-Synthetic-ASR-Dataset-XTTS`** (CC-BY-4.0) and
  **`CLEAR-Global/TWB-voice-TTS-Hausa-1.0-sampleset`** (license `other`) —
  both Hausa-only (no Igbo tag), synthetic/TTS-derived ASR data from CLEAR
  Global (Translators without Borders). In scope per this project's
  Nigerian-language relevance policy, and the XTTS synthetic-ASR generation
  method is a technique that could transfer to bootstrapping Igbo ASR data
  where recorded speech is scarcer than text; worth reading the method even
  though the data itself is Hausa-only.

## 2026-09-06 — 2 new datasets (retracted, 2026-09-27)

**Retracted, not deleted, per this card's correction policy** (see the
cumulative-size table above): neither `Ngoziegonu1/ngonu-igbo-proverbs-
ai-challenge` nor `adedejimakinde/yoruba-normalization-pairs` appears in
the current `corpus/catalog/hf_datasets.json`, and the arithmetic in the
cumulative table only balances if this run never happened. Left in place
so a reviewer who has already acted on the original entries (e.g. started
a license check on either dataset) can see what changed; do not treat
either dataset as catalogued until a future run's `new_since_last_run`
surfaces it again.

- **`Ngoziegonu1/ngonu-igbo-proverbs-ai-challenge`** — license `UNKNOWN`, no
  `languages` field populated, but Igbo-specific by id and name (proverbs,
  "ai-challenge" suggesting a hackathon/competition dataset). **Verify before
  use** — both the license and, given the "challenge" framing, whether the
  proverbs are human-collected or themselves a model's output.
- **`adedejimakinde/yoruba-normalization-pairs`** — CC-BY-SA-4.0, tagged
  `yo` only, no Igbo content. In scope under this project's relevance policy
  as a Nigerian-language resource; text-normalization pair construction is
  also a methodology that could transfer to an Igbo orthography-normalization
  task (e.g. reconciling the Union-Igbo/ogonek/modern-Ọnwụ variation this
  card's Wikipedia sibling documents in flags 2 and 26), independent of the
  Yoruba-specific content itself.

## 2026-09-27 — 1 new dataset

- **`9jatesters/9javoice-igbo`** — CC-BY-NC-4.0, tagged `ig`. By name and id
  this is Igbo speech/voice data — directly relevant to Igbo ASR/TTS work
  per this project's core tasks, and one of only a handful of catalogued
  datasets pairing Igbo *audio* rather than text alone (compare
  `McGill-NLP/NaijaS2ST`, already flagged in this card's 2026-08-30
  section). Non-commercial license restricts downstream use; the catalog
  entry does not indicate sample count or hours of audio, so scale is
  unknown until someone opens the dataset card directly.

## 2026-12-06 — 21 new datasets

- **`HausaNLP/afrisenti-lid-data`** — CC-BY-NC-SA-4.0, language-ID data for
  AfriSenti, tagged `ibo` directly alongside `hau`, `yor`, `pcm` and others.
  Directly relevant to Igbo sentiment work (one of this project's core
  tasks) and useful as LID training/eval data ahead of any sentiment
  pipeline. Non-commercial license.
- **`HYUKI5/masakhane__masakhanews`** — AFL-3.0, tagged `ig` directly. By
  id and license this looks like a straight community mirror of
  `masakhane/masakhanews`, which is already catalogued (see the
  2026-08-15 notable-datasets list above) and remains in
  `corpus/catalog/hf_datasets.json` under its original id — this run added
  the mirror without removing the original. **Verify the mirror's content
  matches the original before treating it as an independent resource**;
  mirrors of Hub datasets can silently drift or be partial re-uploads.
- **`michsethowusu/igbo-chichewa_sentence-pairs`,
  `michsethowusu/igbo-ganda_sentence-pairs`** — two more entries in the
  `michsethowusu/*_sentence-pairs` family already flagged in this card
  (2026-08-23 section): `UNKNOWN` license, plausible bitext, unverified
  alignment quality. **Verify before use**, same caution as the rest of
  the family.
- **`ffatty/plaintext-wikipedia-full-nigerian-pidgin`** — CC-BY-SA-3.0, a
  full Nigerian Pidgin Wikipedia dump pre-extracted to plaintext. Not
  Igbo, but directly comparable in method to this project's own
  `wikipedia_ig` dump ingest (see `wikipedia_ig.md`) — worth a look at how
  its extraction handled the same markup-leakage and template-residue
  problems this project's pipeline has not fully solved, independent of
  whether the Pidgin text itself is ever used.
- **`Britzzy/nigerian-pidgin-evaluation`,
  `Seniorprfect/nigerian-pidgin-blindspot-eval` (UNKNOWN),
  `Ekobwoy/nigerian-pidgin-biology-evaluation` (UNKNOWN),
  `ALIPHATIC/nigerian-pidgin-blindspot` (UNKNOWN)** — four small Nigerian
  Pidgin evaluation sets (one domain-specific, to biology). In scope under
  this project's Nigerian-language relevance policy; evaluation
  methodology for a sister Nigerian language is also a plausible template
  for an eventual Igbo eval set. Three of the four need license
  verification.
- **`Aletheia-ng/TinyStories_yoruba`** — `UNKNOWN` license. A Yoruba
  TinyStories translation, the same shape as the already-catalogued
  `ccibeekeoc42/TinyStories_igbo` (2026-08-15 notable-datasets list) —
  same MT-provenance caution applies (likely machine-translated from the
  English original) if this or its Igbo sibling is ever used for
  generative fine-tuning.
- **`labari-voice/nigerian-pidgin-speech`** (license `other`),
  **`EYEDOL/naija-voices-hausa-split_0-0`, `EYEDOL/naija-voices-hausa-
  split_0-1`** (both `UNKNOWN`) — Nigerian Pidgin and Hausa speech data
  respectively; the two EYEDOL entries are shards of what is evidently one
  dataset. Relevant to this project's ASR/TTS task line by nearby-language
  example even before any Igbo-specific speech data appears. All three
  need license verification.
- **`African-Languages-Lab/fon-asr`, `African-Languages-Lab/gun-asr`,
  `African-Languages-Lab/baoule-asr`** — CC-BY-4.0 ASR sets for Fon, Gun
  (both Gbe languages, Benin/Togo) and Baoulé (Côte d'Ivoire, Kwa family).
  None are Nigerian or Igbo, but all three are low-resource West African
  languages with some tonal structure, which is exactly the kind of
  methodologically-transferable ASR work this project's relevance policy
  calls in scope — worth reading the data-collection method even if the
  audio itself is never used.
- **`ketanmore/LLaVA-Instruct-150K-13-African-Languages`** — CC-BY-NC-4.0,
  a multimodal (vision-language) instruction-tuning set spanning 13
  African languages including `ha` and `pcm` (no `ig`). In scope via the
  Nigerian-language languages present; the multimodal-instruction
  construction method could in principle transfer to an Igbo equivalent,
  though no Igbo data exists in this particular release.
- **`African-Languages-Lab/fgeval-main-2026-11`** (license `other`,
  multilingual) and **`African-Languages-Lab/all-lab-speech-raw-v2`**
  (`UNKNOWN`, no `languages` populated) — both too generically described
  to tell whether Igbo or any Nigerian language is actually covered.
  **Verify scope and license before use.**
- **`Africanvoice/yoruba_african_voices`** — `UNKNOWN` license, no
  `languages` field populated, but Yoruba speech by name. In scope under
  the Nigerian-language policy; **verify before use.**
- **`michsethowusu/hausa-tumbuka_sentence-pairs`** — `UNKNOWN`, Hausa
  paired with Tumbuka (not Igbo). Same uploader family as the two
  Igbo-paired entries above; listed here only because it matched a search
  term, per this card's standing practice of noting near-miss family
  members.

## Known limitations and quality flags

### 1. 2026-08-07 — all seven Hub queries failed; catalog written as `[]`

`corpus/catalog/hf_datasets.json` contains `[]` and the run summary reports
`"total": 0`. Verified directly from this runner:

```
GET https://huggingface.co/api/datasets?search=igbo&limit=3&full=true
  -> HTTP Error 429: Too Many Requests
```

The search terms include `igbo` and `masakhane`, which on a healthy run
should match well-known resources (MasakhaNER, MasakhaNEWS, MAFAND-MT,
Lacuna/IgboNLP releases, FLORES-200 derivatives). Zero results for all seven
terms is only consistent with total request failure — shared GitHub Actions
runner IPs are rate-limited by the Hub.

`fetch_hf_catalog` catches per-term exceptions and only warns to stderr, so
the run reported success. **Treat this run as producing no HF catalog data.**

### 2. Failure is silent *and* destructive — needs a pipeline fix

Two coupled defects, flagged for the reviewer (not fixed here; this card's
author does quality triage, not pipeline edits):

- **Unconditional overwrite.** `fetch_hf_catalog` writes `entries` to
  `hf_datasets.json` whether or not any query succeeded
  (`scripts/corpus_fetch.py:218`). This run was harmless — there was no
  prior catalog. On any *future* run, a transient 429 will overwrite an
  accumulated catalog with `[]`, silently losing it.
- **The loss then masquerades as novelty.** After such a wipe, the next
  successful run diffs against an empty `prev_ids` and reports **every**
  dataset as `new_since_last_run` — producing a large fake "new datasets"
  section in that run's PR.
- **The workflow gate can suppress triage.** `.github/workflows/corpus-ingestion.yml`
  counts `len(new_since_last_run)` toward the "did we fetch anything" gate.
  A wipe contributes 0, so an HF-only failure run could skip the triage step
  entirely and leave the wipe undocumented.

Suggested remedy for the reviewer to consider: track per-term success, and
skip the write (or merge into the existing catalog rather than replacing it)
when any term failed; surface a `failed_terms` list in the run summary.

### 3. Metadata-quality caveats that will apply once the fetch works

- `license` is read from `cardData.license` with a fallback, defaulting to
  the literal string `UNKNOWN`. Absent ≠ permissive. **As of 2026-12-06,
  174 of the 312 catalogued datasets (55.8%) carry `UNKNOWN`** — counted
  directly from `corpus/catalog/hf_datasets.json` (previous verified
  figure: 163/291, 56.0%, on 2026-09-27) — so this remains the majority
  case, not an edge case; do not filter or sort on license without first
  routing `UNKNOWN` entries to manual review.
- `languages` comes from self-declared card metadata and is often missing or
  wrong on African-language datasets; do not filter on it alone.
- `search` matches names and descriptions, so `naija` and `african languages`
  will pull in false positives, and datasets with no matching keyword in
  their card will be missed entirely regardless of relevance.
- The catalog captures a **snapshot**. Hub datasets are mutable and can be
  gated or withdrawn — JW300's withdrawal is the standing cautionary
  precedent (`corpus/SOURCES.md`). Re-verify license and availability at the
  moment of actual use, not from this file.

## Intended uses

- **Suitable:** discovery and triage — finding candidate Igbo and related
  Nigerian/African-language datasets worth a human license review.
- **Suitable:** tracking the ecosystem over time (what appears, what
  disappears, what gets re-licensed).
- **Not suitable:** as a license source of record. Always confirm on the Hub
  and in the dataset's own documentation before ingesting anything.
