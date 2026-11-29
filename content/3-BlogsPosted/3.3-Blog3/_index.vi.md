---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---
# [AWS TROUBLESHOOTING] 3 NGUYÊN NHÂN S3 BÁO "ACCESS DENIED" DÙ IAM POLICY ĐÃ CHO QUYỀN

**Đã gắn policy cho phép `s3:GetObject` mà vẫn bị "AccessDenied"?**

Đã gắn policy cho phép `s3:GetObject` vào IAM user, chạy `aws s3 cp` để tải file về, và vẫn nhận được dòng "An error occurred (AccessDenied)". Đây có lẽ là lỗi mà ai học AWS cũng từng gặp ít nhất một lần.

Lý do là IAM policy chỉ là một trong nhiều lớp mà AWS kiểm tra. Theo tài liệu IAM, một request chỉ được phép khi có ít nhất một Allow, và chỉ cần một Deny ở bất kỳ policy nào là mọi Allow đều bị ghi đè.

Dưới đây là 3 nguyên nhân phổ biến khiến IAM policy đã cho phép mà S3 vẫn từ chối, kèm cách xử lý:

**1. Bucket policy có câu lệnh Deny**

Nhiều bucket được cài sẵn Deny để bảo vệ: chỉ cho truy cập qua HTTPS (`aws:SecureTransport`), chỉ qua một VPC endpoint (`aws:SourceVpce`) hoặc chỉ từ một dải IP (`aws:SourceIp`). Request không thỏa điều kiện sẽ bị chặn, dù IAM policy có Allow. Tài liệu S3 cũng lưu ý: Allow trong bucket policy chỉ áp dụng cho object thuộc account sở hữu bucket, còn Deny thì áp dụng cho mọi object.

Cách xử lý:

* Xem bucket policy: `aws s3api get-bucket-policy --bucket tên-bucket`
* Tìm các câu lệnh `"Effect": "Deny"` và đọc kỹ phần `Condition`: request của bạn có đi qua HTTPS, đúng IP, đúng VPC endpoint không?
* Sửa điều kiện hoặc thêm ngoại lệ cho đúng role cần dùng. Đừng xóa cả câu lệnh Deny, vì nó thường được đặt ra có lý do.

**2. Object mã hóa bằng KMS key mà bạn không có quyền dùng**

Với object mã hóa bằng SSE-KMS, quyền `s3:GetObject` là chưa đủ. Muốn tải về cần thêm `kms:Decrypt`, muốn upload cần `kms:GenerateDataKey`, còn multipart upload cần cả hai. Đây là lỗi rất hay gặp vì người ta thường chỉ nhìn vào quyền S3 mà quên mất KMS.

Cách xử lý:

* Kiểm tra object được mã hóa bằng key nào: `aws s3api head-object --bucket tên-bucket --key tên-file`, rồi xem trường `SSEKMSKeyId`.
* Thêm `kms:Decrypt` (để đọc) hoặc `kms:GenerateDataKey` (để ghi) vào IAM policy, với `Resource` là ARN đầy đủ của key.
* Nếu dùng customer managed key, kiểm tra cả key policy. Nếu cần chia sẻ object sang account khác, phải dùng customer managed key, vì key mặc định `aws/s3` không chia sẻ được giữa các account.

**3. Bị chặn từ một lớp phía trên IAM policy**

Một số loại policy không cấp quyền mà chỉ đặt giới hạn tối đa: service control policy (SCP) và resource control policy (RCP) của AWS Organizations, permissions boundary gắn trên user hoặc role, và VPC endpoint policy khi truy cập S3 qua VPC endpoint. IAM policy cho phép nhiều đến đâu cũng không vượt qua được các giới hạn này.

Cách xử lý:

* Kiểm tra user hoặc role có gắn permissions boundary không. Quyền thật sự là phần giao nhau giữa IAM policy và boundary.
* Nếu account nằm trong AWS Organizations, nhờ người quản trị kiểm tra SCP và RCP áp cho account đó.
* Nếu ứng dụng chạy trong VPC và đi qua VPC endpoint, xem endpoint policy có cho phép bucket và action đó không.

**💡 Cách tìm đúng nguyên nhân mà không phải đoán**

Từ tháng 8/2024, lỗi 403 của S3 đã ghi rõ loại policy nào chặn request, và sau đó được mở rộng cho request trong cùng AWS Organizations. Ví dụ: "...is not authorized to perform: s3:GetObject... with an explicit deny in a resource-based policy". Đọc tới đây là biết ngay phải mở bucket policy, không cần sửa mò IAM policy nữa.

Một vài điểm cần biết về thông báo chi tiết này:

* Chỉ có với request cùng account hoặc cùng tổ chức. Request từ account bên ngoài tổ chức chỉ nhận được "Access Denied" chung chung.
* Không có khi request bị chặn bởi VPC endpoint policy, nên nếu thấy lỗi chung chung trong VPC thì hãy nghi endpoint policy trước.
* Nếu có nhiều lý do cùng lúc, thông báo chỉ nêu một. Sửa xong một lỗi có thể lại hiện ra lỗi tiếp theo.

Ngoài ra, còn ba công cụ nên dùng:

* `aws sts get-caller-identity`: xác nhận mình đang chạy lệnh bằng user hoặc role nào. Khá nhiều lần "Access Denied" chỉ vì đang dùng nhầm profile.
* AWS CloudTrail: cùng thông tin về lý do bị từ chối cũng được ghi vào log.
* IAM Policy Simulator: thử policy trước khi áp dụng thật.

Lần tới gặp Access Denied, đừng vội thêm `s3:*` vào IAM policy. Đọc kỹ thông báo lỗi trước, kiểm tra lần lượt bucket policy, KMS key và các lớp giới hạn phía trên. Cách này vừa sửa đúng chỗ, vừa không cấp thừa quyền cho ai.

### Hình ảnh

![Các lớp policy có thể khiến S3 trả về 403 AccessDenied](/images/3-BlogsPosted/3.3-Blog3/s3-access-denied-layers.png)

### Link

* Bài viết: [[AWS TROUBLESHOOTING] 3 nguyên nhân S3 báo "Access Denied" dù IAM policy đã cho quyền](https://www.facebook.com/share/p/14zw9LrEi9W/)
* Nguồn tham khảo:
  * [Amazon S3 User Guide – Troubleshoot access denied (403 Forbidden) errors in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-403-errors.html)
  * [IAM User Guide – Policy evaluation for requests within a single account](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-basics.html)
  * [Amazon S3 User Guide – Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)
  * [AWS – Amazon S3 adds additional context to HTTP 403 Access Denied error messages](https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-s3-http-403-access-denied-error-messages)

### Hướng dẫn

1. Chạy `aws sts get-caller-identity` để chắc chắn đang dùng đúng user hoặc role.
2. Đọc kỹ thông báo lỗi 403 để biết loại policy nào đang chặn request.
3. Kiểm tra bucket policy, tìm các câu lệnh Deny và điều kiện đi kèm.
4. Dùng `aws s3api head-object` để xem object có mã hóa SSE-KMS không, rồi kiểm tra quyền `kms:Decrypt` / `kms:GenerateDataKey` và key policy.
5. Kiểm tra permissions boundary, SCP/RCP và VPC endpoint policy.
6. Tra CloudTrail và dùng IAM Policy Simulator để xác nhận trước khi sửa policy thật.
