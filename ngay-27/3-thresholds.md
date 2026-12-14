# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Không dùng nguồn NGÀNH: tôi không có số benchmark trong deck cho đúng các chỉ số này, nên không bịa; dùng TỰ TÍNH từ Khối 1 và TỰ ĐO.

**Khối 1 (Bài B · Harbor Docs) dùng để tính:** giá 120.000đ/ghế/tháng, hợp đồng năm · 40 ghế/khách · chi phí AI 30.000đ/ghế đang dùng/tháng · triển khai 12 triệu đồng (24 giờ kỹ sư) · CAC 35 triệu đồng/khách · chu kỳ bán 14 tuần · runway 9 tháng · mục tiêu hoàn vốn (CAC + triển khai) ≤ 12 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Ngày tới giá trị đầu tiên | ≤ 19 ngày | 20–34 ngày | > 34 ngày | TỰ TÍNH: xem phép tính L1 | Mỗi khách cần 8 tuần dùng ổn định (2 chu kỳ đo 4 tuần của L2) trước cổng 90 ngày; khách ký ngày 0 chỉ còn 34 ngày cho L1, khách ký giữa tháng còn 19 ngày. |
| L2 | Tỷ lệ ghế hoạt động hằng tuần | ≥ 90% | 70–89% | < 70% | TỰ TÍNH: xem phép tính L2 (có giả định khách cắt về số ghế đang dùng khi gia hạn) | Hoàn vốn ≤ 12 tháng cần mở rộng lên 44 ghế, mà khách chỉ mua thêm ghế khi ghế rảnh ≤ 4/40 (≥ 90%); dưới 70% thì ≥ 12 ghế rảnh, mất ≈ 17,3 triệu doanh thu năm 2 ≈ một nửa CAC một khách mới. |
| O1 | Giờ kỹ sư triển khai mỗi khách | ≤ 24 giờ | 25–31 giờ | > 31 giờ | TỰ TÍNH: xem phép tính O1 | 24 giờ là ngân sách triển khai trong Khối 1; vượt quá 7,2 giờ là đã ăn hết một tháng lãi gộp của khách (3,6 triệu), kéo hoàn vốn thêm ≥ 1 tháng. |
| O2 | Chi phí AI mỗi ghế đang dùng | ≤ 22.000đ/tháng | 22.001–30.000đ/tháng | > 30.000đ/tháng | TỰ TÍNH: xem phép tính O2 | Với 40 ghế dùng đủ, hoàn vốn ≤ 12 tháng chỉ đạt khi chi phí AI ≤ 22.000đ; 30.000đ là mức kế hoạch (hoàn vốn 13,1 tháng) nên chỉ được vàng, vượt mức kế hoạch là đỏ. |
| O3 | Ghế trung bình mỗi hợp đồng mới | ≥ 44 ghế | 40–43 ghế | < 40 ghế | TỰ TÍNH: xem phép tính O3 | Ở chi phí AI kế hoạch, mỗi ghế cho 90.000đ lãi gộp/tháng; cần 3,92 triệu/tháng để hoàn vốn 47 triệu trong 12 tháng → 44 ghế; dưới 40 ghế là tệ hơn cả kế hoạch Khối 1. |
| G1 | Tỷ lệ giữ doanh thu ròng khi gia hạn (NRR) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2027 (kỳ gia hạn quý đầu tiên của cohort ký tháng 12/2026), dự kiến có mốc ngày 14/06/2028 | Hợp đồng năm nên chưa khách nào gia hạn; không có benchmark trong tay cho đúng sản phẩm này, đặt số bây giờ là đoán. |
| G2 | Thời gian hoàn vốn (CAC + triển khai) | ≤ 12 tháng | 12,1–13,1 tháng | > 13,1 tháng | TỰ TÍNH: xem phép tính G2 | 12 tháng là mục tiêu công ty trong Khối 1; 13,1 tháng là kết quả của chính kế hoạch Khối 1 (40 ghế dùng đủ), nên tệ hơn kế hoạch là đỏ. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Đã tự bấm lại từng dòng.

### G2

- Doanh thu mỗi khách mỗi tháng = 40 ghế × 120.000đ = 4.800.000đ
- Chi phí AI mỗi khách mỗi tháng (40 ghế dùng đủ) = 40 × 30.000đ = 1.200.000đ
- Lãi gộp mỗi khách mỗi tháng = 4.800.000 − 1.200.000 = 3.600.000đ
- Chi phí phải hoàn vốn = CAC 35.000.000 + triển khai 12.000.000 = 47.000.000đ
- Hoàn vốn theo kế hoạch Khối 1 = 47.000.000 ÷ 3.600.000 ≈ 13,1 tháng → kế hoạch đã trượt mục tiêu 12 tháng
- Xanh ≤ 12 tháng (mục tiêu Khối 1) · Vàng 12,1–13,1 (bằng kế hoạch) · Đỏ > 13,1 (tệ hơn kế hoạch)

