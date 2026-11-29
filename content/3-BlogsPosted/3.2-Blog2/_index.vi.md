---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---
# TỰ PHÁT HIỆN VÀ VÔ HIỆU HÓA CREDENTIAL BỊ LỘ VỚI AWS HEALTH, GUARDDUTY VÀ SECRETS MANAGER

**API key lọt lên GitHub lúc nửa đêm – ai là người xoay key?**

11 giờ đêm thứ Sáu, một lập trình viên push vội bản sửa lỗi lên một repository public. Trong file cấu hình có sẵn một AWS access key. Sáng thứ Hai, tài khoản đã có thêm hàng loạt máy chủ mà không ai trong đội tạo ra. Theo báo cáo State of Secrets Sprawl 2026 của GitGuardian được The Hacker News đưa tin, riêng năm 2025 có 29 triệu secret mới bị hard-code trong các commit public trên GitHub, tăng 34% so với năm trước.

Nếu key bị lộ tự bị khóa, secret liên quan tự được xoay và đội bảo mật được báo ngay, kể cả lúc nửa đêm thì sao? Có thể xây dựng luồng đó trên AWS bằng AWS Health, Amazon GuardDuty, Amazon EventBridge, AWS Lambda và AWS Secrets Manager. Giải pháp thay câu hỏi "key có bị lộ không?" bằng câu hỏi "khi key lộ, mất bao lâu để nó trở nên vô dụng?".

Các điểm chính cần nắm:

* **Vấn đề:** Secret hiếm khi nằm đúng một chỗ: access key xuất hiện trong mã nguồn, file .env, script triển khai và cả lịch sử git. Xóa commit không cứu được gì, vì repository public bị quét liên tục. Theo GitGuardian, 64% số secret được xác nhận còn hiệu lực năm 2022 vẫn dùng được khi kiểm tra lại bốn năm sau – vấn đề không chỉ là lộ, mà là lộ xong không ai xoay.
* **AWS đã làm sẵn một phần:** Khi phát hiện access key bị lộ công khai, AWS gắn policy cách ly lên IAM user, gửi thông báo qua AWS Health, email và tự mở support case. Trong thử nghiệm của Unit 42 tháng 12/2025, policy `AWSCompromisedKeyQuarantineV3` được gắn chỉ 10 giây sau khi key bị push. Tuy vậy, policy này chỉ chặn một danh sách action như `iam:CreateUser`, `ec2:RunInstances` hay `lambda:CreateFunction` – key vẫn hoạt động với mọi action khác. Giải pháp không thay thế cơ chế này mà lấp phần còn thiếu.
* **Kiến trúc:** Hai nguồn phát hiện, một Lambda function xử lý và kênh thông báo cho đội bảo mật:
  * **AWS Health:** phát event khi AWS phát hiện access key bị lộ công khai.
  * **Amazon GuardDuty:** phát hiện key đang bị dùng bất thường, kể cả khi chưa ai biết nó lộ ở đâu.
  * **Amazon EventBridge:** nhận event từ cả hai nguồn và gọi Lambda.
  * **AWS Lambda:** vô hiệu hóa access key, tra lịch sử sử dụng và kích hoạt xoay secret.
  * **AWS Secrets Manager:** lưu secret thay cho hard-code và xoay secret bằng rotation function.
  * **AWS CloudTrail:** cho biết key đã được dùng để gọi những API nào.
  * **Amazon SNS:** gửi thông báo cho đội bảo mật.
