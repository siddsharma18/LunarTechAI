# LunarTechAI — TCGA-OV Stage Classifier

This repository contains a baseline machine learning pipeline to predict ovarian cancer stage on TCGA-OV.

- Outcome: Early (FIGO/AJCC I–II → 0), Late (III–IV → 1)
- One row per patient aggregated by `cases.case_id`
- Handles extreme class imbalance (class weights, SMOTE, BRF, EasyEnsemble)
- Hyperparameter tuning with `RandomizedSearchCV`
- Threshold tuning to prioritize early-stage recall (clinical sensitivity)
- Final comparison table + calibration + trade-off plots

## Files
- `main.ipynb`: Primary notebook (full workflow)
- `main_ordered.ipynb`: Ordered version, runnable top-to-bottom
- `main_executed.ipynb`: Executed run with outputs (for reproducibility)
- `external_baseline.ipynb`: Replicates pipeline on a public dataset
- `final_model_comparison.csv`: Final comparison table exported from the notebook
- `clinical.tsv`, `follow_up.tsv`, `pathology_detail.tsv`: TCGA-OV inputs (patient-level aggregation)
- `exposure.tsv`, `family_history.tsv`: Empty in this cohort (kept for completeness)
- `requirements.txt`: Python dependencies

## Quickstart
1) Create/activate a Python environment (optional but recommended)
2) Install deps:
```bash
pip install -r requirements.txt
```
3) Open and run `main_ordered.ipynb` (or `main.ipynb`) top-to-bottom. It will:
- Merge and clean data → create target → preprocess
- Train baseline + tuned models
- Evaluate with ROC-AUC, PR-AUC, confusion matrix, early-stage recall
- Perform threshold tuning for early-stage sensitivity
- Generate summary plots and `final_model_comparison.csv`

## Notes
- Optional: Apple MPS is supported for PyTorch LR if `torch` is installed.
- Results depend on the provided TSVs and preprocessing choices.
- The final cell prints persisted thresholds and a clean summary table.
