---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Understand the difference between relational and NoSQL databases on AWS and how to choose between them.
* Create, connect to and secure RDS, DynamoDB and ElastiCache in a lab.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | RDS and Aurora theory: engines, Multi-AZ, read replicas, backups, parameter groups | 10/12/2026 | 10/12/2026 | [RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| 3 | Launched a MySQL instance on RDS, allowed only my EC2 security group to reach it, connected from EC2 and took a snapshot | 10/13/2026 | 10/13/2026 | [Get started with RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html) |
| 4 | DynamoDB: tables, partition and sort keys, capacity modes, indexes | 10/14/2026 | 10/14/2026 | [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 5 | Created a DynamoDB table, added and queried items from the console and the CLI, then added a secondary index | 10/15/2026 | 10/15/2026 | [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/getting-started-step-1.html) |
| 6 | ElastiCache and common caching patterns; compared the three services and deleted all databases from the week | 10/16/2026 | 10/16/2026 | [ElastiCache User Guide](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) |

### Week 5 Achievements:

* Can explain when to use a relational database (RDS, Aurora) and when DynamoDB is the better fit.
* Got an RDS MySQL instance running that only my EC2 instance can reach through the security group.
* Know the main options for availability and backup: Multi-AZ, read replicas, automated backups and snapshots.
* Built a DynamoDB table with a partition key and a sort key, and ran put, get and query on it.
* Understood how ElastiCache (Redis or Memcached) sits in front of a database to reduce its load.
* Made it a habit to delete databases right after each lab, since RDS keeps charging while it runs.
