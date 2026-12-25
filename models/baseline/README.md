
# Baseline Model

## Model Information

- Project: Bateriku Warranty Claim Management System
- Model name: Decision Tree Classifier
- Model version: 1.0.0
- Model type: Baseline Model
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
- Original input features: 4
- Encoded features: 8
- Tree depth: 4
- Number of leaves: 7

## Evaluation Results

| Metric | Result |
|---|---|
| Accuracy | 1.0000 |
| Precision (Weighted) | 1.0000 |
| Recall (Weighted) | 1.0000 |
| F1-Score (Weighted) | 1.0000 |
| F1-Score (Macro) | 1.0000 |

## Reproducibility Verification

- Model checksum verification: PASS
- Preprocessor checksum verification: PASS
- Prediction consistency: PASS
- Matching predictions: 60 out of 60
- Overall reproducibility status: PASS

## Model Artifacts

- baseline_model_v1_0.joblib
- baseline_preprocessor_v1_0.joblib
- baseline_model_manifest_v1_0.json

## Limitations

The baseline model was trained and evaluated using
synthetic data. Perfect accuracy may reflect the
rules used to generate the synthetic dataset.

The results do not demonstrate real-world warranty
claim prediction accuracy.

Human verification is required before actual
warranty claim approval.

## Governance Status

- Approval status: Pending Approval
- Deployment status: Not Deployed
- Purpose: Academic experimentation

## Related Documentation

- [Experiment Plan](../../docs/experiment_plan.md)
- [Dataset Change Request](../../docs/dataset_change_request.md)
- [Dataset Approval](../../docs/dataset_approval.md)
- [Expanded Dataset](../../data/expanded/README.md)
