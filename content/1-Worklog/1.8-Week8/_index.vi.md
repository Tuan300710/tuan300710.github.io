---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Tìm hiểu cách AWS phát hiện mối đe dọa, lỗ hổng và cấu hình sai.
* Thực hành GuardDuty, Inspector và Security Hub, nhóm dịch vụ sát với đề tài bảo mật của nhóm.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | GuardDuty: nguồn dữ liệu, loại finding, mức độ nghiêm trọng. Bật GuardDuty và tạo sample finding | 29/10/2026 | 29/10/2026 | [GuardDuty User Guide](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) |
| 3 | Amazon Inspector: quét EC2, ECR và Lambda, finding về lỗ hổng và risk score | 30/10/2026 | 30/10/2026 | [Inspector User Guide](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html) |
| 4 | Security Hub: tổng hợp finding, security standard và security score; bật Security Hub trong tài khoản | 02/11/2026 | 02/11/2026 | [Security Hub User Guide](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) |
| 5 | Đẩy finding của GuardDuty và Inspector vào Security Hub, rồi dựng cảnh báo bằng EventBridge và SNS | 03/11/2026 | 03/11/2026 | [Security Hub User Guide](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) |

### Kết quả đạt được tuần 8:

* Hiểu GuardDuty phân tích CloudTrail, VPC Flow Logs và DNS log để phát hiện bất thường, không cần cài agent.
* Tạo sample finding và biết cách đọc loại finding, mức độ nghiêm trọng.
* Chạy quét bằng Inspector và hiểu cách lỗ hổng được chấm điểm.
* Security Hub gom finding của nhiều dịch vụ về một chỗ, không phải mở từng dịch vụ ra xem.
* Dựng được luồng cảnh báo đơn giản: finding → EventBridge → SNS → email. Luồng này khá giống thứ đề tài của nhóm cần.
