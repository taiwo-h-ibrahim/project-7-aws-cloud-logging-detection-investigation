# Project 7 — Security Findings & Recommendations

## 1. Executive Summary

Project 7 examined AWS API activity recorded by CloudTrail in the Project 7 Cloud Security Lab account. The original investigation covered successful IAM and EC2 operations, a denied AWS Config request, and a review of the permissions in a supplied IAM policy document.

The subsequent assumed-role chain correlation extension examined four controlled tests involving two target roles and both console and CLI access methods. It compared STS role-assumption events with downstream API events, examined IAM Identity Center identity context in the console role-assumption records, and compared STS response access-key IDs with downstream CloudTrail event key IDs.

The findings demonstrate that CloudTrail recorded successful and denied management activity and provided useful identity, request, and outcome context. The extension also showed that access-key correlation results differed between the CLI and console tests. The reason for the console differences remains unresolved and has been submitted to AWS Support for clarification.

## 2. Scope and Evidence

The investigation was conducted in:

- **AWS account:** `875691018505`
- **Region:** `us-east-1`
- **Original analyst identity:** `hti-lab-admin`
- **Original analyst permission set:** `HTI-P7-Cloud-Security-Analyst`
- **Extension source permission set:** `HTI-P7-Role-Chain-Analyst`
- **Role A:** `HTI-P7-Test-SecurityActor`
- **Role B:** `HTI-P7-Test-SecurityActor-B`

### 2.1 Original Project 7 evidence

| Evidence | Activity | Result |
|---|---|---|
| P7-E01 | IAM `ListRoles` | Successful |
| P7-E02 | AWS Config `DescribeConfigurationRecorders` | Access denied |
| P7-E03 | Formatted CloudTrail JSON for E02 | Supporting event detail |
| P7-E04 | `AWSCloudTrail_FullAccess` policy scope review | No AWS Config action identified in the reviewed policy |
| P7-E05 | EC2 `DescribeInstances` | Successful |

### 2.2 Assumed-role chain extension evidence

The extension contains four controlled tests:

| Test | Date | Target role | Access method |
|---|---|---|---|
| Role A Console | 29 December 2026 | `HTI-P7-Test-SecurityActor` | AWS Management Console |
| Role A CLI | 31 December 2026 | `HTI-P7-Test-SecurityActor` | AWS CLI / PowerShell |
| Role B Console | 1 January 2027 | `HTI-P7-Test-SecurityActor-B` | AWS Management Console |
| Role B CLI | 1 January 2027 | `HTI-P7-Test-SecurityActor-B` | AWS CLI / PowerShell |

Evidence is stored under `evidence/role-chain-correlation/`, with separate `AssumeRole` and `API-Events` folders for each test. The detailed event analysis and access-key register are in [Role-Chain Correlation Investigation](../investigation/role-chain-correlation.md).

## 3. Original Project 7 Security Findings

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

## 4. Assumed-Role Chain Correlation Findings

### Finding 5 — Both target roles generated the expected permitted and denied API outcomes

**Evidence:** Role A Console, Role A CLI, Role B Console, and Role B CLI evidence under `evidence/role-chain-correlation/`.

Both target roles were configured to allow `ec2:DescribeInstances` and not to allow `ec2:DescribeVolumes`. Across all four controlled tests, CloudTrail recorded successful `DescribeInstances` activity and denied `DescribeVolumes` activity.

**Security significance:**

The controlled results provide a consistent basis for comparing the identity and credential context of downstream API events across two roles and two access methods.

**Recommendation:**

When investigating access denials, examine the preceding role-assumption event and related successful activity as well as the denied request. Do not treat an isolated denial as a complete account of the access context.

### Finding 6 — The two examined console role assumptions were associated with the same IAM Identity Center user identity

**Evidence:** Role A Console Test `AssumeRole` event (29 December 2026) and Role B Console Test `AssumeRole` event (1 January 2027).

Both examined console role-assumption events contained the same IAM Identity Center `onBehalfOf.userId`:

