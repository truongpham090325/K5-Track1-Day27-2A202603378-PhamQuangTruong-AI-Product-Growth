# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Time-to-first-value (TTFV) | ≤ 14 ngày | 15–30 ngày | > 30 ngày | NGÀNH: Bộ chỉ số B2B (ICONIQ B2B SaaS onboarding benchmark) · kiểm tra 14/12/2026 | Sản phẩm biên bản họp B2B cần tạo giá trị thật trong 2 tuần đầu để hình thành thói quen; kéo dài quá 30 ngày khiến champion mất đà ủng hộ và ghế bị bỏ trống. |
| L2 | Tỷ lệ chuyển đổi Pilot sang ký hợp đồng | ≥ 35% | 22%–34,9% | < 22% | NGÀNH: ICONIQ Growth B2B SaaS sales conversion benchmark · kiểm tra 14/12/2026 | Với chu kỳ bán dài 14 tuần và CAC 35 triệu/khách ở Khối 1, tỷ lệ chốt pilot dưới 22% sẽ làm chi phí bán hàng mỗi khách ký thành công phình to vượt khả năng chịu đựng của runway 9 tháng. |
| O1 | Tỷ lệ ghế đang dùng (Active Seat Ratio) | ≥ 65% | 45%–64,9% | < 45% | NGÀNH: Bộ chỉ số B2B (ICONIQ B2B seat utilization benchmark) · kiểm tra 14/12/2026 | Khách ký hợp đồng năm theo 40 ghế nên nếu dưới 45% số ghế thực sự dùng hằng tuần, doanh nghiệp sẽ cắt giảm ghế hoặc không gia hạn khi hết năm đầu. |
| O2 | Chi phí AI trên mỗi ghế đang dùng | ≤ 22.000đ/ghế/tháng | 22.001–36.000đ/ghế/tháng | > 36.000đ/ghế/tháng | TỰ TÍNH: xem phép tính O2 | Vượt 36.000đ/ghế làm lãi gộp mỗi khách tụt xuống 3,36 triệu/tháng và đẩy hoàn vốn chạm 14 tháng, còn kéo xuống ≤ 22.000đ/ghế giúp hoàn vốn đạt dưới 12 tháng ngay với CAC hiện tại. |
| O3 | Giờ kỹ sư triển khai mỗi khách | ≤ 16 giờ/khách | 17–30 giờ/khách | > 30 giờ/khách | TỰ TÍNH: xem phép tính O3 | Với đơn giá 500.000đ/giờ kỹ sư suy từ Khối 1, triển khai ≤ 16 giờ giúp tổng CAC + triển khai giảm về ≤ 43,2 triệu để hoàn vốn ≤ 12 tháng, còn vượt 30 giờ sẽ đẩy hoàn vốn gần chạm 14 tháng. |
| G1 | Thời gian hoàn vốn CAC + triển khai | ≤ 12 tháng | 12,1–14 tháng | > 14 tháng | TỰ TÍNH: xem phép tính G1 | Khối 1 đặt mục tiêu hoàn vốn ≤ 12 tháng để khớp chu kỳ hợp đồng năm; vượt 14 tháng sẽ khiến vốn bị chôn quá dài so với runway chỉ còn 9 tháng. |
| G2 | Biên lãi gộp thực tế (Gross Margin) | ≥ 75% | 70%–74,9% | < 70% | TỰ TÍNH: xem phép tính G2 · NGÀNH: ICONIQ Growth B2B SaaS benchmark · kiểm tra 14/12/2026 | Mức ≥ 75% khớp cấu trúc giá 120.000đ và chi phí AI 30.000đ ở Khối 1 lẫn chuẩn B2B SaaS, còn dưới 70% đồng nghĩa chi phí AI vượt 36.000đ/ghế làm vỡ mục tiêu hoàn vốn. |

## Phép tính TỰ TÍNH

Dữ liệu đầu vào từ Khối 1 (Bài B · Harbor Docs): giá 120.000đ/ghế/tháng, khách trung bình 40 ghế, chi phí AI 30.000đ/ghế đang dùng/tháng, công triển khai 12.000.000đ (24 giờ kỹ sư), CAC 35.000.000đ/khách, runway 9 tháng, mục tiêu hoàn vốn ≤ 12 tháng.

