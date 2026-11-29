---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Tìm hiểu các lựa chọn compute ngoài EC2: serverless function, hosting đơn giản và nền tảng ứng dụng được quản lý.
* Triển khai thử một ứng dụng nhỏ với Lambda, Lightsail và Elastic Beanstalk để so sánh thực tế.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | Cách Lambda hoạt động: mô hình thực thi, trigger, memory và timeout, execution role, cách tính giá | 05/10/2026 | 05/10/2026 | [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |
| 3 | Viết một function Python nhỏ, chạy thử, gắn vào sự kiện upload lên S3 rồi kiểm tra log | 06/10/2026 | 06/10/2026 | [Lambda S3 trigger tutorial](https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html) |
| 4 | Đọc về Lightsail (instance, blueprint, static IP, firewall) và Elastic Beanstalk (application, environment, deployment policy) | 07/10/2026 | 07/10/2026 | [Lightsail User Guide](https://docs.aws.amazon.com/lightsail/latest/userguide/what-is-amazon-lightsail.html), [Elastic Beanstalk Developer Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) |
| 5 | Triển khai web app mẫu trên cả Lightsail và Elastic Beanstalk, sau đó so sánh EC2, Lambda, Lightsail và Beanstalk | 08/10/2026 | 08/10/2026 | [Elastic Beanstalk Developer Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) |

### Kết quả đạt được tuần 4:

* Hiểu khi nào nên dùng Lambda thay cho EC2: các tác vụ ngắn, chạy theo sự kiện, không muốn tự quản lý server.
* Tạo Lambda function với execution role riêng, chỉnh memory, timeout và biến môi trường.
* Giờ cứ upload file lên S3 là function tự chạy, kết quả xem được trong log.
* Tạo Lightsail instance, gắn static IP và đặt firewall. Đây là lựa chọn đơn giản nhất cho một website nhỏ.
* Deploy app mẫu bằng Elastic Beanstalk và thấy nó tự lo environment, deployment policy.
* So sánh nhanh theo cách mình hiểu: EC2 kiểm soát nhiều nhất, Lightsail dễ dùng nhất, Beanstalk deploy hộ ứng dụng, còn Lambda không cần server nhưng bị giới hạn thời gian chạy và bộ nhớ.
