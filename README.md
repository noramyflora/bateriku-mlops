# AI-Assisted Battery Warranty Verification and Claim Management System for Bateriku.com

## 1. Project Information

| Item | Description |
|---|---|
| Course | MCI1014 - AI in Software Engineering |
| Assignment | Assignment 3 - MLOps Engineering |
| Project | Bateriku Warranty Claim Management System |
| Development Platform | Google Colab |
| Version Control | GitHub |
| Programming Language | Python |
| Machine Learning Library | Scikit-learn |
| Data Classification | Synthetic |
| Environment | Academic Simulation |

## 2. Project Overview

This project demonstrates the application of Machine
Learning Operations (MLOps) in an AI-assisted battery
warranty verification and claim management system
for Bateriku.com.

The system provides preliminary warranty claim
recommendations based on battery brand, warranty
duration, battery age and inspection status.

The AI model supports human decision-making rather
than replacing human reviewers. Final warranty claim
decisions remain under human authority.

## 3. Project Objectives

- Establish a controlled MLOps lifecycle.
- Implement dataset versioning and data contracts.
- Develop and compare baseline and candidate models.
- Maintain model approval and registration records.
- Package and verify the selected model.
- Define deployment, monitoring and recovery controls.
- Assess responsible AI, fairness and foreseeable harm.
- Establish human oversight and release conditions.
- Maintain traceability and supporting evidence.

## 4. MLOps Lifecycle

```mermaid
flowchart TD
    A["Experiment Plan"] --> B["Data Validation"]
    B --> C["Dataset Versioning"]
    C --> D["Baseline Training"]
    D --> E["Candidate Training"]
    E --> F["Model Evaluation"]
    F --> G["Model Registry"]
    G --> H["Deployment Simulation"]
    H --> I["Monitoring and Recovery"]
    I --> J["Model Packaging"]
    J --> K["Model Verification"]
    K --> L["AI Governance"]
    L --> M{"Release Decision"}
    M --> N["Academic: Conditional GO"]
    M --> O["Production: NO-GO"]

    classDef data fill:#DBEAFE,stroke:#2563EB,color:#111827
    classDef model fill:#EDE9FE,stroke:#7C3AED,color:#111827
    classDef operation fill:#FEF3C7,stroke:#D97706,color:#111827
    classDef verify fill:#CCFBF1,stroke:#0D9488,color:#111827

    class A,B,C data
    class D,E,F,G model
    class H,I operation
    class J,K,L verify

    style N fill:#DCFCE7,stroke:#16A34A,color:#166534
    style O fill:#FEE2E2,stroke:#DC2626,color:#991B1B
```

## 5. Repository Structure

| Directory | Description |
|---|---|
| [contracts](contracts/) | Data and inference contracts |
| [data](data/) | Dataset and versioning artifacts |
| [deployment](deployment/) | Deployment documentation and controls |
| [docs](docs/) | Project documentation and approval records |
| [evaluation](evaluation/) | Model evaluation and comparison |
| [governance](governance/) | Responsible AI and release governance |
| [models](models/) | Baseline and candidate model artifacts |
| [monitoring](monitoring/) | Model monitoring controls |
| [notebooks](notebooks/) | Google Colab implementation and execution evidence |
| [packaging](packaging/) | Verified model package |
| [recovery](recovery/) | Recovery and rollback controls |
| [registry](registry/) | Model registry and version records |
| [testing](testing/) | Software and model testing evidence |
| [verification](verification/) | Model verification and readiness evidence |

## 6. Dataset and Model Information

| Item | Version or Description |
|---|---|
| Dataset Version | 1.1.0 |
| Data Contract Version | 1.0.0 |
| Baseline Model | Decision Tree Classifier |
| Baseline Model Version | 1.0.0 |
| Candidate Model | Random Forest Classifier |
| Candidate Model Version | 1.1.0 |
| Selected Model | Decision Tree Classifier |
| Selected Model Version | 1.0.0 |
| Model Registry Version | 1.0.0 |
| Model Package ID | PKG-001 |
| Model Package Version | 1.0.0 |
| Inference Contract ID | INF-001 |
| Model Approval Reference | MAP-001 |
| Random Seed | 42 |

## 7. Model Input and Output

### Input Features

| Feature | Description |
|---|---|
| battery_brand | Brand of the battery |
| warranty_months | Warranty duration in months |
| battery_age_months | Battery age in months |
| inspection_status | Warranty inspection status |

### Model Output

The model provides a preliminary claim status:

- Approved
- Rejected
- Pending

The prediction confidence is also provided to support
human review. Prediction confidence must not be
interpreted as guaranteed correctness.

## 8. Selected Model Performance

The selected Decision Tree Classifier was evaluated
using 60 synthetic testing records.

| Metric | Minimum Threshold | Actual Result | Status |
|---|---:|---:|---|
| Accuracy | 0.80 | 1.00 | PASS |
| Weighted F1-score | 0.80 | 1.00 | PASS |
| Macro F1-score | 0.80 | 1.00 | PASS |
| Rejected Claim Recall | 0.80 | 1.00 | PASS |

These results represent performance on synthetic
testing data only. They do not establish real-world
accuracy, fairness or operational reliability.

## 9. Model Packaging

