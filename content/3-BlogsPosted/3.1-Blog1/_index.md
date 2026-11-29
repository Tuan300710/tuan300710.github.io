---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---
# PII GUARD: AUTOMATICALLY DETECT AND QUARANTINE PERSONAL DATA WITH AMAZON MACIE

**Customers upload their ID cards to S3 – do you know which bucket those files are sitting in?**

A sales employee exports a customer list with national ID (CCCD) numbers to an Excel file and uploads it to a shared S3 bucket to send to a partner. Six months later, the file is still there and nobody remembers it. According to Viettel Cyber Security's Q3/2025 report, as reported by VOV, Vietnam recorded nearly 6.5 million leaked records, up 64% from the previous quarter.

PII Guard is a solution in which every file containing personal data is automatically detected, moved to a safe place, and reported to the right person right away. It is built on AWS with Amazon Macie, Amazon EventBridge and AWS Lambda. Instead of asking "which bucket is public?", PII Guard answers "which files contain personal data, and are they where they should be?".

Key points:

* **The problem:** Personal data is scattered across many buckets, copied for processing, then forgotten. MITRE ATT&CK describes collecting data from S3 as technique T1530 (Data from Cloud Storage) – a single bucket accidentally made public is enough to leak data.
* **Legal context:** Vietnam's Personal Data Protection Law No. 91/2025/QH15 takes effect on 01/01/2026, together with Decree 356/2025/ND-CP replacing Decree 13/2023/ND-CP. Organizations face fines of up to VND 3 billion, and cross-border data transfer violations can reach 5% of the previous year's revenue.
* **Architecture:** An upload bucket, a detection and response pipeline, and a quarantine bucket:
  * **Amazon S3:** the upload bucket receives files from the application; the quarantine bucket holds files containing personal data.
  * **Amazon Macie:** scans object content with managed and custom data identifiers.
  * **Amazon EventBridge:** receives Macie findings as events and filters them with a rule.
  * **AWS Lambda:** reads the bucket name and key from the event and moves the file to the quarantine bucket.
  * **AWS KMS:** encrypts the quarantine bucket with a dedicated key.
  * **Amazon SNS:** emails the data owner when a file is quarantined.
* **Custom data identifiers:** Define your own regex for local data patterns such as CCCD numbers, with keywords and ignore words (e.g. 12 consecutive digits near the word "CCCD" or "căn cước"). Each job supports up to 30 custom data identifiers, complementing the built-in managed data identifiers.
* **Workflow:** A Scheduled discovery job runs daily on the upload bucket (after the first run, it only analyzes new or modified objects). When sensitive data is found, Macie publishes a finding to EventBridge (source `aws.macie`, detail-type `Macie Finding`, with the bucket and key in `resourcesAffected`). An EventBridge rule invokes Lambda, which copies the object to the quarantine bucket, deletes the original, and publishes a notification to SNS.
* **Securing the quarantine bucket:** Block public access, encrypt with a dedicated KMS key, and allow very few readers. The Lambda IAM role is limited to: reading and deleting objects in the upload bucket, writing objects to the quarantine bucket, and publishing to a single SNS topic.
* **Alert content:** Include only the bucket name, file name and data type – never the sensitive data itself, otherwise the alert email becomes a new leak.
* **Audit trail:** Macie findings record which file contains what and which job detected it. Job configurations cannot be edited after creation, keeping an immutable history. Sensitive data findings are not sent to Security Hub by default and must be enabled for centralized viewing.

Limitations to consider:

* Macie does not analyze images, audio or video – photos of ID cards in JPG/PNG will not be detected.
* Detection is not real-time: scheduled jobs run at most daily.
* Macie skips objects in S3 Glacier Deep Archive, S3 Express One Zone and directory buckets.
* Pricing in US East: USD 1 per GB scanned, plus USD 0.10 per bucket per month. Jobs cannot be edited, so a misconfiguration means creating a new job.
* An overly broad regex will quarantine the wrong files and break applications – define clearly who may restore files and when.
* This is a technical tool, not a compliance certificate; legal obligations still need review by legal experts.

PII Guard is especially suitable for companies receiving customer documents via S3 in PDF, Word, Excel or CSV format. Protecting personal data is not just about locking the door tightly – it is also about knowing what is inside the house.

### Images

![PII Guard architecture on AWS](/images/3-BlogsPosted/3.1-Blog1/pii-guard-architecture.png)

### Link

* Post: [PII Guard – Automatically detect and quarantine personal data with Amazon Macie](https://www.facebook.com/share/p/19nZ97n4gD/)
* References:
  * [Amazon Macie User Guide – Supported storage classes and formats](https://docs.aws.amazon.com/macie/latest/user/discovery-supported-storage.html)
  * [Amazon Macie User Guide – Creating a sensitive data discovery job](https://docs.aws.amazon.com/macie/latest/user/discovery-jobs-create.html)
  * [Amazon Macie Pricing](https://aws.amazon.com/macie/pricing/)
  * [LuatVietnam – Latest Personal Data Protection Law and guiding documents](https://luatvietnam.vn/tin-van-ban-moi/da-co-luat-bao-ve-du-lieu-ca-nhan-2025-so-91-2025-qh15-186-102925-article.html)

### Guide

1. Enable Amazon Macie in the Region containing the buckets to monitor.
2. Create custom data identifiers for CCCD and phone numbers, and test them with sample data first.
3. Create the quarantine bucket: block public access, encrypt with a dedicated KMS key, and restrict readers.
4. Create a Scheduled discovery job running daily on the upload bucket, selecting both managed and custom data identifiers.
5. Create the SNS topic, the quarantine Lambda function, and the EventBridge rule for Macie events.
6. Test with sample files in alert-only mode before enabling automatic quarantine.
