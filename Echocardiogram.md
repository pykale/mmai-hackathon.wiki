# Echocardiogram Data Loading Module (`echo.py`)

Module location: [`mmai25_hackathon/load_data/echo.py`](https://github.com/pykale/mmai-hackathon/blob/main/mmai25_hackathon/load_data/echo.py)

This module provides functions to load echocardiograms (ECHO) from the MIMIC‑IV‑ECHO dataset. It resolves DICOM paths
from `echo-record-list.csv` and loads `.dcm` files with `pydicom`, returning frames and metadata.

## Dataset Layout & Files

Expected dataset root (must contain a `files/` subfolder), for example:

```
mimic-iv-echo-0.1.physionet.org/
├── files/
│   ├── p100/
│   │   └── p101/
│   │       ├── s133/
│   │       │   └── 133.dcm
│   │       └── s231/
│   │           └── 231.dcm
│   └── ...
├── echo-record-list.csv
└── echo-study-list.csv
```

CSV files at the root (contents summarized):
- `echo-record-list.csv`: Maps `dicom_filepath` to `.dcm`, includes `subject_id`, `study_id`, `acquisition_datetime`.
- `echo-study-list.csv`: Links `study_id` to cardiologist reports (`note_id`, `note_seq`, `note_charttime`).

Each study (e.g., `s133`) contains a single `.dcm` cine or single‑frame file. Patients are organized under `files/` by nested `pXXX/pYYY/sZZZ` folders.

## Functional Overview

- Resolve absolute DICOM paths (`echo_path`) from `dicom_filepath` in `echo-record-list.csv`.
- Load DICOM frames with `pydicom` and return a `(frames, metadata)` tuple.

## Functions

### `load_mimic_iv_echo_record_list(echo_path, filter_rows=None) -> pd.DataFrame`
- Args:
  - `echo_path` (str | Path): Dataset root that contains a `files/` subfolder and `echo-record-list.csv`.
  - `filter_rows` (dict[str, Sequence | pandas.Index] | None): Row filters as `{column: allowed_values}`; applied where columns exist. Default: `None`.
- Behavior:
  - Validates dataset root, ensures `files/` exists, and requires `echo-record-list.csv`.
  - Loads CSV via `read_tabular`, optionally applying `filter_rows`.
  - Normalizes `dicom_filepath` and constructs absolute `echo_path` for each row.
  - Returns only rows where the DICOM exists on disk.
- Returns: `pd.DataFrame` including an `echo_path` column with absolute `.dcm` paths.
- Errors: Raises `FileNotFoundError` if dataset root, `files/`, or `echo-record-list.csv` is missing.

### `load_echo_dicom(path) -> Tuple[np.ndarray, Dict[str, Any]]`
- Args:
  - `path` (str | Path): Absolute `.dcm` path to load.
- Returns: A tuple `(frames, metadata)` where:
  - `frames`: `np.ndarray` shaped `(T, H, W)` for cine or `(1, H, W)` for single‑frame, rescaled by `RescaleSlope`/`RescaleIntercept`.
  - `metadata`: Dict of DICOM keywords to values (e.g., `Rows`, `Columns`, `NumberOfFrames`, `FrameTime`, `CineRate`).
- Errors: Raises `FileNotFoundError` if the file does not exist.

## Quick Example

Expected data root: the ECHO dataset directory containing `files/` and `echo-record-list.csv`, for example:
`MMAI25Hackathon/mimic-iv/mimic-iv-echo-0.1.physionet.org`.

### Step 1: Set the data path

Point `DATA_PATH` to the dataset ROOT folder that directly contains the `files/` subfolder and CSVs.
`DATA_PATH` can be any absolute or relative path to your local copy of the dataset. The path below is an example from
this repo — replace it with your own. Do not point to `files/` itself or to a parent directory that does not contain `files/`.

Note: In these examples, `MMAI25Hackathon` is the top‑level directory you downloaded from the hackathon Dropbox link
(after unzipping). If your dataset lives elsewhere, adjust the path accordingly.

```python
# Example only — replace with your path
DATA_PATH = "MMAI25Hackathon/mimic-iv/mimic-iv-echo-0.1.physionet.org"

# Or absolute path (example)
# DATA_PATH = "/Users/you/Datasets/mimic-iv-echo-0.1.physionet.org"
```

The loader performs its own validation and will raise helpful errors if the path, `files/`, or `echo-record-list.csv` are missing.

### Step 2: Load DICOM paths

```python
from mmai25_hackathon.load_data.echo import (
    load_mimic_iv_echo_record_list,
    load_echo_dicom,
)

df = load_mimic_iv_echo_record_list(DATA_PATH)
print(df.head()[["subject_id", "study_id", "echo_path"]])

# Optional: apply row filters (e.g., restrict to one or more subject IDs)
df_filtered = load_mimic_iv_echo_record_list(
    DATA_PATH,
    filter_rows={"subject_id": [101, 102]},
)
print("Filtered rows:")
print(df_filtered.head()[["subject_id", "study_id", "echo_path"]])
```

### Step 3: Load a DICOM and extract metadata

```python
if not df.empty:
    frames, meta = load_echo_dicom(df.iloc[0]["echo_path"])
    print("Frames shape:", frames.shape)
    meta_subset = {k: meta.get(k) for k in ("NumberOfFrames", "Rows", "Columns", "FrameTime", "CineRate")}
    print("Metadata sample:", meta_subset)
```

## CLI Usage

You can run the module directly to preview the record list and inspect one DICOM:

```bash
python -m mmai25_hackathon.load_data.echo --data-path \
  MMAI25Hackathon/mimic-iv/mimic-iv-echo-0.1.physionet.org
```

## Notes
- Always pass the dataset root (the folder that contains `files/`), not the `files/` directory itself.
- Use `filter_rows` to restrict returned rows (e.g., by `subject_id`).
- Frames are rescaled using DICOM `RescaleSlope` and `RescaleIntercept` when present.