### G1

- Doanh thu mỗi khách mỗi tháng (40 ghế) = 120.000 × 40 = 4.800.000đ/tháng
- Chi phí AI mỗi khách khi 40 ghế đều dùng = 30.000 × 40 = 1.200.000đ/tháng
- Lãi gộp mỗi khách mỗi tháng (cơ sở Khối 1) = 4.800.000 − 1.200.000 = 3.600.000đ/tháng
- Tổng CAC + công triển khai mỗi khách = 35.000.000 + 12.000.000 = 47.000.000đ
- Thời gian hoàn vốn cơ sở Khối 1 = 47.000.000 ÷ 3.600.000 ≈ 13,06 tháng (đang ở vùng Vàng, chưa đạt mục tiêu ≤ 12 tháng)
- Ngưỡng Xanh = ≤ 12 tháng (đạt mục tiêu Khối 1); ngưỡng Đỏ = > 14 tháng (quá 1 năm hợp đồng cộng 2 tháng đệm, không an toàn với runway 9 tháng)

### O2

- Lãi gộp mỗi ghế cơ sở Khối 1 = 120.000 − 30.000 = 90.000đ/ghế/tháng
- Để hoàn vốn ≤ 12 tháng với tổng CAC + triển khai 47.000.000đ, lãi gộp tối thiểu mỗi khách mỗi tháng = 47.000.000 ÷ 12 ≈ 3.916.667đ/tháng
- Lãi gộp tối thiểu mỗi ghế (40 ghế) = 3.916.667 ÷ 40 ≈ 97.917đ/ghế/tháng
- Chi phí AI tối đa mỗi ghế để đạt Xanh = 120.000 − 97.917 = 22.083đ ≈ 22.000đ/ghế/tháng (kiểm lại: (120.000 − 22.000) × 40 = 3.920.000đ; 47.000.000 ÷ 3.920.000 ≈ 11,99 tháng)
- Khi chi phí AI chạm 36.000đ/ghế (tăng 20% so với 30.000đ): lãi gộp mỗi khách = (120.000 − 36.000) × 40 = 3.360.000đ/tháng → hoàn vốn = 47.000.000 ÷ 3.360.000 ≈ 13,99 tháng ≈ 14 tháng (mức Đỏ của G1) → đặt ngưỡng Đỏ > 36.000đ/ghế/tháng

### O3

- Đơn giá mỗi giờ kỹ sư triển khai từ Khối 1 = 12.000.000 ÷ 24 = 500.000đ/giờ
- Để hoàn vốn ≤ 12 tháng khi lãi gộp giữ ở 3.600.000đ/tháng, tổng CAC + triển khai tối đa = 3.600.000 × 12 = 43.200.000đ
- Giữ nguyên CAC 35.000.000đ, chi phí triển khai tối đa = 43.200.000 − 35.000.000 = 8.200.000đ
- Số giờ kỹ sư tối đa để đạt Xanh = 8.200.000 ÷ 500.000 = 16,4 giờ → làm tròn xuống ≤ 16 giờ/khách
- Nếu số giờ kỹ sư vượt 30 giờ/khách: chi phí triển khai = 30 × 500.000 = 15.000.000đ → tổng CAC + triển khai = 35.000.000 + 15.000.000 = 50.000.000đ → hoàn vốn = 50.000.000 ÷ 3.600.000 ≈ 13,89 tháng (sát ngưỡng Đỏ 14 tháng) → đặt ngưỡng Đỏ > 30 giờ/khách

### G2

- Biên lãi gộp cơ sở Khối 1 (khi 100% ghế dùng và chi phí AI = 30.000đ/ghế) = (120.000 − 30.000) ÷ 120.000 = 75% → đặt ngưỡng Xanh ≥ 75%
- Biên lãi gộp khi chi phí AI chạm ngưỡng Đỏ 36.000đ/ghế = (120.000 − 36.000) ÷ 120.000 = 70% → đặt ngưỡng Đỏ < 70%
