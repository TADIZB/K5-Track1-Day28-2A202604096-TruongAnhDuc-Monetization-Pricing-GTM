# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề để script kiểm được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Phần mềm trợ lý AI tư vấn qua Zalo OA và fanpage cho trung tâm tiếng Anh. | Phần mềm và vận hành | Giám đốc trung tâm hoặc chủ trung tâm | CRM/chatbot, phần mềm quản lý trung tâm và chi phí vận hành |
| Câu B · nhận một phần việc đang có người làm | Trợ lý trực tin nhắn ngoài giờ, trả lời câu hỏi khóa học và đặt lịch học thử; ca khó chuyển cho tư vấn viên trung tâm. | Nhân sự và vận hành ca tối | Giám đốc trung tâm hoặc chủ trung tâm | Hai tư vấn viên ca tối, tổng 18.000.000đ/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Người mua hiện trả 18.000.000đ/tháng cho hai tư vấn viên ca tối và cuối tuần. Đóng gói theo phần việc trực tin nhắn giúp họ so với khoản nhân sự đang có và ngân sách vận hành; không bắt họ phải tin vào nhãn “AI”.

## Lần ngược 4 bước

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời câu hỏi tuyển sinh ngoài giờ và đặt lịch học thử cho phụ huynh. |
| 2. Hôm nay ai làm | Hai tư vấn viên trực ca tối/cuối tuần; số liệu của đề giả định. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng tiền lương; chưa có dữ liệu về giờ công khác hay khách mất nên không quy đổi thêm. |
| 4. Ai duyệt khoản đó | Giám đốc trung tâm hoặc chủ trung tâm duyệt ngân sách nhân sự/vận hành. |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí, lịch khai giảng và câu hỏi thường gặp ngoài giờ | Sản phẩm nhận | Chỉ trả lời từ bảng thông tin trung tâm đã duyệt; khi thiếu dữ kiện thì không tự đoán. |
| Hỏi nhu cầu cơ bản và đặt lịch học thử | Sản phẩm nhận | Hệ thống ghi nhận lịch; trung tâm xác nhận chỗ và liên hệ tiếp. |
| Xử lý phàn nàn, tư vấn trường hợp đặc biệt, chốt khóa học | Vẫn để người | Chuyển ca cho tư vấn viên; biến thể chi phí A để phần này cho trung tâm. |

## Định nghĩa một job

- Một job là: một cuộc hội thoại của một phụ huynh về nhu cầu học tiếng Anh, kết thúc khi lịch học thử được ghi nhận hoặc phụ huynh nhận được câu trả lời cuối và không hỏi thêm trong 24 giờ; ca cần tư vấn viên được ghi là chưa containment.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải “một lần gọi API”)? | Có: phụ huynh nhận thông tin tuyển sinh hoặc một lịch học thử đã được ghi nhận. |
| Đếm tự động được không? Đếm bằng gì? | Có thể gộp theo mã hội thoại Zalo OA/fanpage; ghi trạng thái kết thúc, lịch được tạo và có chuyển người hay không. |
| Viết thành câu chặt được không? | Có: một mã hội thoại, từ tin đầu đến khi đủ điều kiện kết thúc 24 giờ hoặc tạo lịch; một hội thoại chỉ tính một job. |
