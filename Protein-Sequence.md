# Protein Sequence Data Loading Module (`protein.py`)

Module location: [`mmai25_hackathon/load_data/protein.py`](https://github.com/pykale/mmai-hackathon/blob/main/mmai25_hackathon/load_data/protein.py)

This module provides functions to read protein sequences from a CSV/DataFrame and convert each sequence into a fixed‑length
integer encoding using an A–Z alphabet (excluding J). Padding and unknown characters map to 0.

## Dataset Layout & Files

Expected data file: a CSV with a protein sequence column, for example:

```
MMAI25Hackathon/molecule-protein-interaction/dataset.csv
```

First rows (sample):

| SMILES | Protein (truncated) | Y | drug_cluster | target_cluster |
| --- | --- | --- | --- | --- |
| CC1=CN=C2N1C=CN=C2NCC1=CC=NC=C1 | MARSLLLPLQILLLSLALETAGEEAQGDKIIDGAPCARGSHPWQVALLSGNQLHCGGVLVN… | 0.0 | 1904 | 1528 |
| FC(F)OC(F)(F)C(F)Cl | MVSAKKVPAIALSAGVSFALLRFLCLAVCLNESPGQNQKEEKLCTENFTRILDSLLDGYDNRLRPGF… | 1.0 | 9 | 353 |
| [H][C@@]12C[C@@]3([H])C(=C(O)[C@]1(O)C(=O)C(C(N)=O)=C(O)[C@H]2N(C)C)C(=O)C1=C(O)C=CC=C1[C@@]3(C)O | MVDPVGFAEAWKAQFPDSEPPRMELRSVGDIEQELERCKASIRRLEQEVNQERFRMIYLQTLLAKEKKSY… | 0.0 | 23 | 765 |

Note: Protein sequences are truncated for display. In this dataset the protein sequence column is named `Protein`.

## Functional Overview

- Read protein sequences from a DataFrame or CSV and return a one‑column DataFrame named `protein_sequence`.
- Encode a protein sequence into a fixed‑length integer array with A–Z (excluding J) mapping; 0 for padding/unknown.

## Functions

### `load_protein_sequences_from_dataframe(df, prot_seq_col, index_col=None, filter_rows=None) -> pd.DataFrame`
- Args:
  - `df` (pd.DataFrame | str): DataFrame or CSV filepath.
  - `prot_seq_col` (str): Column name containing protein sequences (e.g., `"Protein"`).
  - `index_col` (str | None): Optional column to set as index.
  - `filter_rows` (dict[str, Sequence | pandas.Index] | None): Row filters as `{column: allowed_values}`; applied where columns exist. Default: `None`.
- Behavior:
  - If `df` is a path, loads the CSV via `read_tabular` selecting `prot_seq_col` and `index_col`, applying `filter_rows` when provided.
  - If `df` is a DataFrame and `filter_rows` is provided, applies row filters to matching columns.
  - Validates `prot_seq_col`; optionally sets the index.
  - Returns a one‑column DataFrame named `protein_sequence` (index preserved if set).
- Returns: `pd.DataFrame` with a single column `protein_sequence`.
- Errors: Raises `ValueError` if `prot_seq_col` is not found. Will propagate file/parse errors from `read_tabular` when a path is invalid.

### `protein_sequence_to_integer_encoding(sequence, max_length=1200) -> np.ndarray`
- Args:
  - `sequence` (str): Protein sequence to encode.
  - `max_length` (int): Output length; sequences are truncated/padded to this length.
- Behavior: Maps characters A–Z (excluding J) to integers starting at 1; unknown or out‑of‑alphabet characters map to 0; returns dtype `uint64`.
- Returns: `np.ndarray` of shape `(max_length,)`.
- Errors: Validates `max_length >= 1`; unknown characters are handled via 0 rather than raising.

## Quick Example

Expected data file: a CSV containing a `Protein` column, for example:
`MMAI25Hackathon/molecule-protein-interaction/dataset.csv`.

### Step 1: Set the data path

Point `CSV_PATH` to the CSV file that contains the protein sequences.
`CSV_PATH` can be any absolute or relative path to your local copy of the dataset. The path below is an example from
this repo — replace it with your own.

Note: In these examples, `MMAI25Hackathon` is the top‑level directory you downloaded from the hackathon Dropbox link
(after unzipping). If your dataset lives elsewhere, adjust the path accordingly.

```python
# Example only — replace with your path
CSV_PATH = "MMAI25Hackathon/molecule-protein-interaction/dataset.csv"

# The loader validates inputs and will raise helpful errors if the CSV or required column is missing.
```

### Step 2: Load sequences

```python
from mmai25_hackathon.load_data.protein import (
    load_protein_sequences_from_dataframe,
    protein_sequence_to_integer_encoding,
)

seq_df = load_protein_sequences_from_dataframe(CSV_PATH, prot_seq_col="Protein")
print(seq_df.head())
```

### Step 3: Encode sequences

```python
for seq in seq_df["protein_sequence"].head(3):
    enc = protein_sequence_to_integer_encoding(seq, max_length=20)
    print(enc)
```

Notes on encoding:
- Alphabet: A–Z excluding J; A→1, B→2, …, Z→26 without J.
- Padding/unknown: 0
- Output dtype: `uint64`

## CLI Usage

You can run the module directly to preview sequences and print encodings:

```bash
python -m mmai25_hackathon.load_data.protein --data-path \
  MMAI25Hackathon/molecule-protein-interaction/dataset.csv
```

## Notes
- Use `index_col` in `load_protein_sequences_from_dataframe` to retain IDs when present.
- Increase `max_length` if your downstream model expects longer sequences; sequences longer than `max_length` are truncated.
