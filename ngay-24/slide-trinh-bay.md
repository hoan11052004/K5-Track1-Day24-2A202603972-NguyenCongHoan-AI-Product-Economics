# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Thử nghiệm nhỏ với 12 văn phòng trong 2 tháng ở giá 1.990.000 đồng/tháng cho 1.000 hóa đơn, vì kịch bản xấu cho thấy dự án cạn tiền ngay tháng 7.

Mỗi hóa đơn vượt gói có giá 2.200 đồng. Một văn phòng xử lý 4.000 hóa đơn sẽ trả 8,59 triệu đồng/tháng. Họ có thể thuê một nhân viên nhập liệu với 8 triệu đồng. Hai tháng thử sẽ cho biết họ có sẵn lòng trả phần chênh lệch hay không.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704,37 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,77% | Sheet 4, C7 |
| LTV ÷ CAC | 10,11 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,61 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,30 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,00 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,46 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -5.001,50 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 7 | Sheet 5, D47 |

LTV tính trên lợi nhuận gộp đạt 91,01 triệu đồng/khách ở cơ sở và 35,17 triệu ở kịch bản xấu (sheet 4, dòng 9).

## Slide 3 · Rủi ro

Cứ 10 văn phòng thì 3 văn phòng lớn mang về gần 65% doanh thu. Nếu doanh thu bình quân mỗi khách giảm 20%, NPV giảm khoảng 2,9 tỷ đồng. Mỗi tuần, người phụ trách bán hàng sẽ xem nhóm khách lớn gửi bao nhiêu hóa đơn và ai đã đề nghị hạ gói.

**NẾU** doanh thu bình quân đạt ít nhất 3.713.926 đồng/văn phòng/tháng và biên gộp đạt ít nhất 62,33% **TRONG** từng tháng của đợt thử 2 tháng với 12 văn phòng, **THÌ** nhận thêm nhóm khách kế tiếp. **KHÔNG THÌ** không tăng ngân sách bán hàng và hỏi khách lớn mức phí nào khiến họ muốn hạ gói.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
