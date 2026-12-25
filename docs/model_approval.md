# Model Approval and Governance

## 1. Approval Information

- Approval Reference: MAP-001
- Project: Bateriku Warranty Claim Management System
- Model Selection Reference: MSD-001
- Dataset Approval Reference: DAP-001
- Approval Type: Simulated Academic Approval
- Date: 25 December 2026

## 2. Selected Model

- Model Name: Decision Tree Classifier
- Model Version: 1.0.0
- Dataset Version: 1.1.0
- Data Contract Version: 1.0.0
- Data Classification: Synthetic
- Random Seed: 42

## 3. Model Evaluation Results

| Evaluation Metric | Result |
|---|---|
| Test Accuracy | 100% |
| Weighted Precision | 100% |
| Weighted Recall | 100% |
| Weighted F1-Score | 100% |
| CV Mean Accuracy | 98.75% |
| CV Mean F1 Macro | 98.97% |
| Reproducibility | PASS |
| Model Checksum Verification | PASS |
| Preprocessor Checksum Verification | PASS |

## 4. Approval Justification

The Decision Tree Classifier is recommended for
simulated approval because it provides:

- Higher mean cross-validation accuracy.
- Lower model complexity.
- Better explainability.
- Consistent predictions after model reload.
- Successful artifact integrity verification.

The Random Forest candidate model v1.1.0 is not
promoted because it does not provide sufficient
performance improvement over the baseline model.

## 5. Risk and Limitations

- The model was trained using synthetic data.
- Perfect test accuracy may reflect synthetic
  data generation rules.
- Real-world performance has not been verified.
- Incorrect predictions may affect warranty
  claim decisions.
- Human verification is required before actual
  warranty approval.

## 6. Approval Conditions

- Use the model for academic simulation only.
- Maintain dataset and model version records.
- Verify artifact checksums before deployment.
- Require human review of warranty decisions.
- Monitor model performance and prediction errors.
- Conduct further validation using authorised
  real-world data before production deployment.

## 7. Approval Decision

- Selected Model: Decision Tree Classifier v1.0.0
- Candidate Promotion: Not Promoted
- Proposed Approval Status: Approved for Simulation
- Production Approval: Not Approved
- Deployment Status: Not Deployed

This document represents a proposed simulated
approval for academic purposes. It does not
represent actual organisational approval.

## 8. Approval Record

- Prepared By: Project Developer
- Review Type: Academic Simulation
- Approval Confirmation: Pending
