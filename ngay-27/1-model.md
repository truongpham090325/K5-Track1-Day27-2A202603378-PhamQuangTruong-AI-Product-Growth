# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Doanh nghiệp (người đại diện mua hàng / lãnh đạo công ty) ký hợp đồng năm theo số ghế (trung bình 40 ghế, 120.000đ/ghế/tháng) và thanh toán trực tiếp cho Harbor Docs.
- Ai dùng: Nhân viên trong doanh nghiệp được cấp ghế (seat) mở Harbor Docs để ghi âm và tạo biên bản họp hằng ngày/hằng tuần; người dùng sản phẩm không phải là người ký séc thanh toán.
- Chạm người dùng cuối: Không có trung gian phân phối; Harbor Docs ký trực tiếp với doanh nghiệp và nhân viên sử dụng trực tiếp trên ứng dụng/web của Harbor Docs nên dữ liệu sử dụng theo từng ghế nằm trên hệ thống của Harbor Docs.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến từ doanh nghiệp ký hợp đồng năm theo số ghế, người dùng thật là nhân viên được cấp ghế trong doanh nghiệp đó, và không có bên trung gian nào giữa Harbor Docs với khách hàng doanh nghiệp.

## Bộ chỉ số của mô hình: đo được hay chưa

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Time-to-first-value (TTFV) | Đo được hôm nay | Log sản phẩm kết hợp CRM (ngày ký hợp đồng đến ngày khách tạo và chia sẻ xong 3 biên bản họp thật) |
| Tỷ lệ ghế đang dùng (Active Seat Ratio) | Đo được hôm nay | Bảng sự kiện sản phẩm chia cho tổng số ghế đã ký trên hợp đồng trong CRM |
| Độ dài chu kỳ bán (Sales cycle length) | Đo được hôm nay | CRM (từ ngày mở cơ hội đến ngày ký hợp đồng; Khối 1 ghi trung bình 14 tuần) |
| Tỷ lệ chuyển đổi Pilot sang ký hợp đồng (Pilot-to-paid) | Đo được hôm nay | CRM (số doanh nghiệp ký hợp đồng năm chia cho số doanh nghiệp hoàn tất chạy thử) |
| Chi phí AI trên mỗi ghế đang dùng (AI cost per active seat) | Đo được hôm nay | Hoá đơn nhà cung cấp API ASR + LLM chia cho số ghế đang dùng trong tháng (Khối 1: 30.000đ/ghế/tháng) |
| Giờ kỹ sư triển khai mỗi khách (Onboarding engineering hours) | Đo được hôm nay | Bảng chấm công / hệ thống ticket triển khai của đội kỹ sư (Khối 1: 24 giờ ≈ 12 triệu đồng/khách) |
| Thời gian hoàn vốn CAC + triển khai (CAC Payback) | Đo được hôm nay | Báo cáo tài chính và Khối 1: (CAC 35 triệu + triển khai 12 triệu) chia cho lãi gộp hằng tháng mỗi khách |
| Biên lãi gộp (Gross Margin) | Đo được hôm nay | Báo cáo kế toán hằng tháng: (Doanh thu − Tổng chi phí AI) chia cho doanh thu |
| Tỷ lệ rớt ở bước duyệt an toàn / phòng mua hàng | Đo được hôm nay | CRM theo từng giai đoạn bán hàng (số cơ hội dừng ở bước Security/Procurement chia cho tổng cơ hội vào bước đó) |
| Tỷ lệ bao phủ phễu bán hàng (Pipeline coverage) | Đo được hôm nay | CRM: số cơ hội đang mở trong phễu so với chỉ tiêu hợp đồng quý tới |
| Tỷ lệ sử dụng lặp lại theo phòng ban (Department WAU) | Chưa đo được, làm được trong 2 tuần | Cần gắn thêm trường phòng ban khi cấp ghế và tổng hợp sự kiện tạo biên bản họp thật theo tuần |
| Tỷ lệ gia hạn năm / Net Dollar Retention (GRR / NDR) | Chưa đo được, làm được trong 2 tuần | Cần thiết lập bảng theo dõi cohort theo ngày ký hợp đồng và chờ đủ chu kỳ hợp đồng năm đầu tiên (12 tháng) mới có số gia hạn thật |
| Điểm sức khỏe tài khoản dự báo rời bỏ (Account Health Score) | Chưa biết cách đo | Chưa có dữ liệu lịch sử khách không gia hạn ở cuối năm 1 nên chưa xác định được trọng số giữa mức dùng ghế, lỗi kỹ thuật và mức tương tác của người ký hợp đồng |
