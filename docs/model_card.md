# Model Card

## 1. Model Information

- Project: Bateriku Warranty Claim Management System
- Model Name: Decision Tree Classifier
- Model Version: 1.0.0
- Model Type: Selected Baseline Model
- Dataset Version: 1.1.0
- Data Contract Version: 1.0.0
- Package ID: PKG-001
- Inference Contract ID: INF-001
- Model Selection Reference: MSD-001
- Model Approval Reference: MAP-001
- Data Classification: Synthetic
- Environment: Academic Simulation

## 2. Model Purpose

The model provides preliminary recommendations
for battery warranty claims to support human
reviewers during the warranty verification process.

The model does not replace human decision-making
or authorize automatic warranty claim decisions.

## 3. Intended Use

- Academic MLOps simulation.
- Preliminary warranty claim assessment.
- Demonstration of model inference and verification.
- Decision support for human reviewers.

## 4. Prohibited Use

- Production deployment.
- Automatic warranty claim approval.
- Automatic warranty claim rejection.
- Unsupervised customer-facing decisions.
- Use as a replacement for human verification.

## 5. Model Inputs

| Feature | Description |
|---|---|
| battery_brand | Battery brand |
| warranty_months | Warranty duration in months |
| battery_age_months | Battery age in months |
| inspection_status | Warranty inspection status |

## 6. Model Outputs

The model produces one of three preliminary
recommendations:

- Approved
- Pending
- Rejected

Prediction confidence is expressed between 0 and 1.

Prediction confidence does not guarantee accuracy.

## 7. Model Performance

The packaged model was evaluated using
60 synthetic testing records.

| Metric | Threshold | Result | Status |
|---|---:|---:|---|
| Accuracy | 0.80 | 1.00 | PASS |
| Weighted F1-score | 0.80 | 1.00 | PASS |
| Macro F1-score | 0.80 | 1.00 | PASS |
| Rejected Claim Recall | 0.80 | 1.00 | PASS |

These results represent synthetic data evaluation
and do not demonstrate real-world reliability.

## 8. Model Verification

| Verification Area | Status |
|---|---|
| Clean-Process Model Loading | PASS |
| Input and Output Contract Compliance | PASS |
| Minimum Model Quality | PASS |
| Controlled Failure Verification | PASS |
| Responsible AI and Human Oversight | PASS |

## 9. Model Limitations

- The model was developed using synthetic data.
- Real-world reliability has not been verified.
- Demographic fairness has not been evaluated.
- Performance across battery brands has not been evaluated.
- Prediction confidence calibration has not been verified.
- Incorrect recommendations may affect customers
  and business operations.

## 10. Responsible AI and Human Oversight

- Human verification is mandatory.
- Human reviewers retain final decision authority.
- Human reviewers may override AI recommendations.
- Manual warranty verification is required when
  inference fails.
- Automatic retraining, rollback and model
  promotion are disabled.
- Customer data privacy must be protected.

## 11. Model Readiness Decision

| Assessment | Decision |
|---|---|
| Model Verification | PASS |
| Fairness Assessment | NOT FULLY VERIFIED |
| Real-World Reliability | NOT VERIFIED |
| Active Production Blockers | 9 |
| Academic Simulation | CONDITIONAL GO |
| Production Deployment | NO-GO |

## 12. Supporting Evidence

- [Model Registry](../registry/)
- [Baseline Model Artifacts](../models/baseline/)
- [Candidate Model Artifacts](../models/candidate/)
- [Model Packaging](../packaging/)
- [Model Verification](../verification/)
- [Governance Assessment](../governance/)
- [Model Approval](model_approval.md)

## 13. Conclusion

The Decision Tree Classifier version 1.0.0
is conditionally ready for restricted academic
simulation.

Production deployment is not permitted until
unresolved risks, fairness limitations and
real-world reliability requirements have been
addressed and formal approval has been granted.
