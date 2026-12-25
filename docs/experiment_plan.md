# MLOps Objective and Experiment Plan

## 1. Project Title

AI-Assisted Battery Warranty Verification and Claim
Management System for Bateriku.com.

## 2. Problem Context

Incomplete or missing warranty information may delay
the battery warranty verification process at Bateriku.com.

The proposed AI engine focuses on preliminary warranty
claim assessment to support authorised staff during
the verification process.

This is a limited component of the application proposed
in Assignment 1. Record matching is outside the scope
of this experiment because the current dataset does not
contain vehicle or battery serial identifiers.

## 3. MLOps Objectives

- To develop a reproducible AI engine for preliminary
  battery warranty claim assessment.
- To compare a rule-based baseline with a Decision
  Tree Classifier.
- To evaluate model performance using suitable metrics.
- To package the selected model with versioning,
  checksum and an inference contract.
- To implement automated model quality tests.
- To evaluate model readiness for future DevOps
  integration.

## 4. Dataset

Dataset name: Bateriku Synthetic Warranty Claims

Original dataset version: v1.0.0
Original number of records: 6

Proposed dataset version: v1.1.0
Proposed number of records: 300

The original dataset will be preserved without changes.
Dataset expansion is subject to lecturer approval.

The expanded dataset must undergo validation,
versioning, checksum verification and lineage
documentation before use.

Only synthetic data will be used.

## 5. Prediction Task

Task: Multiclass classification

Input features:

- battery_brand
- warranty_months
- battery_age_months
- inspection_status

Target variable:

- claim_status

Target classes:

- Approved
- Rejected
- Pending

The predicted status is a recommendation for human
review and not an official warranty decision.

## 6. Model Comparison

### 6.1 Baseline Model

Rule-Based Classifier

The baseline uses predefined warranty assessment
rules based on battery age, warranty duration and
inspection status.

This approach is selected because it is simple,
deterministic and easy to explain.

### 6.2 Candidate Model

Decision Tree Classifier

The Decision Tree is selected because it can handle
structured data and provide interpretable decision
patterns with relatively low computational cost.

## 7. Experiment Strategy

Proposed data split:

- Training: 70%
- Validation: 15%
- Testing: 15%

Random seed: 42

A stratified split will be used if the approved dataset
contains sufficient records for each class.

Both models will be evaluated using the same test set.

The validation set will be used for model selection
and parameter adjustment. The test set will be reserved
for final evaluation.

## 8. Data Leakage Prevention

- Exclude claim_id from model training.
- Use claim_status only as the target variable.
- Fit preprocessing using training data only.
- Keep the test dataset separate from model training.
- Prevent duplicate or related synthetic cases from
  appearing across different data splits.
- Use inspection_status only if it is available before
  the prediction is made.
- Avoid generating labels solely from baseline rules.

## 9. Evaluation Metrics

Primary metric:

Macro F1-score

This metric gives equal importance to all three
claim status categories.

Problem-critical metric:

Recall for Approved claims

This metric measures the ability to identify claims
labelled as Approved and helps assess the risk of
overlooking potentially valid claims.

Additional evaluation:

- Accuracy
- Precision
- Confusion matrix
- Class-level performance
- Error analysis
- False Approved recommendations

## 10. Proposed Success Criteria

- Macro F1-score of at least 0.80.
- Recall for Approved claims of at least 0.90.
- All mandatory model package tests must pass.
- Invalid inputs must be handled safely.
- The model must support independent loading.
- All predictions must require human review.

These thresholds are provisional experiment criteria,
not established business acceptance standards.

## 11. Failure Criteria

- The model fails to meet the defined quality thresholds.
- The model produces invalid or unsafe outputs.
- The saved model cannot be loaded independently.
- The model checksum does not match the registry.
- Critical automated tests fail.
- The candidate provides insufficient benefit compared
  with the baseline.

## 12. Operating Constraints

- Synthetic data only.
- Google Colab and Python development environment.
- GitHub for version control and traceability.
- Limited dataset size and representativeness.
- No automatic warranty approval or rejection.
- Final decisions remain with authorised personnel.
- No production deployment in this assignment.

## 13. Model Selection Strategy

The candidate model will be selected or rejected based
on model performance, critical-class results, error
analysis, interpretability, maintainability and risk.

The final readiness recommendation will be GO,
CONDITIONAL GO or NO-GO based on actual experiment
results and automated quality-gate evidence.

## 14. Experiment Status

Status: Planned

Dataset expansion approval: Pending

Model training: Not started

Model evaluation: Not started

Final readiness decision: Pending
