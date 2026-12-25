# Retraining and Rollback Strategy

## Overview

This directory contains the recovery strategy, retraining
decision and rollback decision artifacts for the Bateriku
Warranty Claim Management System.

## Recovery Information

- Strategy ID: REC-001
- Monitoring Reference: MON-001
- Deployment Reference: DEP-001
- Model Approval Reference: MAP-001
- Retraining Reference: RT-001
- Rollback Reference: RB-001
- Selected Model: Decision Tree Classifier
- Model Version: 1.0.0
- Dataset Version: 1.1.0
- Data Contract Version: 1.0.0
- Environment: Academic Simulation
- Data Classification: Synthetic

## Alert Investigation

| Alert ID | Scenario | Proposed Action |
|---|---|---|
| ALT-001 | Performance Degradation | Investigate root cause and consider retraining |
| ALT-002 | Data Quality Issue | Correct dataset and validate data contract |

## Retraining Strategy

Retraining may be considered when model performance
falls below the monitoring thresholds.

The following requirements must be satisfied:

1. Investigate monitoring alerts.
2. Identify the root cause.
3. Correct and validate the dataset.
4. Obtain dataset approval.
5. Train and evaluate a new candidate model.
6. Obtain human approval before model promotion.

Automatic retraining is disabled.

## Rollback Strategy

Rollback may be considered when the current model
experiences significant performance degradation.

A previously approved model must be available and its
artifact integrity and preprocessor compatibility
must be verified before rollback.

Currently, no previous approved model is available.

## Fallback Strategy

If rollback is required but no approved previous
model is available, AI inference should be suspended
and manual warranty verification should be used.

## Recovery Simulation Results

| Item | Status |
|---|---|
| Total Alerts Assessed | 2 |
| Human Approval | Pending |
| Retraining Executed | No |
| Rollback Executed | No |
| Previous Approved Model | Not Available |
| Automatic Retraining | Disabled |
| Automatic Rollback | Disabled |
| Automatic Promotion | Disabled |
| Recovery Simulation | Completed |
| Production Deployment | Not Allowed |

## Recovery Artifacts

- recovery_decision_report.csv
- retraining_decision_report.csv
- rollback_decision_report.csv
- recovery_strategy_record.json

## Governance Controls

- Human review is required.
- Dataset validation and approval are required.
- Automatic retraining is disabled.
- Automatic rollback is disabled.
- Automatic model promotion is disabled.
- Production deployment is not allowed.

## Limitations

- Monitoring metrics are simulated values.
- No real production data was used.
- Actual root causes have not been verified.
- No actual model retraining was performed.
- No actual rollback was performed.
- No previous approved model is available.

This recovery strategy is prepared for academic
simulation purposes only.
