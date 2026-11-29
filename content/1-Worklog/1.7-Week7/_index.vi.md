---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Học infrastructure as code và cách quản lý cả nhóm EC2 mà không phải đăng nhập vào từng máy.
* Thực hành CloudFormation, Systems Manager và EC2 Auto Scaling.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | Các khái niệm CloudFormation: template, stack, parameter, output, change set | 22/10/2026 | 22/10/2026 | [CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 3 | Viết template YAML cho một S3 bucket và một EC2 instance, rồi tạo, cập nhật và xóa stack | 23/10/2026 | 23/10/2026 | [CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| 4 | Tổng quan Systems Manager: Session Manager, Run Command, Parameter Store, Patch Manager | 26/10/2026 | 26/10/2026 | [Systems Manager User Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) |
| 5 | Kết nối EC2 bằng Session Manager (không cần SSH), lưu một giá trị vào Parameter Store và chạy lệnh trên nhiều instance | 27/10/2026 | 27/10/2026 | [Systems Manager User Guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) |
| 6 | EC2 Auto Scaling: launch template, Auto Scaling group, scaling policy; thử target tracking policy | 28/10/2026 | 28/10/2026 | [EC2 Auto Scaling User Guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |

### Kết quả đạt được tuần 7:

* Hiểu vòng đời của một CloudFormation stack và vì sao mô tả hạ tầng bằng file thì tốt hơn bấm tay trên console.
* Tự viết được template YAML. Xóa stack là mọi tài nguyên nó tạo ra cũng bị xóa theo, dọn dẹp nhẹ hẳn.
* Vào được EC2 qua Session Manager mà không cần mở port 22.
* Lưu cấu hình vào Parameter Store và dùng Run Command để chạy cùng một lệnh trên nhiều instance một lúc.
* Tạo launch template và Auto Scaling group với target tracking policy.
* Ba dịch vụ này kết hợp lại giúp hạ tầng lặp lại được, dễ truy vết và tự co giãn.
