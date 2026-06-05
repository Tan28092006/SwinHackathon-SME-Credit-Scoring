<p align="center">
  <img src="https://img.shields.io/badge/Swin%20Hackathon-2026-blueviolet?style=for-the-badge&logo=starship&logoColor=white" alt="Swin Hackathon 2026"/>
  <img src="https://img.shields.io/badge/AI%20Powered-Credit%20Scoring-00C853?style=for-the-badge&logo=tensorflow&logoColor=white" alt="AI Powered"/>
  <img src="https://img.shields.io/badge/XGBoost-SHAP-FF6F00?style=for-the-badge&logo=xgboost&logoColor=white" alt="XGBoost + SHAP"/>
  <img src="https://img.shields.io/badge/AWS-Cloud%20Infrastructure-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS"/>
</p>

<h1 align="center">
  🏦 HACDS — Hybrid Agentic Credit Decision System
</h1>

<p align="center">
  <strong>An AI-powered credit assessment framework for Vietnamese SMEs</strong><br/>
  <em>Integrating alternative digital signals, explainable ML, and LLM-based decision support</em>
</p>

<p align="center">
  <a href="docs/Swin_Hackathon_Proposal.pdf">📄 Full Proposal (PDF)</a>
</p>

---

## 🌍 The Problem

Small and medium-sized enterprises (SMEs) make up **95% of all registered businesses** in Vietnam, yet face a staggering credit gap:

| Metric | SMEs | Large Enterprises |
|---|---|---|
| Loan Approval Rate | **9.3%** | 56.1% |
| Revenue Share | 19% | — |
| Disadvantage in Approval | −20 to −23% | Baseline |

> Traditional banks require **audited financial statements** for credit evaluation — something most micro and small F&B businesses simply cannot afford. HACDS bridges this gap with AI.

---

## 💡 Our Solution

**HACDS** (Hybrid Agentic Credit Decision System) is a **4-layer modular architecture** that replaces rigid document-based lending with an intelligent, explainable, and scalable credit assessment pipeline.

