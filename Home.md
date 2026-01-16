Welcome to the ANNA16 Wiki!

This Wiki is the Dev Log of the updates in ANNA16.

# Version 2.0
## Updates
+ We re-trained ANNA16 with the newest release of [rrnDB ver. 5.10](https://rrndb.umms.med.umich.edu/).
    - Rather than sample one sequence per genome, we keep all unique copies to expand the data diversity.
    - Current data size per region is as follows:

| Region | Size |
|-------:|-----------:|
| Full Length | 79447 |
| V1-V2       | 40963 | 
| V1-V3       | 53142 |
| V3-V4       | 24252 |
| V4          | 17597 |
| V4-V5       | 19325 |
| V6-V8       | 22717 |
| V7-V9       | 28917 |

+ We changed the packages for implementing the algorithms for optimizingg runtime and CUDA compatibility, including:
    - `tensorflow` to `pytorch` for MLP
    - `scikit-learn` to [cuml](https://github.com/rapidsai/cuml)

## Current Performance
![Version 2.0 Cross-Validation Results](https://github.com/Merlinaphist/ANNA16/blob/v2.0/assets/cv_results_v5.10.png)

+ Baseline model `MMseqs2-kNN` used [MMseqs2](https://github.com/soedinglab/MMseqs2) to retrieve 5 closest relatives for each query sequence from the reference and return the mean.
+ The data were split in two ways:
    1. random splitting
    2. clustered by [MMseqs2](https://github.com/soedinglab/MMseqs2) at 70% similarity and split by [GroupKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupKFold.html)

# Version 1.1
1. Change the primer sequence of `1492R` to the more common format: `TAC GGY TAC CTT GTT ACG ACT T` (one additional `T` at the end). Re-train the model weights for trimmed full-length and V7-V9.
2. Add `extract_regions.sh` for sequence preprocessing. This script extracts the 16S rRNA full-length or subregions from the input FASTA file and unifies the sequence orientation.
3. Update `tensorflow` version requirements to `2.17.0` to accommodate the development of new GPUs and CUDA framework.
4. `anna16` is now a Python package that can be imported