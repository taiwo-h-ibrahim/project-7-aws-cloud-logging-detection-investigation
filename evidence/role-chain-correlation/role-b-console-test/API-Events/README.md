# Role B Console Test — API Event Evidence

This folder contains the downstream CloudTrail API events from the Role B Console Test on 1 January 2027.

- `P7-RB-C10-DescribeInstances-Success-CloudTrail-Event.webp` — successful `ec2:DescribeInstances` event.
- `P7-RB-C11-DescribeVolumes-Denied-CloudTrail-Event.webp` — denied `ec2:DescribeVolumes` event.

The successful and denied requests were made after the Role B console role assumption. The event records show different downstream access-key IDs; the observed console credential behaviour remains under investigation.
