# BRCA1 and BRCA2: comparative public-data variant analysis

Project by **Abhijeet Mishra** | Independent educational project | 2 December 2026 | Evidence-audited edition

## Question and results
Twelve deliberately selected public ClinVar variants (six per gene) were annotated in two Ensembl VEP jobs. From 402 raw feature rows, 12 target MANE Select annotations were retained: four frameshift and eight missense. Clinical labels are reported classifications (four pathogenic, four benign, four VUS), not independently assigned. Equal class counts reflect the sampling design.

## Files
- `report/`: complete report and portfolio in PDF and editable Word; appendices include the evidence audit. The scientific poster summarizes the unchanged core results.
- `data/Combined_Variants.csv` and `data/BRCA_Combined_Analysis_Final.xlsx`: master data and evidence tables.
- `data/Evidence_Audit.csv`: row-specific sources and verification status.
- `data/MANE_Selected_Annotations.tsv`: twelve retained original rows, with source filenames.
- `data/Source_Index.txt`: linked sources and versioned records.
- `raw/`: original compressed VEP files, unchanged.
- `figures/`: actual comparison charts and scientific poster.
- `portfolio/`: review, CV/interview and LinkedIn text.

## Reproducibility and limitations
Filter the original VEP exports by BRCA1 ENST00000357654.9 and BRCA2 ENST00000380152.8, MANE_Select, then match location/ref/alt. Frequency evidence is drawn from heterogeneous release-specific sources; no global frequency comparison is justified. Exact values and numerical SIFT/PolyPhen scores were not uniformly retrieved, and not all linked primary-paper details were independently reviewed. See the audit and report. No patient data, clinical interpretation, or wet-lab experiments. AI assistance was used for evidence organization, checks and documentation.
