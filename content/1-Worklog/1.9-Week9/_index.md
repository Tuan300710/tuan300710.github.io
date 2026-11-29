---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Learn how security data is collected in one place and investigated.
* Try Security Lake, Detective and Macie, and connect them to the idea of our team project.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | Security Lake: a data lake for security logs, the OCSF schema, sources and subscribers | 11/09/2026 | 11/09/2026 | [Security Lake User Guide](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html) |
| 3 | Enabled Security Lake, added AWS log sources and looked at the data it stores in S3 | 11/10/2026 | 11/10/2026 | [Security Lake User Guide](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html) |
| 4 | Detective: behavior graph and entity profiles; used it to look into a GuardDuty finding | 11/11/2026 | 11/11/2026 | [Detective User Guide](https://docs.aws.amazon.com/detective/latest/userguide/what-is-detective.html) |
| 5 | Macie: finding sensitive data in S3 with managed data identifiers, reading findings | 11/12/2026 | 11/12/2026 | [Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html) |
| 6 | Ran a Macie job on a test bucket and sketched an investigation flow that uses Security Lake, Detective and Macie together | 11/13/2026 | 11/13/2026 | [Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html) |
| 7 | Attended the "Enterprise AI on AWS Cloud – From AI Prototype to Production" event (09:00 – 12:00) | 11/14/2026 | 11/14/2026 | [Event 3 report](../../4-eventparticipated/4.3-event3/) |

### Week 9 Achievements:

* Understood how Security Lake converts logs to the OCSF format and stores them in S3, so different tools can read the same data.
* Enabled Security Lake and saw which log sources it collects and how subscribers access them.
* Used Detective to trace a finding back to the user, role or IP address behind it.
* Ran a Macie job and read its findings about sensitive data in my test bucket.
* Drew a flow for collecting logs, detecting anomalies and investigating them, which we used for our team's workshop topic.
* The Saturday event showed what it takes to move AI from a prototype to production, especially around security and cost.