```
┌─────────────────────────────────────────────────────────────────┐
│                    🏦  HACDS ARCHITECTURE                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐   ┌──────────────────┐   ┌────────────────┐  │
│  │  📄 Layer 1   │   │   🔍 Layer 2      │   │  🛡️ Layer 3    │  │
│  │  Document     │──▶│  Multimodal       │──▶│  Cross-Source  │  │
│  │  Digitization │   │  Scanner Engine   │   │  Validation    │  │
│  │              │   │                  │   │  & Trust       │  │
│  │  • OCR       │   │  • Google Ratings │   │  Penalties     │  │
│  │  • Textract  │   │  • Foody Scores   │   │               │  │
│  │  • Identity  │   │  • NLP Sentiment  │   │  • Anomaly     │  │
│  │    Extraction│   │  • Review Mining  │   │    Detection   │  │
│  └──────────────┘   └──────────────────┘   └───────┬────────┘  │
│                                                     │          │
│                          ┌──────────────────────────▼────────┐ │
│                          │         🤖 Layer 4                 │ │
│                          │   Hybrid Credit Decision Engine   │ │
│                          │                                   │ │
│                          │   XGBoost ──▶ SHAP ──▶ LLM Agent │ │
│                          │   (Predict)  (Explain)  (Report)  │ │
│                          │                                   │ │
│                          │   ┌─────────┐    ┌─────────────┐  │ │
│                          │   │ APPROVE │    │  ESCALATE   │  │ │
│                          │   │  ✅ 78   │    │  ⚠️ Human    │  │ │
│                          │   │ /100    │    │  Review     │  │ │
│                          │   └─────────┘    └─────────────┘  │ │
│                          └───────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔬 Key Technical Components

### Layer 1 — Document Digitization
| Component | Technology | Purpose |
|---|---|---|
| Identity Extraction | **Llama 4 Vision** (Groq API) | Extract business registration fields from scanned documents |
| Financial OCR | **AWS Textract** | Parse bank statements and revenue reports at transaction level |
| ETL Pipeline | **AWS Glue** | Map extracted data into standardized schema |

### Layer 2 — Multimodal Scanner Engine
| Component | Technology | Purpose |
|---|---|---|
| Anti-Scraping Bypass | **Playwright** + Vision LLM | Capture platform data via screenshots → structured JSON |
| API Metadata | **Serper / SerpApi** | Google Business ratings, review volumes, platform signals |
| Review NLP | **Llama 3.3** | Structured sentiment scoring, risk flag extraction |
| Price Estimation | **IQM Filtering** | Robust menu pricing via Interquartile Mean |

### Layer 3 — Cross-Validation & Trust Penalty
- **Rating Gap Detection** — Quantifies divergence between Google and Foody ratings
- **Anomaly Feature Injection** — `is_anomaly_detected`, `var_trust_penalty_score` encoded as model features
- **Conservative Boundaries** — XGBoost learns to be cautious under low-trust conditions

### Layer 4 — Hybrid Decision Engine
| Stage | Tool | Output |
|---|---|---|
| **Prediction** | XGBoost (cost-sensitive) | Binary decision (Approve/Reject) + Credit Score (0–100) |
| **Explainability** | SHAP | Feature-level contribution analysis per SME profile |
| **Reporting** | Gemini Agent | Structured Markdown credit report with reasoning |
| **Escalation** | Rule-based | High-risk/contradictory cases → human review queue |

> 🔒 **Result Immutability Principle**: The LLM agent **cannot modify** the XGBoost prediction. It can only explain, annotate, and flag for human review.

---

## 🗂️ Project Structure

```
SwinHackathon-SME-Credit-Scoring/
├── 📄 README.md                    # You are here
├── 📁 docs/
│   └── Swin_Hackathon_Proposal.pdf # Full technical proposal
├── 📁 data/                        # Datasets and feature matrices
│   ├── raw/                        # Raw SME documents & signals
│   └── processed/                  # Engineered tabular features
├── 📁 src/                         # Source code
│   ├── ingestion/                  # Document OCR & identity extraction
│   ├── scanner/                    # Multimodal platform data collection
│   ├── features/                   # Feature engineering pipelines
│   ├── model/                      # XGBoost training & evaluation
│   ├── explainability/             # SHAP analysis
│   └── agent/                      # LLM report generation
├── 📁 notebooks/                   # Jupyter exploration notebooks
├── 📁 reports/                     # Generated credit assessment reports
└── 📁 config/                      # Configuration files
```

---

## 🚀 Getting Started

### Prerequisites
```bash
Python >= 3.10
AWS Account (Textract, Glue)
Groq API Key (Llama Vision)
Google Gemini API Key
```

### Installation
```bash
# Clone the repository
git clone https://github.com/Tan28092006/SwinHackathon-SME-Credit-Scoring.git
cd SwinHackathon-SME-Credit-Scoring

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys
```

### Quick Run
```bash
# Run the full credit assessment pipeline on a sample SME
python -m src.pipeline --input data/raw/sample_sme.json --output reports/
```

---

## 📊 Model Performance

| Metric | Value | Notes |
|---|---|---|
| Accuracy | — | *To be validated with ~100 labeled SME samples* |
| Precision (Reject) | — | *Cost-sensitive training prioritizes minimizing false approvals* |
| SHAP Coverage | 100% | Every prediction includes feature-level explanation |
| Human Escalation | Automatic | Contradictory or high-risk cases flagged for manual review |

> 📌 This is a **proof-of-concept** system. Production deployment requires larger datasets, regulatory integration, and infrastructure scaling.

---

## 🔐 Data Governance & Safety

| Safeguard | Implementation |
|---|---|
| **Encryption** | All sensitive data encrypted in transit and at rest |
| **Access Control** | Role-based authorization for credit data |
| **Result Integrity** | LLM cannot alter ML predictions (immutability rule) |
| **Human-in-the-Loop** | High-risk cases routed to human credit officers |
| **Missing Data** | Encoded as −999 for sparsity-aware learning (no interpolation) |
| **Bias Mitigation** | Cross-validation + regularization on small datasets |

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/XGBoost-FF6600?style=flat-square&logo=xgboost&logoColor=white" alt="XGBoost"/>
  <img src="https://img.shields.io/badge/SHAP-00897B?style=flat-square&logoColor=white" alt="SHAP"/>
  <img src="https://img.shields.io/badge/AWS_Textract-FF9900?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS Textract"/>
  <img src="https://img.shields.io/badge/AWS_Glue-FF9900?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS Glue"/>
  <img src="https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=google&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Llama_4-0467DF?style=flat-square&logo=meta&logoColor=white" alt="Llama"/>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="scikit-learn"/>
</p>

---

## 📚 References

1. FiinGroup, *"Vietnam's SME Credit Outlook: Opportunities and Risks,"* Analytic Report – Issue #02, Aug. 2025. [[Link]](https://fiingroup.vn/upload/docs/%5BEN%5D-FiinGroup-Vietnam-SME-Risk-Landscape.pdf)

2. A. D. Nguyen, T. H. Ngo, and V. T. Nguyen, *"Constraints of Small and Medium Enterprises Access to Bank Loans: Evidence from Vietnam Manufacturing Firms,"* Academy of Strategic Management Journal, vol. 18, no. 6, pp. 1–10, 2019. [[Link]](https://www.abacademies.org/articles/constraints-of-small-and-medium-enterprises-access-to-bank-loans-evidence-from-vietnam-manufacturing-firms-8951.html)

---

## 📜 License

This project is developed for the **Swin Hackathon 2026** competition. All rights reserved.

---

<p align="center">
  <strong>Built with ❤️ for Vietnamese SMEs who deserve fair access to credit.</strong>
</p>