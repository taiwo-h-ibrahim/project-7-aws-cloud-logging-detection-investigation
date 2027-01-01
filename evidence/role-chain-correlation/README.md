# Project 7 Extension — Role-Chain Correlation Evidence

This directory contains the evidence for the four controlled role-assumption tests performed to examine AWS assumed-role activity and CloudTrail identity correlation.

## Test structure

| Test | Date | Target role | Access method |
|---|---|---|---|
| Role A Console | 29 December 2026 | `HTI-P7-Test-SecurityActor` | AWS Management Console |
| Role A CLI | 31 December 2026 | `HTI-P7-Test-SecurityActor` | AWS CLI using PowerShell |
| Role B Console | 1 January 2027 | `HTI-P7-Test-SecurityActor-B` | AWS Management Console |
| Role B CLI | 1 January 2027 | `HTI-P7-Test-SecurityActor-B` | AWS CLI using PowerShell |

## Folder layout

Each test folder separates role-assumption evidence from downstream API-event evidence:

- `role-a-console-test/AssumeRole/`
- `role-a-console-test/API-Events/`
- `role-a-cli-test/AssumeRole/`
- `role-a-cli-test/API-Events/`
- `role-b-console-test/AssumeRole/`
- `role-b-console-test/API-Events/`
- `role-b-cli-test/AssumeRole/`
- `role-b-cli-test/API-Events/`

## Test objective

Each test examines a successful assumption of the designated target role followed by a permitted `ec2:DescribeInstances` request and a denied `ec2:DescribeVolumes` request. The evidence supports comparison of the role-assumption event with downstream API activity, including the temporary access-key IDs recorded in CloudTrail.

## Interpretation notes

- The tests are controlled lab exercises, not a production incident investigation.
- A matching IAM Identity Center user identifier in the examined console role-assumption events supports attribution to the same Identity Center identity; it does not independently identify the human operator.
- Role session names alone are not sufficient to establish that two events belong to the same underlying identity or session.
- Console tests showed differences between the access-key ID in the STS response and the access-key IDs in downstream API events. The reason for this observed behaviour is not established in this evidence set and remains subject to AWS Support clarification.
- In the CLI tests, the downstream API events used the same access-key ID returned by the corresponding `AssumeRole` operation.

See the README in each test's `AssumeRole` and `API-Events` folders for the individual evidence filenames and descriptions.
