# Project 7 — AWS Cloud Logging, Detection & Investigation

## Project Overview

This project demonstrates foundational AWS cloud logging and security investigation using AWS CloudTrail, IAM, and controlled API activity.

The lab examines successful and denied AWS management events, investigates the identities and permissions involved, correlates CloudTrail records with AWS CLI activity, and documents security findings and recommendations.

The focus is on applying a repeatable cloud security investigation process rather than simply configuring AWS services.

## Objectives

- Examine how AWS CloudTrail records management activity.
- Generate controlled successful and denied API activity.
- Investigate event identity, API action, account, region, and outcome.
- Review IAM permissions in the context of authorization failures.
- Correlate CloudTrail events with AWS CLI activity.
- Collect and document investigation evidence.
- Produce security findings and practical recommendations.

## Technologies

- AWS CloudTrail
- AWS IAM
- AWS IAM Identity Center
- AWS EC2
- AWS Config
- AWS CLI
- AWS Management Console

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

The project examines:

- Successful IAM `ListRoles` activity.
- Denied AWS Config `DescribeConfigurationRecorders` activity.
- CloudTrail JSON event investigation.
- IAM policy scope review.
- Successful EC2 `DescribeInstances` activity through an assumed role.

The investigation distinguishes confirmed observations from conclusions that require additional policy or configuration evidence.

## Project Structure

```text
project-7-aws-cloud-logging-detection-investigation/
│
├── architecture/
│   ├── README.md
│   └── project-7-aws-cloud-logging-architecture.png
│
├── evidence/
│   ├── README.md
│   ├── P7-E01-CloudTrail-Successful-ListRoles.png
│   ├── P7-E02-CloudTrail-Denied-DescribeConfigurationRecorders.png
│   ├── P7-E03-CloudTrail-JSON-Investigation.png
│   ├── P7-E04-AWSCloudTrail-FullAccess-Policy-Scope.png
│   └── P7-E05-CloudTrail-Successful-DescribeInstances.png
│
├── findings/
│   └── security-findings.md
│
├── investigation/
│   └── investigation-runbook.md
│
├── testing/
│   └── test-plan-and-results.md
│
└── README.md
```

## Project Documentation

| Document | Purpose |
|---|---|
| [Evidence & Investigation](evidence/README.md) | Evidence register and investigation notes |
| [Architecture](architecture/README.md) | Lab architecture overview |
| [Investigation Runbook](investigation/investigation-runbook.md) | Repeatable CloudTrail investigation workflow |
| [Security Findings](findings/security-findings.md) | Findings, security implications, and recommendations |
| [Test Plan & Results](testing/test-plan-and-results.md) | Test objectives, observed results, and evidence mapping |

## Key Outcomes

The project demonstrates:

1. CloudTrail visibility into successful and denied AWS management activity.
2. Investigation of an authorization failure using event error details.
3. Review of IAM policy scope to support an access-control investigation.
4. Correlation of assumed-role activity with AWS CLI operations.
5. Structured evidence collection and security reporting.

## Limitations

This was a controlled lab investigation. It did not implement or validate automated alerting, real-time threat detection, centralized multi-account log aggregation, or a complete incident containment and recovery process.

These capabilities are identified as potential areas for future development rather than completed project outcomes.

## Conclusion

Project 7 demonstrates practical foundational skills in AWS cloud logging, IAM access-control investigation, CloudTrail event analysis, and security reporting.

It forms part of the author's practical cloud security portfolio.
