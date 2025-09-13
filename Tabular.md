# Tabular Data Loading Module (`tabular.py`)

Module location: [`mmai25_hackathon/load_data/tabular.py`](https://github.com/pykale/mmai-hackathon/blob/main/mmai25_hackathon/load_data/tabular.py)

This module provides utilities to read CSV files with optional column selection and row filtering, and to merge multiple
DataFrames into connected components based on overlapping key columns.

Info: While not explicitly used in the hackathon, this module’s usage pattern is shared across all loaders in `mmai25_hackathon/load_data` (e.g., for reading CSVs, selecting columns, and filtering rows).

## Functional Overview

- Read a CSV with optional `subset_cols`, `index_cols` (treated as key columns, not DataFrame index), and `filter_rows`.
- Merge a sequence of DataFrames by overlapping keys into one or more components; when no keys are provided, concatenate columns.

## Functions

### `read_tabular(path, subset_cols=None, index_cols=None, filter_rows=None, sep=",", raise_errors=True) -> pd.DataFrame`
- Args:
  - `path` (str | Path): Path to a CSV file.
  - `subset_cols` (list[str] | str | None): Non-key columns to keep, in order if present.
  - `index_cols` (list[str] | str | None): Key columns to place first; used later for merging. Does not set DataFrame index.
  - `filter_rows` (dict[str, Sequence | pandas.Index] | None): Row filters as `{column: allowed_values}`; ignored for missing columns.
  - `sep` (str): CSV separator (default `","`).
  - `raise_errors` (bool): If True, raise when none of the requested `subset_cols` or `index_cols` exist.
- Behavior:
  - Reads via `pandas.read_csv` then orders columns with keys first, followed by subset columns.
  - Applies `filter_rows` where columns exist.
- Returns: `pd.DataFrame` with selected columns and filtered rows.
- Errors: Raises `ValueError` when requested columns are missing and `raise_errors=True`.

### `merge_multiple_dataframes(dfs, dfs_name=None, index_cols=None, join="outer") -> list[tuple[tuple[str, ...], pd.DataFrame]]`
- Args:
  - `dfs` (Sequence[pd.DataFrame]): DataFrames to merge.
  - `dfs_name` (Sequence[str] | None): Optional names used for merge suffixes when columns collide.
  - `index_cols` (list[str] | None): Key columns to merge on. If None/empty, concatenates columns into one component.
  - `join` ("outer" | "inner" | "left" | "right"): Merge strategy (default `"outer"`).
- Behavior:
  - Buckets frames by the exact subset of provided keys they contain, merges within bucket, then greedily merges buckets with overlapping keys.
- Returns: List of `(keys_tuple, merged_df)` components, sorted by keys.
- Errors: Raises `ValueError` for mis‑matched `dfs_name` lengths.

## Quick Examples

### 1) Read a single CSV with selection and filtering

Using the molecule–protein dataset for illustration (label column `Y`):

```python
from mmai25_hackathon.load_data.tabular import read_tabular

CSV_PATH = "MMAI25Hackathon/molecule-protein-interaction/dataset.csv"  # example only — replace with your path

# Keep only keys + selected columns (keys first), and filter to Y in {0.0, 1.0}
df = read_tabular(
    CSV_PATH,
    index_cols=["drug_cluster", "target_cluster"],
    subset_cols=["SMILES", "Protein", "Y"],
    filter_rows={"Y": [0.0, 1.0]},
)
print(df.head()[["drug_cluster", "target_cluster", "SMILES", "Y"]])
```

Notes:
- `index_cols` are treated as key columns for ordering/merging; they are not set as the DataFrame index.
- The path above is an example from this repo. In our examples, `MMAI25Hackathon` is the top‑level folder from the Dropbox download; use your own path as needed.

### 2) Merge multiple DataFrames by overlapping keys

```python
import pandas as pd
from mmai25_hackathon.load_data.tabular import merge_multiple_dataframes

df1 = pd.DataFrame({"id": [1, 2], "a": [10, 20]})
df2 = pd.DataFrame({"id": [1, 2], "b": [0.1, 0.2]})
df3 = pd.DataFrame({"site": ["A", "B"], "c": [5, 6]})

components = merge_multiple_dataframes(
    [df1, df2, df3],
    dfs_name=["X", "Y", "Z"],
    index_cols=["id", "site"],
    join="outer",
)
for keys, comp_df in components:
    print(f"Component keys: {keys}")
    print(comp_df)
```

Example output:

```
Component keys: ('id',)
   id   a    b
0   1  10  0.1
1   2  20  0.2
Component keys: ('site',)
  site  c
0    A  5
1    B  6
```

## CLI Usage

You can run the module to recursively load CSVs from a base folder and print merged components:

```bash
python -m mmai25_hackathon.load_data.tabular --data-path \
  MMAI25Hackathon/mimic-iv/mimic-iv-3.1 --index-cols subject_id hadm_id --subset-cols language --join outer
```

## Notes
- `index_cols` control key ordering and merging, not the DataFrame index.
- When no `index_cols` are provided, frames are concatenated column‑wise into a single component.
- Use `raise_errors=False` in `read_tabular` if you’re probing many CSVs for optional columns.
