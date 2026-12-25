# Dataset Change Request

## 1. Change Request Information

- Change Request ID: DCR-001
- Project: AI-Assisted Battery Warranty Verification and Claim Management System
- Course: MCI1014 - AI in Software Engineering
- Request Date: 25 December 2026
- Change Type: Dataset Expansion
- Approval Status: Pending Approval

## 2. Reason for Change

The original dataset from Assignment 2 contains only six
synthetic warranty claim records. This dataset is sufficient
for basic data validation but is limited for machine learning
training and evaluation.

Therefore, the dataset is expanded to 300 synthetic records
to support model training, testing and performance evaluation.

## 3. Proposed Changes

| Item | Original Dataset | Expanded Dataset |
|---|---|---|
| Dataset Version | 1.0.0 | 1.1.0 |
| Total Records | 6 | 300 |
| Total Columns | 6 | 6 |
| New Synthetic Records | 0 | 294 |
| Data Classification | Synthetic | Synthetic |
| Data Contract Version | 1.0.0 | 1.0.0 |

The original six records are preserved without modification.
The existing data contract remains unchanged.

A fixed random seed of 42 is used to support reproducibility.

## 4. Dataset Distribution

| Claim Status | Records | Percentage |
|---|---:|---:|
| Approved | 106 | 35.33% |
| Rejected | 134 | 44.67% |
| Pending | 60 | 20.00% |
| Total | 300 | 100% |

## 5. Validation and Integrity Results

| Validation Activity | Result |
|---|---|
| Original Dataset Validation | PASS |
| Original Data Integrity Verification | PASS |
| Original Data Contract Integrity | PASS |
| Data Validation Test Cases | 8/8 PASS |
| Expanded Dataset Validation | PASS |
| Original Records Preservation | PASS |
| Expanded Dataset SHA-256 Generation | PASS |
| Dataset Manifest Generation | PASS |

Total validation errors: 0

## 6. Risk Assessment

| Risk | Mitigation |
|---|---|
| Modification of original records | Preserve the original dataset in a separate directory |
| Invalid synthetic records | Validate all records against the existing data contract |
| Duplicate claim IDs | Perform uniqueness validation |
| Lack of reproducibility | Use a fixed random seed and dataset versioning |
| Unauthorised dataset changes | Record changes through the approval process |
| Synthetic data bias | Document generation rules and dataset limitations |

## 7. Data Governance

- The original dataset must remain unchanged.
- All dataset changes must be documented and versioned.
- SHA-256 checksums are used to support integrity verification.
- Dataset manifests are maintained for traceability.
- No real customer or personal data is used.
- Dataset expansion must receive approval before formal use.

## 8. Supporting Artifacts

- Original dataset: `data/original/sample_input.csv`
- Original manifest: `data/original/dataset_manifest.json`
- Expanded dataset: `data/expanded/warranty_claims_v1_1.csv`
- Expanded manifest: `data/expanded/dataset_manifest_v1_1.json`
- Data contract: `contracts/warranty_claims_v1.json`

## 9. Approval Record

| Item | Details |
|---|---|
| Change Request ID | DCR-001 |
| Requested Version | 1.1.0 |
| Technical Validation | PASS |
| Approval Status | Pending Approval |
| Approved By | To be confirmed |
| Approval Date | To be confirmed |
| Approval Remarks | Awaiting approval |

## 10. Limitations

The expanded dataset contains synthetic records only.
Model performance may reflect the rules used to generate
the synthetic data rather than actual warranty claim patterns.

Therefore, the results are intended for academic experimentation
and do not represent validated real-world performance.

## 11. Conclusion

The expanded dataset has successfully passed technical
validation using the original data contract. The original
dataset is preserved, and the changes are documented
through dataset versioning, manifests and SHA-256 checksums.

The expanded dataset remains pending formal approval.
