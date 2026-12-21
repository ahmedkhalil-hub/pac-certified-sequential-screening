# PAC-certified sequential three-way screening

Code for the manuscript **"PAC-Certified Sequential Three-Way Decisions for Active Feature Acquisition: Calibrated Masked-Input Ensembles for Autism and Depression Screening"** by Ahmed Khalil Abbas and Sachchida Nand Chaurasia (Department of Computer Science, Institute of Science, Banaras Hindu University).

The method asks questionnaire items (Q-CHAT-10, AQ-10, PHQ-9) one at a time and, after each answer, screens positive, screens negative or asks the next item. The stopping threshold is certified by fixed-sequence Learn-then-Test, so that with probability at least 1 − δ the disagreement with the full instrument stays below ε and the share of missed full-instrument positives below ε₊.

> The target is agreement with the full screening instrument, not a clinical diagnosis. This code is for research and is not a medical device.

## Repository layout

| Path | Contents |
| --- | --- |
| `notebooks/01_Setup_Data_Verification.ipynb` | Downloads the public data, checks that recorded scores and labels follow the published scoring rules |
| `notebooks/02_EDA_Cleaning_Splits.ipynb` | Cleaning, duplicate groups and the 20 group-aware repeated splits |
| `notebooks/03_Full_Run_20_Repeats.ipynb` | The confirmatory analysis reported in the paper (models, calibration, certification, validity, external validation, explanations, subgroups, ablations), with its printed outputs |
| `notebooks/development/` | The module-by-module notebooks used to develop each step (Modules 3–6) |
| `src/asd3w_lib.py`, `src/asd3w_policy.py` | Shared functions: features, masked copies, Venn–Abers, stopping policy, Learn-then-Test certification |
| `results/confirmatory_run_output.txt` | Full printed output of the 20-repeat confirmatory run; every number in the paper comes from this file |
| `figures/` | Figures 1–5 of the paper and `make_figures.py`, which draws them from the printed values |
| `data/README.md` | Where to obtain each dataset |

## How to reproduce

1. Open the notebooks in Google Colab (CPU runtime is enough). They mount Google Drive and work in `MyDrive/ASD_THREE_WAY_RESEARCH/`.
2. Put the Polish Q-CHAT file from Mendeley Data in `00_raw_data/manual_upload/` with the word `polish` in its file name (see `data/README.md`). All other data are downloaded by notebook 01.
3. Run `01`, then `02`, then `03` from top to bottom. The first cell of `03` installs the pinned packages and restarts the runtime once; then run it again.
4. The confirmatory run took 2.2 hours on a Colab CPU runtime. Seeds are fixed (2026).

Main settings: 20 repeats; splits 50/15/15/20 (train / calibration / certification / test); ε = 0.05, ε₊ = 0.10, δ = 0.10 (AQ-10 child 0.10/0.15; AQ-10 adolescent 0.15/0.25, exploratory); threshold grid 0 to 0.5 in steps of 0.005; 500 re-drawn certification sets per repeat for the validity check.

## Software

Python 3.13 with scikit-learn 1.8.0 (pinned), XGBoost, LightGBM, Optuna, CatBoost, SHAP and pyreadstat (see `requirements.txt`). Exact versions of the confirmatory run are listed in `results/package_versions.txt`.

## Data

All data are public and are not redistributed here: UCI autism screening data (children, adolescents, adults), the Kaggle Q-CHAT-10 toddler dataset, NHANES 2017–2018 and 2021–2023 (PHQ-9 and demographics), and the Polish Q-CHAT dataset on Mendeley Data. See `data/README.md`.

## Citation

If you use this code, please cite the paper (see `CITATION.cff`; journal details will be added on publication).

## License

Code: MIT License (see `LICENSE`). Figures: CC BY 4.0.

## Contact

Ahmed Khalil Abbas — ahmed.khalil@bhu.ac.in — ORCID [0009-0002-8143-3475](https://orcid.org/0009-0002-8143-3475)
