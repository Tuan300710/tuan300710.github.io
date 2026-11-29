---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Learn how to protect data and secrets on AWS.
* Practice with KMS, Secrets Manager and Certificate Manager (ACM).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | KMS: keys, key policies, envelope encryption, rotation. Created a customer managed key and used it to encrypt an S3 bucket and an EBS volume | 11/16/2026 | 11/16/2026 | [KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| 3 | Secrets Manager: storing secrets, automatic rotation, resource policies | 11/17/2026 | 11/17/2026 | [Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| 4 | Stored database credentials in Secrets Manager and read them from a Lambda function | 11/18/2026 | 11/18/2026 | [Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| 5 | ACM: public certificates, DNS validation, renewal. Wrote notes on when to use KMS, Secrets Manager or Parameter Store | 11/19/2026 | 11/20/2026 | [ACM User Guide](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html) |

### Week 10 Achievements:

* Envelope encryption finally clicked for me: KMS protects the data key, and the data key encrypts the actual data.
* Know the difference between AWS managed keys and customer managed keys. Wrote a key policy myself and used the key for S3 and EBS.
* My Lambda function now reads database credentials from Secrets Manager, with no password in the code.
* Understood how automatic rotation works and how to limit who can read a secret with IAM.
* Requested a public certificate in ACM using DNS validation.
* Can now decide between KMS, Secrets Manager and Parameter Store depending on what needs protecting.
