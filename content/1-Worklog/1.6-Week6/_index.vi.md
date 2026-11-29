---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Làm quen với mảng giám sát trên AWS: theo dõi metric, biết ai đã gọi API nào và lần theo các thay đổi cấu hình.
* Thực hành CloudWatch, CloudTrail và Config, vì đề tài của nhóm xoay quanh log và cảnh báo.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | Học CloudWatch cơ bản (metric, log, alarm, dashboard). Tạo alarm CPU cho EC2, gửi email qua SNS khi vượt ngưỡng | 16/10/2026 | 16/10/2026 | [CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html), [Alarm that sends email](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ConsoleAlarms.html) |
| 3 | Đọc về CloudTrail: management event, trail, event history. Tạo một trail ghi log về S3 bucket | 19/10/2026 | 19/10/2026 | [CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |
| 4 | Tìm hiểu AWS Config: configuration item, rule, compliance. Bật Config và thêm vài managed rule | 20/10/2026 | 20/10/2026 | [AWS Config Developer Guide](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html) |
| 5 | Bài tập nhỏ: lần lại một thay đổi IAM bằng CloudTrail và CloudWatch Logs Insights, sau đó ghi chú so sánh ba dịch vụ | 21/10/2026 | 21/10/2026 | [Analyzing log data with Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html) |

### Kết quả đạt được tuần 6:

* Phân biệt rõ được ba dịch vụ: CloudWatch lo metric, log và alarm; CloudTrail trả lời câu hỏi "ai gọi API nào"; còn Config cho biết cấu hình của tài nguyên thay đổi ra sao theo thời gian.
* Tạo được alarm CPU kèm email qua SNS và một dashboard nhỏ cho EC2.
* Trail của mình lưu log vào S3, nhưng nếu chỉ cần tra nhanh thì xem event history trên console tiện hơn.
* Dùng Config với managed rule thì thấy ngay tài nguyên nào đang vi phạm.
* Logs Insights giúp tìm ra ai đã sửa tài nguyên và lúc nào, nhanh hơn nhiều so với đọc log thô. Đây cũng là nền tảng cho phần thu thập log trong đề tài của nhóm.
