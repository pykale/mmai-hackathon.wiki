# Electronic Health Record Data Loading Module (`ehr.py`)

Module location: [`mmai25_hackathon/load_data/ehr.py`](https://github.com/pykale/mmai-hackathon/blob/main/mmai25_hackathon/load_data/ehr.py)

This module provides functions to load and merge tables from the MIMIC‑IV v3.1 EHR dataset, across the hospital‑wide
(`hosp`) and ICU‑specific (`icu`) modules. It supports optional column selection, row filtering, and merging on shared keys.

## Dataset Layout & Files

Expected dataset root (may contain `hosp/`, `icu/`, or both), for example:

```
mimic-iv-3.1/
├── hosp/
│   ├── admissions.csv
│   ├── patients.csv
│   ├── labevents.csv
│   └── ...
└── icu/
    ├── icustays.csv
    ├── chartevents.csv
    └── ...
```

Common keys include `subject_id`, `hadm_id` (hospital admission), and `stay_id` (ICU stay). You can link tables across
modules using these keys.

## Functional Overview

- Discover and load available CSV tables within `hosp/` and/or `icu/`.
- Select columns per table (`subset_cols`) and apply row filters (`filter_rows`).
- Optionally merge loaded tables on overlapping keys (`index_cols`) with a chosen join type.
- Return either a merged DataFrame or a dict of DataFrames when `merge=False`.

## Functions

### `load_mimic_iv_ehr(ehr_path, module='hosp'|'icu'|'both', tables=None, index_cols=None, subset_cols=None, filter_rows=None, merge=True, join='inner', raise_errors=True)`
- Args:
  - `ehr_path` (str | Path): Dataset root that contains `hosp/` and/or `icu/` subfolders.
  - `module` (str): Which module(s) to load: `'hosp'`, `'icu'`, or `'both'`.
  - `tables` (list[str] | None): Tables to load; `None` loads all available in selected modules.
  - `index_cols` (list[str] | None): Key columns for merging (e.g., `['subject_id', 'hadm_id']`).
  - `subset_cols` (dict[str, list[str]] | None): Columns to keep per table.
  - `filter_rows` (dict[str, Sequence | pandas.Index] | None): Row filters as `{table.column: allowed_values}`; applied where columns exist. Default: `None`.
  - `merge` (bool): If `True`, merge tables; otherwise return a dict of DataFrames.
  - `join` (str): Merge strategy (e.g., `'inner'`, `'outer'`).
  - `raise_errors` (bool): Whether to raise on missing modules/tables; if `False`, missing parts are skipped.
- Behavior:
  - Validates `ehr_path`, checks requested module folders, discovers requested tables, and loads via `read_tabular`.
  - When `merge=True`, merges on `index_cols` using `join`; raises if disjoint keys create multiple components.
- Returns: Merged `pd.DataFrame` or `dict[str, pd.DataFrame]` if `merge=False`.
- Errors: Raises `FileNotFoundError` when `ehr_path` or requested module subfolders are missing. Raises `ValueError`
  for no available tables, missing requested tables, or disjoint merges.

## Quick Example

Expected data root: the MIMIC‑IV EHR directory containing `mimic-iv-3.1/` with `hosp/` and/or `icu/`, for example:
`MMAI25Hackathon/mimic-iv/mimic-iv-3.1`.

### Step 1: Set the data path

Point `DATA_PATH` to the dataset ROOT folder `mimic-iv-3.1/` that contains `hosp/` and/or `icu/` with CSV tables.
`DATA_PATH` can be any absolute or relative path to your local copy of the dataset. The path below is an example from
this repo — replace it with your own. Do not point to the `hosp/` or `icu/` subfolder directly; use `mimic-iv-3.1/`.

Note: In these examples, `MMAI25Hackathon` is the top‑level directory you downloaded from the hackathon Dropbox link
(after unzipping). If your dataset lives elsewhere, adjust the path accordingly.

```python
# Example only — replace with your path
DATA_PATH = "MMAI25Hackathon/mimic-iv/mimic-iv-3.1"

# The loader validates paths and will raise helpful errors if required folders/files are missing.
```

### Step 2: Load tables (and merge)

```python
from mmai25_hackathon.load_data.ehr import load_mimic_iv_ehr

df = load_mimic_iv_ehr(
    ehr_path=DATA_PATH,
    module="both",  # or "hosp" / "icu"
    tables=["icustays", "admissions"],
    index_cols=["subject_id", "hadm_id"],
    subset_cols={
        "icustays": ["first_careunit"],
        "admissions": ["admittime"],
    },
    merge=True,
    join="inner",
)
print(df.head())
```

### Step 3: Load without merging (optional)

```python
dfs = load_mimic_iv_ehr(
    ehr_path=DATA_PATH,
    module="hosp",
    tables=["admissions", "patients"],
    merge=False,
)
print(list(dfs.keys()))  # ["admissions", "patients"]
print(dfs["admissions"].head(3))
```

## CLI Usage

You can run the module directly to preview a merged example:

```bash
python -m mmai25_hackathon.load_data.ehr --data-path \
  MMAI25Hackathon/mimic-iv/mimic-iv-3.1
```

## Notes
- Always pass the dataset root `mimic-iv-3.1/`, not the subfolders themselves.
- Prefer `subset_cols` to reduce memory footprint when loading large tables.
- Use `filter_rows` to limit rows at load time (e.g., by `subject_id`).
- If merging yields a disjoint result (ValueError), reconsider `index_cols` or set `merge=False`.
