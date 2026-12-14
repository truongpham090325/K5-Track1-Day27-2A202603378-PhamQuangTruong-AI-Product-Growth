# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

- Sản phẩm: Harbor Docs
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Time-to-first-value (TTFV) · hiện 41 ngày (trung vị P1–P5; P6 đã 46 ngày chưa xong) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Time-to-first-value (TTFV) | 41 ngày (trung vị 18, 25, 41, 52, 67; P6 đã 46 ngày chưa xong) | ≤ 14 / 15–30 / > 30 ngày | NGÀNH | O1 và G1 · trễ 4–8 tuần | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ chuyển đổi Pilot sang ký hợp đồng | 40% (2 ký thật ÷ 5 khách chạy thử xong) | ≥ 35% / 22%–34,9% / < 22% | NGÀNH | G1 · trễ 6–14 tuần | XANH |
| VẬN HÀNH | O1 | Tỷ lệ ghế đang dùng (Active Seat Ratio) | 44,2% (TB 6 khách: (71+64+55+38+22+15)÷6) | ≥ 65% / 45%–64,9% / < 45% | NGÀNH | G2 · trễ 8–16 tuần | ĐỎ |
| VẬN HÀNH | O2 | Chi phí AI trên mỗi ghế đang dùng | Chưa có số thực tế tháng đầu trong Khối 2 | ≤ 22.000đ / 22.001–36.000đ / > 36.000đ | TỰ TÍNH | G1 · trễ 2–4 tuần | XÁM |
| VẬN HÀNH | O3 | Giờ kỹ sư triển khai mỗi khách | Chưa có log giờ kỹ sư thực tế trong Khối 2 | ≤ 16 / 17–30 / > 30 giờ | TỰ TÍNH | G1 · trễ 4–6 tuần | XÁM |
| KẾT QUẢ | G1 | Thời gian hoàn vốn CAC + triển khai | Chưa đủ số CAC, triển khai và AI thực tế của K1 (120 ghế) & K2 (40 ghế) | ≤ 12 / 12,1–14 / > 14 tháng | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Biên lãi gộp thực tế (Gross Margin) | Chưa có hoá đơn AI thực tế tháng đầu trong Khối 2 | ≥ 75% / 70%–74,9% / < 70% | TỰ TÍNH · NGÀNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 > 30 ngày TRONG 3 khách triển khai liên tiếp gần nhất VÀ có ≥ 3 doanh nghiệp đang triển khai hoặc vừa hoàn tất pilot trong 60 ngày gần nhất THÌ tạm dừng mở thêm slot triển khai mới 2 tuần để CS Lead và Engineering Lead trực tiếp tháo nghẽn tích hợp và đào tạo 30 phút cho 3 khách chậm KHÔNG THÌ không giảm giá hợp đồng hay tặng thêm tháng miễn phí.
2. ⏹ NẾU L2 < 22% TRONG 4 tuần liên tiếp VÀ có ≥ 6 doanh nghiệp kết thúc pilot trong 60 ngày gần nhất THÌ dừng mở pilot cho doanh nghiệp không có người duyệt ngân sách dự kickoff và phỏng vấn toàn bộ khách rớt pilot KHÔNG THÌ không giảm giá dưới 120.000đ/ghế/tháng hoặc kéo dài pilot miễn phí quá 14 ngày.
3. NẾU O1 < 45% TRONG 3 tuần liên tiếp VÀ khách đã triển khai xong ≥ 30 ngày THÌ tổ chức đào tạo 30 phút cho trưởng phòng có tỷ lệ dùng thấp và bật nhắc biên bản mẫu qua email/Slack KHÔNG THÌ không chi thêm ngân sách bán hàng đẩy ký mới khi khách cũ bỏ trống hơn nửa số ghế.
4. NẾU O2 > 36.000đ/ghế/tháng TRONG 2 tuần liên tiếp VÀ có ≥ 100 ghế đang dùng THÌ chuyển họp dưới 45 phút sang LLM nhẹ hơn, bật cache prompt hệ thống và giới hạn ghi âm tự động 120 phút/cuộc họp KHÔNG THÌ không tăng giá giữa kỳ hoặc tắt đột ngột tính năng tóm tắt lõi.
5. ⏹ NẾU O3 > 30 giờ/khách TRONG 3 khách triển khai hoàn tất liên tiếp VÀ công triển khai quy đổi > 15.000.000đ/khách THÌ đóng băng mọi yêu cầu tuỳ chỉnh tích hợp riêng cho khách dưới 60 ghế và chuyển sang quy trình tự cấu hình chuẩn hoá KHÔNG THÌ không tuyển thêm kỹ sư triển khai hay rút kỹ sư sản phẩm lõi làm thủ công khi runway còn 9 tháng.

