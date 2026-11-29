---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---
# AUTOMATICALLY DETECT AND DISABLE LEAKED CREDENTIALS WITH AWS HEALTH, GUARDDUTY AND SECRETS MANAGER

**An API key leaks to GitHub at midnight – who rotates it?**

At 11 p.m. on a Friday, a developer rushes a bug fix to a public repository. The config file contains an AWS access key. By Monday morning, the account has a fleet of servers that nobody on the team created. According to GitGuardian's State of Secrets Sprawl 2026 report, as reported by The Hacker News, 29 million new secrets were hard-coded in public GitHub commits in 2025 alone, up 34% from the previous year.

What if a leaked key were locked automatically, the related secret rotated, and the security team alerted right away – even at midnight? This flow can be built on AWS with AWS Health, Amazon GuardDuty, Amazon EventBridge, AWS Lambda and AWS Secrets Manager. The solution replaces the question "has the key leaked?" with "once a key leaks, how long until it becomes useless?".

Key points:

* **The problem:** Secrets rarely live in one place: access keys appear in source code, .env files, deployment scripts and git history. Deleting the commit does not help, because public repositories are scanned constantly. According to GitGuardian, 64% of secrets confirmed valid in 2022 were still usable when rechecked four years later – the problem is not only leaking, but that nobody rotates the key afterwards.
* **What AWS already does:** When AWS detects a publicly exposed access key, it attaches a quarantine policy to the IAM user, sends a notification via AWS Health and email, and opens a support case. In a Unit 42 test in December 2025, the `AWSCompromisedKeyQuarantineV3` policy was attached just 10 seconds after the key was pushed. However, the policy only blocks a list of actions such as `iam:CreateUser`, `ec2:RunInstances` or `lambda:CreateFunction` – the key still works for every other action. The solution does not replace this mechanism; it fills the gap.
* **Architecture:** Two detection sources, one Lambda function for response, and a notification channel for the security team:
  * **AWS Health:** emits an event when AWS detects a publicly exposed access key.
  * **Amazon GuardDuty:** detects anomalous key usage, even when nobody knows where the key leaked.
  * **Amazon EventBridge:** receives events from both sources and invokes Lambda.
  * **AWS Lambda:** deactivates the access key, looks up its usage history and triggers secret rotation.
  * **AWS Secrets Manager:** stores secrets instead of hard-coding them and rotates them with a rotation function.
  * **AWS CloudTrail:** shows which APIs the key was used to call.
  * **Amazon SNS:** notifies the security team.
* **Workflow:** Two paths lead to the same response: a publicly exposed key (an AWS Health event about exposed credentials), or suspicious key usage (a GuardDuty finding such as `CredentialAccess:IAMUser/CompromisedCredentials` at High severity). An EventBridge rule matches both event types and invokes Lambda. Lambda sets the access key to **Inactive** (not deleted, so it can be re-enabled after a false alarm), queries CloudTrail for the APIs the key called in the last 24 hours, triggers rotation immediately if the credential is managed in Secrets Manager, and publishes a notification to SNS: which key, which user, when it was locked and what it did before.
* **Access control:** A function that can lock anyone's access key is itself a target. The Lambda IAM role is limited to four things: changing access key status, reading CloudTrail, triggering rotation in Secrets Manager, and publishing to a single SNS topic – it does not need permission to create keys or modify IAM policies. Do not remove the quarantine policy AWS attached ("Do NOT remove this policy"). The `lambda:InvokeFunction` permission for the rotation function should be restricted with the `aws:SourceAccount` condition.
* **Audit trail:** CloudTrail records both sides of the incident: what the attacker did with the key, and when Lambda locked it. Notifications should contain only the key ID and user name, never the secret.

Limitations to consider:

* AWS only detects keys leaked in the public sources it monitors. Keys leaked in internal chats, private repositories or log files produce no AWS Health event – only GuardDuty remains, and it only sees the key once it is used.
* Automatically locking a key can break applications that run on it. Start in alert-only mode, then enable automatic locking for the most certain events.
* Rotation is not built in: for non-database secrets you must write your own rotation function, and Secrets Manager rotates at most once every four hours.
* According to Unit 42, GitHub push protection can skip very large pushes, and a push containing more than five secrets only alerts on five of them.
* The solution only handles AWS credentials; third-party API keys such as payment gateways or AI services need their own revocation process.
* This is firefighting, not fire prevention. The root cause is long-term access keys – if users sign in through IAM Identity Center and applications run with IAM roles, there are no long-term keys left to leak.

Automatic key locking and secret rotation is worth considering for startups, small teams without on-call staff at night, and teams still using long-term access keys. Protecting credentials is not only about hiding keys carefully – it is also about shortening the time a leaked key remains usable.

### Images

![Leaked access key response architecture on AWS](/images/3-BlogsPosted/3.2-Blog2/leaked-key-response-architecture.png)

### Link

* Post: [An API key leaks to GitHub at midnight – who rotates it?](https://www.facebook.com/share/p/1DuCpT2rHV/)
* References:
  * [AWS re:Post – How AWS responds to exposed credentials and how you can protect your account](https://repost.aws/articles/ARoBXj63rWSt2Ww7XKlVV72g/how-aws-responds-to-exposed-credentials-and-how-you-can-protect-your-account)
  * [Amazon GuardDuty User Guide – GuardDuty IAM finding types](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html)
  * [AWS Secrets Manager User Guide – Set up automatic rotation for non-database secrets](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-other.html)
  * [Unit 42 – From Exposure to Lockdown: How AWS Neutralizes Compromised IAM Credentials](https://unit42.paloaltonetworks.com/detecting-exposed-aws-iam-credentials/)

### Guide

1. Move hard-coded secrets into AWS Secrets Manager and have applications read them at runtime.
2. Enable Amazon GuardDuty and AWS CloudTrail in every Region in use.
3. Create an SNS topic and subscribe the security team's email.
4. Write the Lambda function: lock the key, query CloudTrail, trigger rotation and send the notification.
5. Create two EventBridge rules: one for AWS Health events about exposed credentials, one for High-severity GuardDuty findings.
6. Enable scheduled rotation for secrets, then run a drill with a test access key that has no permissions.