`a4985f48-e0e1-708b-f2ae-532cf61a3397`

The Identity Store ARN and IAM Identity Center instance ARN also matched.

**Security significance:**

The matching fields support correlation of these two console role assumptions to the same IAM Identity Center user identity. This provides stronger identity context than comparing role session names alone.

The match does not independently prove which human was operating the console at the time. The available evidence summarized in this investigation does not establish the same `onBehalfOf.userId` value for the CLI tests.

**Recommendation:**

Where available, preserve and compare stable identity context fields in CloudTrail. Clearly state which events contain matching fields and avoid extending the conclusion to events where those fields are absent or unverified.

### Finding 7 — CLI access-key correlation matched the STS response key to downstream API events

**Evidence:** Role A CLI Test (31 December 2026) and Role B CLI Test (1 January 2027).

For Role A CLI:
- STS response key: `ASIA4XY2AREEZEO6PJSM`
- Downstream API key for `DescribeInstances` and `DescribeVolumes`: `ASIA4XY2AREEZEO6PJSM`

For Role B CLI:
- STS response key: `ASIA4XY2AREE2DIXQIMB`
- Downstream API key for `DescribeInstances` and `DescribeVolumes`: `ASIA4XY2AREE2DIXQIMB`

**Security significance:**

In both CLI tests, the downstream API events used the same access-key ID returned by the corresponding STS `AssumeRole` operation. This provides a direct credential-level correlation within each controlled CLI test.

**Recommendation:**

For CLI-based role investigations, record the STS response key securely and compare it with downstream CloudTrail event key IDs. Treat the key as sensitive evidence and redact it from public screenshots where appropriate.

### Finding 8 — Console downstream access-key IDs differed from the STS response keys

**Evidence:** Role A Console Test (29 December 2026) and Role B Console Test (1 January 2027).

The observed values were:

| Test | STS response key | Downstream API key(s) |
|---|---|---|
| Role A Console | `ASIA4XY2AREEUIWOCCTT` | `ASIA4XY2AREEQTGF52CX` |
| Role B Console | `ASIA4XY2AREEVDW3VTZO` | `ASIA4XY2AREEQ6ZGUSCH` for DescribeInstances; `ASIA4XY2AREE77PFPID3` for DescribeVolumes |

For Role B Console, the two downstream API events also used different access-key IDs from each other. The relevant downstream console event context included `sessionCredentialFromConsole: true`.

**Security significance:**

The console tests did not produce the same direct access-key correlation observed in the CLI tests. This is a material investigation observation because a simple access-key equality check did not connect the STS response key to the downstream console API event keys.

The investigation does not establish why these differences occurred. It does not infer credential rotation, console credential brokering, or another AWS mechanism from the observed fields alone.

**Recommendation:**

When investigating console role-switch activity, do not rely exclusively on equality between the STS response key and downstream API event key. Correlate additional available fields, including role ARN, session context, event time, user identity context, and API activity. Keep unexplained key differences open for further investigation and authoritative clarification.

AWS Support clarification has been requested regarding the observed console behaviour. The response remains pending and no explanation is treated as confirmed.

## 5. Consolidated Access-Key Correlation Register

The following table records the exact access-key IDs observed in the STS responses and downstream CloudTrail events. These identifiers are included for controlled lab correlation and should be redacted in public screenshots or other broadly distributed evidence where appropriate.

| Test | STS response key | Downstream API key(s) | Result |
|---|---|---|---|
| Role A Console | `ASIA4XY2AREEUIWOCCTT` | `ASIA4XY2AREEQTGF52CX` — DescribeInstances, DescribeVolumes, DescribeInstanceStatus | Different |
| Role A CLI | `ASIA4XY2AREEZEO6PJSM` | `ASIA4XY2AREEZEO6PJSM` — DescribeInstances, DescribeVolumes | Match |
| Role B Console | `ASIA4XY2AREEVDW3VTZO` | `ASIA4XY2AREEQ6ZGUSCH` — DescribeInstances; `ASIA4XY2AREE77PFPID3` — DescribeVolumes | Different |
| Role B CLI | `ASIA4XY2AREE2DIXQIMB` | `ASIA4XY2AREE2DIXQIMB` — DescribeInstances, DescribeVolumes | Match |

