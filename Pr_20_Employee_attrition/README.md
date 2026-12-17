# Employee Attrition Prediction: GBDT + Neural Network Ensembles

Predicting employee attrition (binary, evaluated with **ROC AUC**) using out-of-fold (OOF) stacking
and blending of gradient-boosted trees and PyTorch tabular networks.

## Approach
| Notebook | What it does |
|---|---|
| `notebooks/01_gbdt_ensemble.ipynb` | Feature engineering, LightGBM / XGBoost / CatBoost (multi-GPU), repeated stratified K-fold OOF, optional Optuna tuning, hill climbing, scipy weight search, stacking |
| `notebooks/02_pytorch_nn_ensemble.ipynb` | MLP, TabResNet, DCN-v2 and FT-Transformer with embeddings and mixed precision, trained on 2 GPUs concurrently, then the same ensembling, optionally blended with the GBDT OOFs |

## Results
| Model family | CV AUC |
|---|---|
| GBDT ensemble | _fill in_ |
| NN ensemble | _fill in_ |
| Blended | _fill in_ |

## Reproduce
1. Put `train.csv` and `test.csv` in `data/`.
2. `pip install -r requirements.txt`
3. Run notebook 01, then 02 (02 picks up `outputs/oof_all.csv` automatically).

Data is not included. See the source competition or dataset page for the licence and download link.