The selected model is packaged with its preprocessing
components, dependencies, inference contract and
supporting manifests.

- Package ID: PKG-001
- Package Version: 1.0.0
- Archived Files: 8
- Artifact Integrity: SHA-256
- Package Verification: PASS

[Download Model Package](packaging/model_package_v1_0.zip)

[Model Packaging Documentation](packaging/README.md)

## 10. Model Verification

| Verification ID | Verification Area | Result |
|---|---|---|
| VER-001 | Clean-Process Model Loading | PASS |
| VER-002 | Input and Output Contract Compliance | PASS |
| VER-003 | Minimum Model Quality Verification | PASS |
| VER-004 | Controlled Failure Verification | PASS |
| VER-005 | Responsible AI and Human Oversight | PASS |

Total Verification Areas: 5

Passed Areas: 5

Failed Areas: 0

Overall Verification Status: PASS

[Model Verification Evidence](verification/)

[Final Verification Report](verification/final_model_verification_report.csv)

[Model Readiness Decision](verification/model_readiness_decision.json)

## 11. Responsible AI and Human Oversight

The following governance controls are defined:

- Human verification is mandatory.
- AI recommendations are preliminary only.
- Human reviewers retain final decision authority.
- Human reviewers can override AI recommendations.
- Manual warranty verification is required when
  inference fails.
- Automatic claim approval is disabled.
- Automatic claim rejection is disabled.
- Automatic model retraining is disabled.
- Automatic model rollback is disabled.
- Automatic model promotion is disabled.
- Production deployment is prohibited.

## 12. Risks and Limitations

The current model has the following limitations:

- Synthetic dataset only.
- Real-world reliability has not been verified.
- Demographic fairness has not been verified.
- Battery brand fairness has not been verified.
- Prediction confidence calibration requires further
  assessment.
- Production environment compatibility requires
  independent verification.
- Operational governance effectiveness has not been
  verified.
- Customer data privacy and security require further
  assessment.
- Formal production release approval has not been
  granted.

Nine active production blockers remain unresolved.

[Fairness Assessment](governance/fairness_critical_class_report.csv)

[Foreseeable Harm and Misuse](governance/foreseeable_harm_misuse_report.csv)

[Human Oversight and Authority](governance/human_oversight_authority_report.csv)

[Unresolved Risks and Release Conditions](governance/unresolved_risks_release_conditions.csv)

## 13. Final Governance and Release Decision

| Assessment Area | Final Status |
|---|---|
| Model Verification | PASS |
| Fairness Assessment | NOT FULLY VERIFIED |
| Real-World Reliability | NOT VERIFIED |
| Human Oversight | REQUIRED |
| Manual Fallback | REQUIRED |
| Active Production Blockers | 9 |
| Formal Production Approval | NOT GRANTED |
| Academic Simulation | CONDITIONAL GO |
| Production Deployment | NO-GO |

The selected model is conditionally ready for
restricted academic simulation, subject to human
review.

Production deployment remains prohibited until all
required release conditions have been addressed and
formal approval has been granted.

[Final Governance Report](governance/final_governance_decision_report.csv)

[Final Release Decision](governance/final_release_decision.json)

## 14. Important Documentation

| Document | Reference |
|---|---|
| Experiment Plan | [View Document](docs/experiment_plan.md) |
| Dataset Change Request | [View Document](docs/dataset_change_request.md) |
| Dataset Approval | [View Document](docs/dataset_approval.md) |
| Model Approval | [View Document](docs/model_approval.md) |
| Model Registry | [View Registry](registry/) |
| Model Card | [View Model Card](docs/model_card.md) |
| Requirements Traceability Matrix | [View RTM](docs/traceability_matrix.md) |
| Model Package | [View Package](packaging/) |
| Verification Evidence | [View Evidence](verification/) |
| Governance Evidence | [View Evidence](governance/) |
| Google Colab Notebook | [View Notebook](notebooks/MCI1014_Assignment3_MLOps.ipynb) |

## 15. Reproducibility

The project was developed using Google Colab and
Python. Model artifacts, preprocessing components,
version information and verification evidence are
maintained in this repository.

The selected model package contains the required
artifacts and dependency information for model
loading and academic verification.

The original Google Colab notebook should be retained
as supporting execution evidence.
### Google Colab Implementation

The original implementation notebook is maintained in the repository as supporting evidence for the MLOps lifecycle.

- [View Google Colab Notebook](notebooks/MCI1014_Assignment3_MLOps.ipynb)
- [Notebook Documentation](notebooks/README.md)

The notebook contains Python implementation, model training, evaluation, testing, verification and governance assessment outputs.

All activities were conducted using synthetic data in an academic simulation environment.

## 16. Academic Disclaimer

This project is developed for academic purposes
using synthetic data.

The system is not an operational Bateriku.com
production system. All approval records and
deployment activities are academic simulations.

The AI model must not be used to make automatic
customer warranty claim decisions.

## 17. Conclusion

This project demonstrates a controlled MLOps
lifecycle covering data governance, model development,
evaluation, versioning, packaging, verification,
monitoring, recovery and responsible AI governance.

The selected Decision Tree Classifier is conditionally
ready for academic simulation. Human oversight remains
mandatory, and production deployment is prohibited.