## 6. Overall Assessment

The combined investigation established the following:

1. CloudTrail recorded successful IAM and EC2 management activity.
2. CloudTrail recorded a denied AWS Config management request, and the E02 error message identified the absence of an identity-based Allow for the requested action.
3. Reviewing the supplied IAM policy document provided additional context for the original authorization failure.
4. The four extension tests produced the expected successful `DescribeInstances` and denied `DescribeVolumes` outcomes under the two controlled target roles.
5. The Role A Console and Role B Console `AssumeRole` events contained matching IAM Identity Center identity fields, supporting correlation to the same Identity Center user identity.
6. Both CLI tests showed exact matches between the STS response key and downstream API event keys.
7. Both console tests showed differences between the STS response key and downstream API event keys; the reason remains unresolved.
8. A denied event alone does not establish the complete access picture. The surrounding role-assumption and successful/denied API activity provides additional context.

These results demonstrate a practical workflow for reviewing AWS management activity and investigating identity and access context across assumed-role sessions.

## 7. Recommendations for Further Security Improvement

The following are recommendations for a production AWS environment. They are not represented as configurations already implemented in this lab.

| Area | Recommendation | Security benefit |
|---|---|---|
| IAM permissions | Apply least-privilege access and review unnecessary permissions | Reduces excessive access |
| CloudTrail monitoring | Maintain appropriate account and regional logging coverage | Improves activity visibility |
| Event monitoring | Establish alerts for selected sensitive API operations and repeated access denials | Reduces reliance on manual review |
| Role activity | Monitor role assumptions and investigate unexpected sessions | Improves identity accountability |
| Identity correlation | Preserve relevant source identity and session context across role assumptions | Supports more defensible identity investigations |
| Credential correlation | Compare STS and downstream event key IDs while investigating mismatches with other event fields | Improves session analysis |
| Log retention | Store and protect CloudTrail logs in an appropriately secured destination | Supports investigation and audit requirements |
| Investigation analytics | Evaluate CloudTrail Lake or Athena for repeatable time-based correlation across role sessions | Supports scalable event analysis |
| Incident response | Document escalation and response procedures for suspicious activity | Improves response consistency |

## 8. Investigation Limitations

The conclusions in this report are limited to the controlled activities and evidence collected during the project.

The investigation does not establish:

- Complete effective permissions for every identity in the account.
- That an SCP caused the original AWS Config denial.
- The human operator at the keyboard based solely on IAM Identity Center identity fields.
- A matching IAM Identity Center `onBehalfOf.userId` for the CLI tests.
- The reason for the console access-key differences.
- Automated alerting or real-time detection of the recorded events.
- Centralized multi-account log aggregation or long-term log retention.
- A full incident-response exercise involving containment and recovery.
- Validated CloudTrail Lake or Athena correlation queries for this extension.

The console access-key observation has been submitted to AWS Support for clarification; the response is pending. No explanation should be treated as confirmed until supported by the response or further validated evidence.

These areas can be explored in future work but are outside the demonstrated scope of this investigation.

## 9. Conclusion

Project 7 demonstrates how AWS CloudTrail can support cloud security investigation by recording successful and denied API activity and providing identity, request, and outcome details.

The assumed-role chain extension builds on the original work by correlating role-assumption events, downstream API activity, IAM Identity Center identity context, and access-key identifiers across four controlled tests.

The CLI tests produced direct STS-to-downstream access-key matches, while the console tests showed different downstream key identifiers. The reason for the console behaviour remains unresolved.

The investigation reinforces that a denied CloudTrail event should not be treated as the entire access story. The surrounding identity and role-session activity is necessary to build a more complete and defensible security finding.
