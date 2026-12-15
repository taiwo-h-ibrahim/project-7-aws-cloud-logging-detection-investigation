# Project 7 Evidence

This directory contains the evidence collected for the AWS Cloud Logging, Detection & Investigation lab.

## Evidence organization

Evidence is grouped by exercise under a dedicated subdirectory. The core CloudTrail investigation evidence is stored in:

`core-cloud-detection/`

Each evidence item uses the `P7-E##` sequence and a descriptive filename. Screenshots and derived artifacts are identified clearly so readers can distinguish direct AWS console captures from evidence assembled from supplied event data.

## Evidence handling

- Review screenshots before publication.
- Redact temporary access key IDs, source IP addresses, session tokens, and other sensitive values.
- Retain AWS account IDs and role/session identifiers where they are relevant to understanding the investigation and do not expose credentials.
- Do not publish secret access keys, session tokens, passwords, or other authentication secrets.
- Preserve original evidence; create a separately named redacted copy for public use where necessary.
- Do not present a composite or formatted artifact as an unmodified AWS console screenshot. Identify its source and any transformations.

## Current evidence set

See [Core Cloud Detection](core-cloud-detection/README.md) for the exercise-by-exercise evidence register and investigation notes.

| Evidence ID | Summary |
|---|---|
| P7-E01 | Successful IAM `ListRoles` event |
| P7-E02 | Denied AWS Config `DescribeConfigurationRecorders` event |
| P7-E03 | Formatted investigation view derived from the supplied CloudTrail JSON for E02 |
| P7-E04 | AWSCloudTrail_FullAccess policy scope review, using the corrected IAM console screenshot and supplied policy JSON |
| P7-E05 | Successful EC2 `DescribeInstances` event generated using the assumed test role and AWS CLI |
