---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---
# [AWS TROUBLESHOOTING] 3 REASONS S3 RETURNS "ACCESS DENIED" EVEN WHEN YOUR IAM POLICY ALLOWS IT

**You attached a policy that allows `s3:GetObject` – so why "AccessDenied"?**

You attach a policy allowing `s3:GetObject` to an IAM user, run `aws s3 cp` to download a file, and still get "An error occurred (AccessDenied)". This is probably an error everyone learning AWS has hit at least once.

The reason is that the IAM policy is only one of several layers AWS evaluates. According to the IAM documentation, a request is allowed only when there is at least one Allow, and a single Deny in any policy overrides every Allow.

Below are 3 common reasons S3 still denies a request that the IAM policy allows, and how to fix each one:

**1. The bucket policy contains a Deny statement**

Many buckets come with protective Deny statements: access only over HTTPS (`aws:SecureTransport`), only through a specific VPC endpoint (`aws:SourceVpce`), or only from a specific IP range (`aws:SourceIp`). A request that does not meet the condition is blocked, even if the IAM policy allows it. The S3 documentation also notes that an Allow in a bucket policy only applies to objects owned by the bucket-owner account, while a Deny applies to all objects.

How to fix:

* View the bucket policy: `aws s3api get-bucket-policy --bucket bucket-name`
* Look for `"Effect": "Deny"` statements and read the `Condition` carefully: does your request go over HTTPS, from the right IP, through the right VPC endpoint?
* Fix the condition or add an exception for the specific role that needs access. Do not delete the whole Deny statement – it is usually there for a reason.

**2. The object is encrypted with a KMS key you are not allowed to use**

For objects encrypted with SSE-KMS, `s3:GetObject` alone is not enough. Downloading also requires `kms:Decrypt`, uploading requires `kms:GenerateDataKey`, and multipart upload requires both. This is a very common mistake because people tend to look only at S3 permissions and forget about KMS.

How to fix:

* Check which key encrypts the object: `aws s3api head-object --bucket bucket-name --key file-name`, then look at the `SSEKMSKeyId` field.
* Add `kms:Decrypt` (for reads) or `kms:GenerateDataKey` (for writes) to the IAM policy, with the key's full ARN as the `Resource`.
* If you use a customer managed key, check the key policy too. To share objects with another account you must use a customer managed key, because the default `aws/s3` key cannot be shared across accounts.

**3. Blocked by a layer above the IAM policy**

Some policy types do not grant permissions; they only set maximum limits: service control policies (SCPs) and resource control policies (RCPs) in AWS Organizations, permissions boundaries attached to a user or role, and VPC endpoint policies when S3 is accessed through a VPC endpoint. No matter how much the IAM policy allows, it cannot go beyond these limits.

How to fix:

* Check whether the user or role has a permissions boundary. The effective permissions are the intersection of the IAM policy and the boundary.
* If the account belongs to AWS Organizations, ask the administrator to check the SCPs and RCPs applied to that account.
* If the application runs in a VPC and goes through a VPC endpoint, check that the endpoint policy allows that bucket and action.

**💡 How to find the real cause without guessing**

Since August 2024, S3 403 errors state which type of policy blocked the request, and this was later extended to requests within the same AWS Organization. For example: "...is not authorized to perform: s3:GetObject... with an explicit deny in a resource-based policy". Reading this, you know right away to open the bucket policy instead of tweaking the IAM policy blindly.

A few things to know about these detailed messages:

* They only appear for requests from the same account or the same organization. Requests from accounts outside the organization get a generic "Access Denied".
* They do not appear when the request is blocked by a VPC endpoint policy, so if you see a generic error inside a VPC, suspect the endpoint policy first.
* If there are several reasons at once, the message names only one. Fixing one issue may reveal the next.

There are also three tools worth using:

* `aws sts get-caller-identity`: confirm which user or role you are running commands as. Quite often "Access Denied" is just the wrong profile.
* AWS CloudTrail: the same denial reason is also recorded in the logs.
* IAM Policy Simulator: test a policy before applying it for real.

Next time you hit Access Denied, do not rush to add `s3:*` to the IAM policy. Read the error message first, then check the bucket policy, the KMS key and the limiting layers above, in that order. This fixes the right place and avoids granting anyone excess permissions.

### Images

![Policy layers that can make S3 return 403 AccessDenied](/images/3-BlogsPosted/3.3-Blog3/s3-access-denied-layers.png)

### Link

* Post: [[AWS TROUBLESHOOTING] 3 reasons S3 returns "Access Denied" even when your IAM policy allows it](https://www.facebook.com/share/p/14zw9LrEi9W/)
* References:
  * [Amazon S3 User Guide – Troubleshoot access denied (403 Forbidden) errors in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-403-errors.html)
  * [IAM User Guide – Policy evaluation for requests within a single account](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-basics.html)
  * [Amazon S3 User Guide – Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)
  * [AWS – Amazon S3 adds additional context to HTTP 403 Access Denied error messages](https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-s3-http-403-access-denied-error-messages)

### Guide

1. Run `aws sts get-caller-identity` to make sure you are using the right user or role.
2. Read the 403 error message carefully to see which policy type is blocking the request.
3. Check the bucket policy for Deny statements and their conditions.
4. Use `aws s3api head-object` to see whether the object uses SSE-KMS, then check `kms:Decrypt` / `kms:GenerateDataKey` permissions and the key policy.
5. Check permissions boundaries, SCPs/RCPs and the VPC endpoint policy.
6. Look up CloudTrail and use the IAM Policy Simulator to confirm before changing real policies.
