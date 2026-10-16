Welcome to the ANNA16 Wiki!

This Wiki hosts the Dev Log for ANNA16 updates.

# Version 2.0
## Oct 2026
+ Fixed a bug that `U` cannot be recognized.
+ Retrained models with an early stopping criterion. Led to improved performance when cross-validation is split by similarity.

## Jan 2026
+ We re-trained ANNA16 with the newest release of [rrnDB ver. 5.10](https://rrndb.umms.med.umich.edu/).
    - Rather than sampling one sequence per genome, we keep all unique copies to expand the data diversity.
    - Current data size per region is as follows:


| Region | Full Length | V1-V2 | V1-V3 | V3-V4 | V4 | V4-V5 | V6-V8 | V7-V9 |
|--------|-------------|-------|-------|-------|----|----|-------|-------|
| Size   | 79447       | 40963 | 53142 | 24252 | 17597 | 19325 | 22717 | 28917 |


+ We substituted some libraries for optimizing runtime and CUDA compatibility, including:
    - `conda` to [micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html)
    - `tensorflow` to [pytorch](https://pytorch.org/) for MLP
    - `scikit-learn` to [cuml](https://github.com/rapidsai/cuml) for PCA, SVM, and Ridge

## Current Performance
![Version 2.0 Cross-Validation Results](https://github.com/Merlinaphist/ANNA16/blob/v2.0/assets/cv_results_v5.10.png)

+ Baseline model `MMseqs2-kNN` used [MMseqs2](https://github.com/soedinglab/MMseqs2) to retrieve 5 closest relatives for each query sequence from the reference and return the mean.
+ The data were split in two ways:
    1. randomly split by [scikit-learn KFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.KFold.html)
    2. clustered by [MMseqs2](https://github.com/soedinglab/MMseqs2) at 70% similarity and split by [scikit-learn GroupKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupKFold.html)


# Version 1.1 (Apr 2025)
1. Change the primer sequence of `1492R` to the more common format: `TAC GGY TAC CTT GTT ACG ACT T` (one additional `T` at the end). Re-train the model weights for trimmed full-length and V7-V9.
2. Add `extract_regions.sh` for sequence preprocessing. This script extracts the 16S rRNA full-length or subregions from the input FASTA file and unifies the sequence orientation.
3. Update `tensorflow` version requirements to `2.17.0` to accommodate the development of new GPUs and the CUDA framework.
4. `anna16` is now a Python package that can be imported