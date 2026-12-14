# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 (Time-to-first-value) > 30 ngày
- TRONG: 3 khách triển khai liên tiếp gần nhất
- VÀ: có ≥ 3 doanh nghiệp đang triển khai hoặc vừa hoàn tất pilot trong 60 ngày gần nhất
- THÌ: Tạm dừng mở thêm slot triển khai cho khách mới trong 2 tuần; CS Lead và Engineering Lead gọi trực tiếp cho champion của 3 khách bị chậm để hoàn tất tích hợp lịch họp/SSO và chạy buổi đào tạo 30 phút cho nhóm đầu tiên ngay sáng thứ Hai.
- KHÔNG THÌ: Không giảm giá hợp đồng hay tặng thêm tháng miễn phí để xoa dịu khách trong khi nút cổ chai onboarding chưa được tháo gỡ.

## Luật 2 · L2 ⏹
- NẾU: L2 (Tỷ lệ chuyển đổi Pilot sang ký hợp đồng) < 22%
- TRONG: 4 tuần liên tiếp
- VÀ: có ≥ 6 doanh nghiệp kết thúc pilot trong 60 ngày gần nhất
- THÌ: Dừng ngay việc mở pilot mới cho các doanh nghiệp không có người duyệt ngân sách tham gia buổi kickoff; Sales Lead gọi phỏng vấn toàn bộ khách rớt pilot trong tuần để siết lại bộ tiêu chí chọn lọc khách chạy thử.
- KHÔNG THÌ: Không giảm giá xuống dưới 120.000đ/ghế/tháng hoặc kéo dài thời gian pilot miễn phí quá 14 ngày để cố chốt đơn.

## Luật 3 · O1
- NẾU: O1 (Tỷ lệ ghế đang dùng) < 45%
- TRONG: 3 tuần liên tiếp
- VÀ: khách đã hoàn tất triển khai được ≥ 30 ngày
- THÌ: Tổ chức buổi hướng dẫn 30 phút trực tiếp cho các trưởng phòng có tỷ lệ dùng thấp và bật nhắc gửi biên bản mẫu tự động qua email/Slack cho từng nhân viên chưa tạo biên bản trong tuần tới.
- KHÔNG THÌ: Không chi thêm ngân sách bán hàng để đẩy ký thêm hợp đồng mới khi khách hiện hữu đang bỏ trống hơn nửa số ghế đã mua.

## Luật 4 · O2
- NẾU: O2 (Chi phí AI trên mỗi ghế đang dùng) > 36.000đ/ghế/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: có ≥ 100 ghế đang dùng trên toàn hệ thống
- THÌ: Chuyển tác vụ tóm tắt cuộc họp dưới 45 phút sang mô hình LLM nhẹ hơn, bật bộ đệm (caching) cho prompt hệ thống và đặt giới hạn ghi âm tự động 120 phút mỗi cuộc họp vào sáng thứ Hai.
- KHÔNG THÌ: Không tăng giá hợp đồng giữa kỳ với khách đang dùng hoặc tắt đột ngột tính năng tóm tắt lõi mà chưa thông báo.

## Luật 5 · O3 ⏹
- NẾU: O3 (Giờ kỹ sư triển khai mỗi khách) > 30 giờ/khách
- TRONG: 3 khách triển khai hoàn tất liên tiếp
- VÀ: công triển khai quy đổi vượt 15.000.000đ/khách (tính theo 500.000đ/giờ)
- THÌ: Đóng băng mọi yêu cầu tuỳ chỉnh tích hợp riêng (custom integration) cho khách dưới 60 ghế và chuyển toàn bộ khách mới sang quy trình tự cấu hình chuẩn hoá bằng tài liệu và script có sẵn.
- KHÔNG THÌ: Không tuyển thêm kỹ sư triển khai hay rút kỹ sư sản phẩm lõi đi làm thủ công cho từng khách lẻ khi runway chỉ còn 9 tháng.

## Guardrail

- Khi đẩy giảm chi phí AI mỗi ghế (O2 ≤ 22.000đ/ghế/tháng) bằng cách đổi sang mô hình nhẹ hơn, tỷ lệ ghế đang dùng (O1) không được giảm quá 5 điểm phần trăm so với trung bình 4 tuần trước và không được tụt dưới 55%; vượt ngưỡng này thì hoàn tác thay đổi mô hình ngay lập tức (không tính là thắng).
- Khi đẩy rút ngắn giờ kỹ sư triển khai (O3 ≤ 16 giờ/khách) bằng quy trình tự cấu hình, thời gian đạt giá trị đầu tiên (L1 TTFV) không được vượt quá 21 ngày; vượt thì phải bổ sung lại hỗ trợ trực tiếp cho bước gây nghẽn.
