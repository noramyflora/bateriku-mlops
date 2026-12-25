
# Candidate Model

## Model Information

- Project: Bateriku Warranty Claim Management System
- Model name: Random Forest Classifier
- Model version: 1.1.0
- Model type: Candidate Model
- Dataset version: 1.1.0
- Data contract version: 1.0.0
- Data classification: Synthetic
- Random seed: 42

## Training Configuration

- Total records: 300
- Training records: 240
- Testing records: 60
- Split ratio: 80:20
- Split method: Stratified Random Split
- Encoding method: One-Hot Encoding
- Number of encoded features: 8
- Number of trees: 100

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| Test Accuracy | 1.0000 |
| Weighted Precision | 1.0000 |
| Weighted Recall | 1.0000 |
| Weighted F1-Score | 1.0000 |
| Macro F1-Score | 1.0000 |
| CV Mean Accuracy | 0.9792 |
| CV Accuracy Standard Deviation | 0.0228 |
| CV Mean F1 Macro | 0.9827 |

## Model Artifacts

- candidate_model_v1_1.joblib
- candidate_preprocessor_v1_1.joblib
- candidate_model_manifest_v1_1.json

## Reproducibility Verification

- Model checksum verification: PASS
- Preprocessor checksum verification: PASS
- Prediction consistency: PASS
- Matching predictions: 60/60
- Overall reproducibility status: PASS

## Model Selection Decision

Decision ID: MSD-001

The Random Forest candidate model was compared
with the Decision Tree baseline model.

Both models achieved identical test accuracy.
However, the baseline model achieved higher
mean cross-validation accuracy and macro F1-score.

The baseline model also provides better
explainability and lower model complexity.

Therefore, the Decision Tree Classifier v1.0.0
is retained as the selected model.

## Governance Status

- Selected model: Decision Tree Classifier v1.0.0
- Candidate promotion: Not Promoted
- Approval status: Pending Approval
- Deployment status: Not Deployed

## Limitations

- The model was trained using synthetic data.
- Perfect test accuracy may reflect synthetic
  data generation rules.
- Real-world performance has not been verified.
- Human verification is required before actual
  warranty approval.
