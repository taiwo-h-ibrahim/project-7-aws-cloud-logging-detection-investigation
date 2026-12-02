# Project 7 — AWS Cloud Logging, Detection & Investigation

AWS cloud logging, detection, and security investigation lab using CloudTrail and controlled security activity.

## Project Overview

This project demonstrates how AWS cloud activity can be captured through CloudTrail, reviewed for security-relevant events, investigated, and documented as security findings.

The lab uses controlled security activity to simulate events that a cloud security analyst may encounter during an investigation.

## Security Investigation Flow

```text
Cloud Activity
      │
      ▼
CloudTrail Telemetry
      │
      ▼
Security-Relevant Event
      │
      ▼
Detection / Review
      │
      ▼
Investigation
      │
      ▼
Evidence Collection
      │
      ▼
Security Finding
      │
      ▼
Response / Recommendation
```

## Objectives

- Understand how AWS CloudTrail records cloud activity.
- Generate controlled security-relevant activity.
- Identify and review relevant CloudTrail events.
- Investigate the identity, action, resource, time, and outcome associated with an event.
- Distinguish successful activity from denied activity.
- Collect and preserve investigation evidence.
- Document security findings and recommended responses.
- Demonstrate a repeatable cloud security investigation workflow.

## Technologies

- AWS CloudTrail
- AWS IAM
- AWS Organizations
- AWS Service Control Policies (SCPs)
- AWS account activity
- AWS CloudTrail Event History
- AWS CLI
- AWS Management Console

## Security Focus

The project focuses on cloud detection and investigation rather than simply configuring AWS services.

The investigation considers:

- **Who** performed the action
- **What** action was attempted
- **When** it occurred
- **Where** it occurred
- **Which resource** was affected
- **Whether** the action succeeded or was denied
- **Why** the activity was permitted or blocked
- **What security response** should follow

## Evidence

Evidence collected during the project is stored under:

```text
evidence/core-cloud-detection/
```

Evidence follows a numbered sequence so that each screenshot or artifact can be connected to a specific stage of the investigation.

## Project Structure

```text
architecture/
    README.md
    project-7-aws-cloud-logging-architecture.png

evidence/
    README.md
    core-cloud-detection/
        README.md
        P7-E01-...
        P7-E02-...
        ...

investigation/
    investigation-runbook.md

findings/
    security-findings.md

testing/
    test-plan-and-results.md
```

## Investigation Outcome

The final project will document the complete path from cloud activity through telemetry, detection, investigation, evidence collection, and security response.

This project forms part of the author's practical cloud security portfolio.
