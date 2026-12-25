# Model Evaluation and Comparison

## Project Information

- Project: Bateriku Warranty Claim Management System
- Dataset Version: 1.1.0
- Data Contract Version: 1.0.0
- Data Classification: Synthetic
- Total Records: 300
- Training Records: 240
- Testing Records: 60
- Random Seed: 42

## Model Performance Comparison

| Evaluation Metric | Baseline Model | Candidate Model |
|---|---|---|
| Algorithm | Decision Tree | Random Forest |
| Model Version | 1.0.0 | 1.1.0 |
| Test Accuracy | 100% | 100% |
| Weighted Precision | 100% | 100% |
| Weighted Recall | 100% | 100% |
| Weighted F1-Score | 100% | 100% |
| CV Mean Accuracy | 98.75% | 97.92% |
| CV Mean F1 Macro | 98.97% | 98.27% |
| Model Complexity | Low | Higher |
| Explainability | High | Moderate |

## Model Selection Decision

The Decision Tree Classifier v1.0.0 is retained as the
selected model because it achieved higher mean
cross-validation accuracy, lower model complexity
and better explainability.

The Random Forest candidate model is not promoted
because it does not provide sufficient performance
improvement over the baseline model.

## Evaluation Evidence

The following files will be stored in this directory:

- baseline_confusion_matrix.png
- candidate_confusion_matrix.png
- model_comparison_report.csv
- model_selection_decision.json
- cross_validation.png

## Limitations

- Both models were evaluated using synthetic data.
- Perfect test accuracy may reflect synthetic data generation rules.
- Real-world performance has not been verified.
- Human verification is required before actual warranty approval.

## Governance Status

- Selected Model: Decision Tree Classifier v1.0.0
- Decision Reference: MSD-001
- Candidate Promotion: Not Promoted
- Approval Status: Pending Approval
- Deployment Status: Not Deployed
