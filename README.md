# CsvBindingReceipt

[配布ZIPをダウンロード](./CsvBindingReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Find which input column really supplied a CSV dictionary value.**

日本語（配布ZIP内: `README.ja.md`） · MIT · free offline Python standard library only. Verified with CPython 3.12.16. No package installation, network, accounts, real CSV logs, or external database access.

## Why

The same dictionary value can come from a different column. Duplicate CSV headings can overwrite an earlier value; a later missing duplicate can overwrite it with `restval`, even though the earlier cell was present. When too many fields are present, assigning their list to `restkey` can overwrite an ordinary field of that name. A reader migration therefore needs more than a check of output values or row lengths.

CsvBindingReceipt compares an old and candidate `csv.DictReader` configuration on fixed synthetic text fixtures. It records the parsed fields, exact ordered dictionary entries, input-slot provenance, raw record and physical line ranges. It finds the fewest authorized setting changes that restore selected old observations and protect selected candidate observations across fixtures and named readers.

## Quick start

Use Python 3.12 with standard-library `csv`; actual verification uses CPython 3.12.16. From the extracted folder:

```sh
python3 csv_binding.py plan examples/01-equal-value-origin-repair.json --out receipt.json --export repaired
python3 csv_binding.py check examples/01-equal-value-origin-repair.json receipt.json
python3 csv_binding.py probe repaired/recipe.json --out replay.json
python3 repaired/replay.py repaired/recipe.json
```

Example 01 uses header `code,qty,qty` and first data row `A,7,7`. The candidate infers duplicate headings, so `qty = 7` comes from field index 2. The old reader consumes the source header and overrides it with `code,qty,qty2`, so the same value comes from field index 1 (zero-based indices). Restoring only the selected origin while protecting candidate `code = A` requires one fieldnames edit; score `[1,8]`. An assertion about the value alone would not have detected the change. Actual receipt and standalone output are in `walkthrough/receipt.json` and `walkthrough/native.json`.

Example 02 starts `code,extra\nA,old,surplus\n`. Candidate `restkey="extra"` clobbers the ordinary value `old` with a list `['surplus']`. Old `restkey=null` stores surplus under the null key. The selected repair changes `restkey` to the explicitly allowed `"overflow"`, restoring `extra = old` from slot 1, maintaining `code = A`, and minimizing collateral change under the declared observations. Score `[1,4]`. See `walkthrough/restkey-receipt.json`. Examples 15 and 16 correctly hold for conflicting cross-fixture targets or a locked change; 34 examples and exact expected statuses/scores are in `examples/index.json`.

## Contract JSON (version 1)

- `fixtures`: 1–4 names mapped to bounded synthetic CSV **text**, not filenames. Names match `[A-Za-z][A-Za-z0-9_]{0,23}`. Each fixture is at most 2,048 Unicode scalar values, at most 32 raw CSV records and at most 32 fields per record under an admissible parse. CR, LF, CRLF and quoted embedded newlines are kept exactly. No encoding detection or file reads for fixture contents; make synthetic fixtures only.
- `probes`: 0–8 distinct queried names, each null or string <=48 Unicode scalar values. Null is the actual Python `None` key, distinct from string `"None"`, an empty string, and a missing key.
- `readers`: 1–8 named configurations shared across every fixture. Each has `old` (complete configuration) and `choices` (six ordered arrays of 1–8 distinct permitted alternatives). First choice is baseline candidate, singleton is locked. Configuration fields:
  - `delimiter`: comma, semicolon, tab (`"\t"`), or pipe.
  - `quote`: `double` (`"`), `single` (`'`), or `none` (QUOTE_NONE). Strict parsing, doubled quote escaping, no separate escape character. `skipinitialspace`: true/false, applied to ASCII spaces after the delimiter/start of field.
  - `fieldnames`: null (infer first raw record and consume it, even if blank); list of <=32 strings (explicit names, do **not** consume a header); or `{"replace":[...]}` (access inferred first record, then set `DictReader.fieldnames` to replacement names, so data starts at second record). Empty name list and duplicate names are legal and visible. Explicit/replacement names <=48 scalar values; inferred names come from the supplied text.
  - `restkey`: null or bounded string <=48; key receiving extra fields as a list, potentially overwriting an existing name.
  - `restval`: null or bounded string <=48; value filling missing trailing names, which can overwrite earlier duplicate entries.
- `targets`: 1–1000 unique `(fixture,reader,row,metric)`. Example `{"fixture":"Main","reader":"Data","row":0,"metric":"origin:0","target":"old"}`. `old` restores old observation; `current` protects baseline candidate. `row:null` selects fixture/reader metrics `header`, `raw_records` (including header and blank records), `row_count`. Otherwise `row` is zero-based **emitted data-row ordinal** (0–31), not a stable identifier across reordered data. A missing ordinal is an explicit absent-row sentinel. Data-row metrics:
  - `fields`: original parsed fields, `mapping`: ordered `[key,value]` entries, `origins`: ordered `[key,source]` entries. Keys can be null; list representation avoids JSON object key coercion. Source is `{"kind":"field","index":i}`, `{"kind":"overflow","indices":[...]}`, or `{"kind":"missing"}` (restval; no particular missing duplicate index claimed).
  - `start_line`,`end_line`: 1-based physical line boundaries; `raw_index`: zero-based raw record ordinal; `reported_line`: actual DictReader line_num (matched CPython 3.12.16); `missing`, `overflow`: counts compared with configured header width.
  - `value:i`, `origin:i`: keyed readings for zero-based probe index; each explicitly indicates `present` and includes `value` if present. Missing key, present null value, and missing row are distinct.

## How it works

Independent character state machine for the supported strict CSV dialects, then binding model preserving insertion order and duplicate-key overwrite semantics. Validate each reader/fixture profile with real `csv.reader` and `csv.DictReader` on a `StringIO(newline='')` stream. For each emitted row, feed a separate synthetic tagged row of the same width into actual DictReader with the same resolved header/restkey and a distinct missing sentinel. The surviving slot tags expose source indices/overflow groups independent of original field equality; this does not modify original fixture text. The test oracle independently perturbs one input slot at a time and observes actual DictReader output. Source index refers to parsed fields, not byte offsets.

Enumerate choices by number of changed `(reader,field)` sites. At first feasible depth, compare all candidates at that depth. Minimize changed `(fixture,reader,row,metric)` observations over the union of row ordinals vs baseline, then lexicographic choice indices (reader name sort, fields in delimiter/quote/skipinitialspace/fieldnames/restkey/restval order, locked fields omitted). Each distinct candidate profile is checked against real native behavior; cache limited to 256 configurations. Any disagreement aborts rather than asserting a solution. An invalid candidate (strict syntax error or record/field bound) is excluded. An invalid old or baseline candidate holds rather than inventing a target observation.

Statuses: `match` (candidate satisfies all selected observations), `repair` (minimum within declared choices), `hold_infeasible` (no feasible authorized combination), `hold_cap` (proof incomplete at cap), `hold_invalid` (invalid old/baseline fixture). `--cap` can reduce the default 25,000 evaluations, including the baseline. Holds never export selected settings; normal holds exit 0 with their status, malformed data/model mismatch exits 2. JSON/input receipt maximum 24,000,000 bytes, and generated receipt exceeding it is refused; reduce fixture/reader/probe count. Existing output files/dirs are not overwritten. `check` recomputes the receipt including Python version and canonical JSON input SHA-256; it is reproducibility, not a digital signature.

Export creates `recipe.json`, `observations.json`, `replay.py`. The exported `replay.py` runs the real CSV reader/provenance probes with just its recipe, without importing the planner/model or original contract. `probe` reruns model and native checks. No user CSV files or application code are edited. A human can map the selected structured settings to application changes after reviewing the receipt.

## Verification

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
```

- Independent native oracle: 174 contracts, 1,440 combinations (1,429 valid, 793 feasible); 1,668 profiles (1,657 valid), 1,997 emitted rows, 42,902 metric observations matched. 48 binary sites (`2^48` nominal) find a proven one-edit result in 49 evaluations; cap 48 holds.
- Dense matrix: exhaustive short strings across three parser regimes, 55,986 parse profiles (42,446 valid). 28,800 binding profiles (24,576 valid; syntax/bound errors excluded), 32,768 emitted rows, 761,856 metric observations matched three ways: model, native tagged row, independent one-position perturbation. Includes explicit/automatic/replaced/empty/duplicate headings, missing/overflow collisions, empty and blank records, CR/LF/CRLF, quoted delimiters and multiline spans, BOM, Unicode, NUL, limits.
- CLI 34 examples: 31 repair, one match, two infeasible holds; 32 standalone native replays + 32 probes, 34 fixture/reader profiles, 42 emitted rows, 894 metric observations; 35 negative checks, four invalid-baseline/old holds and one cap hold. Actual result JSON in `verification/`.

## Primary sources and existing differences

- [Python 3.12 csv documentation](https://docs.python.org/3.12/library/csv.html#csv.DictReader) documents automatic vs supplied fieldnames, extra/missing row handling, dictionaries, dialect/strict behavior and line counting. [CPython csv implementation](https://github.com/python/cpython/blob/main/Lib/csv.py) shows the implementation's binding steps; this artifact verifies the installed 3.12.16 runtime, not current main. Line reporting is implementation-dependent and checked in runtime rather than assuming it is always equivalent across releases.
- [csvkit csvclean](https://csvkit.readthedocs.io/en/latest/scripts/csvclean.html) documents reporting nonmatching column counts and optional cleaning. This tool focuses on duplicate-name/extra-field/missing-field collision and origin-sensitive migration evidence, protects other readers/fixtures and searches only authorized setting changes rather than cleaning or padding the source CSV. Comparison is from documented behavior; csvkit itself was not executed.

## Limits

This is not a general CSV validator or spreadsheet importer. Strict fixed subset, no alternate escaping, doublequote=False, float/NULL quoting modes, custom dialect objects, implicit number conversion, BOM stripping, encoding guessing, arbitrary file paths, malicious formula evaluation, actual spreadsheet opening, compression, chunked production file handling, or external data. Line and field provenance covers the supported parser/dictionary configuration, not arbitrary application transformations. It cannot prove equality on unseen inputs or all Python versions. The receipt doesn't infer which duplicate field *should* win; write targets using reviewable intended semantics. No claim of market demand, revenue, or production performance.
