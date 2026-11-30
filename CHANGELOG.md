# Changelog

## 0.1.4 - 2026-11-30

Bug fixes.

- A vowel initial now has to agree with the name it stands for. `O. Kovalenko`
  matched `Ivan Kovalenko`, and `Шевченко О. І.` matched `Шевченко А. А.`
  (1.0); both are now below the threshold. Readings in another language still
  count: `А.` matches Олена (Belarusian Алена), `О.` matches Александр
  (Ukrainian Олександр). The blind-set numbers are unchanged.
- The CLI reports a malformed CSV file (for example a field over the CSV
  module's size limit) as an error with exit code 2 instead of a traceback.
- Package metadata lists the supported Python versions and the issue tracker;
  CI tests Python 3.10 to 3.14.

## 0.1.3 - 2026-11-30

Published on PyPI: `pip install samename`. 0.1.2 was never uploaded: PyPI
rejected the classifier `Natural Language :: Belarusian`, which is not in its
list, so it was removed. No code changes.

## 0.1.2 - 2026-11-30

Published on PyPI: `pip install samename`. No code changes; this release adds the
workflow that builds the package and uploads it from GitHub releases.

## 0.1.1

Bug fixes.

- A word that mixes scripts is now read in the script most of its letters
  belong to, and look-alike letters are mapped into that script in both
  directions. Before, one Cyrillic look-alike inside a Latin word (`Ivаn`
  with a Cyrillic `а`) made the whole word Cyrillic and dropped its other
  Latin letters (`Ivаn Petrenko` / `Ivan Petrenko` scored 0.55, now 1.0).
- `dedupe` and `NameIndex.search` now find pairs where one name writes two
  parts as one word (`Anna-Maria Kovalenko` / `Annamaria Kovalenko`,
  `Bila Tserkva` / `Bilatserkva`). The blocking step also indexes every two
  adjacent parts joined together; `keys()` output is unchanged.
- Stress marks are removed before Unicode composition, so a grave accent on
  е / и no longer turns the letter into ѐ / ѝ and drops it
  (`Петрова` / `Пѐтрова` scored 0.885, now 1.0).
- Command line: the first row of a CSV / TSV read without a column name is
  skipped when it reads like a header (`name`, `full_name`, `ПІБ`, `ФИО` ...);
  before, a one-column file's header was searched as a name. New
  `--header` / `--no-header` options override the guess.
- Benchmark results are unchanged (blind set: precision 0.996, recall 0.987).

## 0.1.0

First release.

- `compare`, `score`, `is_match`: comparison of full East Slavic names
  (Ukrainian, Russian, Belarusian) across Cyrillic and Latin script, with an
  explainable result (`Match.explain()`, `Match.to_dict()`).
- Options: `cross_language` (on by default), `diminutives` and
  `gender_insensitive_surnames` (both opt-in).
- `NameIndex` and `dedupe` for searching and de-duplicating lists.
- `keys`: script-independent blocking keys.
- `samename` command line tool: `compare`, `key`, `search`, `dedupe`.
- Lexicon of about 370 given names and about 100 diminutives.
- Benchmark with a development set (`bench/run.py`) and a speed script
  (`bench/speed.py`), and a blind set (`bench/blind.py`) written without
  access to the matcher and run once: precision 0.996, recall 0.987.
