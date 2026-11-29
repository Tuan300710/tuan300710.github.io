---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Get familiar with the monitoring side of AWS: tracking metrics, seeing who called which API, and following configuration changes.
* Practice with CloudWatch, CloudTrail and Config, since our team project is built around logs and alerts.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | CloudWatch basics (metrics, logs, alarms, dashboards). Set up a CPU alarm on an EC2 instance that sends an email through SNS | 10/19/2026 | 10/19/2026 | [CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [Alarm that sends email](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ConsoleAlarms.html) |
| 3 | Read about CloudTrail: management events, trails, event history. Created a trail that writes logs to an S3 bucket | 10/20/2026 | 10/20/2026 | [CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |
| 4 | AWS Config: configuration items, rules and compliance. Turned it on and added a few managed rules | 10/21/2026 | 10/21/2026 | [AWS Config Developer Guide](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html) |
| 5 | Small exercise: traced an IAM change with CloudTrail and CloudWatch Logs Insights, then wrote notes comparing the three services | 10/22/2026 | 10/23/2026 | [Analyzing log data with Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html) |

### Week 6 Achievements:

* Now clear on which service does what: CloudWatch for metrics, logs and alarms; CloudTrail for "who called which API"; Config for how a resource's configuration changed over time.
* Set up a CPU alarm with SNS email notification, plus a small dashboard for the EC2 instance.
* My CloudTrail trail stores logs in S3. For quick lookups, though, the event history in the console is faster.
* With Config and managed rules, it is easy to see which resources break a rule.
* Logs Insights let me find who changed a resource and when, much faster than reading raw log files. This is the foundation for the log pipeline in our team project.
