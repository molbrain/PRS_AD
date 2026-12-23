# Population-specific polygenic risk score for Alzheimer's disease

This repository contains scripts for analyses of population-specific polygenic risk scores (PRS) for Alzheimer’s disease and Mini-Mental State Examination-based cognitive performance in a Japanese cohort.

Yanagida Y, Nakachi Y\*, Morita I, Kajitani N, Takebayashi M, Yoshiura K, Makinodan M, Ikegame T, Kasai K, Bundo M, and Iwamoto K\*. 2026. In preparation.

\*Corresponding authors

## 1. Directory structure

```text
.
├── README.md             # This file
├── hg19_avsnp147.txt.zip # SNP reference data used in this analysis
└── Analyses/             # Scripts for PRS calculation and downstream analyses
```

Please refer to `Analyses.sh` first.

To reproduce the downstream analyses using the provided PRS demo data, please run:

```bash
bash Analyses.sh
```

Sample IDs must be unique and consistent across all genotype, phenotype, and covariate files.

Alphanumeric sample IDs without leading zeros are recommended to prevent unintended numeric conversion during data import in R.

## 2. Contact

For questions or issue reporting, please contact:

- **Name:** Yutaka Nakachi
- **Email:** nakachiy [at] kumamoto-u [dot] ac [dot] jp
- **Affiliation:** Department of Molecular Brain Science, Graduate School of Medical Sciences, Kumamoto University, Japan.

Please replace [at] and [dot] with '@' and '.', respectively, when using the email address.
