---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Learn infrastructure as code, and how to manage a group of EC2 instances without logging in to each one.
* Practice with CloudFormation, Systems Manager and EC2 Auto Scaling.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | CloudFormation concepts: templates, stacks, parameters, outputs, change sets | 10/26/2026 | 10/26/2026 | [CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 3 | Wrote a YAML template for an S3 bucket and an EC2 instance, then created, updated and deleted the stack | 10/27/2026 | 10/27/2026 | [CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 4 | Systems Manager overview: Session Manager, Run Command, Parameter Store, Patch Manager | 10/28/2026 | 10/28/2026 | [Systems Manager User Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) |
| 5 | Connected to EC2 with Session Manager (no SSH), saved a value in Parameter Store and ran a command on several instances | 10/29/2026 | 10/29/2026 | [Systems Manager User Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) |
| 6 | EC2 Auto Scaling: launch templates, groups, scaling policies; tried a target tracking policy | 10/30/2026 | 10/30/2026 | [EC2 Auto Scaling User Guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |

### Week 7 Achievements:

* Understood the lifecycle of a CloudFormation stack and why describing infrastructure in a file is better than clicking around the console.
* Wrote my own YAML template. Deleting the stack removed every resource it created, which makes cleanup much easier.
* Connected to EC2 through Session Manager without opening port 22.
* Stored configuration in Parameter Store and used Run Command to run the same command on many instances at once.
* Created a launch template and an Auto Scaling group with a target tracking policy.
* Together these three services make infrastructure repeatable, traceable and able to scale on its own.
