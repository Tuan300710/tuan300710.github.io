---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Tại đây sẽ là phần liệt kê, giới thiệu các blogs mà các bạn đã đăng trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

###  [Blog 1 - PII GUARD: TỰ PHÁT HIỆN VÀ CÁCH LY DỮ LIỆU CÁ NHÂN VỚI AMAZON MACIE](3.1-Blog1/)
Blog này giới thiệu PII Guard, giải pháp tự động tìm các file chứa dữ liệu cá nhân (như số CCCD) trong Amazon S3 và chuyển chúng sang nơi an toàn. Amazon Macie quét bucket bằng managed và custom data identifier, Amazon EventBridge chuyển finding tới AWS Lambda để di chuyển file sang bucket cách ly được mã hóa bằng KMS, và Amazon SNS báo cho chủ sở hữu dữ liệu – giúp tổ chức chuẩn bị cho Luật Bảo vệ dữ liệu cá nhân có hiệu lực từ 01/01/2026.

###  [Blog 2 - TỰ PHÁT HIỆN VÀ VÔ HIỆU HÓA CREDENTIAL BỊ LỘ VỚI AWS HEALTH, GUARDDUTY VÀ SECRETS MANAGER](3.2-Blog2/)
Blog này giới thiệu luồng tự động phản ứng khi AWS access key bị lộ. AWS Health và Amazon GuardDuty phát hiện key bị lộ hoặc bị dùng bất thường, Amazon EventBridge gọi AWS Lambda để vô hiệu hóa key, tra lịch sử sử dụng trong AWS CloudTrail, kích hoạt xoay secret trong AWS Secrets Manager và báo cho đội bảo mật qua Amazon SNS – giúp key bị lộ nhanh chóng trở nên vô dụng, kể cả lúc nửa đêm.

###  [Blog 3 - [AWS TROUBLESHOOTING] 3 NGUYÊN NHÂN S3 BÁO "ACCESS DENIED" DÙ IAM POLICY ĐÃ CHO QUYỀN](3.3-Blog3/)
Blog này giải thích vì sao Amazon S3 vẫn trả về 403 AccessDenied dù IAM policy đã cho phép `s3:GetObject`: bucket policy có câu lệnh Deny, object mã hóa SSE-KMS bằng key mà người gọi không có quyền dùng, hoặc bị giới hạn từ lớp phía trên IAM (SCP/RCP, permissions boundary, VPC endpoint policy). Bài viết cũng hướng dẫn đọc thông báo lỗi 403 chi tiết và dùng `aws sts get-caller-identity`, CloudTrail, IAM Policy Simulator để tìm đúng nguyên nhân mà không cấp thừa quyền.
