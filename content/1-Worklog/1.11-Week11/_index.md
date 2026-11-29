---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Protect a web application and manage user sign-in with WAF & Shield, Firewall Manager and Cognito.
* Keep AWS costs under control and review an architecture against best practices, then wrap up the internship.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | AWS WAF (web ACLs, managed rule groups, rate-based rules) and Shield Standard vs Advanced. Built a web ACL with managed rules and a rate-based rule and checked the sampled requests | 11/23/2026 | 11/23/2026 | [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) |
| 3 | Read about Firewall Manager. Cognito: user pools, identity pools, tokens; created a user pool and signed in through the hosted UI | 11/24/2026 | 11/24/2026 | [Firewall Manager Guide](https://docs.aws.amazon.com/waf/latest/developerguide/fwm-chapter.html), [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) |
| 4 | Billing and Cost Management: Cost Explorer, Budgets, cost allocation tags. Set up a monthly budget with email alerts and checked my spending | 11/25/2026 | 11/25/2026 | [Billing User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html) |
| 5 | Trusted Advisor checks and the Well-Architected Framework. Created a workload in the Well-Architected Tool and went through the security questions | 11/26/2026 | 11/26/2026 | [Trusted Advisor Guide](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html), [Well-Architected Tool Guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html) |
| 6 | Last day: reviewed the 11 weeks, deleted all remaining test resources and finished the worklog | 11/27/2026 | 11/27/2026 | [Well-Architected Tool Guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html) |

### Week 11 Achievements:

* Understood how WAF filters HTTP requests and how Shield protects against DDoS attacks.
* Built a web ACL with managed rule groups and a rate-based rule, then checked which requests were blocked and which were allowed.
* Firewall Manager is what you use to apply the same security rules across many accounts.
* Created a Cognito user pool and tested sign-up and sign-in. The key point: user pools handle login, identity pools hand out AWS credentials.
* Set up a monthly budget with email alerts and used Cost Explorer and tags to see where the money goes.
* Went through Trusted Advisor checks and reviewed a workload against the Security pillar in the Well-Architected Tool.
* Finished the 11-week path, from basic compute and storage to identity, monitoring, security and cost. Cleaned up all test resources so nothing keeps charging after the internship.
