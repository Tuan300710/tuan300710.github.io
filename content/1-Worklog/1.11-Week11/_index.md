---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Learn how to protect a web application and manage user sign-in on AWS.
* Practice with AWS WAF & Shield, Firewall Manager and Amazon Cognito.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | AWS WAF: web ACLs, managed rule groups, rate-based rules. Also read about Shield Standard vs Advanced | 11/17/2026 | 11/17/2026 | [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) |
| 3 | Built a web ACL with managed rules and a rate-based rule and checked the sampled requests. Read about Firewall Manager | 11/18/2026 | 11/18/2026 | [Firewall Manager Guide](https://docs.aws.amazon.com/waf/latest/developerguide/fwm-chapter.html) |
| 4 | Cognito: user pools, identity pools, tokens, hosted sign-in | 11/19/2026 | 11/19/2026 | [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) |
| 5 | Created a Cognito user pool and signed in through the hosted UI, then drew the layers of defense for a web app | 11/20/2026 | 11/20/2026 | [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) |
| 6 | Attended "AWS Student Community Day Vietnam 2026" (morning) | 11/21/2026 | 11/21/2026 | [Event 4 report](../../4-eventparticipated/4.4-event4/) |

### Week 11 Achievements:

* Understood how WAF filters HTTP requests and how Shield protects against DDoS attacks.
* Built a web ACL with managed rule groups and a rate-based rule, then checked which requests were blocked and which were allowed.
* Firewall Manager is what you use to apply the same security rules across many accounts.
* Created a Cognito user pool and tested sign-up and sign-in. The key point: user pools handle login, identity pools hand out AWS credentials.
* Drew a layered security picture for a web app: IAM, WAF, Cognito, KMS and logging, each covering a different layer.
* At AWS Student Community Day on Saturday, the expert talk on enterprise cloud security and the student speakers gave me ideas for checking and presenting our LogSentinel project.
