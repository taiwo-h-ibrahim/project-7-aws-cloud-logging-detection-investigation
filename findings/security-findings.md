# Project 7 — Security Findings & Recommendations

## 1. Executive Summary

This project examined AWS API activity recorded by CloudTrail in the Project 7 Cloud Security Lab account. The investigation covered successful IAM and EC2 operations, a denied AWS Config request, and a review of the permissions in a supplied IAM policy document.

The evidence demonstrates that CloudTrail recorded both successful and denied management activity and provided useful context for investigating the identities, actions, and outcomes involved.

The most significant finding was an authorization failure for `config:DescribeConfigurationRecorders`. CloudTrail explicitly reported that no identity-based policy allowed the requested action.

The investigation also demonstrated successful read-only EC2 activity through an assumed IAM role, providing a separate example of role-based cloud activity recorded in CloudTrail.

## 2. Scope and Evidence

The investigation was conducted in:

- **AWS account:** `875691018505`
- **Region:** `us-east-1`
- **Analyst identity:** `hti-lab-admin`
- **Analyst permission set:** `HTI-P7-Cloud-Security-Analyst`
- **Test role:** `HTI-P7-Test-SecurityActor`

The findings are based on the following evidence:

| Evidence | Activity | Result |
|---|---|---|
| P7-E01 | IAM `ListRoles` | Successful |
| P7-E02 | AWS Config `DescribeConfigurationRecorders` | Access denied |
| P7-E03 | Formatted CloudTrail JSON for E02 | Supporting event detail |
| P7-E04 | `AWSCloudTrail_FullAccess` policy scope review | No AWS Config action identified in the reviewed policy |
| P7-E05 | EC2 `DescribeInstances` | Successful |

## 3. Security Findings

### Finding 1 — Successful IAM read activity was recorded

**Evidence:** P7-E01

CloudTrail recorded a successful IAM `ListRoles` management event performed by the analyst identity.

The event was classified as read-only and contained no error code.

**Security significance:**

CloudTrail provides a record of permitted management activity, allowing an investigator to establish which API operations were performed and the identity associated with them.

**Recommendation:**

Continue reviewing IAM management activity and correlate sensitive API operations with the identities and roles expected to perform them.

### Finding 2 — AWS Config access was denied because an identity-based Allow was absent

**Evidence:** P7-E02 and P7-E03

The analyst identity attempted to call:

`config:DescribeConfigurationRecorders`

CloudTrail recorded an `AccessDenied` result. The accompanying error message explicitly stated that no identity-based policy allowed the requested action.

**Security significance:**

The event demonstrates how CloudTrail can support investigation of authorization failures. It also identifies a permissions gap affecting the attempted operation.

The evidence supports an identity-based policy issue. It does not establish that an SCP caused the denial.

**Recommendation:**

Review the permissions required by the analyst role. If AWS Config read access is operationally necessary, grant only the specific required actions through an appropriately scoped policy. Validate the resulting permissions with a controlled test.

### Finding 3 — The reviewed policy document did not include the denied AWS Config action

**Evidence:** P7-E04

The supplied `AWSCloudTrail_FullAccess` policy document was reviewed to determine whether it included the AWS Config permission denied in E02.

The reviewed document contained CloudTrail and selected supporting-service permissions, but no AWS Config action that would satisfy the request.

**Security significance:**

The policy review is consistent with the E02 authorization failure. It illustrates the value of comparing CloudTrail error details with the relevant IAM policy document.

However, this review does not establish the complete effective permissions of the analyst identity or exclude other attached policies and policy controls.

**Recommendation:**

Review all relevant policies and applicable permission controls when investigating authorization failures. Avoid drawing conclusions about effective permissions from a single policy document.

### Finding 4 — Assumed-role EC2 activity was successfully recorded

**Evidence:** P7-E05

The `HTI-P7-Test-SecurityActor` role was used with the session name `P7-CloudTrail-Test` to perform an EC2 `DescribeInstances` request.

The AWS CLI request succeeded and returned the test instance:

- **Instance:** `P7-CloudTrail-Test-EC2`
- **Instance ID:** `i-0b24e898c6f5dff3`
- **State:** `stopped`

CloudTrail recorded the corresponding successful, read-only management event.

**Security significance:**

The investigation demonstrates that CloudTrail records successful API activity performed through an assumed role. The event provides identity and session context that can be correlated with the originating CLI activity.

**Recommendation:**

Monitor role-assumption activity and sensitive API operations performed through assumed roles. Where appropriate, correlate role sessions with approved users, workloads, and operational activity.

## 4. Overall Assessment

The investigation established the following:

1. CloudTrail recorded successful IAM and EC2 management activity.
2. CloudTrail recorded a denied AWS Config management request.
3. The E02 error message identified the absence of an identity-based Allow for the requested action.
4. Reviewing the supplied IAM policy document provided additional context for the authorization failure.
5. Successful assumed-role activity could be correlated with the corresponding AWS CLI operation.
6. The collected event details supported investigation of identity, API action, account, region, and outcome.

These results demonstrate a practical workflow for reviewing AWS management activity and investigating authorization outcomes using CloudTrail.

## 5. Recommendations for Further Security Improvement

The following are recommendations for a production AWS environment. They are not represented as configurations already implemented in this lab.

| Area | Recommendation | Security benefit |
|---|---|---|
| IAM permissions | Apply least-privilege access and review unnecessary permissions | Reduces excessive access |
| CloudTrail monitoring | Maintain appropriate account and regional logging coverage | Improves activity visibility |
| Event monitoring | Establish alerts for selected sensitive API operations and repeated access denials | Reduces reliance on manual review |
| Role activity | Monitor role assumptions and investigate unexpected sessions | Improves identity accountability |
| Log retention | Store and protect CloudTrail logs in an appropriately secured destination | Supports investigation and audit requirements |
| Incident response | Document escalation and response procedures for suspicious activity | Improves response consistency |

## 6. Investigation Limitations

The conclusions in this report are limited to the controlled activities and evidence collected during the project.

The investigation does not establish:

- Complete effective permissions for every identity in the account.
- That an SCP caused the AWS Config denial.
- Automated alerting or real-time detection of the recorded events.
- Centralized multi-account log aggregation or long-term log retention.
- A full incident-response exercise involving containment and recovery.

These areas can be explored in future work but are outside the demonstrated scope of this investigation.

## 7. Conclusion

Project 7 demonstrates how AWS CloudTrail can support cloud security investigation by recording successful and denied API activity and providing identity, request, and outcome details.

By correlating CloudTrail events with AWS CLI activity and reviewing relevant IAM policy documents, the investigation established a repeatable approach to examining cloud activity and documenting security findings.

The project provides practical evidence of foundational AWS cloud logging, access-control investigation, and security analysis.
