Credit Risk Modelling

A credit risk assessment web application built with **Streamlit** and **scikit-learn**. Given an applicant's demographic, financial, and loan details, the app estimates their probability of default, translates it into a credit score on a **300–900** scale, and assigns a corresponding risk rating.

---

## Overview

Evaluating loan applications requires balancing borrower affordability, credit history, and loan structure. This project wraps a trained **Logistic Regression** credit-scoring model inside a clean, interactive interface so underwriters or analysts can test scenarios in real time without touching code.

When you submit an applicant profile, the app:
1. Computes the **Loan-to-Income Ratio** automatically from the loan amount and annual income.
2. Encodes categorical attributes and scales numerical features using the pre-fitted `MinMaxScaler` stored in `artifacts/model_data.joblib`.
3. Predicts the **Default Probability** and converts the non-default probability into a **Credit Score** (`300 + (1 - P(default)) × 600`).
4. Maps the score to one of four credit rating bands.

### Credit Score Bands

| Credit Score Range | Rating |
| :--- | :--- |
| 300 – 499 | **Poor** |
| 500 – 649 | **Average** |
| 650 – 749 | **Good** |
| 750 – 900 | **Excellent** |

---

## Input Parameters

The Streamlit interface (`main.py`) collects 11 applicant and loan inputs across a 4×3 grid layout:

| Parameter | Type / Options | Notes |
| :--- | :--- | :--- |
| **Age** | Integer (`18`–`100`) | Applicant's age in years |
| **Income** | Numeric (`≥ 0`) | Applicant's annual income |
| **Loan Amount** | Numeric (`≥ 0`) | Requested loan principal |
| **Loan Tenure (months)** | Integer (`≥ 0`) | Repayment duration in months |
| **Avg DPD** | Numeric (`≥ 0`) | Average Days Past Due per delinquency |
| **Delinquency Ratio** | Integer (`0`–`100`) | Percentage of delinquent periods |
| **Credit Utilization Ratio** | Integer (`0`–`100`) | Percentage of available credit currently used |
| **Open Loan Accounts** | Integer (`1`–`4`) | Number of active loan accounts |
| **Residence Type** | `Owned`, `Rented`, `Mortgage` | Current housing status |
| **Loan Purpose** | `Education`, `Home`, `Auto`, `Personal` | Purpose of the requested loan |
| **Loan Type** | `Unsecured`, `Secured` | Collateral status of the loan |

> **Note:** `Loan to Income Ratio` is derived on the fly (`loan_amount / income`) and displayed directly in the form.

---

## Project Structure

```text
ml-project-credit-risk-model/
├── artifacts/
│   └── model_data.joblib     # Serialized LogisticRegression model, MinMaxScaler, and feature lists
├── main.py                   # Streamlit UI and user input handling
├── prediction_helper.py      # Feature preparation, scaling, probability, and score calculation
├── requirements.txt          # Pinned Python dependencies
└── README.md
```

---

## Getting Started

### Prerequisites

- **Python 3.10** (recommended to match the pinned package versions in `requirements.txt`, including `scikit-learn==1.3.0`)
- `pip`

### Installation & Running Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/sumitsaha-cse/ml-project-credit-risk-model.git
   cd ml-project-credit-risk-model
   ```

2. **Create and activate a virtual environment**

   On Windows (PowerShell):
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   On macOS / Linux:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch the Streamlit app**
   ```bash
   streamlit run main.py
   ```

Once started, open the local URL printed in your terminal (typically `http://localhost:8501`) to use the credit risk calculator.

---

## Tech Stack

- **Frontend:** [Streamlit](https://streamlit.io/) (`1.22.0`)
- **Machine Learning & Preprocessing:** [scikit-learn](https://scikit-learn.org/) (`1.3.0`), [joblib](https://joblib.readthedocs.io/) (`1.3.2`)
- **Data Manipulation:** [pandas](https://pandas.pydata.org/) (`2.0.2`), [NumPy](https://numpy.org/) (`1.25.0`)