### O2

- Lãi gộp tối thiểu mỗi tháng để hoàn vốn ≤ 12 tháng = 47.000.000 ÷ 12 ≈ 3.916.700đ
- Chi phí AI tối đa mỗi khách = 4.800.000 − 3.916.700 = 883.300đ
- Chi phí AI tối đa mỗi ghế đang dùng (40 ghế dùng đủ) = 883.300 ÷ 40 ≈ 22.080đ → làm tròn xuống 22.000đ
- Kiểm: 40 × (120.000 − 22.000) = 3.920.000đ; 47.000.000 ÷ 3.920.000 ≈ 11,99 tháng ≤ 12 ✓
- Đỏ > 30.000đ: mức kế hoạch Khối 1; vượt nó thì hoàn vốn > 13,1 tháng (G2 đỏ)
- Lưu ý: chi phí AI chỉ tính trên ghế đang dùng, nên ghế rảnh làm hoàn vốn "đẹp" hơn. Đây là lý do có guardrail ở Trạm 4: không được hạ O2 bằng cách để L2 tụt.

### O3

- Lãi gộp mỗi ghế mỗi tháng (chi phí AI kế hoạch) = 120.000 − 30.000 = 90.000đ
- Số ghế tối thiểu = 3.916.700 ÷ 90.000 ≈ 43,5 → 44 ghế
- Kiểm: 44 × 90.000 = 3.960.000đ; 47.000.000 ÷ 3.960.000 ≈ 11,9 tháng ≤ 12 ✓
- Vàng 40–43 ghế: 40 ghế là kế hoạch Khối 1 (hoàn vốn 13,1 tháng) · Đỏ < 40 ghế: 39 × 90.000 = 3.510.000đ; 47.000.000 ÷ 3.510.000 ≈ 13,4 tháng > 13,1

### O1

- Đơn giá một giờ kỹ sư = 12.000.000 ÷ 24 giờ = 500.000đ/giờ
- Xanh ≤ 24 giờ = ngân sách triển khai trong Khối 1
- Một tháng lãi gộp của khách = 3.600.000đ ÷ 500.000đ/giờ = 7,2 giờ
- Đỏ > 24 + 7,2 ≈ 31 giờ: vượt mức này, phần vượt đã ăn hết ≥ 1 tháng lãi gộp, hoàn vốn ≥ (47.000.000 + 3.600.000) ÷ 3.600.000 ≈ 14,1 tháng

### L1

- Cổng 90 ngày cần mỗi khách của cohort tháng đầu có 8 tuần dùng ổn định sau giá trị đầu tiên, để L2 có đủ 2 chu kỳ đo 4 tuần (giả định của tôi: 2 chu kỳ, giống quy tắc TỰ ĐO của bài)
- 8 tuần = 8 × 7 = 56 ngày
- Khách ký ngày 0 của cohort: L1 tối đa = 90 − 56 = 34 ngày → Đỏ > 34 ngày
- Khách ký giữa tháng (ngày 15): L1 tối đa = 90 − 15 − 56 = 19 ngày → Xanh ≤ 19 ngày
- Kiểm với Khối 1: 34 ngày ≈ 1,1 tháng; ngân sách 24 giờ triển khai ÷ 34 ngày ≈ 0,7 giờ/ngày, đủ cho một kỹ sư làm song song vài khách

### L2

- Từ O3: hoàn vốn ≤ 12 tháng cần 44 ghế, tức khách 40 ghế phải mua thêm 44 − 40 = 4 ghế
- Khách chỉ mua thêm ghế khi không còn ghế rảnh để chuyển cho người mới: ghế rảnh ≤ 4 → tỷ lệ hoạt động ≥ (40 − 4) ÷ 40 = 90% → Xanh ≥ 90%
- Giả định (cần kiểm ở kỳ gia hạn đầu tiên, G1): khi gia hạn, khách cắt về số ghế đang dùng
- Ở 70%: ghế rảnh = 40 × 30% = 12 ghế; doanh thu năm 2 mất = 12 × 120.000 × 12 = 17.280.000đ
- 17.280.000 ÷ CAC 35.000.000 ≈ 0,49 → mất gần một nửa chi phí đi bán một khách mới → Đỏ < 70%
