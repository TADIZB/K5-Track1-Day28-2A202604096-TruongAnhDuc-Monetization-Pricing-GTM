# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Chấm theo khả năng hiện có, không coi giả định đề bài là kết quả pilot.

## Chấm hai trục

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Mã hội thoại, trạng thái containment và lịch học thử có thể ghi log; chưa có log/eval hay đối chứng trong repo để khẳng định AI tạo ra đăng ký. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Đề giả định 70% tự trả lời xong và 30% chuyển tư vấn viên; mức này chưa được kiểm chứng bằng eval sản phẩm. |

## Hai sản phẩm thật để so

Đã xem trang giá chính thức ngày 15/12/2026.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Tự xử lý hội thoại dịch vụ, chuyển sang người khi cần | Outcome tối đa một lần mỗi cuộc hội thoại | 0,99 USD/outcome; helpdesk Essential niêm yết 19 USD/ghế/tháng khi trả năm | https://www.intercom.com/pricing | 15/12/2026 |
| Manychat Pro | Tự động hóa tin nhắn và trả lời DM trên Messenger/WhatsApp và kênh khác | Gói tháng kèm tối đa 2.500 Active Contacts/tháng; contact vượt hạn mức tính thêm | Từ 29 USD/tháng trên bảng giá; giá thay đổi theo gói/khu vực | https://manychat.com/pricing | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage — một cuộc hội thoại tư vấn hoàn thành, tính một lần theo mã hội thoại; không tính ca đã chuyển người là hoàn thành.
2. Attribution và autonomy, bằng chứng: cả hai ở mức Trung bình theo giả định đề; log hội thoại có thể nối với lịch nhưng chưa chứng minh đăng ký là do AI, và ca khó vẫn cần người.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: chưa bán theo outcome như đăng ký khóa học vì phụ huynh và trung tâm còn ảnh hưởng lẫn nhau; metering theo hội thoại hoàn thành dễ đối chiếu hơn, gần cách Intercom tính outcome theo hội thoại và tránh tranh cãi ai tạo ra doanh thu.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid; thử nghiệm giá theo hội thoại hoàn thành trước, rồi xem dữ liệu biến động lượng dùng sau pilot.
