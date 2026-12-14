# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

Bài đã chọn: **B · Harbor Docs**. Tôi đóng vai người vận hành Harbor Docs và hỏi "số này nằm ở hệ thống nào".

## Ba câu hỏi

- Ai trả tiền: Doanh nghiệp khách hàng, qua phòng mua sắm / trưởng bộ phận ký hợp đồng năm theo số ghế (trung bình 40 ghế × 120.000đ/ghế/tháng). Không có cá nhân nào tự trả.
- Ai dùng: Nhân viên của doanh nghiệp được phát ghế, dùng mỗi khi có cuộc họp (nhịp tuần). Người dùng không phải người ký séc: người ký là quản lý, người mở app là nhân viên.
- Chạm người dùng cuối: Không có bên trung gian. Harbor Docs bán thẳng cho doanh nghiệp, và người dùng cuối (nhân viên) dùng trực tiếp app mang tên Harbor Docs; chúng tôi có log sử dụng từng ghế. Người dùng cuối là nhân viên của khách, không phải "khách của khách", nên đây không phải B2B2C.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến từ doanh nghiệp ký hợp đồng năm theo ghế, người dùng là chính nhân viên của doanh nghiệp đó (không phải khách của họ), và chúng tôi chạm người dùng trực tiếp qua app Harbor Docs mà không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Ghi chú trung thực: bảng dưới là bộ chỉ số B2B tôi dùng để làm bài (time-to-first-value, kích hoạt ghế, chu kỳ bán, hoàn vốn, giữ doanh thu ròng …). Cần đối chiếu lại với slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 trên LMS và thêm dòng nếu slide có chỉ số khác.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Time-to-first-value (ngày từ ký tới giá trị đầu tiên) | Chưa đo được, làm được trong 2 tuần | Ngày ký có trong CRM; cần gắn sự kiện `minutes_delivered` (biên bản gửi tới người tham dự) theo ghế và khách, rồi ghép với ngày ký |
| Tỷ lệ ghế hoạt động hằng tuần | Chưa đo được, làm được trong 2 tuần | Log app có cuộc họp theo người dùng; cần ánh xạ người dùng → ghế đã mua → khách, và lọc cuộc họp thật (≥ 15 phút, ≥ 2 người) |
| Giờ kỹ sư triển khai mỗi khách | Đo được hôm nay | Khối 1: khoảng 24 giờ / 12 triệu đồng mỗi khách; số thật từ bảng chấm công dự án triển khai |
| Chi phí AI mỗi ghế đang dùng | Đo được hôm nay | Khối 1: 30.000đ/ghế đang dùng/tháng; số thật từ hoá đơn nhà cung cấp mô hình (nhận giọng nói + mô hình ngôn ngữ) chia theo log ghế |
| Số ghế mỗi hợp đồng | Đo được hôm nay | Khối 1: trung bình 40 ghế; số thật từ hợp đồng / CRM |
| Chu kỳ bán (từ lần gặp đầu tới ký) | Đo được hôm nay | Khối 1: trung bình 14 tuần; số thật từ ngày tạo cơ hội và ngày ký trong CRM |
| CAC mỗi khách | Đo được hôm nay | Khối 1: 35 triệu đồng/khách; số thật từ lương người bán + chi phí demo, chạy thử ÷ số khách ký |
| Thời gian hoàn vốn (CAC + triển khai) | Đo được hôm nay | Tính từ Khối 1: (35 + 12) triệu ÷ lãi gộp mỗi khách mỗi tháng; theo cohort cần số ghế và chi phí AI thật |
| Tỷ lệ giữ doanh thu ròng khi gia hạn (NRR) | Chưa biết cách đo | Hợp đồng năm: chưa khách nào tới kỳ gia hạn nên chưa có sự kiện nào để đo; chưa biết khách sẽ gia hạn theo ghế đã mua hay cắt về số ghế đang dùng |
| Tỷ lệ chuyển chạy thử → ký hợp đồng | Chưa đo được, làm được trong 2 tuần | CRM có giai đoạn "chạy thử" nhưng chưa ghi nhất quán; cần chuẩn hoá giai đoạn và đếm lại 1 chu kỳ |
| Runway | Đo được hôm nay | Khối 1: còn đủ chạy 9 tháng; số thật từ sổ quỹ kế toán |
