# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). Tô màu bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md), theo đúng ngưỡng đã commit ở `3-thresholds.md` (commit "Tram 1-3: mo hinh, chi so, nguong"), không sửa ngưỡng.

- Sản phẩm: Harbor Docs
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Ngày tới giá trị đầu tiên · hiện 41 ngày (trung vị 5 khách đã đạt; P6 đã 46 ngày chưa đạt) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Ngày tới giá trị đầu tiên | 41 ngày: trung vị của 18, 25, 41, 52, 67; P6 chưa đạt ở ngày 46 nên trung vị thật ≥ 41; 2 khách gần nhất 67 và > 46 | ≤ 19 / 20–34 / > 34 ngày | TỰ TÍNH | L2, G1 | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ ghế hoạt động hằng tuần | 44,2%: (71 + 64 + 55 + 38 + 22 + 15) ÷ 6 ≈ 44,2%; chỉ 1/6 khách ≥ 70% | ≥ 90% / 70–89% / < 70% | TỰ TÍNH | G1, O3 | ĐỎ |
| VẬN HÀNH | O1 | Giờ kỹ sư triển khai mỗi khách | chưa có số: Khối 2 không có chấm công triển khai | ≤ 24 / 25–31 / > 31 giờ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O2 | Chi phí AI mỗi ghế đang dùng | chưa có số: Khối 2 không có hoá đơn AI | ≤ 22.000 / 22.001–30.000 / > 30.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O3 | Ghế trung bình mỗi hợp đồng mới | 80 ghế: (120 + 40) ÷ 2 = 80; mẫu 2 hợp đồng, K2 đúng 40 ghế | ≥ 44 / 40–43 / < 40 ghế | TỰ TÍNH | G2 | XANH |
| KẾT QUẢ | G1 | Giữ doanh thu ròng khi gia hạn | chưa có số: chưa khách nào tới kỳ gia hạn | chưa có mốc | TỰ ĐO | | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn (CAC + triển khai) | chưa có số: thiếu chi phí AI và giờ triển khai thật của K1, K2 | ≤ 12 / 12,1–13,1 / > 13,1 tháng | TỰ TÍNH | | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 > 34 ngày TRONG 2 khách ký gần nhất liên tiếp VÀ cả 2 đã qua ngày 34 THÌ dừng nhận tích hợp tuỳ biến cho khách mới, gán kỹ sư chạy cuộc họp thật đầu tiên với ≥ 10 ghế trong 5 ngày KHÔNG THÌ giảm giá, tặng tháng miễn phí hay hứa tính năng mới.
2. NẾU L2 < 70% TRONG 3 tuần liên tiếp VÀ trên ≥ 3 khách đã qua 30 ngày THÌ gọi người phụ trách từng khách, gửi danh sách ghế rảnh, đào tạo 30 phút, chuyển ghế KHÔNG THÌ giảm giá ghế, chào mua thêm ghế hay đếm "đăng nhập" là hoạt động.
3. ⏹ NẾU O2 > 30.000đ/tháng TRONG 2 tuần liên tiếp VÀ ≥ 200 ghế hoạt động THÌ đóng băng tính năng AI mới, chuyển cuộc họp > 60 phút sang mô hình rẻ hơn KHÔNG THÌ giới hạn số cuộc họp của mọi ghế hay tăng giá giữa hợp đồng.
4. ⏹ NẾU O1 > 31 giờ TRONG 2 khách liên tiếp THÌ dừng nhận tích hợp ngoài gói chuẩn, tính phí riêng tích hợp ngoài danh sách KHÔNG THÌ cắt buổi đào tạo hay bước chạy cuộc họp thật đầu tiên.
5. ⏹ NẾU O3 < 40 ghế TRONG 3 hợp đồng liên tiếp THÌ dừng báo giá dưới 40 ghế có triển khai miễn phí, chuyển khách nhỏ sang gói tự cài KHÔNG THÌ giảm giá mỗi ghế để chốt nhanh hay kéo dài chạy thử quá 2 tuần.

