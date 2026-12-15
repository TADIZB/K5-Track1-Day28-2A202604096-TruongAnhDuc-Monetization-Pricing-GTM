# Trạm 5 · Vì sao họ tin (ô 4)

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Hệ thống vẫn có thể trả lời sai. Trong pilot, bot chỉ trả lời từ bảng học phí/lịch đã được trung tâm duyệt; câu ngoài nguồn, yêu cầu tư vấn riêng hoặc khiếu nại phải chuyển người. Trung tâm có nút tạm dừng bot, và hai bên cùng rà log lỗi trước khi mở rộng. Tỷ lệ lỗi thực tế hiện chưa được đo.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Tin nhắn phụ huynh có thể chứa tên, số liên lạc, nhu cầu học và lịch hẹn. Chưa chốt nhà cung cấp mô hình hoặc điều khoản lưu giữ trong repo này, nên chưa cam kết dữ liệu không dùng để huấn luyện. Trước pilot phải xác nhận bằng hợp đồng/API terms, giới hạn quyền truy cập, thời hạn xóa và không đưa dữ liệu định danh vào công cụ AI công cộng.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Chưa có quy trình vận hành hay điều khoản bàn giao đã ký. Đề xuất pilot lưu bản xuất hội thoại/lịch thuộc trung tâm ở định dạng CSV/JSON, để trung tâm giữ bản sao và có thể tải khi chấm dứt; trước khi bán phải thống nhất nơi lưu, thời hạn xóa và người chịu trách nhiệm xóa bản của nhà cung cấp.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Trương Anh Đức: lập eval tiếng Việt trên hội thoại giả lập/được phép, ghi đúng-sai và quy tắc chuyển người trước 30/12/2026. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Trương Anh Đức: viết ma trận lỗi, người phê duyệt nội dung và quyền tạm dừng cho trung tâm trước 30/12/2026. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Trương Anh Đức: mô tả rollback về trả lời thủ công, cảnh báo và điều kiện dừng pilot trước 30/12/2026. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Chưa có | Trương Anh Đức: đối chiếu chi phí pilot thực tế với bảng giả định 3.429.588đ/tháng trước 30/12/2026. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Trương Anh Đức: dựng dashboard containment, lỗi, chuyển người, lịch xác nhận và chi phí trước 30/12/2026. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Chưa có | Trương Anh Đức: gửi bản mẫu 3 chỉ số bên dưới cho một giám đốc trung tâm rà soát trước 30/12/2026. |

## Báo cáo tháng gửi người giữ tiền

Các con số sau là mục tiêu/ước tính từ đề A, không phải kết quả vận hành đã đạt.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---:|---|
| Tin nhắn tư vấn được xử lý ngoài giờ | 3.000 cuộc thử; mục tiêu 2.100 tự trả lời xong ở mức containment 70% | Cho biết bao nhiêu lượt ca tối được phủ và bao nhiêu lượt vẫn cần tư vấn viên. |
| Lịch học thử được tạo qua trợ lý | 180 lịch theo tình huống đề | Nối hoạt động tư vấn với cơ hội tuyển sinh; trung tâm cần xác nhận lịch đã đến học. |
| Doanh thu gộp từ lịch học thử | 324.000.000đ giả định (180 × 30% × 6.000.000đ/khóa) | Giúp so với 18.000.000đ lương ca tối; đây là giá trị quy gán theo giả định, chưa chứng minh nguyên nhân. |
