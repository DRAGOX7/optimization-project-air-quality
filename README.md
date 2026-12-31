# Optimization Algorithms Course Project

**Adaptation to Data Distribution Shifts and Emerging Classes Using Optimization Algorithms and XAI**

Dataset: Beijing Multi-Site Air Quality (12 stations, hourly, March 2013 - February 2017).
Task: multi-class classification of the air-quality level (Excellent / Good / Light / Heavy / Severe), predicted from the weather, the gases, the time and the PM2.5 readings of **earlier** hours. The PM2.5 and PM10 of the hour being predicted are never used as inputs (that would be data leakage).

Main result: accuracy 0.860 and macro-F1 0.856 on the historical test with 9 of 26 features. Simple baseline ("same level as one hour ago"): accuracy 0.847.
The final report is `report/Project_Report.pdf` (Word version: `report/Project_Report.docx`).

## Folder contents (Task 24)

| Folder / file | What it contains |
|---|---|
| `report/` | Final report (PDF and DOCX) and all its figures |
| `notebooks/` | The project code: 9 Jupyter notebooks, already run, with all outputs |
| `colab/` | Google Colab versions of the 9 notebooks, one all-in-one Colab notebook with Parts 1-7 plus a short error analysis (`optimization_project_all_in_one.ipynb`), and `air_quality_colab_data.zip` (the 12 station files it needs) |
| `data/raw/` | The 12 original station files (420,768 hourly records) |
| `data/processed/` | Our working dataset: 70,000 records sampled from the full data |
| `data/splits/` | Old period (Mar 2013 - Feb 2015), split by day: train / validation / historical test (60/20/20) |
| `data/scenarios/` | The four shift scenarios: P(X) shift, P(Y) shift, concept drift (15/30/45% flipped labels), emerging class (Severe) |
| `data/selected/` | The same files with only the 9 GA-selected features + label (Task 7) |
| `models/` | Preprocessors and the trained Random Forest models (baseline, GA, optimized, XAI retrained, XAI optimized) |
| `results/` | All result tables: GA, PSO, GD/SGD/Newton, GA/PSO/SA, SHAP, final tables, extra experiments |
| `xai_datasets/` | SHAP attribution tables: one row per record, one column per feature, original label (Tasks 16-17) |

**Note:** the trained Random Forest files (`models/rf_*.joblib`) are too large for GitHub, so they are not in the repository. Running the notebooks creates them again.

## Notebooks

| Notebook | Content | Tasks |
|---|---|---|
| `01_data_preparation` | Load, extra features, target, old/new periods, sample | 1-3 |
| `02_split_and_scenarios` | Preprocessing, split by day, the four scenarios | 4-5 |
| `03_ga_feature_selection` | Genetic Algorithm feature selection | 6-7 |
| `04_model_comparison_and_pso` | Classifier comparison, PSO tuning, scenario evaluation, unknown detection | 8-11 |
| `05_optimizer_comparison` | GD/SGD/Newton and GA/PSO/SA comparison | 12-13 |
| `06_shap_xai_dataset` | SHAP explanations and the XAI tables | 14-17 |
| `07_xai_retraining_and_results` | XAI retraining, PSO, new class, final tables | 18-23 |
| `08_concept_drift_shap` | Retraining on flipped labels and comparing SHAP | extra |
| `09_class_imbalance` | Error analysis, class weights, comparison with the last-hour rule | extra |

## How to run

**Locally:** Python 3.11 with pandas, numpy, scikit-learn, xgboost, shap, scipy, matplotlib and joblib. Run the notebooks in order (01 to 09). Everything they need is in this folder.

**Google Colab:** open `colab/optimization_project_all_in_one.ipynb`, run the first cell and upload `colab/air_quality_colab_data.zip`, then Runtime -> Run all (an estimated 2-3 hours on the free CPU; about 30 minutes on a fast PC).

## Data source

Zhang, S., Guo, B., Dong, A., He, J., Xu, Z. and Chen, S.X. (2017). *Cautionary tales on air-quality improvement in Beijing.* Proceedings of the Royal Society A, 473(2205), 20170457. Data: UCI Machine Learning Repository, "Beijing Multi-Site Air Quality" (id 501), licensed CC BY 4.0.
