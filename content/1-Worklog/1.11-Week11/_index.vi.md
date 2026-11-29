---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Bảo vệ ứng dụng web và quản lý đăng nhập người dùng với WAF & Shield, Firewall Manager và Cognito.
* Kiểm soát chi phí AWS, đánh giá kiến trúc theo best practice và tổng kết kỳ thực tập.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | AWS WAF (web ACL, managed rule group, rate-based rule) và Shield Standard so với Advanced. Tạo web ACL với managed rule và rate-based rule, xem sampled request | 23/11/2026 | 23/11/2026 | [AWS WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) |
| 3 | Đọc về Firewall Manager. Cognito: user pool, identity pool, token; tạo user pool và đăng nhập qua hosted UI | 24/11/2026 | 24/11/2026 | [Firewall Manager Guide](https://docs.aws.amazon.com/waf/latest/developerguide/fwm-chapter.html), [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) |
| 4 | Billing and Cost Management: Cost Explorer, Budgets, cost allocation tag. Đặt budget hằng tháng có cảnh báo email và xem lại chi phí của mình | 25/11/2026 | 25/11/2026 | [Billing User Guide](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html) |
| 5 | Các nhóm kiểm tra của Trusted Advisor và Well-Architected Framework. Tạo workload trong Well-Architected Tool và trả lời phần câu hỏi bảo mật | 26/11/2026 | 26/11/2026 | [Trusted Advisor Guide](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html), [Well-Architected Tool Guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html) |
| 6 | Ngày cuối: ôn lại 11 tuần, xóa hết tài nguyên thử nghiệm còn sót và hoàn thiện worklog | 27/11/2026 | 27/11/2026 | [Well-Architected Tool Guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html) |

### Kết quả đạt được tuần 11:

* Hiểu WAF lọc HTTP request như thế nào và Shield chống DDoS ra sao.
* Tạo web ACL với managed rule group và rate-based rule, sau đó xem request nào bị chặn, request nào được cho qua.
* Firewall Manager dùng khi cần áp cùng một bộ luật bảo mật cho nhiều tài khoản.
* Tạo Cognito user pool, thử đăng ký và đăng nhập. Điểm cần nhớ: user pool lo việc đăng nhập, identity pool cấp AWS credential.
* Đặt budget hằng tháng có cảnh báo email, dùng Cost Explorer và tag để biết tiền đang tiêu vào đâu.
* Xem các kiểm tra của Trusted Advisor và đánh giá một workload theo trụ cột Security trong Well-Architected Tool.
* Hoàn thành lộ trình 11 tuần, từ compute, storage cơ bản đến định danh, giám sát, bảo mật và chi phí. Dọn sạch tài nguyên thử nghiệm để không còn gì bị tính phí sau kỳ thực tập.
