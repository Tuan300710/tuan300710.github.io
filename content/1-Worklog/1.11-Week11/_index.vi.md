---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Học cách bảo vệ ứng dụng web và quản lý đăng nhập người dùng trên AWS.
* Thực hành AWS WAF & Shield, Firewall Manager và Amazon Cognito.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | AWS WAF: web ACL, managed rule group, rate-based rule. Đọc thêm về Shield Standard so với Advanced | 17/11/2026 | 17/11/2026 | [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) |
| 3 | Tạo web ACL với managed rule và rate-based rule, xem sampled request. Đọc về Firewall Manager | 18/11/2026 | 18/11/2026 | [Firewall Manager Guide](https://docs.aws.amazon.com/waf/latest/developerguide/fwm-chapter.html) |
| 4 | Cognito: user pool, identity pool, token, hosted sign-in | 19/11/2026 | 19/11/2026 | [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) |
| 5 | Tạo Cognito user pool và đăng nhập qua hosted UI, sau đó vẽ các lớp phòng thủ cho một ứng dụng web | 20/11/2026 | 20/11/2026 | [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) |
| 6 | Tham dự sự kiện "AWS Student Community Day Vietnam 2026" (buổi sáng) | 21/11/2026 | 21/11/2026 | [Bài thu hoạch Event 4](../../4-eventparticipated/4.4-event4/) |

### Kết quả đạt được tuần 11:

* Hiểu WAF lọc HTTP request như thế nào và Shield chống DDoS ra sao.
* Tạo web ACL với managed rule group và rate-based rule, sau đó xem request nào bị chặn, request nào được cho qua.
* Firewall Manager dùng khi cần áp cùng một bộ luật bảo mật cho nhiều tài khoản.
* Tạo Cognito user pool, thử đăng ký và đăng nhập. Điểm cần nhớ: user pool lo việc đăng nhập, identity pool cấp AWS credential.
* Vẽ mô hình bảo mật nhiều lớp cho ứng dụng web: IAM, WAF, Cognito, KMS và log, mỗi thứ lo một lớp.
* Sự kiện AWS Student Community Day hôm thứ 7 với phần chia sẻ về bảo mật cloud doanh nghiệp và các bạn diễn giả sinh viên cho mình thêm ý tưởng để rà soát và thuyết trình dự án LogSentinel.
