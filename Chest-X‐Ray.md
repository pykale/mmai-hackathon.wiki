# CXR Data Loading Module (`cxr.py`)

Module location: [`mmai25_hackathon/load_data/cxr.py`](https://github.com/pykale/mmai-hackathon/blob/main/mmai25_hackathon/load_data/cxr.py)

This module provides functions to load chest X‑ray (CXR) data from the MIMIC‑CXR‑JPG v2.1.0 dataset. It resolves image
paths from metadata and loads images as PIL images (grayscale or RGB).

## Dataset Layout & Files

Expected dataset root (must contain a `files/` subfolder), for example:

```
mimic-cxr-jpg-chest-radiographs-with-structured-labels-2.1.0/
├── files/
│   ├── p100/
│   │   └── p101/
│   │       ├── s133/
│   │       │   ├── 2d58f126-bf35-4fb7-8ae7-7e9d3ea0172e.jpg
│   │       │   └── 03c72b1f-062f-4ed4-93b1-53968755bee5.jpg
│   │       ├── s231/
│   │       └── s378/
│   └── ...
├── mimic-cxr-2.0.0-metadata.csv.gz
├── mimic-cxr-2.0.0-split.csv.gz
├── mimic-cxr-2.0.0-chexpert.csv.gz
├── mimic-cxr-2.0.0-negbio.csv.gz
└── mimic-cxr-2.1.0-test-set-labeled.csv
```

CSV files at the root (contents summarized):
- `mimic-cxr-2.0.0-metadata.csv.gz`: Image‑level metadata (e.g., `dicom_id`, view position, acquisition time).
- `mimic-cxr-2.0.0-split.csv.gz`: Recommended `train`/`validate`/`test` split mapping.
- `mimic-cxr-2.0.0-chexpert.csv.gz`: CheXpert‑generated labels for common thoracic findings.
- `mimic-cxr-2.0.0-negbio.csv.gz`: NegBio‑generated labels (rule‑based extraction from reports).
- `mimic-cxr-2.1.0-test-set-labeled.csv`: Curated labels for evaluation on the v2.1.0 test set.
- `IMAGE_FILENAMES`: Plain‑text list of relative `.jpg` paths under `files/`.

Each patient (e.g., `p101`) may have multiple study folders (e.g., `s133`, `s231`, …), each containing one or more `.jpg` files.

## Functional Overview

- Map radiograph IDs (e.g., `dicom_id`) from a metadata CSV to absolute image paths under `files/`.
- Load a single chest X‑ray image as a PIL image (grayscale or RGB).

## Functions

### `load_mimic_cxr_metadata(cxr_path, filter_rows=None) -> pd.DataFrame`
- Args:
  - `cxr_path` (str | Path): Dataset root that contains a `files/` subfolder and at least one metadata CSV
    (e.g., `mimic-cxr-2.0.0-metadata.csv.gz`).
  - `filter_rows` (dict[str, Sequence | pandas.Index] | None): Optional row filters as `{column: allowed_values}`, e.g., `{"subject_id": [101, 102]}`.
- Behavior:
  - Validates dataset root, ensures `files/` exists, and locates a metadata CSV by pattern.
  - Loads metadata, optionally applying `filter_rows`; normalizes columns to lower case.
  - Uses a DICOM ID column to resolve an absolute `cxr_path` to each `.jpg` under `files/`.
  - Returns only rows where the corresponding image exists on disk.
- Returns: `pd.DataFrame` including a `cxr_path` column with absolute paths to `.jpg` images.
- Errors: Raises `FileNotFoundError` when `cxr_path` or `files/` is missing or a metadata CSV cannot be found.
  Raises `KeyError` if a suitable DICOM ID column is not found in metadata.

### `load_chest_xray_image(path, to_gray=True) -> PIL.Image.Image`
- Args:
  - `path` (str | Path): Absolute `.jpg` path to load.
  - `to_gray` (bool, default `True`): Convert to grayscale (`"L"`) if `True`; return `RGB` if `False`.
- Returns: `PIL.Image.Image` instance.
- Errors: Raises `FileNotFoundError` if the file does not exist.

## Quick Example

Expected data root: the CXR dataset directory containing a `files/` subfolder, for example:
`MMAI25Hackathon/mimic-iv/mimic-cxr-jpg-chest-radiographs-with-structured-labels-2.1.0`.

### Step 1: Set the data path

Point `DATA_PATH` to the dataset ROOT folder that directly contains the `files/` subfolder and metadata CSVs.
`DATA_PATH` can be any absolute or relative path to your local copy of the dataset. The path below is an example from
this repo’s layout — replace it with your own. Do not point to `files/` itself or to a parent directory that does not
contain `files/`.

Note: In these examples, `MMAI25Hackathon` is the top‑level directory you downloaded from the hackathon Dropbox link
(after unzipping). If your dataset lives elsewhere, adjust the path accordingly.

```python
# Example only — replace with your path
DATA_PATH = "MMAI25Hackathon/mimic-iv/mimic-cxr-jpg-chest-radiographs-with-structured-labels-2.1.0"

# Or absolute path (example)
# DATA_PATH = "/Users/you/Datasets/mimic-cxr-jpg-chest-radiographs-with-structured-labels-2.1.0"
```

The loader performs its own validation and will raise helpful errors if the path or expected `files/` layout is missing.

### Step 2: Load metadata and resolve image paths

```python
from mmai25_hackathon.load_data.cxr import load_mimic_cxr_metadata, load_chest_xray_image

df = load_mimic_cxr_metadata(DATA_PATH)
print(df.head()[["subject_id", "cxr_path"]])

# Optional: apply row filters (e.g., restrict to one or more subject IDs)
df_filtered = load_mimic_cxr_metadata(
    DATA_PATH,
    filter_rows={"subject_id": [101, 102]},
)
print("Filtered rows:")
print(df_filtered.head()[["subject_id", "cxr_path"]])
```

### Step 3: Load and display a single image

```python
if not df.empty:
    # Grayscale (default)
    img_gray = load_chest_xray_image(df.iloc[0]["cxr_path"])  # to_gray=True
    # RGB
    img_rgb = load_chest_xray_image(df.iloc[0]["cxr_path"], to_gray=False)

    # Optional: preview one of the images locally
    # img_gray.show()
```

## CLI Usage

You can run the module directly to preview metadata and open a sample image:

```bash
python -m mmai25_hackathon.load_data.cxr --data-path \
  MMAI25Hackathon/mimic-iv/mimic-cxr-jpg-chest-radiographs-with-structured-labels-2.1.0
```

## Notes
- Always pass the dataset root (the folder that contains `files/`), not the `files/` directory itself.
- Use `filter_rows` to restrict returned rows (e.g., by `subject_id`).
