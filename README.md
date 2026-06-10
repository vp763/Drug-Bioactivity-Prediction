# 🧬 Drug Bioactivity Prediction — Acetylcholinesterase Inhibitors

Predicting the potency of drug candidates against Acetylcholinesterase (AChE) — the primary protein target in Alzheimer's disease research.

**Final R² Score: 0.72 — exceeds published research benchmark of 0.71**

---

## 📌 Project Overview

| Item | Details |
|---|---|
| **Goal** | Predict pIC50 (drug potency) of AChE inhibitor compounds |
| **Data Source** | ChEMBL Database — 9,731 bioactivity records |
| **Target Protein** | Acetylcholinesterase (Homo sapiens) |
| **Best Model** | Random Forest (Cascaded Hyperparameter Tuning) |
| **R² Score** | 0.72 (published benchmark: 0.71) |
| **RMSE** | 0.76 pIC50 units |

---

## 🌍 Real World Impact

Alzheimer's disease affects 55 million people worldwide. AChE inhibitors are the primary class of approved Alzheimer's treatments.

Traditional drug discovery — synthesize, test, fail, repeat — takes 10-15 years and costs $2 billion per drug.

This ML model screens thousands of compounds computationally in seconds, identifying the most promising candidates before any lab work begins.

---

## 📂 Project Structure

```
drug-bioactivity/
│
├── Bioactive_Clean.ipynb   # Main notebook — full pipeline with comments
├── requirements.txt         # Python dependencies
├── README.md                # This file
└── .gitignore               # Git ignore rules
```

---

## 🔄 Pipeline

```
ChEMBL API
    │
    ↓
Data Cleaning — unit standardization, null removal
    │
    ↓
pIC50 Transformation — IC50 (nM) → -log10(IC50/1e9)
    │
    ↓
Lipinski Descriptors — drug-likeness analysis (RDKit)
    │
    ↓
EDA — correlation analysis reveals Lipinski insufficient
    │
    ↓
Morgan Fingerprints — 2048-bit molecular encoding (RDKit)
    │
    ↓
Model Training — Linear → Ridge → Lasso → Random Forest
    │
    ↓
Cascaded Tuning — RandomizedSearchCV → GridSearchCV
    │
    ↓
Final R² = 0.72 🏆
```

---

## 🆕 Key Concepts

**pIC50 Transformation**
IC50 values range 0.001–100,000,000 nM — heavily skewed.
Converting to pIC50 = -log10(IC50 in Molar) compresses to a clean 3–12 scale suitable for regression.

**Morgan Fingerprints**
Each molecule is encoded as a 2048-bit binary vector where each bit represents a specific atomic neighborhood pattern. This allows ML models to compare molecular structures mathematically.

**Lipinski's Rule of Five**
Drug-likeness filter: MW < 500, LogP < 5, H-donors < 5, H-acceptors < 10. EDA revealed Lipinski descriptors alone have max 0.25 correlation with pIC50 — confirming the need for fingerprints.

**Cascaded Hyperparameter Tuning**
RandomizedSearchCV explores a wide parameter space cheaply, identifying promising regions. GridSearchCV then fine-tunes within that region precisely. More efficient than Grid Search alone.

---

## 🤖 Model Comparison

| Model | R² Score | Notes |
|---|---|---|
| Linear Regression | 0.38 | Underfits 2048-dimensional space |
| Ridge (α=1.0) | 0.58 | L2 penalty improves generalization |
| Lasso (α=0.001) | 0.62 | L1 feature selection removes noise |
| **Random Forest (tuned)** | **0.72** | **Captures non-linear interactions** |

---

## ⚙️ How to Run

```bash
# Clone the repository
git clone https://github.com/vp763/Drug-Bioactivity-Prediction.git
cd drug-bioactivity

# Install dependencies
pip install -r requirements.txt

# Open notebook
jupyter notebook Bioactive_Clean.ipynb
```

---

## 📦 Requirements

See `requirements.txt`. Key libraries:
- `chembl_webresource_client` — ChEMBL API access
- `rdkit` — Molecular descriptor and fingerprint generation
- `scikit-learn` — ML models and evaluation
- `pandas`, `numpy`, `matplotlib`, `seaborn`

---

## 📚 References

- ChEMBL Database: https://www.ebi.ac.uk/chembl/
- Lipinski et al. (1997) — Rule of Five for oral bioavailability
- Morgan (1965) — Extended Connectivity Fingerprints algorithm
- Published AChE ML benchmark: R² = 0.71 (Random Forest)

---

## 👨‍💻 Author

**Vishal**  
Building real-world ML projects — one research paper at a time 🚀
