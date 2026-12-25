
# Failure Case Analysis

## 1. Assessment Information

- Project: Bateriku Warranty Claim Management System
- Course: MCI1014
- Assignment: Assignment 3 - MLOps Engineering
- Testing Reference: TEST-001
- Selected Model: Decision Tree Classifier
- Model Version: 1.0.0
- Dataset Version: 1.1.0
- Data Contract Version: 1.0.0
- Environment: Academic Simulation
- Data Classification: Synthetic

## 2. Purpose

This analysis examines three controlled data failure cases
to evaluate the effectiveness of data validation and
identify potential risks in the MLOps workflow.

## 3. Failure Case 1 - Missing Required Field

- Failure ID: ERR-001
- Test Reference: TC-002
- Failure Category: Data Contract Validation
- Scenario: The required claim_id column is missing.
- Expected Result: Rejected
- Actual Result: Rejected
- Test Status: PASS

### Root Cause

The input dataset does not contain the required claim_id
column specified in the data contract.

### Potential Impact

Missing claim identifiers may affect warranty claim
traceability and record management.

### Existing Control

The data validation process detects the missing column
and rejects the invalid dataset.

### Recommended Corrective Action

Restore the required claim_id column and validate the
dataset before further processing.

## 4. Failure Case 2 - Invalid Data Type

- Failure ID: ERR-002
- Test Reference: TC-003
- Failure Category: Data Contract Validation
- Scenario: warranty_months contains an invalid data type.
- Expected Result: Rejected
- Actual Result: Rejected
- Test Status: PASS

### Root Cause

The warranty_months field contains a value that does
not comply with the required integer data type.

### Potential Impact

Invalid warranty duration values may affect warranty
eligibility assessment and model processing.

### Existing Control

The data contract validation detects the invalid
integer type and rejects the dataset.

### Recommended Corrective Action

Correct the invalid value according to the data
contract and repeat the validation process.

## 5. Failure Case 3 - Duplicate Record

- Failure ID: ERR-003
- Test Reference: TC-004
- Failure Category: Data Contract Validation
- Scenario: Duplicate claim_id values are detected.
- Expected Result: Rejected
- Actual Result: Rejected
- Test Status: PASS

### Root Cause

Multiple records contain the same claim identifier,
violating the uniqueness requirement.

### Potential Impact

Duplicate records may affect data quality, claim
traceability and model evaluation reliability.

### Existing Control

The validation process detects duplicate claim_id
values and rejects the dataset.

### Recommended Corrective Action

Review duplicate records, resolve conflicting
information and validate the corrected dataset.

## 6. Failure Case Summary

| Failure ID | Test ID | Failure Scenario | Actual Result | Status |
|---|---|---|---|---|
| ERR-001 | TC-002 | Missing Required Field | Rejected | PASS |
| ERR-002 | TC-003 | Invalid Data Type | Rejected | PASS |
| ERR-003 | TC-004 | Duplicate Record | Rejected | PASS |

## 7. Lessons Learned

- Data quality is important for reliable AI systems.
- Data contracts help prevent invalid data processing.
- Automated validation supports early failure detection.
- Invalid records require correction before processing.
- Human oversight remains necessary for warranty decisions.

## 8. Limitations

These failure cases were evaluated using synthetic data
in an academic simulation environment.

The results demonstrate data validation behaviour but
do not establish real-world model reliability or
prediction accuracy under unexpected conditions.

These cases are controlled data failures, not model
misclassification cases.

## 9. Supporting Evidence

- [Automated Testing Report](automated_testing_report.csv)
- [Automated Testing Summary](automated_testing_summary.csv)
- [Automated Testing Record](automated_testing_record.json)

## 10. Conclusion

All three controlled data failure cases were successfully
detected and rejected during automated testing.

The results demonstrate the importance of data contract
validation in maintaining data quality and supporting
a controlled MLOps lifecycle.

Further real-world validation is required before
production deployment can be considered.
