# EHR Data I/O Module (`ehr.py`)

This module provides functionality to load and manage tabular data from the **MIMIC-IV v3.1** EHR dataset, including both hospital-wide (`hosp`) and ICU-specific (`icu`) modules. It also supports filtering, merging, and per-table custom options. For this hackathon, we have used a subset of the dataset while preserving the original folder structure and file organisation.

## Data Description

MIMIC-IV v3.1 is split into two main components:

### hosp module

- Data sourced from the hospital-wide EHR system.
- Includes patient demographics, hospital admissions, lab results, microbiology, prescriptions, provider orders, billing, and medication records.

### icu module

- Data sourced from the MetaVision ICU clinical information system.
- Includes detailed patient monitoring data such as charted vitals, procedures, IV inputs/outputs, caregiver IDs, and ICU stays.

Each patient is assigned a `subject_id`. `study_id` from `admissions.csv` can be used to link with other datasets within MIMIC.



## 📁 Directory Structure

```
mimic-iv-3.1/
├── hosp/
│   ├── admissions.csv
│   ├── diagnoses_icd.csv
│   ├── drgcodes.csv
│   ├── emar.csv
│   ├── emar_detail.csv
│   ├── hcpcsevents.csv
│   ├── labevents.csv
│   ├── microbiologyevents.csv
│   ├── omr.csv
│   ├── patients.csv
│   ├── pharmacy.csv
│   ├── poe.csv
│   ├── poe_detail.csv
│   ├── prescriptions.csv
│   ├── procedures_icd.csv
│   ├── provider.csv
│   ├── services.csv
│   ├── transfers.csv
│   ├── d_hcpcs.csv
│   ├── d_icd_diagnoses.csv
│   ├── d_icd_procedures.csv
│   └── d_labitems.csv
└── icu/
    ├── caregiver.csv
    ├── chartevents.csv
    ├── d_items.csv
    ├── datetimeevents.csv
    ├── icustays.csv
    ├── ingredientevents.csv
    ├── inputevents.csv
    ├── outputevents.csv
    └── procedureevents.csv
```

## Functional Overview

This module supports:
- Loading tables from `hosp`, `icu`, or both domains.
- Filtering rows and selecting specific columns.
- Per-table configuration of `dtypes` and `filters`.
- Merging multiple tables using shared keys like `subject_id`, `hadm_id`, or `stay_id`.


## Quick Example

### Step 1: Set your base path

Edit in `ehr.py`:

```python
DATA_PATH = r"your_data_path_here"
```

Example:

```python
DATA_PATH = r"D:\Datasets\MIMIC-IV-3.1"
```



### Step 2: Load tables

```python
from ehr import get_tabular_mimic, merge_tables

data = get_tabular_mimic(
    DATA_PATH,
    domain="both",
    tables=("icustays", "admissions"),
    keep_cols={
        "icustays": ("subject_id", "hadm_id", "stay_id"),
        "admissions": ("subject_id", "hadm_id"),
    },
)
```



### Step 3: Merge tables

```python
merged = merge_tables(data, how="inner", on=("subject_id", "hadm_id"))
print(merged.head())
```



## Module Location

This module is located at:

```
mmai25_hackathon/load_data/ehr.py
```