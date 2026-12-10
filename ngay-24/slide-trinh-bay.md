# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Thử nghiệm nhỏ SổSạch trên 12 đơn vị kế toán (8 nhỏ, 4 lớn) trong vòng 3 tháng, giá 1.990.000 đồng/tháng (kèm 1.000 tờ) và vượt hạn mức 2.200 đồng/tờ, do phương án cơ sở mang lại NPV 24 tháng +935,5 triệu đồng cùng LTV gộp 91,0 triệu (LTV ÷ CAC 10,1 lần, không hết tiền trong 24 tháng) nhưng phương án xấu chỉ đạt LTV gộp 35,2 triệu và cạn quỹ tiền ngay tháng 7.

- Giá vốn mỗi hóa đơn ở mức 704 đồng, trong đó phí gọi AI (254 đồng) nhỉnh hơn công người soát (250 đồng) 4 đồng, còn chi phí chìm bằng 176,9% tiền AI.
- Văn phòng lớn phải chi 8,59 triệu/tháng (tương đương 107,4% lương 1 nhân sự nhập liệu 8 triệu), nên đợt chạy thử tập trung kiểm chứng khả năng chấp nhận giá của nhóm này (mở rộng khi giữ ≥ 80% khách lớn và ARPU ≥ 3,72 triệu); nếu tình hình trượt về kịch bản xấu sẽ tạm dừng chi bán hàng mới, hoãn tuyển và thu hẹp định phí từ 200 xuống 100 triệu/tháng (3 người làm từ xa) từ tháng 4 để giữ tiền dương qua tháng 12 (cuối tháng 12 vẫn còn khoảng 121 triệu).

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -5.001,5 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

- Chỉ số tác động mạnh nhất là Doanh thu bình quân giảm (ô B66, trang 5). Khi tụt 20%, NPV 24 tháng hụt mất 2.900,6 triệu (còn -1.965,1 triệu) và doanh nghiệp cạn tiền từ tháng 8. Nguyên nhân chính vì 30% khách lớn đóng góp 64,9% doanh thu nhưng đang chịu mức trả 107,4% lương 1 người; nếu mất nhóm này, NPV âm sâu -3.827,4 triệu và quỹ tiền cạn ở tháng 7.
- Quy tắc ứng phó (ô A24, trang 7): NẾU doanh thu trung bình/khách rớt dưới 3,71 triệu/tháng TRONG 2 tháng liền trên tối thiểu 10 văn phòng THÌ dừng mở rộng bán mới, tách bậc phí vượt cho nhóm > 2.000 tờ và gom chạy lô để giảm tiền token. KHÔNG THÌ không hạ giá vượt dưới sàn 2.113 đ và không mở gói không giới hạn để níu khách.
- Ngưỡng cảnh báo theo dõi hằng tuần (trang 5, dòng 72–77): nguy khi doanh thu bình quân < 3,71 triệu/tháng, biên gộp < 62,3%, CAC > 11,1 triệu, khách mới tháng đầu < 10,1 (làm tròn 11 văn phòng), định phí > 245,4 triệu/tháng hoặc chia đối tác > 6,5%. Trưởng sản phẩm cùng tài chính rà soát mỗi chiều thứ Sáu.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
