# Project 7 Extension — AWS Assumed-Role Chain Correlation and Identity Investigation

## 1. Overview

This extension expands the original Project 7 CloudTrail investigation to examine how assumed-role activity can be correlated across separate role sessions and access methods.

The work began after a question on the original Project 7 LinkedIn post raised an important investigative issue: a denied CloudTrail event viewed in isolation may not describe the broader access context. The same originating identity may have assumed another role, and related successful or denied activity may exist under a different role session.

The extension therefore examines four controlled tests involving two target roles and two access methods. It compares the CloudTrail `AssumeRole` records with downstream API events, evaluates the identity context available in the records, and records where access-key correlation is consistent or differs.

## 2. Why the Extension Was Added

The original Project 7 work demonstrated CloudTrail visibility into successful and denied management events and correlated a successful assumed-role EC2 request with AWS CLI activity. It did not fully investigate cross-role activity or time-based correlation across separate assumed-role sessions.

The extension addresses the distinction between:
- identifying an isolated API event;
- establishing the role and session associated with that event;
- tracing the role-assumption activity that preceded it; and
- determining whether events from different role sessions can be linked to the same IAM Identity Center identity.

A denied event is an important observation, but it is not by itself a complete account of the surrounding identity activity.

## 3. Investigation Objectives

1. Capture successful `AssumeRole` events for two controlled target roles.
2. Generate successful `ec2:DescribeInstances` and denied `ec2:DescribeVolumes` activity under each role.
3. Compare the access-key ID returned by each STS `AssumeRole` operation with the access-key IDs recorded in downstream CloudTrail events.
4. Compare identity context across console role-assumption events, including IAM Identity Center `onBehalfOf.userId` where present.
5. Distinguish confirmed identity correlation from assumptions based only on role names or session names.
6. Document evidence limitations and unresolved console credential behaviour.

## 4. Environment and Test Identities

- AWS account: `875691018505`
- Region: `us-east-1`
- Source permission set: `HTI-P7-Role-Chain-Analyst`
- CloudTrail investigation permission set: `HTI-P7-Cloud-Security-Analyst`
- Source session name used in the lab: `hti-lab-admin`
- Role A: `HTI-P7-Test-SecurityActor`
- Role B: `HTI-P7-Test-SecurityActor-B`

Both target roles were configured to allow `ec2:DescribeInstances` and not to allow `ec2:DescribeVolumes`. The controlled tests therefore generated one permitted read request and one denied request under each target role.

## 5. Test Design and Evidence Locations

Exactly four tests are included in this extension:

| Test | Date | Target role | Access method | Evidence folder |
|---|---|---|---|---|
| Role A Console | 29 December 2026 | `HTI-P7-Test-SecurityActor` | AWS Management Console | `evidence/role-chain-correlation/role-a-console-test/` |
| Role A CLI | 31 December 2026 | `HTI-P7-Test-SecurityActor` | AWS CLI / PowerShell | `evidence/role-chain-correlation/role-a-cli-test/` |
| Role B Console | 1 January 2027 | `HTI-P7-Test-SecurityActor-B` | AWS Management Console | `evidence/role-chain-correlation/role-b-console-test/` |
| Role B CLI | 1 January 2027 | `HTI-P7-Test-SecurityActor-B` | AWS CLI / PowerShell | `evidence/role-chain-correlation/role-b-cli-test/` |

Each test folder separates `AssumeRole` evidence from downstream `API-Events` evidence. The folder-level README files identify the individual screenshots.

## 6. Identity Correlation

### 6.1 Role A and Role B console assumptions

The examined Role A Console Test (29 December 2026) and Role B Console Test (1 January 2027) `AssumeRole` events contain the same IAM Identity Center `onBehalfOf.userId`:

`a4985f48-e0e1-708b-f2ae-532cf61a3397`

The Identity Store ARN and IAM Identity Center instance ARN also match in those examined console role-assumption records.

This supports the conclusion that the same IAM Identity Center user identity was associated with both console role assumptions. It does not independently prove which human was operating the console at the time.

### 6.2 CLI identity context

For the Role A CLI test, the source profile `p7-role-chain` was confirmed to use the `HTI-P7-Role-Chain-Analyst` permission set. The resulting target role session was `p7-cli-correlation-test-01`.

