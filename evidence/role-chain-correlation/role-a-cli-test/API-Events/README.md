# Role A CLI Test — API Event Evidence

This folder contains the CloudTrail evidence and access-key lookup used to examine downstream API activity during the Role A CLI test on 31 December 2026.

- `P7-CLI-E01-CloudTrail-Access-Key-Event-Search.webp` — access-key event search evidence.
- `P7-CLI-E02-DescribeInstances-Success-Event.webp` — successful `ec2:DescribeInstances` event.
- `P7-CLI-E03-DescribeVolumes-Denied-Event.webp` — denied `ec2:DescribeVolumes` event.

The successful and denied API events were generated using the same downstream temporary access key returned by the Role A CLI `AssumeRole` operation.
