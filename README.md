# AlphaMissense in Pancreatic Ductal Adenocarcinoma (PDAC)

This project evaluates whether [AlphaMissense](https://github.com/google-deepmind/alphamissense) pathogenicity scores capture genuine oncogenic signal in PDAC, and whether that signal is strong enough to support two diagnostic tasks: distinguishing PDAC patients from healthy individuals, and resolving the clinically relevant Classical and Basal-like molecular subtypes.

## Background

PDAC is characterized by a small set of recurrently mutated driver genes (`KRAS`, `TP53`, `SMAD4`, `CDKN2A`) and has two major molecular subtypes, Classical and Basal-like, which respond differently to chemotherapy. Subtyping currently depends on gene-expression sequencing, which is too slow and resource-intensive for routine clinical use. A diagnostic route derived directly from DNA sequencing would be more compatible with existing clinical workflows.

AlphaMissense is an AI model that predicts the pathogenicity of human missense mutations by combining AlphaFold2 structural context with evolutionary sequence signal, in contrast to context-free substitution matrices such as BLOSUM62. This project scores somatic mutations from PDAC patients (TCGA-PAAD) and germline variants from healthy individuals (1000 Genomes Project) to test whether these scores reflect real oncogenic biology and carry diagnostic value.

## Key findings

- AlphaMissense separates somatic (PDAC) from germline (healthy) missense variants far more effectively than BLOSUM62 (effect size CLES 0.83 vs. 0.55).
- Pathogenic mutations concentrate in core functional protein domains and recover ten established mutation hotspots: KRAS G12 and Q61, six positions in TP53 (H179, Y205, S241, G245, R248, R273), SMAD4 R361 and GNAS R844.
- A single-feature AlphaMissense threshold classifier separates PDAC patients from healthy individuals at an optimal AM threshold of 0.994, with an AUPRC of 0.902. Eleven driver-like genes meet the same criteria beyond the four canonical drivers; after literature review five are retained — three confirmed PDAC drivers (GNAS, TGFBR2, CTNNB1) and two novel candidates (FLNA, DNMT3A).
- Classical vs. Basal-like subtype resolution remains weak (AUROC ~0.55-0.68, even with a purpose-built pathway-level classifier: Biologically Validated Pathway - Linear Discriminant Analysis), suggesting subtype identity depends on signal beyond the somatic mutation profile alone (e.g. gene expression, epigenetics).

## Repository structure

### `1_Pipeline/`
Builds the annotated mutation datasets used by all downstream analyses.

| Notebook | Purpose |
|---|---|
| `1_TCGA_AlphaMissense_Pipeline.ipynb` | Builds the TCGA-PAAD somatic mutation table (168 PDAC patients) annotated with AlphaMissense scores |
| `2_1000G_AlphaMissense_Pipeline.ipynb` | Builds the 1000 Genomes germline variant table (3,202 healthy individuals) annotated with AlphaMissense scores |
| `3_Merge_TCGA_1000G.ipynb` | Merges the somatic and germline tables into a single combined dataset |
| `4_Healthy_Bootstrap.ipynb` | Documents how the 100 downsampled healthy resamples were drawn. The analyses read the shipped file, which this notebook does not reproduce exactly |
| `5_AM_Driver_Subset.ipynb` | Extracts every possible missense variant of the four canonical driver proteins from the full AlphaMissense table |

### `2_Analyses/`
A sequence of key objectives (KO1-KO7; the former KO2 was merged into KO1 and KO5) analyzing the merged dataset.

| Notebook | Purpose |
|---|---|
| `KO1_AM_somatic_vs_germline.ipynb` | Compares AlphaMissense score distributions between somatic and germline variants, genome-wide and in the four canonical driver genes (Figure 1) |
| `KO3_AM_vs_BLOSUM62.ipynb` | Compares AlphaMissense against BLOSUM62 as a diagnostic score (Figure S1, Table S1) |
| `KO4_domain_AM_3D.ipynb` | Maps pathogenicity scores and mutation hotspots onto protein domains and 3D structures (Figures 2 and S4) |
| `KO5_AM_threshold_classifier.ipynb` | Builds a single-feature AlphaMissense-threshold classifier for PDAC vs. healthy; selects the highly pathogenic hotspots and driver-like genes (Figures 3 and 6) |
| `KO6_1_Unsupervised_PCA.ipynb` | Unsupervised PCA/clustering on gene- and pathway-level mutation features (exploratory; no paper figure) |
| `KO6_2_LDA_Overfit.ipynb` | Full-data (overfit) LDA used for pathway feature selection and ranking |
| `KO6_3_Healthy_PDAC_LDA.ipynb` | Cross-validated pathway-level LDA classifier, Healthy vs. PDAC |
| `KO6_4_Classical_Basal_LDA.ipynb` | Cross-validated pathway-level LDA classifier, Classical vs. Basal-like subtype |
| `KO6_5_Scatter_Plot.ipynb` | Combined 2D view of both LDA discriminant scores across all individuals, with the two confusion matrices; also assembles the supplementary performance and pathway-weight figures (Figures 4, S2 and S3) |
| `KO7_Model_Overview.ipynb` | Consolidated comparison of all classifiers across both diagnostic tasks (Figure 5) |
| `domain_annotations.yaml` | Protein domain and color configuration for KRAS, TP53, SMAD4, and CDKN2A |

### `3_Data/`
Everything the analysis notebooks need, shipped with the repository.

| File | Contents |
|---|---|
| `merged_tcga_1000G.parquet` | Somatic (TCGA-PAAD) and germline (1000 Genomes) missense mutations with AlphaMissense and BLOSUM62 scores |
| `healthy_downsampled_bootstrap.parquet` | The 100 downsampled healthy resamples used for every reported result |
| `alphamissense_hg38_canonical_drivers.parquet` | All AlphaMissense scores for KRAS, TP53, SMAD4 and CDKN2A (8,436 variants) |
| `hallmark_msigdb_2020.json` | Frozen MSigDB Hallmark gene sets |
| `reactome_hierarchy/` | Reactome pathway names, hierarchy and gene sets |
| `structures/` | AlphaFold DB models of the four driver proteins |

### `Figures/`
The ten publication figures in pdf, png and svg, regenerated by the notebooks. The PyMOL
intermediates in `Figures/3D_renders/` are not tracked.

## Reproducing the figures

The analysis notebooks run against the shipped data with no configuration. Generated caches
are written to `results/` and `3_Data/cache/` (both gitignored) and are not distributed, so
the first run of a notebook that needs them computes them. Order matters:

1. `KO1`, `KO3`, `KO4` — independent; produce Figures 1, 2, S1 and S4.
2. `KO5` — produces Figures 3 and 6, and the caches that KO6_5 and KO7 read.
3. `KO6_2` — ranks the pathways; needed only to re-derive the feature selection.
4. `KO6_3` and `KO6_4` — produce the caches and exports that KO6_5 and KO7 read.
5. `KO6_5` and `KO7` — produce Figures 4, 5, S2 and S3 from those exports.

A full run from an empty `results/` takes roughly 40 minutes, most of it in `KO6_2` and `KO5`.

## Data sources

- **TCGA-PAAD** somatic mutations, via cBioPortal (GRCh38)
- **1000 Genomes Project** germline variants, 2022 high-coverage phased release
- **AlphaMissense** hg38 pathogenicity scores ([Zenodo record 10813168](https://zenodo.org/records/10813168))
  - The full table as used here (`alphamissense_hg38.parquet`, 564 MB) is archived with this project's data at [doi.org/10.5281/zenodo.24132119](https://doi.org/10.5281/zenodo.24132119). KO4 reads a small subset shipped in `3_Data/`, built by `1_Pipeline/5_AM_Driver_Subset.ipynb`.
- **Reactome** and **MSigDB Hallmark** gene sets, for pathway-level feature construction. The Hallmark library is frozen in `3_Data/hallmark_msigdb_2020.json` so results cannot drift when Enrichr updates it; delete the file to refetch.

All notebook paths are relative to the repository, so the analyses in `2_Analyses/` run as-is. Generated caches and intermediate results are written to `results/` (gitignored); the pipeline notebooks download their raw inputs into `3_Data/raw/` (also gitignored).

## Requirements

No formal dependency file is included; each notebook lists its own requirements in an initial "Prerequisites" cell. Core libraries used throughout the project:

- [Polars](https://pola.rs/) — data manipulation
- [SciPy](https://scipy.org/) — statistical tests
- [scikit-learn](https://scikit-learn.org/) — machine learning (PCA, LDA, clustering)
- [scikit-posthocs](https://scikit-posthocs.readthedocs.io/) — post-hoc statistical tests
- [BioPython](https://biopython.org/) — BLOSUM62 matrix
- [GSEApy](https://gseapy.readthedocs.io/) — only to refetch the Hallmark gene sets if the frozen copy is deleted
- [PyMOL](https://pymol.org/) — 3D structural visualization
- [great-tables](https://posit-dev.github.io/great-tables/) — formatted tables
- Matplotlib / Seaborn — plotting

## Citation

If you use this work, please cite it as:

> van der Sommen, F. & Eeltink, D. (2026). *AlphaMissense in Pancreatic Ductal Adenocarcinoma (PDAC)* [Software]. GitHub. https://github.com/AlphaMissense-In-PDAC/AlphaMissense-In-PDAC

```bibtex
@software{vandersommen_eeltink_alphamissense_pdac_2026,
  author = {van der Sommen, Felix and Eeltink, Daan},
  title  = {AlphaMissense in Pancreatic Ductal Adenocarcinoma (PDAC)},
  year   = {2026},
  url    = {https://github.com/AlphaMissense-In-PDAC/AlphaMissense-In-PDAC}
}
```

This is a placeholder citation for the code itself; it will be updated once the associated research is published. Machine-readable citation metadata is also available in [`CITATION.cff`](CITATION.cff).

## License

The code is licensed under the [MIT License](LICENSE).

The data files in `3_Data/` keep the terms of their sources. In particular,
`merged_tcga_1000G.parquet` and `alphamissense_hg38_canonical_drivers.parquet` contain
AlphaMissense predictions, which are released under CC BY-NC-SA 4.0; the AlphaFold
structures are CC BY 4.0, and the Hallmark gene sets CC BY 4.0.

## Authors

- Felix van der Sommen — felixvandersommen@gmail.com — [ORCID](https://orcid.org/0009-0009-2177-3874)
- Daan Eeltink — daan.eeltink@gmail.com — [ORCID](https://orcid.org/0009-0000-2138-3336)

LACDR, Leiden University
