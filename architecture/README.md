# Project 7 Architecture

This directory contains the architecture diagram for the AWS Cloud Logging, Detection & Investigation Lab.

## Architecture Overview

The diagram illustrates the relationship between:

- AWS identities
- AWS resources
- CloudTrail
- Security-relevant activity
- Detection and review
- Investigation
- Evidence collection
- Security findings

The architecture is designed to show how cloud activity moves from an AWS action through telemetry and investigation to a documented security outcome.

## Diagram

`project-7-aws-cloud-logging-architecture.png`

## Investigation Model

```text
AWS Activity
     │
     ▼
CloudTrail
     │
     ▼
Detection
     │
     ▼
Investigation
     │
     ▼
Evidence
     │
     ▼
Finding
     │
     ▼
Response
```
