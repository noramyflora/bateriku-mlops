# Model Monitoring

## Overview

This directory contains model monitoring artifacts for the Bateriku Warranty Claim Management System.

## Monitoring Information

- Monitoring ID: MON-001
- Deployment Reference: DEP-001
- Selected Model: Decision Tree Classifier
- Model Version: 1.0.0
- Dataset Version: 1.1.0
- Environment: Academic Simulation
- Data Classification: Synthetic
- Metrics Source: Simulated Values

## Monitoring Thresholds

| Metric | Threshold |
|---|---|
| Minimum Accuracy | 90% |
| Minimum Mean Confidence | 80% |
| Maximum Missing Value Rate | 5% |
| Maximum Accuracy Drop | 5% |

## Monitoring Results

| Scenario | Status |
|---|---|
| Normal Performance | PASS |
| Performance Degradation | ALERT |
| Data Quality Issue | ALERT |

- Total Scenarios: 3
- Passed Scenarios: 1
- Alert Scenarios: 2
- Total Alerts Generated: 2

## Governance Controls

- Human review is required.
- Automatic retraining is disabled.
- Automatic rollback is disabled.
- Automatic model promotion is disabled.
- Production deployment is not allowed.

## Monitoring Artifacts

- monitoring_config.json
- monitoring_report.csv
- monitoring_alert_record.json

## Limitations

Monitoring metrics are simulated for academic purposes.
No real production data was used.
Actual model drift has not been verified.
Human review is required before corrective action.

## Monitoring Status

Monitoring Simulation: Completed

Production Deployment: Not Allowed
