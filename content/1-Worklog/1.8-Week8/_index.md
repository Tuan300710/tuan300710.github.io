---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* See how AWS detects threats and finds vulnerabilities and misconfigurations.
* Get hands-on with GuardDuty, Inspector and Security Hub, the services closest to our team's security topic.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | GuardDuty: data sources, finding types, severity levels. Turned it on and generated sample findings | 11/02/2026 | 11/02/2026 | [GuardDuty User Guide](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) |
| 3 | Amazon Inspector: scanning EC2, ECR and Lambda, vulnerability findings and risk scores | 11/03/2026 | 11/03/2026 | [Inspector User Guide](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html) |
| 4 | Security Hub: aggregated findings, security standards and the security score; enabled it in my account | 11/04/2026 | 11/04/2026 | [Security Hub User Guide](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) |
| 5 | Sent GuardDuty and Inspector findings to Security Hub, then built an alert with EventBridge and SNS | 11/05/2026 | 11/06/2026 | [Security Hub User Guide](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) |

### Week 8 Achievements:

* Understood that GuardDuty works by analyzing CloudTrail, VPC Flow Logs and DNS logs, with no agent to install.
* Generated sample findings and learned to read the finding type and severity.
* Ran Inspector scans and understood how vulnerabilities are scored.
* With Security Hub, findings from several services show up in one place instead of being checked one by one.
* Built a simple alert path: finding → EventBridge → SNS → email. This flow is close to what our team project needs.
