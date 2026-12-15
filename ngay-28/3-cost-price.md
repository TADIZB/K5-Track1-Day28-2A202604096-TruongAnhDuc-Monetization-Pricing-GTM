# Trạm 3 · Chi phí và giá (ô 2, phần số)

Các số dưới đây lấy từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Tỷ giá là giả định đề bài 26.000đ/USD; tình huống A là giả định, chưa phải số đo khách hàng.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---:|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.633đ | cost, B40 |
| Giá sàn (3 ×) | 4.899đ/job | price, B23/B24 |
| Giá trần (nhân công, mức cao) | 6.000đ/job | price, B29/B30 |
| Giá bán đề xuất | 5.500đ/job hoàn thành | price, B6 |
| Biên lãi gộp | 70,3% | price, B21 |
| Ngưỡng sống còn | 52,0% containment (eval giả định hiện tại: 70%) | price, B34/B33 |
| Eval hiện tại | 70% containment theo giả định đề A, chưa xác minh bằng eval sản phẩm | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---:|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0262 USD | cost, B20 |
| Cache tiết kiệm | 47,6% | cost, B21 |
| Tổng chi phí một tháng | 3.429.588đ | cost, B38 |
| Chi phí mỗi job thử | 1.143đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): tư vấn viên của trung tâm xử lý 900 cuộc chuyển người, còn startup chịu QA nội bộ 22.500đ/tháng; nếu nhận cả ca chuyển, chi phí tăng thêm 540.000đ/tháng theo giả định 6 phút/ca.

Chi phí có đủ bốn lớp: API 2.043.600đ, retry 163.488đ, hạ tầng 1.200.000đ và QA/HITL 22.500đ. Tổng 3.429.588đ chia cho 2.100 cuộc hoàn thành, không phải 3.000 lượt thử. Retry 8% và containment 70% là giả định tình huống; cần xác nhận trong pilot.

## Giá trần: chọn cách nào

- Lý do chọn: theo nhân công, hai tư vấn viên tốn 18.000.000đ/tháng nên khoảng tham chiếu là 9.000.000–12.600.000đ; giá trị lịch học thử giả định là 324.000.000đ/tháng nên khoảng theo giá trị là 32.400.000–81.000.000đ. Chọn trần nhân công mức cao 12.600.000đ (6.000đ × 2.100 job), vì chủ trung tâm có thể tự đối chiếu với khoản lương đang chi. Giá 5.500đ nằm giữa sàn 4.899đ và trần 6.000đ/job.

## Ngưỡng sống còn

- Một câu: với giá 5.500đ/job và chi phí tháng 3.429.588đ, containment phải đạt ít nhất 52,0% để biên gộp đạt 60%; mức giả định 70% cao hơn ngưỡng 18,0 điểm phần trăm, nhưng phải đo lại bằng eval trước khi cam kết với trung tâm.
