# Project 7 — AWS Cloud Logging, Detection & Investigation

## Project Overview

This project demonstrates foundational AWS cloud logging and security investigation using AWS CloudTrail, IAM, and controlled API activity.

The original project examines successful and denied AWS management events, investigates the identities and permissions involved, correlates CloudTrail records with AWS CLI activity, and documents security findings and recommendations.

A subsequent extension investigates assumed-role chain correlation across two target roles and both console and CLI access methods. It examines role-assumption events, downstream API activity, IAM Identity Center identity context, and access-key correlation.

The focus is on applying a repeatable cloud security investigation process rather than simply configuring AWS services.

## Objectives

- Examine how AWS CloudTrail records management activity.
- Generate controlled successful and denied API activity.
- Investigate event identity, API action, account, region, and outcome.
- Review IAM permissions in the context of authorization failures.
- Correlate CloudTrail events with AWS CLI activity.
- Trace assumed-role activity across separate target roles and sessions.
- Compare STS response access-key IDs with downstream CloudTrail event key IDs.
- Collect and document investigation evidence.
- Produce evidence-based security findings and recommendations.

## Technologies

- AWS CloudTrail
- AWS IAM
- AWS IAM Identity Center
- AWS STS
- AWS EC2
- AWS Config
- AWS CLI
- AWS Management Console
- PowerShell

## Security Investigation Flow

```text
Controlled AWS Activity
         │
         ▼
   AWS CloudTrail
         │
         ▼
  Event Identification
         │
         ▼
 Identity & Permission Review
         │
         ▼
 Role / Session Correlation
         │
         ▼
  Event Investigation
         │
         ▼
 Evidence Collection
         │
         ▼
 Security Findings
         │
         ▼
 Recommendations
```

## Investigation Scope

### Original Project 7

- Successful IAM `ListRoles` activity.
- Denied AWS Config `DescribeConfigurationRecorders` activity.
- CloudTrail JSON event investigation.
- IAM policy scope review.
- Successful EC2 `DescribeInstances` activity through an assumed role.

### Assumed-Role Chain Correlation Extension

- Four controlled tests: Role A Console, Role A CLI, Role B Console, and Role B CLI.
- Successful `AssumeRole` events for two target roles.
- Successful `ec2:DescribeInstances` and denied `ec2:DescribeVolumes` API activity.
- Comparison of STS response and downstream access-key IDs.
- IAM Identity Center identity correlation across the examined console role-assumption events.
- Documentation of unresolved console access-key behaviour.

The investigation distinguishes confirmed observations from conclusions that require additional policy, configuration, or AWS Support evidence.

## Project Structure

```text
project-7-aws-cloud-logging-detection-investigation/
├── architecture/
│   ├── README.md
│   └── project-7-aws-cloud-logging-architecture.png
├── evidence/
│   ├── README.md
│   ├── original-project-7/
│   │   ├── README.md
│   │   └── P7-E01 ... P7-E05 (five original evidence images)
│   └── role-chain-correlation/
│       ├── README.md
│       ├── role-a-console-test/
│       │   ├── AssumeRole/
│       │   └── API-Events/
│       ├── role-a-cli-test/
│       │   ├── AssumeRole/
│       │   └── API-Events/
│       ├── role-b-console-test/
│       │   ├── AssumeRole/
│       │   └── API-Events/
│       └── role-b-cli-test/
│           ├── AssumeRole/
│           └── API-Events/
├── findings/
│   └── security-findings.md
├── investigation/
│   ├── investigation-runbook.md
│   └── role-chain-correlation.md
├── testing/
│   └── test-plan-and-results.md
└── README.md
```

## Project Documentation

| Document | Purpose |
|---|---|
| [Evidence & Investigation](evidence/README.md) | Entry point for original Project 7 evidence and extension evidence |
| [Original Project 7 Evidence](evidence/original-project-7/README.md) | Evidence register for the original five evidence items |
| [Role-Chain Correlation Evidence](evidence/role-chain-correlation/README.md) | Four-test evidence structure and interpretation notes |
| [Architecture](architecture/README.md) | Lab architecture overview |
| [Investigation Runbook](investigation/investigation-runbook.md) | Repeatable CloudTrail investigation workflow |
| [Role-Chain Correlation Investigation](investigation/role-chain-correlation.md) | Detailed extension methodology, identity analysis, access-key register, findings, and limitations |
| [Security Findings](findings/security-findings.md) | Original findings and the additional role-chain security findings |
| [Test Plan & Results](testing/test-plan-and-results.md) | All nine documented test activities, their results, and evidence mapping |

## Key Outcomes

The project demonstrates:

1. CloudTrail visibility into successful and denied AWS management activity.
2. Investigation of authorization failures using event error details.
3. Review of IAM policy scope to support access-control investigations.
4. Correlation of assumed-role activity with AWS CLI operations.
5. Comparison of identity and access-key context across separate role sessions.
6. Structured evidence collection and security reporting.
7. Careful separation of observed facts, interpretation, and unresolved questions.

## Limitations

This was a controlled lab investigation. It did not implement or validate automated alerting, real-time threat detection, centralized multi-account log aggregation, or a complete incident containment and recovery process.

The role-chain extension used CloudTrail Event History. CloudTrail Lake and Athena queries have not yet been implemented or validated for the extension. The reason for the observed console access-key differences remains unresolved pending AWS Support clarification.

These capabilities are identified as potential areas for future development rather than completed project outcomes.

## Conclusion

Project 7 demonstrates practical foundational skills in AWS cloud logging, IAM access-control investigation, CloudTrail event analysis, assumed-role correlation, and security reporting.

The extension builds on the original investigation by examining how role-assumption context and downstream API activity can provide a more complete picture than an isolated success or denial event.

It forms part of the author's practical cloud security portfolio.
