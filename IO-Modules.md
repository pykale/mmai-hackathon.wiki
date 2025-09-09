# 🏥 Multimodal Dataset I/O Utilities

This repository provides Python utilities for **data I/O** of MIMIC multimodal clinical datasets, including CXR, ECG, ECHO, and clinical text. All modules are available under [`mmai25_hackathon/io`](./mmai25_hackathon/io). 

## 📚 Modalities Overview

| Modality | Module | Input | Output | Key Dependencies |
|---------|--------|-------|--------|-----------------|
| **CXR** | `cxr.py` | JPG radiographs + metadata CSV | `pandas.DataFrame` with paths, PIL Images | `pandas`, `Pillow` |
| **ECG** | `ecg.py` | `record_list.csv` + `.hea/.dat` pairs | `pandas.DataFrame`, NumPy signals + WFDB fields | `pandas`, `wfdb` |
| **Echo** | `echo.py` | `echo-record-list.csv` + DICOMs | `pandas.DataFrame`, NumPy `(T,H,W)` frames + metadata | `pandas`, `pydicom` |
| **Text** | `text.py` | Radiology / discharge CSVs (+ optional detail) | `pandas.DataFrame` with note text and metadata | `pandas` |



## 📷 Chest X-ray (CXR) — `cxr.py`

This module manages the MIMIC-CXR-JPG v2.1 dataset.  
It resolves paths between the metadata CSV and the corresponding radiograph files on disk and produces a structured DataFrame linking each record to its JPG image.  
A lightweight image loader is also provided to read radiographs as grayscale or RGB images using the Pillow library.
---

## 🫀 Electrocardiogram (ECG) — `ecg.py`

This module handles the MIMIC-IV-ECG subset.  
It reads the `record_list.csv`, constructs absolute paths to paired `.hea` and `.dat` waveform files, and filters out missing records.  
A loader function is available to open ECG signals and associated metadata fields, enabling downstream signal processing or model input preparation.

---

## 🖥️ Echocardiogram (Echo) — `echo.py`

This module is designed for cine echocardiography data from MIMIC-IV-ECHO.  
It maps entries from `echo-record-list.csv` to the corresponding DICOM files on disk and ensures only available files are returned.  
It also provides a reader that loads DICOM content into a NumPy array with shape `(T, H, W)` and extracts useful metadata such as frame count, timing information, and acquisition parameters.

---

## 📝 Clinical Notes — `text.py`

This module loads free-text notes from MIMIC-IV-Note v2.2, including radiology and discharge summaries.  
It supports the optional joining of corresponding detail CSV files to enrich notes with structured fields such as `field_name` and `field_value`.  
The result is a clean DataFrame that can be filtered, indexed by `note_id`, and used for text mining, natural language processing, or clinical context modelling.

---

## ⚙️ General Notes

- Each module includes a `DATA_PATH` placeholder that should be updated to point to the local dataset root.  
- The loaders perform file existence checks and raise informative errors if required files are missing.  
- These utilities are intended to be modular and easily integrated into preprocessing pipelines or data loaders.

---