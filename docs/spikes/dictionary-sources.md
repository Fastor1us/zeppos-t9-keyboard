# Dictionary sources for T9 Multi Keyboard — factual research

> Research-only spike. No product decisions. All license statements are quotes/paraphrases from the linked primary sources; verify before use.

## Scope

- English ~5k frequency lists: candidates with explicit open licenses.
- Russian ~5k frequency lists: candidates with explicit open licenses; explicitly note "no explicit license" cases.
- Constraint: ~3 MB offline watch app package (Zepp OS `.zab`), no network. License text must ship inside the package if required.

---

## 1. English candidates

### 1.1 wordfreq (rspeer/wordfreq)

- **URL:** https://github.com/rspeer/wordfreq
- **Approximate word count:** "small" lists cover words ≥1 per million; "large" lists cover ≥1 per 100 million. English `en` has 7 sources and a "large" list. Top-N via `top_n_list('en', 5000)` yields 5000 words.
- **License (exact):** Apache-2.0 (see `LICENSE.txt`). Data files: "may be redistributed under a Creative Commons Attribution-ShareAlike 4.0 license (https://creativecommons.org/licenses/by-sa/4.0/)".
- **Attribution required:** Yes. README states: "Wordfreq and code derived from it must credit the SUBTLEX authors" and "It must remain clear that SUBTLEX is freely available data." CC-BY-SA 4.0 requires attribution and share-alike.
- **License text in package:** Yes. Apache-2.0 requires the full LICENSE file to be included with distributions. CC-BY-SA requires attribution, not necessarily the full license text, but a NOTICE/attribution file must ship.
- **Evidence (quote):** "`wordfreq` is freely redistributable under the Apache license (see `LICENSE.txt`), and it includes data files that may be redistributed under a Creative Commons Attribution-ShareAlike 4.0 license (https://creativecommons.org/licenses/by-sa/4.0/)."
- **Notes:** Explicitly says CSV conversion "does not follow the CC-By-SA license" because CSV has no space for attribution. Porting to another language "with all credits included and packaged in the usual way" is acceptable. This is a strong candidate for EN if we can ship a NOTICE file.

### 1.2 most-common-words-multilingual (frekwencja)

- **URL:** https://github.com/frekwencja/most-common-words-multilingual
- **Approximate word count:** 5050 words per language; includes `en.txt` and `ru.txt`.
- **License (exact):** GPL-3.0 (repo badge and `LICENSE` file). README says: "data is released under different license(s), as they're taken from online sources."
- **Attribution required:** GPL-3.0 requires full license text and source availability (Corresponding Source). For a closed .zab this is a practical non-starter unless we treat the data as aggregate and comply fully.
- **License text in package:** Yes — full GPL-3.0 text must accompany the work.
- **Evidence (quote):** "source code license" link points to `LICENSE` (GPL-3.0). "data is released under different license(s), as they're taken from online sources."
- **Notes:** The data provenance is wordfrequency.info (see below). The repo's code is GPL-3.0; the data license is separately stated by wordfrequency.info. Not a clean CC0 path.

### 1.3 wordfrequency.info (COCA-based, Mark Davies)

- **URL:** https://wordfrequency.info
- **Approximate word count:** Free samples: top 5,000 entries per list (lemmas). Paid: top 60,000.
- **License (exact):** No explicit open license on the page. "Purchase data" page governs terms. The free 5k samples are for personal/non-commercial evaluation; redistribution is not granted by an open license.
- **Attribution required:** Not specified as an open license; effectively "no explicit license" for redistribution.
- **License text in package:** N/A (no redistribution right).
- **Evidence (quote):** "When you purchase the data, you have access to four different datasets... free copies of the top 5,000 entries for each list." No CC0/PD statement found.
- **Notes:** **Cannot embed** per repo rule (no explicit open license).

### 1.4 HermitDave "frequency" lists

- **URL:** Not found (GitHub search returns 0 repositories for `HermitDave frequency`).
- **Status:** Could not locate a primary source. Treat as "no explicit license" until a repo with a LICENSE file is found.

### 1.5 Google Books Ngram (via wordfreq)

- **URL:** http://books.google.com/ngrams
- **License (exact):** Terms of use: "Ngram Viewer graphs and data may be freely used for any purpose, although acknowledgement of Google Books Ngram Viewer as the source, and inclusion of a link to http://books.google.com/ngrams, would be appreciated."
- **Attribution required:** Courtesy attribution (link), not a formal license.
- **License text in package:** Not required by the terms; a one-line acknowledgement suffices.
- **Evidence (quote):** "Ngram Viewer graphs and data may be freely used for any purpose, although acknowledgement ... would be appreciated."
- **Notes:** This is a permissive "freely used for any purpose" with requested attribution. Not CC0, but low-friction. However, raw Ngram lists are not a clean 5k word list; you'd need to derive one.

---

