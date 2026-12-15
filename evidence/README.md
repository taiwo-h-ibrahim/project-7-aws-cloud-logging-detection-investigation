# Project 7 — Evidence & Investigation

This directory records the CloudTrail investigations carried out in the AWS Cloud Security Lab account. The evidence supports analysis of successful and denied AWS API activity, the identities involved, and the permissions governing those actions.

## Environment

- AWS account: `875691018505` — Project 7 Cloud Security Lab
- Region: `us-east-1`
- Analyst identity: `hti-lab-admin`
- Analyst permission set: `HTI-P7-Cloud-Security-Analyst`
- Test role: `HTI-P7-Test-SecurityActor`

## Evidence

The screenshots and supporting artifacts for this investigation are stored directly in this directory.

| Evidence | Event / activity | Result |
|---|---|---|
| P7-E01 | IAM `ListRoles`, performed by the analyst identity | Successful, read-only management event |
| P7-E02 | AWS Config `DescribeConfigurationRecorders`, performed by the analyst identity | Access denied |
| P7-E03 | Formatted view of the full CloudTrail JSON for E02 | Supporting event-detail artifact |
| P7-E04 | EC2 `DescribeInstances`, performed by the assumed test role | Successful, read-only management event |

## Investigation

### P7-E01 — Successful IAM ListRoles

CloudTrail Event History recorded a successful `iam.amazonaws.com` / `ListRoles` management event in account `875691018505`, region `us-east-1`. The event was read-only and had no error code. It provides a baseline example of permitted IAM read activity by the analyst identity.

### P7-E02 — Denied AWS Config DescribeConfigurationRecorders

The analyst attempted to access AWS Config. CloudTrail recorded:
- Event source: `config.amazonaws.com`
- Event name: `DescribeConfigurationRecorders`
- Requested action: `config:DescribeConfigurationRecorders`
- Error code: `AccessDenied`
- Identity: `hti-lab-admin`, using the `HTI-P7-Cloud-Security-Analyst` assumed role
- Region: `us-east-1`

The error message explicitly stated that no identity-based policy allowed the requested action. This points to a missing identity-based allow for this request; it does not establish that an SCP caused the denial.

### P7-E03 — Full CloudTrail JSON for E02

The full CloudTrail event JSON for E02 was formatted into a readable investigation image because the complete error message and event fields could not conveniently fit in the console screenshot. This is a derived artifact based on the supplied CloudTrail JSON, not a direct AWS console screenshot.

### P7-E04 — Successful EC2 DescribeInstances

The `HTI-P7-Test-SecurityActor` role was assumed using the session name `P7-CloudTrail-Test`. An AWS CLI `ec2 describe-instances` request succeeded and returned:
- Instance: `P7-CloudTrail-Test-EC2`
- Instance ID: `i-0b24e898c6f5dff3`
- State: `stopped`

CloudTrail Event History recorded the corresponding event:
- Event source: `ec2.amazonaws.com`
- Event name: `DescribeInstances`
- Assumed-role session: `HTI-P7-Test-SecurityActor/P7-CloudTrail-Test`
- Account: `875691018505`
- Region: `us-east-1`
- Read-only: `true`
- Error code: none recorded

This demonstrates successful read-only EC2 API activity through an assumed role and confirms that the activity was recorded by CloudTrail.

## Findings so far

1. CloudTrail records successful read-only management activity, demonstrated by IAM `ListRoles` and EC2 `DescribeInstances`.
2. CloudTrail also records denied management activity, including the AWS Config authorization failure.
3. The E02 error message identifies the absence of an identity-based allow for the requested AWS Config action.
4. The successful EC2 test demonstrates a distinct assumed-role identity and session.
5. Reviewing the event record alongside the CLI result provides context beyond the event name alone: identity, action, region, account, read-only status, and outcome.

## Investigation direction

Continue building the event set and correlate each controlled action with its CloudTrail record. Distinguish observed facts from conclusions about effective permissions, and base recommendations on the evidence collected.
