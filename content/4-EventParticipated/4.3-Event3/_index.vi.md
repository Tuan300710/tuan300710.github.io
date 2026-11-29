---
title: "Event 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “Từ AI Prototype đến Production – Triển khai và vận hành Enterprise AI trên AWS Cloud”

### Thông Tin Sự Kiện

- **Sự kiện:** Enterprise AI on AWS Cloud – From AI Prototype to Production
- **Thời gian:** 09:00 – 12:00, ngày 14/11/2026
- **Địa điểm:** Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh, Việt Nam
- **Vai trò:** Người tham dự

### Mục Đích Của Sự Kiện

- Làm rõ khoảng cách giữa một AI prototype và hệ thống Enterprise AI chạy production
- Giới thiệu các thực hành về bảo mật, khả năng mở rộng và tối ưu chi phí cho AI trên AWS
- Giới thiệu Amazon Bedrock AgentCore và Strands Agents để xây dựng và vận hành AI agent

### Nội Dung Nổi Bật

#### AI học thuật và AI doanh nghiệp

- Doanh nghiệp cần **giá trị kinh doanh**, không chỉ là một bản demo chạy được
- Dữ liệu là **dữ liệu thật và liên tục thay đổi**
- Hệ thống phải phục vụ **hàng triệu người dùng** và vận hành **24/7**

#### Bảo mật cho hệ thống AI

- **AWS KMS**: bảo vệ quyền riêng tư dữ liệu bằng mã hóa
- **AWS IAM**: kiểm soát ai và cái gì được truy cập tài nguyên
- **Guardrails**: xử lý các rủi ro đặc thù của AI

#### Khả năng mở rộng linh hoạt

- **AWS Lambda**, **Auto Scaling** và **Load Balancer** giúp hệ thống co giãn theo lưu lượng thực tế

#### Amazon Bedrock AgentCore

- **Identity**: xác thực người dùng khi vào agent, và xác thực agent khi gọi ra các tool bên ngoài
- **Gateway**: cấp quyền truy cập tool bằng OAuth
- **Memory**: cung cấp bộ nhớ ngắn hạn và dài hạn cho agent

#### Strands Agents

- Một **router** phân công nhiệm vụ cho các agent chuyên biệt
- Có **bước phê duyệt (approval gate)** trước khi thực hiện các hành động nhạy cảm

#### Tối ưu chi phí

- Dùng **model lớn để điều phối**, **model nhỏ để thực thi**
- **Cache** các câu hỏi lặp lại để tránh gọi model không cần thiết

### Những Gì Học Được

#### Tư duy production

- Đưa AI lên production là **bài toán vận hành**: bảo mật, khả năng mở rộng, chi phí và định danh
- Một bản demo chạy được chỉ là điểm khởi đầu; vận hành ổn định mới là thách thức thật sự

#### Bảo mật cho agent

- Agent cần được **kiểm soát quyền truy cập** vào tool và dữ liệu
- Hành động nhạy cảm luôn phải đi qua **bước phê duyệt**

#### Hiệu quả chi phí

- Dùng **đúng model cho đúng việc** để giữ chi phí thấp

### Ứng Dụng Vào Công Việc

- **Áp dụng ý tưởng của AgentCore Identity** vào hướng bảo mật của project workshop
- **Tìm hiểu Guardrails** để xử lý rủi ro đặc thù của AI trong các tính năng sau này
- **Thiết kế theo least privilege**: kết hợp IAM và KMS khi xây dựng dịch vụ có AI
- **Tối ưu chi phí**: thử nghiệm kết hợp model điều phối/thực thi và caching

### Trải nghiệm trong event

Buổi chia sẻ giúp tôi hiểu rõ khoảng cách giữa một bản demo AI và một hệ thống chạy production trên AWS.

#### Nội dung hữu ích nhất
- Phần **bảo mật và kiểm soát truy cập cho AI agent (AgentCore Identity)** là hữu ích nhất với tôi, vì nó gần với hướng bảo mật trong project workshop của tôi.

#### Học hỏi từ diễn giả
- Các diễn giả dùng **phép so sánh với căn bếp** để giải thích cách agent, router và tool phối hợp với nhau, giúp các khái niệm trở nên dễ hiểu hơn rất nhiều.

#### Dự định tiếp theo
- Tìm hiểu sâu hơn về **Guardrails**
- Nghiên cứu cách **tối ưu chi phí** khi sử dụng các AI model

#### Một số hình ảnh khi tham gia sự kiện

![Ảnh tập thể tại sự kiện Enterprise AI on AWS Cloud](/images/4-EventParticipated/4.3-Event3/event3-group-photo.jpg)

> Tổng thể, sự kiện cho tôi thấy đưa AI lên production không chỉ là chuyện model, mà là bảo mật, khả năng mở rộng, định danh và chi phí – những nền tảng vận hành giúp AI thực sự mang lại giá trị cho doanh nghiệp.
