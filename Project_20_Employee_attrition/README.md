# Employee Attrition Prediction: GBDT + Neural Network Ensembles
__Summary__: Predicting employee attrition (binary, evaluated with **ROC AUC**) using out-of-fold (OOF) stacking and blending of gradient-boosted trees and PyTorch tabular networks.

__Introduction__

This project employs a family of GBDT and Neural Network architecture, and utilizes ensemble approach to develop a model to predict employee attrition evaluated by ROC-AUC. At the first step, a comprehensive EDA is performed. In the next step, using the findings from EDA, I performed feature engineering generating __XX__ new features. In the next step, the features are pruned and two family of models (GBDT and NN) are utilized and trained via OOF approach. The result then blended into a single model to generate the inference. 

## Approach
| Notebook | What it does |
|---|---|
| `notebooks/01_gbdt_ensemble.ipynb` | Feature engineering, LightGBM / XGBoost / CatBoost (multi-GPU), repeated stratified K-fold OOF, optional Optuna tuning, hill climbing, scipy weight search, stacking |
| `notebooks/02_pytorch_nn_ensemble.ipynb` | MLP, TabResNet, DCN-v2 and FT-Transformer with embeddings and mixed precision, trained on 2 GPUs concurrently, then the same ensembling, optionally blended with the GBDT OOFs |

## Results
| Model family | CV AUC |
|---|---|
| GBDT ensemble |  |
| NN ensemble |  |
| Blended |  |

## Reproduce
1. Put `train.csv` and `test.csv` in `data/`.
2. `pip install -r requirements.txt`
3. Run notebook 01, then 02 (02 picks up `outputs/oof_all.csv` automatically).


## EDA

[EDA]([https://github.com/Sean-Toroghi/portfolio/blob/main/Project_20_Employee_attrition/src/Employee%20Attrition%20EDA%20Report.html](https://github.com/Sean-Toroghi/portfolio/tree/main/Project_20_Employee_attrition/reports#readme))
