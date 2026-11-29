---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Học cách bảo vệ dữ liệu và secret trên AWS.
* Thực hành KMS, Secrets Manager và Certificate Manager (ACM).

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | KMS: key, key policy, envelope encryption, rotation. Tạo customer managed key và dùng nó mã hóa một S3 bucket và một EBS volume | 11/11/2026 | 11/11/2026 | [KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| 3 | Secrets Manager: lưu trữ secret, rotation tự động, resource policy | 12/11/2026 | 12/11/2026 | [Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| 4 | Lưu thông tin đăng nhập database vào Secrets Manager và đọc ra từ Lambda function | 13/11/2026 | 13/11/2026 | [Secrets Manager User Guide](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| 5 | Tham dự sự kiện "Enterprise AI on AWS Cloud – From AI Prototype to Production" (09:00 – 12:00) | 14/11/2026 | 14/11/2026 | [Bài thu hoạch Event 3](../../4-eventparticipated/4.3-event3/) |
| 6 | ACM: public certificate, DNS validation, gia hạn. Ghi chú khi nào dùng KMS, Secrets Manager hay Parameter Store | 16/11/2026 | 16/11/2026 | [ACM User Guide](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html) |

### Kết quả đạt được tuần 10:

* Cuối cùng cũng hiểu envelope encryption: KMS bảo vệ data key, còn data key mới là thứ mã hóa dữ liệu thật.
* Phân biệt được AWS managed key và customer managed key. Tự viết key policy và dùng key đó cho S3, EBS.
* Lambda function của mình giờ lấy thông tin đăng nhập database từ Secrets Manager, không còn mật khẩu trong code.
* Hiểu rotation tự động hoạt động thế nào và cách giới hạn người được đọc secret bằng IAM.
* Yêu cầu public certificate trên ACM bằng DNS validation.
* Biết chọn KMS, Secrets Manager hay Parameter Store tùy thứ cần bảo vệ.
* Sự kiện hôm thứ 7 cho thấy đưa AI từ prototype lên production cần chú ý những gì, nhất là bảo mật và chi phí.
