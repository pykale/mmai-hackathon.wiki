We provided several modules that can be used for the dataset I/O and preprocessing that can be found in `mmai25_hackathon/io`.

The available modules include:
- `cxr.py`: Chest x-rays (CXR) from MIMIC 2.1 dataset.
- `ecg.py`: Electrocardiogram (ECG) from MIMIC IV dataset.
- `echo.py`: Echocardiogram (Echo) from MIMIC IV dataset.
- `molecule.py`: SMILES string extraction and conversion to molecular graph representation.
- `protein.py`: Protein sequence and conversion to its integer encoding.
- `supervised_labels.py`: Supervision labels extraction for classification/regression tasks.
- `tabular.py`: Single/multiple tabular data loading and merging.
- `text.py`: Text data extraction from a tabular data.