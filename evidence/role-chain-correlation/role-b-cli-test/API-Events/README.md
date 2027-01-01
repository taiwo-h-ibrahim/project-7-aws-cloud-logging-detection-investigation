# Role B CLI Test — API Event Evidence

This folder contains the downstream CloudTrail API events from the Role B CLI test on 1 January 2027.

- `P7-RB-CLI-E02-DescribeInstances-Success-CloudTrail.webp` — successful `ec2:DescribeInstances` event.
- `P7-RB-CLI-E03-DescribeVolumes-Denied-CloudTrail.webp` — denied `ec2:DescribeVolumes` event.

Both downstream API events used the same temporary access-key ID returned by the Role B CLI `AssumeRole` operation.
