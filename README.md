Risk-Stratified Mondrian Conformal Prediction and Alert Fusion for Spacecraft CDM Sequences

Official implementation and validation-locked reproduction notebook for the IEEE conference paper:
"Risk-Stratified Mondrian Conformal Prediction and Alert Fusion for Spacecraft CDM Sequences."

Dataset

This study uses the raw ESA Kelvins Spacecraft Collision Avoidance Challenge dataset (cleanup_cdm_history_2015-2019.csv), comprising 199,082 Conjunction Data Messages (CDMs) across 15,321 conjunction events collected by the European Space Agency (ESA) between 2015 and 2019.
• Official Competition & Benchmark Portal: ESA Kelvins Collision Avoidance Challenge
• Kaggle Dataset Mirror Used in Notebook: ESA Kelvins CDM History (2015–2019) on Kaggle
• Reference Paper: T. Uriot et al., "Spacecraft collision avoidance challenge: Design and results of a machine learning competition," Astrodynamics, vol. 6, pp. 121–140, 2022. https://doi.org/10.1007/s42064-021-0101-5

Repository Contents

• mondrian_conformal_cdm.ipynb (or downloaded.ipynb) — End-to-end deterministic reproduction pipeline (seed = 42), including preprocessing (12,398 filtered events), TimeQuery Transformer replication, validation-only two-fold CV cutoff selection (p_hi = 0.15), Mondrian conformal calibration, conformal decision fusion, and 50-split stability analysis.

Reproducing the Results

1. Download cleanup_cdm_history_2015-2019.csv from the dataset link above.
2. Update DATA_PATH in Cell 1 of the notebook to point to your local CSV file (or attach the dataset directly on Kaggle).
3. Run all cells sequentially from top to bottom on GPU (seed = 42) to reproduce Tables I–V and Fig. 2 of the paper.
