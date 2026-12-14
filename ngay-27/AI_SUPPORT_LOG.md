# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5), chạy trong repo này. Khai thật: AI soạn bản nháp của cả 5 trạm theo đề và RUBRIC; tôi đọc lại, kiểm số và chịu trách nhiệm về lựa chọn cuối cùng.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài B · Harbor Docs và chốt loại B2B | AI đề xuất, tôi duyệt | Đối chiếu ba câu hỏi: người ký là doanh nghiệp, người dùng là nhân viên của họ, không có trung gian → B2B, không phải B2B2C |
| Bảng bộ chỉ số B2B ở Trạm 1 | AI soạn | AI không đọc được deck Day 27 trên LMS; tôi phải đối chiếu lại với slide "Bộ chỉ số B2C / B2B / B2B2C" và thêm dòng còn thiếu |
| Chọn 7 chỉ số, phân tầng 2 báo sớm · 3 vận hành · 2 kết quả | AI soạn, tôi quyết | Từ chối thêm "NPS" và "số cuộc họp được ghi" vì không viết được cột `predicts` có độ trễ; giữ O2 làm chỉ số chi phí AI đọc theo tuần, trước khi lãi gộp tháng hiện ra |
| Phép tính hoàn vốn G2 (47 triệu ÷ 3,6 triệu ≈ 13,1 tháng) | AI tính, tôi kiểm | Tự bấm lại: 40 × 90.000 = 3.600.000; 47.000.000 ÷ 3.600.000 = 13,06. Phát hiện chính kế hoạch Khối 1 đã trượt mục tiêu 12 tháng, nên mức kế hoạch chỉ được VÀNG |
| Ngưỡng O2 ≤ 22.000đ và O3 ≥ 44 ghế | AI tính, tôi kiểm | Kiểm ngược: 40 × (120.000 − 22.000) = 3.920.000 → 11,99 tháng; 44 × 90.000 = 3.960.000 → 11,9 tháng; 43 ghế ra 12,1 tháng nên phải làm tròn lên 44 |
| Ngưỡng L1 (19 / 34 ngày) và L2 (90% / 70%) | AI suy, tôi giữ kèm giả định | Hai ngưỡng này có giả định (8 tuần dùng ổn định trước cổng 90 ngày; khách cắt về số ghế đang dùng khi gia hạn); ghi rõ giả định trong phép tính thay vì gọi là số chắc |
| Không dùng nguồn NGÀNH | AI đề xuất, tôi đồng ý | Không có số benchmark trong deck cho đúng các chỉ số này; bịa benchmark là số không truy được nguồn, nên dùng TỰ TÍNH và TỰ ĐO (G1) |
| Viết 5 luật và guardrail | AI soạn, tôi soát | Kiểm từng vế KHÔNG THÌ chặn phản xạ B2B là giảm giá (luật 1, 2, 5); giữ guardrail O2 ↔ L2 vì chi phí AI chỉ tính trên ghế đang dùng, hạ chi phí bằng cách để ghế rảnh là thắng giả |
| Red-team luật: lo một khách dùng bất thường làm O2 nhiễu | AI tự phản biện | Thêm vế VÀ "≥ 200 ghế hoạt động" ở Luật 3; Luật 2 thêm "loại trừ tuần nghỉ lễ" để tránh báo động giả dịp Tết |
| Tô màu dashboard bằng Khối 2 | AI tô, tôi kiểm | Mở Khối 2 chỉ sau commit ngưỡng; trung vị L1 của 18, 25, 41, 52, 67 = 41; L2 = 265 ÷ 6 ≈ 44,2%; O3 = 160 ÷ 2 = 80; không sửa ngưỡng nào sau khi thấy số |
| Chọn luật chạy đầu tiên | AI đề xuất, tôi quyết | Luật 2 không chạy dù L2 đỏ vì Khối 2 chỉ có 1 lần đo (luật cần 3 tuần); Luật 1 đủ điều kiện vì P5, P6 là 2 khách liên tiếp đều đã qua ngày 34 |
