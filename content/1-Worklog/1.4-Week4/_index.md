---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Look at compute options beyond EC2: serverless functions, simple hosting and managed application platforms.
* Deploy something small with Lambda, Lightsail and Elastic Beanstalk to compare them in practice.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | How Lambda works: execution model, triggers, memory and timeout, execution role, pricing | 10/05/2026 | 10/05/2026 | [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 3 | Wrote a small Python function, tested it, hooked it to an S3 upload event and checked the logs | 10/06/2026 | 10/06/2026 | [Lambda S3 trigger tutorial](https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html) |
| 4 | Read about Lightsail (instances, blueprints, static IP, firewall) and Elastic Beanstalk (applications, environments, deployment policies) | 10/07/2026 | 10/07/2026 | [Lightsail User Guide](https://docs.aws.amazon.com/lightsail/latest/userguide/what-is-amazon-lightsail.html), [Elastic Beanstalk Developer Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) |
| 5 | Deployed a sample web app on both Lightsail and Elastic Beanstalk, then compared EC2, Lambda, Lightsail and Beanstalk | 10/08/2026 | 10/09/2026 | [Elastic Beanstalk Developer Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) |

### Week 4 Achievements:

* Understood when Lambda makes more sense than EC2: short, event-driven tasks where you do not want to manage a server.
* Created Lambda functions with their own execution role and tuned memory, timeout and environment variables.
* An S3 upload now triggers my function, and the result shows up in the logs.
* Launched a Lightsail instance with a static IP and its own firewall rules. It is the simplest option for a small site.
* Deployed the sample app with Elastic Beanstalk and saw how it handles environments and deployment policies for you.
* My rough comparison: EC2 gives the most control, Lightsail is the simplest, Beanstalk deploys the app for you, and Lambda needs no server at all but has time and memory limits.
