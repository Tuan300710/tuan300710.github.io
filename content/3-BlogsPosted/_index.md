---
title: "Blogs Posted"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section will list and introduce the blogs you have posted to [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

###  [Blog 1 - PII GUARD: AUTOMATICALLY DETECT AND QUARANTINE PERSONAL DATA WITH AMAZON MACIE](3.1-Blog1/)
This blog presents PII Guard, a solution that automatically finds files containing personal data (such as national ID numbers) in Amazon S3 and moves them to a safe place. Amazon Macie scans buckets with managed and custom data identifiers, Amazon EventBridge passes its findings to an AWS Lambda function that moves the file to a KMS-encrypted quarantine bucket, and Amazon SNS notifies the data owner – helping organizations prepare for Vietnam's Personal Data Protection Law, effective 01/01/2026.

###  [Blog 2 - AUTOMATICALLY DETECT AND DISABLE LEAKED CREDENTIALS WITH AWS HEALTH, GUARDDUTY AND SECRETS MANAGER](3.2-Blog2/)
This blog presents an automated response flow for leaked AWS access keys. AWS Health and Amazon GuardDuty detect an exposed or misused key, Amazon EventBridge invokes an AWS Lambda function that deactivates the key, looks up its activity in AWS CloudTrail, triggers secret rotation in AWS Secrets Manager and alerts the security team via Amazon SNS – so a leaked key becomes useless quickly, even at midnight.

###  [Blog 3 - [AWS TROUBLESHOOTING] 3 REASONS S3 RETURNS "ACCESS DENIED" EVEN WHEN YOUR IAM POLICY ALLOWS IT](3.3-Blog3/)
This blog explains why Amazon S3 can still return 403 AccessDenied when the IAM policy already allows `s3:GetObject`: a Deny in the bucket policy, an SSE-KMS key the caller cannot use, or a limit from a layer above IAM (SCP/RCP, permissions boundary, VPC endpoint policy). It also shows how to read the detailed 403 message and use `aws sts get-caller-identity`, CloudTrail and the IAM Policy Simulator to find the real cause without over-granting permissions.