- GUARDRAIL: Khi đẩy O2 xuống, L2 không được giảm quá 5 điểm % so với 4 tuần trước và không dưới 70%; khi đẩy O1 xuống, L1 không được vượt 34 ngày.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì 2 khách gần nhất trong Khối 2 đều vượt ngưỡng đỏ 34 ngày và đều đã qua ngày 34: P5 mất 67 ngày, P6 đã 46 ngày vẫn chưa có giá trị. L2 cũng đỏ (44,2%) nhưng Khối 2 chỉ có một lần đo, chưa đủ 3 tuần liên tiếp nên Luật 2 chưa chạy.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L1 · Ngày tới giá trị đầu tiên | ≥ 2 trong 3 khách P6, K1, K2 đạt mốc L1 (≥ 25% ghế nhận biên bản họp thật) trong ≤ 34 ngày; ghi lại lý do trễ của từng khách (tích hợp, người phụ trách, hay không có nhu cầu) | File xuất sự kiện `minutes_delivered` theo ghế, ghép ngày ký trong CRM, cùng ghi chú lý do trễ của từng khách | FIX: thu gói triển khai về 3 tích hợp chuẩn và chạy cuộc họp thật ngay tuần đầu (lần FIX duy nhất cho vấn đề L1) |
| Ngày 60 (12/02/2027) | L2 · Tỷ lệ ghế hoạt động hằng tuần | ≥ 70% trung bình 4 tuần trên 160 ghế của K1, K2 | Báo cáo L2 hằng tuần từ log app (ghế có cuộc họp thật và mở biên bản) | PIVOT: thôi bán ghế cho cả công ty, chỉ bán cho nhóm họp nhiều (bán hàng, chăm sóc khách) theo gói nhỏ hơn |
| Ngày 90 (14/03/2027) | G2 · Thời gian hoàn vốn (CAC + triển khai) | Dự phóng hoàn vốn của K1, K2 ≤ 13,1 tháng, dùng chi phí AI, giờ triển khai và CAC thật | Bảng tính hoàn vốn từ hoá đơn AI tháng 12–02, chấm công triển khai, chi phí bán hàng và hợp đồng K1, K2 | KILL: dừng bán hợp đồng ghế có triển khai cho doanh nghiệp |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 L2 của K1 và K2 vẫn dưới 50% trong 4 tuần liên tiếp, dừng bán Harbor Docs theo hợp đồng ghế cho doanh nghiệp và dùng 6 tháng runway còn lại cho hướng khác.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O1 · Giờ kỹ sư triển khai mỗi khách | Bắt buộc kỹ sư chấm công theo mã dự án từng khách (K1, K2, P6) | 28/12/2026 (2 tuần chấm công đầu) |
| O2 · Chi phí AI mỗi ghế đang dùng | Xuất hoá đơn nhà cung cấp nhận giọng nói và mô hình ngôn ngữ theo ngày, gắn mã khách; ghép với số ghế hoạt động L2 | 21/12/2026 (1 tuần hoá đơn đầu) |
| G1 · Giữ doanh thu ròng khi gia hạn | Chờ kỳ gia hạn đầu tiên của hợp đồng năm; ghi số ghế trước và sau gia hạn | 14/12/2027 (mốc ở 14/06/2028 sau 2 chu kỳ) |
| G2 · Thời gian hoàn vốn (CAC + triển khai) | Cần O1, O2 thật và CAC thật của K1, K2 (lương người bán + chi phí demo, chạy thử) | 14/03/2027 (cổng ngày 90) |
| Điểm mù chưa có trên bảng: tỷ lệ qua bước duyệt an toàn / phòng mua hàng | Khối 2 cho thấy 2/7 cơ hội chết ở bước này; cần chuẩn hoá giai đoạn trong CRM và ghi lý do thua | 11/01/2027 (4 tuần ghi CRM) |

Ghi chú định nghĩa: Khối 2 đo L1 theo "biên bản được dùng trong họp giao ban", gần nhưng không trùng định nghĩa của tôi (≥ 25% ghế nhận biên bản họp thật). Tôi dùng số Khối 2 làm số thay thế, và đo lại đúng định nghĩa từ cổng ngày 30.