For the Role B CLI test, the source identity was confirmed using `aws sts get-caller-identity` before assuming Role B. The target session was `p7-cross-role-cli-b`.

The console `onBehalfOf.userId` value should not be attributed to either CLI test unless the corresponding CLI event itself contains and supports that identity field. The available evidence summarized here does not establish that match for the CLI tests.

## 7. Role A Investigation

### 7.1 Role A Console Test — 29 December 2026

The successful `AssumeRole` event was recorded at `2026-12-29T10:33:05Z`.

- Target role: `arn:aws:iam::875691018505:role/HTI-P7-Test-SecurityActor`
- Assumed-role ARN: `arn:aws:sts::875691018505:assumed-role/HTI-P7-Test-SecurityActor/hti-lab-admin`
- STS response access-key ID: `ASIA4XY2AREEUIWOCCTT`
- Downstream API access-key ID: `ASIA4XY2AREEQTGF52CX`
- The downstream key was observed in `DescribeInstances`, `DescribeVolumes`, and `DescribeInstanceStatus` events.
- `sessionCredentialFromConsole` was `true` in the relevant console API event context.

The downstream API key differs from the access-key ID in the STS response. A lookup of the downstream key returned multiple EC2 and Systems Manager API events, but this investigation did not locate a corresponding STS event issuing that exact downstream key.

### 7.2 Role A CLI Test — 31 December 2026

The successful `AssumeRole` event was recorded at `2026-12-31T21:37:50Z`.

- Source profile: `p7-role-chain`
- Source permission set: `HTI-P7-Role-Chain-Analyst`
- Source assumed-role ARN: `arn:aws:sts::875691018505:assumed-role/AWSReservedSSO_HTI-P7-Role-Chain-Analyst_412874bc3b2c676a/hti-lab-admin`
- Target session name: `p7-cli-correlation-test-01`
- STS response access-key ID: `ASIA4XY2AREEZEO6PJSM`
- Downstream API access-key ID: `ASIA4XY2AREEZEO6PJSM`

Observed event sequence:
- `AssumeRole`: 21:37:50Z
- `GetCallerIdentity`: 21:42:20Z
- `DescribeInstances` success: 21:43:56Z
- `DescribeVolumes` denied: 21:47:45Z

The STS response key matched the downstream key in both API events and the key configured in the PowerShell environment. The CLI user agent was `aws-cli/2.39.5`. The `sessionCredentialFromConsole` field was absent; absence should not be interpreted as an explicit false value.

## 8. Role B Investigation

### 8.1 Role B Console Test — 1 January 2027

The successful `AssumeRole` event was recorded at `2027-01-01T13:08:42Z`.

- Target role: `HTI-P7-Test-SecurityActor-B`
- Console target session name: `hti-lab-admin`
- STS response access-key ID: `ASIA4XY2AREEVDW3VTZO`
- `DescribeInstances` event at 13:10:15Z: access-key ID `ASIA4XY2AREEQ6ZGUSCH`
- `DescribeVolumes` denied event at 13:11:33Z: access-key ID `ASIA4XY2AREE77PFPID3`
- Both downstream events had `sessionCredentialFromConsole: true`.

The successful `DescribeInstances` event was read-only and included instance ID `i-0b24e898c6cf5dff3`. The denied `DescribeVolumes` event returned `Client.UnauthorizedOperation`; the error stated that no identity-based policy allowed `ec2:DescribeVolumes`.

The STS response key differs from both downstream API keys, and the two downstream events also have different key IDs. This is an observed console-test result; the underlying reason is not established by this investigation.

### 8.2 Role B CLI Test — 1 January 2027

The source identity was refreshed and confirmed using the `p7-role-chain` profile. Role B was then assumed with target session name `p7-cross-role-cli-b`.

- Target assumed-role ARN: `arn:aws:sts::875691018505:assumed-role/HTI-P7-Test-SecurityActor-B/p7-cross-role-cli-b`
- STS response access-key ID: `ASIA4XY2AREE2DIXQIMB`
- `DescribeInstances` success: 14:04:24Z
- `DescribeVolumes` denied: 14:06:45Z
- Downstream access-key ID for both API events: `ASIA4XY2AREE2DIXQIMB`

The downstream key matched the key returned by the STS `AssumeRole` operation and was used for both API requests. The CLI user agent was `aws-cli/2.39.5`. The successful request returned instance ID `i-0b24e898c6cf5dff3`.

