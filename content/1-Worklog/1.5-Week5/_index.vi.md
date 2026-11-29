---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Hiểu khác biệt giữa cơ sở dữ liệu quan hệ và NoSQL trên AWS, biết cách chọn loại phù hợp.
* Tạo, kết nối và bảo mật RDS, DynamoDB, ElastiCache qua các bài lab.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | Lý thuyết RDS và Aurora: engine, Multi-AZ, read replica, backup, parameter group | 09/10/2026 | 09/10/2026 | [RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |
| 3 | Tạo MySQL instance trên RDS, chỉ cho security group của EC2 truy cập, kết nối từ EC2 và tạo snapshot | 12/10/2026 | 12/10/2026 | [Get started with RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html) |
| 4 | DynamoDB: table, partition key và sort key, capacity mode, index | 13/10/2026 | 13/10/2026 | [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 5 | Tạo table DynamoDB, thêm và truy vấn item bằng console và CLI, sau đó thêm secondary index | 14/10/2026 | 14/10/2026 | [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/getting-started-step-1.html) |
| 6 | ElastiCache và các mô hình caching thường gặp; so sánh ba dịch vụ và xóa hết database đã tạo trong tuần | 15/10/2026 | 15/10/2026 | [ElastiCache User Guide](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html) |

### Kết quả đạt được tuần 5:

* Giải thích được khi nào dùng cơ sở dữ liệu quan hệ (RDS, Aurora) và khi nào DynamoDB hợp hơn.
* Chạy được RDS MySQL mà chỉ EC2 của mình kết nối vào được nhờ security group.
* Nắm các tùy chọn về độ sẵn sàng và backup: Multi-AZ, read replica, automated backup và snapshot.
* Tạo table DynamoDB có partition key và sort key, chạy thử put, get và query.
* Hiểu ElastiCache (Redis hoặc Memcached) đứng trước database để giảm tải cho nó như thế nào.
* Tập thói quen xóa database ngay sau mỗi bài lab, vì RDS chạy là tính tiền.
