# Lab 1.1 — Đóng vai để xác định Scope và RoE

> **Bài tập ngoại tuyến**  
> Bạn không cần kết nối với mạng mục tiêu để làm bài tập này.

## 1. Mục tiêu

- Phân tích **Request for Proposal (RFP)** — hồ sơ yêu cầu đề xuất cho một cuộc Penetration Testing, gồm cách thực hiện, thời gian, sản phẩm bàn giao và chi phí.
- Xây dựng **Scope** — phạm vi kiểm thử cho một cuộc Penetration Testing mẫu.
- Xây dựng **Rules of Engagement (RoE)** — quy tắc thực hiện cho cuộc kiểm thử đó.

## 2. Tổng quan

Trong bài lab này, bạn sẽ đóng vai để xác định **Scope** và xây dựng **Rules of Engagement** cho một cuộc Penetration Testing mẫu.

### Học trực tiếp với giảng viên

Cả lớp đóng vai công ty cung cấp dịch vụ Penetration Testing. Giảng viên đóng vai đại diện tổ chức được kiểm thử. Hãy đặt mình vào vai nhà cung cấp dịch vụ và đặt những câu hỏi cần được giải đáp để chuẩn bị cho cuộc kiểm thử.

Giảng viên sẽ dùng một tình huống hoặc một cuộc Penetration Testing gần đây để dẫn dắt buổi trao đổi. Trong quá trình đóng vai, giảng viên có thể chia sẻ những tình huống khác thường từng gặp trong các cuộc họp tương tự.

### Tự học

Hãy đóng cả hai vai. Viết trước những câu hỏi bạn cần để thu thập đủ thông tin, sau đó mở phần **Câu hỏi thường gặp** ở cuối bài để đối chiếu. Ghi lại những câu bạn chưa nghĩ tới.

## 3. Hồ sơ yêu cầu đề xuất (RFP)

RFP ban đầu có thể chỉ cung cấp một số thông tin về dự án. Việc xác định Scope giúp khách hàng và nhóm kiểm thử thống nhất cách hiểu về công việc.

| Nội dung | Thông tin từ RFP |
| --- | --- |
| **Khách hàng** | Hiboxy, công ty có 5.000 nhân viên và văn phòng tại ba quốc gia. |
| **Đơn vị thực hiện** | Có thể là công ty Penetration Testing bên ngoài hoặc nhóm kỹ thuật nội bộ. Cả hai phương án đều phù hợp với bài tập. |
| **Mục tiêu dự án** | Tìm ra các điểm yếu bảo mật có thể phát sinh từ chính sách, cách thức làm việc, quá trình triển khai hoặc Patch Management. |

RFP chỉ cung cấp ba thông tin trên. Ngành nghề của Hiboxy do giảng viên chọn. Nếu tự học, bạn có thể làm lại với các ngành khác nhau để xem quy định, yêu cầu về quyền riêng tư và mức độ trưởng thành về bảo mật ảnh hưởng thế nào đến câu trả lời.

Đây là lần đầu Hiboxy thực hiện Penetration Testing. Nhóm kiểm thử đã được giao dự án. Nhiệm vụ của bạn là giúp khách hàng làm rõ nhu cầu và cùng họ xây dựng **Scope** và **RoE** phù hợp.

## 4. Chuẩn bị cho buổi trao đổi

Dành vài phút ghi lại những thông tin bạn cần trước khi bắt đầu kiểm thử. Tạm gác các nội dung sau để tập trung vào buổi trao đổi về Scope và RoE.

- **Hợp đồng** — giá, điều khoản thanh toán, giới hạn trách nhiệm và thỏa thuận bảo mật thông tin.
- **Bảo hiểm**.
- **Trình độ chuyên môn của người kiểm thử**.

Khi viết câu hỏi, hãy nghĩ xem cách diễn đạt sẽ ảnh hưởng thế nào đến câu trả lời.

> **Hỏi về hạng mục:** “Anh chị có muốn kiểm thử Phishing không?”
>
> **Hỏi gắn với rủi ro:** “Anh chị có muốn đưa Credential Phishing vào phạm vi để đánh giá rủi ro nếu thông tin đăng nhập của một người dùng bị lộ không?”

## 5. Các câu hỏi thường gặp

<details>
<summary><strong>Mở danh sách sau khi đã tự viết câu hỏi</strong></summary>

### Câu hỏi mở đầu

> Nếu bị mất, đánh cắp, xâm phạm hoặc phá hủy, dữ liệu hoặc quy trình nào sẽ gây ảnh hưởng lớn nhất đến tổ chức của anh chị?

Hãy để khách hàng tự mô tả mức độ quan trọng của dữ liệu và quy trình, kể cả khi bạn đã có dự đoán.

### Mục tiêu kiểm thử

- Vì sao tổ chức thực hiện cuộc kiểm thử này?
- Đây là yêu cầu tuân thủ, chẳng hạn như PCI, hay một sáng kiến nội bộ?
- Nếu phạm vi phục vụ tuân thủ khá hẹp, có hệ thống hoặc quy trình bên ngoài nào ảnh hưởng đến những tài sản nằm trong phạm vi không?

### Scope — Phạm vi kiểm thử

| Nội dung | Câu hỏi cần làm rõ |
| --- | --- |
| **Loại kiểm thử** | Khách hàng muốn kiểm thử Internal, External, Phishing, Social Engineering, Wireless, Web Application, Mobile hay loại khác? |
| **Tài sản trong phạm vi** | Những địa chỉ IP hoặc subnet nào nằm trong phạm vi? Bài tập có thể dùng dữ liệu giả định. Khi triển khai thực tế, cần có danh sách cụ thể. |
| **Tài sản ngoài phạm vi** | Hệ thống nào cần loại trừ? Ai sẽ xác nhận danh sách loại trừ? |
| **Tài sản của bên thứ ba** | Firewall, thiết bị mạng, thiết bị Wireless hoặc server nào do bên thứ ba sở hữu hay quản lý? Cần xin phép rõ ràng từ chủ sở hữu tài sản. |

### RoE — Quy tắc thực hiện

Xác nhận các kỹ thuật đã được phê duyệt và các giới hạn áp dụng. Những hạng mục cần hỏi gồm **Password Guessing / Password Spraying**, **Exploits** và **Denial of Service (DoS)**.

Thống nhất **ngày bắt đầu**, **ngày kết thúc** và **khung giờ được phép kiểm thử** trong ngày.

### Thông báo và thông tin đầu vào

- **Thông báo trước:** Cuộc kiểm thử có được thông báo trước không? Mục tiêu là đánh giá khả năng phát hiện hay tập trung vào các biện pháp phòng thủ kỹ thuật?
- **Thông tin đầu vào:** Nhóm kiểm thử sẽ được cung cấp thông tin ở mức **Full-Knowledge**, **Limited-Knowledge** hay **Zero-Knowledge**?

### Chia sẻ dữ liệu và liên lạc

- **Dữ liệu nhạy cảm:** Hai bên sẽ trao đổi credentials, thông tin về lỗ hổng và báo cáo qua email bảo mật, nền tảng chia sẻ tài liệu, tệp ZIP được mã hóa hay PGP/GPG?
- **Đầu mối liên hệ:** Ai phụ trách liên lạc trong thời gian kiểm thử? Hai bên sẽ dùng kênh nào và liên lạc bao lâu một lần?
- **Cập nhật tiến độ:** Có cần các cuộc gọi định kỳ để trao đổi tình hình và kết quả kiểm thử không?

</details>
