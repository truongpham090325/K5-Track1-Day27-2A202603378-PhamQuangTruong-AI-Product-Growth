# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chốt mô hình B2B và rà soát bộ chỉ số Trạm 1 | AI hỗ trợ soạn khung, tôi chốt và kiểm tra | Đối chiếu lại 3 câu hỏi (ai trả tiền, ai dùng, có trung gian không) theo Khối 1 của Harbor Docs; giữ nguyên mục `Account Health Score` ở trạng thái "Chưa biết cách đo" thay vì bịa công thức. |
| Chọn 7 chỉ số và viết thẻ đèn Trạm 2 | AI đề xuất & phản biện, tôi chọn lọc | AI gợi ý thêm chỉ số NPS và tổng số cuộc họp ghi âm, tôi **từ chối** vì NPS không viết được cột `predicts` rõ độ trễ còn tổng số cuộc họp dễ bị làm đẹp bởi tài khoản thử nghiệm; giữ đúng 7 chỉ số có `not_counted` chặt. |
| Tính ngược 4 ngưỡng TỰ TÍNH (G1, O2, O3, G2) ở Trạm 3 | AI tính nháp, tôi bấm máy tính kiểm lại toàn bộ | Tự tính lại từ Khối 1: lãi gộp/khách = (120.000 − 30.000) × 40 = 3.600.000đ; hoàn vốn cơ sở = 47.000.000 ÷ 3.600.000 ≈ 13,06 tháng; ngưỡng Đỏ O2 = 36.000đ/ghế (47.000.000 ÷ 3.360.000 ≈ 13,99 tháng); ngưỡng Xanh O3 = 16 giờ (8.200.000 ÷ 500.000 = 16,4 giờ). Commit trước khi mở Khối 2. |
| Red-team 5 luật xử lý và viết Guardrail Trạm 4 | AI phản biện false positive / gameability, tôi chỉnh sửa | Bổ sung điều kiện cỡ mẫu (vế VÀ) cho Luật 1, 2, 4 để tránh báo giả; **từ chối** gợi ý giảm giá 15% cho khách bị chậm onboarding của AI và viết ngược lại thành vế KHÔNG THÌ của Luật 1 và Luật 2. |
| Tô màu dashboard từ Khối 2 và kiểm tra cổng 90 ngày Trạm 5 | AI tổng hợp bảng, tôi kiểm từng phép tính và thứ tự luật | Tự tính lại trung vị TTFV = 41 ngày (P1–P5), Pilot-to-paid = 2 ÷ 5 = 40%, TB ghế đang dùng = 265 ÷ 6 ≈ 44,2%; giữ nguyên 4 chỉ số chưa có số Khối 2 ở màu XÁM và kiểm tra bằng `scripts/kiem_nop_bai.py`. |
