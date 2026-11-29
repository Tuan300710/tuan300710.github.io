---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Hiểu cách phân quyền trên AWS: user, group, role và policy.
* Xem một tổ chức quản lý nhiều tài khoản và đăng nhập một lần (SSO) bằng AWS Organizations và IAM Identity Center như thế nào.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | Các khái niệm IAM (user, group, role, policy), mô hình trách nhiệm chia sẻ và nguyên tắc least privilege | 21/09/2026 | 21/09/2026 | [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| 3 | Thực hành IAM: tạo group admin và IAM user, bật MFA, viết custom policy, tạo role cho EC2 | 22/09/2026 | 22/09/2026 | [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| 4 | Đọc về AWS Organizations: OU, member account và service control policy (SCP) | 23/09/2026 | 23/09/2026 | [Organizations User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html) |
| 5 | IAM Identity Center: permission set, gán quyền cho user, đăng nhập qua access portal | 24/09/2026 | 24/09/2026 | [IAM Identity Center User Guide](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html) |
| 6 | Cấp quyền cho một user thử nghiệm qua Identity Center, xem credential report và access advisor, viết ghi chú cả tuần | 25/09/2026 | 25/09/2026 | [IAM credential report](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html) |

### Kết quả đạt được tuần 2:

* Đã phân biệt được user, group, role và hiểu vì sao cần least privilege.
* Không dùng tài khoản root cho việc hằng ngày nữa, chuyển sang IAM user admin có bật MFA.
* Viết được custom policy đầu tiên bằng JSON. Gán role cho EC2 thay vì để access key trên máy.
* Hiểu cách Organizations gom tài khoản vào OU và cách SCP đặt giới hạn quyền tối đa.
* Cấu hình permission set trong Identity Center và đăng nhập được qua access portal.
* Credential report và access advisor khá tiện để tìm ra key hoặc quyền không còn ai dùng.
