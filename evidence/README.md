# Project 7 — Evidence & Investigation

This directory is the entry point for evidence collected during the original Project 7 CloudTrail investigation and its assumed-role chain correlation extension.

The evidence supports analysis of successful and denied AWS API activity, the identities and roles involved, and the permissions governing those actions.

## Environment

- AWS account: `875691018505` — Project 7 Cloud Security Lab
- Region: `us-east-1`
- Analyst identity used in the lab: `hti-lab-admin`
- Original analyst permission set: `HTI-P7-Cloud-Security-Analyst`
- Extension source permission set: `HTI-P7-Role-Chain-Analyst`
- Extension target roles: `HTI-P7-Test-SecurityActor` and `HTI-P7-Test-SecurityActor-B`

## Evidence collections

### 1. Original Project 7 evidence

The original five evidence items are retained in [original-project-7/](original-project-7/).

| Evidence | Event / activity | Result |
|---|---|---|
| P7-E01 | IAM `ListRoles`, performed by the analyst identity | Successful, read-only management event |
| P7-E02 | AWS Config `DescribeConfigurationRecorders`, performed by the analyst identity | Access denied |
| P7-E03 | Formatted view of the full CloudTrail JSON for E02 | Supporting event-detail artifact |
| P7-E04 | Review of the `AWSCloudTrail_FullAccess` policy scope | No AWS Config permission identified in the reviewed policy document |
| P7-E05 | EC2 `DescribeInstances`, performed by the assumed test role | Successful, read-only management event |

For the detailed original evidence descriptions and findings, see the [original Project 7 evidence README](original-project-7/README.md).

### 2. Assumed-role chain correlation extension

The extension evidence is stored in [role-chain-correlation/](role-chain-correlation/). It contains four controlled tests:

| Test | Date | Target role | Access method |
|---|---|---|---|
| Role A Console | 29 December 2026 | `HTI-P7-Test-SecurityActor` | AWS Management Console |
| Role A CLI | 31 December 2026 | `HTI-P7-Test-SecurityActor` | AWS CLI / PowerShell |
| Role B Console | 1 January 2027 | `HTI-P7-Test-SecurityActor-B` | AWS Management Console |
| Role B CLI | 1 January 2027 | `HTI-P7-Test-SecurityActor-B` | AWS CLI / PowerShell |

Each test folder separates `AssumeRole` evidence from downstream `API-Events` evidence. The [role-chain evidence README](role-chain-correlation/README.md) provides the folder index and interpretation notes.

The detailed analysis is documented in the [Role-Chain Correlation Investigation](../investigation/role-chain-correlation.md), including:
- IAM Identity Center identity correlation across the examined console role-assumption events.
- Role A and Role B console and CLI event sequences.
- Exact STS response and downstream access-key IDs.
- Findings, limitations, and the unresolved console credential behaviour submitted to AWS Support.

## Investigation principles

- Treat CloudTrail event data as the primary record of the API activity being investigated.
- Correlate event records with the originating CLI command or other known test action where possible.
- Verify identity, account, region, role, and session context before drawing conclusions.
- Treat `AccessDenied` as an outcome to investigate, not as proof of a particular policy layer.
- Do not rely on a role session name alone to establish the human operator or identity relationship.
- Distinguish observed facts from interpretation and unresolved questions.
- Preserve original evidence and clearly label derived or reformatted artifacts.
- Redact sensitive values in public screenshots where appropriate.

## Project findings

The original investigation demonstrated successful and denied AWS management activity and reviewed an authorization failure against a supplied IAM policy document.

The extension demonstrated successful and denied EC2 API activity under two assumed roles. The two CLI tests showed matches between STS response and downstream access-key IDs. The two console tests showed differing key IDs; the reason remains unconfirmed.

A denied event alone does not establish the complete access picture. The surrounding role-assumption and successful/denied API activity provides additional context for a more defensible investigation.

## Scope limitations

The extension used CloudTrail Event History. CloudTrail Lake and Athena correlation queries have not yet been implemented or validated. The lab was controlled and does not represent a production incident-response exercise. Automated alerting, real-time detection, and incident containment and recovery were not tested.