## 9. Access-Key Correlation Register

The following table records the exact access-key IDs observed in the STS responses and downstream CloudTrail events. These identifiers are included for controlled lab correlation and should be redacted in public screenshots or other broadly distributed evidence where appropriate.

| Test | STS response key | Downstream API key(s) | Result |
|---|---|---|---|
| Role A Console | `ASIA4XY2AREEUIWOCCTT` | `ASIA4XY2AREEQTGF52CX` — DescribeInstances, DescribeVolumes, DescribeInstanceStatus | Different |
| Role A CLI | `ASIA4XY2AREEZEO6PJSM` | `ASIA4XY2AREEZEO6PJSM` — DescribeInstances, DescribeVolumes | Match |
| Role B Console | `ASIA4XY2AREEVDW3VTZO` | `ASIA4XY2AREEQ6ZGUSCH` — DescribeInstances; `ASIA4XY2AREE77PFPID3` — DescribeVolumes | Different |
| Role B CLI | `ASIA4XY2AREE2DIXQIMB` | `ASIA4XY2AREE2DIXQIMB` — DescribeInstances, DescribeVolumes | Match |

## 10. Investigation Methodology

The investigation used CloudTrail Event History and the following correlation sequence:

1. Identify the `AssumeRole` event and record its event time, source identity, target role, session name, and STS response access-key ID.
2. Search CloudTrail for downstream activity associated with the target role and relevant test time window.
3. Review the downstream API events for event name, event time, assumed-role identity, user agent, outcome, and access-key ID.
4. Compare the downstream key IDs with the STS response key.
5. Where identity context is available, compare stable IAM Identity Center fields rather than relying on role session names alone.
6. Record any unmatched or differing identifiers as unresolved observations rather than inferring an undocumented AWS mechanism.

## 11. Key Findings

1. Both target roles generated the expected successful `DescribeInstances` and denied `DescribeVolumes` API outcomes under the controlled test policies.
2. The Role A Console and Role B Console `AssumeRole` events contained the same IAM Identity Center `onBehalfOf.userId`, Identity Store ARN, and IAM Identity Center instance ARN. This supports correlation to the same Identity Center identity across those two console role assumptions.
3. The Role A CLI and Role B CLI tests each showed an exact match between the STS response access-key ID and the downstream API access-key ID.
4. Both console tests showed a difference between the STS response access-key ID and downstream API event key IDs.
5. The Role B Console downstream `DescribeInstances` and `DescribeVolumes` events also used different access-key IDs from each other.
6. A role session name by itself is not sufficient to establish the originating human identity or to prove that events belong to the same credential session.
7. A denied event alone does not establish the complete access picture. The surrounding role-assumption and successful/denied API activity provides additional context.

## 12. Limitations and Outstanding Questions

- The investigation used CloudTrail Event History. CloudTrail Lake and Athena queries have not yet been implemented or validated for this extension.
- Matching IAM Identity Center identity fields support correlation to the same Identity Center identity, not proof of the human operator at the keyboard.
- The available evidence does not establish a matching IAM Identity Center `onBehalfOf.userId` for the CLI tests.
- The reason for the console access-key differences has not been established. The observation has been submitted to AWS Support for clarification; the support response is pending.
- This was a controlled lab investigation, not a production incident response.
- The work does not claim automated detection, alerting, or a complete incident containment and recovery exercise.

## 13. AWS Support Follow-Up

AWS Support clarification has been requested regarding the observed difference between the access-key ID returned in the console role-assumption STS response and the access-key IDs recorded in downstream console API events.

The request is intended to establish whether the observed behaviour is expected for console role switching and how an investigator should interpret and correlate these identifiers. No explanation is treated as confirmed until supported by the AWS response or further validated evidence.

## 14. Conclusion

The extension demonstrates a more complete approach to investigating assumed-role activity by correlating role-assumption events, downstream API events, access-key identifiers, and IAM Identity Center identity context.

The results show that CLI tests produced direct access-key matches, while the console tests showed different downstream key identifiers. The console behaviour remains an open question rather than an assumed explanation.

Most importantly, the investigation reinforces that a denied CloudTrail event should not be treated as the entire access story. The surrounding identity and role-session activity is necessary to build a more defensible security finding.
