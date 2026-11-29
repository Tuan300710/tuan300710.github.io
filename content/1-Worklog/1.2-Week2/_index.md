---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Learn how access works on AWS: users, groups, roles and policies.
* See how a company manages many accounts and single sign-on with AWS Organizations and IAM Identity Center.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | IAM concepts (users, groups, roles, policies), the shared responsibility model and least privilege | 09/21/2026 | 09/21/2026 | [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| 3 | IAM hands-on: admin group and IAM user, MFA, a custom policy, and a role for EC2 | 09/22/2026 | 09/22/2026 | [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| 4 | Read about AWS Organizations: OUs, member accounts and service control policies (SCPs) | 09/23/2026 | 09/23/2026 | [Organizations User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html) |
| 5 | IAM Identity Center: permission sets, assigning users, signing in through the access portal | 09/24/2026 | 09/24/2026 | [IAM Identity Center User Guide](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html) |
| 6 | Gave a test user access through Identity Center, looked at the credential report and access advisor, wrote up notes for the week | 09/25/2026 | 09/25/2026 | [IAM credential report](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html) |

### Week 2 Achievements:

* The difference between users, groups and roles makes sense to me now, and so does why least privilege matters.
* Stopped using the root account for daily work: I now sign in with an IAM admin user that has MFA enabled.
* Wrote my first custom policy in JSON. Gave EC2 a role instead of putting access keys on the instance.
* Understood how Organizations groups accounts into OUs and how SCPs set the upper limit of permissions.
* Set up a permission set in Identity Center and signed in through the access portal.
* The credential report and access advisor are handy for spotting keys and permissions that nobody uses anymore.
