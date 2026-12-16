# Black Knight · Kiểm tra bóng dáng v1.1

**Dừng ở silhouette.** Bản v1.0 ghi ý đồ và phương án ban đầu. Tệp BlackKnight-v1.1.json thay thế các đường bao v1.0 cho bản dựng hiện tại. Hình tham chiếu là chính hai bản xuất Aseprite 1× và 8×. Không có ảnh mẫu bên ngoài. Tọa độ tính từ góc trên trái, kể cả hai đầu.

## Đối chiếu yêu cầu

Ở 64 × 64, vai lớn, thân chắc và hai đế chân tách rõ tạo cảm giác nặng. Mũi kiếm vượt đỉnh đầu 3 px. Đường chéo bên phải tách khỏi mũ và vai. Phần tiếp giáp cẳng tay và kiếm liền mạch. Hướng sang phải do người thiết kế chọn. Mảng tối đặc chỉ chứng minh đường bao, chưa chứng minh màu giáp đen, vật liệu hoặc chất RPG cổ điển ở cấp độ chi tiết.

## Sai lệch đã thấy

| Mã · mức độ · nhóm | Vùng | Kỳ vọng và bằng chứng | Xử lý, giới hạn và phần cần giữ |
|---|---|---|---|
| S1 · Vừa · phối cảnh | Vai, ngực và chân xa (12–42,14–59) | Cần đọc rõ góc ¾. Bản đầu có hai vai gần ngang, hai đế chỉ lệch 2 px. Bản sửa có vai gần cao hơn 5 px và đế lệch 3 px nhưng ngực đặc vẫn có thể đọc thành chính diện. | Đã nâng vai gần và dịch chân xa. Nếu cần nhấn góc hơn, thử thu vai xa 1 px và so lại ở 1×. Giữ dáng trụ rộng. |
| S2 · Nhẹ · nhận diện | Mũ (14–32,5–20) | Cần mũ kín quay phải. Ở bản đầu mép trước nhô như mỏ. Sau khi làm vuông, hướng phải rõ hơn nhưng khối vẫn có thể bị hiểu là đầu trần. | Đã làm dày phần trước. Giữ đường đỉnh. Khi được phép sang bước sau mới cân nhắc nét phân tấm mũ. |
| S3 · Nhẹ · tỷ lệ | Tay gần (2–12,23–42) | Cần nắm tay rời hông. Bản đầu tay kéo thấp tới y=42. Lần rút tay đầu tiên tạo khe hẹp 1 px. | Đã thu đáy tới y=40 và dịch tay trái 1 px, mở lại khe. Giữ khối vai. |
| S4 · Nhẹ · khoảng âm | Cẳng tay xa và đùi (29–42,31–45) | Khe giữa khuỷu và chân bị hẹp sau khi đổi chân xa. | Đã thu phần ngoài đùi và dời biên trong cẳng tay. Giữ nguyên góc và đường bao kiếm. |
| S5 · Nhẹ · chồng khối | Găng xa (39–48,34–43) | Thấy tay nối kiếm nhưng ở 1× không tách rõ ranh giới găng và cổ tay. | Chưa tách nét trong vì giai đoạn này chỉ có một mặt phẳng. Nếu cần, thử thu cổ tay 1 px, giữ khối nắm và đoạn chuôi nhô. |

## Kiểm chứng

- V1.0 có 1.889 px đặc. V1.1 có 1.873 px đen đặc, 2.223 px trong suốt, không pixel bán trong suốt. Bản 8× khớp từng pixel với bản 1× khi nhân theo láng giềng gần nhất.
- Mặt nạ liên thông 4 hướng thành một khối. Hộp bao x=2–61, y=2–61. Không cắt mép. Không có pixel rời. Aseprite chỉ lưu ý kích thước bảng màu mặc định, thực tế chỉ dùng một màu.
- Điểm tham khảo theo visual-review.md gồm ý đồ 4/5, cấu trúc 4/5, phong cách 4/5 và pixel 5/5. Không chấm màu và ánh sáng. Điểm chuẩn hóa trên 85 phần trọng số có thể quan sát là 82,4/100. Đây là đánh giá chủ quan, chưa thay thế duyệt hình.
- Không có sai lệch nghiêm trọng về kích thước hay thiếu khối chính. Cần xem lại S1, S2 và S5 trước bước tiếp theo. Chưa tô màu, đổ bóng hay thêm trang trí.
