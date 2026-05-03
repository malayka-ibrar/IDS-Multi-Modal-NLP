# Multi-Modal Intrusion Detection System

## Overview
Multi-modal IDS combining numerical features (NSL-KDD), NLP payload analysis (DistilBERT), 
and temporal behavior analysis with XAI explainability and LLM-powered alerts.

## Key Results
| Attack Type | Before NLP | After NLP | Improvement |
|-------------|-----------|-----------|-------------|
| R2L | 5.41% | **100%** | +94.59% |
| U2R | 2.00% | **84%** | +82.00% |
| Probe | 60.93% | **97.44%** | +36.51% |

## Features
- Multi-class classification (Normal, DoS, Probe, R2L, U2R)
- Behavior feature engineering (7 temporal features)
- NLP payload analysis with DistilBERT embeddings
- SMOTE analysis proving feature overlap > class imbalance
- XAI explainability (SHAP, Feature Importance)
- LLM-powered security alert generation
- Multi-modal fusion model (116 num + 50 NLP + 7 behavior)

## Technologies
Python, Scikit-learn, DistilBERT, Sentence-Transformers, SHAP, Pandas, NumPy

## Structure
- `data_cleaner.py` - Multi-class preprocessing
- `models/` - DT, SVM, RF implementations
- `preprocessing/` - Behavior analysis
- `training/` - SMOTE training
- `xai/` - Feature importance analysis
- `nlp_integration/` - NLP features + LLM alerts
- `results/` - All plots and outputs

## Installation
```bash
pip install -r requirements.txt
##Run
python main.py
