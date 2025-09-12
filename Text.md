# Clinical Text Notes Loading Module (`text.py`)
Module location: `mmai25_hackathon/load_data/text.py`

This module provides functions to load free‑text clinical notes from the MIMIC‑IV Note v2.2 dataset. It supports
loading radiology or discharge notes, optional merging of the corresponding detail table, column sub‑selection, and
convenient extraction of a note’s text (with optional metadata).



## Dataset Layout & Files

There are four tables in the dataset:

- `radiology.csv`
- `radiology_detail.csv`
- `discharge.csv`
- `discharge_detail.csv`

Notes contain IDs like `note_id` and `subject_id`, and a free‑text `text` field (depending on subset and columns loaded).

### Columns & Samples

- `radiology.csv`
  - Columns: `note_id`, `subject_id`, `hadm_id`, `note_type`, `note_seq`, `charttime`, `storetime`, `text`
  - First row (truncated):
    - `note_id=1`, `subject_id=101`, `hadm_id=1`, `note_type=DS`, `note_seq=21`, `charttime=07/05/2180 00:00`, `storetime=09/05/2180 15:26`
    - `text`: "EXAMINATION: CHEST (PA AND LAT) INDICATION: ___ ... IMPRESSION: No acute cardiopulmonary process."

- `radiology_detail.csv`
  - Columns: `note_id`, `subject_id`, `field_name`, `field_value`, `field_ordinal`
  - First row: `note_id=1`, `subject_id=101`, `field_name=exam_code`, `field_value=C11`, `field_ordinal=1`

- `discharge.csv`
  - Columns: `note_id`, `subject_id`, `hadm_id`, `note_type`, `note_seq`, `charttime`, `storetime`, `text`
  - First row (truncated):
    - `note_id=1`, `subject_id=101`, `hadm_id=1`, `note_type=DS`, `note_seq=21`, `charttime=07/05/2180 00:00`, `storetime=09/05/2180 15:26`
    - `text`: "Name: ___ Unit No: ___ Admission Date: ___ Discharge Date: ___ ... Discharge Instructions: ..."

- `discharge_detail.csv`
  - Columns: `note_id`, `subject_id`, `field_name`, `field_value`, `field_ordinal`
  - First row: `note_id=1`, `subject_id=101`, `field_name=author`, `field_value=___`, `field_ordinal=1`

### Radiology Detail

- `radiology.csv`: contains free-text radiology reports (e.g., X-ray, CT, MRI, ultrasound).
- `radiology_detail.csv`: includes CPT codes, exam names, and metadata (e.g., addendums, links to parent reports).

### Discharge Detail

- `discharge.csv`: long-form discharge summaries including **reason for admission**, **hospital course**, and **discharge plan**.
- `discharge_detail.csv`: contains author placeholders and additional structured metadata.



Expected notes directory (must contain the CSVs below), for example:

```
mimic-iv-note-deidentified-free-text-clinical-notes-2.2/note/
├── discharge.csv
├── discharge_detail.csv
├── radiology.csv
└── radiology_detail.csv
```



## Functional Overview

- Load a chosen subset (`radiology` or `discharge`) from `<subset>.csv` and optionally merge `<subset>_detail.csv`.
- Select a subset of columns via `subset_cols` (defaults include `text` where present).
- Trim whitespace and drop empty `text` rows when `text` is loaded.
- Extract note text from an individual row; optionally include metadata.



## Quick Example

Expected notes directory: `MMAI25Hackathon/mimic-iv/mimic-iv-note-deidentified-free-text-clinical-notes-2.2/note`.

### Step 1: Set the data path

Point `DATA_PATH` (or a variable in your script/notebook) to the `note/` folder containing the CSVs. The path below is
an example from this repo — replace it with your own.

Note: In these examples, `MMAI25Hackathon` is the top‑level directory you downloaded from the hackathon Dropbox link
(after unzipping). If your dataset lives elsewhere, adjust the path accordingly.

```python
# Example only — replace with your path
DATA_PATH = "MMAI25Hackathon/mimic-iv/mimic-iv-note-deidentified-free-text-clinical-notes-2.2/note"

# The loader validates paths and will raise helpful errors if required files are missing.
```



### Step 2: Load notes

```python
from mmai25_hackathon.load_data.text import load_mimic_iv_notes, extract_text_from_note

# Load radiology notes (default column subset)
radi_df = load_mimic_iv_notes(DATA_PATH, subset="radiology", include_detail=False)
print(radi_df.head()[["note_id", "subject_id", "hadm_id", "note_type", "text"]])

# Load discharge notes and merge corresponding detail CSV
disc_df = load_mimic_iv_notes(DATA_PATH, subset="discharge", include_detail=True)
print(disc_df.head()[["note_id", "subject_id", "hadm_id", "note_type", "text"]])
```



### Step 3: Retrieve a specific note

```python
# Take one row (as Series) and extract its text
text_only = extract_text_from_note(radi_df.iloc[0])
print(text_only[:300])  # truncated for display

# Include metadata as a dict
text, meta = extract_text_from_note(disc_df.iloc[0], include_metadata=True)
print(text[:300])
print({k: meta[k] for k in ("note_id", "subject_id", "hadm_id", "note_type") if k in meta})
```

## CLI Usage

You can run the module directly to load a subset and print one note:

```bash
python -m mmai25_hackathon.load_data.text --data-path \
  MMAI25Hackathon/mimic-iv/mimic-iv-note-deidentified-free-text-clinical-notes-2.2/note \
  --subset radiology --note-id 1
```

## Notes
- `subset_cols` defaults to a small set including `text`; pass a list to include different columns.
- The loader trims whitespace in `text` and removes empty texts when present.
- ID columns remain as columns (no DataFrame index is set by the loader).
 