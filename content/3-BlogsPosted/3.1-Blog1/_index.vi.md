---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---
# PII GUARD: TỰ PHÁT HIỆN VÀ CÁCH LY DỮ LIỆU CÁ NHÂN VỚI AMAZON MACIE

**Khách upload CCCD lên S3 – bạn có biết file đó đang nằm ở bucket nào không?**

Một nhân viên kinh doanh xuất danh sách khách hàng kèm số CCCD ra file Excel rồi upload lên một bucket S3 dùng chung để gửi cho đối tác. Sáu tháng sau, file vẫn nằm đó và không ai còn nhớ đến nó. Theo báo cáo quý III/2025 của Viettel Cyber Security được VOV đưa tin, Việt Nam ghi nhận gần 6,5 triệu bản ghi bị lộ lọt, tăng 64% so với quý trước.

PII Guard là giải pháp giúp mỗi file chứa dữ liệu cá nhân tự bị phát hiện, tự chuyển sang nơi an toàn và có người được báo ngay, xây dựng trên AWS bằng Amazon Macie, Amazon EventBridge và AWS Lambda. Thay vì hỏi "bucket nào đang mở public?", PII Guard trả lời câu hỏi "file nào đang chứa dữ liệu cá nhân, và nó có nằm đúng chỗ không?".

Các điểm chính cần nắm:

* **Vấn đề:** Dữ liệu cá nhân bị phân tán qua nhiều bucket, bị sao chép rồi bỏ quên. MITRE ATT&CK mô tả việc lấy dữ liệu từ S3 bằng kỹ thuật T1530 (Data from Cloud Storage) – chỉ một bucket lỡ mở public là đủ để lộ dữ liệu.
* **Pháp lý:** Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15 có hiệu lực từ 01/01/2026, cùng Nghị định 356/2025/NĐ-CP thay thế Nghị định 13/2023/NĐ-CP. Mức phạt tối đa 3 tỷ đồng với tổ chức, riêng vi phạm chuyển dữ liệu xuyên biên giới có thể tới 5% doanh thu năm trước liền kề.
* **Kiến trúc:** Gồm bucket upload, pipeline phát hiện – xử lý, và bucket cách ly:
  * **Amazon S3:** bucket upload nhận file từ ứng dụng, bucket cách ly giữ file có dữ liệu cá nhân.
  * **Amazon Macie:** quét nội dung object bằng managed data identifier và custom data identifier.
  * **Amazon EventBridge:** nhận finding của Macie dưới dạng event và lọc bằng rule.
  * **AWS Lambda:** đọc tên bucket và key trong event rồi chuyển file sang bucket cách ly.
  * **AWS KMS:** mã hóa bucket cách ly bằng một key riêng.
  * **Amazon SNS:** gửi email cho người phụ trách khi có file bị cách ly.
* **Custom data identifier:** Tự khai báo regex cho mẫu dữ liệu riêng như số CCCD, kèm keywords và ignore words (ví dụ: 12 chữ số liền nhau đứng gần chữ "CCCD" hoặc "căn cước"). Mỗi job dùng tối đa 30 custom data identifier, bổ sung cho bộ managed data identifier có sẵn.
* **Luồng xử lý:** Một discovery job loại Scheduled chạy hằng ngày trên bucket upload (sau lần đầu chỉ quét object mới hoặc thay đổi). Khi tìm thấy dữ liệu nhạy cảm, Macie publish finding sang EventBridge (source `aws.macie`, detail-type `Macie Finding`, chứa bucket và key trong `resourcesAffected`). EventBridge rule gọi Lambda để copy object sang bucket cách ly, xóa bản gốc và publish thông báo lên SNS.
* **Bảo mật bucket cách ly:** Chặn public access, mã hóa bằng KMS key riêng, chỉ cho rất ít người đọc. IAM role của Lambda chỉ gồm: đọc và xóa object ở bucket upload, ghi object vào bucket cách ly, publish lên đúng một SNS topic.
* **Nội dung cảnh báo:** Chỉ ghi tên bucket, tên file và loại dữ liệu – không chèn chính dữ liệu nhạy cảm vào email để tránh tạo ra chỗ lộ dữ liệu mới.
* **Ghi vết:** Finding của Macie cho biết file nào chứa gì và job nào phát hiện. Cấu hình job không sửa được sau khi tạo, giúp giữ lịch sử bất biến. Sensitive data finding không tự gửi sang Security Hub, cần bật thêm nếu muốn xem tập trung.

Những giới hạn cần cân nhắc:

* Macie không phân tích ảnh, âm thanh và video – ảnh chụp CCCD dạng JPG/PNG sẽ không bị phát hiện.
* Phát hiện không tức thời: job định kỳ chạy nhanh nhất là hằng ngày.
* Macie bỏ qua object ở S3 Glacier Deep Archive, S3 Express One Zone và các directory bucket.
* Chi phí tại US East: 1 USD cho mỗi GB được quét, cộng 0,10 USD cho mỗi bucket mỗi tháng. Job không sửa được nên cấu hình sai phải tạo job mới.
* Regex quá rộng sẽ cách ly nhầm file và làm lỗi ứng dụng – cần quy định rõ ai được khôi phục file và khi nào.
* Đây là công cụ kỹ thuật, không phải giấy chứng nhận tuân thủ; nghĩa vụ pháp lý vẫn cần đối chiếu với người có chuyên môn.

PII Guard đặc biệt phù hợp với công ty nhận hồ sơ khách hàng qua S3 ở dạng PDF, Word, Excel hoặc CSV. Bảo vệ dữ liệu cá nhân không chỉ là khóa cửa cho chặt – đó còn là biết trong nhà đang có gì.

### Hình ảnh

![Kiến trúc PII Guard trên AWS](/images/3-BlogsPosted/3.1-Blog1/pii-guard-architecture.png)

### Link

* Bài viết: [PII Guard – Tự phát hiện và cách ly dữ liệu cá nhân với Amazon Macie](https://www.facebook.com/share/p/19nZ97n4gD/)
* Nguồn tham khảo:
  * [Amazon Macie User Guide – Supported storage classes and formats](https://docs.aws.amazon.com/macie/latest/user/discovery-supported-storage.html)
  * [Amazon Macie User Guide – Creating a sensitive data discovery job](https://docs.aws.amazon.com/macie/latest/user/discovery-jobs-create.html)
  * [Amazon Macie Pricing](https://aws.amazon.com/macie/pricing/)
  * [LuatVietnam – Luật Bảo vệ dữ liệu cá nhân mới nhất và văn bản hướng dẫn](https://luatvietnam.vn/tin-van-ban-moi/da-co-luat-bao-ve-du-lieu-ca-nhan-2025-so-91-2025-qh15-186-102925-article.html)

### Hướng dẫn

1. Bật Amazon Macie trong Region chứa các bucket cần theo dõi.
2. Tạo custom data identifier cho số CCCD và số điện thoại, thử với dữ liệu mẫu trước khi dùng.
3. Tạo bucket cách ly: chặn public access, mã hóa bằng KMS key riêng, giới hạn người được đọc.
4. Tạo discovery job loại Scheduled chạy hằng ngày trên bucket upload, chọn cả managed lẫn custom data identifier.
5. Tạo SNS topic, Lambda function cách ly file và EventBridge rule cho event của Macie.
6. Chạy thử với file mẫu ở chế độ chỉ cảnh báo, rồi mới bật tự động cách ly.
