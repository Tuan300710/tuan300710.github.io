---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Nắm các dịch vụ lưu trữ của AWS và biết dịch vụ nào hợp với tình huống nào.
* Thực hành lưu trữ, bảo vệ và lưu trữ dài hạn dữ liệu với S3, S3 Glacier và EFS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | Kiến thức nền về S3: bucket, object, storage class, bucket policy, Block Public Access | 28/09/2026 | 28/09/2026 | [S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 3 | Sáng đi sự kiện "AWS Cloud and AI Day Hanoi". Chiều về tạo bucket, upload file bằng console và CLI, bật versioning và mã hóa mặc định | 29/09/2026 | 29/09/2026 | [Bài thu hoạch Event 1](../../4-eventparticipated/4.1-event1/), [Get started with S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html) |
| 4 | Làm tiếp S3: lifecycle rule, static website hosting, presigned URL | 30/09/2026 | 30/09/2026 | [S3 lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| 5 | Các storage class của S3 Glacier và tùy chọn truy xuất; thêm lifecycle rule tự chuyển object sang Glacier | 01/10/2026 | 01/10/2026 | [S3 Glacier Developer Guide](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html) |
| 6 | Sáng đi sự kiện "Navigating the Future of Cloud & AI in Vietnam". Chiều tạo EFS file system, mount vào EC2 qua NFS và so sánh S3, EBS, EFS | 02/10/2026 | 02/10/2026 | [Bài thu hoạch Event 2](../../4-eventparticipated/4.2-event2/), [EFS User Guide](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html) |

### Kết quả đạt được tuần 3:

* Biết các storage class chính của S3 (Standard, Standard-IA, Intelligent-Tiering) và các mức truy xuất của Glacier, cũng như khi nào dùng loại nào cho đáng.
* Bucket thử nghiệm của mình đã bật Block Public Access, versioning, mã hóa mặc định và có bucket policy. Mình nghĩ đây nên là cấu hình tối thiểu cho mọi bucket.
* Upload và quản lý object bằng cả console lẫn CLI đều đã quen.
* Lifecycle rule tự chuyển dữ liệu cũ sang Glacier rồi xóa khi hết hạn, không cần làm tay.
* Host được static website trên S3 và chia sẻ file riêng tư bằng presigned URL.
* Mount được EFS vào EC2. Tóm lại theo cách hiểu của mình: S3 để lưu object, EBS là ổ đĩa của một instance, còn EFS dùng khi nhiều instance cần chung một thư mục.
* Hai sự kiện trong tuần cho mình thấy các doanh nghiệp Việt Nam đang dùng cloud và AI thực tế ra sao, đổi gió so với việc tự học.