- GUARDRAIL: Khi đẩy giảm chi phí AI (O2 ≤ 22.000đ/ghế) bằng mô hình nhẹ hơn, tỷ lệ ghế đang dùng (O1) không được giảm quá 5 điểm phần trăm so với trung bình 4 tuần trước và không dưới 55%; khi đẩy giảm giờ kỹ sư (O3 ≤ 16 giờ), L1 (TTFV) không được vượt 21 ngày.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì trong Khối 2 có 4 khách liên tiếp P3–P6 đều vượt ngưỡng Đỏ L1 > 30 ngày (41, 52, 67 ngày và P6 đã 46 ngày chưa xong; trung vị 5 khách hoàn tất là 41 ngày), đủ điều kiện kích hoạt ngay (trong khi O1 mới có ảnh chụp 1 tuần, chưa đủ cửa sổ 3 tuần liên tiếp của Luật 3).

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Time-to-first-value (TTFV) | ≤ 25 ngày cho 3 khách triển khai kế tiếp | Log ngày ký trên CRM và timestamp 3 biên bản họp thật đầu tiên của từng khách trên hệ thống sản phẩm | FIX: chuẩn hoá kịch bản tích hợp SSO/lịch họp và bỏ cấu hình thủ công trong 14 ngày (chỉ FIX một lần cho L1) |
| Ngày 60 | O1 · Tỷ lệ ghế đang dùng (Active Seat Ratio) | ≥ 55% ghế đã cấp tạo ≥ 2 biên bản họp thật/tuần | Báo cáo truy vấn sự kiện sản phẩm hằng tuần xuất theo từng tài khoản doanh nghiệp đã chạy ≥ 30 ngày | PIVOT: chuyển luồng dùng từ app riêng sang bot tự động vào họp và gửi biên bản qua Slack/Teams |
| Ngày 90 | G1 · Thời gian hoàn vốn CAC + triển khai | ≤ 12 tháng | Báo cáo kinh tế đơn vị chốt sổ quý của Finance kèm hoá đơn API AI và bảng chấm công giờ kỹ sư triển khai | KILL: dừng mở rộng đội bán hàng B2B trực tiếp và đóng kênh bán hợp đồng năm hiện tại để bảo toàn 6 tháng runway |

- KILL CRITERIA: Đến ngày 14/03/2027 (Ngày 90, khi runway chỉ còn 6 tháng), nếu thời gian hoàn vốn G1 vẫn > 14 tháng hoặc trung vị L1 vẫn > 30 ngày dù đã qua một vòng FIX, dừng mô hình bán B2B trực tiếp hiện tại và chuyển hướng trước khi cạn tiền.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O2 · Chi phí AI trên mỗi ghế đang dùng | Gắn mã định danh tài khoản vào từng lệnh gọi API ASR + LLM và đối chiếu hoá đơn nhà cung cấp AI theo tuần | 28/12/2026 |
| O3 · Giờ kỹ sư triển khai mỗi khách | Bắt buộc đội kỹ sư chấm công theo mã ticket onboarding cho từng doanh nghiệp từ lúc ký đến lúc nghiệm thu | 28/12/2026 |
| G1 · Thời gian hoàn vốn CAC + triển khai | Chốt sổ CAC thực tế trên CRM, giờ kỹ sư triển khai (O3) và hoá đơn chi phí AI tháng đầu (O2) của K1 và K2 | 14/01/2027 |
| G2 · Biên lãi gộp thực tế (Gross Margin) | Ghép doanh thu ghi nhận hằng tháng của K1–K2 với tổng hoá đơn API AI thực tế theo kỳ kế toán tháng | 14/01/2027 |
