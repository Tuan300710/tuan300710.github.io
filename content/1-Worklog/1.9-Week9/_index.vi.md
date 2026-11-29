---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Tìm hiểu cách gom dữ liệu bảo mật về một nơi và điều tra sự cố.
* Thử Security Lake, Detective và Macie, liên hệ với ý tưởng đề tài của nhóm.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | Security Lake: data lake cho log bảo mật, schema OCSF, source và subscriber | 04/11/2026 | 04/11/2026 | [Security Lake User Guide](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html) |
| 3 | Bật Security Lake, thêm các nguồn log của AWS và xem dữ liệu nó lưu trong S3 | 05/11/2026 | 05/11/2026 | [Security Lake User Guide](https://docs.aws.amazon.com/security-lake/latest/userguide/what-is-security-lake.html) |
| 4 | Detective: behavior graph, entity profile; dùng để xem xét một GuardDuty finding | 06/11/2026 | 06/11/2026 | [Detective User Guide](https://docs.aws.amazon.com/detective/latest/userguide/what-is-detective.html) |
| 5 | Macie: tìm dữ liệu nhạy cảm trong S3 bằng managed data identifier, đọc finding | 09/11/2026 | 09/11/2026 | [Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html) |
| 6 | Chạy Macie job trên bucket thử nghiệm và phác thảo quy trình điều tra dùng chung Security Lake, Detective và Macie | 10/11/2026 | 10/11/2026 | [Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html) |

### Kết quả đạt được tuần 9:

* Hiểu Security Lake chuyển log về định dạng OCSF và lưu trong S3, để nhiều công cụ khác nhau đọc chung một nguồn dữ liệu.
* Bật Security Lake, biết nó thu những nguồn log nào và subscriber truy cập dữ liệu ra sao.
* Dùng Detective lần ngược từ một finding về user, role hoặc IP đứng sau nó.
* Chạy Macie job và đọc finding về dữ liệu nhạy cảm trong bucket thử nghiệm.
* Vẽ quy trình thu thập log, phát hiện bất thường và điều tra, dùng cho đề tài workshop của nhóm.
