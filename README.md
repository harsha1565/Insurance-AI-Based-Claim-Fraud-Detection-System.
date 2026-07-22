# FraudGuard v3 — AI-Based Insurance Claim Fraud Detection System

**ML Ensemble (Random Forest + ExtraTrees + Gradient Boosting) · 5-Agent LLM Investigation Pipeline (Groq Llama 3 70B) · Automatic Document Extraction**

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![React](https://img.shields.io/badge/frontend-React%2018-blue)
![Python](https://img.shields.io/badge/ml-scikit--learn-orange)

---

## Overview

FraudGuard is a two-layer insurance claim fraud detection system:

1. **Instant ML Scoring** — A trained ensemble model scores every claim (0–99% fraud probability) in real time, entirely in-browser, with no API calls needed.
2. **AI Investigation Pipeline** — Five sequential Llama 3 70B agents (via Groq) perform a deeper investigative analysis: document verification, narrative consistency, statistical signal scoring, investigator-style reasoning, and a formal written report.

The goal: give insurers an automated first layer of triage, so human reviewers spend their time on the claims that actually need scrutiny — instead of manually reviewing every claim filed.

---

## What It Does

- **ML Scoring** — Instant fraud probability using a Random Forest + ExtraTrees + Gradient Boosting ensemble, replicated client-side in JavaScript.
- **AI Investigation** — 5 Llama 3 70B agents run sequentially: Document Extraction → Narrative Analysis → Fraud Detection → Investigator Reasoning → Formal Report.
- **Document Upload** — Paste any claim text and Groq automatically extracts all 17 structured fields for review.
- **Risk Breakdown** — Factor-by-factor analysis categorized as High Risk, Elevated Risk, or Mitigating.
- **Audit Log** — Tracks every claim analyzed in the session.

---

## Machine Learning Model

**Weighted soft-voting ensemble** of three tree-based classifiers:

| Model | Weight | Role |
|---|---|---|
| Random Forest (600 trees) | 55% | Stable, low-variance base |
| ExtraTrees (600 trees) | 15% | High-randomness complement |
| Gradient Boosting (400 trees) | 30% | Sequential error correction |

### Handling Class Imbalance
Fraud makes up only ~6% of the training data. This was addressed with:
- **Oversampling** the fraud class to ~39% of the balanced training set
- **Class weighting** (`{0:1, 1:4}`) to penalize missed fraud 4× more heavily
- **Threshold tuning** — tested thresholds from 0.05–0.95, selected **0.65** to maximize real-world accuracy

### Feature Engineering
40+ engineered features across four categories:
- **Target-encoded fraud rates** (8 features) — e.g. policy type, vehicle category, address-change recency
- **Binary risk flags** (18 features) — e.g. no police report, no witness, recent address change
- **Interaction features** (9 features) — e.g. "fault claim + no police report", "young driver + expensive + collision"
- **Composite risk scores** (3 features) — weighted blend of the above into single risk signals

**Top predictive features:** `injury_ratio`, composite risk signal, high-injury-ratio flag, no-police-report flag.

---

## Model Performance

| Metric | Value |
|---|---|
| Accuracy | 94.20% |
| ROC-AUC | 0.8381 |
| Precision | 87.5% |
| Recall | 71.4% |
| F1-Score | 0.786 |
| Cross-validated AUC (5-fold) | 0.8516 ± 0.012 |

Threshold was tuned for **higher precision** — minimizing false accusations against genuine policyholders — while still catching the majority of real fraud for human review.

---

## AI Agent Pipeline

Powered by **Groq's LPU inference** running **Llama 3 70B** (`llama3-70b-8192`) at ~300 tokens/sec — fast enough to run five agents sequentially in real time, on Groq's free tier.

| Agent | Role |
|---|---|
| 1. Document Agent | Verifies extracted claim data, flags missing fields |
| 2. Claim Analysis Agent | Checks narrative consistency, compares against historical fraud cases (RAG) |
| 3. Fraud Detection Agent | Scores statistical/rule-based fraud signals |
| 4. Investigator Reasoning Agent | Synthesizes findings like a human investigator |
| 5. Report Agent | Produces a formal written fraud assessment report |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + Vite 5 |
| ML | scikit-learn (Random Forest, ExtraTrees, Gradient Boosting) |
| LLM | Groq — Llama 3 70B |
| Backend (optional) | FastAPI + Uvicorn |
| Training data | fraud_oracle.csv + carclaims.csv (15,420 rows) |

---

## Getting Started

### Run the app (frontend only — no backend required)
```bash
cd frontend/
npm install
npm run dev
# Open http://localhost:3000
# Enter your free Groq API key (console.groq.com)
```

### Get a free Groq API key
1. Go to https://console.groq.com
2. Sign up (no credit card required)
3. Click **API Keys → Create Key**
4. Paste it into the FraudGuard login screen

### Re-train the model
```bash
# Download datasets from https://www.kaggle.com/datasets/roshansharma/insurance-fraud-detection
cp ~/Downloads/fraud_oracle.csv data/
cp ~/Downloads/carclaims.csv    data/

cd ml/
pip install -r requirements.txt
python train_model.py
# ~3-5 minutes. Saves models/ folder.
```

### Optional backend API
```bash
cd backend/
pip install -r requirements.txt
uvicorn fraud_api:app --reload --port 8000
# API docs available at http://localhost:8000/docs
```

---

## Project Structure

```
├── frontend/          # React + Vite web app
├── backend/           # Optional FastAPI REST API
├── ml/                # Model training pipeline
├── data/              # Training/test datasets
├── models/            # Saved trained model artifacts
└── docs/
    └── TECHNICAL_DOCUMENTATION.md   # Full architecture, algorithms, feature reference
```

---

## Full Documentation

See [`docs/TECHNICAL_DOCUMENTATION.md`](docs/TECHNICAL_DOCUMENTATION.md) for complete details on architecture, algorithms, feature engineering, training pipeline, agent design, dataset schemas, and API reference.

---

## License

Provided for educational and research purposes.
 # FraudGuard v3

**Insurance Claim Fraud Detection System**

ML Ensemble (RF+ET+GB) · Groq Llama 3 70B · 5-Agent AI Pipeline · Document Extraction

---

## Quick Start

```bash
cd frontend/
npm install
npm run dev
# Open http://localhost:3000
# Enter your Groq API key (free at console.groq.com)
```

That's it. No Python, no backend, no database needed.

---

## What It Does

1. **ML Scoring** — Instant fraud probability (0–99%) using a trained Random Forest + ExtraTrees + Gradient Boosting ensemble. Runs in the browser with no API calls.

2. **AI Investigation** — 5 Llama 3 70B agents via Groq run sequentially: Document Extraction → Narrative Analysis → Fraud Detection → Investigator Reasoning → Formal Report.

3. **Document Upload** — Paste any claim text; Groq extracts all 17 fields automatically, highlighted in green for review.

4. **Risk Breakdown** — Factor-by-factor analysis categorised as High Risk, Elevated Risk, or Mitigating.

5. **Audit Log** — Tracks every claim analysed in the session.

---

## Getting a Groq API Key (Free)

1. Go to https://console.groq.com
2. Sign up (no credit card)
3. Click **API Keys → Create Key**
4. Paste into the FraudGuard login screen

---

## Re-train the Model

Download the datasets from Kaggle:
https://www.kaggle.com/datasets/roshansharma/insurance-fraud-detection

```bash
cp ~/Downloads/fraud_oracle.csv data/
cp ~/Downloads/carclaims.csv    data/
cd ml/
pip install -r requirements.txt
python train_model.py
# ~3-5 minutes. Saves models/ folder.
```

---

## Optional Backend

```bash
cd backend/
pip install -r requirements.txt
uvicorn fraud_api:app --reload --port 8000
# API docs at http://localhost:8000/docs
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + Vite 5 |
| Fonts | Syne · IBM Plex Mono · Plus Jakarta Sans |
| LLM | Groq — Llama 3 70B (`llama3-70b-8192`) |
| ML | scikit-learn — RF + ExtraTrees + GradientBoosting |
| Backend | FastAPI + Uvicorn (optional) |
| Training data | fraud_oracle.csv + carclaims.csv (15,420 rows) |

---

## Model Performance

| Metric | Value |
|--------|-------|
| Accuracy | 94.20% |
| ROC-AUC | 0.8381 |
| Precision | 87.5% |
| Recall | 71.4% |
| F1 Score | 0.786 |
| CV AUC | 0.8516 ± 0.012 |

---

## Full Documentation

See `docs/TECHNICAL_DOCUMENTATION.md` for the complete guide covering:
architecture, algorithms, feature engineering, training pipeline, agent design, dataset schemas, API reference, and more.