* **Luồng xử lý:** Có hai đường dẫn đến cùng một phản ứng: key bị lộ công khai (AWS Health event về credential bị lộ), hoặc key bị dùng đáng ngờ (GuardDuty finding, ví dụ `CredentialAccess:IAMUser/CompromisedCredentials` mức High). EventBridge rule khớp cả hai loại event và gọi Lambda. Lambda chuyển access key sang **Inactive** (không xóa, nên bật lại được nếu báo động nhầm), tra CloudTrail xem key đã gọi API nào trong 24 giờ gần nhất, kích hoạt rotation ngay nếu credential được quản lý trong Secrets Manager, rồi publish thông báo lên SNS: key nào, của user nào, bị khóa lúc mấy giờ và đã làm gì trước đó.
* **Kiểm soát quyền truy cập:** Một function có quyền khóa access key của bất kỳ ai cũng là một mục tiêu. IAM role của Lambda chỉ gồm bốn việc: đổi trạng thái access key, đọc CloudTrail, kích hoạt rotation trong Secrets Manager và publish lên đúng một SNS topic – không cần quyền tạo key mới hay sửa IAM policy. Không gỡ policy cách ly AWS đã gắn ("Do NOT remove this policy"). Quyền `lambda:InvokeFunction` cho rotation function nên được giới hạn bằng điều kiện `aws:SourceAccount`.
* **Ghi vết:** CloudTrail lưu cả hai phía của sự cố: kẻ tấn công đã dùng key làm gì, và Lambda đã khóa key lúc nào. Thông báo chỉ nên có ID của key và tên user, không bao giờ chứa secret.

Những giới hạn cần cân nhắc:

* AWS chỉ phát hiện được key lộ ở những nguồn công khai mà họ theo dõi. Key lọt trong tin nhắn nội bộ, repository private hay file log sẽ không có AWS Health event – khi đó chỉ còn GuardDuty, và GuardDuty chỉ thấy khi key đã bị dùng.
* Khóa key tự động có thể làm sập ứng dụng đang chạy bằng key đó. Nên bắt đầu ở chế độ chỉ cảnh báo, rồi mới bật tự động khóa cho những event chắc chắn nhất.
* Xoay secret không tự có: với secret không phải của database, phải tự viết rotation function, và Secrets Manager chỉ cho phép xoay nhanh nhất mỗi bốn giờ một lần.
* Theo Unit 42, push protection của GitHub có thể bỏ qua những lần push rất lớn, và một lần push chứa hơn năm secret thì chỉ năm secret tạo ra cảnh báo.
* Giải pháp chỉ xử lý được credential của AWS; API key của bên thứ ba như cổng thanh toán hay dịch vụ AI cần quy trình thu hồi riêng.
* Đây là cách chữa cháy chứ không phải phòng cháy. Gốc rễ là access key dài hạn – nếu người dùng đăng nhập qua IAM Identity Center và ứng dụng chạy bằng IAM role, sẽ không còn key dài hạn nào để lộ.

Tự động khóa key và xoay secret là hướng tiếp cận đáng cân nhắc cho startup, đội nhỏ không có người trực đêm và các nhóm vẫn còn dùng access key dài hạn. Bảo vệ credential không chỉ là giấu key cho kỹ – đó còn là rút ngắn quãng thời gian một key bị lộ còn dùng được.

### Hình ảnh

![Kiến trúc phản ứng khi access key bị lộ trên AWS](/images/3-BlogsPosted/3.2-Blog2/leaked-key-response-architecture.png)

### Link

* Bài viết: [API key lọt lên GitHub lúc nửa đêm – ai là người xoay key?](https://www.facebook.com/share/p/1DuCpT2rHV/)
* Nguồn tham khảo:
  * [AWS re:Post – How AWS responds to exposed credentials and how you can protect your account](https://repost.aws/articles/ARoBXj63rWSt2Ww7XKlVV72g/how-aws-responds-to-exposed-credentials-and-how-you-can-protect-your-account)
  * [Amazon GuardDuty User Guide – GuardDuty IAM finding types](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html)
  * [AWS Secrets Manager User Guide – Set up automatic rotation for non-database secrets](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-other.html)
  * [Unit 42 – From Exposure to Lockdown: How AWS Neutralizes Compromised IAM Credentials](https://unit42.paloaltonetworks.com/detecting-exposed-aws-iam-credentials/)

### Hướng dẫn

1. Chuyển các secret đang hard-code vào AWS Secrets Manager và cho ứng dụng đọc secret lúc chạy.
2. Bật Amazon GuardDuty và AWS CloudTrail ở mọi Region đang dùng.
3. Tạo SNS topic và đăng ký email của đội bảo mật.
4. Viết Lambda function: khóa key, tra CloudTrail, kích hoạt rotation và gửi thông báo.
5. Tạo hai EventBridge rule: một cho AWS Health event về credential bị lộ, một cho GuardDuty finding mức High.
6. Bật rotation định kỳ cho secret, rồi diễn tập bằng một access key thử nghiệm không có quyền gì.
