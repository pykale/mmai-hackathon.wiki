# Sample datasets for this Hackathon

We prepared two sample datasets and [shared via Dropbox folder](https://www.dropbox.com/scl/fo/8xjlsri0zcov20v8xsyxa/AOMpquFinnQnp287lT5hxJM?rlkey=1h1sm3wxd4s1oeygludri6hr6&st=cg0qdhic&dl=0).

Please download the data to your local machine before running the provided I/O functions to load them. No Dropbox account is required to access the files.

The `mimic-iv` folder contains a subset sampled from the [MIMIC-IV Demo datasets](https://physionet.org/content/?topic=mimic-iv+demo). The data modalities include: Echocardiogram (ECHO), Electrocardiogram (ECG), Chest X-Ray (CXR), Electronic Health Record (EHR) tabular data, and medical notes (text). This is the **main dataset for the hackathon**.

We rearranged the subject IDs so that the samples are aligned across modalities. 

The `molecule-protein interaction` folder contains a subset for molecule-protein interaction prediction sampled from the [BioSNAP dataset](https://snap.stanford.edu/biodata/). This dataset is used for demonstrate how your design and implementation can be adapted to other domains.

## References

Gow, B., Pollard, T., Nathanson, L. A., Moody, B., Johnson, A., Moukheiber, D., Greenbaum, N., Berkowitz, S., Eslami, P., Herbst, E., Mark, R., & Horng, S. (2022). MIMIC-IV-ECG Demo - Diagnostic Electrocardiogram Matched Subset Demo (version 0.1). PhysioNet. RRID:SCR_007345. https://doi.org/10.13026/4eqn-kt76

Johnson, A., Bulgarelli, L., Pollard, T., Horng, S., Celi, L. A., & Mark, R. (2023). MIMIC-IV Clinical Database Demo (version 2.2). PhysioNet. RRID:SCR_007345. https://doi.org/10.13026/dp1f-ex47

Zitnik, M., Sosič, R., Maheshwari, S. & Leskovec, J. (2018). BioSNAP datasets: Stanford biomedical network dataset collection. https://snap.stanford.edu/biodata.
