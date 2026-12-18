# Healthcare-Claims-Anomaly-Detection
Explainable healthcare claims anomaly detection using Microsoft Fabric, PySpark, Python, Isolation Forest, rule-based screening, and Streamlit for human review of unusual claims.
# Explainable Healthcare Claims Anomaly Detection

## Project Overview

An end-to-end healthcare analytics project combining explainable business rules and unsupervised machine learning to identify unusual healthcare claims for human review.

The project uses synthetic Synthea data and demonstrates data engineering, financial validation, anomaly detection, and interactive claim review.

## Objectives

- Build a validated claim-level analytics dataset.
- Identify unusual claims using explainable rules.
- Detect unusual billing patterns using Isolation Forest.
- Compare rule-based and model-based review candidates.
- Develop an interactive Streamlit reviewer application.

## Technology Stack

- Microsoft Fabric
- PySpark
- Python
- Pandas
- Scikit-learn
- Isolation Forest
- Streamlit

## Dataset

| Dataset | Records |
|---|---:|
| Patients | 1,163 |
| Encounters | 61,459 |
| Claims | 117,889 |
| Claims Transactions | 711,238 |

## Project Pipeline

1. Ingest synthetic Synthea data.
2. Clean and validate data in the Silver layer.
3. Create claim-level features in the Gold layer.
4. Split claims chronologically into training and evaluation datasets.
5. Apply explainable rules and train Isolation Forest.
6. Compare flagged claims.
7. Review results using Streamlit.

## Key Results

| Review Category | Claims |
|---|---:|
| Rules Only | 2,302 |
| Model Only | 326 |
| Both | 271 |
| Total Flagged | 2,899 |

Isolation Forest identified 326 additional review candidates beyond the rule-based approach.

## Limitations

The dataset does not contain adjudicated fraud labels. All flags represent candidates for human review.

## Author

Konidala Devasri Choudary

M.S. Health Informatics  
University of North Texas
