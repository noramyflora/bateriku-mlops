# Model Registry

## Overview

The Model Registry maintains the registered machine learning
models for the Bateriku Warranty Claim Management System.

## Registered Models

| Model | Version | Status |
|---|---|---|
| Decision Tree Classifier | 1.0.0 | Approved for Simulation Only |
| Random Forest Classifier | 1.1.0 | Not Promoted |

## Registry Information

- Registry Version: 1.0.0
- Dataset Version: 1.1.0
- Data Contract Version: 1.0.0
- Data Classification: Synthetic
- Selected Model: Decision Tree Classifier
- Decision Reference: MSD-001
- Approval Reference: MAP-001
- Artifact Integrity: SHA-256
- Artifact Verification: PASS

## Governance Controls

- Human approval is required.
- Automatic model promotion is disabled.
- Production deployment is not permitted.
- Model artifacts must pass integrity verification.
- Model versions are maintained using GitHub.

## Registry Artifact

- model_registry_v1_0.json

## Limitations

The registered models were evaluated using synthetic data.
Real-world performance has not been verified.

The selected model is approved for academic simulation only
and must not be used for actual warranty approval without
further validation and human verification.
