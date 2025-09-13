# Electrocardiogram Data Loading Module (`ecg.py`)

Module location: [`mmai25_hackathon/load_data/ecg.py`](https://github.com/pykale/mmai-hackathon/blob/main/mmai25_hackathon/load_data/ecg.py)

This module provides functions to load diagnostic electrocardiograms (ECGs) from the MIMIC‑IV‑ECG dataset. It resolves
WFDB record paths from `record_list.csv` and loads records via the `wfdb` package, returning signals and metadata.

## Dataset Layout & Files

Expected dataset root (must contain a `files/` subfolder), for example:

```
mimic-iv-ecg-diagnostic-electrocardiogram-matched-subset-1.0/
├── files/
│   ├── p100/
│   │   └── p101/
│   │       └── s133/
│   │           ├── 133.dat
│   │           └── 133.hea
│   └── ...
├── record_list.csv
├── machine_measurements.csv
└── machine_measurements_data_dictionary.csv
```

CSV files at the root (contents summarized):
- `record_list.csv`: Relative WFDB record paths (`path`) with `subject_id`, `study_id`.
- `machine_measurements.csv`: Machine‑generated measurements per ECG.
- `machine_measurements_data_dictionary.csv`: Column descriptions for measurements.

Each study (e.g., `s133`) has a WFDB pair: `.hea` header and `.dat` signal file.

## Functional Overview

- Resolve absolute WFDB paths: `hea_path` and `dat_path` from `record_list.csv`.
- Load ECG signals and header metadata using `wfdb.rdsamp`.

## Functions

### `load_mimic_iv_ecg_record_list(ecg_path, filter_rows=None) -> pd.DataFrame`
- Args:
  - `ecg_path` (str | Path): Dataset root that contains a `files/` subfolder and `record_list.csv`.
  - `filter_rows` (dict[str, Sequence | pandas.Index] | None): Optional row filters as `{column: allowed_values}`, e.g., `{"subject_id": [101, 102]}`.
- Behavior:
  - Validates dataset root, ensures `files/` and `record_list.csv` exist.
  - Loads CSV via `read_tabular`, optionally applying `filter_rows`.
  - Constructs absolute `ecg_path` and derives `hea_path`/`dat_path` for each record.
  - Returns only rows where both `.hea` and `.dat` exist.
- Returns: `pd.DataFrame` with `ecg_path`, `hea_path`, and `dat_path` columns.
- Errors: Raises `FileNotFoundError` if required directories/files are missing.

### `load_ecg_record(hea_path) -> Tuple[np.ndarray, Dict[str, Any]]`
- Args:
  - `hea_path` (str | Path): Absolute `.hea` path to load (stem passed to WFDB).
- Returns: A tuple `(signals, metadata)` where:
  - `signals`: `np.ndarray` shaped `(T, L)` (time samples × leads).
  - `metadata`: Dict of WFDB header fields (e.g., `fs`, `n_sig`, etc.).
- Errors: Raises `FileNotFoundError` if the `.hea` file does not exist.

## Quick Example

Expected data root: the ECG dataset directory containing `files/` and `record_list.csv`, for example:
`MMAI25Hackathon/mimic-iv/mimic-iv-ecg-diagnostic-electrocardiogram-matched-subset-1.0`.

### Step 1: Set the data path

Point `DATA_PATH` to the dataset ROOT folder that directly contains the `files/` subfolder and `record_list.csv`.
`DATA_PATH` can be any absolute or relative path to your local copy of the dataset. The path below is an example from
this repo — replace it with your own. Do not point to `files/` itself or to a parent directory that does not contain `files/`.

Note: In these examples, `MMAI25Hackathon` is the top‑level directory you downloaded from the hackathon Dropbox link
(after unzipping). If your dataset lives elsewhere, adjust the path accordingly.

```python
# Example only — replace with your path
DATA_PATH = "MMAI25Hackathon/mimic-iv/mimic-iv-ecg-diagnostic-electrocardiogram-matched-subset-1.0"

# Or absolute path (example)
# DATA_PATH = "/Users/you/Datasets/mimic-iv-ecg-diagnostic-electrocardiogram-matched-subset-1.0"

# The loader validates paths and will raise helpful errors if required files/folders are missing.
```

### Step 2: Load ECG paths

```python
from mmai25_hackathon.load_data.ecg import (
    load_mimic_iv_ecg_record_list,
    load_ecg_record,
)

df = load_mimic_iv_ecg_record_list(DATA_PATH)
print(df.head()[["subject_id", "hea_path", "dat_path"]])

# Optional: apply row filters (e.g., restrict to one or more subject IDs)
df_filtered = load_mimic_iv_ecg_record_list(
    DATA_PATH,
    filter_rows={"subject_id": [101, 102]},
)
print("Filtered rows:")
print(df_filtered.head()[["subject_id", "hea_path", "dat_path"]])
```

### Step 3: Load and view a single ECG

```python
if not df.empty:
    signals, meta = load_ecg_record(df.iloc[0]["hea_path"])
    print("Signals shape:", signals.shape)  # (T, L)
    print("Sampling frequency:", meta.get("fs"))
    print("Number of leads:", meta.get("n_sig"))
```

## CLI Usage

You can run the module directly to preview the record list and load one example record:

```bash
python -m mmai25_hackathon.load_data.ecg --data-path \
  MMAI25Hackathon/mimic-iv/mimic-iv-ecg-diagnostic-electrocardiogram-matched-subset-1.0
```

## Notes
- Always pass the dataset root (the folder that contains `files/`), not the `files/` directory itself.
- Use `filter_rows` to restrict returned rows (e.g., by `subject_id`).
- Signals are returned as `(time, leads)`; MIMIC‑IV‑ECG diagnostic subset is typically sampled at 500 Hz.
