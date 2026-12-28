# Project 7 — Test Plan & Results

## 1. Purpose

This document records the controlled tests performed during the AWS Cloud Logging, Detection & Investigation project. It identifies each test objective, expected result, observed result, and supporting evidence.

The tests focus on validating CloudTrail visibility of successful and denied AWS management API activity.

## 2. Test Environment

- **AWS account:** `875691018505`
- **Region:** `us-east-1`
- **Analyst identity:** `hti-lab-admin`
- **Analyst permission set:** `HTI-P7-Cloud-Security-Analyst`
- **Test role:** `HTI-P7-Test-SecurityActor`
- **Test session:** `P7-CloudTrail-Test`

## 3. Test Cases and Results

| Test ID | Test activity | Expected result | Observed result | Status |
|---|---|---|---|---|
| P7-T01 | Perform IAM `ListRoles` as the analyst identity | Successful API activity recorded in CloudTrail | Successful read-only event recorded | PASS |
| P7-T02 | Attempt AWS Config `DescribeConfigurationRecorders` as the analyst identity | Denied request recorded with authorization details | `AccessDenied`; error stated no identity-based policy allowed the action | PASS |
| P7-T03 | Review the CloudTrail JSON for the denied AWS Config request | Relevant event fields and error details can be examined | Full event JSON formatted and reviewed | PASS |
| P7-T04 | Review the supplied `AWSCloudTrail_FullAccess` policy document | Determine whether the reviewed policy includes the denied AWS Config action | No AWS Config action identified in the supplied policy document | PASS |
| P7-T05 | Assume the test role and call EC2 `DescribeInstances` | Successful read-only API activity recorded under the assumed-role session | CLI request succeeded and corresponding CloudTrail event was recorded | PASS |

## 4. Evidence Mapping

| Test ID | Supporting evidence |
|---|---|
| P7-T01 | P7-E01 — Successful CloudTrail ListRoles |
| P7-T02 | P7-E02 — Denied CloudTrail DescribeConfigurationRecorders |
| P7-T03 | P7-E03 — Formatted CloudTrail JSON investigation |
| P7-T04 | P7-E04 — AWSCloudTrail_FullAccess policy scope |
| P7-T05 | P7-E05 — Successful CloudTrail DescribeInstances |

## 5. Test Assessment

All five documented test activities produced the expected investigation artifacts.

The tests demonstrated that:

- Successful IAM management activity was recorded.
- Denied AWS Config activity was recorded with an explanatory authorization error.
- CloudTrail event details could be examined in a formatted JSON view.
- IAM policy documents could be reviewed alongside authorization errors.
- Successful assumed-role EC2 activity could be correlated with the originating AWS CLI operation.

The PASS status indicates that the documented test objective was achieved. It does not imply that automated detection, alerting, or remediation was tested.

## 6. Limitations

The tests were controlled lab exercises and do not constitute a full production security validation.

The test set did not validate:

- Automated alert generation or notification delivery.
- Real-time threat detection.
- Centralized multi-account log aggregation.
- Long-term log retention and integrity controls.
- Incident containment and recovery procedures.

These capabilities are outside the scope of the completed test set.

## 7. Conclusion

The test results support the project's objective of demonstrating AWS CloudTrail logging and foundational cloud security investigation.

The collected evidence provides a traceable link between each controlled activity, its recorded outcome, and the corresponding investigation artifact.
