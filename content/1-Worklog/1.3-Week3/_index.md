---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Go through the AWS storage services and know which one fits which situation.
* Practice storing, protecting and archiving data with S3, S3 Glacier and EFS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | S3 fundamentals: buckets, objects, storage classes, bucket policies, Block Public Access | 09/28/2026 | 09/28/2026 | [S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 3 | Morning at the "AWS Cloud and AI Day Hanoi" event. In the afternoon: created a bucket, uploaded files from the console and the CLI, turned on versioning and default encryption | 09/29/2026 | 09/29/2026 | [Event 1 report](../../4-eventparticipated/4.1-event1/), [Get started with S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html) |
| 4 | More S3: lifecycle rules, static website hosting, presigned URLs | 09/30/2026 | 09/30/2026 | [S3 lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| 5 | S3 Glacier storage classes and retrieval options; added a lifecycle rule that moves objects to Glacier | 10/01/2026 | 10/01/2026 | [S3 Glacier Developer Guide](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html) |
| 6 | Morning at the "Navigating the Future of Cloud & AI in Vietnam" event. In the afternoon: created an EFS file system, mounted it on EC2 over NFS and compared S3, EBS and EFS | 10/02/2026 | 10/02/2026 | [Event 2 report](../../4-eventparticipated/4.2-event2/), [EFS User Guide](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html) |

### Week 3 Achievements:

* Know the main S3 storage classes (Standard, Standard-IA, Intelligent-Tiering) and the Glacier retrieval tiers, and roughly when each one is worth it.
* My test bucket has Block Public Access, versioning, default encryption and a bucket policy, which feels like a sensible baseline for any bucket.
* Comfortable uploading and managing objects from both the console and the CLI.
* Lifecycle rules take care of moving old data to Glacier and deleting it later, so nothing has to be done by hand.
* Hosted a static website on S3 and shared a private file with a presigned URL.
* Mounted EFS on EC2. My short version: S3 for objects, EBS as the disk of one instance, EFS when several instances need to share files.
* The two events this week showed how companies in Vietnam are actually using cloud and AI, which was a nice change from studying on my own.