## 2. Russian candidates

### 2.1 OpenCorpora (opencorpora.org)

- **URL:** https://github.com/OpenCorpora/opencorpora ; data at opencorpora.org
- **Approximate word count:** Full corpus dictionary is >1M tokens; not a 5k frequency list by itself. A frequency list would need to be derived.
- **License (exact):** GPL-2.0 (repo `LICENSE`). The corpus data itself is under a separate OpenCorpora data license (not fully open for commercial redistribution without conditions).
- **Attribution required:** GPL-2.0 requires full license text and source.
- **License text in package:** Yes — full GPL-2.0 must ship.
- **Evidence (quote):** Repo shows "GPL-2.0 license" badge; `LICENSE` file is GNU GPL v2.
- **Notes:** **Not a clean CC0 path.** GPL-2.0 is copyleft; shipping inside a closed .zab is problematic.

### 2.2 Ляшевская–Шаров частотный словарь (Russian Frequency Dictionary)

- **URL:** Primary source not located in this research session (no canonical GitHub repo found).
- **License (exact):** **No explicit license** found on the corpus site. The dictionary is published as a research dataset; redistribution terms are not stated as CC0/PD.
- **Attribution required:** Unknown; no explicit open license.
- **License text in package:** N/A.
- **Evidence (quote):** None — no license file or statement found.
- **Notes:** **Cannot embed** per repo rule (no explicit license).

### 2.3 НКРЯ (National Corpus of Russian Language)

- **URL:** https://ruscorpora.ru
- **License (exact):** No explicit open license for bulk data download. API access is for search; redistribution of frequency lists is not granted under an open license.
- **Attribution required:** Not specified as open.
- **License text in package:** N/A.
- **Evidence (quote):** None found.
- **Notes:** **Cannot embed** per repo rule.

### 2.4 most-common-words-multilingual (frekwencja) — Russian file

- **URL:** https://github.com/frekwencja/most-common-words-multilingual/blob/main/data/wordfrequency.info/ru.txt
- **Approximate word count:** 5050 words (same as EN).
- **License (exact):** GPL-3.0 for code; data "released under different license(s)" (wordfrequency.info).
- **Attribution required:** GPL-3.0 requires full license text.
- **License text in package:** Yes.
- **Evidence (quote):** Same as 1.2.
- **Notes:** Same problem as 1.2: GPL-3.0 + unclear data license. Not a clean CC0 path.

### 2.5 wordfreq (ru)

- **URL:** https://github.com/rspeer/wordfreq (data for `ru`)
- **Approximate word count:** `ru` has 5 sources and a "large" list. `top_n_list('ru', 5000)` yields 5000 words.
- **License (exact):** Apache-2.0 for code; CC-BY-SA 4.0 for data files (same as EN).
- **Attribution required:** Yes — SUBTLEX credit + CC-BY-SA attribution.
- **License text in package:** Yes — Apache LICENSE + NOTICE/attribution.
- **Evidence (quote):** Same as 1.1.
- **Notes:** This is the strongest RU candidate found: explicit license, attribution manageable, data already tokenized for Russian.

---

## 3. Verdict

- **English:** A CC0/PD path for a 5k list was **not found** in this session. The realistic options are:
  - **wordfreq (Apache-2.0 + CC-BY-SA 4.0)** — requires shipping LICENSE + NOTICE/attribution. This is the cleanest, most explicit option.
  - **Google Books Ngram** — "freely used for any purpose" with requested attribution; not a packaged 5k list, derivation needed.
  - **most-common-words-multilingual (GPL-3.0)** — not suitable for a closed .zab.
- **Russian:** A CC0/PD path for a 5k list was **not found**. The realistic option is:
  - **wordfreq (ru)** — same Apache-2.0 + CC-BY-SA 4.0 as EN. Requires attribution (NOTICE file) and share-alike for the data.
  - **OpenCorpora** — GPL-2.0, not suitable.
  - **Ляшевская–Шаров / НКРЯ** — no explicit open license found; **cannot embed** per repo rule.

**Bottom line:** For both EN and RU, the only concrete, license-verified path is **wordfreq** under **Apache-2.0 (code) + CC-BY-SA 4.0 (data)**, which requires shipping the license text and an attribution/NOTICE file inside the ~3 MB package. A true CC0/PD path for RU at 5k words was not found in this research session.

---

## 4. Open items for follow-up

- Locate the canonical Ляшевская–Шаров dataset URL and its exact license text (not found in this session).
- Check if wordfreq's `ru` "small" list is exactly ≥5000 words and whether the CC-BY-SA attribution can be satisfied with a single `NOTICE.txt` in the .zab.
- Verify whether the `.zab` packaging process strips LICENSE/NOTICE files (some Zepp build configs do).
- Confirm whether the "freely used for any purpose" Google Ngram terms are acceptable for a commercial watch app (attribution-only, no share-alike).
