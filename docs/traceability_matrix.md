# Requirements Traceability Matrix

## 1. Project Information

- Project: Bateriku Warranty Claim Management System
- Course: MCI1014 - AI in Software Engineering
- Assignment: Assignment 3 - MLOps
- Traceability Matrix ID: RTM-001
- Selected Model: Decision Tree Classifier
- Model Version: 1.0.0
- Dataset Version: 1.1.0
- Data Contract Version: 1.0.0
- Package ID: PKG-001
- Environment: Academic Simulation
- Data Classification: Synthetic

## 2. Purpose

This traceability matrix establishes the relationship
between project requirements, identified risks,
implemented controls, verification activities and
supporting evidence.

It supports accountability, reproducibility,
auditability and responsible AI governance throughout
the MLOps lifecycle.

## 3. Requirements Traceability Matrix

| ID | Requirement | Risk | Control / Implementation | Supporting Evidence | Status |
|---|---|---|---|---|---|
| REQ-001 | Define experiment objectives | Unclear experiment scope | Document experiment plan | [Experiment Plan](experiment_plan.md) | DOCUMENTED |
| REQ-002 | Control dataset changes | Unauthorized dataset modification | Dataset change request | [Dataset Change Request](dataset_change_request.md) | DOCUMENTED |
| REQ-003 | Require dataset approval | Use of unapproved data | Simulated dataset approval | [Dataset Approval](dataset_approval.md) | DOCUMENTED |
| REQ-004 | Maintain data contract | Invalid or inconsistent data | Versioned data contract | [Contracts](../contracts/) | DOCUMENTED |
| REQ-005 | Maintain dataset versions | Poor reproducibility | Versioned synthetic dataset | [Data](../data/) | DOCUMENTED |
| REQ-006 | Develop baseline model | No reference performance | Decision Tree Classifier | [Baseline Model](../models/baseline/) | ARTIFACT AVAILABLE |
| REQ-007 | Develop candidate model | Uncontrolled model changes | Random Forest Classifier | [Candidate Model](../models/candidate/) | ARTIFACT AVAILABLE |
| REQ-008 | Evaluate model performance | Poor prediction quality | Model evaluation and comparison | [Evaluation](../evaluation/) | EVALUATED |
| REQ-009 | Require model approval | Unauthorized model promotion | Simulated approval MAP-001 | [Model Approval](model_approval.md) | DOCUMENTED |
| REQ-010 | Maintain model registry | Incorrect model version | Versioned model registry | [Model Registry](../registry/) | DOCUMENTED |
| REQ-011 | Package selected model | Missing model dependencies | Verified model package PKG-001 | [Model Packaging](../packaging/) | PASS |
| REQ-012 | Verify model loading | Model loading failure | Clean-process loading verification | [Verification](../verification/) | PASS |
| REQ-013 | Verify input and output | Invalid inference data | Input and output compliance checks | [Compliance Report](../verification/input_output_compliance_report.csv) | PASS |
| REQ-014 | Verify minimum model quality | Unacceptable model performance | Minimum metric thresholds | [Quality Report](../verification/minimum_model_quality_report.csv) | PASS |
| REQ-015 | Handle controlled failures | Invalid or failed predictions | Manual verification fallback | [Failure Verification](../verification/controlled_failure_verification_report.csv) | PASS |
| REQ-016 | Define monitoring controls | Undetected performance degradation | Monitoring documentation | [Monitoring](../monitoring/) | SIMULATED |
| REQ-017 | Define recovery controls | Service disruption | Recovery and rollback documentation | [Recovery](../recovery/) | SIMULATED |
| REQ-018 | Maintain testing evidence | Undetected software defects | Testing artifacts | [Testing](../testing/) | REVIEW REQUIRED |
| REQ-019 | Assess fairness | Unfair claim recommendations | Fairness and critical-class assessment | [Fairness Report](../governance/fairness_critical_class_report.csv) | NOT FULLY VERIFIED |
| REQ-020 | Identify foreseeable harm | Customer and business harm | Risk identification and mitigation | [Harm and Misuse Report](../governance/foreseeable_harm_misuse_report.csv) | MITIGATION DEFINED |
| REQ-021 | Require human oversight | Automation bias | Human final decision authority | [Human Oversight](../governance/human_oversight_authority_report.csv) | CONTROL DEFINED |
| REQ-022 | Document unresolved risks | Premature production release | Production release blockers | [Unresolved Risks](../governance/unresolved_risks_release_conditions.csv) | OPEN |
| REQ-023 | Verify responsible AI controls | Uncontrolled AI decisions | Responsible AI assessment | [Responsible AI Report](../verification/responsible_ai_assessment_report.csv) | PASS |
| REQ-024 | Document model limitations | Misinterpretation of model capability | Model Card | [Model Card](model_card.md) | DOCUMENTED |
| REQ-025 | Assess final model readiness | Release of unverified model | Final verification assessment | [Readiness Decision](../verification/model_readiness_decision.json) | CONDITIONAL GO |
| REQ-026 | Control production release | Unsafe real-world deployment | Final governance decision | [Final Release Decision](../governance/final_release_decision.json) | NO-GO |
| REQ-027 | Simulate controlled model deployment | Unauthorized or unsafe model deployment | Controlled academic deployment simulation DEP-001 | [Deployment Evidence](../deployment/) | SIMULATED |
| REQ-028 | Document AI tool usage | Undisclosed AI assistance | AI use declaration | [AI Use Declaration](ai_use_declaration.md) | DOCUMENTED |

## 4. Traceability Status Definitions

- DOCUMENTED: Supporting documentation is available.
- ARTIFACT AVAILABLE: Model artifact is available.
- PASS: Recorded verification checks passed.
- REVIEW REQUIRED: Further evidence review is required.
- CONTROL DEFINED: Governance control is documented.
- MITIGATION DEFINED: Risk mitigation has been identified.
- NOT FULLY VERIFIED: Further assessment is required.
- OPEN: Unresolved risk remains.
- CONDITIONAL GO: Restricted academic simulation only.
- NO-GO: Production deployment is prohibited.
- EVALUATED: Model performance has been evaluated using synthetic testing data.
- SIMULATED: The activity has been demonstrated in a controlled academic simulation environment without actual production execution.

## 5. Governance and Release Conditions

- Human verification is mandatory.
- AI recommendations are preliminary only.
- Human reviewers retain final decision authority.
- Manual warranty verification is required when
  inference fails.
- Automatic claim approval and rejection are disabled.
- Automatic model retraining, rollback and promotion
  are disabled.
- Real-world reliability has not been verified.
- Fairness assessment is not fully verified.
- Nine active production blockers remain unresolved.
- Formal production approval has not been granted.

## 6. Final Traceability Summary

- Traceability Matrix ID: RTM-001
- Total mapped requirements: 28
- Selected model: Decision Tree Classifier v1.0.0
- Dataset version: 1.1.0
- Data contract version: 1.0.0
- Model package: PKG-001
- Model verification: PASS
- Deployment simulation: DEP-001
- Monitoring simulation: MON-001
- Recovery strategy: REC-001
- Final governance decision: GOV-005
- Active production blockers: 9
- Academic simulation: CONDITIONAL GO
- Production deployment: NO-GO
- Human verification: Required
- Manual fallback: Required
- Data classification: Synthetic

## 7. Conclusion

The traceability matrix connects the MLOps lifecycle
requirements with supporting documentation, model
artifacts, verification evidence and governance controls.

The selected model is conditionally ready for restricted
academic simulation. Production deployment remains
prohibited until unresolved risks and release conditions
have been addressed and formal approval is granted.
