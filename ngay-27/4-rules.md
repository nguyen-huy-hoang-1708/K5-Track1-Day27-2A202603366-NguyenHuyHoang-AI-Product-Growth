# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

Phản xạ sai hay gặp của B2B là **giảm giá**. Đội Harbor Docs giả định 3–4 người: mỗi vế THÌ phải làm được sáng thứ Hai tới với chừng đó người.

## Luật 1 · L1 ⏹
- NẾU: L1 (ngày tới giá trị đầu tiên) > 34 ngày
- TRONG: 2 khách ký gần nhất liên tiếp (hoặc trung vị cohort tháng)
- VÀ: cả 2 khách đã qua ngày 34 kể từ ngày ký (khách chưa tới ngày 34 không tính là trễ)
- THÌ: dừng nhận yêu cầu tích hợp tuỳ biến cho khách mới cho tới khi 2 khách trễ đạt mốc L1; gán một kỹ sư ngồi cùng người phụ trách của mỗi khách trễ để chạy cuộc họp thật đầu tiên với ≥ 10 ghế trong 5 ngày làm việc
- KHÔNG THÌ: không giảm giá hay tặng thêm tháng miễn phí cho khách chưa thấy giá trị; không hứa làm thêm tính năng để "giữ chân" khách đó

## Luật 2 · L2
- NẾU: L2 (tỷ lệ ghế hoạt động hằng tuần) < 70%
- TRONG: 3 tuần liên tiếp
- VÀ: trên ≥ 3 khách đã qua 30 ngày kể từ ngày ký (≥ 120 ghế), loại trừ tuần nghỉ lễ
- THÌ: gọi cho người phụ trách của từng khách có L2 < 70%, gửi danh sách ghế rảnh, chạy buổi đào tạo 30 phút cho nhóm đó trong tuần, và đề nghị khách chuyển ghế rảnh sang người họp nhiều nhất
- KHÔNG THÌ: không giảm giá ghế; không chào khách mua thêm ghế khi họ đang có ghế rảnh; không tính hoạt động "đăng nhập" để kéo L2 lên

## Luật 3 · O2 ⏹
- NẾU: O2 (chi phí AI mỗi ghế đang dùng) > 30.000đ/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: ≥ 200 ghế hoạt động mỗi tuần (để một khách dùng bất thường không làm nhiễu số)
- THÌ: đóng băng mọi tính năng AI mới chưa ra mắt; chuyển tóm tắt của cuộc họp > 60 phút sang mô hình rẻ hơn; lập danh sách 10% ghế tốn chi phí nhất và gọi cho khách của các ghế đó trong tuần
- KHÔNG THÌ: không giới hạn số cuộc họp của mọi ghế (sẽ làm L2 tụt và khách cắt ghế khi gia hạn); không tăng giá giữa hợp đồng năm

## Luật 4 · O1 ⏹
- NẾU: O1 (giờ kỹ sư triển khai mỗi khách) > 31 giờ
- TRONG: 2 khách liên tiếp đạt mốc L1
- THÌ: dừng nhận yêu cầu tích hợp ngoài gói chuẩn (lịch, SSO, một công cụ chat) cho khách mới; viết lại danh sách bước triển khai chuẩn và tính phí riêng cho mọi tích hợp ngoài danh sách
- KHÔNG THÌ: không cắt buổi đào tạo người dùng hay bước chạy cuộc họp thật đầu tiên để tiết kiệm giờ (sẽ đẩy L1 lên đỏ)

## Luật 5 · O3 ⏹
- NẾU: O3 (ghế trung bình mỗi hợp đồng mới) < 40 ghế
- TRONG: 3 hợp đồng ký liên tiếp
- THÌ: dừng gửi báo giá dưới 40 ghế có kèm triển khai miễn phí; chuyển khách nhỏ sang gói tự cài không có công triển khai; người bán đưa lịch hoàn vốn mỗi deal vào CRM trước khi gửi báo giá
- KHÔNG THÌ: không giảm giá mỗi ghế để chốt nhanh hoặc để "lấy logo"; không kéo dài chạy thử miễn phí quá 2 tuần

## Guardrail

- Khi đẩy O2 (chi phí AI mỗi ghế đang dùng) xuống, L2 (tỷ lệ ghế hoạt động hằng tuần) không được giảm quá 5 điểm phần trăm so với 4 tuần trước và không được xuống dưới 70%; vi phạm thì việc giảm chi phí đó không tính là thắng và phải hoàn lại thay đổi.
- Khi đẩy O1 (giờ triển khai) xuống, L1 (ngày tới giá trị đầu tiên) không được vượt 34 ngày.
