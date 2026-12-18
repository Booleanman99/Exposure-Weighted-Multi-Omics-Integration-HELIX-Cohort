# Exposure-Weighted Multi-Omics Integration for Pediatric Metabolic Risk Profiling

An exploratory study leveraging the HELIX (Human Early-Life Exposome) cohort to develop an exposure-weighted multi-omics integration framework for pediatric metabolic risk assessment.

## Summary

This project integrates environmental exposure data with multi-omics molecular profiles to predict pediatric metabolic risk. Using data from the HELIX cohort, we developed a machine learning pipeline that combines:

- **Environmental Exposures**: Air pollution (NO2, PM2.5, PM10), heavy metals, persistent organic pollutants, lifestyle factors
- **Multi-Omics Data**: Methylome, transcriptome, miRNA, proteome, and metabolome profiles
- **Temporal Windows**: Both pregnancy and childhood exposure periods

### Key Findings

| Metric | Value |
|--------|-------|
| **Sample Size** | 1,301 children |
| **Merged table** | 255 columns (IDs, exposures, omics-derived scores, outcome) |
| **Model inputs (`FINAL.ipynb`)** | 206 numeric columns, which still include omics-derived score columns (see below) |
| **Omics Layers** | 5 (methylome, transcriptome, miRNA, proteome, metabolome) |
| **Non-zero LASSO Predictors** | 65 features retained |
| **High-Risk Threshold** | 75th percentile (risk score ≥ 67.31) |

### Important: the classification metrics are circular

The outcome is not a clinical measurement. Each omics risk score is computed from the exposures
(`sum of exposure x beta x -log10(p)`), the composite `risk_score` is a fixed weighted sum of the
five omics scores, and the binary label is `risk_score >= 75th percentile`. The model inputs in
`FINAL.ipynb` also contain the omics score columns themselves (`total_metabo_risk_x`,
`total_transcript_risk_x`, `total_protein_risk_x` and the child/pregnancy sub-scores, duplicated
by the merge; only the `total_*_risk_y` copies are dropped). The label is therefore a
deterministic function of the inputs, and the AUCs below measure how well each classifier
reconstructs that function. They are not estimates of predictive accuracy for metabolic risk and
should not be quoted as such. Without a clinical endpoint (e.g. zBMI, HOMA-IR) there is no
leakage-free accuracy figure to report.

Recorded outputs, `FINAL.ipynb` (5-fold stratified CV, inputs as described above):

| Model | AUC | Accuracy | F1 Score |
|-------|-----|----------|----------|
| Logistic Regression (L1) | 0.997 ± 0.001 | 0.968 ± 0.011 | 0.936 ± 0.021 |
| XGBoost | 0.986 ± 0.007 | 0.940 ± 0.007 | 0.872 ± 0.015 |
| Random Forest | 0.961 ± 0.013 | 0.875 ± 0.025 | 0.671 ± 0.090 |

Reconciling the documents in this repository:

- The final report and presentation label this table "20-fold" and describe 217 exposure
  variables. The numbers in the table come from the 5-fold run in `FINAL.ipynb` on 206 input
  columns. The 20-fold run (`ipynb PDFs/CrossValid.pdf`) is a separate XGBoost model on the
  combined features, AUC 0.994 ± 0.007.
- The "exposure-only" figures in the report (e.g. XGBoost AUC 0.958) come from
  `Pipeline/Exposure ONLY/Main.ipynb`: a different label (a rule-based exposure score >= 6), 18
  usable exposure columns, and a single 90/10 split (131 test children). That label is also a
  sum of thresholded input features, so it is circular in the same way, and the two tables are
  not comparable.
- The input data (`helix_extracted.csv`, `OMICS DATA/`) are not in this repository, so
  `FINAL.ipynb` cannot be re-run from here.

### Largest LASSO coefficients

The three largest coefficients belong to omics score columns that are components of the outcome,
which is the circularity above showing up directly:
- `total_metabo_risk_x` (8.19), `total_transcript_risk_x` (4.86), `total_protein_risk_x` (2.72),
  `methylome_child_risk` (1.36)
- Largest environmental terms: chloroform (pregnancy), PFNA, benzene, particulate matter

## Report Location

The complete project report and presentation can be found in the **[`Final/`](./Final/)** folder:
- [`Exposure-Weighted-Multi-Omics-Integration-HELIX-Cohort_FINAL_DRAFT.pdf`](./Final/Exposure-Weighted-Multi-Omics-Integration-HELIX-Cohort_FINAL_DRAFT.pdf) - Full project report
- [`Exposure-Weighted-Multi-Omics-Integration-HELIX-Cohort_Presentation.pdf`](./Final/Exposure-Weighted-Multi-Omics-Integration-HELIX-Cohort_Presentation.pdf) - Project presentation

Additional progress reports are available in the [`Reports/`](./Reports/) folder.

## Repository Structure

```
├── Final/                  # Final report and presentation
├── FINAL.ipynb             # Main analysis notebook
├── Pipeline/               # Data processing pipeline
│   └── Exposure ONLY/      # Exposure-only analysis
├── Pathway Enrichment/     # Pathway enrichment analysis
│   └── Serum Metabolites/  # Metabolite pathway results
├── Reports/                # Progress reports
├── ipynb PDFs/             # PDF exports of notebooks
└── Maitre_HELIX_study_2018 (1).pdf  # Reference paper
```

## Methods

1. **Data Integration**: Merged exposure data with omics-derived risk scores for each molecular layer
2. **Feature Selection**: LASSO regularization (λ = 2.78) for interpretable feature selection
3. **Risk Stratification**: Binary classification using 75th percentile threshold
4. **Evaluation**: 5-fold stratified cross-validation (`FINAL.ipynb`); see the circularity note above
5. **Interpretation**: SHAP analysis for feature importance

## Reference

This study uses data from the HELIX cohort as described in:
> Maitre et al. (2018). Human Early Life Exposome (HELIX) study: a European population-based exposome cohort.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
