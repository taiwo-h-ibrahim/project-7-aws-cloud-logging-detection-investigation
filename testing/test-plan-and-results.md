# Project 7 — Test Plan & Results

## 1. Purpose

This document records the controlled tests performed during the AWS Cloud Logging, Detection & Investigation project and its assumed-role chain correlation extension. It identifies each test objective, expected result, observed result, and supporting evidence.

The tests examine CloudTrail visibility of successful and denied AWS management API activity, and the correlation of assumed-role activity across two target roles and two access methods.

## 2. Test Environment

- **AWS account:** `875691018505`
- **Region:** `us-east-1`
- **Original analyst identity:** `hti-lab-admin`
- **Original analyst permission set:** `HTI-P7-Cloud-Security-Analyst`
- **Extension source permission set:** `HTI-P7-Role-Chain-Analyst`
- **Role A:** `HTI-P7-Test-SecurityActor`
- **Role B:** `HTI-P7-Test-SecurityActor-B`

Both extension target roles were configured to allow `ec2:DescribeInstances` and not to allow `ec2:DescribeVolumes`.

## 3. Original Project 7 Test Cases and Results

| Test ID | Test activity | Expected result | Observed result | Status |
|---|---|---|---|---|
| P7-T01 | Perform IAM `ListRoles` as the analyst identity | Successful API activity recorded in CloudTrail | Successful read-only event recorded | PASS |
| P7-T02 | Attempt AWS Config `DescribeConfigurationRecorders` as the analyst identity | Denied request recorded with authorization details | `AccessDenied`; error stated no identity-based policy allowed the action | PASS |
| P7-T03 | Review the CloudTrail JSON for the denied AWS Config request | Relevant event fields and error details can be examined | Full event JSON formatted and reviewed | PASS |
| P7-T04 | Review the supplied `AWSCloudTrail_FullAccess` policy document | Determine whether the reviewed policy includes the denied AWS Config action | No AWS Config action identified in the supplied policy document | PASS |
| P7-T05 | Assume the test role and call EC2 `DescribeInstances` | Successful read-only API activity recorded under the assumed-role session | CLI request succeeded and corresponding CloudTrail event was recorded | PASS |

## 4. Assumed-Role Chain Correlation Test Cases and Results

The four extension tests were conducted separately to compare console and CLI role-assumption activity for Role A and Role B.

| Test ID | Test activity | Expected result | Observed result | Status |
|---|---|---|---|---|
| P7-T06 | Assume Role A through the AWS Management Console, then call `DescribeInstances` and `DescribeVolumes` | Successful role assumption, successful `DescribeInstances`, denied `DescribeVolumes`; events available for correlation | Role assumption succeeded; `DescribeInstances` succeeded; `DescribeVolumes` was denied. Console downstream access-key ID differed from STS response key | PASS |
| P7-T07 | Assume Role A through AWS CLI / PowerShell, then call `DescribeInstances` and `DescribeVolumes` | Successful role assumption, successful `DescribeInstances`, denied `DescribeVolumes`; events available for correlation | Both API events were recorded; downstream key matched the STS response key | PASS |
| P7-T08 | Assume Role B through the AWS Management Console, then call `DescribeInstances` and `DescribeVolumes` | Successful role assumption, successful `DescribeInstances`, denied `DescribeVolumes`; events available for correlation | Both API events were recorded; downstream keys differed from the STS response key and from each other | PASS |
| P7-T09 | Assume Role B through AWS CLI / PowerShell, then call `DescribeInstances` and `DescribeVolumes` | Successful role assumption, successful `DescribeInstances`, denied `DescribeVolumes`; events available for correlation | Both API events were recorded; downstream key matched the STS response key | PASS |

PASS indicates that the controlled activity and the intended evidence collection were completed. It does not mean that every credential-correlation outcome was identical or that the unresolved console behaviour was explained.

## 5. Evidence Mapping

### 5.1 Original Project 7

| Test ID | Supporting evidence |
|---|---|
| P7-T01 | P7-E01 — Successful CloudTrail ListRoles |
| P7-T02 | P7-E02 — Denied CloudTrail DescribeConfigurationRecorders |
| P7-T03 | P7-E03 — Formatted CloudTrail JSON investigation |
| P7-T04 | P7-E04 — AWSCloudTrail_FullAccess policy scope |
| P7-T05 | P7-E05 — Successful CloudTrail DescribeInstances |

### 5.2 Assumed-role chain correlation extension

| Test ID | Evidence folder | Evidence coverage |
|---|---|---|
| P7-T06 — Role A Console | `evidence/role-chain-correlation/role-a-console-test/` | AssumeRole, successful DescribeInstances, denied DescribeVolumes |
| P7-T07 — Role A CLI | `evidence/role-chain-correlation/role-a-cli-test/` | AssumeRole, access-key event search, successful DescribeInstances, denied DescribeVolumes |
| P7-T08 — Role B Console | `evidence/role-chain-correlation/role-b-console-test/` | AssumeRole, successful DescribeInstances, denied DescribeVolumes |
| P7-T09 — Role B CLI | `evidence/role-chain-correlation/role-b-cli-test/` | AssumeRole, successful DescribeInstances, denied DescribeVolumes |

Each extension test folder separates `AssumeRole` evidence from `API-Events` evidence. Refer to the README files within each folder for the exact screenshot filenames.

## 6. Test Assessment

All nine documented test activities produced the expected investigation artifacts for their stated objectives.

The original tests demonstrated that:

- Successful IAM management activity was recorded.
- Denied AWS Config activity was recorded with an explanatory authorization error.
- CloudTrail event details could be examined in a formatted JSON view.
- IAM policy documents could be reviewed alongside authorization errors.
- Successful assumed-role EC2 activity could be correlated with the originating AWS CLI operation.

The extension tests demonstrated that:

- Both target roles generated the expected successful `DescribeInstances` and denied `DescribeVolumes` outcomes.
- The two examined console `AssumeRole` events contained matching IAM Identity Center identity context.
- Both CLI tests showed an exact match between the STS response access-key ID and downstream API event access-key IDs.
- Both console tests showed differences between the STS response key and downstream API key IDs.
- The Role B Console downstream API events also used different key IDs from each other.
- Console key differences remain unexplained; AWS Support clarification is pending.

The detailed identity and credential analysis is documented in [Role-Chain Correlation Investigation](../investigation/role-chain-correlation.md).

## 7. Limitations

The tests were controlled lab exercises and do not constitute a full production security validation.

The test set did not validate:

- Automated alert generation or notification delivery.
- Real-time threat detection.
- Centralized multi-account log aggregation.
- Long-term log retention and integrity controls.
- Incident containment and recovery procedures.
- CloudTrail Lake or Athena queries for time-based role-session correlation.

The matching IAM Identity Center fields support correlation to the same Identity Center user identity in the examined console role-assumption events; they do not independently prove the human operator. The available evidence does not establish the same `onBehalfOf.userId` value for the CLI tests.

The reason for the console access-key differences has not been established. No explanation should be treated as confirmed until supported by the AWS Support response or further validated evidence.

## 8. Conclusion

The test results support the project's objective of demonstrating AWS CloudTrail logging and foundational cloud security investigation, and extend that work to assumed-role chain correlation.

The collected evidence provides a traceable link between each controlled activity, its recorded outcome, and the corresponding investigation artifact. The four extension tests also provide a basis for comparing identity and credential context across console and CLI role assumptions without overstating what the available fields establish.
